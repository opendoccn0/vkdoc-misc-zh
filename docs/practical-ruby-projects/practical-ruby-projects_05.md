# 排版后的文档

你可以通过为 `LiveMIDI` 的 `@timer` 实例变量设计一个访问器来解决这个问题。然后，在 `Metronome` 内部，你可以通过该定时器来调度事件。但这是对抽象概念的严重破坏。更关键的是，如果你有多个 `LiveMIDI` 接口实例在同时运行，该怎么办？

与其那样做，不如让我们直接修改 `Timer` 类本身。我们提供一种方法，让所有人都能轻松地共享 `Timer` 实例。你将添加一个 `get` 类方法，该方法在可行时返回一个共享的 `Timer` 实例（这就是单例设计模式，所有模式中最受诟病的一种）。

但是，等等！如果你的 `Timer` 实例想使用不同的时间间隔该怎么办？如果这段代码真的足够智能，你本应找到最小公倍数，然后动态修改正在运行的 `Timer` 的时间间隔。与其这样做，为什么不让使用相同时间间隔的 `Timer` 实例共享呢？

```
class Timer

  def self.get(interval)
    @timers ||= {}
    return @timers[interval] if @timers[interval]
    return @timers[interval] = self.new(interval)
  end

end
```

使用这种方法，不同时间间隔的 `Timer` 实例不会同步它们的启动时间，因此，确保你使用的所有 `Timer` 实例都具有相同的时间间隔（这样最终只会创建一个实例）是一个很好的理由。

你的 `LiveMIDI` 和 `Metronome` 类可以按如下方式修改，以利用这个类方法：

```
class LiveMIDI

  def initialize(bpm=120)
    @interval = 60.0 / bpm
    @timer = Timer.get(@interval/10)
    open
  end

end
```

```
class Metronome

  def initialize(bpm)
    @midi = LiveMIDI.new
    @midi.program_change(0, 115)
    @interval = 60.0 / bpm
    @timer = Timer.get(@interval/10)
    now = Time.now.to_f
    register_next_bang(now)
  end

end
```

现在你的 Ruby 要做的工作就减少了。

## 作曲（Composing）

坏消息是，尽管计算机是作曲的强大工具，但它们无法教授音乐理论（我也教不了）。如果你感兴趣，大多数社区学院确实提供音乐课程。但即使你不是专家，你仍然可以享受用计算机音乐创作的乐趣，尤其是当 Ruby 参与其中时！

## 记谱法（Notation）

每个行业都有自己的行话和简写表示法。音乐有一套非常全面和标准的表示法。不幸的是，乐谱主要是视觉性的。

幸运的是，许多人已经想出了用纯 ASCII 文本（也就是你编写代码的那种文本）来表示音符的方法。具体细节略有不同，但理念是相同的。为了简化工作，你将在这里构建自己的系统。我将在标题为“模式进阶”的章节中详细讨论一个全面的解决方案可能是什么样子，但让我们先从一个简单的模式系统开始。

### 模式（Patterns）

模式使用连续的字符来表示事件。模式非常适合用于鼓声，但也可以用于各种场景。请考虑以下示例：

```
Kick:  *---**--
Snare: --*---*-
```

你很快就能听到这个模式，它应该能让你立刻联想到许多流行歌曲。但通过视觉，你也能立即理解鼓点的节奏和关系。为了将它们转化为模式，你需要将字符串拆分开。让我们先把字符串分解成单个字符：

```
class Pattern

  def parse(string)
    characters = string.split(//)
    no_spaces = characters.grep(/\S/)
    return no_spaces.map do |char|
      case char
      when /-/ then nil
      when /\D/ then 0
      else char.to_i
      end
    end
  end

end
```

快速演示一下。

```
p = Pattern.new
p.parse('*---**--')  ➤  [0, nil, nil, nil, 0, 0, nil, nil]
```

那么，最后的那个 `char.to_i` 是做什么用的呢？请考虑下面的例子：

```
p.parse('0---12--')  ➤  [0, nil, nil, nil, 1, 2, nil, nil]
```

有趣之处在于，这种模式不仅可以表示开（`*`）或关（`-`）。通过允许使用数字，你还可以表示音符。我将在接下来的几段中回到这一点，但让我们先让 `Pattern` 类可用起来。



`parse`方法将被设为私有方法，因为它只是构造函数的辅助方法。

构造函数主要功能是保存生成的列表。

```ruby
class Pattern
  def initialize(base, string)
    @base = base
    @seq = parse(string)
  end
end
```

关于`@base`变量的作用，下一个方法会解释得更清楚。

```ruby
class Pattern
  def [](index)
    [value = @seq[index % @seq.size]](mailto:@seq.size)
    return nil if value.nil?
    return @base + value
  end
end
```

**提示**：拥有`[]`方法后，即可使用与数组和哈希相同的语法对实例进行索引。

创建序列后，可以进行索引访问，获得序列中的某个数字加上创建序列时使用的基值（`nil`保持不变）。这样，可以使用简单的开/关表示法，通过以下两种方式之一来表示单个鼓的节奏型：

```ruby
beat_using_symbols = Pattern.new(36, '*--- **--')
beat_using_zeroes = Pattern.new(36, '0--- 00--')
```

两种方式表示相同的节奏型，只要它们最终通过映射到鼓的通道播放，并且其中`36`是有效音符（例如底鼓），就能听到所需的声音。由于使用序列长度对索引取模，随着索引递增，节奏型会循环重复。当然，还需要能够获取节奏型的长度。

```ruby
class Pattern
  def size
    return @seq.size
  end
end
```

节奏型不仅适用于鼓。按照当前的实现方式，节奏型可以包含多个音符。

```ruby
Pattern.new(60, '4202 444- 222- 477-') ➤ [4, 2, 0, 2, 4, 4, 4, nil, 2, 2, 2, nil, 4, 7, 7, nil]
```

能认出这是《玛丽有只小羊羔》吗？这种表示方式看起来有些不同。当然，肯定不希望最后三个小节的末尾出现空白间隙，而是希望第三拍的音符为二分音符，持续两拍。如果愿意牺牲一些简洁性，可以在`Pattern`类中添加时值概念。

从现在开始，序列的每个位置将包含一对值：第一个是音符编号，第二个是音符时值。时值以节奏型插槽为单位表示，而非原始时间，因为`Pattern`类中没有实时概念。

```ruby
class Pattern
  def parse(string)
    characters = string.split(//)
    no_spaces = characters.grep(/\S/)
    return build(no_spaces)
  end

  def build(list)
    return [] if list.empty?
    duration = 1 + run_length(list.rest)
    value = case list.first
            when /-|=/ then nil
            when /\D/ then 0
            else list.first.to_i
            end
    return [[value, duration]] + build(list.rest)
  end

  def run_length(list)
    return 0 if list.empty?
    return 0 if list.first != "="
    return 1 + run_length(list.rest)
  end
end
```

在讨论新的`parse`方法之前，先考虑在`Array`实例上使用的`rest`方法。这个方法并非标准 Ruby 的一部分（尽管它很好地补充了`first`方法，返回除第一个元素外的所有元素）。本书将会一直使用它，请将以下定义保存在方便的位置：

```ruby
module Enumerable
  def rest
    return [] if empty?
    self[1..-1]
  end
end
```

在`Enumerable`模块（所有通用集合方法的所在地）中定义它，意味着任何混入了`Enumerable`的集合类型都将免费获得`rest`方法。

回到新的`parse`方法。现在，音符可以通过紧随其后的等号（`=`）来延长。为了清晰起见，这是排他性的（不能在一个音符之上延长另一个音符）。任何解释从节奏型返回值的代码现在都需要记得使用时值。以下是现在如何编写《玛丽有只小羊羔》：

```ruby
Pattern.new(60, '4202 444= 222= 000=')
```

为什么选择`=`？没有特别好的理由。句点（`.`）或加号（`+`）可能也是不错的选择，但两者在传统乐理中已有含义，因此选择中性字符似乎更好。可以随意使用对你最有意义的符号。

还需要更改`[]`方法添加基音值的方式：

```ruby
class Pattern
  def [](index)
    [value, duration = @seq[index % @seq.size]](mailto:@seq.size)
    return value, duration if value.nil?
    return @base + value, duration
  end
end
```

**播放歌曲**

好了，播放节奏型需要什么？

```ruby
class SongPlayer
  def initialize(player, bpm, pattern)
    @player = player
    @interval = 60.0 / bpm
    @pattern = Pattern.new(60, pattern)
    @timer = Timer.new(@interval / 10)
    @count = 0
    play(Time.now.to_f)
  end

  def play(time)
    note, duration = @pattern[@count]
    @count += 1
    return if @count >= @pattern.size
    length = @interval * duration - (@interval * 0.10)
    @player.play(0, note, length) unless note.nil?
    @timer.at(time + @interval) {|at| play(at) }
  end
end
```

当播放超过节奏型长度时，该类停止播放；当播放音符时，会在下一个音符之前提前一点停止当前音符（以帮助避免延迟的音符关闭消息可能关闭刚刚开始的音符）。那么节奏型呢？

```ruby
bpm = 120
midi = LiveMIDI.new(bpm)
SongPlayer.new(midi, bpm, "4202 444= 222= 477=")
sleep(10)
```

玛丽的羊羔！

**提示**：如果仍然听到节拍器示例中的木鱼声，可能需要重置 MIDI 合成器（`SimpleSynth`或`TiMidity`），或者至少将通道 0 改回钢琴。

**节奏敲击**

对这些节奏型的一个有趣修改（特别是当你演奏乐器并希望使用计算机进行伴奏时）是每次“敲击”时播放音符，而不是将音符链接到某个无情的计时器。

通过合适的粘合代码，可以使用 MIDI 键盘（一种发送 MIDI 消息的钢琴式键盘）或踏板来提供敲击；但现在尽量保持简单，仅使用回车键。每次敲击回车键，代码将播放序列中的下一个音符。不需要操心每分钟节拍数的度量，因为用户将自行提供节奏。相反，构造函数通过参数指定激活音符的播放时长（与 BPM 类似，但并不完全相同）。

```ruby
class Tapper
  def initialize(player, length, base, pattern)
    @player = player
    @length = length
    @pattern = Pattern.new(base, pattern)
    @count = 0
  end

  def run
    while true
      STDIN.gets
      note, duration = @pattern[@count]
      @player.play(0, note, @length * duration) if note
      @count += 1
    end
  end
end
```

很酷，现在可以一边演奏一边敲击了（当然，前提是你愿意把键盘放在地板上，在弹吉他时用脚踩它）。

```ruby
midi = LiveMIDI.new(120)
midi.program_change(0, 16)
t = Tapper.new(midi, 0.5, 60, "4202 444= 222= 477=")
t.run
```

**进一步探索节奏型**

诚然，目前构建的系统在某些方面有限制。它无法表示超过十个半音，连一个完整的八度都不到。如果需要更大的灵活性，可能需要使用空格分隔的节奏型格式。将`split`调用改为`/\s+/`即可实现切换。由于放弃了使用空格作为分隔符，可以将单个竖线符号（`|`）作为替代它的丢弃字符（当然，以下代码无法工作）。



