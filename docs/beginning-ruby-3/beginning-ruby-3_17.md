# 分发 Ruby 代码和库

在本章中，我们将探讨如何将你编写的 Ruby 代码分发给其他开发者和用户。

开发 Ruby 应用程序和库是如此简单，以至于你很快就会想把它们发布到全世界。正如第 5 章所述，Ruby 拥有自豪的社区和共享历史，几乎每个 Ruby 开发者都曾发布过代码或完整的应用程序。

本章将带你了解部署 Ruby 应用程序、库以及使用 HTTP 守护进程和 CGI 脚本提供远程访问服务时的注意事项和流程。

## 分发基本 Ruby 程序

Ruby 是一种解释型语言，因此要分发 Ruby 程序，你只需分发你编写的源代码文件即可。任何安装了 Ruby 的其他人都可以像你一样运行这些文件。

这种分发程序实际源代码的方式通常是使用脚本语言（如 Ruby）开发的大多数程序共享的方式；但更传统的方式是在分发软件时不包含源代码。流行的桌面应用程序开发语言（如 C 和 C++）是*编译型*语言，其源代码直接转换为在特定平台上运行的*机器码*。这类软件可以通过将编译后的机器码文件（而非源代码）从一台机器复制到另一台机器来分发。然而，这种技术不适用于 Ruby，因为目前没有可用的 Ruby 编译器（JRuby 中的除外，但这仍是一个新兴领域），所以你必须以某种形式分发源代码，以便其他人能够运行你的程序。

**注意**

本章稍后部分，我们将探讨如何通过网络提供 Ruby 程序的功能。这种技术不需要你提供源代码，但确实需要你在可网络访问的机器（例如 Web 服务器）上维护一份运行中的程序副本。

为了了解如何分发 Ruby 源代码，我们来看一个示例 Ruby 文件，并将其命名为 `test.rb`：

```
puts "Your program works!"
```

如果将 `test.rb` 复制到另一台安装了 Ruby 解释器的计算机，你可以像往常一样直接用 Ruby 解释器运行该程序：

```
ruby test.rb
Your program works!
```

如果你在自己的机器或服务器之间传递程序，或者将程序分发给其他开发者，这种技术非常有效。只要其他用户和机器拥有你的程序所使用的相同 Ruby 库或 gem，你的程序就能正常运行。例如，如果你为 Mac OS X 自带的 Ruby 标准版开发了一些东西，那么你的程序应该可以正常工作在其他 Mac OS X 机器上（假设它们运行相同或更高版本的包含 Ruby 的 OS X）。

在不同机器上以相同方式解释代码的能力是解释型语言相对于编译型语言的优势之一。如果不同平台上有相同版本的 Ruby 解释器，它应该能运行与你的 Ruby 解释器相同的程序。而对于编译型代码（专门为特定平台编译成机器码的代码），它并不能在所有平台上以完全相同的方式运行；事实上，通常它不能！

如果你想将 Ruby 程序分发给不熟悉 Ruby 解释器的人，该怎么办？取决于目标操作系统（即用户运行的操作系统），有几种方法可以简化 Ruby 应用程序的部署。



### Shebang 行

在类 UNIX 操作系统（Linux、OS X、BSD 等）上，你可以通过使用 *shebang 行*，让你的程序运行得更简单。

**注意：** 在某些情况下，例如使用 Apache HTTP 服务器时，shebang 行也可以在 Windows 上工作。你可以使用诸如 `#!ruby` 和 `#!c:\ruby\bin\ruby.exe` 这样的 shebang 行，让 Ruby CGI 脚本在 Windows 上的 Apache 下运行。

例如，假设你的脚本如下所示：

```
#!/usr/bin/ruby
puts "Your program works!"
```

类 UNIX 操作系统支持通过 shebang 行将解释器的名称放在文件的第一行，这里的 “shebang” 就是井号（`#`）和感叹号（`!`）。

**注意：** Shebang 行只需要放在最初运行的文件中，不需要放在主程序使用的库或支持文件中。

在这种情况下，使用位于 `/usr/bin/ruby` 的 Ruby 解释器来解释文件的其余部分。不过，你可能会遇到的一个问题是，你的 Ruby 解释器可能位于 `/usr/bin/local/ruby`，或者有完全不同的名称。然而，有一种相当可移植的方法可以解决这个问题。许多类 UNIX 操作系统（包括大多数 Linux 发行版和 OS X）都有一个名为 `env` 的工具，它存储了某些应用程序和设置的位置。你可以使用这个工具在不知道其确切位置的情况下加载 Ruby，例如：

```
#!/usr/bin/env ruby
puts "Your program works!"
```

例如，你可以将这个示例复制到许多不同的 Linux 或 OS X 机器上，它在大多数机器上都能工作（`env` 并非通用）。

如果这个脚本名为 `test.rb` 并位于当前工作目录中，你可以简单地从命令行运行它，如下所示：

```
./test.rb
```

**注意：** 在大多数类 UNIX 操作系统（包括 Mac OS X）上，除了添加 shebang 行之外，还需要使用 `chmod` 使 Ruby 脚本成为“可执行文件”，上面的示例才能工作，例如执行 `chmod +x test.rb`。

当然，如果你将脚本复制到其他地方（例如 `/usr/bin`），你可以直接访问它：

```
/usr/bin/test.rb
```

或者，如果脚本的位置在路径中，那就更简单了：

```
test.rb
```

如果你愿意，甚至可以去掉 `.rb` 后缀，让它看起来像一个普通的可执行文件。

### Windows 中的关联文件类型

Shebang 行用于类 UNIX 操作系统，而 Windows 用户更熟悉通过文件扩展名（例如 DOC、EXE、JPG、MP3 或 TXT）来决定文件的处理方式。

如果你使用“我的电脑”或 Windows 资源管理器找到一个包含 Ruby 文件的文件夹，该文件可能已经与 Ruby 解释器关联，也可能没有（取决于你安装的是哪个 Ruby 包）。或者，Ruby 文件可能与你的文本编辑器关联。无论如何，如果你希望在 Windows 中能够双击 Ruby 文件并让它们直接作为常规 Ruby 程序运行，你可以通过更改扩展名为 `RB`（或任何你想要的其他任意扩展名）的文件的默认操作来实现。

设置关联的最简单方法是右键单击代表 Ruby 文件的图标，然后从菜单中选择“打开方式”选项（如果当前未与任何程序关联，则选择“打开”）。将程序与你计算机上的 `ruby.exe` Ruby 解释器关联，并勾选“始终使用选择的程序打开这种文件”选项。这将使 Ruby 文件将来由 Ruby 解释器直接执行。

## 检测 Ruby 的运行时环境

使用上一节介绍的工具可以简化 Ruby 程序的部署，但你还可以直接在 Ruby 中使用许多技术，让 Ruby 与其周围环境的交互更加顺畅。

例如，可以检测运行 Ruby 脚本的机器信息，然后即时更改程序的操作方式。你还可以检索通过命令行传递给程序的参数。

在程序运行时检测运行时环境，对于限制特定平台上的用户访问（如果你的程序与其他用户无关），或者调整程序中的内部设置以使程序在用户的操作系统上更好地运行，都很有用。它也是获取与程序运行机器直接相关的特定系统信息（而非特定于操作系统的信息）的一种有用方法，因为这些信息可能会影响程序的操作。一个常见的例子是检索当前用户的*路径*：系统上各种目录名称的字符串，这些目录可以作为文件的默认搜索位置。此外，还有用于指定临时文件存储位置等的环境变量。

### 使用 `RUBY_PLATFORM` 轻松检测操作系统

在 Ruby 提供的众多特殊变量中，有一个名为 `RUBY_PLATFORM` 的变量，它包含了当前运行环境（操作系统）的名称。你可以轻松地查询这个变量来检测你的程序运行在哪个操作系统下。如果你想使用某种文件系统表示法或在不同操作系统下实现方式不同的功能，这会很有用。

在我的 Windows 机器上，`RUBY_PLATFORM` 包含 `i386-mswin32`；在我的 OS X 机器上，它包含 `x86_64-darwin13`；在我的 Linux 机器上，它包含 `i686-linux`。这让你能够立即按操作系统区分功能和设置：

```
if RUBY_PLATFORM =~ /win32/
  puts "We're in Windows!"
elsif RUBY_PLATFORM =~ /linux/
  puts "We're in Linux!"
elsif RUBY_PLATFORM =~ /darwin/
  puts "We're in Mac OS X!"
elsif RUBY_PLATFORM =~ /freebsd/
  puts "We're in FreeBSD!"
else
  puts "We're running under an unknown operating system."
end
```



### 环境变量

当程序在计算机上运行时，它都存在于一个特定的环境中，无论是命令行还是图形界面。操作系统会设置一些称为环境变量的特殊变量，其中包含有关环境的信息。这些变量因操作系统而异，但可以成为检测对程序有用的信息的好方法。

你可以通过 `irb` 使用特殊的 `ENV` 哈希快速便捷地检查当前机器上（由操作系统提供的）的环境变量：

```
irb(main):001:0> pp ENV.each {|e| puts e.join(': ') }
TERM: vt100
SHELL: /bin/bash
USER: carleton
PATH: /bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin:/opt/local/bin:/usr/local/sbin
PWD: /Users/carleton
SHLVL: 1
HOME: /Users/carleton
LOGNAME: carleton
SECURITYSESSIONID: 51bbd0
_: /usr/bin/irb
LINES: 32
COLUMNS: 120
```

具体来说，这些是我的机器上的结果，你的结果可能会大不相同。例如，当我在 Windows 机器上运行相同的代码时，我得到了这样的结果：

```
ALLUSERSPROFILE: F:\Documents and Settings\All Users
APPDATA: F:\Documents and Settings\carleton\Application Data
CLIENTNAME: Console
HOMEDRIVE: F:
HOMEPATH: \Documents and Settings\carleton
LOGONSERVER: \\PSHUTTLE
NUMBER_OF_PROCESSORS: 2
OS: Windows_NT
Path: F:\ruby\bin;F:\WINDOWS\system32;F:\WINDOWS
PATHEXT: .COM;.EXE;.BAT;.CMD;.VBS;.VBE;.JS;.JSE;.WSF;.WSH;.RB;.RBW
ProgramFiles: F:\Program Files
SystemDrive: F:
SystemRoot: F:\WINDOWS
TEMP: F:\DOCUME~1\Carleton\LOCALS~1\Temp
TMP: F:\DOCUME~1\Carleton\LOCALS~1\Temp
USERDOMAIN: PSHUTTLE
USERNAME: Carleton
USERPROFILE: F:\Documents and Settings\carleton
windir: F:\WINDOWS
```

你可以实时地利用这些环境变量来决定临时文件的存储位置，或者了解操作系统提供哪些功能，就像你使用 `RUBY_PLATFORM` 一样：

```
tmp_dir = '/tmp'
if ENV['OS'] =~ /Windows_NT/
puts "This program is running under Windows NT/2000/XP!"
tmp_dir = ENV['TMP']
elsif ENV['PATH'] =~ /\/usr/
puts "This program has access to a UNIX-style file system!"
else
puts "I cannot figure out what environment I'm running in!"
exit
end
# [.. do something here ..]
```

**注意**：你也可以使用 `ENV['variable_name'] = value` 来设置环境变量。但是，在程序内部设置环境变量仅适用于当前进程及其任何子进程。

尽管 `ENV` 的行为类似于哈希，但它在技术上是一个特殊对象。不过，你可以使用它的 `.to_hash` 方法将其转换为真正的哈希，例如 `ENV.to_hash`。

### 访问命令行参数

在第 4 章中，你使用了一个名为 `ARGV` 的特殊数组。`ARGV` 是由 Ruby 解释器自动创建的数组，包含传递给 Ruby 程序的参数（无论是通过命令行还是其他方式）。例如，假设你创建了一个名为 `argvtest.rb` 的脚本：

```
p ARGV
```

你可以像这样运行它：

```
ruby argvtest.rb these are command line parameters
["these", "are", "command", "line", "parameters"]
```

参数被传入程序，并出现在 `ARGV` 数组中，你可以根据需要处理它们。对于以这种方式传递文件名和选项的命令行工具来说，使用 `ARGV` 是理想之选。

如果你直接调用脚本，`ARGV` 同样有效。在 UNIX 操作系统上，你可以将 `argvtest.rb` 调整为如下形式：

```
#!/usr/bin/env ruby
p ARGV
```

然后你可以这样调用它：

```
./argvtest.rb these are command line parameters
["these", "are", "command", "line", "parameters"]
```

通常，你使用命令行参数来传递选项、设置和可能随程序执行而变化的数据片段。例如，大多数操作系统上都有的一个常见实用程序是 `copy` 或 `cp`，用于复制文件。它的用法如下：

```
cp /directory1/from_filename /directory2/destination_filename
```

这会将文件在文件系统中从一个位置复制到另一个位置（并在此过程中重命名）。这两个文件名都是命令行参数。Ruby 脚本也可以通过同样的方式接收数据，如下所示：

```
#!/usr/bin/env ruby
from_filename = ARGV[0]
destination_filename = ARGV[1]
```

## 将 Ruby 库分发为 Gem

随着时间的推移，你很可能会开发自己的库来用 Ruby 解决各种问题，这样你就不需要在不同的程序中反复编写相同的代码，而是可以调用库来获得支持。

通常，你会希望将这些库提供给其他机器、你部署应用程序的服务器或其他开发者使用。你甚至可以开源你的库，以获得社区反馈和更广泛的开发者基础。

如果你已经读过第 5 章，你会对 Ruby 对开源的承诺以及开源对 Ruby 开发者的重要性有很好的理解。本节将探讨如何以一种其他开发者觉得有用的方式来发布你的代码和库。

幸运的是，部署库通常比部署整个应用程序问题更少，因为目标受众是其他开发者，他们通常熟悉如何安装库。

在第 7 章中，我们了解了 RubyGems，这是一个用于 Ruby 的库安装和管理系统。我们了解了 RubyGems 如何简化库的安装，但 RubyGems 也使得从你自己的代码创建你自己的“gem”变得容易。

### 创建 Gem

创建 gem 有简单的方法，也有稍微不那么简单的方法。我将采用一种“原始”方法，从头开始展示如何创建一个 gem。之后，我们将看到一个可以为你完成大部分繁重工作的库。

首先，让我们创建一个简单的库，扩展 `String` 类，并将其放在一个名为 `string_extend.rb` 的文件中：

```
class String
def vowels
scan(/[aeiou]/i)
end
end
```

这段代码为 `String` 类添加了一个 `vowels` 方法，该方法返回字符串中所有元音字母的数组：

```
"This is a test".vowels
["i", "i", "a", "e"]
```

作为较大应用程序范围内的一个本地库，可以使用 `require` 或 `require_relative` 来加载它：

```
require_relative 'string_extend'
```

但是，你希望将其转变为一个可以在任何地方使用的 gem。构建 gem 涉及三个步骤。第一步是将你的代码和其他文件组织成可以转换为 gem 的结构。第二步是创建一个规格说明文件，列出关于该 gem 的信息。第三步是使用 `gem` 程序从源文件和规格说明文件构建 gem。



#### 组织文件结构

在构建 gem 之前，需要收集所有组成 gem 的文件。通常采用标准结构来完成，目前你已拥有 `string_extend.rb` 文件，并且这是 gem 中唯一需要的文件。

首先，需要创建一个文件夹来存放 gem 的所有子文件夹，因此你创建了一个名为 `string_extend` 的文件夹。在该文件夹下，再创建以下几个子文件夹：

*   `lib`：此目录将包含与库相关的 Ruby 代码。
*   `test 或 spec`：此目录将包含与库相关的单元测试或其他测试脚本。
*   `doc`：这是一个可选目录，可存放库的文档，特别是由 RDoc 创建或通过 RDoc 生成的文档。
*   `bin`：这是另一个可选目录，可存放与库相关的系统工具和命令行脚本。例如，RubyGems 自身会安装 `gem` 命令行工具；此类工具应放置在 `bin` 目录中。

你至少应确保存在 `string_extend/lib` 和 `string_extend/test` 这两个目录。

在此示例中，应将 `string_extend.rb` 文件放在 `string_extend/lib` 目录下。如果有测试文件、文档或命令行脚本，请将它们分别放入相应的目录。

**注意：** 上述目录名称采用 UNIX 风格，但在 Windows 系统中会表示为类似 `c:\gems\string_extend`、`c:\gems\string_extend\lib` 等形式。在阅读整个章节时请留意这一点。

#### 创建规范文件

文件组织好之后，下一步是创建一个规范文件，用于描述 gem 并向 RubyGems 提供足够的信息来生成最终的 gem。在主文件夹 `string_extend` 中创建一个名为 `string_extend.gemspec`（或与你项目名匹配的文件名）的文本文件，并按如下方式填写内容：

```ruby
Gem::Specification.new do |s|
s.name = 'string_extend'
s.version = '0.0.1'
s.summary = "StringExtend adds useful features to the String class"
s.platform = Gem::Platform::RUBY
s.files = Dir.glob("**/**/**")
s.test_files = Dir.glob("test/*_test.rb")
s.authors = ["Your Name"]
s.email = "your-email-address@email.com"
s.required_ruby_version = '>= 2.0.0'
end
```

这是一个基本的规范文件。该规范文件实际上是一个简单的 Ruby 脚本，负责将信息传递给 `Gem::Specification`。它所提供的信息大多很简单，但我们来看几个关键部分。

首先，定义 gem 的名称，将其设置为 `'string_extend'`：

```ruby
s.name = 'string_extend'
```

接下来，定义版本号。通常，Ruby 项目（以及 Ruby 自身）的版本号由三个按重要性排序的部分组成。软件在正式发布前或早期版本中，版本号常以 `0` 开头，比如这里的 `0.0.1`：

```ruby
s.version = '0.0.1'
```

摘要行会通过 `gem list` 命令显示，对用户在安装 gem 前了解其用途很有帮助。在这里简单描述一下你的库或 gem：

```ruby
s.summary = "StringExtend adds useful features to the String class"
```

`files` 属性接受一个数组，包含所有要纳入 gem 的文件。这里使用 `Dir.glob` 获取当前目录下所有文件的数组：

```ruby
s.files = Dir.glob("**/**/**")
```

不过，你也可以像上面那行代码一样，通过数组显式地引用每一个文件。

`test_files` 属性与 `files` 属性类似，也接受一个文件数组，但此处关联的是测试文件。即使你没有 `test` 文件夹，也可以保留这一行，因为 `Dir.glob` 只会返回一个空数组。例如：

```ruby
s.test_files = Dir.glob("test/*_test.rb")
或
s.test_files = Dir.glob("spec/*_spec.rb")
```

最后，有时库依赖于特定 Ruby 版本的功能。你可以使用 `require_ruby_version` 参数指定所需的 Ruby 版本。如果没有版本要求，直接省略这一行即可：

```ruby
s.required_ruby_version = '>= 2.0.0'
```

**注意：** 在 RubyGems 规范文件中可以使用的完整参数列表，请参考 [`guides.rubygems.org/specification-reference/`](https://guides.rubygems.org/specification-reference/)。此外，你还可以通过访问 [`semver.org/`](https://semver.org/) 了解更多关于版本控制的信息。

#### 构建 Gem

规范文件完成后，构建最终的 `.gem` 文件只需执行以下简单命令：

```
gem build 
```

**注意：** 应在规范文件所在的目录下运行 `gem build` 命令。

在你的例子中：

```
gem build string_extend.gemspec
```

这条命令会让 gem 创建最终的 gem 文件，命名为 `string_extend-0.0.1.gem`。如果缺少任何信息，你可能会收到一些警告。请仔细阅读警告内容，以确定如何消除警告。

**注意：** 将来当你修改和更新库后，只需更新版本号并重新构建，就能得到一个新的 gem，可以直接安装以升级现有已安装的 gem。

在此之后，你可以使用 `gem install string_extend` 安装自己的 gem，然后在其他脚本中通过 `require 'string_extend'` 来使用它。就是这么简单。



#### 更简便的 Gem 创建

在第 7 章中，我们了解了一个在 Ruby 世界中广受欢迎的工具——`Bundler`。`Bundler`简化了 Ruby 程序依赖项的管理，但它还具备一个功能，可以创建你在前几页中见到的所有样板代码。了解这些代码的运行方式很重要，所以我们才详细介绍了它。不过，一旦你熟悉了，使用`Bundler`自动生成文件可以节省时间。

使用`Bundler`创建一个新 gem 只需执行以下命令：

```
bundle gem string_extend
```

> **注意**  
> 请记住，如果你按照上一节的内容手动创建了 gem，那么这里进行的操作会与之冲突，因此建议切换到另一个目录，或使用不同的名称创建内容。

系统会询问你是否要选择测试框架、是否使用 MIT 许可证，以及是否包含行为准则。在下面的输出中，我选择了`RSpec`、MIT 许可证和行为准则。结果会生成一个目录和一组文件，同时还会初始化一个 Git 仓库：

```
create  string_extend/Gemfile
create  string_extend/lib/string_extend.rb
create  string_extend/lib/string_extend/version.rb
create  string_extend/string_extend.gemspec
create  string_extend/Rakefile
create  string_extend/README.md
create  string_extend/bin/console
create  string_extend/bin/setup
create  string_extend/.gitignore
create  string_extend/.travis.yml
create  string_extend/.rspec
create  string_extend/spec/spec_helper.rb
create  string_extend/spec/string_extend_spec.rb
create  string_extend/LICENSE.txt
create  string_extend/CODE_OF_CONDUCT.md
Initializing git repo in /users/jane/ruby/string_extend
```

由于`Bundler`的样板代码需要应对几乎任何开箱即用的 gem 创建场景，因此它的 gem 规范文件比我们之前手动创建的略复杂，但遵循相同的结构：

```
require_relative 'lib/string_extend/version'
Gem::Specification.new do |spec|
spec.name          = "string_extend"
spec.version       = StringExtend::VERSION
spec.authors       = ["Carleton DiLeo"]
spec.email         = ["example@email.com"]
spec.summary       = %q{TODO: Write a short summary, because RubyGems requires one.}
spec.description   = %q{TODO: Write a longer description or delete this line.}
spec.homepage      = "TODO: Put your gem's website or public repo URL here."
spec.license       = "MIT"
spec.required_ruby_version = Gem::Requirement.new(">= 2.3.0")
spec.metadata["allowed_push_host"] = "TODO: Set to 'http://mygemserver.com'"
spec.metadata["homepage_uri"] = spec.homepage
spec.metadata["source_code_uri"] = "TODO: Put your gem's public repo URL here."
spec.metadata["changelog_uri"] = "TODO: Put your gem's CHANGELOG.md URL here."
# Specify which files should be added to the gem when it is released.
# The `git ls-files -z` loads the files in the RubyGem that have been added into git.
spec.files         = Dir.chdir(File.expand_path('..', __FILE__)) do
`git ls-files -z`.split("\x0").reject { |f| f.match(%r{^(test|spec|features)/}) }
end
spec.bindir        = "exe"
spec.executables   = spec.files.grep(%r{^exe/}) { |f| File.basename(f) }
spec.require_paths = ["lib"]
end
```

剩下的工作就是填写空白项，继续开发你的库。

### 安装你的 Gem

分发 gem 很简单。你可以将其上传到网站，或以任何通常传输文件的方式传送。然后，你可以使用命令`gem install`并指定本地文件路径来安装 gem。

然而，分发 gem 的最佳方式是使其能够通过互联网安装而无需指定源，例如：

```
gem install gem_name
```

该命令会查找互联网上的`gem_name` gem，并将其下载到本地机器进行安装。但是，`gem`如何知道从哪里下载 gem 呢？默认情况下，如果未指定源，`RubyGems`会搜索名为`RubyGems.org`的 Ruby 项目仓库。接下来我们将探讨如何使用`RubyGems.org`让 gem 在默认数据库中可用。

### RubyGems.org

`RubyGems.org`（[`https://rubygems.org/`](https://rubygems.org/)）是最大的 Ruby 项目与库社区仓库。它包含成千上万个项目，并作为 gem 托管的集中位置。几乎所有主要的 Ruby 库都可以在那里找到或托管，包括 Ruby on Rails。

如果你希望用户能轻松安装你的 gem，将其托管在`RubyGems.org`上至关重要。而且，令人高兴的是，这完全是免费的。

要在`RubyGems.org`上托管项目，你首先需要注册一个账户。一旦设置完成，你就可以将本地机器上创建的任何有效 gem 推送到`RubyGems.org`站点，操作如下：

```
gem push your_gems_filename-0.0.1.gem
```

> **注意**  
> 如果你推送的 gem 名称与`RubyGems.org`站点上已存在的 gem 名称相同，将会出现错误。因此，在开始构建库之前，最好先检查名称是否冲突，或者至少准备好重命名或使用命名空间。

如果你使用上一节介绍的`Bundler`方法来创建 gem，则可以使用`Rake`替代：

```
rake release
```

## 将 Ruby 应用程序部署为远程服务

另一种选择是将程序的功能作为网络远程服务提供，而不是将源代码分发给用户，或将代码打包到用户本地机器上运行。这仅适用于一小部分功能，但通过远程提供功能，你可以对代码及其使用方式拥有更多控制权。

Ruby 的网络和 Web 功能将在第 14 章和第 15 章中更深入地介绍。但在本节中，我们将探讨如何使用 Ruby 构建基本服务，让用户通过网络访问程序的功能。

> **注意**  
> 如果你想构建真正的 Web 应用程序，请参考第 13 章。本节讨论的是构建小型、临时性的服务。

### CGI 脚本

使脚本可以在线使用的一种常见方式是将它们作为 CGI 脚本上传到网站托管提供商。通用网关接口（CGI）是一种标准，允许 Web 服务器软件（如 Apache 或 Microsoft IIS）启动程序，并在服务器与 Web 客户端之间来回发送数据。

许多人将 CGI 一词与 Perl 语言联系在一起，因为 Perl 是编写 CGI 脚本最常用的语言。然而，CGI 是与语言无关的，你同样可以使用 Ruby 轻松编写 CGI 脚本（实际上，甚至更简单！）。


好的，作为高级文档工程师和翻译员，我已严格按照您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


### 一个基本的 CGI 脚本

最基本的 Ruby CGI 脚本如下所示：

```
#!/usr/bin/ruby
puts "Content-type: text/html\n\n"
puts "This is a test"
```

如果你把这个脚本命名为 `test.cgi`，并赋予正确的权限后上传到基于 UNIX 的虚拟主机提供商（最常见类型），你就可以把它当作一个 CGI 脚本使用。例如，如果你在 Linux 虚拟主机商处托管了网站 [`www.example.com/`](http://www.example.com/)，并将 `test.cgi` 上传到主目录并赋予其 `执行` 权限，那么访问 [`www.example.com/test.cgi`](http://www.example.com/test.cgi) 将返回一个内容为“`This is a test`”的 HTML 页面。

**注意：** 尽管前一个示例中引用了 `/usr/bin/ruby`，但对于许多用户或虚拟主机提供商来说，Ruby 可能位于 `/usr/local/bin/ruby`。请务必检查或尝试使用 `/usr/bin/env ruby`。

当从 Web 浏览器请求 `test.cgi` 时，Web 服务器会在网站上查找 `test.cgi`，然后（由于 shebang 行——正如本章前面所述）使用 Ruby 解释器执行它。Ruby 脚本返回一个基本的 HTTP 头部（指定内容类型为 HTML），然后返回一个基本的 HTML 文档。

Ruby 自带一个名为 `cgi` 的特殊库，它能够实现比前述 CGI 脚本更复杂的交互。让我们创建一个使用 `cgi` 的基本 CGI 脚本：

```
#!/usr/bin/env ruby
require 'cgi'
cgi = CGI.new
puts cgi.header
puts "This is a test"
```

在这个例子中，你创建了一个 `CGI` 对象，并用它来为你打印头部行。这比记住要输出什么头部要简单，而且还可以进行定制。然而，使用 `cgi` 库真正的好处在于，你可以执行诸如接收来自 Web 浏览器（或 HTML 表单）的数据，并向用户返回更复杂的数据等操作。

### 接收 CGI 变量

CGI 脚本的一个好处是，它们能够处理从 HTML 页面上的表单传递过来，或者仅仅在 URL 中指定的信息。例如，如果你有一个 Web 表单，其中包含一个名为 `"text"` 且提交到 `test.cgi` 的 `<input>` 元素，你可以像这样访问传递给它的数据：

```
#!/usr/bin/env ruby
require 'cgi'
cgi = CGI.new
text = cgi['text']
puts cgi.header
puts "#{text.reverse}"
```

在这种情况下，用户将看到他在表单中输入的反转文本。你也可以通过在 URL 中直接传递文本来测试这个 CGI 脚本，例如访问 [`www.example.com/test.cgi?text=this+is+a+test`](http://www.example.com/test.cgi%253Ftext%253Dthis%252Bis%252Ba%252Btest)。

这是一个更完整的示例：

```
#!/usr/bin/env ruby
require 'cgi'
cgi = CGI.new
from = cgi['from'].to_i
to = cgi['to'].to_i
number = rand(to-from+1) + from
puts cgi.header
puts "#{number}"
```

这个 CGI 脚本会响应一个随机数，该数介于名为 `from` 的 CGI 变量和名为 `to` 的 CGI 变量提供的数字之间。一个能够发送正确数据的关联基本表单，其 HTML 代码如下所示：

```
<form method="POST" action="http://www.example.com/test.cgi">
For a number between <input type="text" name="from" /> and <input type="text" name="to" />
<input type="submit" value="Click!" />
</form>
```

在第 16 章中，我们将更深入地介绍 `cgi` 库，以及关于使用 HTTP cookie 和 session 的信息，所以如果你对这种部署方式感兴趣，请参考那里获取更详细的信息和更长的示例。

然而，总的来说，CGI 执行并不是一个流行的选择，因为它速度慢，并且每次请求都需要执行一个 Ruby 解释器。这使得 CGI 不适合高使用率或高负载的情况。

**提示：** 根据你的设置（或托管环境），你可能会发现 Sinatra 为我们在本节中看到的内容提供了一种更好的方式。请参见第 13 章中的 Sinatra 部分。

## 通用 HTTP 服务器

HTTP 是万维网的通信协议。尽管它通常用于将网页从一个地方传送到另一个地方，但它也可以用于内部网络，甚至用于单台机器上的服务之间的通信。

从你的 Ruby 程序创建一个 HTTP 服务器可以为用户（甚至其他程序）提供向你的 Ruby 程序发出请求的方式，这意味着你不需要分发源代码，而是可以通过网络（例如互联网）提供你程序的功能。

在本节中，我们将直接研究如何使用 Ruby 标准库的一部分 `WEBrick` 来创建一个基本的 HTTP 服务器。直接构建服务器是有用的经验，这样可以让你看到底层的工作原理，尽管最终你几乎肯定会选择使用 Web 应用程序框架（如第 13 章所述）来简化工作。鉴于此，如果你觉得本节中的任何代码难以理解，请跳到第 13 章演示的基于 Sinatra 的方法，它会直截了当得多，并隐藏了这里讨论的许多细节。

**注意：** 在本节中，我们创建的脚本本身就是 HTTP 服务器，不依赖于已有的 HTTP 服务器（如 Apache）。

### WEBrick

`WEBrick` 是一个 Ruby 库，它使得用 Ruby 构建 HTTP 服务器变得简单。它默认随大多数 Ruby 安装附带（它是标准库的一部分），因此你通常只需几行代码就能创建一个基本的 Web/HTTP 服务器：

```
require 'webrick'
server = WEBrick::GenericServer.new( :Port => 1234 )
trap("INT"){ server.shutdown }
server.start do |socket|
socket.puts Time.now
end
```

这段代码在本地机器的 1234 端口上创建了一个通用的 WEBrick 服务器，如果进程被中断（通常通过 Ctrl+C 实现），则关闭服务器，并为每个新连接打印当前日期和时间。如果你运行这段代码，可以尝试通过访问 `http://127.0.0.1:1234/` 或 `http://localhost:1234/` 在你的 Web 浏览器中查看结果。

**警告：** 因为你的测试程序没有输出有效的 HTTP，所以它可能会在一些特别敏感的 Web 浏览器中失败。但是，如果你了解如何使用 `telnet` 程序，可以使用 `telnet 127.0.0.1 1234` 来查看结果。否则，请继续下一个示例，该示例会返回有效的 HTTP 供 Web 浏览器查看。

然而，更强大的技术是创建 *servlet*，它们存在于自己的类中，并对发送给它们的请求和响应拥有更多控制权：

```
require 'webrick'
class MyServlet < WEBrick::HTTPServlet::AbstractServlet
  def do_GET(request, response)
    response.status = 200
    response.content_type = "text/plain"
    response.body = "Hello, World!"
  end
end

server = WEBrick::HTTPServer.new( :Port => 1234 )
server.mount "/", MyServlet
trap("INT"){ server.shutdown }
server.start
```

这段代码更复杂一些，但你现在可以访问 `request` 和 `response` 对象，它们分别代表传入的请求和传出的响应。

例如，你现在可以通过这样一行代码来找出用户试图在其浏览器中访问的 URL：

```
response.body = "You are trying to load #{request.path}"
```

`request.path` 包含 URL 中的路径（例如，从 `http://127.0.0.1:1234/abcd` 中获取 `/abcd`），这意味着你可以解释用户试图请求什么，调用不同的方法，并提供正确的输出。

这是一个更复杂的示例：

```
require 'webrick'
class MyNormalClass
  def MyNormalClass.add(a, b)
    a.to_i + b.to_i
  end
  def MyNormalClass.subtract(a,b)
    a.to_i - b.to_i
  end
end

class MyServlet < WEBrick::HTTPServlet::AbstractServlet
  def do_GET(request, response)
    if request.path == '/add'
      a, b = request.query['a'], request.query['b']
      response.status = 200
      response.content_type = 'text/plain'
      response.body = MyNormalClass.add(a,b).to_s
    elsif request.path == '/subtract'
      a, b = request.query['a'], request.query['b']
      response.status = 200
      response.content_type = 'text/plain'
      response.body = MyNormalClass.subtract(a,b).to_s
    else
      response.status = 404
      response.body = "No such method."
    end
  end
end

server = WEBrick::HTTPServer.new( :Port => 1234)
server.mount '/', MyServlet
trap('INT'){ server.shutdown }
server.start
```

在这个例子中，你有一个常规的基本 Ruby 类，名为 `MyNormalClass`，它实现了两个基本的算术方法。WEBrick servlet 使用 `request` 对象从 URL 中检索参数，并从 `request.path` 获取请求的 Ruby 方法。如果参数未传递，则返回一个 HTTP 错误。

要使用前面的脚本，你可以使用如下 URL：

```
http://127.0.0.1:1234/add?a=10&b=20
http://127.0.0.1:1234/subtract?a=100&b=10
http://127.0.0.1:1234/subtract
You did not provide the correct parameters.
http://127.0.0.1:1234/abcd?a=10&b=20
No such method.
```


## 摘要

在本章中，我们探讨了如何部署 Ruby 程序和库，以及如何通过网络将其功能提供给 Web 浏览器和其他应用程序。我们还对运行环境进行了查询，以便能够根据不同操作系统的特点采取不同的技术手段。

让我们回顾一下本章涵盖的主要概念：

- **释伴行（Shebang line）**：源代码文件开头的一行特殊内容，用于确定由哪个解释器处理该文件。主要应用于基于 UNIX 的操作系统，当与 Apache Web 服务器配合使用时，在 Windows 上也能工作。

- `RUBY_PLATFORM`：Ruby 预置的一个特殊变量，包含当前平台（运行环境）的名称。

- **环境变量**：由操作系统或其他进程设置的特殊变量，包含与当前执行环境相关的信息以及操作系统的信息。

- **RubyGems.org**：一个集中式仓库和网站，专门用于托管和分发 Ruby 项目和库。

- **GitHub**：一个广受欢迎的中心化站点和社区平台，用户使用 Git 源代码管理系统——如今在 Ruby 世界非常流行。你可以访问 [`https://github.com/`](https://github.com/) 找到它。

- **CGI**：通用网关接口（Common Gateway Interface）。一种标准，使 Web 服务器能够执行脚本，并在 Web 用户与该服务器上的脚本之间提供接口。

- **WEBrick**：Ruby 的一个简单易用的 HTTP 服务器库，随 Ruby 标准库一同提供。

在第 15 章中，我们将回到网络服务器的讨论，但会以不同的方式进行；不过在此之前，第 11 章中我们将探讨一些更高级的 Ruby 主题，以充实我们目前已经介绍过的内容。

