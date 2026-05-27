# 重载定时器独立于其他定时 - 每半秒一次即可

## Monitor 类的核心结构

`@timer = Timer.get(0.5)`
`@filename = filename`
`@bangs = 0`
`@players = [ Player.new() ]`
`load`
`end`
`end`

首先，你需要确保文件存在且可读。这里直接抛出`String`实例（而非使用真正的异常）可能没问题，因为这是一个顶层模块，本意并非让任何人捕获它们。

另请注意，`Monitor`在`@bangs`中维护了主节拍计数器。当文件更改并加载新的播放器时，此节拍计数器*不会*重置。这一点很重要。如果计数器被重置，你就会在歌曲中丢失当前位置。节拍计数器提供了一个参考点，因为所有时间都是以节拍为单位测量的，因此新加载的代码将接续旧代码中断的位置继续执行。

你在`@players`中维护了一个已加载的`Player`对象栈。这样一来，如果你加载的代码存在语法错误，就可以回退到旧的`Player`对象。你在栈底放置了一个未加载代码的`Player`实例，以确保始终至少有一个有效的`Player`。

你在`initialize`方法末尾调用的`load`方法需要读取代码，并在栈上的一个新对象上对其调用`instance_eval`：

```ruby
@players.last.on_bang(@bangs)
```

```ruby
class Monitor
  def load()
    code = File.open(@filename) {|file| file.read }
    dup = @players.last.dup
    begin
      dup.reset
      dup.instance_eval(code)
      @players.push(dup)
    rescue
      puts "LOAD ERROR: #{$!}"
    end
    @load_time = Time.now.to_i
  end
end
```

如果出现语法错误，新的`Player`实例就不会被推入栈中，因此程序会继续使用旧的`Player`对象。

你如何知道何时需要重新加载代码？注意，在前面的代码中，监视器使用`@load_time`变量记录了加载时间。`modified?`方法将其与文件的修改时间进行比较。

```ruby
class Monitor
  def modified?
    return File.mtime(@filename).to_i > @load_time
  end
end
```

## 主循环与错误处理

剩下的就是组合管理一切的主循环：

```ruby
class Monitor
  def run(now=nil)
    now ||= Time.now.to_f
    load() if modified?
    begin
      @players.last.on_bang(@bangs)
    rescue
      puts "RUN ERROR: #{$!}"
      @players.pop
      retry unless @players.empty?
    end
    @bangs += 1
    @timer.at(now + @players.last.tick) {|time| run(time) }
  end
end
```

`now`参数指示`run`方法应该在何时启动。由于你很可能在启动监视器时不会提供此参数，因此将其设为可选，并在其为`nil`时设为当前时间。如果文件被修改，则重新加载；否则，就该对`@players`栈顶的播放器调用`on_bang`。

与`load`方法一样，你需要保持警惕，确保错误不会导致整个系统崩溃。如果遇到运行时错误，则移除该播放器，并尝试使用之前加载的`Player`对象。如果那个`Player`对象也出错，你会不断重试，直到栈为空。

剩下的就是递增`@bangs`，并使用你的`Timer`调度下一次`run`方法。当然，能够调用一个永远运行并阻止 Ruby 退出的`run`方法版本会更好，这样你就能进行实时编码了。

```ruby
class Monitor
  def run_forever
    run
    sleep(10) while true
  end
end
```

## 实时编码示例

好了，让我们看一些实时编码的例子。假设你从以下代码开始：

```ruby
require 'music'

bpm(120)
midi = LiveMIDI.new(bpm)
midi.program_change(0, 40)

bang do |b|
  midi.play(0, 60, 1) if b % 2 == 0
end
```

将其保存到名为`live.rb`的文件中。然后运行以下命令（假设你将其他代码的文件命名为`music.rb`）：

```
ruby -e "require 'music'; Monitor.new('live.rb').run_forever"
```

你的监视器应该会加载该文件，在每隔一次节拍时，你将在通道 0 上播放中央 C 到预设 1。当然，手动管理通道编号很麻烦，但你可以做一些小的改进，使表达更自然。

## 改进：实例重用与通道管理

**实时编码的改进**

首先，每次重新加载文件时都创建一个新的`LiveMIDI`实例是愚蠢的。特别是，这可能会给你基于连接的 MIDI 系统带来问题。因此，你希望跨重载重用实例。向`LiveMIDI`类添加一个用于重用的类方法，以及一种改变其`bpm`的方法，这将让你在大多数情况下重用实例。

```ruby
class LiveMIDI
  attr_accessor :bpm
  @@singleton = nil

  def self.use(bpm)
    return @@singleton = self.new(bpm) if @@singleton.nil?
    @@singleton.bpm = bpm
    return @@singleton
  end
end
```

你一直在使用的原始通道编号呢？引入一个简单的代理类可以真正提高可读性。

```ruby
class Instrument
  def initialize(midi, channel)
    @midi = midi
    @channel = channel
  end

  def play(*args)
    @midi.play(@channel, *args)
  end
end
```

这将允许你像这样重写代码：

```ruby
bpm(120)
midi = LiveMIDI.use(bpm)
midi.program_change(0, 40)
melody = Instrument.new(midi, 0)

bang do |b|
  melody.play(60, 1) if b % 2 == 0
end
```

但这仍然不够清晰。让我们向`LiveMIDI`添加一个新的`instrument`方法，并对其余基础设施做一些修改来支持它。欢迎对`FileMIDI`类进行类似的修改以保持兼容性，但这并非必需。

```ruby
class LiveMIDI
  def self.use(bpm=120)
    return @@singleton = self.new(bpm) if @@singleton.nil?
    @@singleton.bpm = bpm
    @@singleton.reset
    return @@singleton
  end

  def initialize(bpm=120)
    self.bpm = bpm
    @timer = Timer.get(@interval/10)
    @channel_manager = ChannelManager.new(16)
    open
  end

  def instrument(preset, channel=nil)
    channel = @channel_manager.allocate(channel)
    program_change(channel, preset)
    return Instrument.new(self, channel)
  end

  def reset
    @channel_manager.reset
  end
end
```

这是一个很大的改进，因为通道现在被自动分配，并且`Instrument`对象在方法内部创建。`ChannelManager`类基本上只是一个包含数字 0 到 15 的队列。每次`allocate`调用都会从队列中取出一个通道号。如果通道被释放，通道号会回到队列中。

不过，你不需要手动释放它们。只需确保当代码重新加载时，`ChannelManager`被重置即可。

```markdown
```ruby
class ChannelManager

  def initialize(total)
    @total = total
    reset
  end

  def reset
    @channels = (0...@total).to_a
  end

  def allocate(channel=nil)
    raise "No channels left to allocate" if @channels.empty?
    return @channels.shift if channel.nil?
    raise "Channel unavailable" unless @channels.include?(channel)
    @channels.delete(channel)
    return channel
  end

  def release(channel)
    @channels.push(channel)
    @channels.sort!
  end

end
```

这段额外的代码让你可以像下面这样重写实时编码示例：

```ruby
bpm(120)
midi = LiveMIDI.use(bpm)
melody = midi.instrument(40)

bang do |b|
  melody.play(60, 1) if b % 2 == 0
end
```

好的，你现在每隔一次节拍用小提琴演奏一个 C。让我们使用你之前编写的`Pattern`类来添加鼓点。默认情况下，`ChannelManager`分配任意通道。但它也允许用户请求特定通道。这是因为通用 MIDI 对鼓有特殊约定。通道 10（因为你像优秀的计算机科学家一样从 0 开始编号，所以称为通道 9）是专用于鼓的。每个音符代表不同的鼓音色。

因此，当你想要使用完整的鼓组时，务必指定通道 9。你请求哪种预设乐器甚至无关紧要。只需请求正确的通道即可。

```ruby
bpm(120)
midi = LiveMIDI.use(bpm)
drums = midi.instrument(0, 9)
pattern = Pattern.new(36, "x--- x-x-")

bang do |b|
  note, duration = pattern[b]
  drums.play(note, duration) if note
end
```

再一次，多一点额外的工作就可以缩短代码，并使你的实时编码更加敏捷。你向`Instrument`类添加一个`pattern`方法，它创建一个`Pattern`实例，然后，不返回该实例，而是返回一个可传入`bang`方法并直接调用的过程！

```ruby
class Instrument

  def pattern(base, string)
    pattern = Pattern.new(base, string)
    interval = midi.interval
    return proc do |b|
      note, duration = pattern[b]
      length = interval * duration - (interval * 0.10)
      play(note, length) if note
    end
  end

end
```

这是新版本：

```ruby
bpm(120)
midi = LiveMIDI.use(bpm)
drums = midi.instrument(0, 9)
bang drums.pattern(36, "x--- x-x-")
```

如果你现在保存文件，低音鼓模式将与小提琴的 C 音符一起演奏。接下来，让我们添加镲片和一个稍微复杂一点的旋律。

```ruby
bpm(120)
midi = LiveMIDI.use(@bpm)
melody = midi.instrument(40)
drums = midi.instrument(0, 9)

bang melody.pattern(60, "4-00 4==2")
bang drums.pattern(36, "x--- xx--")
bang drums.pattern(40, "--x-")
```

非常酷，是吧？不过，我要提出一个警告。模式是一个很棒的工具，也是创作或为自己伴奏最简单的方法之一。但这仅仅是实时编码最基本的形式。许多严肃的实时编码者致力于使他们的代码本身成为艺术（而不仅仅是制作艺术的工具）。出于这个原因，大多数实时编码者专注于实时编码生成音乐（由算法创作的音乐）。

早在计算机革命之前，生成音乐就已令人着迷。约翰·凯奇以其 20 世纪 50 年代初开始的偶然音乐实验而闻名。偶然音乐是生成音乐的一个子类型。像生成音乐一样，偶然音乐是通过预定义的算法创作或演奏的；然而，就偶然音乐而言，该算法必须使用随机性来源来做出决策。

生成音乐有着丰富的传统，但这超出了本章的范围。如果你对此想法感兴趣，请务必进一步探索！

## 总结

在本章中，你构建了一个用于在三大主流计算平台上播放音乐的 MIDI 接口。然后，你使用这个接口构建了节拍器，播放音乐，为自己伴奏，甚至将你的计算机本身变成了一个用于实时编码的乐器。在此过程中，你掌握了动态链接接口的世界，了解了 MIDI 协议，并关注了音乐计时的一些含义。

显然，计算机音乐软件的世界非常庞大。有许多方法可以在 Ruby 中继续你的工作。有更多的方式与你的 MIDI 子系统交互，构建更好的模式系统，并实验算法作曲。但要真正释放可能性，你将需要与外部系统交互。

也许最有趣的标准是开放声音控制（OSC）。OSC 是一种用于音乐应用的简单网络协议。大量应用程序支持它，包括 Pure Data (Pd) 和 SuperCollider。最重要的是，有几个可用的模块可以从 Ruby 发送和接收 OSC 消息，包括`osc`和`rubyosc`模块。你的操作系统的 MIDI 子系统也提供了访问全新类别系统的途径。

当然，也可以随意将这个项目与本书中的其他项目结合起来。音乐当然可以与动画搭配，但它也与游戏、Lisp，甚至解析（正如你在`Pattern`类中看到的）相得益彰。像所有好的爱好一样，计算机音乐和实时编码可能会让人上瘾。请好自为之！
```