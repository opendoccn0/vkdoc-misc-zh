# 12. 融会贯通：开发一个更大的 Ruby 应用程序

在本章中，我们将不再聚焦于 Ruby 的个别特性，而是运用你迄今为止掌握的绝大部分知识来开发一个完整的程序。我们将重点关注开发程序时的结构性问题，并探讨一个灵活的结构如何从长远来看让你和其他开发者受益。

在阅读本章时，需要牢记的一点是，程序本身并不如开发过程中所使用的概念重要。我们将快速（且相对浅显地）涵盖与你未来大部分开发工作相关的多个领域，例如测试和基本重构。

## 让我们构建一个机器人（Bot）

在写任何代码之前，我们先来看看要构建什么、为什么要构建它，以及我们将如何构建它。

### 什么是机器人（Bot）？

在本章中，我们将构建一个机器人。不是《迷失太空》里的那种科幻机器人，而是一个能与我们对话的计算机程序。这类程序通常被称为*机器人*或*聊天机器人*。如今，很多不同的软件和工具中都包含了聊天机器人。你可以向它们询问礼物创意和电影放映时间。简而言之，这有点像和客服人员交谈，只不过这个代理是完全自动化的。

你可能对你电脑上的聊天机器人很熟悉。微软 Office 曾经默认启用“Clippy”助手，许多网站也使用自动化聊天机器人，试图降低支持成本并（据称）改善用户体验。

聊天机器人的历史可以追溯到 20 世纪 60 年代，当时麻省理工学院的计算机科学家约瑟夫·维森鲍姆开发了一个名为 ELIZA 的机器人。它最终变得非常流行，以至于在 20 世纪 80 年代和 90 年代，大多数计算机用户都通过当时流行的各种“与你的电脑对话”类型的程序，以这样或那样的形式接触到它。

你与 ELIZA 型聊天机器人的对话可能不会让你惊叹，但确实很有趣，如图 12-1 所示。ELIZA 聊天机器人使用的通用机制是提取你说的话，并将其转换成一个陈述或反问抛给你。例如，如果你说“我很无聊”，ELIZA 可能会回答“你无聊多久了？”或“你为什么无聊？”这种将用户的输入反弹回去的形式，听起来似乎很粗糙，但人们常常仅仅因为其反射特性而误以为他们正在与一个更智能的东西交谈（这被称为*ELIZA 效应*）。

![../images/340896_4_En_12_Chapter/340896_4_En_12_Fig1_HTML.jpg](img/340896_4_En_12_Fig1_HTML.jpg)

**图 12-1** 与在线 ELIZA 机器人的一次对话演示

我们的机器人不会和 ELIZA 完全一样——也就是说，它不会是 ELIZA 的*克隆*——但会共享一些相同的特性并使用一些类似的技术。我们还会探讨如何为我们的机器人扩展其他功能。

**注意** 如果你想了解或尝试一些托管在互联网上的 ELIZA 版本，请访问 `https://en.wikipedia.org/wiki/ELIZA`。

### 为什么要构建一个机器人（Bot）？

开发一个聊天机器人的好处在于，它可以简单到你想要的任何程度，也可以复杂到你想要的任何程度。在本章末尾，我们将探讨扩展机器人的方法，但其初始结构是非常简单的。

你将使用本书迄今为止介绍的大部分技术来构建你的机器人。你会做一些测试和文档编写，也会使用类（`classes`）和复杂的数据结构。你还会使用文件来存储机器人使用的信息，并研究如何通过 HTTP 服务器和 CGI 脚本使你的机器人对公众可用。这个项目还要求你大量使用字符串和列表相关的函数，以及比较逻辑。这些都是你在大型开发项目中可能用到的，而且由于 Ruby 是一种特别擅长文本处理的语言，这个项目非常适合展示 Ruby 的优势。

一个聊天机器人也允许你享受乐趣并进行实验。例如，开发一个联系人信息管理工具就没那么有趣了，即使这样的系统会使用与你的机器人类似的技术。你仍然可以实施测试、文档、类和存储系统，但最终你会得到一个有趣的成果，并且可以无限地扩展和改进它。

### 如何构建？

本章的主要关注点是让你机器人中的每个功能片段彼此保持松散耦合。如果你计划在未来扩展某些类型的应用程序，这是一个重要的设计决策。这个机器人的规划是让它尽可能易于扩展或修改，使你能够自定义它、添加功能，并让它成为你的专属机器人。

就聊天机器人的一般操作而言，你的机器人将存在于一个类中，这样通过创建新的实例就可以轻松复制机器人。当你创建机器人时，除了类中包含的逻辑外，它将是“空白”的，你将传入一个特殊的数据文件来赋予它一组知识和一组在与用户对话时可以使用的响应。用户输入将通过键盘进行，但输入机制将保持足够的灵活性，以便机器人可以轻松地用于网站或其他场景。

你的机器人一开始只有少数几个公共方法。它需要能够将其数据文件加载到内存中，接收用户的输入，然后返回响应。在幕后，机器人需要解析用户“说”的内容，并能够构建出一个连贯的回复。因此，第一步是开始处理语言并识别单词。

## 创建一个简单的文本处理库

要处理像“我很无聊”这样的输入并产生像“你无聊多久了？”这样的回复，需要经历几个阶段。首先是执行一些*预处理*——即让文本更易于解析的任务——比如清理文本，将“Im”展开为“I am”，将“youre”展开为“you are”等等。接下来，你将输入拆分成句子和单词，选择最合适的句子进行回复，最后从你的数据文件中查找与输入匹配的回复。

其中一些语言处理任务具有足够的通用性，可能在其它应用中也有用，因此你将为此开发一个基础库。这将使你的机器人代码更简洁，并在需要时为你提供一个可用于其他应用的库。特定于机器人的逻辑和方法可以放在机器人的源代码中，而执行文本操作的通用方法则可以放入库中。

本节将介绍如何开发一个简单的库，包括测试和文档。

### 构建 WordPlay 库

你将把你的文本操作和处理库命名为 `WordPlay`，所以创建一个名为 `wordplay.rb` 的文件，其中包含一个基本类：

```ruby
class WordPlay
end
```

现在你已经设置好了库的主文件，接下来将实现一些你知道机器人需要、但具有合理应用程序无关性的文本操作和处理功能。（我在第 6 章详细介绍了类的构建。）

#### 将文本分割成句子

你的机器人，像大多数其他机器人一样，只对单个句子的输入感兴趣。因此，只接受每行输入的第一个句子是很重要的。不过，与其专门提取第一个句子，不如将输入分割成句子，然后选择第一个。这样做的目的是拥有一个通用的句子分割方法，而不是为每种情况创建独特的解决方案。

你将在 Ruby 的 `String` 类上创建一个 `sentences` 方法，以使生成的代码更简洁。你也可以在 `WordPlay` 类中创建一个类方法，并像 `WordPlay.sentences(our_input)` 这样使用，但这不如 `our_input.sentences`（其中 `sentences` 是 `String` 类的一个方法）那么直观和面向对象：

```ruby
class String
  def sentences
    gsub(/\n|\r/, ' ').split(/\.\s*/)
  end
end
```

**注意** 上面的 `sentences` 方法只根据句点后跟空白来将文本分割成句子。更精确的技术可以处理其他标点符号（例如问号和分号）。

你可以轻松测试它：

```ruby
p %q{Hello. This is a test of
basic sentence splitting. It
even works over multiple lines.}.sentences
```

输出：

```ruby
["Hello", "This is a test of basic sentence splitting", "It even works over multiple lines"]
```

#### 将句子分割成单词

你还需要你的库能够将句子分割成单词。与 `sentences` 方法类似，给 `String` 类添加一个 `words` 方法：

```ruby
class String
  def words
    scan(/\w[\w\'\-]*/)
  end
end

p "This is a test of words' capabilities".words
```

输出：

```ruby
["This", "is", "a", "test", "of", "words'", "capabilities"]
```

你可以结合 `sentences` 来测试 `words`：

```ruby
p %q{Hello. This is a test of
basic sentence splitting. It
even works over multiple lines}.sentences[1].words[3]
```

输出：

```ruby
test
```

这个测试通过 `sentences[1]` 选出第二个句子，然后通过 `words[3]` 选出第四个单词——记住，数组是从零开始索引的。（本节介绍的分割技术在第 3 章中也有解释。）

#### 单词匹配

你可以使用这些新方法，结合现有的数组方法，来提取包含特定单词的句子，如下例所示：

```ruby
hot_words = %w{test ruby great}
my_string = "This is a test. Dull sentence here. Ruby is great. So is cake."
t = my_string.sentences.find_all do |s|
  s.downcase.words.any? { |word| hot_words.include?(word) }
end
p t.to_a
```

输出：

```ruby
["This is a test", "Ruby is great"]
```

在这个例子中，你定义了三个想要在句子中查找的“热门”单词，然后检查 `my_string` 中的句子，查找任何包含你热门单词之一的句子。具体做法是检查句子中的每个单词是否也包含在 `hot_words` 数组中。

有经验的读者可能会想，这种情况能不能用正则表达式？当然可以，但这里我们侧重于使用清晰且易于扩展和调整的列表逻辑。如果你愿意，你还可以利用单词数组的长度与移除热门单词后的单词数组的长度之差，来按匹配热门单词的数量对句子进行排序。如果你决定调整你的机器人（或任何使用 `WordPlay` 的其他软件）以选出并处理*最重要*的句子（而不仅仅是第一个句子），这将很有用。例如：

```ruby
class WordPlay
  def self.best_sentence(sentences, desired_words)
    ranked_sentences = sentences.sort_by do |s|
      s.words.length - (s.downcase.words - desired_words).length
    end
    ranked_sentences.last
  end
end

puts WordPlay.best_sentence(my_string.sentences, hot_words)
```

输出：

```ruby
Ruby is great
```

这个类方法接受一个句子数组和一个“期望单词”数组作为参数。接着，它根据每个句子与期望单词列表的单词数量差异对句子进行排序。如果差异很大，那么该句子中必然包含很多期望单词。在 `best_sentence` 方法的末尾，返回匹配单词数量最多的那个句子。

#### 切换主格和宾格代词

切换代词是指交换“you”和“I”、“I”和“you”、“my”和“your”、“your”和“my”。这个简单的修改使得句子很容易被用作回复。考虑一下，如果你只是通过切换用户输入中的代词来反射输入的内容，会发生什么。表 12-1 展示了一些例子。

**表 12-1** 输入与潜在回复的配对

| 输入 | 回复 |
| --- | --- |
| My cat is sick. | Your cat is sick. |
| I hate my car. | You hate your car. |
| You are an awful bot. | I are an awful bot. |

这些并非复杂的对话，但前两个回复是有效的英语，也是你的机器人可以使用的那种回复。第三个回复凸显出，当使用“I”和“you”时，你还需要注意将“am”变为“are”，反之亦然。

你将把基本的代词切换功能作为一个类方法添加到 `WordPlay` 类中。由于这个功能不会与其他方法链式调用，也不需要特别简洁，你可以将其放入 `WordPlay` 类中，而不是继续往 `String` 类中添加更多方法：

```ruby
def self.switch_pronouns(text)
  text.gsub(/\b(I am|You are|I|You|Your|My)\b/i) do |pronoun|
    case pronoun.downcase
    when "i"
      "you"
    when "you"
      "I"
    when "i am"
      "you are"
    when "you are"
      "i am"
    when "your"
      "my"
    when "my"
      "your"
    end
  end
end
```

这个方法接受任何作为字符串提供的文本，并对每个出现的“I am”、“you are”、“I”、“you”、“your”或“my”进行替换。接着，使用 `case` 结构将每个代词替换为其对应的代词。（你第一次使用 `case/when` 语法是在第 3 章，那里也有关于其工作原理的更深入解释。）

这样进行替换的原因是为了确保每个代词只被修改一次。如果你连续使用四个 `gsub` 来将所有“I”改为“you”，所有“you”改为“I”，等等，那么前一个 `gsub` 所做的修改会被后一个覆盖。因此，重要的是使用一个 `gsub` 逐个代词地扫描输入，而不是连续进行几次全覆盖替换。

如果你使用 *irb* 并引入 `WordPlay` 库，可以快速检查结果：

```ruby
WordPlay.switch_pronouns("Your cat is fighting with my cat")
# => "my cat is fighting with your cat"
WordPlay.switch_pronouns("You are my robot")
# => "i am your robot"
```

不过，很容易就能找到一个例外情况：

```ruby
WordPlay.switch_pronouns("I gave you life")
# => "you gave I life"
```

当“you”或“I”在句子中充当*宾语*而非*主语*时，“you”应变成“me”，“me”应变成“you”；而当它们在句子中作*主语*时，“I”变成“you”，“you”变成“I”。

为了避免进行复杂的句子分析来确定哪个是主语、哪个是宾语，我们可以假设：任何不在句子开头的“you”引用都是宾语，应变为“me”；如果“you”在句子开头，则假定它是主语，使用“I”代替。这个新规则使你的方法略有改变：

```ruby
def self.switch_pronouns(text)
  text.gsub(/\b(I am|You are|I|You|Me|Your|My)\b/i) do |pronoun|
    case pronoun.downcase
    when "i"
      "you"
    when "you"
      "me"
    when "me"
      "you"
    when "i am"
      "you are"
    when "you are"
      "i am"
    when "your"
      "my"
    when "my"
      "your"
    end
  end.sub(/^me\b/i, 'i')
end
```

你在这个 `case` 中所做的，表面上看有点奇怪。你让 `switch_pronouns` 先处理代词，然后当它在句子开头将“you”改为“me”时，再通过链式调用的 `sub` 将“me”更正为“I”。

让我们测试一下：

```ruby
WordPlay.switch_pronouns('Your cat is fighting with my cat')
# => "my cat is fighting with your cat"
WordPlay.switch_pronouns('My cat is fighting with you')
# => "your cat is fighting with me"
WordPlay.switch_pronouns('You are my robot')
# => "i am your robot"
WordPlay.switch_pronouns('I gave you hope')
# => "you gave me hope"
WordPlay.switch_pronouns('You gave me hope')
# => "i gave you hope"
```

成功了！

如果你有幽默感，单凭这个方法就能创建一个极其恼人的机器人。想想这个基本例子：

```ruby
while input = gets
  puts '>> ' + WordPlay.switch_pronouns(input).chomp + '?'
end
```

交互示例：

```
I am ready to talk
>> you are ready to talk?
yes
>> yes?
You are a dumb computer
>> i am a dumb computer?
```

显然，我们还有很多工作要做！

### 测试库

在构建较大的应用程序或供其他应用程序依赖的库时，确保所有内容都经过充分测试非常重要。在第 8 章中，我们了解了如何使用 Ruby 的单元测试功能进行简单的测试。你可以使用同样的方法来测试 `WordPlay`。确保已安装 `Minitest` gem。如果需要帮助，请回顾第 8 章。

你将使用与第 8 章相同的过程。在与 `wordplay.rb` 相同的目录下创建一个名为 `test_wordplay.rb` 的文件，并实现以下基本结构：

```
require 'minitest/autorun'
require_relative 'wordplay'

class TestWordPlay < Minitest::Test
end
```

现在让我们编写一些测试。

#### 测试句子分割

要向 `test_wordplay.rb` 中添加一组组测试断言，你可以简单地创建以 `test_` 开头的方法。创建一个测试句子分割的简单测试方法很容易：

```
def test_sentences
  assert_equal(["a", "b", "c d", "e f g"], "a. b. c d. e f g.".sentences)
  test_text = %q{Hello. This is a test
of sentence separation. This is the end
of the test.}
  assert_equal("This is the end of the test", test_text.sentences[2])
end
```

第一个断言测试虚拟句子 `"a. b. c d. e f g."` 是否被成功分割成各个“句子”。第二个断言使用一个更长的预定义文本字符串，并确保第三个句子被正确识别出来。

**注意** 理想情况下，你会扩展这组基本的断言，添加更多测试来处理更复杂的情况，例如以多个句点、逗号和其他特殊情况结尾的句子。由于这些额外的测试不会演示任何进一步的 Ruby 功能，所以这里不进行介绍，但你可以随意尝试！

#### 测试单词分割

测试 `words` 方法是否正常工作甚至比测试 `sentences` 更容易：

```
def test_words
  assert_equal(%w{this is a test}, "this is a test".words)
  assert_equal(%w{these are mostly words}, "these are, mostly, words".words)
end
```

这些断言很简单。你将句子分割成单词，并与预定义的单词数组进行比较。断言通过。

这突显了为什么测试优先开发可能是一个好主意。很容易看出如何*先*开发这些测试，然后通过测试的通过或失败来判断你是否正确实现了 `words` 方法。这是一个高级编程概念，但如果这种方式对你来说“很契合”，那么值得记住。

#### 测试最佳句子选择

你还需要测试你的 `WordPlay.best_sentence` 方法，因为你的机器人将使用它从用户输入中选择包含最有趣关键词的句子：

```
def test_sentence_choice
  assert_equal('This is a great test',
    WordPlay.best_sentence(['This is a test',
                           'This is another test',
                           'This is a great test'],
                          %w{test great this}))
  assert_equal('This is a great test',
    WordPlay.best_sentence(['This is a great test'],
                          %w{still the best}))
end
```

这个测试方法执行一个简单的断言：从三个选项中正确选择出句子。向 `WordPlay.best_sentence` 提供了三个句子，以及期望的关键词“test”、“great”和“this”。因此，第三个句子应该是最佳匹配。第二个断言确保即使没有匹配项，`WordPlay.best_sentence` 也会返回一个句子，因为在这种情况下，*任何*句子都是“最佳”匹配。

#### 测试代词切换

在开发 `switch_pronouns` 方法时，你使用了一些模糊的语法规则，因此测试对于确保这些规则（对于基本句子）是鲁棒的至关重要：

```
def test_basic_pronouns
  assert_equal("i am a robot", WordPlay.switch_pronouns("you are a robot"))
  assert_equal("you are a person", WordPlay.switch_pronouns("i am a person"))
  assert_equal("i love you", WordPlay.switch_pronouns("you love me"))
end
```

这些基本断言证明“you are”、“I am”、“you”和“me”这些短语被正确切换了。

你也可以创建另一个独立的测试方法来执行一些更复杂的断言：

```
def test_mixed_pronouns
  assert_equal("you gave me life", WordPlay.switch_pronouns("i gave you life"))
  assert_equal("i am not what you are", WordPlay.switch_pronouns("you are not what i am"))
  assert_equal("i annoy your dog", WordPlay.switch_pronouns("you annoy my dog"))
end
```

这些例子更复杂，但证明 `switch_pronouns` 可以处理一些包含多个代词的更复杂情况。

你可以构建导致 `switch_pronouns` 失败的测试：

```
def test_complex_pronouns
  assert_equal("yes, i rule", WordPlay.switch_pronouns("yes, you rule"))
  assert_equal("why do i cry", WordPlay.switch_pronouns("why do you cry"))
end
```

这两个测试都失败了，因为它们绕过了你用来确保“you”在正确情况下被翻译为“me”和“I”的技巧。在这些情况下，它们应该变成“I”，但因为“I”不在句子开头，它们反而变成了“me”。值得注意的是，基本的陈述句通常能正常工作，而疑问句或更复杂的句子可能会失败。然而，对于你的机器人的目的来说，基本的替换就足够了，你可以移除这些测试。

如果你专注于生成一个精确的语言处理器，你可以使用这样的测试来指导你的开发，并且在为你自己的项目开发处理类似*边界情况*的库时，你很可能会使用这种技术。

### WordPlay 的源代码

你初具雏形的 WordPlay 库暂时完成了，现在你可以利用它的特性让你的机器人源代码更简单、更易读。接下来，我将按原样呈现库的源代码及其关联的单元测试文件。作为补充，代码在每类及每个方法定义之前都包含了注释，这样你就可以使用 RDoc 生成 HTML 文档文件，正如第 8 章所介绍的。

**注意** 请记住，本书的源代码可在 `www.apress.com` 的源代码区域找到，因此不必直接从书中键入代码。

#### wordplay.rb

以下是 `WordPlay` 库的代码：

```
class String
  def sentences
    self.gsub(/\n|\r/, ' ').split(/\.\s*/)
  end

  def words
    self.scan(/\w[\w\'\-]*/)
  end
end

class WordPlay
  def self.switch_pronouns(text)
    text.gsub(/\b(I am|You are|I|You|Me|Your|My)\b/i) do |pronoun|
      case pronoun.downcase
      when "i"
        "you"
      when "you"
        "me"
      when "me"
        "you"
      when "i am"
        "you are"
      when "you are"
        "i am"
      when "your"
        "my"
      when "my"
        "your"
      end
    end.sub(/^me\b/i, 'i')
  end

  def self.best_sentence(sentences, desired_words)
    ranked_sentences = sentences.sort_by do |s|
      s.words.length - (s.downcase.words - desired_words).length
    end
    ranked_sentences.last
  end
end
```

#### test_wordplay.rb

以下是与 `WordPlay` 库关联的测试套件：

```
require 'minitest/autorun'
require_relative 'wordplay'
```