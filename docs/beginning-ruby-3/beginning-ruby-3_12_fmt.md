# 7. 项目与库

在前面的章节中，我们通过直接使用类、对象和函数，从底层视角研究并使用了 Ruby。到目前为止，我们在小型项目中使用每一行代码都是为该特定项目从头编写的。在本章中，我们将探讨如何使用 Ruby 构建更大的项目，以及如何重用之前编写的代码。最后，我们将学习如何在你的应用程序中使用其他开发者已经编写并准备好的代码，这样你就不需要在每次创建新程序时都重新发明轮子。

本章将着眼于更宏观的层面：处理项目和库。

## 项目与使用来自其他文件的代码

随着你对 Ruby 越来越熟悉，并发现它更多的用途，你很可能希望从编写单个小型程序（少于 100 行左右）转向构建由多个部分组成的更复杂的应用程序和系统。因此，大型应用程序和系统通常被称为*项目*，并且其管理方式与简单的单文件脚本不同。

在 Ruby 中，分离功能最常见的方式是将不同的类放在不同的文件中。这使你能够编写可在多个项目中使用的类，只需将文件复制到你的另一个项目中即可。

### 基本文件包含

思考以下代码：

```ruby
puts "This is a test".vowels.join('-')
```

如果你尝试执行这段代码，你会收到一个错误，提示 `String` 类的对象 `"This is a test"` 没有 `vowels` 方法。确实如此，因为 Ruby 并没有提供这个方法。让我们为 `String` 类编写一个扩展来提供它：

```ruby
class String
  def vowels
    self.scan(/[aeiou]/i)
  end
end
```

如果这个定义与之前的 `puts` 代码包含在同一个文件中——例如，`my_test.rb`——结果将如下所示：

```
i-i-a-e
```

在这个例子中，我们用一个 `vowels` 方法扩展了 `String`，该方法使用 `scan` 返回一个包含所有元音字母的数组（末尾的 `i` 选项使正则表达式不区分大小写）。

然而，你可能想编写多个方法来添加到 `String` 中，以便在多个程序中使用。与其每次都复制粘贴代码，不如将其复制到一个单独的文件中，并使用 `require` 命令将外部文件加载到当前程序中。例如，将这段代码放在一个名为 `string_extensions.rb` 的文件中：

```ruby
class String
  def vowels
    self.scan(/[aeiou]/i)
  end
end
```

并将这段代码放在一个名为 `vowel_test.rb` 的文件中：

```ruby
require './string_extensions'
puts "This is a test".vowels.join('-')
```

如果你运行 `vowel_test.rb`，预期的结果就会显示在屏幕上。第一行代码 `require './string_extensions'` 只是从当前目录（由 `./` 表示）加载了 `string_extensions.rb` 文件，并像处理本地代码一样处理它。这意味着，在这个例子中，`vowels` 方法就可用，而这一切只需要一行代码。

默认情况下，Ruby 不会在当前目录中搜索 Ruby 文件，因此你可以像前面那样使用 `./` 来明确指定当前目录，或者使用 `require_relative`。因此，以下示例在操作上与之前的示例相同：

```ruby
require_relative 'string_extensions'
puts "This is a test".vowels.join('-')
```

除了 `require` 和 `require_relative`，你还可以使用 `load` 将外部源代码文件加载到你的程序中。例如，以下代码似乎与前面的代码功能相同：

```ruby
load 'string_extensions.rb'
puts "This is a test".vowels.join('-')
```

**注意**：`load` 需要完整的文件名，包括 `.rb` 后缀，而 `require` 则假定文件具有 `.rb` 后缀。

在这种情况下输出是相同的，但让我们尝试一个不同的例子来看看区别。将以下代码放入一个 `.rb` 文件中：

```ruby
puts "Hello from a.rb"
```

并将这段代码放入一个名为 `b.rb` 的文件中：

```ruby
require_relative 'a'
puts "Hello from b.rb"
require_relative 'a'
puts "Hello again from b.rb"
```

使用 `ruby b.rb` 运行，得到结果：

```
Hello from a.rb
Hello from b.rb
Hello again from b.rb
```

在这个例子中，`a.rb` 文件只被包含了一次。它在第 1 行被包含，`"Hello from a.rb"` 被打印到屏幕上，但当它在 `b.rb` 的第 3 行再次被包含时，什么也没有发生。相比之下，思考以下代码：

```ruby
load 'a.rb'
puts "Hello from b.rb"
load 'a.rb'
puts "Hello again from b.rb"
```

结果：

```
Hello from a.rb
Hello from b.rb
Hello from a.rb
Hello again from b.rb"
```

使用 `load`，每次你使用 `load` 方法时，代码都会被重新加载并重新处理。而 `require` 和 `require_relative` 则只处理外部文件一次。

**注意**：Ruby 程序员几乎总是使用 `require` 或 `require_relative` 而不是 `load`。只有当外部文件中的代码已更改，或者该文件包含会立即执行的活动代码时，`load` 的效果才有用。

### 来自其他目录的包含

`load`和`require`在查找文件方面有不同的方法。`load`和`require_relative`可以引入本地文件，但`require`不行。`require 'a'`会在存储驱动器上的众多其他目录中查找`a.rb`。默认情况下，这些其他目录是 Ruby 存储其自身文件和库的各种目录，尽管必要时你可以覆盖此设置。

Ruby 将用于搜索包含文件的目录列表存储在一个名为`$:`（或者，如果你愿意，也可以用`$LOAD_PATH`）的特殊变量中。你可以使用`irb`查看`$:`默认包含的内容：

```sh
$:.each { |d| puts d }
/Library/Ruby/Site/3.0.0
/Library/Ruby/Site/3.0.0/x86_64-darwin19
/Library/Ruby/Site/3.0.0/universal-darwin19.
```

**注意**

这个结果出现在我的机器上，但目录列表在你的机器上可能会有显著差异，特别是如果你使用 Windows，路径布局将完全不同，以驱动器号开头并使用反斜杠而不是正斜杠。

如果你想向其中添加目录，这很简单：

```sh
$:.push '/your/directory/here'
require 'yourfile'
```

`$:`是一个数组，因此你可以向它`push`额外的项目，或者使用`unshift`在列表开头添加一个元素（如果你希望你的目录在默认的 Ruby 目录之前被搜索——这在你想覆盖 Ruby 的标准库时很有用）。

### 逻辑与代码包含

`require`和`load`的行为都像 Ruby 程序中的普通代码。你可以将它们放在 Ruby 代码的任何位置，它们会像在该点被处理一样执行，例如：

```ruby
$debug_mode = 0
require_relative $debug_mode == 0 ? "normal-classes" : "debug-classes"
```

这是一个不太常见的例子，但它检查全局变量`$debug_mode`是否设置为`0`。如果是，则引入`normal-classes.rb`；如果不是，则引入`debug-classes.rb`。这使你能够根据变量的值包含不同的源文件，非常适合应用程序具有“常规”和“调试”模式的情况。你甚至可以编写一个完美运行的应用程序，然后使用不同的`require`来引入一整套具有新功能或实验性功能的不同文件。

一个常用的快捷方式使用数组来快速一次加载一组库，例如：

```ruby
%w{file1 file2 file3 file4 file5}.each { |file| require file }
```

这仅用两行代码就加载了五个不同的外部文件或库。然而，一些编码人员并不喜欢这种风格，因为它可能会使代码更难阅读，即使它更高效。

### 嵌套包含

通过`require`和`load`包含在其他文件中的代码，拥有与代码直接粘贴到原始文件中相同的自由度。这意味着你包含的文件可以自己调用`load`、`require`或`require_relative`。例如，假设`a.rb`包含以下内容：

```ruby
require_relative 'b'
```

而`b.rb`包含以下内容：

```ruby
require_relative 'c'
```

`c.rb`包含以下内容：

```ruby
def example
  puts "Hello!"
end
```

而`d.rb`包含以下内容：

```ruby
require_relative 'a'
example
```

当运行`d.rb`时：

```
Hello!
```

`d.rb`通过`require`包含了`a.rb`，`a.rb`包含了`b.rb`，`b.rb`包含了`c.rb`，这意味着`example`方法对`d.rb`可用。

这个功能使得构建具有相互依赖部分的大型项目变得容易，因为结构可以任意深度。

## 库

在计算机编程中，*库*是一组可以被独立程序调用但独立于这些程序存在的例程集合。例如，你可以创建一个库来加载和处理数据文件，然后从任意数量的其他程序中使用该库中的例程。

在本章前面，我们研究了如何使用`require`命令将外部文件加载到 Ruby 程序中，并且在第 6 章中，我们研究了如何使用模块将功能元素分离到不同的命名空间中。你可以将这两个概念结合使用，在 Ruby 中创建库。

在本章开头，你开发了一个极其简单的库，名为`string_extensions.rb`，如下所示：

```ruby
class String
  def vowels
    self.scan(/[aeiou]/i)
  end
end
```

你使用以下代码来使用这个库：

```ruby
require 'string_extensions'
puts "This is a test".vowels.join('-')
```

```
i-i-a-e
```

几乎所有库都比这个简单的例子复杂，但尽管如此，*这*是库如何工作的基本演示。

接下来，我们将研究 Ruby 自带的库，并探讨一种下载和使用其他开发者在互联网上提供的库的方法。

### 标准库

Ruby 附带了许多标准库。它们为 Ruby 提供了“开箱即用”的广泛功能，从 Web 服务和网络工具到加密、基准测试和测试例程。

**注意**

“标准库”统称为“标准库”。当你看到这个术语时（特别是在第 16 章中经常使用），重要的是要记住它很可能指的是集合而不是某个特定的库——可以说是“库的库”。

在本节中，我们将研究如何使用两个随机选取的标准库（`net/http`和`OpenStruct`），以便你为在后续章节中使用和操作其他库做好准备，在那里你将以类似的方式使用许多其他标准库。选择这两个库是相当随意的，尽管它们都被 Ruby 开发者普遍使用，而一些标准库则很少被使用。

所有标准库的列表（包括文档）可以在[`www.ruby-doc.org/stdlib/`](http://www.ruby-doc.org/stdlib/)上找到，尽管其中相当大一部分会在本书的第 16 章中更详细地介绍。

**注意**

一些用户可能会发现标准库的数量有所减少，特别是如果使用预装版本的 Ruby。但是，如果你是从源代码安装 Ruby 的，本节中的所有演示都应该有效。

#### net/http

HTTP 全称为超文本传输协议（HyperText Transfer Protocol），是支撑万维网运行的核心协议，它为网页、文件及其他媒体在服务器与客户端之间的传输提供了机制。

Ruby 通过 `net/http` 库提供对 HTTP 的基础支持。例如，编写一个下载并打印特定网页内容的 Ruby 脚本非常简单：

```ruby
require 'net/http'
uri = URI('https://ruby-doc.org')
http_request = Net::HTTP.new(uri.host, uri.port)
http_request.use_ssl = true
response = http_request.get('/')
puts response.body.force_encoding("ISO-8859-1")
```

如果运行这段代码，几秒钟后屏幕上就会快速滚动显示大量 HTML 代码。第一行将 `net/http` 库加载到当前程序中，第二行创建一个 `URI`（另一个标准库，由 `net/http` 自动加载）以解析 URL 的各个组成部分，供 `net/http` 库发送请求时使用。第三行创建了 `Net::HTTP` 类的一个实例（其中 `Net` 是定义 `Net` 命名空间的模块，`HTTP` 是其子类）。第四行告诉 `Net::HTTP` 类使用 ssl。第五行，我们调用 `get` 方法向 `https://ruby-doc.org/` 发送 HTTP `GET` 请求，并将响应存储在一个变量中。最后一行，我们通过调用响应变量上的 `body` 方法来显示网页内容。由于我们请求的页面使用 SSL，需要告诉 Ruby 强制将字符串编码为 `ISO-8859-1`，因此在调用 `body` 后附加了 `force_encoding` 方法。如果你不理解什么是编码以及为何使用它，不必过于担心。只需知道，并非所有文本在计算机中的存储方式都相同，有时我们需要在不同格式之间进行转换。

你可能还会看到 `net/http` 库以如下方式使用：

```ruby
require 'net/http'
url = URI.parse('https://ruby-doc.org/')
response = Net::HTTP.start(url.host, url.port, use_ssl: true) do |http|
  http.get(url.path)
end
content = response.body
```

在这个例子中，“启动”了一个 HTTP 连接，在该连接范围内，使用 `get` 方法发起了一个 `GET` 请求（如果这看起来不好理解，不必担心；这是 HTTP 协议工作方式的一部分）。最后，你从 `response.body` 中获取内容，这是一个包含 `https://ruby-doc.org/` 网页内容的字符串。

**注意**

`net/http` 库仅是一个基础库，如上例所示，它需要预先对其输入进行清理。`URI` 库非常适合完成这项任务。

在第 14 章中，我们将更详细地介绍 `net/http` 及其一些姊妹库，例如 `net/pop` 和 `net/smtp`。

#### OpenStruct

在第 6 章中，你接触了一种名为 `Struct` 的特殊数据结构。`Struct` 允许你即时创建小型数据处理类，如下所示：

```ruby
Person = Struct.new(:name, :age)
me = Person.new("Fred Bloggs", 25)
me.age += 1
```

`Struct` 让你能够轻松创建简单的类，而无需以冗长的方式定义类。

由 `ostruct` 库提供的 `OpenStruct` 类甚至更为简便。它允许你在不指定属性的情况下创建数据对象，并支持即时创建属性：

```ruby
require 'ostruct'
person = OpenStruct.new
person.name = "Fred Bloggs"
person.age = 25
```

`person` 是一个指向 `OpenStruct` 类对象的变量，`OpenStruct` 允许你为属性随意命名，即时创建。它的工作方式与哈希类似，但使用了对象表示法。

顾名思义，`OpenStruct` 比 `Struct` 更灵活，但代价是代码可读性降低。你无法一目了然地确定使用了哪些属性。然而，对于传统的 `struct`，你可以在创建 `struct` 的位置同时看到属性名称。

## RubyGems

RubyGems 是 Ruby 程序和库的打包系统。它使开发者能够将 Ruby 库打包成便于用户维护和安装的形式。RubyGems 让你可以轻松管理机器上同一库的不同版本，并能在命令行中通过一行命令进行安装。

每个单独打包的 Ruby 库（或应用程序）简称为 gem 或 RubyGem。Gems 拥有名称、版本号和描述信息。你可以使用命令行中可用的 `gem` 命令管理计算机上本地安装的 gems。如今，RubyGems 是 Ruby 的标准组成部分，但它并未包含在 Ruby 1.8 的发行版中。由于它是“开箱即用”的，你无需再关心它的安装方式。

### 查找 Gem

获取你机器上已安装 gems 的列表，以及可下载安装的 gems 列表非常有用。为此，你可以使用 gem 的 `list` 命令。在命令行中运行以下命令：

```
gem list
```

你会得到类似如下的结果：

```
***  LOCAL   GEMS  ***
bigdecimal (2.0.0)
json (2.3.0)
minitest (5.14.0)
```

内容不多，但这是一个开始。这个列表显示你已经安装了三个不同的 gem 及其版本号。你机器上的 gem 列表可能比这长得多，但只要看起来像一个列表而不是错误信息，就说明一切正常。

你可以像这样查询远程 gem 服务器（当前由 `rubygems.org` 托管，但稍后你可以添加其他源）：

```
gem list --remote
abstract (1.0.0)
ackbar (0.1.1, 0.1.0)
action_profiler (1.0.0)
[为简洁起见，省略了数千行关于其他 gem 的描述..]
```

大约一分钟内，成千上万的 gem 和描述信息会快速滚动而过。

对于大多数用途来说，浏览如此长的列表并不实用，但通常你在进入这个阶段之前就已经知道自己想要安装哪个 gem。互联网上的人们会推荐 gem，或者本书或其他教程会要求你安装特定的 gem。

但如果你想要“浏览”，最好的方式是访问 `https://rubygems.org/`，这是 RubyGems 仓库的首页。该网站提供了搜索工具以及仓库中每个 gem 的详细信息。

### 安装 Gem

一旦找到你想要安装的 Gem 名称，就可以在命令行中使用单个命令进行安装（其中 `chronic` 应替换为你想要安装的 Gem 名称，不过 `feedtools` 也是一个不错的测试用 Gem）：

```
gem install chronic
```

如果一切顺利，你将看到类似如下的输出：

```
Fetching: chronic-0.10.2.gem (100%)
Successfully installed chronic-0.10.2
Parsing documentation for chronic-0.10.2
Installing ri documentation for chronic-0.10.2
Done installing documentation for chronic after 1 seconds
1 gem installed
```

首先，RubyGems 会检查当前目录下是否存在该 Gem（如果你愿意，可以在本地保存自己的 Gem 仓库）。如果不存在，它就会前往 `rubygems.org` 下载并远程安装该 Gem。最后，它会使用 `rdoc`（详见第 8 章）为库构建文档，至此安装完成。这个过程对几乎所有的 Gem 都适用。

> `注意`：在许多情况下，安装一个 Gem 还需要同时安装其他 Gem。也就是说，你试图安装的 Gem 可能需要依赖其他 Gem 才能运行，这些依赖的 Gem 被称为“依赖项”。

如果此时你再次执行 `gem list`，你的本地 Gem 列表将包含新安装的 Gem（本例中为 `chronic`）。

如果你知道需要安装某个特定版本的 Gem（例如前面提到的 Chronic 0.10.2 版本），可以像这样指定：

```
gem install -v 0.10.2 chronic
```

### 使用 Gem

由于 RubyGems 系统并非 Ruby 的内置组成部分，因此需要告知你的程序你要使用并加载 Gem。

我们将使用前面演示的 `gem install chronic` 来安装该 Gem。

Gem 安装完成后，运行 `irb` 或创建一个新的 Ruby 源文件，并按如下方式使用 `chronic` Gem：

```
require 'chronic'
puts Chronic.parse('may 10th')
2020-05-10 12:00:00 +0100
```

在这个例子中，我们使用 `require` 加载了 `Chronic` 库。`'chronic'` 指向主要的 Ruby 文件，然后我们就可以使用 `Chronic` 类来执行各种操作——本例中是时间处理。

### 升级和卸载 Gem

RubyGems 的主要特性之一是 Gem 可以轻松更新。你可以使用一行命令更新当前安装的所有 Gem：

```
gem update
```

这会使 RubyGems 连接到远程 Gem 仓库，查找你当前已安装的所有 Gem 的新版本，如果存在新版本，则进行安装。如果你只想升级特定的 Gem，可以在上述命令后面加上该 Gem 的名称。

卸载 Gem 是最简单的任务。使用 `uninstall` 命令（将 `feedtools` 替换为你想要卸载的 Gem 名称）：

```
gem uninstall feedtools
```

> `注意`：同样，请记住在需要时使用 `sudo` 命令，如前几节所述。

如果机器上存在同一 Gem 的多个版本，RubyGems 会询问你首先卸载哪个版本（或者你可以一次性卸载所有版本），如下例所示：

```
$ gem uninstall rubyforge
Select RubyGem to uninstall:
1\. rubyforge-0.3.0
2\. rubyforge-0.3.1
3\. All versions
```

### 创建自己的 Gem

当然，你也可以从自己的库和应用程序创建 Gem。整个过程以及将应用程序部署给用户的其他方法将在第 10 章中介绍。

## Bundler

`Bundler` (`https://bundler.io/`) 是一个工具，旨在帮助你以更结构化的方式管理项目的依赖项（本质上就是项目所依赖的库）。它在某些 Ruby 安装中是默认自带的，但你始终可以通过 `gem install bundler` 来确保它已被安装。

例如，假设你创建了一个依赖于多个库或 Gem 的项目。要在本地运行此应用程序，你需要确保系统上安装了正确版本的每个 Gem。但是，如果你有多个项目，且依赖关系各不相同，你就会发现跟踪安装了哪些 Gem 以及它们的版本变得非常困难。

`Bundler` 允许你在项目目录中创建一个文件（名为 `Gemfile`），用于指定项目所依赖的库。下面是一个非常简单的 `Gemfile` 示例：

```
source 'https://rubygems.org'
gem 'nokogiri'
gem 'rack', '~>1.5'
```

这指定了默认情况下从何处下载 Gem，以及当前项目所依赖的两个 Gem。`Nokogiri` 没有指定版本号，但对于 `Rack`，行尾指定了一个版本查询，表示任何 1.5 及以上版本（但不包括 2.0 及以上版本——因此是 1.5、1.6、1.6.13 等）。

如果从包含 `Gemfile` 的目录运行 `bundle install`，`Bundler` 会确保安装正确的 Gem 或将其升级到正确的版本：

```
Fetching gem metadata from https://rubygems.org/.........
Resolving dependencies...
Using bundler 2.1.4
Using mini_portile2 2.4.0
Using nokogiri 1.10.9
Using rack 1.6.13
Bundle complete! 2 Gemfile dependencies, 4 gems now installed.
Use 'bundle show [gemname]` to see where a bundled gem is installed.
```

`Gemfile` 中指定的正确 Gem 现在已安装完毕。你可以在项目中使用它们，或者如果你想确保加载正确的版本，可以在程序中使用 `require 'bundler/setup'`，如下所示：

```
require 'bundler/setup'
require 'rack'
# 现在 Rack 1.5 或更高版本已正确加载，你可以通过输入以下内容进行检查：
Rack.version
Rack.release
```

还有一点需要注意：当你安装或升级 Gem 时，会创建或更新另一个名为 `Gemfile.lock` 的文件。这个文件不是让你自行修改的，它只是精确地反映了依赖项的集合以及它们的版本号。这样，如果你将项目分发到任何其他地方，就能确保安装完全相同的库和版本集合。以下是之前安装过程产生的 `Gemfile.lock` 示例：

```
GEM
remote: https://rubygems.org/
specs:
mini_portile2 (2.4.0)
nokogiri (1.10.9)
mini_portile2 (~> 2.4.0)
rack (1.6.13)
PLATFORMS
ruby
DEPENDENCIES
nokogiri
rack (~> 1.5)
BUNDLED WITH
2.1.4
```

尽管我们的主 `Gemfile` 指定了 `Rack` 的版本范围是 1.5 到 2.0 之间（不包括 2.0），但具体安装的是 1.6.13，因为它是撰写本文时最新的匹配版本。然而，如果我将来把这个项目移交给你，1.7 可能是最新的匹配 `Rack` 版本，这可能会破坏代码。因此，`Gemfile.lock` 的工作就是明确地传达当前与项目兼容的库及其版本。

如果你想了解更多关于 `Bundler` 的信息，请访问 `https://bundler.io/`。

## 本章小结

在本章中，我们了解了 Ruby 提供的一些方法，这些方法使得处理大型项目成为可能，同时也让我们能够访问浩如烟海的预编写代码库，从而简化开发过程。

Ruby 在主发行版中提供了大量有用的库，但通过使用 RubyGems 等工具，你可以访问成千上万其他 Ruby 开发者编写的代码，从而能够比以往更快地实现更复杂的程序。

让我们回顾一下本章涵盖的主要概念：

- `项目`：构成一个 Ruby 应用程序或库实例的多个文件和子目录的任意集合。
- `库`：提供一系列其他应用程序可以使用的功能集，它由例程、类、方法和/或模块组成。
- `RubyGems`：用于 Ruby 库和/或应用程序的打包系统，使开发者能够更轻松地安装和维护它们。
- `Gem`：使用 RubyGems 系统打包的单个库（或应用程序）。也可以被称为“RubyGem”。
- `require`：一个方法，用于从单独的文件中加载并处理 Ruby 代码，将该文件中的所有类、模块、方法和常量纳入当前作用域。`load` 类似，但它不是只执行一次包含操作，而是每次调用 `load` 时都会重新处理代码。`require_relative` 与 `require` 类似，但它允许你从当前目录加载文件，而无需在文件名前加上 `./`。
- `Bundler`：一个工具，用于简化处理特定应用程序所依赖的库。它可以安装 gem，处理 gem 的升级，并帮助将特定版本的 gem 锁定到你的特定项目中。

在之后的许多章节中，我们将利用库的强大功能，并组合多个库来构建单个应用程序。其中一个例子就是我们将在第 13 章中介绍的 `Ruby on Rails` 框架，它本质上是一个由多个库本身组成的大型库！