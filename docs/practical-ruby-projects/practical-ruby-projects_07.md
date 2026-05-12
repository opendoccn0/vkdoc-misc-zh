# 将预设绑定到通道 0，因为每个通道都有自己的音轨
`track.events << MIDILIB::ProgramChange.new(0, preset, 0)`

下面是 `play()` 方法。稍后你会看到 `seconds_to_delta()` 方法。

```ruby
class FileMIDI
  def channel_track(channel)
    @tracks[channel] || new_track(channel)
  end

  def play(channel, note, duration=1, velocity=100, time=nil)
    time ||= Time.now.to_f
    on_delta = time - (@last[channel] || time)
    off_delta = duration * @interval
    @last[channel] = time
    track = channel_track(channel)
    track.events << MIDILIB::NoteOnEvent.new(0, note, velocity, seconds_to_delta(on_delta))
    track.events << MIDILIB::NoteOffEvent.new(0, note, velocity, seconds_to_delta(off_delta))
  end
end
```

事件被放入音轨时附带一个时间偏移量，用于描述它们在上一个事件之后多久发生。等等，如果你已经在传递偏移量，那 `seconds_to_delta()` 方法又在做什么？不出所料（鉴于你目前所见），MIDI 时间是用一种特殊格式表示的。幸运的是，使用 `seconds_to_delta()` 可以将浮点秒数偏移量转换为真实的 MIDI 时间偏移量。

```ruby
class FileMIDI
  def seconds_to_delta(secs)
    bps = 60.0 / @bpm
    beats = secs / bps
    @seq.length_to_delta(beats)
  end
end
```

最后，你需要一个 `save()` 方法来写入 MIDI 文件：

```ruby
class FileMIDI
  def save(output_filename)
    File.open(output_filename, 'wb') do |file|
      @seq.write(file)
    end
  end
end
```

让我们使用 `SongPlayer` 类和 `FileMIDI` 来保存一份《玛丽有只小羊羔》的副本。

```ruby
bpm = 120
midi = FileMIDI.new(bpm)
SongPlayer.new(midi, bpm, "4202 444= 222= 477=")
sleep(10)
midi.save("mary.mid")
```

好吧，一直等到调用 `save()` 才进入休眠有点傻，但至少它能工作。试着用你电脑上的 MIDI 播放器播放 `mary.mid` 文件。

提前创作并不是制作计算机音乐的唯一方式。本章的剩余部分将带你（很遗憾只能简短地）浏览一些更前卫的计算机音乐应用，包括**实时编码**。

## 实时编码

实时编码是一种作为表演艺术的计算机编程。典型的表演涉及为观众实时合成音乐或视觉效果。如果这对你来说听起来很奇怪，那就等着亲眼看看吧！

当然，从历史上看，实时编码并没有什么奇特之处。人类自始至终都在进行即兴艺术创作。随着你构建出更强大的创作工具，这些工具自然也就成为即兴创作过程的一部分。作为目前最灵活的工具，计算机正成为一种常见的艺术工具。大多数实时编码仍由笔记本音乐家完成，但程序员们也在探索屏幕投影所能实现的全部视觉效果，以及由观众驱动的表演艺术。

网站 TOPLAP 已成为许多这类艺术家的聚集地。根据其首页，TOPLAP 代表“(临时|跨国|地球|跨次元)组织，致力于(推广|普及|持久|纯粹)实时(算法|音频|艺术|艺术性)编程。”欲了解更多关于实时编码的信息，你应该访问他们的网站 [`toplap.org`](http://toplap.org)，如果你感兴趣，还可以注册他们的邮件列表。

### 实时编码的界面

关于实时编码，第一个问题通常是：你会用什么作为界面？有些语言，如 Impromptu（一个基于 Scheme 的音频环境），提供了自己的实时编辑器，可以与语言的运行时交互。其他语言，如 ChucK，既提供了命令行界面，也提供了具有 3D 效果和可视化工具的高级集成开发环境（IDE），用于表演。

不过，你真正需要的只是一个文本编辑器和执行*热交换*代码（替换正在运行程序的部分）的能力。你将采用这种简单的方法，并构建一个监视器来观察你的源文件。每当你修改并保存文件时，监视器会检测到变化并重新加载源代码。如果加载成功（没有语法错误等），那么新代码将替换旧代码。

这种方法由 Alex Mclean 在他的 Perl.com 文章《在夜店入侵 Perl》中详细描述过。他的系统比你将要构建的更强大，因为他构建了自己的编辑器，使他的程序能够重写自己的源代码。但当前这个系统应该能为你提供所需的一切功能！

以下是你的实时代码可能的样子。将其保存到名为 `live.rb` 的文件中。

```ruby
bpm(120)
midi = LiveMIDI.new(bpm)
midi.program_change(0, 40)

bang do |b|
  midi.play(0, 60, 1) if b % 2 == 0
end
```

这段代码将使用 `instance_eval` 进行评估，因此像 `bpm()` 这样的调用实际上是目标对象上的方法调用。`bpm()` 方法请求系统每分钟触发 120 次。然后在下一行用它来请求当前的每分钟节拍数。

这段代码最重要的特性是 `bang()` 回调。每过一个时间片，`bang()` 回调就会被触发，给代码一个执行操作的机会。在这个例子中，你每隔一个节拍就用小提琴演奏中央 C。为了实现这一点，你需要一个类来读取并执行源代码，以及一个类来管理回调。

`Player` 类将负责管理回调的繁重工作。它将支持两种回调：标准的 `bang()` 回调，以及在播放器被卸载或关闭时触发的关闭回调。你可以将关闭回调称为 *closebacks* 以便区分。`initialize()` 方法将为你提供一个默认的 `bpm` 值 120，并调用 `reset()` 来清除回调列表和关闭回调列表。

```ruby
class Player
  attr_reader :tick

  def initialize()
    bpm(120)
    reset
  end

  def reset
    @callbacks = []
    @closebacks = []
  end

  def bpm(beats_per_minute=nil)
    unless beats_per_minute.nil?
      @bpm = beats_per_minute
      @tick = 60.0 / beats_per_minute
    end
    return @bpm
  end
end
```

`bang()` 和 `close()` 方法让你可以添加回调。它们支持在代码块中传入块，或者将任何支持 `call()` 方法的对象作为参数传入。

```ruby
bang do
  # 在这里播放一些内容
end

bang(object_that_bangs)
```

实现这些功能的方法，以及触发这些回调（和关闭回调）的方法，看起来像这样：

```ruby
class Player
  def bang(callback1=nil, &callback2)
    @callbacks.push(callback1) if callback1
    @callbacks.push(callback2) if callback2
  end

  def close(closeback1=nil, &closeback2)
    @closebacks.push(closeback1) if closeback1
    @closebacks.push(closeback2) if closeback2
  end

  def on_bang(b)
    @callbacks.each{|callback| callback.call(b) }
  end

  def on_close
    @closebacks.each{|closeback| closeback.call }
  end
end
```

仅此而已。但是等等，谁来调用 `on_bang()` 方法呢？这个责任落在了 `Monitor` 类上。监视器是实时编码系统的核心。它负责监视源代码文件的更改，将其加载到 `Player` 对象中，然后在每个节拍调用 `on_bang()`。

```ruby
class Monitor
  def initialize(filename)
    raise "File doesn't exist" if ! File.exists?(filename)
    raise "Can't read file" if ! File.readable?(filename)
  end
end
```



