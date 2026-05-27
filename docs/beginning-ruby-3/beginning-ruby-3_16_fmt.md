# 9. 文件与数据库

在本章中，我们将探讨如何从 Ruby 程序中存储、处理以及与外部数据源进行交互。在第 4 章中，我们简要介绍了如何加载文件以将数据读入应用程序，但本章将在此基础上大大扩展，使你能够从 Ruby 程序中从头创建文件。

在本章后面，我们将探讨数据库（数据的一种专门组织形式），以及如何与之交互，同时还会介绍如何与流行的数据库系统（如 SQLite、MySQL 和 PostgreSQL）进行交互。你可以将数据库用于简单任务，例如存储关于小项目集的信息或作为地址簿，但数据库也用于世界上最繁忙的数据处理环境。到本章结束时，你将能够像全球专业开发者一样，以相同或至少相似的方式使用数据库。

## 输入与输出

在计算机术语中，交互涉及数据的输入和输出，简称*I/O*。大多数编程语言都内置了对 I/O 的支持，Ruby 在这方面设计良好且易于使用。

*I/O 流*是 Ruby 中所有输入和输出的基础。*I/O 流*是一个管道或通道，用于一个资源与另一个资源之间的输入和输出操作。通常，这发生在你的 Ruby 程序与键盘之间，或你的 Ruby 程序与文件之间。沿着这个流，可以进行输入和输出操作。在某些情况下，例如使用键盘时，I/O 只能单向工作，因为你无法将数据*发送到*键盘，而数据只能*发送到*显示器，而不能从显示器接收数据。

在本节中，我们将探讨在 Ruby 中使用键盘、文件以及其他形式的 I/O，以及如何使用它们。

### 键盘输入

将外部数据输入程序的最简单方法是使用键盘，例如：

```
a = gets
puts a
```

`gets` 从*标准输入*（此处为键盘）接受一行数据，并将其赋值给 `a`。然后，你使用 `puts` 将其打印到*标准输出*（此处为屏幕）。

### 标准输入与输出

*标准输入*是许多操作系统中可用的默认流，它关联着从用户或外部进程接受输入的标准方式。在我们的例子中，标准输入是键盘，但是，例如，如果你从类 Unix 操作系统（如 Linux 或 Mac OS X）将数据重定向到 Ruby 程序，那么标准输入就是重定向过来的数据。例如，假设我们将前面的代码示例放入一个名为 `test.rb` 的文件中，然后像这样运行它：

```
ruby test.rb < somedata.txt
```

这次提供的输出将是 `somedata.txt` 的第一行，因为 `gets` 会从标准输入中检索一行数据，而在这种情况下，标准输入就是文件 `somedata.txt` 的内容。本质上，此时文件就是输入源，而不是键盘。

相反，*标准输出*通常指屏幕或显示器，但如果你的 Ruby 脚本的结果被重定向到一个文件或另一个程序，那么该目标文件或程序就成为标准输出的目标。

或者，你也可以使用 `readlines` 一次性读取多行：

```
lines = readlines
puts lines.length
```

`readlines` 会一行接一行地接受输入，直到找到一个终止符（最常见的是 EOF，即文件结束符）。在大多数平台上，你可以通过按下 `Ctrl+D` 来生成 EOF。当找到终止行时，所有输入的行会被放入一个数组，并赋值给 `lines`。这对于接受通过标准输入进行管道传输或重定向输入的程序来说特别理想。

请注意，在前面代码的第二行，我们查看了 `lines` 数组的长度。因此，如果前面的代码位于一个名为 `linecount.rb` 的文件中，并且你传入了一个包含十行文本的文件：

```
ruby linecount.rb < textfile.txt
```

你会得到这个结果：

```
10
```

然而，实际上，除非在 UNIX 提示符下编写 shell 脚本，否则很少使用这种机制。在大多数情况下，你会直接读写文件，并且只需要最少的键盘输入，这些输入可以通过 `gets` 获取。

### 文件 I/O

在第 4 章中，你使用 `File` 类打开了一个文本文件，以便读取其中的内容供程序处理。`File` 类被用作一个抽象层，用于访问和操作可从 Ruby 程序访问的文件对象。`File` 类允许你向纯文本文件和二进制文件写入内容（实际上它们之间没有本质区别——都只是数据集合），并提供了一系列方法，使文件处理变得简单。

#### 打开和读取文件

最常见的文件相关操作是读取文件数据以供程序使用。如第 4 章所示，这很容易实现：

```
File.open("text.txt").each { |line| puts line }
```

`File` 类的 `open` 方法用于打开文本文件 `text.txt`，然后在该 `File` 对象上，`each` 方法会逐行返回每一行内容。你也可以这样做：

```
File.new("text.txt", "r").each { |line| puts line }
```

这种方法明确了所涉及的过程。通过打开文件，你创建了一个可以使用的新的 `File` 对象。第二个参数 `"r"` 定义了以读取模式打开文件。这是默认模式，但在使用 `File.new` 时，它有助于明确你想对文件进行的操作（因为“new”可能暗示创建文件，但通常并非如此）。这在后续向文件写入内容或从头创建新文件时会变得很重要。

对于打开和读取文件，`File.new` 和 `File.open` 是相同的，但 `File.open` 有一个额外的特性。`File.open` 可以接受一个代码块，一旦代码块执行完毕，文件将自动关闭。然而，`File.new` 只返回一个指向文件的 `File` 对象。要关闭文件，你必须使用其 `close` 方法。我们来比较一下这两种方法。首先，看看 `File.open`：

```
File.open("text.txt") do |f|
  puts f.gets
end
```

这段代码打开 `text.txt`，然后将文件句柄作为 `f` 传入代码块。

`puts f.gets` 从文件中获取一行数据并将其打印到屏幕上。现在，看看 `File.new` 的方式：

```
f = File.new("text.txt", "r")
puts f.gets
f.close
```

在这个例子中，文件句柄/对象被直接赋值给 `f`。最后你通过 `close` 方法手动关闭文件句柄。

代码块和文件句柄这两种技术各有其用途。使用代码块是一种简洁的方式，可以快速打开单个文件并在一个位置执行操作。然而，使用 `File.new`（或 `File.open`，如果你选择的话）来赋值 `File` 对象，可以使文件引用在整个当前作用域内可用，而无需将文件操作代码限制在单个代码块内。

**注意**

你可能需要直接指定文件的位置，因为 `text.txt` 可能不在当前目录中。只需将 `f = File.new("text.txt", "r")` 替换为 `f = File.new("c:\full\path\here\text.txt", "r")`，根据需要包含完整路径（此示例演示了 Windows 风格的路径）。或者，使用 `Dir::pwd` 的结果来查看当前工作目录，并将 `text.txt` 放在那里。

你也可以选择将文件句柄赋值给类变量或实例变量：

```
class MyFile
  attr_reader :handle
  def initialize(filename)
    @handle = File.new(filename, "r")
  end
  def finished
    @handle.close
  end
end

f = MyFile.new("text.txt")
puts f.handle.gets
f.finished
```

#### 更多文件读取技术

在上一节中，你使用了 `File` 对象的 `each` 方法在代码块内逐行读取每一行。但是，你可以做的远不止这些。假设你的 `text.txt` 文件包含以下示例数据：

```
Fred Bloggs,Manager,Male,45
Laura Smith,Cook,Female,23
Debbie Watts,Professor,Female,38
```

接下来，我们将研究一些可用于读取文件的不同技术及其输出。首先，你可以使用 `each` 逐行读取 I/O 流：

```
File.open("text.txt").each { |line| puts line }
```
```
Fred Bloggs,Manager,Male,45
Laura Smith,Cook,Female,23
Debbie Watts,Professor,Female,38
```

**注意**

从技术上讲，`each` 是按分隔符（默认是“换行符”）从文件中读取内容。你可以更改此分隔符。

你可以使用 `each` 并选择自定义的分隔符来读取 I/O 流：

```
File.open("text.txt").each(',') { |line| puts line }
```
```
Fred Bloggs,
Manager,
Male,

Laura Smith,
Cook,
Female,

Debbie Watts,
Professor,
Female,

```

在这个例子中，你向 `each` 传递了一个可选参数，指定了一个与默认“换行符”不同的分隔符。输入内容由逗号分隔。

**提示**

你可以通过将特殊变量 `$/` 设置为任何你选择的分隔符来覆盖默认分隔符。

你可以使用 `each_byte` 逐字节读取 I/O 流：

```
File.open("text.txt").each_byte { |byte| puts byte }
```
```
...为简洁起见，省略多行...
```

**注意**

当逐字节读取时，你得到的是每个字符的单字节值，而不是字符本身，这类似于执行 `puts "test"[0]` 的效果。要转换为文本字符，可以使用 `chr` 方法。

还有一种替代方法叫做 `each_char`，它允许你逐字符读取。在某些字符集中，字符可能由多个字节表示，因此这可能很有用：

```
File.open("text.txt").each_char { |byte| puts byte }
```
```
F
r
e
d
...为简洁起见，省略多行...
,
```

下面介绍如何使用 `gets` 逐行读取 I/O 流：

```
File.open("text.txt") do |f|
  2.times { puts f.gets }
end
```
```
Fred Bloggs,Manager,Male,45
Laura Smith,Cook,Female,23
```

`gets` 不像 `each` 或 `each_byte` 那样是迭代器。因此，你必须多次调用它才能获取多行。在这个例子中，它被使用了两次，并提取了示例文件的前两行。然而，与 `each` 一样，`gets` 可以接受一个可选的分隔符：

```
File.open("text.txt") do |f|
  2.times { puts f.gets(',') }
end
```
```
Fred Bloggs,
Manager,
```

还有一个 `each_byte` 的非迭代版本叫做 `getc`：

```
File.open("text.txt") do |f|
  2.times { puts f.getc }
end
```
```
F
r
```

你也可以使用 `readlines` 将整个文件按行分割读取到一个数组中：

```
puts File.open("text.txt").readlines.join("--")
```
```
Fred Bloggs,Manager,Male,45
--Laura Smith,Cook,Female,23
--Debbie Watts,Professor,Female,38
```

**注意**

文件每行末尾存在的“换行符”不会被移除，这意味着在每个 `--` 实例之前都会有一个换行。

最后，你可以选择使用 `read` 从文件中读取任意数量的字节到一个变量中：

```
File.open("text.txt") do |f|
  puts f.read(6)
end
```
```
Fred B
```

**注意**

你可以对任何文件使用所有这些方法，例如二进制文件（图像、可执行文件等），而不仅仅是文本文件。但是，在 Windows 上，你可能需要以二进制模式打开文件。这将在“写入文件”一节中介绍。

`File` 类提供了一些便捷方法，这样你就不需要做类似 `File.open("text.txt").read` 的操作来将文件读入字符串。相反，你可以这样做：

```
data = File.read("text.txt")
```

这相当于打开文件、使用标准的 `read` 方法，然后再次关闭文件的简写。

你也可以这样做：

```
array_of_lines = File.readlines("text.txt")
```

简单！

通常，你应该尽可能使用这些快捷方法，因为它们会产生更短、更易读的代码，并且你不必担心关闭文件。一切都在一步中为你处理好了。当然，如果必须逐行读取文件（例如在处理超大文件时），那么你可以使用本章前面演示的逐行读取技术。

### 在文件中的位置

读取文件时，了解当前在文件中所处的位置会很有用。`pos` 方法可以让你获取这一信息：

```
f = File.open("text.txt")
puts f.pos
puts f.gets
puts f.pos
```
```
0

28
```

在从文件中读取任何文本之前，位置显示为 `0`。一旦你读取了一行文本，位置就会显示为 `28`。这是因为 `pos` 返回的是文件指针的位置（即当前从文件中读取的位置），以相对于文件开头的字节数表示。

然而，`pos` 也有其姊妹方法 `pos=`，因此它可以双向使用：

```
f = File.open("text.txt")
f.pos = 8
puts f.gets
puts f.pos
```
```
ggs,Manager,Male,45

```

在这个例子中，文件指针在读取任何内容之前被放置到了文件开头后的第 8 个字节处。这意味着跳过了“Fred Blo”，只获取了这一行的剩余部分。

### 写入文件

能够在文件中轻松跳转、基于分隔符读取行、以及逐字节处理数据，使得 Ruby 成为数据操作的理想选择，但我还没有介绍如何向文件写入新信息，或者如何修改现有文件。

通常，写入文件时可以借鉴大部分读取文件时使用的技巧，例如：

```
File.open("text.txt", "w") do |f|
  f.puts "This is a test"
end
```

这段代码创建了一个新文件（或覆盖现有文件）`text.txt`，并在其中放入了一行文本。之前，你单独使用 `puts` 将数据输出到屏幕。但是，当与 `File` 对象一起使用时，`puts` 会将数据写入文件。很简单！

作为第二个参数传递给 `File.open` 的 `"w"` 告诉 Ruby 以只写方式打开文件，并创建新文件或覆盖文件中的现有内容。这与之前仅以只读方式打开文件时使用的 `"r"` 模式形成对比。

不过，你可以使用几种不同的文件模式，如表 9-1 所示。

**表 9-1** 可与 `File.open`/`File.new` 一起使用的文件模式

| 文件模式 | I/O 流的属性 |
| --- | --- |
| `r` | 只读。文件指针位于文件开头。 |
| `r+` | 允许读写。文件指针位于文件开头。 |
| `w` | 只写。创建新文件（或覆盖旧文件，如同新文件）。 |
| `w+` | 允许读写，但 `File.new` 从头创建新文件（或覆盖旧文件，如同新文件）。 |
| `a` | 写入（追加模式）。文件指针位于文件末尾，写入会使文件变长。 |
| `a+` | 允许读写（追加模式）。文件指针位于文件末尾，写入会使文件变长。 |
| `b` | 二进制文件模式。你可以将其与列出的任何其他模式结合使用。 |

使用表 9-1 中描述的追加模式，创建一个每次运行时向文件追加一行文本的程序非常简单：

```
f = File.new("logfile.txt", "a")
f.puts Time.now
f.close
```

如果你多次运行这段代码，`logfile.txt` 将包含多个日期和时间，一个接一个。追加模式特别适用于日志文件场景，即需要在不同时间追加新信息。

读写模式的工作方式很简单。如果你想以同时可读和可写的方式打开文件，完全可以做到：

```
f = File.open("text.txt", "r+")
puts f.gets
f.puts "This is a test"
puts f.gets
f.close
```

这段代码的第二行从文件中读取了第一行文本，这意味着文件指针正等待在第二行数据的起始处。然而，接下来的 `f.puts` 语句随后*在该位置*向文件中放入了一行新文本。不幸的是，这个操作不会将原先存在的第二行推到文件的第三行。它所做的只是覆盖相同数量的字节，因此你最终会得到一行损坏的第三行！这种行为意味着，在向现有文件中间写入数据之前，你真的需要仔细考虑，因为结果可能并非你预期的那样！

`puts` 输出文本行，而 `putc` 和 `write` 则是 `getc` 和 `read` 写入方面的对应方法：

```
f = File.open("text.txt", "r+")
f.putc "X"
f.close
```

这个示例以读写方式打开 `text.txt`，并将第一行的第一个字符改为 `X`。类似地：

```
f = File.open("text.txt", "r+")
f.write "123456"
f.close
```

这个示例用 `123456` 覆盖了第一行的前六个字符。

**注意：** 值得留意的是，`putc` 和 `write` 会覆盖文件中的现有内容，而不是*插入*它们。

### 字符集与编码

Ruby 1.9 及更高版本内置了对读取文件时自动处理替代字符编码的支持。字符编码在第 11 章的 `Unicode、字符编码与 UTF-8 支持` 一节中有深入的解释和讨论。

字符串只有“内部”编码，而 I/O 对象还有“外部”编码，因为 I/O 对象处理来自或去往其他地方的数据。

在本章之前所有的文件读取示例中，Ruby 都使用默认编码来表示读取的数据，即使这可能并不正确。在打开文件时指定外部编码，需要在你提供的任何文件模式后加上冒号，然后指定编码名称。例如，如果你想读取一个使用 UTF-8 编码方案的文件：

```
File.new("text.txt", "r:utf-8").each { |line| puts line }
```

在这个例子中，我们正在读取一个文件（由 `"r"` 模式指定），但同时告诉 `File` 对象将数据视为 `UTF-8` 编码（无论它实际上是不是）。随后，这个编码将应用于从文件读取（或写入，如果你处于正确模式的话）的所有数据。

可以使用它的 `external_encoding` 方法来确定 I/O 对象（例如 `File` 类的对象）的外部编码：

```
p File.open("text.txt", "r:iso-8859-1").external_encoding
p File.open("text.txt", "r").external_encoding
#
#
```

**注意：** 如果你的默认编码不是 UTF-8，第二行将返回你的实际默认编码，因为在创建 `File` 对象时没有指定外部编码。

Ruby I/O 编码支持的另一个功能是`编码转换`，即从一种编码转换为另一种编码。例如，你可能正在以 UTF-8 编码系统打开一个文件，但希望 Ruby 在读取数据时将其“翻译”为另一种编码。这可以通过向文件模式参数添加另一个冒号和编码名称来实现：

```
File.open("text.txt", "r:utf-8:iso-8859-1") do |f|
p f.external_encoding
first_line = f.gets
p first_line.encoding
end
#
#
```

如果你希望以某种特定编码（UTF-8 将是一个不错的选择，正如你将在第 11 章中看到的）来表示应用程序中的所有文本，但需要读取各种编码的文件，那么编码转换功能将非常有用。在每种情况下，使用相关的外部编码，但让 Ruby 将所有内容转换为 UTF-8！

#### 重命名和删除文件

如果您想更改文件名，可以创建一个具有新名称的文件，然后将原始文件中的所有数据读取到该文件中。但这并非必要，您可以直接使用 `File.rename`，如下所示：

```
File.rename("file1.txt", "file2.txt")
```

删除文件同样简单。您可以一次删除一个文件，也可以一次删除多个文件：

```
File.delete("file1.txt")
File.delete("file2.txt", "file3.txt", "file4.txt")
File.unlink("file1.txt")
```

**注意**

`File.unlink` 与 `File.delete` 的功能完全相同。

#### 文件操作

`File` 类提供的功能不仅仅是读写文件。您还可以对文件执行多项检查和操作。

##### 跨平台创建文件名

Windows 和 UNIX 相关的操作系统在表示文件名方面有不同的方式。Windows 文件名看起来像 `c:\directory\filename.ext`，而 UNIX 风格的文件名看起来像 `/directory/filename.ext`。如果您的 Ruby 脚本需要处理文件名并在两个系统下运行，`File` 类提供了 `join` 方法。

在这两个系统下，文件名（以及完整路径）都是由目录名和本地文件名构成的。例如，在前面的例子中，目录名为 `directory`，但在 Windows 上，使用的是反斜杠而不是正斜杠。

**注意**

在 Windows 上的现代 Ruby 版本中，可以直接使用带正斜杠作为目录分隔符的 UNIX 风格路径名，而不必格式化成像 Windows 风格那样带反斜杠的文件名。但本节内容是为了完整性，或者当您需要与那些在其他操作系统上不支持 UNIX 风格路径名的库打交道时提供的。

在 Windows 上，您可以使用 `File.join` 将目录名和最终文件名组合成一个文件名：

```
File.join('full', 'path', 'here', 'filename.txt')
full\path\here\filename.txt
```

**注意**

根据系统设置不同，在 Windows 上您甚至可能看到上述代码的正斜杠版本，尽管从技术上讲那是 UNIX 风格的路径。

在 UNIX 相关的操作系统上，例如 Linux，代码是相同的：

```
File.join('full', 'path', 'here', 'filename.txt')
full/path/here/filename.txt
```

`File.join` 方法使用简单，它允许您编写相同的代码在两个系统上运行，而不必在代码中纠结于使用反斜杠还是正斜杠。

分隔符本身存储在一个名为 `File::SEPARATOR` 的常量中，因此您可以通过在开头附加目录分隔符来轻松地将文件名转换为绝对文件名（带有完整路径），如下所示：

```
File.join(File::SEPARATOR , 'full', 'path', 'here', 'filename.txt')
/full/path/here/filename.txt
```

类似地，您可以使用 `File.expand_path` 将基本文件名转换为完整路径，例如：

```
File.expand_path("text.txt")
/Users/carleton/text.txt
```

**注意**

`File.expand_path` 的结果将根据代码运行的操作系统而有所不同。由于 `text.txt` 是一个相对文件名，它会将其转换为绝对文件名并引用当前工作目录。

##### 定位

在前面的例子中，您使用 `pos=` 更改了文件指针的位置。然而，这只能让您指定文件指针的精确位置。如果您希望将指针向前移动一定的偏移量，或者将指针从文件*末尾*向后移动到某个位置，则需要使用 `seek`。

`seek` 有三种操作模式：

*   `IO::SEEK_CUR`：从当前位置向前查找一定数量的字节。
*   `IO::SEEK_END`：基于文件末尾查找位置。这意味着，要从文件末尾查找到某个位置，您可能需要使用负值。
*   `IO::SEEK_SET`：在文件中查找绝对位置。这与 `pos=` 相同。

因此，要将文件指针定位到距离文件末尾 5 个字节的位置，并将该字符更改为 `X`，您可以像这样使用 `seek`：

```
f = File.open("text.txt", "r+")
f.seek(-5, IO::SEEK_END)
f.putc "X"
f.close
```

**注意**

请注意，由于您要写入文件，因此使用了 `r+` 文件模式以同时支持写入和读取。

或者，您可以这样做来打印文件中的每第五个字符：

```
f = File.open("text.txt", "r")
while a = f.getc
puts a.chr
f.seek(5, IO::SEEK_CUR)
end
```

##### 查找文件最后修改时间

要确定文件最后一次被修改的时间，请使用 `File.mtime`：

```
puts File.mtime("text.txt")
2020-05-08 13:51:27 -0600
```

返回的时间是一个 `Time` 对象，因此您可以直接获取更多信息：

```
t = File.mtime("text.txt")
puts t.hour
puts t.min
puts t.sec
```

**注意**

您可以在第 3 章中了解更多关于 `Time` 类及其方法的信息。

##### 检查文件是否存在

检查文件是否实际存在是很有用的，特别是当您的程序依赖于该文件，或者用户提供了文件名时。如果文件不存在，您可以抛出一个用户友好的错误或异常。调用 `File.exist?` 方法来检查文件是否存在：

```
puts "It exists!" if File.exist?("comic-books.txt")
```

如果指定的文件存在，`File.exist?` 返回 `true`。您可以修改先前示例中创建的 `MyFile` 类，在打开文件前检查文件是否存在，以避免可能抛出的异常，如下所示：

```
class MyFile
attr_reader :handle
def initialize(filename)
if File.exist?(filename)
@handle = File.new(filename, "r")
else
return false
end
end
end
```

##### 获取文件大小

`File.size` 以字节为单位返回文件大小。如果文件不存在，则会抛出异常，因此先用 `File.exist?` 检查其存在性是明智之举：

```
puts File.size("text.txt")
```

##### 如何知道何时到达文件末尾

在之前的例子中，您要么使用迭代器来获取文件中的所有行或字节，要么只是偶尔从文件中提取几行。然而，有一种万无一失的方法来知道文件指针何时到达或超过文件末尾是很有用的。`eof?` 方法提供了这个功能：

```
f = File.new("text.txt", "r")
while !f.eof?
puts f.gets
end
f.close
```

这个示例使用了一个“无限”循环，该循环只在 `f.eof?` 为 true 时才会结束。这个特定示例不是特别有用，因为 `f.each` 可以完成类似的任务，但在您可能需要手动移动文件指针，或者通过文件进行大幅度跳跃的情况下，检查“文件结束”状态是很有用的。

### 目录

所有文件都包含在各种*目录*中，Ruby 处理这些目录毫无问题。`File` 类处理文件，而目录则由 `Dir` 类处理。

#### 在目录间导航

要在 Ruby 程序中切换目录，请使用 `Dir.chdir`：

```
Dir.chdir("/usr/bin")
```

此示例将当前目录更改为 `/usr/bin`。

你可以使用 `Dir.pwd` 查看当前目录。例如，以下是我本机上的运行结果：

```
puts Dir.pwd
/Users/carleton
current = Dir.pwd
Dir.chdir("/usr/bin")
puts Dir.pwd
/usr/bin
Dir.chdir(current)
puts Dir.pwd
/Users/carleton
```

你可以使用 `Dir.entries` 获取特定目录下的文件和目录列表：

```
puts Dir.entries("/usr/bin").join(' ')
... a2p aclocal aclocal-1.6 addftinfo afmtodit alias amlint ant appleping appletviewer apply apropos apt ar arch as asa at at_cho_prn atlookup atos atprint ...items removed for brevity... zless zmore znew zprint
```

`Dir.entries` 会返回一个数组，其中包含指定目录下的所有条目。`Dir.foreach` 提供了相同的功能，但它是作为迭代器使用的：

```
Dir.foreach("/usr/bin") do |entry|
puts entry
end
```

获取目录列表的更简洁方式是使用 `Dir` 的类数组方法：

```
Dir["/usr/bin/*"]
["/usr/bin/a2p", "/usr/bin/aclocal", "/usr/bin/aclocal-1.6",
"/usr/bin/addftinfo", "/usr/bin/afmtodit", "/usr/bin/alias", "/usr/bin/amlint", "/usr/bin/ant", ...items removed for brevity... ]
```

在此情况下，每个条目都以绝对文件名的形式返回，如果你愿意，可以方便地使用 `File` 类的方法对每个条目进行检查。

#### 创建目录

你可以使用 `Dir.mkdir` 来创建目录，如下所示：

```
Dir.mkdir("mynewdir")
```

目录创建完成后，你可以使用 `Dir.chdir` 导航到该目录。

你也可以指定绝对路径，在其他特定目录下创建目录：

```
Dir.mkdir("/mynewdir")
Dir.mkdir("c:\test")
```

但是，你不能在尚不存在的目录下创建子目录。如果你想创建一整套目录结构，必须从上到下逐个创建。

**注意**

在类 UNIX 操作系统上，`Dir.mkdir` 接受第二个可选参数：一个整数，用于指定目录的权限。你可以用八进制指定该值，例如 `0666` 或 `0777`，分别代表模式 666 和 777。

#### 删除目录

删除目录与删除文件类似：

```
Dir.delete("mynewdir")
```

**注意**

`Dir.unlink` 和 `Dir.rmdir` 执行完全相同的功能，是为了方便而提供的。

与 `Dir.mkdir` 一样，你可以使用绝对路径名。

删除目录时需要考虑的一个问题是目录是否为空。如果目录不为空，你无法通过一次 `Dir.delete` 调用来删除它。你需要先遍历所有子目录和文件，并将它们全部移除。你可以使用 `Dir.foreach` 进行遍历，通过将待删除的新目录和文件推送到一个数组中，递归地循环遍历文件树。

或者，你可以使用 Ruby 自带的 `FileUtils` 库中的 `rm_f` 方法：

```
require 'fileutils'
FileUtils.rm_f()
```

**警告**

如果你选择使用 `rm_f`，请小心谨慎，因为你可能意外删除错误的内容！

#### 在临时目录中创建文件

大多数操作系统都有“临时”目录的概念，用于存储临时文件。临时文件是在程序执行期间短暂创建、而非永久存储信息的文件。

`Dir.tmpdir` 提供当前系统上临时目录的路径，但该方法默认不可用。要使 `Dir.tmpdir` 可用，需要使用 `require 'tmpdir'`：

```
require 'tmpdir'
puts Dir.tmpdir
/tmp
```

**注意**

在 Mac OS X 上，结果可能有些特殊。例如，我得到的临时目录是 `/var/folders/80/80DFegkBHLmcQjJHdZ5SCE+++TI/-Tmp-`。在 Windows 上，我得到的是 `C:/Users/username/AppData/Local/Temp`。

你可以将 `Dir.tmpdir` 与 `File.join` 结合使用，以平台无关的方式创建临时文件：

```
require 'tmpdir'
tempfilename = File.join(Dir.tmpdir, "myapp.dat")
tempfile = File.new(tempfilename, "w")
tempfile.puts "This is only temporary"
tempfile.close
File.delete(tempfilename)
```

这段代码创建了一个临时文件，写入数据，然后将其删除。

Ruby 的标准库中还包含一个名为 `tempfile` 的库，它可以为你创建临时文件：

```
require 'tempfile'
f = Tempfile.new('myapp')
f.puts "Hello"
puts f.path
f.close
/tmp/myfile1842.0
```

与自行创建和管理临时文件不同，`tempfile` 会在文件使用后自动将其删除。这是在两种技术之间进行选择时的一个重要考量因素。

## 基本数据库

许多应用程序需要存储、访问或操作数据。在某些情况下，这通过加载文件、对其进行修改，并将数据输出到屏幕或写回文件来实现。然而，在许多情况下，需要使用数据库。

数据库是一种在计算机上系统化组织数据的系统。数据库可以简单到包含可由计算机程序操作的数据的文本文件，也可以复杂到分布在数百台专用数据库服务器上的数 GB 数据。你可以在这些场景以及介于两者之间的场景中使用 Ruby。

首先，我们将探讨如何使用简单的文本文件作为一种组织形式的数据。

## 文本文件数据库

一种简单的数据库类型可以以 CSV 格式存储在文本文件中。CSV 代表逗号分隔值，这意味着对于你存储的每项数据，可以有多个用逗号分隔的属性。上一节 `text.txt` 文件中的虚拟数据就使用了 CSV 数据。回顾一下，`text.txt` 最初包含以下代码：

```
Fred Bloggs,Manager,Male,45
Laura Smith,Cook,Female,23
Debbie Watts,Professor,Female,38
```

每一行代表一个不同的人，逗号分隔了与每个人相关的属性。这些逗号允许你单独访问（和更改）每个属性。

Ruby 的标准库中包含一个名为 `csv` 的库，它允许你将包含 CSV 数据的文本文件用作简单数据库，便于读取、创建和操作。

### 读取与搜索 CSV 数据

`csv` 标准库提供的 `CSV` 类可帮你管理 CSV 数据操作：

```
require 'csv'
CSV.open('text.txt').each do |person|
  p person
end
["Fred Bloggs", "Manager", "Male", "45"]
["Laura Smith", "Cook", "Female", "23"]
["Debbie Watts", "Professor", "Female", "38"]
```

通过 `CSV.open` 打开 `text.txt` 文件，并使用 `each` 方法将每一行（即文件中的每个“人员”）逐个传入代码块。`inspect` 方法展示了每个条目现在都以数组形式呈现，这使得读取数据比纯文本形式更加方便。

你也可以将 `CSV` 与 `File` 类配合使用：

```
require 'csv'
people = CSV.parse(File.read('text.txt'))
puts people[0][0]
puts people[1][0]
puts people[2][0]
Fred Bloggs
Laura Smith
Debbie Watts
```

此示例使用 `File` 类打开并读取文件内容，然后 `CSV.parse` 立即将其转换为数组的数组。主数组中的每个元素代表文件中的每一行，而每个子元素则代表该行的不同属性（或字段）。因此，通过打印每个条目的第一个元素，你就能得到人员姓名。

还有一种更简洁的方式，即使用 `CSV.read` 将 CSV 格式文件的数据加载到数组中：

```
require 'csv'
p CSV.read('text.txt')
[["Fred Bloggs", "Manager", "Male", "45"], ["Laura Smith", "Cook", "Female", "23"],
["Debbie Watts", "Professor", "Female", "38"]]
```

`Enumerable` 模块为 `Array` 提供的 `find` 和 `find_all` 方法（分别也称为 `detect` 和 `select`）让你能够轻松搜索数组中的数据。例如，如果你想从数据中找出第一个名叫 Laura 的人，可以使用以下代码：

```
require 'csv'
people = CSV.read('text.txt')
laura = people.find { |person| person[0] =~ /Laura/ }
p laura
["Laura Smith", "Cook", "Female", "23"]
```

使用带有代码块的 `find`（或 `detect`）方法查找第一个姓名包含 "Laura" 的匹配行，即可得到所需数据。

`find` 返回数组或哈希中的第一个匹配元素，而 `find_all`（或 `select`）则返回所有有效匹配项。假设你想在数据库中查找年龄在 20 到 40 之间的人：

```
young_people = people.find_all do |p|
  p[3].to_i.between?(20, 40)
end
p young_people
[["Laura Smith", "Cook", "Female", "23"], ["Debbie Watts", "Professor",
"Female", "38"]]
```

此操作将为你提供一个包含两个匹配人员的数组，你可以对其进行迭代处理。

### 将数据保存回 CSV 文件

在能够读取和查询数据之后，下一步就是能够修改、删除数据，并将 CSV 文件重写为更新后的数据版本以供将来使用。幸运的是，这只需以写入权限重新打开文件并将数据“推送”回文件即可。`CSV` 模块会处理所有转换工作：

```
require 'csv'
people = CSV.read('text.txt')
laura = people.find { |person| person[0] =~ /Laura/ }
laura[0] = "Lauren Smith"
CSV.open('text.txt', 'w') do |csv|
  people.each do |person|
    csv << person
  end
end
```

你加载数据，找到要修改的人，更改其姓名，然后打开 CSV 文件并将数据重新写入。但请注意，你必须逐条写入数据。完成后，`text.txt` 中的姓名更改便已更新。这就是将 CSV 数据写回文件的方法。

### 存储对象与数据结构

使用 CSV 很简单，但体验并不流畅。你始终在处理数组，因此不得不记住每个属性位于哪个元素及哪个位置，而无法使用如 `name`、`age` 或 `job` 这样直观的名称。

此外，你只能为每个条目存储简单的数组。没有嵌套，无法关联不同事物，与面向对象无关，数据是“扁平”的。这对于基础数据来说足够，但如果你想直接将已存在于数组或哈希等结构中的数据保存到磁盘以便日后使用，又该如何呢？

### PStore

`PStore` 是 Ruby 的核心库，允许你像平常一样使用 Ruby 对象和数据结构，然后将它们存储到文件中。之后，你可以从磁盘文件中将对象重新加载到内存中。这种技术称为对象持久化，它依赖于一种称为编组的技术，即将标准数据结构转换为扁平数据形式，以便存储到磁盘或通过网络传输以供后续重建。

让我们创建一个类来表示之前在 CSV 示例中使用的数据结构：

```
class Person
  attr_accessor :name, :job, :gender, :age
end
```

你可以像这样重新创建数据：

```
fred = Person.new
fred.name = "Fred Bloggs"
fred.age = 45
laura = Person.new
laura.name = "Laura Smith"
laura.age = 23
```

注意：为简洁起见，本示例仅使用这两个对象。

现在你的数据不再是数组形式，而是以完全面向对象的方式呈现。你可以在 `Person` 类中创建方法来操作对象等。这种存储和操作数据的方式符合 Ruby 的风格，并且完全面向对象。然而，到目前为止，你的对象仅在程序运行期间存在，但借助 `PStore`，你可以轻松将它们写入文件：

```
require 'pstore'
store = PStore.new("storagefile")
store.transaction do
  store[:people] ||= Array.new
  store[:people] << fred
  store[:people] << laura
end
```

在此示例中，你创建了一个名为 `storagefile` 的新 `PStore`。然后启动一个事务（`PStore` 文件中的数据只能在“事务”内读取或更新，以防止数据损坏）。在事务中，你确保存储区的 `:people` 元素有内容或被赋值为一个数组。接着，你将 `fred` 和 `laura` 对象推送到存储区的 `:people` 元素中，然后结束事务。

使用哈希语法是因为 `PStore` 本质上是一个基于磁盘的哈希。你可以在该哈希中存储任意对象。在此示例中，你在 `store[:people]` 中创建了一个数组，并将两个 `Person` 对象推入其中。

之后，你可以从 `PStore` 数据库中检索数据：

```
require 'pstore'
store = PStore.new("storagefile")
people = []
store.transaction do
  people = store[:people]
end
# 此时 people 中的 Person 对象可以视为完全本地的对象。
people.each do |person|
  puts person.name
end
Fred Bloggs
Laura Smith
```

注意：在从 `PStore` 文件加载 `Person` 对象之前，必须定义并准备好 `Person` 类。因此，如果你将前一个示例与第一个分开运行，请确保再次包含 `Person` 类定义。

通过简单的存储与检索过程，`PStore` 允许你将现有对象存储到数据库中，从而轻松为现有 Ruby 程序添加存储功能。对象持久化并非适用于所有类型的数据存储，但如果你的程序高度依赖对象，并且希望将这些对象存储到磁盘以便日后使用，`PStore` 提供了一种简便的方法。

### YAML

YAML（代表“YAML Ain’t Markup Language”）是一种特殊的基于文本的标记语言，被设计为一种人类可读的数据序列化格式。你可以像使用 `PStore` 一样用它来序列化数据结构，但与 `PStore` 的数据不同，人类可以轻松阅读 YAML 数据，甚至可以直接用文本编辑器在了解基本 YAML 语法的情况下进行编辑。

`YAML` 库是 Ruby 标准库的一部分，因此使用起来很方便。不过，与 `PStore` 不同，`YAML` 库在 YAML 与数据结构之间进行转换，并不提供一个可用的哈希表，所以其技术略有不同。以下示例将一个对象数组写入磁盘：

```ruby
require 'yaml'
class Person
  attr_accessor :name, :age
end
fred = Person.new
fred.name = "Fred Bloggs"
fred.age = 45
laura = Person.new
laura.name = "Laura Smith"
laura.age = 23
test_data = [ fred, laura ]
puts test_data.to_yaml
```

你可以使用 `to_yaml` 方法将 `Person` 对象数组转换为 YAML 数据，正如你可能会同意的，它非常易读！`YAML.load` 则执行相反的操作，将 YAML 代码转换为可用的 Ruby 对象。例如，让我们稍微修改一下 YAML 数据，看看它是否能转换回工作对象：

```ruby
require 'yaml'
class Person
  attr_accessor :name, :age
end
yaml_string = <<END_OF_DATA

- !ruby/object:Person
  age: 45
  name: Jimmy
- !ruby/object:Person
  age: 23
  name: Laura Smith
END_OF_DATA
test_data = YAML.load(yaml_string)
puts test_data[0].name
puts test_data[1].name
Jimmy
Laura Smith
```

在这里，`YAML.load` 成功地将 YAML 数据转换回 `test_data` 数组中的 `Person` 对象。

你可以使用 YAML 在大多数 Ruby 对象类型（包括基本类型如 `Array` 和 `Hash`）与 YAML 之间进行转换。这使得它成为存储应用程序需要访问的数据（如配置文件）的理想中间格式。

注意：在处理序列化对象时，你必须在程序中某处定义这些对象所使用的类；否则，它们将无法使用。

作为纯文本，你可以通过电子邮件安全地传输 YAML，将其存储在普通文本文件中，并且它比由 `PStore` 等库创建的二进制数据更容易移动。

要了解更多关于 YAML 格式的信息，请阅读其在维基百科上的条目：[`https://en.wikipedia.org/wiki/YAML`](https://en.wikipedia.org/wiki/YAML)，或参考 YAML 官方网站：[`www.yaml.org/`](http://www.yaml.org/)。

## 关系型数据库与 SQL

在前一节中，你使用文本文件和对象持久化技术创建了一些极其简单的“数据库”。当然，文本文件有其局限性。当许多进程同时使用它们时，它们并不可靠，而且速度很慢。当数据集很小时，将 CSV 文件加载到内存中是可以的，但当数据集增长时，直接处理文件的过程很快就会变得迟缓。

在开发更健壮的系统的过程中，你将数据库的归档和管理工作交给一个独立的应用程序或系统，而应用程序只需连接到数据库系统来来回传递数据。在前一节中，你是相当直接地处理数据库文件及其内部数据，这在需要性能和可靠性时是不可接受的。

### 关系型数据库概念

使用专用数据库系统的一个主要好处是获得了对关系型数据库的支持。关系型数据库由数据组成，这些数据被分组到一个或多个可以相互链接的表中。一个表存储关于一种类型事物的信息。例如，一个通讯录数据库可能由一个 `people` 表、一个 `addresses` 表和一个 `phonenumbers` 表组成。每个表分别存储关于人、地址和电话号码的信息。

`people` 表很可能有许多属性（在数据库领域称为列），例如 `name`、`age` 和 `gender`。表中的每一行——即每一个人——然后在每一列中都有信息。图 9-1 显示了一个示例。

![图 9-1](img/340896_4_En_9_Fig1_HTML.jpg)

图 9-1 一个包含三行的基本 people 表

图 9-1 的示例还包含一个名为 `id` 的列。在关系型数据库中，标准做法是在大多数表上设置一个 `id` 列以唯一标识每一行。虽然你可以根据其他列（例如 `name`）来查找和检索数据，但在创建表之间的关系时，数字 ID 非常有用。

注意：在图 9-1 中，表头以典型的风格书写，就像你在普通通讯录或电子表格中看到的那样。然而，在较低层次处理关系型数据库时，通常对列名和表名全部使用小写。这就解释了为什么本章后面的文本和代码示例仅以小写形式引用表名和列名。

关系型数据库的一个优点是不同表中的行可以相互关联。例如，你的 `people` 表可以有一个 `address_id` 列，用于存储与此用户关联的地址的 ID。如果你想知道某个特定人的地址，你可以查找他/她的 `address_id`，然后查找 `addresses` 表中的相应行。

建立这种关系的原因是，你的 `people` 数据库中的许多人可能共享同一个地址，与其为每个人单独存储地址，不如存储一个引用更高效。这也意味着，如果你将来更新了地址，它会同时为所有相关用户更新。

关系功能还支持定义多对多关系。你可以创建一个名为 `related_people` 的单独表，该表有两列：`first_person_id` 和 `second_person_id`。这个表可以存储表示两个人有关联的 ID 对。要找出一个人与谁有关联，你可以简单地查找任何提及他/她 ID 号的行，然后就会得到该人的相关人员的 ID 号。这种关系在大多数数据库中都有使用，这也是关系型数据库如此有用的原因。

### MySQL、PostgreSQL 和 SQLite

当今可在 Windows 和 UNIX 操作系统上运行的三种知名关系型数据库系统是 MySQL、PostgreSQL 和 SQLite。它们各自具有显著不同的特性，因此有不同的用途。

大多数 Web 开发人员应该都熟悉 MySQL，因为它随大多数 Web 托管包和服务器一起提供，使其成为互联网上最常用的数据库引擎。

在本章接下来的几节中，我们将使用一个名为 SQLite 的系统。与 MySQL 或 PostgreSQL 不同，SQLite 不作为“服务器”运行，因此不需要任何特殊资源。虽然 MySQL 和 PostgreSQL 都作为永久服务器应用程序运行，但 SQLite 是“按需”运行的，并且完全在你的本地机器上工作。尽管如此，它仍然快速可靠，并且是本地数据库用途的理想选择。你可以轻松地将使用 SQLite 学到的许多知识迁移到其他系统。SQLite 也是 Ruby on Rails 应用程序使用的默认数据库引擎，你将在第 13 章中发现这一点。

尽管如此，在本章末尾，我们将研究如何连接使用这些其他架构的数据库，以便你可以直接从 Ruby 应用程序访问你可能已有的任何现有数据库。

### 安装 SQLite

要快速启动并运行一个数据库系统，第一步是安装 `SQLite3`（SQLite 的最新版本）。Mac OS X 默认自带 SQLite 3，某些 Linux 发行版也是如此。在 Ubuntu 或 Debian Linux 上，你可以运行 `apt-get install sqlite3 libsqlite3-dev`。

在操作系统层面安装好 SQLite3 库之后，便可以安装能让 Ruby 访问 SQLite3 数据库的 Ruby 库。该库被打包成一个名为 `sqlite3-ruby` 的 gem，可以在所有系统上通过 `gem install sqlite3` 安装，如果你不是以超级用户身份运行，在类 UNIX 操作系统上可以使用 `sudo gem install sqlite3` 安装。（关于安装 Ruby gems 的信息，请参考第 7 章。）

你可以通过以下代码检查是否一切安装成功：

```ruby
require 'sqlite3'
puts "It's all okay!" if defined?(SQLite3::Database)
```
输出：
```
It's all okay!
```

如果安装过程不顺利，附录 B 中提供了 SQLite 相关资源的链接。

### 数据库基本操作及 SQL 快速入门

要基本掌握各种数据库系统的管理，需要了解几条 SQL 命令。在本节中，我们将介绍如何创建表、向表中添加数据、检索数据、删除数据和修改数据。

在本节中，请完全从数据库的角度出发思考，暂时脱离 Ruby。关于 Ruby 如何使用 SQL 操作数据库的详细演示，将在后面的“在 Ruby 中使用 SQLite”一节中介绍。

> **注意**
> 如果你已经熟悉 SQL，可以跳过接下来的几节，直接进入“在 Ruby 中使用 SQLite”一节，查看 SQL 与 Ruby 协同工作的实例。

#### 什么是 SQL？

结构化查询语言（SQL）是一种特殊语言，通常被称为查询语言，用于与数据库系统交互。你可以使用 SQL 来创建、检索、更新和删除数据，以及创建和操作存储数据的数据结构。其基本目的是支持客户端与数据库系统之间的交互。在本节中，我将向你介绍 SQL 的语法以及如何在 Ruby 中使用它。

请注意，本节仅是对 SQL 非常基础的介绍，因为对 SQL 进行全面深入的讲解超出了本书的范围。

另外需要注意的是，不同的数据库系统使用和实现 SQL 的方式可能差异很大，因此以下各节仅涵盖那些相当标准且能让你执行基本数据操作的内容。

如果你想在家中动手实践，可以使用命令行客户端 `sqlite3` 来创建数据库并对其执行 SQL 查询，无需涉及 Ruby。只需运行 `sqlite3 test.db`，其中 `test.db` 是你选择的数据库文件名。然后你可以输入 SQL 语句并按回车键执行。要退出客户端，可以在单独一行输入 `.quit` 并按回车键。

> **注意**
> 还有一些库可以免去编写 SQL 来操作数据库的必要。我们在本章末尾提到了一些这类库。无论如何，至少了解 SQL 的工作原理从长远来看对你是有益的。

#### CREATE TABLE

在向数据库添加数据之前，需要创建一个或多个表来存储数据。要创建一个表，你需要知道要在其中存储什么内容、给它起什么名字，以及要存储哪些属性。

对于你的 `people` 表，你需要有 `name`、`job`、`gender` 和 `age` 列，以及一个用于与其他表建立关系的唯一 `id` 列。创建表时，使用以下语法：

```sql
CREATE TABLE table_name (
column_name data_type options,
column_name data_type options,
...,
...
);
```

> **注意**
> SQL 命令通常用大写字母书写以保持清晰（并且这有点传统）。不过你并非必须这样做。然而，表名和属性在某些数据库系统中可能区分大小写，因此对于这些内容，请坚持使用小写！

因此，对于你的 `people` 表，应使用以下语法：

```sql
CREATE TABLE people (
id integer primary key,
name varchar(50),
job varchar(50),
gender varchar(6),
age integer);
```

这条 SQL 命令创建了一个 `people` 表，并为它分配了五个列。`name`、`job` 和 `gender` 列的数据类型都是 `VARCHAR`，表示它们是可变长度的字符字段。简单来说，这意味着它们可以包含字符串。括号中的数字指该字符串的最大长度，因此 `name` 列最多可容纳 50 个字符。

> **注意**
> SQLite 是一个相当务实的数据库，它会忽略大多数与 SQL 数据类型相关的约定。几乎任何形式的数据都可以放入任何类型的列中。SQLite 会忽略这些 `VARCHAR` 列的最大长度。这是 SQLite 非常适合快速简便开发的原因之一，但对于关键系统来说却不那么理想！

`id` 列带有 `primary key` 选项。这意味着 `id` 列是每一行的主要引用，并且每个行的 ID 必须是唯一的。这意味着 SQLite 会自动为每一行分配一个唯一的 ID，因此你无需在每次添加新行时自行指定。

#### INSERT INTO

你使用 `INSERT` 命令向表中添加行：

![插入行示意图](../images/340896_4_En_9_Chapter/340896_4_En_9_Figa_HTML.gif)

首先，指定要添加行的表，然后列出想要填充的列，最后传入用于填充该行的值。

如果 `VALUES` 之后传入的数据顺序正确，你可以省略列列表：

```sql
INSERT INTO people VALUES ("Chris Scott", 25, "Male", "Technician");
```

> **注意**
> 这个特定的 `INSERT` 语句在你的 `people` 表上会导致错误！因为它缺少了 `id` 列。

然而，像第一个示例那样预先指定列会更安全、更方便。第二个示例清楚地说明了为什么这样做更好，因为很难判断哪项数据对应哪一列。

没有指定数据的列将自动使用 `CREATE TABLE` 语句中为该表指定的默认值进行填充。对于 `people` 表，`id` 列会自动为添加的每一行分配一个唯一的 ID 编号。

### SELECT

使用 `SELECT` 命令从表中检索数据。需要指定要检索的列（或使用 `*` 通配符检索所有列）以及要从中检索数据的表，并可选地包含检索所依据的条件。例如，可能只想选择符合特定条件的某一行或某几行。

以下 SQL 语句从 `people` 表的所有行中检索所有列的数据：

```sql
SELECT * FROM people;
```

以下 SQL 语句仅从 `people` 表的 `name` 列中检索所有值（例如，“Fred Bloggs”、“Chris Scott”、“Laura Smith”）：

```sql
SELECT name FROM people;
```

以下 SQL 语句从 `people` 表中检索 `id` 列等于 `2` 的行（通常，由于 `id` 是包含唯一值的列，此类查询只会返回一行）：

```sql
SELECT * FROM people WHERE id = 2;
```

以下 SQL 语句检索 `name` 列等于“Chris Scott”的所有行：

```sql
SELECT * FROM people WHERE name = "Chris Scott";
```

以下 SQL 语句检索年龄在 20 到 40 岁之间（包含边界）的所有人：

```sql
SELECT * FROM people WHERE age >= 20 AND age <= 40;
```

SQL 中使用的条件与 Ruby 及其他编程语言中的条件有些相似，只是 `AND` 和 `OR` 这样的逻辑运算符使用纯英文书写。同样，与 Ruby 类似，可以使用括号对表达式进行分组，构建更复杂的请求。

通过向 SQL 查询附加 `ORDER BY` 子句（例如 `ORDER column_name`），还可以按特定顺序返回结果。还可以在列名后附加 `ASC` 进行升序排序，或附加 `DESC` 进行降序排序。例如，以下 SQL 语句返回 `people` 表中的所有行，并按 `name` 列降序排列（因此以 Z 开头的名字排在以 A 开头的名字之前）：

```sql
SELECT * FROM people ORDER BY name DESC;
```

以下 SQL 语句返回年龄在 20 到 40 岁之间的所有人的行，并按年龄升序排列（年龄最小的在前）：

```sql
SELECT * FROM people WHERE age >= 20 AND age <= 40 ORDER BY age ASC;
```

`SELECT` 命令的另一个有用补充是 `LIMIT`。`LIMIT` 允许限制单个查询返回的行数：

```sql
SELECT * FROM people ORDER BY name DESC LIMIT 5;
```

结合 `ORDER`，可以使用 `LIMIT` 查找数据中的极值。例如，找到最年长的人很简单：

```sql
SELECT * FROM people ORDER BY age DESC LIMIT 1;
```

这会将行按 `age` 降序排列并返回第一个结果：最大值。要找到最年轻的人，可以在排序中使用 `ASC` 代替 `DESC`。

> **注意**
> 数据库引擎会根据其数据类型自动对列进行排序。文本字符串按字母数字顺序排列，而整数和数字列则按其数值排序。

### DELETE

`DELETE` SQL 命令用于删除表中的行。可以基于 SQL 条件删除行，例如：

```sql
DELETE FROM people WHERE name="Chris";
DELETE FROM people WHERE age > 100;
DELETE FROM people WHERE gender = "Male" AND age < 50;
```

与 `SELECT` 类似，可以限制删除的数量：

```sql
DELETE FROM people WHERE age > 100 LIMIT 10;
```

在此情况下，仅删除年龄超过 100 的十行。

可以将 `DELETE` 命令视为类似 `SELECT`，但它不是返回行，而是删除它们。除此之外，格式相当相似。

### UPDATE

`UPDATE` 提供了在数据库内更新和修改信息的能力。与 `DELETE` 类似，`UPDATE` 的语法与 `SELECT` 相似。考虑以下示例：

```sql
SELECT * FROM people WHERE name = "Chris";
UPDATE people SET name = "Christopher" WHERE name = "Chris";
```

`UPDATE` 首先接受要更新行的表名，然后接受要更改的列及其新数据，最后接受更改的可选条件。下面是一些示例。

以下 SQL 语句将 `name` 列当前等于“Chris”的所有行的 `name` 列更改为“Christopher”：

```sql
UPDATE people SET name = "Christopher" WHERE name = "Chris";
```

以下 SQL 语句将 `name` 列当前等于“Chris”的行的 `name` 列更改为“Christopher”，`age` 列更改为 44：

```sql
UPDATE people SET name = "Christopher", age = 44 WHERE name = "Chris";
```

以下 SQL 语句将 `name` 列是“Chris” *并且* `age` 列等于 25 的行的 `name` 列更改为“Christopher”。因此，对于名字为 Chris 但年龄为 21 的行，此示例查询将*不会*更新：

```sql
UPDATE people SET name = "Christopher" WHERE name = "Chris" AND age = 25;
```

以下 SQL 语句将 `people` 表中每一行的 `name` 列更改为“Christopher”。这说明了构建 SQL 查询时为何需要谨慎，因为简短的语句可能带来巨大的影响！

```sql
UPDATE people SET name = "Christopher";
```

### 在 Ruby 中使用 SQLite

既然你已经安装了 SQLite，并且我们介绍了 SQL 工作原理的基础知识，那么让我们通过一个基本的演示来展示它如何与 Ruby 结合使用。为此，你将编写一个程序，能够基于本章到目前为止讨论过的 `people` 表来操作数据库。

第一步是编写能够加载或创建数据库的基本代码。`sqlite` Ruby Gem 通过 `SQLite3::Database.new` 方法简化了此过程，例如：

```ruby
require 'sqlite3'
$db = SQLite3::Database.new("dbfile")
$db.results_as_hash = true
```

从现在开始，你可以像使用本章前面使用的文件句柄一样使用 `$db`。例如，`$db.close` 会类似地关闭数据库文件，就像你关闭普通文件一样。

`$db.results_as_hash = true` 这一行使 SQLite 以哈希格式而非属性数组（如 CSV）的形式返回数据。这使得结果更易于访问。

`注意：` 数据库句柄被赋值给了一个全局变量 `$db`，这样你就可以将程序拆分成多个方法，而无需创建类。因此，你可以在任何需要的地方访问数据库句柄 `$db`。在大型程序中你不会这样做，但在此处学习使用 SQLite3 时，这样做就足够了。

为了处理关闭的情况，你将创建一个专门用于断开数据库连接并结束程序的方法：

```ruby
def disconnect_and_quit
  $db.close
  puts "Bye!"
  exit
end
```

`注意：` 请记住，你必须在使用方法之前定义它们，因此请将这些独立的方法放在源文件的顶部。

现在，让我们创建一个方法，该方法将使用 `CREATE TABLE` SQL 语句来创建用于存储数据的表：

```ruby
def create_table
  puts "Creating people table"
  $db.execute %q{
    CREATE TABLE people (
      id integer primary key,
      name varchar(50),
      job varchar(50),
      gender varchar(6),
      age integer)
  }
end
```

数据库句柄允许你使用 `execute` 方法执行任意 SQL。你只需将 SQL 作为参数传入，SQLite 就会对数据库执行该 SQL。

接下来，让我们创建一个方法，通过询问用户输入来向数据库添加新的人员：

![../images/340896_4_En_9_Chapter/340896_4_En_9_Figb_HTML.gif](img/340896_4_En_9_Figb_HTML.gif)

`注意：` 添加到 `gets` 的 `chomp` 方法会移除通过 `gets` 获取的键盘输出末尾的换行符。

`add_person` 方法的开头很普通。你依次询问人员的每个属性并将其赋值给变量。然而，这次 `$db.execute` 更有趣。在上一节中，`INSERT` SQL 语句直接在主体中包含数据，但在本方法中，你使用了问号（`?`）作为数据的占位符。

Ruby 会自动将传递给 `execute` 的其他参数替换到占位符中。这是一种保护数据库的方式。原因是，如果你直接将用户的输入插入到 SQL 中，用户可能会输入一些破坏查询的 SQL。但是，当你使用占位符方法时，`sqlite` Ruby 库会为你清理提供的数据，并确保将其放入数据库是安全的。

现在你需要一种方法来访问已输入的数据。是时候再创建一个方法了！以下代码示例展示了如何根据给定的姓名和 ID 检索相关数据：

```ruby
def find_person
  puts "Enter name or ID of person to find:"
  id = gets.chomp
  person = $db.execute("SELECT * FROM people WHERE name = ? OR id = ?", id, id.to_i).first
  unless person
    puts "No result found"
    return
  end
  puts %Q{Name: #{person['name']}
Job: #{person['job']}
Gender: #{person['gender']}
Age: #{person['age']}}
end
```

`find_person` 方法要求用户输入其要查找的人员的姓名或 ID。`$db.execute` 这一行巧妙地同时检查了 `name` 和 `id` 列。因此，只要匹配到 `id` 或 `name` 中的任意一个即可。如果未找到匹配项，则会告知用户，并且该方法会提前结束。如果找到匹配项，则提取该用户的信息并打印到屏幕上。

你可以使用一个主程序将其整合起来，该主程序充当上述四个方法的菜单系统。你已经有数据库连接代码了，因此创建菜单很简单：

```ruby
loop do
  puts %q{Please select an option:
1. Create people table
2. Add a person
3. Look for a person
4. Quit}
  case gets.chomp
  when '1'
    create_table
  when '2'
    add_person
  when '3'
    find_person
  when '4'
    disconnect_and_quit
  end
end
```

如果代码正确组合并运行，典型的首次使用过程可能如下所示：

```
Please select an option:
1. Create people table
2. Add a person
3. Look for a person
4. Quit

Creating people table
Please select an option:
1. Create people table
2. Add a person
3. Look for a person
4. Quit

Enter name:
Fred Bloggs
Enter job:
Manager
Enter gender:
Male
Enter age:

Please select an option:
1. Create people table
2. Add a person
3. Look for a person
4. Quit

Enter name or ID of person to find:

Name: Fred Bloggs
Job: Manager
Gender: Male
Age: 48
Please select an option:
1. Create people table
2. Add a person
3. Look for a person
4. Quit

Enter name or ID of person to find:
Jane Smith
No result
```

你这个快速而基础的应用仅用了几行代码就提供了从远程数据源添加和检索数据的功能！

`注意：` 你应该注意到，在上一个程序中，我们违背了本书中强调的一些最佳实践。我们使用了全局变量，并且几乎没有对代码应用任何结构。此处的目标纯粹是快速使用 SQLite3，但现在既然程序能工作了，请考虑如何显著改进其结构。

### 连接其他数据库系统

在上一节中，我们了解了 SQL 以及如何配合 SQLite 库（一个在本地机器上提供基本数据库系统的库）使用它。然而，更常见的情况是，你可能希望使用更复杂的数据库，或连接到位于其他机器上（甚至可能不由你管理）的数据库。

`Sequel` ([`https://sequel.jeremyevans.net/`](https://sequel.jeremyevans.net/)) 是一个用于 Ruby 的“数据库工具包”，它使用 DSL（领域特定语言）来抽象使用数据库的某些细节，并与用于连接各种数据库系统的库进行交互。如果你以特定方式编写代码，使用 `Sequel`，只要不使用任何数据库特定的功能，就可以在例如 MySQL 和 PostgreSQL 之间切换代码，并且它仍然可以正常工作。

`Sequel` 拥有适用于多种数据库系统的“适配器”，其中最流行的包括 MySQL、IBM DB、Oracle、PostgreSQL 和 SQLite3。它还支持各种常见的数据库功能，如预编译语句、存储过程和事务，所以如果你已经熟悉数据库的使用，这是一个非常值得研究的库。

安装 `Sequel` 很简单：

```
gem install sequel
```

安装完成后，你还需要确保为你选择的数据库安装了底层的驱动库。例如，对于 MySQL，你可以安装 `mysql2` 库。对于 PostgreSQL，则安装 `pg` 库：

```
gem install pg
```

虽然这不会是对 `Sequel` 的完整介绍，但一旦安装好，你就可以开始编写如下代码：

```ruby
require 'sequel'
require 'pg'
DB = Sequel.connect('postgres://user:password@localhost/dbname')
DB.create_table :people do
  primary_key :id
  String :first_name
  String :last_name
  Integer :age
end
people = DB[:people]
people.insert( :first_name => "Fred", :last_name => "Bloggs", :age => 32 )
puts "There are #{people.count} people in the database"
people.each do |person|
  puts person[:first_name]
end
DB.fetch("SELECT * FROM people") do |row|
  puts row[:first_name]
end
```

通过一个相对简短的程序，我们已经看到如何创建表、向表中填充数据、查询表的长度，以及以两种不同的方式在表中查找行。正如你可能会注意到的，这比直接使用数据库驱动库（就像我们之前使用 `sqlite3` 库那样）要直接得多！

`注意：`
在上面的程序中，你可以 `require` 引入 `sqlite3`，然后将代码的第一行改为 `DB = Sequel.sqlite`，以创建一个临时的、基于内存的 SQLite 数据库。如果你无法访问 PostgreSQL 服务器，这将允许你运行该代码。

关于使用 `Sequel` 的更多信息，请参考 [`https://sequel.jeremyevans.net/`](https://sequel.jeremyevans.net/)。

### ActiveRecord：一窥究竟

到目前为止，在本章中，你一直在直接操作数据库，并且不得不学习一门全新的语言：SQL。与之前将数据放入文本文件相比，在使用 SQL 编写代码时操作数据库可以使事情更加高效和可靠，但 ActiveRecord 使其更加简单（甚至比 `Sequel` 还要简单）。ActiveRecord 是 Ruby on Rails 框架的产物，我们将在第 13 章中介绍该框架，但它也可以独立使用。ActiveRecord 将在那一章中进行更深入的讲解，但在这里值得做一个简要的介绍。

ActiveRecord 抽象了 SQL 的细节，使得可以像你使用 PStore 那样，以面向对象的方式关联数据库中的项目。

ActiveRecord 为你提供了与行对应的对象和与表对应的类，你可以使用 Ruby 语法处理数据，如下所示：

```ruby
person = Person.where(name: "Chris").first
person.age = 50
person.save
```

这段代码会搜索 `people` 表，找到 `name` 列匹配 "Chris" 的那一行，并将与该行对应的一个对象放入 `person` 中。ActiveRecord 为该行的所有列提供了属性，因此更改 `age` 列就像给对象的属性赋值一样简单。但是，一旦对象的值被更改，你需要调用 `save` 方法将更改保存回数据库。

`注意：`
从 `Person` 类到 `people` 表的复数化是 ActiveRecord 功能的自动组成部分。

前面的代码可以替代如下 SQL：

```sql
SELECT * FROM people WHERE name = "Chris";
UPDATE people SET age = 50 WHERE name = "Chris";
```

即使熟悉 Ruby 的 SQL 专家也往往觉得 Ruby 的语法更自然，尤其是在 Ruby 程序的范围内。如果两套功能都可以仅用 Ruby 提供，那么就不必在同一个程序中混合使用两种不同的语言。

ActiveRecord 将在第 13 章中再次介绍。

## 总结

本章我们探讨了数据如何流入和流出 Ruby 程序。首先，我们了解了 I/O 流的底层概念，然后迅速转向数据库的实用主义。数据库提供了一种以更抽象的方式处理数据的方法，而无需担心数据在计算机文件系统上的底层结构。实际上，数据库可以位于内存中，也可以位于完全不同的机器上，而我们的代码可以保持不变。

让我们回顾一下本章涵盖的主要概念：

-   *I/O*：输入/输出。指在计算机上通过各种方式（通常通过 I/O 流）接收输入和发送输出的概念。
-   *I/O 流*：一种可以发送和/或接收数据的通道。
-   *标准输入 (stdin)*：与应用程序接受数据的默认方式（通常是键盘）相关的流。
-   *标准输出 (stdout)*：与应用程序输出数据的默认方式（通常是屏幕）相关的流。
-   *文件指针*：对文件内当前“位置”的抽象引用。
-   *数据库*：一种有组织的数据集合，其结构设计便于通过程序进行访问。
-   *CSV（逗号分隔值）*：一种用逗号分隔属性来组织数据的方式。CSV 可以存储在纯文本文件中。
-   *编组*：将活的数据结构或对象转换为一组扁平数据的过程，这些数据可以存储在磁盘上、通过网络发送，然后在其他地方或稍后用于重建原始的数据结构或对象。
-   *表*：按行组织、包含多列的数据集合，其中每一列代表每一行的不同属性。数据库中通常有多个表，包含不同类型的数据。
-   *SQLite*：一种开源、公共领域的单用户本地关系型数据库 API 和库。它支持 SQL 作为其查询语言。
-   *MySQL*：一种开源关系型数据库系统，有社区版和专业版。由 MySQL AB 维护。虚拟主机公司通常提供 MySQL 数据库支持。
-   *PostgreSQL*：一个在 BSD 许可证下授权的免费、开源关系型数据库系统，允许在商业产品中重新打包和销售。与 MySQL 相比，PostgreSQL 通常被认为性能更高、更符合 SQL 标准，尽管在撰写本文时它不那么流行。
-   *主键*：表中一列（或多列），其数据能唯一标识每一行。
-   *SQL（结构化查询语言）*：一种专门为在关系型数据库系统中创建、修改、检索和操作数据而设计的语言。
-   *ActiveRecord*：一个将数据库、行、列和 SQL 抽象为标准 Ruby 语法的库，使用类和对象实现。它是 Ruby on Rails 框架的主要组成部分，将在第 13 章介绍。

具备了加载、操作和存储数据的能力，你能开发的有用 Ruby 应用程序数量将显著增加。很少有应用程序完全依赖于每次手动输入的数据，而访问文件和数据库使得构建能够随时间推移用于管理数据的强大系统变得容易。

接下来，在第 10 章中，我们将探讨几种让你的应用程序和库面向世界公开的方法。