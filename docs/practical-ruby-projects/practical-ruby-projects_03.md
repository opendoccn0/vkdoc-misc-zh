# 等待用户连接

```
sleep(8)
midi.note_on(0, 60, 100)
sleep(1)
midi.note_off(0, 60)
sleep(1)
midi.program_change(1, 40)
midi.note_on(1, 60, 100)
sleep(1)
midi.note_off(1, 60)
puts "Done"
```

至此，你已经为所有三大主流操作系统构建了一个 MIDI 接口。你已通过扬声器播放了最初的几个音符。准备好开始你的第一个音乐项目了吗？

## 构建节拍器

第一个项目是构建一个节拍器。*节拍器*会按固定间隔发出微小的声响。它是培养内在节奏感的绝佳工具。许多 MIDI 系统都支持按时调度事件的能力。为简单起见，你的所有封装器都未暴露此功能。话虽如此，如果你要实现一个节拍器，你就需要某种定时器！并且如果你想播放音乐，你还需要在特定时间触发和释放音符。

首先，进行一些定义。我会大量使用术语*脉冲*和*间隔*。脉冲是一个定期执行的预定动作，而间隔是两次脉冲之间的时间间隔。术语脉冲（bang）由 Alex Mclean 在其文章《夜店里的 Perl 黑客》（2004 年 8 月 31 日，[www.perl.com](http://www.perl.com)）中推广开来。

该间隔代表了计算机音乐创作中最小的音乐时值。你可以直接向软件指定间隔。然而，在音乐世界中，速度通常用每分钟节拍数来表示，因为这更容易概念化。一个脉冲并不一定等同于一个节拍，因为脉冲必须是音符的最小分辨率，而节拍不一定是作品中使用的最小音符。脉冲不是节拍，但每分钟节拍数是一个有用的度量，因此我将改用每分钟*脉冲数*。如果你想每分钟有 120 个四分音符节拍，并使用十六分音符，那么你需要每分钟 480 个脉冲。将 60 秒除以每分钟的脉冲数，就得到了你的间隔（两次脉冲之间的时间）。

不幸的是，Ruby 并不擅长精确计时。即使忽略垃圾回收等主要的计时问题，Ruby 的性能有时也不稳定。但不必过于担心。你可能会偶尔听到一点卡顿，但只要你有一个快速的系统，这应该不是什么大问题。以高优先级运行你的 Ruby 进程也会有所帮助。

**提示** 在 Linux 或 Mac OS X 上，在终端中为你的命令加上前缀 `sudo nice -n -20 ...` 可以使其以最高优先级运行。

## 保持时间

以下是在 Ruby 中实现合理休眠/唤醒定时的策略。`Timer` 类将使用一个分辨率进行初始化。该分辨率应比你想测量的最小时间单位小得多。因此，以我刚提到的 `60 / 480` 秒的滴答时长为例，你将其除以 10，然后将结果作为分辨率。这意味着你的误差永远不会超过 1/10 个滴答。你可以增大这个数字以获得更好的分辨率，但这会牺牲性能。

`Timer` 类仅提供一个 `at` 方法，用于为所提供的代码块调度一个回调。示例如下：

```
timer = Timer.new(0.01)
timer.at(Time.now + 1) { puts "hello" }
```

你为你的 `Timer` 指定了 1/100 秒的分辨率，然后让它在一秒钟后执行 `puts "hello"`。其工作原理如下：为了防止 `Timer` 阻塞所有执行，你需要将其运行循环放入第二个 Ruby `Thread` 中，该线程无限循环，在需要时调用 `sleep`，并定期调用其私有方法 `dispatch`。

```
class Timer
  def initialize(resolution)
    @resolution = resolution
    @queue = []
    Thread.new do
      while true
        dispatch
        sleep(@resolution)
      end
    end
  end
end
```

`Timer` 类的 `Thread` 实例立即启动，并运行触发回调的私有方法 `dispatch`。该 `Thread` 在再次运行 `dispatch` 之前会休眠 `@resolution` 时长。此过程无限重复。

同时，`dispatch` 方法仅检查是否有任何已调度的事件需要执行。这个忙碌循环做了些不必要的工作，但整体的 CPU 开销是可接受的，并且它为你提供了中等精度的分辨率。`sleep` 间隔使得总成本远低于其他方式。

```
class Timer
  private
  def dispatch
    now = Time.now.to_f
    ready, @queue = @queue.partition{|time, proc| time <= now }
    ready.each {|time, proc| proc.call(time) }
  end
end
```

该方法记录其开始的时间。这确保它不会因为依次检查每个已调度事件时带来的延迟而意外地释放一个较晚的事件或未能释放一个较早的事件。它还会将回调预期被调用时的时间传入。我将在“修正定时器漂移”一节中讨论其原因。

那么，用于添加事件的方法呢？

```
class Timer
  public
  def at(time, &block)
    time = time.to_f if time.kind_of?(Time)
    @queue.push [time, block]
  end
end
```

让我们试试你之前写的那个例子。

```
timer = Timer.new(0.01)
timer.at(Time.now + 1) { puts "hello" }
```

成功了！那么你该如何实现你的节拍器呢？好消息是，节拍器基本上就是一个定时器，只是稍作扩展。

## 一个可用的节拍器

以下是实际实现：

```
class Metronome
  def initialize(bpm)
    @midi = LiveMIDI.new
    @midi.program_change(0, 115)
    @interval = 60.0 / bpm
    @timer = Timer.new(@interval/10)
    now = Time.now.to_f
    register_next_bang(now)
  end

  def register_next_bang(time)
    @timer.at(time) do
      now = Time.now.to_f
      register_next_bang(now + @interval)
      bang
    end
  end

  def bang
    @midi.note_on(0, 84, 100)
    sleep(0.1)
    @midi.note_off(0, 84, 100)
  end
end
```

该类使用了每分钟脉冲数的约定。还要注意，每次调用 `register_next_bang` 时，它会立即注册下一个回调，然后调用 `bang`。它播放的是中央 C 上方两个八度的 C 音，在通道 0 上使用 General MIDI 木鱼乐器演奏。想听听它的声音吗？

```
m = Metronome.new(60)
```



