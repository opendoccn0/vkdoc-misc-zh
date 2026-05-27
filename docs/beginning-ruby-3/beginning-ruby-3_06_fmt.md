# 我们的应用：文本分析器

本章要开发的应用是一个文本分析器。你的 Ruby 代码将读取外部文件中的文本，对其进行各种模式分析和统计，最后向用户输出结果。这并非 3D 图形冒险游戏或花哨的网站，但文本处理程序是系统管理和大多数应用开发的基础工作。它们对于解析日志文件、处理网站用户提交的文本以及操作其他文本数据至关重要。

Ruby 凭借其正则表达式特性，以及 `scan` 和 `split` 的易用性，非常适合文本和文档分析，你将在本应用中大量使用这些功能。

**注意**：对于本应用，你将专注于快速且务实地实现功能，而不是构建复杂的面向对象结构、编写文档或测试方法。此项目的唯一目标是构建一个按顺序执行若干操作的简单脚本。关于面向对象及其在大型程序中的使用，我将在第 6 章深入介绍，而文档和测试将在第 8 章中讲解。

## 基本功能要求

你的文本分析器将提供以下基本统计信息：

*   字符数
*   字符数（不含空格）
*   行数
*   单词数
*   句子数
*   段落数
*   每句平均单词数
*   每段平均句子数

最后两项统计信息可以相互换算。也就是说，一旦你有了总单词数和总句子数，只需简单除法就能计算出每句的平均单词数。

## 构建基础应用

开始开发新程序时，思考关键步骤很有帮助。过去，人们通常绘制*流程图*来展示计算机程序的操作流程，但使用 Ruby 这类现代工具，你可以轻松实验、修改并保持敏捷性。让我们概述基本步骤如下：

1.  加载包含待分析文本或文档的文件。
2.  逐行加载文件时，统计行数（这样你就完成了一项统计）。
3.  将文本放入字符串中，测量其长度以获取字符数。
4.  暂时移除所有空白字符，测量结果字符串的长度，得到不含空格的字符数。
5.  分割出所有空白字符，找出单词数量。
6.  以句号分割，找出句子数量。
7.  以双换行符分割，找出段落数量。
8.  执行计算得出平均值。

新建一个空白的 Ruby 源文件，并将其保存为 `analyzer.rb` 到你的 Ruby 文件夹中。完成接下来几节的内容时，你就能将其填充完整。

## 获取测试文本

开始编码前，第一步是获取一些测试数据供分析器处理。《雾都孤儿》的第一章是理想的文本素材——既无版权问题又易于获取，且长度适中。你可以访问 [`https://raw.github.com/Apress/beginnning-ruby-4e/master/oliver.txt`](https://raw.github.com/Apress/beginnning-ruby-4e/master/oliver.txt) 复制文本并保存到本地文件。将文件保存在与 `example1.rb` 相同的文件夹中，命名为 `text.txt`。你的应用默认会从 `text.txt` 读取内容（尽管后续你会让它更动态化，能够接受其他数据源）。

**提示**：如果阅读时上述网页不可用，请用你喜欢的搜索引擎搜索 "twist workhouse rendered profound thingummy"（不含引号），你一定能找到。或者，使用你能获取的任何大段文本也行。

如果你使用*雾都孤儿*文本并希望结果与本章示例大致匹配，请确保只复制并粘贴包含以下两个片段之间（包含这两个片段）的文本：

```
Among other public buildings in a certain town, which for many
reasons it will be prudent to refrain from mentioning
```

和

```
Oliver cried lustily. If he could have known that he was an
orphan, left to the tender mercies of church-wardens and
overseers, perhaps he would have cried the louder.
```

## 加载文本文件并统计行数

现在开始编码！第一步是加载文件。Ruby 通过 `File` 类提供了一整套文件操作方法。其他语言可能让你在文件操作上大费周章，但 Ruby 的接口保持简单。以下是打开 `text.txt` 文件的代码：

```
File.open("text.txt").each { |line| puts line }
```

将这段代码输入 `analyzer.rb` 并运行。如果 `text.txt` 在当前目录中，结果将是整个文本文件内容在屏幕上飞速滚动。

你让 `File` 类打开 `text.txt`，然后就像操作数组一样，直接在文件上调用 `each` 方法，使每一行依次传递给内部代码块，`puts` 将行内容输出到屏幕。（在第 9 章中，你将更详细地了解文件访问和操作的工作方式，以及比本章使用的更健壮的技术！）

将代码修改为这样：

```
line_count = 0
File.open("text.txt").each { |line| line_count += 1 }
puts line_count
```

你初始化了 `line_count` 变量用于存储行数，然后打开文件并遍历每一行，每次将 `line_count` 加 1。完成后，将总数打印到屏幕（如果你使用*雾都孤儿*章节，大约为 119 行）。你得到了第一个统计量！

你已经统计了行数，但仍然无法访问文件内容来统计单词、段落、句子等。这很容易解决。让我们稍微修改代码，添加一个变量 `text`，在遍历过程中将所有行合并为一个整体：

```
text = ""
line_count = 0
File.open("text.txt").each do |line|
  line_count += 1
  text += line
end
puts "#{line_count} lines"
```

**注意**：请记住，对于单行代码块，使用 `{` 和 `}` 包裹是标准风格，但对于多行代码块，使用 `do` 和 `end` 是*首选做法*。

与之前的尝试相比，这段代码引入了 `text` 变量，并依次将每一行追加到其末尾。当文件遍历完成（即所有行都处理完毕）时，`text` 就包含了整个文件的内容，作为一个单一的字符串供你使用。

这是一种将文件读入单个字符串并统计行数的简洁方法，但 `File` 还有其他方法可以更快地读取文件。例如，你可以将前面的代码重写为：

```
lines = File.readlines("text.txt")
line_count = lines.size
text = lines.join
puts "#{line_count} lines"
```

更简单了！`File` 实现了一个 `readlines` 方法，可以逐行将整个文件读入数组。你可以利用它来统计行数，并将所有行合并成一个字符串。

### 统计字符数

第二项最容易统计的数据是文件中的字符数。由于你已经将整个文件内容存入 `text` 变量中，而 `text` 是一个字符串，因此可以使用所有字符串都提供的 `length` 方法来获取文件的精确大小，也就是字符数。

在 `analyzer.rb` 现有代码的末尾添加以下内容：

```
total_characters = text.length
puts "#{total_characters} characters"
```

如果你现在用《雾都孤儿》文本运行 `analyzer.rb`，会得到类似下面的输出：

```
119 lines
6289 characters
```

**注意**

如果结果与本章展示的*不完全一致*，不必担心。只要数值大致在相同范围内，就说明方向是正确的。

你想要的第二个与字符相关的统计结果是不包含空格的字符总数。如果你还记得第 3 章的内容，字符串有一个 `gsub` 方法，可以对字符串执行全局替换（类似于查找并替换），例如：

```
"this is a test".gsub(/t/, 'X')
Xhis is a XesX
```

你可以用同样的方式使用 `gsub` 从 `text` 字符串中移除空格，然后使用 `length` 方法获取新生成的“去空格”文本的长度。将以下代码添加到 `analyzer.rb` 中：

```
total_characters_nospaces = text.gsub(/\s+/, '').length
puts "#{total_characters_nospaces} characters excluding spaces"
```

如果此时用《雾都孤儿》文本运行 `analyzer.rb`，结果应该类似于以下内容：

```
119 lines
6289 characters
5142 characters (excluding spaces)
```

### 统计单词数

文字处理软件提供的一个常见功能是“单词计数器”。它所做的就是统计文档中或选中文本区域内完整单词的数量。这个信息对于确定文档打印后占用的页数很有用。许多作业也有对特定单词数的要求，因此了解一段文本中的单词数量无疑是很实用的。

你可以通过以下两种方式实现这个功能：

1.  使用 `scan` 统计连续字母组的数量，创建一个由这些组构成的数组，然后使用该数组的长度。
2.  按空白字符分割文本，然后使用 `split` 和 `size` 统计分割后的片段数量。

让我们逐一分析每种方法，看看哪一种最好。回想第 3 章的内容，`scan` 的工作原理是迭代遍历文本字符串，反复查找特定模式，例如：

```
puts "this is a test".scan(/\w/).join
thisisatest
```

在这个例子中，`scan` 在字符串中查找所有匹配 `\w` 的内容（`\w` 是一个特殊符号，代表所有字母数字字符及下划线），并将它们放入一个数组中，你将这些数组合并成一个字符串打印到屏幕上。

你也可以对字母数字字符组进行同样的操作。在第 3 章中，你学会了要匹配正则表达式中的多个字符，可以在字符后面加上 `+`。那么让我们再试一次：

```
puts "this is a test".scan(/\w+/).join('-')
this-is-a-test
```

这次，`scan` 查找了所有字母数字字符*组*，并将它们放入数组中，然后你用 `-` 作为分隔字符将这些数组合并成字符串。

要获取字符串中的单词数，你可以使用 `length` 或 `size` 数组方法来统计元素数量，而不是将它们合并：

```
puts "this is a test".scan(/\w+/).length
```

非常棒！那么 `split` 方法呢？

`split` 方法体现了 Ruby（以及一些其他语言，尤其是 Perl）的一个核心原则：*解决问题的方法不止一种！* 分析解决同一问题的不同方法是成为优秀程序员的关键，因为不同方法在效率上可能有所差异。

让我们按空格分割字符串，并获取结果数组的长度，如下所示：

```
puts "this is a test".split.length
```

实际上，*默认情况下*，`split` 会按空白字符分割（包括单个或多个空格、制表符、换行符等），这使得这段代码比 `scan` 方案更简短易读。

那么这两种方法有什么区别呢？简单来说，一种是在查找单词并将它们返回给你计数，另一种则是按分隔单词的空白字符分割字符串，然后告诉你字符串被分成了多少部分。有趣的是，这两种方法可能会产生不同的结果：

```
text = "First-class decisions require clear-headed thinking."
puts "Scan method: #{text.scan(/\w+/).length}"
puts "Split method: #{text.split.length}"
Scan method: 7
Split method: 5
```

有意思！`scan` 方法在查找所有字母数字字符块，确实，句子里有七个这样的块。然而，如果用空格分割，只有五个单词。原因在于带连字符的单词。连字符不属于“字母数字”，因此 `scan` 将“first”和“class”视为独立的单词。

回到 `analyzer.rb`，让我们应用在这里学到的知识。添加以下代码：

```
word_count = text.split.length
puts "#{word_count} words"
```

运行完整的 `analyzer.rb` 将得到以下结果：

```
119 lines
6289 characters
5142 characters (excluding spaces)
1111 words
```

### 统计句子和段落

一旦你理解了单词计数的逻辑，统计句子和段落就变得容易了。与按空白字符分割不同，句子和段落有不同的分割标准。

句子以句号、问号和感叹号结尾。它们也可以用破折号和其他标点符号分隔，但我们在这里不讨论这些罕见情况。分割很简单。你只需让 Ruby 将文本按三种字符类型中的任意一种进行分割，而不是只按一种字符类型分割，就像这样：

```
sentence_count = text.split(/\.|\?|!/).length
```

这里的正则表达式看起来有些奇怪，但句号、问号和感叹号清晰可见。让我们直接来看看这个正则表达式：

```
/\.|\?|!/
```

开头和结尾的斜杠是正则表达式的常用定界符，因此可以忽略它们。第一部分是 `\.`, 它表示句点。不能在句点前面不加反斜杠而直接使用 `.` 的原因是，在正则表达式中，`.` 表示“任意字符”（如第 3 章所述），所以它需要用反斜杠进行*转义*，以表明其自身是一个字面意义上的句点。这也解释了为什么问号要用反斜杠转义，因为在正则表达式中，问号通常表示“前一个字符出现零次或一次”——同样在第 3 章中介绍过。`!` 没有转义，因为它在正则表达式中没有其他含义。

管道符（`|` 字符）分隔了这三个主要字符，这意味着它们被分别处理，以便 `split` 能匹配其中任意一个。这使得 `split` 可以同时按句点、问号*和*感叹号进行分割。你可以像这样测试：

```
puts "Test code! It works. Does it? Yes.".split(/\.|\?|!/).length
```

段落也可以用正则表达式来分割。虽然像本书这样的印刷书籍中，段落之间通常没有任何间距，但在计算机上输入的段落通常是有间距的，因此你可以通过双换行符（由特殊组合 `\n\n` 表示——简单地说，就是两个连续的换行符）来分隔段落，例如：

```
text = %q{
This is a test of
paragraph one.
This is a test of
paragraph two.
This is a test of
paragraph three.
}
puts text.split(/\n\n/).length
```

让我们将这两个概念添加到 `analyzer.rb` 中：

```
paragraph_count = text.split(/\n\n/).length
puts "#{paragraph_count} paragraphs"
sentence_count = text.split(/\.|\?|!/).length
puts "#{sentence_count} sentences"
```

### 计算平均值

基础应用所需的最终统计信息是每个句子的平均单词数和每个段落的平均句子数。你已经在变量 `word_count`、`paragraph_count` 和 `sentence_count` 中获得了段落数、句子数和单词数，因此只需要进行基本的算术运算，就像这样：

```
puts "#{sentence_count / paragraph_count} sentences per paragraph (average)"
puts "#{word_count / sentence_count} words per sentence (average)"
```

这些计算非常简单，可以直接插入到输出命令中，而不需要预先计算。现在运行时，我们会看到这样的输出：

```
119 lines
6289 characters
5142 characters excluding spaces
1111 words
20 paragraphs
45 sentences
2 sentences per paragraph (average)
24 words per sentence (average)
```

**注意**

敏锐的读者会注意到，在前面的代码中，我们用整数除以整数——因此结果是整数除法——而没有先将数字转换为浮点数以获得精确的除法结果（回想一下第 2 章中，`10 / 3 == 3`，但 `10.0 / 3 == 3.3333333333333`）。在这个场景中，整数除法是可以的，因为比如说平均每个段落有 2.8 个句子，这样说意义不大——更合理的做法是直接看到“3”。

### 截至目前为止的源代码

在之前的步骤中，你一直在更新源代码，并且每次都把逻辑放在向用户显示结果的 `puts` 语句旁边。然而，对于基础应用的最终版本，将逻辑与展示稍微分离一些，并在将所有内容打印到屏幕之前将计算放在一个单独的代码块中，会让代码更加整洁。

逻辑上没有变化，但 `analyzer.rb` 的最终源代码看起来这样会更整洁一些：

```ruby
lines = File.readlines("text.txt")
line_count = lines.size
text = lines.join
word_count = text.split.length
character_count = text.length
character_count_nospaces = text.gsub(/\s+/, '').length
paragraph_count = text.split(/\n\n/).length
sentence_count = text.split(/\.|\?|!/).length
puts "#{line_count} lines"
puts "#{character_count} characters "
puts "#{character_count_nospaces} characters excluding spaces"
puts "#{word_count} words"
puts "#{paragraph_count} paragraphs"
puts "#{sentence_count} sentences"
puts "#{sentence_count / paragraph_count} sentences per paragraph (average)"
puts "#{word_count / sentence_count} words per sentence (average)"
```

运行时，结果将类似于：

```
1119 lines
6289 characters
5142 characters excluding spaces
1111 words
20 paragraphs
45 sentences
2 sentences per paragraph (average)
24 words per sentence (average)
```

如果你已经成功走到这一步，并且一切都能理解，那么恭喜你。接下来，我们来看看如何通过一些更有趣的统计数据来进一步扩展我们的应用。

## 增加额外功能

你的分析器具备一些基本功能，但并不是特别有趣。行数、段落数和单词数的统计是有用的，但借助 Ruby 的强大功能，你可以从文本中提取出更有趣得多的数据。唯一的限制是你的想象力，但在本节中，你将了解另外一些可以实现的功能，以及如何实现它们。

### “有用”词汇的占比

大多数书面材料，包括本书在内，都包含大量词汇。这些词汇虽然提供了上下文和结构，但并非直接有用或有趣。在上一句中，单词 `that`、`and`、`are` 和 `or` 并不特别引人关注，尽管如果没有它们，人类读者理解句意可能会更困难一些。

这些词汇通常被称为停用词，在负责分析和搜索文本的计算机系统中往往会被忽略，因为它们并不是大多数人可能搜索的词（例如，与名词相对而言）。谷歌就是一个完美的例子，它不希望存储那些占用空间且与搜索通常无关的信息。

> **注意**
> 关于停用词的更多信息，包括完整列表的链接，请访问 `https://en.wikipedia.org/wiki/Stop_words`。

可以说，更“有趣”的文本应该具有更低的停用词比例和更高的有用或有趣词汇比例。你可以轻松扩展你的应用程序，以计算所提供文本中非停用词的百分比。

第一步是建立一个停用词列表。有数百个可能的停用词，但你将从少数几个开始。让我们创建一个数组来容纳它们：

```ruby
stopwords = %w{the a by on for of are with just but and to the my I has some in}
```

这段代码的结果是将一个停用词数组赋值给 `stopwords` 变量。

> **提示**
> 在第 3 章中，你看到了像这样定义数组：`x = ['a', 'b', 'c']`。但是，与许多语言一样，Ruby 有一个快捷方式，可以用以字符串分隔的文本快速构建数组。这个片段可以缩短为等价的 `x = %w{a b c}`，正如前面停用词代码所示。

为了演示，让我们编写一个小型的独立程序来测试这个概念：

```ruby
text = %q{Los Angeles has some of the nicest weather in the country.}
stopwords = %w{the a by on for of are with just but and to the my in I has some}
words = text.scan(/\w+/)
keywords = words.select { |word| !stopwords.include?(word) }
puts keywords.join(' ')
```

当你运行这段代码时，你会得到以下结果：

```
Los Angeles nicest weather country
```

很酷，对吧？首先，你将一些文本放入程序中，然后放入停用词列表。接着，你从文本中获取所有单词到名为 `words` 的数组中。然后你进入了神奇的部分：

```ruby
keywords = words.select { |word| !stopwords.include?(word) }
```

这一行首先获取你的单词数组 `words`，然后使用一个代码块（就像你在第 3 章中使用的迭代器一样）调用 `select` 方法来处理每个单词。`select` 方法适用于所有数组和哈希，它会返回与该数组或哈希中与代码块中的表达式匹配的元素。

在这种情况下，代码块中的代码通过变量 `word` 获取每个单词，并向 `stopwords` 数组询问它是否包含任何等于 `word` 的元素。这就是 `stopwords.include?(word)` 的作用。

表达式前的感叹号 (`!`) 对表达式取反（感叹号否定任何 Ruby 表达式）。这么做的原因是你不想选择那些在 `stopwords` 数组中的单词。你想要选择那些不在其中的单词。

最后，你 `select` 出 `words` 中所有不包含在 `stopwords` 数组中的元素，并将它们赋值给 `keywords`。在理解这一点之前不要往下读，因为这种单行结构在 Ruby 编程中很常见。

之后，计算非停用词占所有单词的百分比需要使用一些基本的算术：

```ruby
((keywords.length.to_f / words.length.to_f) * 100).to_i
```

使用 `.to_f` 的原因是为了将长度视为浮点数，从而更精确地计算出百分比。当你计算出实际的百分比（基于 100）后，可以再次将其转换回整数。

下面来看看我们如何将这些概念与我们之前的其他程序片段结合起来：

```ruby
stopwords = %w{the a by on for of are with just but and to the my I has some in}
lines = File.readlines("text.txt")
line_count = lines.size
text = lines.join
# 统计单词、字符、段落和句子数量
word_count = text.split.length
character_count = text.length
character_count_nospaces = text.gsub(/\s+/, '').length
paragraph_count = text.split(/\n\n/).length
sentence_count = text.split(/\.|\?|!/).length
# 创建文本中非停用词的单词列表，
# 统计它们，并计算非停用词
# 占所有单词的百分比
all_words = text.scan(/\w+/)
good_words = all_words.reject{ |word| stopwords.include?(word) }
good_percentage = ((good_words.length.to_f / all_words.length.to_f) * 100).to_i
# 将分析结果返回给用户
puts "#{line_count} 行"
puts "#{character_count} 个字符"
puts "#{character_count_nospaces} 个字符（不含空格）"
puts "#{word_count} 个单词"
puts "#{sentence_count} 个句子"
puts "#{paragraph_count} 个段落"
puts "#{sentence_count / paragraph_count} 句每段落（平均）"
puts "#{word_count / sentence_count} 词每句子（平均）"
puts "#{good_percentage}% 的单词是非虚词"
```

结果如下：

```
119 行
6289 个字符
5142 个字符（不含空格）
1111 个单词
45 个句子
20 个段落
2 句每段落（平均）
24 词每句子（平均）
76% 的单词是非虚词
```

### 通过查找“有趣”的句子进行总结

Microsoft Word 等文字处理器通常具备摘要功能，能够从长篇文本中筛选出最佳句子，生成“一目了然”的摘要。多年来，生成摘要的机制变得愈发复杂，但开发自己的摘要器最简单的方法之一，就是扫描具有特定特征的句子。

一种技术是寻找长度适中且似乎包含名词的句子。极短的句子不太可能包含任何有用信息，而过长的句子则很可能不适合作为摘要。要可靠地识别名词，需要超出本书范围的复杂系统，因此你可以通过查找句子中能指示存在有用名词的词语来“取巧”，例如“is”和“are”（比如，“Noun is”，“Nouns are”，“There are *x* nouns”）。

假设你想舍弃三分之二的句子——最短的三分之一和最长各三分之一——留下理想长度的原始句子的中间三分之一，正好适合你的任务。

为了方便开发，让我们从头创建一个新程序，稍后再将逻辑迁移到主应用程序中。创建一个名为 `summarize.rb` 的新程序，并使用以下代码：

```ruby
text = %q{
Ruby is a great programming language. It is object oriented
and has many groovy features. Some people don't like it, but that's
not our problem! It's easy to learn. It's great. To learn more about Ruby,
visit the official Ruby website today.
}
sentences = text.gsub(/\s+/, ' ').strip.split(/\.|\?|!/)
sentences_sorted = sentences.sort_by { |sentence| sentence.length }
one_third = sentences_sorted.length / 3
ideal_sentences = sentences_sorted.slice(one_third, one_third + 1)
ideal_sentences = ideal_sentences.select { |sentence| sentence =~ /is|are/ }
puts ideal_sentences.join(". ")
```

为了确保效果，运行它看看结果：

```
Ruby is a great programming language. It is object oriented and has many groovy features
```

看起来成功了！让我们逐步分析这个程序。

首先，你定义变量 `text` 来保存包含多个句子的长字符串，就像在 `analyzer.rb` 中一样。接着，你将 `text` 分割成一个句子数组，如下所示：

```ruby
sentences = text.gsub(/\s+/, ' ').strip.split(/\.|\?|!/)
```

这与 `analyzer.rb` 中使用的方法略有不同。链式调用中多了一个 `gsub` 和 `strip`。`gsub` 用于清除所有大块空白区域，并用单个空格替换它们（`\s+` 表示“一个或多个空白字符”）。这仅仅是出于美观原因。`strip` 则移除字符串开头和结尾的所有多余空白。之后的 `split` 与分析器中使用的方法相同。

接下来，你按句子长度进行排序，因为你想要忽略最短和最长的那三分之一：

```ruby
sentences_sorted = sentences.sort_by { |sentence| sentence.length }
```

数组和哈希都拥有 `sort_by` 方法，它可以按你想要的几乎任何顺序重新排列它们。`sort_by` 接受一个代码块作为参数，该代码块是一个定义排序依据的表达式。在这里，你对 `sentences` 数组进行排序。你将每个句子作为 `sentence` 变量传入，并选择使用句子的 `length` 方法按长度排序。这行代码执行后，`sentences_sorted` 包含一个按长度顺序排列的句子数组。

接下来，你需要从 `sentences_sorted` 中获取长度排序后的中间三分之一句子，因为这些是你认为可能最有趣的句子。为此，你可以将数组长度除以 3 得到三分之一的元素数量，然后从数组的三分之一处获取那个数量的元素（注意，你多取一个元素来补偿整数除法引起的舍入）。实现方式如下：

```ruby
one_third = sentences_sorted.length / 3
ideal_sentences = sentences_sorted.slice(one_third, one_third + 1)
```

第一行获取数组长度并除以 3，得到等于“数组三分之一”的数量。第二行使用 `slice` 方法“切出”数组的一部分，并赋值给 `ideal_sentences`。在此例中，假设 `sentences_sorted` 有 6 个元素。6 除以 3 等于 2，所以数组的三分之一是两个元素长。然后 `slice` 方法从第 2 个元素开始，切取 2（加 1）个元素，实际上你切出了第 2、3 和 4 个元素（记住数组元素从 0 开始计数）。这样你就得到了所需的“中间三分之一”理想长度句子。

倒数第二行检查句子是否包含单词 `is` 或 `are`，并且只接受包含这些词的句子：

```ruby
ideal_sentences = ideal_sentences.select { |sentence| sentence =~ /is|are/ }
```

它使用了 `select` 方法，与上一节中停用词移除代码一样。代码块中的表达式使用正则表达式匹配 `sentence`，仅当 `sentence` 中存在 `is` 或 `are` 时才返回 `true`。这意味着 `ideal_sentences` 现在只包含长度处于中间三分之一且包含 `is` 或 `are` 的句子。

最后一行只是将 `ideal_sentences` 用句点和空格连接起来，使其可读：

```ruby
puts ideal_sentences.join(". ")
```

### 分析除了 `text.txt` 以外的文件

到目前为止，你的应用程序中硬编码了文件名 `text.txt`。这虽然可以接受，但如果能在运行程序时指定要分析的文件，那就更好了。

> **注意**
> 只有在命令提示符或 shell 中运行 `analyzer.rb`，或者你的 IDE 支持传递命令行参数时，这种技术才具有实际演示意义。

通常，如果你从命令行启动程序，可以在命令末尾附加参数，程序会处理它们。你的 Ruby 应用程序也可以这样做。

当你启动 Ruby 程序时，Ruby 会自动将命令行上附加的任何参数放入一个名为 `ARGV` 的特殊数组中。为了测试，创建一个名为 `argv.rb` 的新脚本，并使用以下代码：

```ruby
puts ARGV.join('-')
```

在命令提示符下，像这样运行脚本：

```
ruby argv.rb
```

结果将是空白的，但接着像这样运行：

```
ruby argv.rb test 123
test-123
```

这次，参数从 `ARGV` 中获取，用连字符连接，并显示在屏幕上。你可以用这个方法来替换 `analyzer.rb` 中对 `text.txt` 的引用，只需将 `"text.txt"` 替换为 `ARGV[0]` 或 `ARGV.first`（两者含义完全相同——都是 `ARGV` 数组的第一个元素）。读取文件的那一行变成了以下内容：

```ruby
lines = File.readlines(ARGV[0])
```

现在要处理 `text.txt`，你可以像这样运行：

```
ruby analyzer.rb text.txt
```

你将在第 10 章中了解更多关于部署程序、使其对其他用户友好以及 `ARGV` 的内容。

> **注意**
> 如果你运行上述代码但指定了一个不存在的文件，程序仍会运行，但 `File.readlines` 会抛出错误。我们将在后面探讨处理此问题的方法。