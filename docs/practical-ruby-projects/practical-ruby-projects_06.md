# 排版后内容

`ep = ExtendedPattern.new(0, "64 62 60 62 | 64 64 64 = | 62 62 62 = | 60 60 60 =")`  
另一项功能可能增加通过 `e4` 形式指定音符以表示第四八度 E 的能力。一个简单的查找表即可完成转换。然而，排模式语法**的**核心特征在于：每个位置代表最小时间间隔的一个单元（尽管该模式本身并不了解拍号）。但如果你以 120 BPM 的速度演奏“玛丽有只小羊羔”模式，且使用的最小音符是四分音符，那么就可以计算出每个模式位置的确切时间间隔。

当然，现在设想一段使用了十六分音符的乐曲。每次需要一个全音符时，输入都会非常痛苦（`"60 = = = = = = = = = = = = = = ="`）。不过，通过对解析器进行一些修改，你可以增加使用时长前缀的能力。

考虑以下映射关系：

```
times = {
  's' => 1,
  'e' => 2,
  'de' => 3,
  'q' => 4,
  'dq' => 6,
  'h' => 8,
  'dh' => 12,
  'w' => 16,
  'dw' => 24,
}
```

一个中央 C 的十六分音符将写为 `'s60'` 或 `'sc5'`，而一个全音符则写为 `'w60'`。一个附点四分音符为 `'dq60'`。那和弦怎么办呢？显然，你可以同时运行多个模式。

```
p1 = ExtendedPattern.new('c5')
p2 = ExtendedPattern.new('e5')
p3 = ExtendedPattern.new('g5')
```

另一种方法是使用 `+` 符号连接应同时演奏的音符。

本章中你不会实现 `ExtendedPattern` 类，但如果原始的 `Pattern` 类限制过多，且你希望自行探索，那么这些特性都值得考虑。这种控制级别能让你更贴近复杂作曲所需的表达层次。

## 保存你的音乐

与 MIDI 音乐接口配套的还有一个相应的文件格式。该文件格式与 MIDI 连线协议非常相似，并附加了一些扩展。但你无需担心格式细节，只需使用优秀的 Ruby `midilib` 库即可。通过以下命令可以从 RubyGems 轻松安装 `midilib` 库：`gem install midilib`

你将要实现一个名为 `FileMIDI` 的替代类，以便在需要保存作品时替换 `LiveMIDI` 接口。`FileMIDI` 将使用 `midilib` MIDI 模块中的类。你的 `initialize` 方法如下所示：

```
class FileMIDI
  attr_reader :interval

  def initialize(bpm)
    @bpm = bpm
    @interval = 60.0 / bpm
    @base = Time.now.to_f
    @seq = MIDI::Sequence.new
    header_track = MIDI::Track.new(@seq)
    @seq.tracks << header_track
    header_track.events << MIDI::Tempo.new(MIDI::Tempo.bpm_to_mpq(@bpm))
    @tracks = []
    @last = []
  end
end
```

首先设置一个包含一个 `Track` 的简单 MIDI `Sequence`。你需要为该 `Track` 设置 `Tempo` 并调用父类的 `initialize` 方法，但与 `LiveMIDI` 类不同，你无需实例化 `Timer`。

`note_off` 消息无需按实际时间传递；只需将其写入 `midilib` 的序列中，库会自动进行适当的交错处理。当然，由于时序处理方式的原因，你仍然无法比实时更快地生成 MIDI 文件。

`program_change` 方法有点意思。每次调用该方法时，你都会创建一个新的 `Track`，向其写入 `program_change` 方法，将 `Track` 添加到 `Sequence`，然后将其存储在一个按通道索引的数组中。当需要播放音符时，可以通过查找数组来获取指定通道的正确轨道。所有轨道最终都会被写入。

```
class FileMIDI
  def new_track(channel)
    track = MIDILIB::Track.new(@seq)
    @tracks[channel] = track
    @seq.tracks << track
    return track
  end

  def program_change(channel, preset)
    track = new_track(channel)
  end
end
```



