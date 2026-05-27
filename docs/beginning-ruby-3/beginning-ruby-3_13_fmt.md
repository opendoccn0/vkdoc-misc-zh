# 8. 文档、错误处理、调试与测试

在本章中，我们将探讨开发可靠程序的一些更精细的环节：文档、错误处理、调试和测试。这些任务并非大多数人认为的“开发”工作，但它们对整个流程的重要性与常规编码任务不相上下。如果你不编写文档、调试和测试代码，那么除了你自己，其他人很难以高成功率在你的代码上开展工作，而且你还面临着发布有缺陷的脚本和应用程序的风险。

本章将演示如何生成文档、处理程序中的错误、测试代码的效率，以及如何确保你的代码（大部分）没有 bug，这些都将使用 Ruby 自带的工具来完成。

## 文档

即使你是唯一使用和处理 Ruby 代码的人，随着时间的推移，你也难免会忘记代码是如何组织以及它是如何工作的细节。为了防止对代码的遗忘，你应该在开发代码时就为其编写文档。

在过去，文档通常由第三方而非开发者完成，或者是在大部分开发完成后才编写。尽管开发者会在代码中使用注释，但真正高质量的、能让其他开发者和用户在不看源代码的情况下就能理解的文档，往往是事后才考虑的事情。

Ruby 提供了一个名为 `RDoc`（即 “Ruby Documentation” 的缩写）的实用工具，让你在创建代码的同时非常轻松地为其编写文档。

### 使用 RDoc 生成文档

`RDoc` 自称为“Ruby 源代码的文档生成器”。它是一个读取你的 Ruby 源代码文件并创建结构化 HTML 文档的工具。它包含在标准的 Ruby 发行版中，因此易于查找和使用。

`RDoc` 能够理解大量的 Ruby 语法，并且无需太多提示就能为类、方法、模块以及众多其他 Ruby 结构创建文档。

`RDoc` 可以识别的代码注释方式，是在你想要记录的类、方法或模块的定义之前留下注释，例如：

```ruby
# 这个类存储关于人的信息。
class Person
  attr_accessor :name, :age, :gender
  # 创建 person 对象并存储其姓名
  def initialize(name)
    @name = name
  end
  # 将这个人的姓名打印到屏幕上
  def print_name
    puts "Person called #{@name}"
  end
end
```

这是一个使用注释进行文档记录的简单类。它本身已经可读性很强，但 `RDoc` 可以在几秒钟内将其转换为一套漂亮的 HTML 文档。

要使用 `RDoc`，只需在命令行中运行 `rdoc <源文件名>.rb`，如下所示：

```bash
rdoc person.rb
```

> **注意**
> 在 Linux 和 OS X 上，这通常可以直接“开箱即用”（只要包含 `RDoc` 的目录（通常是 `/usr/bin` 或 `/usr/local/bin`）在路径中）。在 Windows 上，可能需要在 `rdoc` 前加上其完整路径，或者将其添加到 PATH 环境变量中。

该命令告诉 `RDoc` 处理 `person.rb` 并生成 HTML 文档。默认情况下，它会在当前目录下创建一个名为 `doc` 的目录，并将 HTML 和 CSS 文件放置其中。`RDoc` 完成后，你可以打开 `doc` 目录中的 `index.html`，应该会看到一些基本的文档，如图 8-1 所示。

![../images/340896_4_En_8_Chapter/340896_4_En_8_Fig1_HTML.jpg](img/340896_4_En_8_Fig1_HTML.jpg)

图 8-1

从 Web 浏览器中看到的基本 `RDoc` HTML 输出

HTML 文档显示在三个顶部框架中，分别包含指向文档化文件、类和方法的链接，以及底部的一个主框架，其中包含当前正在查看的文档。顶部三个框架让你只需单击一下即可在各个类和方法之间跳转。在一套大型文档中，这很快就会变得非常有用。

当查看 `Person` 类的文档时，文档会显示它包含哪些方法、这些方法的文档说明，以及该类为其对象提供的属性。`RDoc` 完全根据源代码和你的注释来解析这些信息。

### RDoc 技术

在上一节中，你通过源文件中的一些简单注释让 `RDoc` 生成了文档。然而，在如此小的示例中，`RDoc` 几乎无法发挥其真正作用，它的真正强大之处体现在你处理大型项目并使用其高级功能时。本节将涵盖其中一些功能，以便你能正确地为你的大型项目代码添加注释。

> **注意**
> 以下各节仅对 `RDoc` 的一些功能进行了基本概述。要阅读 `RDoc` 的完整文档并了解本书范围之外的功能，请访问 `RDoc` 官方网站：[`https://ruby.github.io/rdoc/`](https://ruby.github.io/rdoc/)。

### 为整个项目生成文档

之前你使用 `rdoc` 加上文件名来为单个文件生成文档。然而，对于大型项目，你可能需要处理数百个文件。如果你运行 `RDoc` 时不提供任何文件名，`RDoc` 将处理当前目录及其所有子目录下找到的所有 Ruby 文件。完整的文档会像之前一样放在 `doc` 目录中，整个文档集可从 `index.html` 获取。

#### 基本格式

使用 `RDoc` 格式化文档非常简单。`RDoc` 会自动识别注释中的段落，甚至能利用间距来识别结构。以下是 `RDoc` 能识别的一些格式化示例：

```ruby
#= 这是一级标题
#
#
#* 外部列表的第一项
#  * 内部列表的第一项
#  * 内部列表的第二项
#* 外部列表的第二项
#  * 该内部列表的唯一一项
#
#== 这是二级标题
#
#访问 https://www.apress.com
#
#== 文本格式功能测试
#
#想看到 **粗体** 或 _ 斜体 _ 文本吗？你甚至可以
#通过用加号符号包裹，嵌入+看起来像代码的文本+。
#缩进的代码将自动格式化：
#
# class MyClass
#  def method_name
#    puts "test"
#  end
# end
class MyClass
end
```

如果用 `RDoc` 处理这段代码，你会得到如图 8-2 所示的结果。要了解更多关于 `RDoc` 通用格式功能的信息，最好的方法是查看那些为 `RDoc` 做了大量准备的现有代码，比如 Ruby on Rails 框架的源代码，或者参考 [`https://ruby.github.io/rdoc/RDoc/Markup.html`](https://ruby.github.io/rdoc/RDoc/Markup.html) 上的文档。

![../images/340896_4_En_8_Chapter/340896_4_En_8_Fig2_HTML.jpg](img/340896_4_En_8_Fig2_HTML.jpg)

图 8-2 — `RDoc` 如何渲染格式功能测试文件

### 修饰符与选项

即使开发者对 `RDoc` 了解不多，它也能正常工作。但要想充分利用 `RDoc`，就必须了解它的一些功能如何运作以及如何自定义。`RDoc` 在注释中支持多种修饰符，同时也提供了大量的命令行选项。

#### `:nodoc:` 修饰符

默认情况下，`RDoc` 会尝试使用它认为相关的所有内容来构建文档。然而，有时你可能希望 `RDoc` 忽略某些模块、类或方法，特别是当你还没有为它们编写文档时。要让 `RDoc` 以这种方式忽略某些内容，只需在模块、类或方法定义后跟上注释 `:nodoc:`，如下所示：

```ruby
# 这是一个什么都不做的类
class MyClass
  # 这个方法已被记录
  def some_method
  end
  def secret_method #:nodoc:
  end
end
```

在这个例子中，`RDoc` 将忽略 `secret_method`。

`:nodoc:` 仅直接作用于它所放置的元素上。如果你希望 `:nodoc:` 应用于当前元素及其所有子元素（例如，一个类中的所有方法），可以这样做：

```ruby
# 这是一个什么都不做的类
class MyClass #:nodoc: all
  # 这个方法已被记录（是吗？）
  def some_method
  end
  def secret_method
  end
end
```

现在，`MyClass` 中的所有内容 *都* 不会被 `RDoc` 记录。

#### 开启和关闭 `RDoc` 处理

你可以使用 `#++` 和 `#--` 来临时停止 `RDoc` 处理注释，如下所示：

```ruby
# 此区域被记录，并由 RDoc 读取。
#--
# 此区域对 RDoc 隐藏，可以包含开发者
# 笔记、开发者之间的私人消息等。
#++
# RDoc 在此处（++之后）重新开始处理。
```

这个功能在你想要留下仅供自己参考而不对外公开的注释时特别理想。

> **注意：** `RDoc` 不会处理方法内部的注释，因此你普通的代码注释不会出现在生成的文档中。`RDoc` 也不会处理那些与其他注释之间有空行的注释。

### 命令行选项

与大多数命令行应用程序（包括 Ruby 本身）一样，你可以为 `RDoc` 提供许多选项，如下所示：

- `--all`：通常 `RDoc` 只处理公开方法，但 `--all` 会强制 `RDoc` 记录源文件中的 *所有* 方法。
- `--fmt <格式名称>`：以特定格式生成文档（当前包括 `darkfish`、`pot` 和 `ri`）。
- `--help`：获取使用 `RDoc` 命令行选项的帮助，并查看哪些输出格式化器可用。
- `--main <名称>`：将作为文档主索引页面的类、模块或文件设置为 `<名称>`（例如，`rdoc --main MyClass`）。

在任何命令行选项之后，`rdoc` 后面可以加上你希望 `RDoc` 为其生成文档的文件名。或者，如果你什么都不指定，`RDoc` 将遍历当前目录及其所有子目录，并为你的整个项目生成文档。

> **注意：** `RDoc` 支持的命令行选项远不止这些，它们都在 `RDoc` 的官方文档中有详细说明。或者，你可以在命令行中执行 `rdoc --help` 来获取其选项列表。

## 调试与错误

错误难免发生。你开发的程序不可避免会包含 bug，并且你无法立即看出错误是什么。正则表达式中一个字符的位置错误，或者数学符号的一个拼写错误，都可能决定一个程序是稳定可靠，还是不断抛出错误或生成不期望的输出。

### 异常与错误处理

异常是程序中发生错误时触发的事件。异常可能会导致程序立即退出并显示错误消息，或者可以被程序中的*错误处理*例程处理，从而以合理的方式从错误中恢复。

例如，一个程序可能依赖于网络连接（如互联网），如果网络连接不可用，程序在尝试使用网络时就会产生错误。代码可以处理这个异常，并先向屏幕打印一条对用户友好的错误消息，而不是生硬地终止并显示一条晦涩难懂的错误信息。或者，程序可能具有一种离线工作的机制，你可以利用尝试访问不可达网络或服务器时所抛出的异常，从而切换到那种操作模式。

#### 引发异常

在 Ruby 中，异常被封装为 `Exception` 类或其众多子类的对象。Ruby 预定义了许多处理不同类型错误的异常类，例如 `NoMemoryError`、`StandardError`、`RuntimeError`、`SecurityError`、`ZeroDivisionError` 和 `NoMethodError`。你可能已经在使用 `irb` 时，于错误信息中见过其中一些。

当异常被*引发*（异常在程序执行过程中发生时，我们称之为被*引发*），Ruby 会立即回溯调用当前例程的例程树（称为*调用栈*），并寻找能够处理该特定异常的例程。如果找不到任何错误处理例程，程序将退出并显示原始错误信息，例如：

```irb
irb(main):001:0> puts 10 / 0
ZeroDivisionError (divided by 0)
from (irb):1:in `/'
from (irb):1
```

此错误信息表明引发了类型为 `ZeroDivisionError` 的异常，因为你试图用十除以零。

当你执行不正确的操作时，Ruby 会自动引发异常，你也可以从自己的代码中引发异常。这通过使用 `raise` 方法，并利用现有的异常类或创建继承自 `Exception` 类的自定义异常来实现。

标准异常类之一是 `ArgumentError`，当传递给方法的参数存在严重缺陷时使用。如果向你自己的方法提供了错误的数据，你可以使用此类作为异常：

```ruby
class Person
  def initialize(name)
    raise ArgumentError, "No name present" if name.empty?
  end
end
```

如果你从 `Person` 创建一个新对象并提供空名称，将会引发异常：

```ruby
fred = Person.new('')
ArgumentError: No name present
```

> **注意：** 你可以完全不附带参数地调用 `raise`，这会引发一个通用的 `RuntimeError` 异常。但这并非良好实践，因为该异常不会有任何消息或含义。如果可能，始终为 `raise` 提供消息和异常类。

然而，如果你愿意，也可以创建自己的异常类型，例如：

```ruby
class BadDataException < RuntimeError
end

class Person
  def initialize(name)
    raise BadDataException, "No name present" if name.empty?
  end
end
```

这次你创建了一个 `BadDataException` 类，它继承自 Ruby 标准的 `RuntimeError` 异常类。

现在，使用错误类型的参数创建新对象会引发 `BadDataException`：

```ruby
fred = Person.new('')
BadDataException (No name present)
```

此时，引发不同类型的异常有何用处可能看起来毫无意义。原因在于，你可以通过错误处理代码以不同方式处理不同的异常，这正是你接下来要做的。

#### 处理异常

在上一节中，我们探讨了异常的工作方式。当异常被引发时，会中断程序的执行，并沿着调用栈回溯，寻找能够处理该异常的代码。如果找不到异常处理程序，程序将停止执行，并显示包含异常信息的错误消息后终止。

然而，在大多数情况下，因为单个错误就停止程序是没有必要的。错误可能很小，或许还有备选方案可以尝试。因此，可以对异常进行*处理*。在 Ruby 中，使用 `rescue` 子句，配合 `begin` 和 `end`，来定义处理异常的代码块，例如：

```ruby
begin
  puts 10 / 0
rescue
  puts "You caused an error!"
end
# You caused an error!
```

在此例中，`begin` 和 `end` 定义了要执行的代码段，如果其中出现异常，则由 `rescue` 块内的代码进行处理。首先，你尝试计算十除以零，这会引发一个 `ZeroDivisionError` 类的异常。然而，由于处于包含 `rescue` 部分的代码块内，异常会被该 `rescue` 部分中的代码处理。程序不会因 `ZeroDivisionError` 而终止，而是将文本 "You caused an error!" 打印到屏幕上。

这在依赖于外部数据源的程序中变得非常重要。思考以下伪代码：

```ruby
data = ""
begin
  data = get_web_page("http://example.com")
rescue
  puts "The Web page could not be loaded! Using default data instead."
  data = File.read("default_data.txt")
end
puts data
```

这段代码展示了处理异常为何极其有用。如果获取网页内容失败（例如，未连接到互联网），错误处理程序会捕获异常，向用户提示错误，然后从本地文件加载数据——这绝对比立即退出程序要好得多！

在上一节中，我们探讨了如何创建自己的异常类，其动机在于可以以不同方式捕获不同类型的异常。例如，对于代码中的严重缺陷与简单的错误（如网络连接缺失），你可能希望做出不同的反应。也可能存在你想忽略的错误，以及你只希望处理的特定异常。

`rescue` 的语法使得以不同方式处理不同异常变得容易：

```ruby
begin
  ... 此处为代码 ...
rescue ZeroDivisionError
  ... 此处为捕获零除异常的代码 ...
rescue YourOwnException
  ... 此处为捕获另一种类型异常的代码 ...
rescue
  ... 此处为捕获所有其他类型异常的代码 ...
end
```

此代码包含多个 `rescue` 块，每个块根据所引发异常的类型决定是否执行。如果在 `begin` 和 `rescue` 块之间的代码中引发了 `ZeroDivisionError`，则执行 `rescue ZeroDivisionError` 代码来处理异常。

#### 处理传递的异常

除了使用不同的代码块处理不同类型的异常外，还可以*接收*异常并使用它们。这通过在 `rescue` 块上添加一点额外语法来实现：

```ruby
begin
  puts 10 / 0
rescue => e
  puts "You caused the error -> #{e.class}"
end
# ZeroDivisionError
```

这不仅仅是当异常被引发时执行某些代码，异常对象本身被赋值给变量 `e`，之后你可以随心所欲地使用该变量。如果异常类包含你想访问的额外功能或属性，这将特别有用。

### 捕获与抛出（Catch and Throw）

虽然创建自己的异常和异常处理器对于解决错误情况很有用，但有时你希望在正常运行期间，能够以一种类似于异常的方式跳出执行线程（例如，一个循环），而实际上并不产生错误。为此，Ruby 提供了两种方法：`catch` 和 `throw`。

`catch` 和 `throw` 的工作方式与 `raise` 和 `rescue` 略有相似之处，但它们使用的是符号（symbol）而非异常。它们被设计用于没有发生错误，但需要快速跳出嵌套循环、方法调用或类似场景的情况。

下面的示例使用 `catch` 创建了一个代码块。如果使用 `:finish` 符号调用 `throw`，则带有 `:finish` 符号作为参数的 `catch` 块会立即终止（并继续执行该块之后的任何代码）：

```ruby
catch(:finish) do
  1000.times do
    x = rand(1000)
    throw :finish if x == 123
  end
  puts "生成了 1000 个随机数，没有生成 123！"
end
```

在 `catch` 块内部，你生成了 1000 个随机数，如果随机数等于 123，则立即使用 `throw :finish` 跳出该块。但是，如果你成功生成了 1000 个随机数而没有生成 123，那么循环和代码块都会完成，你将看到该消息。

`catch` 和 `throw` 不必直接位于同一作用域中。`throw` 可以从 `catch` 块内部调用的方法中工作：

```ruby
def generate_random_number_except_123
  x = rand(1000)
  throw :finish if x > 123 && x < 200
end

catch(:finish) do
  1000.times { generate_random_number_except_123 }
  puts "生成了 1000 个随机数，没有生成 123！"
end
```

这段代码的运行方式与第一个示例相同。当 `throw` 在当前作用域中找不到使用 `:finish` 符号的代码块时，它会沿着调用栈向上回溯，直到找到为止。

### Ruby 调试器

调试是修复代码中缺陷的过程。这个过程可以简单到修改一小段程序、运行它、监控输出，然后一遍又一遍地重复这个过程，直到输出正确且程序行为符合预期。

然而，不断地编辑和重新运行程序，无法让你深入了解代码内部实际发生的情况。有时你想知道程序执行到某个特定点时每个变量包含什么值，或者你可能想强制让某个变量包含特定值。你可以使用 `puts` 来显示变量在程序中特定点的值，但频繁插入调试技巧很快会让你的代码变得混乱。

调试工具可以（如果你愿意）逐行单步执行（step）你的代码，设置断点（breakpoints，即程序执行暂停以便你检查问题的地方），并调试你的代码。代码执行暂停，让你可以控制分析变量和运行方法。这有点像 `irb`，只不过你不需要键入整个程序。你可以指定程序的文件名，然后就好像你在该程序内部操作一样。

Ruby 自带了一个调试器，但在编写本书时，它已不再是开发者调试代码的主要方式。目前有两种常用的调试器：`Pry` 和 `byebug`。由于 `byebug` 在 Rails 中默认可用，我们将在本书中介绍它。你需要安装 `byebug` 才能在 Ruby 中使用它。运行以下命令安装 `byebug`：

```bash
gem install byebug
```

例如，创建一个名为 `debugtest.rb` 的基本 Ruby 脚本：

```ruby
i = 1
j = 0
until i > 1000000
  i *= 2
  j += 1
end
puts "i = #{i}, j = #{j}"
```

如果你用 `ruby debugtest.rb` 运行这段代码，会得到以下结果：

```
i = 1048576, j = 20
```

但是，如果你像这样用 `byebug` 运行它：

```bash
byebug debugtest.rb
```

你会看到类似这样的内容出现：

```
=> 1: i = 1
2: j = 0
3: until i > 1000000
4:   i *= 2
5:   j += 1
6: end
7: puts "i = #{i}, j = #{j}"
8:
(byebug)
```

这意味着调试器已加载。代码的每一行都编了号，并且有一个指向当前执行行的箭头（hash rocket）告诉你调试器暂停的位置（在此例中是第一行）。在我们的示例中，Ruby 将要解释的下一行是第 1 行。

你也可以在代码中的任何位置放置 `byebug` 语句，以便在该行停止执行：

```ruby
require 'byebug'
i = 1
j = 0
byebug
until i > 1000000
  i *= 2
  j += 1
end
puts "i = #{i}, j = #{j}"
```

使用 `byebug` 语法意味着我们可以用 ruby 解释器来运行程序：

```bash
ruby debugtest.rb
```

这将输出以下内容：

```
1: require 'byebug'
2:
3: i = 1
4: j = 0
5: byebug
=> 6: until i > 1000000
7:   i *= 2
8:   j += 1
9: end
10: puts "i = #{i}, j = #{j}"
(byebug)
```

将 `byebug` 语句直接放在源代码中，可以更精确地控制调试器在何处停止程序执行。这种方法被开发者更常使用。

`byebug` 的功能类似于 `irb`，你可以直接在提示符下输入表达式和语句。然而，它的主要优势在于，你可以使用特殊命令来逐行运行 `debugtest.rb` 或设置断点。

以下是一些在调试器提示符下使用的有用命令。要使用命令，你可以输入单词的第一个字母或整个单词：

- `(s)tep` (单步执行): 运行程序的下一行。会步入方法调用。每执行一步后，你可以检查变量、更改值等等。这允许你追踪 bug 发生的精确位置。如果想一次执行多行，可以在 `step` 后跟想执行的行数，例如 `step 2` 执行两行。

- `(n)ext` (下一步): 运行程序的下一行。功能与 `step` 相同，但 `next` 会“跳过”方法调用。

- `(c)ontinue` (继续): 继续运行程序而不单步执行。程序会一直运行，直到程序结束或遇到断点。

- `(b)reak` (断点): 在当前行号设置一个断点。这意味着如果你用 `continue` 继续执行，程序将运行到断点处并再次停止。这在循环中停止执行时非常有用。

- `backtrace (bt` 或 `w)` (回溯): 显示当前的调用栈（stack trace）。如果你想查看当前方法之前调用了哪些方法，这很有用。

- `(q)uit` (退出): 退出调试器。

- `restart` (重启): 重新启动程序以及 `byebug`。

你可以通过输入变量名并按 Enter 键来查看变量的内容。此外，你可以运行当前上下文中可用的任何方法或实例化任何类。我建议你尝试不同的命令，并查看 `byebug` 的文档，你可以在 [`https://github.com/deivid-rodriguez/byebug`](https://github.com/deivid-rodriguez/byebug) 找到它。

## 测试

测试是现代软件开发中一个强大的组成部分，能够帮助你解决许多开发中的棘手问题。如果没有完善的测试系统，你永远无法确信自己的应用毫无漏洞。有了好的测试系统，虽然可能只能达到 99%的无漏洞状态，但这已经是巨大的进步。

此前，我们探讨了如何处理显式错误，但有时程序在特定情况下仍可能表现异常。例如，某些数据可能导致算法返回错误结果，或者产生虽不合法却未触发显式错误的无效数据。

解决这些问题的方法之一是调试代码，正如你所见，但调试一次只能解决一个问题。你可能通过调试修复了一个问题，却引发了更多其他问题！因此，仅靠调试已被视为一种低效的排错方式，而测试代码的整体功能变得至关重要。

过去，用户和开发者可能通过执行特定操作并观察结果来手动进行测试。如果发生错误，就修复该漏洞并继续测试。确实，曾有一段时间，仅仅依靠用户反馈作为测试机制是普遍做法。

然而，随着测试驱动开发（通常也称为测试优先开发）迅速普及，情况已发生巨变。这种新理念彻底颠覆了传统的软件开发实践。Ruby 开发者一直走在前列，积极推广和倡导这一技术。

### 测试驱动开发的核心理念

测试驱动开发是一种技术：开发者在编写系统代码之前，先创建一套让系统通过的测试，然后严格运用这些测试来维护代码的完整性。不过，在较为宽松的形式下，它也可以指为任意代码实现测试的技术，即使你不一定在测试代码之前创建这些测试。

**注意：** 本节仅提供测试驱动开发的基础概述。这一主题内容极其丰富，如果你想深入学习，可以查阅许多相关书籍和资源。维基百科上的相关条目 [`https://en.wikipedia.org/wiki/Test-driven_development`](https://en.wikipedia.org/wiki/Test-driven_development) 是一个很好的起点。

例如，你可能会为 `String` 添加一个简单方法，用于将文本转换为标题格式：

```ruby
class String
  def titleize
    self.capitalize
  end
end
```

你的意图是创建一个方法，能将 "this is a test" 转换为 "This Is A Test"，即让字符串看起来像标题。因此，`titleize` 使用 `capitalize` 方法对当前字符串进行首字母大写处理。如果你急于求成或不想测试代码，一旦代码发布到真实环境中，灾难很快就会降临。`capitalize` 仅将字符串的第一个字母大写，而不是整个字符串！

```
puts "this is a test".titleize
```
```
This is a test
```

这并非预期行为！然而，使用测试驱动开发，你可以先编写一些测试来演示你期望的结果，从而避免发布有缺陷代码的痛苦：

```ruby
raise "Fail 1" unless "this is a test".titleize == "This Is A Test"
raise "Fail 2" unless "another test 1234".titleize == "Another Test 1234"
raise "Fail 3" unless "We're testing titleize".titleize == "We're Testing Titleize"
```

除非 `titleize` 的输出符合预期，否则这三行代码会抛出异常。

**注意：** 这些测试也称为断言，因为它们断言某个条件为真。

如果 `titleize` 通过了这三项测试，那么对于其他示例，其功能也应该是正常可预期的。

**注意：** 用于测试单个组件或特定功能集的一组测试或断言被称为测试用例。

你当前的代码在这个测试用例的第一个测试中就失败了，所以让我们编写代码使其正常工作：

```ruby
class String
  def titleize
    self.gsub(/\b\w/) { |letter| letter.upcase }
  end
end
```

这段代码获取当前字符串，找到所有单词边界（使用 `\b`），传入每个单词的首字母（通过 `\w` 获取），并将其转换为大写。大功告成了吗？再次运行三个测试：

```
RuntimeError (Fail 3)
```

为什么测试 3 会失败？

```
puts "We're testing titleize".titleize
```
```
We'Re Testing Titleize
```

`\b` 并不够智能，无法检测真正的单词边界。它仅仅使用空格或“非单词”字符来区分单词和非单词。因此，在 "We're" 中，*W* 和 *R* 都被大写了。你需要调整代码：

```ruby
class String
  def titleize
    self.gsub(/\s\w/) { |letter| letter.upcase }
  end
end
```

如果你确保要大写的字母前面的字符是空格，那么你现在保证是在扫描一个真正的新单词。

重新运行测试：

```
RuntimeError: Failed test 1
```

你又回到了原点。

你遗漏了一点：在单词前查找空格无法让*每个字符串的第一个单词*首字母大写，因为这些字符串*以字母开头，而不是空格*。这听起来微不足道，但很好地展示了简单的函数会变得多么复杂，以及为什么测试对于消除错误如此至关重要。然而，最终的解决方案很简单：

```ruby
class String
  def titleize
    self.gsub(/(\A|\s)\w/){ |letter| letter.upcase }
  end
end
```

如果你再次运行测试，你会注意到它们全部顺利通过。成功了！

这个基本例子有力地说明了测试为何重要。小小的改动可能导致功能的巨大变化，但有了可信的测试集，你可以专注于解决问题，而不是担心现有代码是否存在漏洞。

与其编写代码然后等待错误出现，不如主动确定代码应有的行为，并在结果与预期不符时立即采取行动。

#### 单元测试

在上一节中，你使用 `raise`、`unless` 和 `==` 创建了一些基础测试，并将方法调用的结果与预期结果进行比较。通过这种方式可以测试很多内容，但当测试数量增多时，很快就会变得混乱，因为测试没有合理的位置存放（而且你当然不希望将测试与实际的函数代码混在一起）。

幸运的是，Ruby 有两个流行的测试库：`Minitest` 和 `RSpec`。这些代码库让测试变得简单，并将测试用例组织成清晰的结构。本书将使用 `Minitest`，不过 `RSpec` 也是一个流行的选择。在 Ruby 2.2 之前，`Minitest` 是随 Ruby 一同打包的。由于将 `Minitest` 作为 Ruby 核心库的一部分进行维护存在一些问题，它被移出并独立成一个代码库。要安装 `Minitest`，请运行以下命令：

```bash
gem install minitest
```

单元测试是测试驱动开发的主要组成部分，意味着你要测试程序或系统中每个独立的功能单元。`Minitest` 是 Ruby 官方用于执行单元测试的库。

`Minitest` 的优点之一是它为你提供了一套标准化的测试编写和执行框架。`Minitest` 并非让你用不一致的方式编写断言，而是提供了一套核心的断言方法供你使用。

让我们用之前的 `titleize` 方法来演示 `Minitest` 的特性，并创建一个名为 `test_titleize.rb` 的新文件：

```ruby
class String
  def titleize
    self.gsub(/(\A|\s)\w/){ |letter| letter.upcase }
  end
end

require 'minitest/autorun'

class TestTitleize < Minitest::Test
  def test_basic
    assert_equal("This Is A Test", "this is a test".titleize)
    assert_equal("Another Test 1234", "another test 1234".titleize)
    assert_equal("We're Testing", "We're testing".titleize)
  end
end
```

首先，你将 `titleize` 扩展添加到 `String` 类（通常这应该放在单独的文件中，然后通过 `require` 引入，但在这个简单示例中，我们将其与测试代码放在一起）。接下来，使用 `require` 加载 `Minitest` 类。最后，通过继承 `Minitest::Test` 创建了一个测试用例。在这个类中，你有一个方法（但你可以根据逻辑需要创建任意多个方法来分离测试），其中包含三个断言，类似于上一节中的断言。

如果你运行这个脚本，将会看到测试的执行过程：

```
Run options: --seed 45484

# Running:

.

Finished in 0.002585s, 386.8906 runs/s, 1160.6718 assertions/s.
1 runs, 3 assertions, 0 failures, 0 errors, 0 skips
```

这个输出显示测试已启动，运行了一个测试方法（这里是 `test_basic`），并且包含三个断言的一个测试方法通过了。

假设你在 `test_basic` 中添加一个肯定会失败的断言，如下所示：

```ruby
assert_equal("Let's make a test fail!", "foo".titleize)
```

然后重新运行测试：

```
Run options: --seed 4300

# Running: F

Failure:
TestTitleize#test_basic [test_titleize.rb:11]:
Expected: "Let's make a test fail!"
  Actual: "Foo"

rails test test_titleize.rb:10

Finished in 0.000813s, 1230.0124 runs/s, 1230.0124 assertions/s.
1 runs, 1 assertions, 1 failures, 0 errors, 0 skips
```

你添加了一个注定会失败的断言，它确实失败了。然而，`Minitest` 为你提供了失败原因的完整解释。利用这些信息，你可以回去修改断言或者修复导致测试失败的代码。在这个例子中，你是故意让它失败的，但如果你正常创建断言，像这样的失败就能揭示代码中的 bug。

### 更多 Minitest 断言

在上一节中，你只使用了一种断言类型 `assert_equal`。`assert_equal` 断言第一个参数和第二个参数相等（无论是数字、字符串、数组还是其他任何类型的对象）。第一个参数被认为是*预期*结果，第二个参数被认为是生成的输出，就像你之前的断言一样：

```
assert_equal("This Is A Test", "this is a test".titleize)
```

注意：`assert_equal` 还可以接受可选的第三个参数，作为断言失败时显示的消息。在某些情况下，自定义消息可能比默认的断言失败消息更有用。

你可能会发现以下几种其他类型的断言也很有用：

* `assert(<布尔表达式>)`：仅当布尔表达式不为 `false` 或 `nil` 时通过（例如，`assert 2 == 1` 将始终失败）。`refute` 与其直接相反。

* `assert_equal(预期值, 实际值)`：仅当`预期值`和`实际值`相等时通过（通过 `==` 运算符比较）。`assert_equal('A', 'a'.upcase)` 将通过。

* `refute_equal(预期值, 实际值)`：与 `assert_equal` 相反。如果`预期值`和`实际值`相等，此测试将失败。任何否定/"not"断言都可以用 `refute_` 开头，但具体使用哪种取决于个人偏好。

* `assert_raises(异常类型, ...) { <代码块> }`：仅当断言后的代码块抛出作为参数传入的一种或多种类型的异常时通过。`assert_raises(ZeroDivisionError) { 2 / 0 }` 将通过。

* `assert_instance_of(预期类, 对象)`：仅当 `对象` 属于 `预期类` 的实例时通过。

* `flunk`：是一种特殊的断言，因为它*始终*会失败。它在你尚未完全编写完测试，并想强烈提醒自己测试用例还不完整时非常有用！

注意：以上所有断言，包括 `flunk`，都可以像 `assert_equal` 一样将可选的消息参数作为最后一个参数。

你将在第 12 章中更多地使用断言和单元测试，届时你将为你构建的一个库开发一套测试。

## 基准测试与性能分析

当你的代码没有 bug 并能正确运行时，你可能认为它已经可以发布了。然而，有时代码可能效率低下并浪费系统资源。在 Ruby 1.9 之前，Ruby 解释器并不是特别快。Ruby 1.9 采用了全新的实现，比之前的版本快得多（速度提升 2 倍）。Ruby 2.x 的每个版本都有额外的改进，但 Ruby 3.0 提供了迄今为止最显著的改进（速度提升 3 倍）。有了 Ruby 3.0，Ruby 运行时对于大多数应用程序来说不再是性能问题。

既然 Ruby 这么快，为什么还要担心性能呢？虽然 Ruby 很快，但我们的代码可能不快。要验证你的代码是否足够快，可以创建一个基准测试。如果你的代码频繁运行，那么通过基准测试来测试代码性能就尤为重要。