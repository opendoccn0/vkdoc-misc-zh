# 在此处休眠以保持程序运行

`sleep(10)`

如果传入 `120`，你每分钟将获得 `120` 次节拍，因此节拍器每半秒会滴答一次。大部分情况下如此。但你会发现存在一个小的累积误差问题。

## 修复定时器累积误差

如果某个回调函数稍有延迟（根据时间机制的实现方式，这种情况必然会发生），下一次回调的时间将从该模块实际被触发的时间点计算，而非预期触发时间。这会导致节拍器随时间推移越来越滞后。虽然每个间隔听起来时长基本正确，但使用精确时钟制作音乐的程序很快就会与此代码产生相位偏差。解决方案是停止忽略传入回调的时间参数。若以该时间而非当前时间为基准，便可规避累积误差问题：

```ruby
class Metronome

def register_next_bang(time)
  @timer.at(time) do |this_time|
    register_next_bang(this_time + @interval)
    bang
  end
end

end
```

不过，如果每次调用 `note_on` 后都需要手动执行 `sleep` 才能再次调用 `note_off`，那将非常麻烦。因此，让我们为 `LiveMIDI` 类添加一个支持时长控制的 `play` 方法。

## 编写 Play 方法

如果你要自行管理 `note_off` 消息的时间控制，那么你绝对需要一个 `Timer`。这意味着你需要传入每分钟节拍数，以便选择足够精细的 `Timer` 分辨率。你需要在初始化时创建这个 `Timer`：

```ruby
class LiveMIDI

attr_reader :interval

def initialize(bpm=120)
  @interval = 60.0 / bpm
  @timer = Timer.new(@interval/10)
  open
end

end
```

`play` 方法需要额外接收一个持续时间参数。我决定将持续时间参数插入到力度参数之前，因为力度是唯一可以设定合理默认值的参数。你将默认力度设置为 `100`，这比之前默认的 `60` 更响亮，但在达到最大值 `127` 之前仍留有一定余量。

```ruby
class LiveMIDI

def play(channel, note, duration, velocity=100, time=nil)
  on_time = time || Time.now.to_f
  @timer.at(on_time) { note_on(channel, note, velocity) }
  off_time = on_time + duration
  @timer.at(off_time) { note_off(channel, note, velocity) }
end

end
```

使用 `Timer` 类处理 `note_off` 消息的原因显而易见（因为你需要延迟关闭音符），但为何也要安排 `note_on` 消息可能令人费解。由于时间控制非常不稳定，采用*预执行*策略有时更为有利——通过预先计算并安排即将演奏的音符，可以避免在应当播放下一个音符时因选择音符耗时过长。如果提供了 `time` 参数，`note_on` 消息将延迟到该时间点才触发。而 `note_off` 的时间始终相对于 `note_on` 的时间。

完成 `play` 方法后，你可以将 `Metronome` 类的 `initialize` 和 `tick` 方法重写如下：

```ruby
class Metronome

def initialize(bpm)
  @midi = LiveMIDI.new(bpm)
  @midi.program_change(0, 115)
  @interval = 60.0 / bpm
  @timer = Timer.new(@interval/10)
  now = Time.now.to_f
  register_next_bang(now)
end

def bang
  @midi.play(0, 84, 0.1, Time.now.to_f + 0.2)
end

end
```

## 避免过多定时器

嗯，但现在你面临一个有趣的情况。同时运行着两个 `Timer` 实例（节拍器一个，合成器一个）。从技术上讲这并没有错，但它会增加系统负载（进而导致程序卡顿和时序问题的频率增加）。



