# 1. 让我们开始：安装 Ruby

Ruby 是一种流行的编程语言，但并非所有计算机都默认安装了它。本章将带你完成在你的计算机上安装 Ruby 的必要步骤。

作为一种开源语言，Ruby 已经被改编以在许多不同的计算机平台和架构上运行。这意味着如果你在一台机器上开发了一个 Ruby 程序，你很可能会在另一台机器上无需任何修改就能运行它。你可以在以下所有操作系统和平台上使用 Ruby（以某种形式）：

*   Microsoft Vista、7、8 和 10
*   Mac OS X
*   Linux（大多数发行版）
*   BSD（包括 FreeBSD 和 OpenBSD）
*   任何存在完整 Java 虚拟机的平台（使用 JRuby）

> `注意`
>
> Ruby 的某些具体细节因平台而异，但本书中的大部分代码（尤其是前几章）在所有变体上都能运行。当我们开始研究更复杂的代码，例如外部库以及 Ruby 与其他系统之间的接口时，你应该准备好对代码进行修改，或者接受无法使用所有功能的事实。不过，如果你使用 Windows、Linux 或 OS X，几乎所有内容都将按本书所述方式运行，无需修改。

在开始使用 Ruby 之前，你需要通过在你的系统上安装一个 Ruby 实现，让计算机理解 Ruby 语言，我将首先介绍这一点。在某些情况下，你的计算机上可能已经安装了 Ruby，我们也会讨论这些情况，因为你可能无需做任何操作就能开始。

## 安装 Ruby

通常，当你将 Ruby 安装到计算机上时，你会得到 `Ruby 解释器`，即理解用 Ruby 语言编写的其他程序的程序，以及一系列扩展和库，以使你的 Ruby 功能更完善。

为了满足大多数读者的需求，无需查阅外部文档，我将提供在 Windows、Mac OS X 和 Linux 上使用 Ruby 的完整说明，以及指向其他平台 Ruby 实现的链接。在每种情况下，我都会提供检查安装是否成功的说明，然后再将你引导至第[2]章的编程乐趣中。

> `注意`
>
> Ruby 有多个版本。本书中的代码主要针对 3.0 及以上版本，但几乎所有代码在旧版本中也能运行。Ruby 各个版本之间存在重大差异，这些差异在你接触更高级的主题时会变得重要，但在这个阶段，你可以选择在你的平台上最容易安装的版本。或者，如果你的机器上已经安装了 Ruby，就直接使用它。

### Windows

Ruby 最初是为在 UNIX 及 UNIX 相关操作系统（如 Linux）下使用而设计的，但 Windows 用户可以使用一个出色的 Windows 专用安装程序，该程序会安装 Ruby、大量扩展、一个源代码编辑器以及各种文档。Windows 上的 Ruby 与其他操作系统上的 Ruby 一样可靠和实用，并且 Windows 是开发 Ruby 程序的合理环境。

要尽快启动并运行，请遵循以下步骤：

1.  打开 Web 浏览器，访问 [`https://rubyinstaller.org/`](https://rubyinstaller.org/)。
2.  点击大的 `Download`（下载）按钮，然后选择最新版本进行下载。有两个下载区域：“with devkit”（含开发工具包）和“without devkit”（不含开发工具包）。建议下载“with devkit”区域下的安装程序。请确保选择“x64”下载。如果你有兴趣，下载页面的侧边栏中有关于该安装程序的更多详细信息。
3.  运行下载的文件以启动安装程序。
4.  如果 Windows 弹出“安全错误”窗口，请点击“运行”按钮以给予许可。
5.  出现一个典型的安装程序界面，并附有一些说明。在初始屏幕上，点击接受许可协议，然后点击 `Next`（下一步）。
6.  逐步完成各个安装屏幕。除非你有特殊原因不这样做，否则让安装程序将 Ruby 安装在其默认位置和默认程序组中。如果可能，请勾选“将 Ruby 可执行文件添加到 PATH”复选框，以及“将 .rb 和 .rbw 文件与此 Ruby 安装关联”选项。
7.  如果有选项，请安装“MSYS2 开发工具链”。它提供了比 Windows 本身更丰富的命令行界面。本书不会使用它，但我建议你了解一下 MSYS2 的功能。
8.  当安装程序显示 `Finish`（完成）按钮时，安装即告完成。

如果 Ruby 正确安装，恭喜你！要测试你的 Ruby 安装对于第 2 章是否工作正常，你需要加载 **Interactive Ruby**（交互式 Ruby）提示符或 `irb`。如果你使用的是 Windows 7 或更高版本，请使用搜索栏搜索“irb”来找到它。你应该会在结果中看到“Interactive Ruby”。点击“Interactive Ruby”图标启动该工具。如果程序成功加载，你将看到一个类似图 1-1 的屏幕。

![../images/340896_4_En_1_Chapter/340896_4_En_1_Fig1_HTML.jpg](img/340896_4_En_1_Fig1_HTML.jpg)

图 1-1

在 Windows 10 上运行的 **Interactive Ruby**（`irb`）提示符

如果 `irb` 正常启动，则说明 Ruby 安装正确。恭喜你！最后，你需要熟悉如何从命令提示符运行 Ruby 及其相关工具，并使用搜索工具栏搜索“Start Command Prompt with Ruby”。你应在结果中看到“Start Command Prompt with Ruby”。点击该图标启动命令提示符。

在本书中，将提供可在命令提示符下使用的命令。这是因为使用此类命令提示符是 Linux 和 OS X 等操作系统中的标准技术。例如，在第 7 章中，我们将介绍如何为 Ruby 安装额外功能（库），届时将使用命令提示符。因此，你有必要知道如何访问它并运行程序。

如果在此提示符下输入 `irb` 并按 Enter，你应该会看到类似如下的内容：

```
irb(main):001:0>
```

如果你看到上述行，则一切设置正确，你可以输入 `exit` 并按 Enter 返回到命令提示符。

现在你可以进入第 2 章，开始亲自体验 Ruby 语言。

### Mac OS X/macOS

与 Windows 不同，大多数运行 OS X 的现代苹果机器都预装了某个版本的 Ruby。OS X Catalina (10.15.4) 预装了 Ruby 2.6。不建议使用此版本的 Ruby，因为它存在一些限制，会使开发变得困难。相反，我们将使用 **Homebrew** 来安装 Ruby。当你变得更加高级时，我建议你研究一下类似 `rbenv` ([`https://github.com/rbenv/rbenv`](https://github.com/rbenv/rbenv)) 和 `rvm` ([`https://rvm.io/`](https://rvm.io/)) 这样的工具，它们有助于在同一台计算机上管理多个 Ruby 版本。

#### 使用 Homebrew 在 OS X 上安装 Ruby

由于我们不使用系统提供的 Ruby 版本，我们将使用一个名为 **Homebrew** ([`https://brew.sh/`](https://brew.sh/)) 的打包系统来安装它。安装 Homebrew 很简单。打开一个终端，输入以下命令：

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

一旦 Homebrew 安装完成，你可以运行 `brew install ruby` 来安装最新版本的 Ruby。然后你可以使用命令 `ruby -v` 测试 Ruby 是否安装正确。如果此命令不起作用，请重启终端并重试。

`注意`

如果你运行的是 OS X Catalina 或更高版本，你可能需要将你的终端链接到 Ruby 安装目录。可以通过运行以下命令来完成：`echo 'export PATH="/usr/local/opt/ruby/bin:$PATH"' >> ~/.bash_profile`

如果 Homebrew 安装命令不起作用，请访问 Homebrew 网站 [`https://brew.sh/`](https://brew.sh/) 了解安装 Homebrew 的详细信息。

### Linux

作为一种开源编程语言，Ruby 已随许多 Linux 发行版预装。不过，这并非普遍情况，但你可以按照下一节的说明检查 Ruby 是否已安装。如果失败，则有进一步的说明帮助你安装它。

#### 检查 Linux 上是否安装了 Ruby

尝试从命令提示符（或终端窗口）运行 Ruby 解释器，如下所示：

```
ruby –v
```

如果安装了 Ruby，屏幕将打印当前 Ruby 版本。本书要求最低版本为 2.7.1（首选 3.0+），因此如果版本低于 2.7.1，你需要继续阅读本章，安装一个更新的 Ruby 版本。但是，如果 Ruby 看起来已安装且是最新版本，请尝试运行 `irb` 交互式 Ruby 解释器，如下所示：

```
irb
```

运行 `irb` 后，你应该得到以下输出：

```
irb(main):001:0>
```

如果运行 `irb` 得到类似的输出，你可以进入第 2 章。（你可能希望输入 `exit` 并按 Enter 回到命令行！）否则，请继续阅读以安装新版本的 Ruby。

#### 使用包管理器安装 Ruby

在 Linux 上安装 Ruby 的过程因不同的 Linux 发行版而异。某些发行版，例如 Debian、Arch Linux 和 Red Hat，提供了“包管理器”以简化程序的安装。其他发行版则要求直接从源代码安装或事先安装包管理器。

如果你熟悉使用 `emerge`、`rpm` 或 `apt-get`，则可以通过以下方法快速安装 Ruby：

*   *Yum (在 Red Hat、CentOS 和 Fedora 上)*：按如下方式安装：`sudo yum install -y ruby`
*   *Pacman (在 Arch Linux 上)*：按如下方式安装：`sudo pacman -S ruby`
*   *Debian*：使用 `apt-get`，如下所示：`sudo apt-get install ruby-full`
*   *基于 Ubuntu 的发行版：* 使用 `snap`，如下所示：`sudo snap install ruby --classic`

如果这些方法之一对你有效，请按前文所示尝试运行 Ruby 和 `irb`，如果准备好了，就可以进入第 2 章。或者，你可以在你的发行版软件包仓库中搜索 Ruby，因为你的发行版中 Ruby 软件包的名称可能不是标准的，或者会随时间变化。但是，如果所有方法都失败了，你可以在下一节中直接从其源代码安装 Ruby。

## 从源代码安装 Ruby

如果你不介意亲自动手，从源代码安装 Ruby 是一个不错的选择。该过程在所有形式的 UNIX 系统上都是类似的（不仅限于 Linux，在 OS X 上也能工作）。以下是基本步骤：

1.  确保你的 Linux 发行版可以通过搜索 `make` 和 `gcc` 工具来从源代码构建应用程序（在 OS X 上，Xcode 允许你安装这些工具）。在终端中，你可以使用 `which gcc` 和 `which make` 来检查是否已安装开发工具。如果未安装，你需要安装这些开发工具（在 Ubuntu 上，尝试 `apt-get install build-essential`；在 Red Hat 或 CentOS 上，尝试 `sudo yum groupinstall "Development Tools"`）。
2.  打开网页浏览器，访问 [www.ruby-lang.org/](http://www.ruby-lang.org/)。
3.  点击页面顶部的“下载”链接。
4.  在下载页面，滚动到“编译 Ruby – 源代码”部分，并下载包含最新版本的归档文件。这将下载一个包含最新稳定版 Ruby 源代码的 `tar.gz` 文件。
5.  解压 `tar.gz` 文件。如果你在命令提示符或终端窗口中，请进入与 `ruby-3.x.x.tar.gz` 文件相同的目录，并运行 `tar xzvf ruby-3.x.x.tar.gz`（其中 `ruby-3.x.x.tar.gz` 是你刚刚下载的文件名）。
6.  进入解压时创建的 Ruby 文件夹。如果此时你未使用命令提示符，请打开一个终端窗口并进入该目录。
7.  运行 `./configure` 来生成 makefile 和 `config.h` 文件。如果你收到大量错误，特别是关于没有 C 编译器的错误，说明你没有在操作系统上正确安装开发工具，应在网上搜索进一步帮助以了解如何实现这一点。
8.  运行 `make` 从源代码编译 Ruby。这可能需要一些时间。
9.  运行 `make install` 将 Ruby 安装到系统上的正确位置。你需要以超级用户（例如 root）身份执行此操作，因此如果你尚未以超级用户身份登录，你可能需要运行 `sudo make install` 并输入密码。
10. 如果此时出现错误，请阅读伴随源代码文件的 README 文件以获取指示。否则，尝试使用 `ruby -v` 查看现在安装的 Ruby 版本。

如果此时出现了预期的 Ruby 版本，你就可以继续学习第 2 章并开始编程了。如果你收到错误，提示找不到 Ruby 或安装了错误版本的 Ruby，那么 Ruby 的安装位置可能不在你的路径中（即操作系统查找要运行的文件的位置）。要解决此问题，请向上滚动并准确找到 Ruby 的安装位置（通常在 `/usr/local/bin` 或 `/usr/bin` 中），并将相关目录添加到你的路径中。此操作的过程因发行版和 shell 类型而异，请参阅你的 Linux 文档以了解如何更改路径。

一旦你可以检查正在运行的 Ruby 版本，并且可以运行 `irb` 并看到 Ruby 解释器提示符，你的 Ruby 安装就完成了（暂时如此！），然后你可以继续学习第 2 章。

## 其他平台

如果你没有使用 Windows、OS X 或 Linux，你可能可以使用 Ruby 的变体或移植版本。直到 2.0 版本，官方的 Ruby 解释器都支持各种其他平台（包括 BeOS、MS-DOS，甚至 Atari ST），但现在它主要专注于主流操作系统，因此在本版中，我们将不提供任何指引，因为它们已经过时了。

在许多情况下，某些操作系统的 Ruby 版本可能已过时或不支持。如果出现这种情况，并且你有信心能够直接从 Ruby 源代码编译自己的 Ruby 版本，可以从 [www.ruby-lang.org/](http://www.ruby-lang.org/) 下载源代码。

要测试 Ruby 是否已安装到足以继续学习本书，你需要通过询问 Ruby 其版本号来检查，如下所示：

```
ruby -v
```

你还需要能够访问 Ruby 的交互式提示符 `irb`。只需运行 `irb`（如果它在你的路径中）即可访问，如下所示：

```
irb
```

如果 Ruby 和 `irb` 无法无错误地运行，你需要针对你的特定平台寻求帮助。附录 B 提供了一些有用的资源列表。如果 `irb` 加载成功，你可以输入 `exit` 并按 Enter 键再次关闭它。

## 总结

在本章中，我们重点确保正确安装了 Ruby，并且你可以运行 `irb` 工具，你将在接下来的几章中使用它。

尽管 Ruby 是一种易于学习和开发的编程语言，但很容易被 Ruby 本身的管理、安装和升级所困扰。由于 Ruby 是一种不断发展的语言，本章所涵盖的内容可能会过时，并且会陆续出现其他安装 Ruby 的方法。

成为一名熟练的 Ruby 开发者的一个重要部分是能够使用 Ruby 社区提供的资源，并能够随着时间的推移找到最新的帮助来源。Ruby 社区，包括鄙人，在大多数情况下都可以提供帮助，第 5 章和附录 B 中会介绍各种可供尝试的资源。