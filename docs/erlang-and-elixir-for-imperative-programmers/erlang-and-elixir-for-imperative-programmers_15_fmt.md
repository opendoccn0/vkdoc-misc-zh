# 环境与部署

## 安装

你需要在机器上配置 `Erlang/OTP` 和 `Elixir`。开发环境与生产环境的差异将在第 7 章和第 8 章中讨论。目前，你只需安装运行 `Erlang` 和 `Elixir` 代码所需的最小应用程序和框架。

![A434453_1_En_6_Figa_HTML.jpg](img/A434453_1_En_6_Figa_HTML.jpg) `Docker`

如果你不想在物理机上安装 `Erlang/OTP` 和 `Elixir`，可以阅读本章后续关于 `Docker` 容器的内容。

从 [Erlang 下载](https://www.erlang-solutions.com/downloads/download-erlang-otp) ¹（二进制文件由 Erlang Solutions 分发）和 [Elixir](http://elixir-lang.org/install.html) ² 的网站，可以下载预编译包或源码。我本人在 `Windows`（8.1、10）、`Mac OS X`（10.11.x）和 `Ubuntu` 14.04/16.04 LTS 64 位（在 `Windows` 主机上的 `VirtualBox` VM 和 `Mac OS X` 上的 `Parallels` VM 中）上，安装过程都非常直接。

![A434453_1_En_6_Figb_HTML.jpg](img/A434453_1_En_6_Figb_HTML.jpg) 如果你在 `VirtualBox` VM 中使用 `Ubuntu`

不要忘记配置 `Ubuntu` 机器，以允许拖放和共享文件夹。

在 `VirtualBox` 菜单中，将 `设备 > 拖放` 和 `设备 > 共享剪贴板` 设置为 `双向`。对于共享文件夹，在 Shell 中运行命令 `sudo adduser <用户名> vboxsf`，并在宿主机上的 VM 设置中定义一个要共享的文件夹。

## 测试环境设置

`Erlang` 和 `Elixir` 都安装了一个 REPL（读取-求值-打印循环）。与类似的语言系统一样，可以在 REPL 中直接测试表达式和其他语言结构。实际上，`Elixir` 和 `Erlang` 在运行 REPL 时会启动一个虚拟机，这可以通过 Shell 或在 `Windows` 中运行程序来完成。

与 `Java` 或 `.Net` 等环境的一个重大区别是，默认情况下不提供 IDE。REPL 用于测试代码片段或运行文件中的模块。`Ruby` 和 `F#` 开发者会对这种方法感到熟悉，但其他人可能会怀念默认的集成环境。

现在让我们看看你的设置是否正确并且能否正常工作。你将定义一个名为 `double` 的函数，该函数将其参数乘以 2。然后，你将在整数列表上调用 `double`，这通过 `map` 函数完成：列表中的每个元素作为 `double` 的参数，结果是一个新列表。

### Erlang

通过打开 Shell 并在 `Linux` 或 `OS X` 中输入 `erl` 来运行 `Erlang` REPL；在 `Windows` 系统中，输入 `werl` 或单击安装提供的图标。你应该会看到类似示例 6-1 中的一行。

```
Erlang/OTP 18 [erts-7.1] [source] [64-bit] [smp:8:8] [async-threads:10] [hipe] [\ kernel-poll:false]    [dtrace]
```

示例 6-1.

数字 18 和 7.1 表示 Erlang 系统和 Erlang 运行时系统（`erts`）的版本，在你的情况下可能不同。

输入示例 6-2 中第 5 行和第 7 行的语句（不要忘记每行语句末尾的点号 (.)！）。你将看到第 8 行显示的结果。

```
1   Erlang/OTP 18 [erts-7.1] [source] [64-bit] [smp:8:8] [async-threads:10] [hipe]
2   [\kernel-poll:false] [dtrace]

4   Eshell V6.4 (abort with ^G)
5   1>  Double  =  fun(X)  ->  2  *  X  end.
6   #Fun
7   2> lists:map(Double, [1,2,3,4,5]).
8   [2,4,6,8,10]
9   3>
```

示例 6-2.

使用 `Ctrl+Command+C` 退出 `Erlang` REPL，并在显示示例 6-3 中的信息时，输入 `a`。

```
BREAK: (a)bort (c)ontinue (p)roc info (i)nfo (l)oaded
(v)ersion   (k)ill (D)b-tables (d)istribution
```

示例 6-3.

### Elixir

要查看 `Elixir` REPL，你必须在 Shell 中输入 `iex`；你将看到示例 6-4 中显示的行。

```
1   Erlang/OTP 19 [erts-8.0.2] [source] [64-bit] [smp:8:8] [async-threads:10] [hipe]\
2    [kernel-poll:false] [dtrace]

4   Interactive Elixir (1.3.2) - press Ctrl+C to exit (type h() ENTER  for help)
5   iex(1)>
```

示例 6-4.

第一行是 Erlang 系统的横幅。第四行显示 Elixir 系统的版本。和之前一样，数字可能与你的输出不同。输入 `elixir` 而不是 `iex` 将显示非交互式 `Elixir` 版本的帮助文本，可用于运行脚本、启动应用程序或调用其他任务；参见示例 6-5。

```
$  elixir
Usage: elixir [options] [.exs file] [data]
-v                 Prints  version  and  exits
-e "command"       Evaluates the given command (*)
-r "file"          Requires the given files/patterns (*)
-S "script"        Finds and executes the given script
-pr "file"         Requires the given files/patterns in parallel (*)
-pa "path"         Prepends the given path to Erlang code path (*)
-pz "path"         Appends the given path to Erlang code path (*)
--app "app"        Starts the given app and its dependencies (*)
--erl  "switches"  Switches to be passed down to Erlang (*)
--name "name"      Makes and assigns a name to the distributed node
--sname "name"     Makes and assigns a short name to the distributed node
--cookie "cookie"  Sets a cookie for this distributed node
--hidden           Makes a hidden node
--detached         Starts the Erlang VM detached from console
--werl             Uses Erlang's Windows shell GUI (Windows only)
--no-halt          Does not halt the Erlang VM after execution
** Options marked with (*) can be given more than once
** Options given after the .exs file or -- are passed down to the executed code
** Options can be passed to the Erlang runtime using ELIXIR_ERL_OPTIONS or --erl
```

示例 6-5.

输入示例 6-6 中第 5 行和第 7 行的语句（这次，语句末尾没有点号）。

```
1   Erlang/OTP 19 [erts-8.0.2] [source] [64-bit] [smp:8:8] [async-threads:10] [hipe]\
2    [kernel-poll:false] [dtrace]

4   Interactive Elixir (1.3.2) - press Ctrl+C to exit (type h() ENTER  for help)
5   iex(1)> double = fn x-> 2 * x  end
6   #Function
7   iex(2)>  Enum.map(   [1,2,3,4,5],double)
8   [2, 4, 6, 8, 10]
9   iex(3)>
```

示例 6-6.

两种情况下结果相同，但即使这些简短的程序也让你初步了解 `Erlang` 和 `Elixir` 的不同语法。在第 7 行，你也可以使用 `Erlang` 的 `lists` 库来达到相同的结果；参见示例 6-7。

```
:lists.map(double,[1,2,3,4,5])
```

示例 6-7.

在 `Elixir` 中，你可以通过将冒号 (`:`) 写在模块名称前来调用任何 `Erlang` 库，然后使用点运算符访问函数，类似于面向对象语言。`Elixir` 的例子展示了另一个在定义领域特定语言时会很方便的特性：大多数情况下，用于包裹参数的小括号可以省略。

请注意：`Erlang` 对变量（以大写字母开头）和原子（表示常量，以小写字母开头）有严格的命名约定。上面例子中函数声明里的 `X` 是一个变量。在调用 `map` 时的模块名 `lists` 是一个原子。在 `Elixir` 中，原子以冒号开头，因此从 `Erlang` 中的 `lists` 变为 `Elixir` 中的 `:lists`。所有这些将在后续章节中变得更加清晰。

REPL 是一种尝试代码的好方法，但对于更大的项目，需要编辑器或更好的集成开发环境（IDE）。有些编辑器内置了对 `Erlang` 或 `Elixir` 语法高亮的支持，或者可以通过插件实现。当在安装了 `Emacs` 的机器上安装 `Erlang` 时，它会添加 [Erlang 模式](http://www.erlang.org/doc/apps/tools/erlang_mode_chapter.html)（[适用于 Emacs](http://www.erlang.org/doc/apps/tools/erlang_mode_chapter.html)）³，该模式将 Erlang shell 集成到 `Emacs` 中，并允许在 `Emacs` 内部进行编译。还有一个 [适用于 Emacs 的 Elixir 模式](https://github.com/elixir-lang/emacs-elixir) ⁴ 可供使用。类似的包也适用于 [Vim](https://github.com/jimenezrick/vimerl) ⁵ 和 GitHub 的 Atom（针对 [Erlang](https://atom.io/packages/language-erlang) ⁶ 和 [Elixir](https://github.com/lucasmazza/language-elixir) ⁷）。在 `Mac` 上，一个混合了 `Vim` 和 `Emacs` 的选择是 [Spacemacs](http://spacemacs.org/) ⁸，它可以运行 [Alchemist](https://github.com/tonini/alchemist.el) ⁹，这对许多人来说是在 `Mac` 上最佳的 `Elixir` 开发环境。

一个跨平台的开发环境是 [IntelliJ IDEA](https://www.jetbrains.com/idea/) ¹⁰。它提供了对 `Erlang` 和 `Elixir` 的集成能力，并可用于编辑和编译。社区版足以开发非商业性的 `Erlang` 和 `Elixir` 程序。

在本书中，我在所有平台上结合使用了 `Atom` 和 shell，以确保兼容性。

### Docker 容器

在机器上启动一个 Docker 容器并直接使用 REPL 非常方便，无需经历安装过程。

当然，如果你想使用预定义的 Docker 容器，则需要安装 Docker。Docker 网站提供了针对 [Windows](https://docs.docker.com/installation/windows/) ¹¹、[Mac OS X](https://docs.docker.com/installation/mac/) ¹² 和 [Ubuntu](https://docs.docker.com/installation/ubuntulinux/) ¹³ 的详细安装说明。Ubuntu 的安装步骤比 Windows 和 OS X 多，后两者只需运行安装程序即可。我还不得不重启了几次 Ubuntu，直到我的用户权限被正确识别，才能成功运行 Docker 命令。Windows 和 OS X 上的 Docker 包装了 Linux 虚拟机，因为显而易见的原因，这些操作系统上无法运行原生的 Linux 容器。Ubuntu 的安装（以及我在其他不同 Linux 系统上未测试过的安装）无疑是 Docker 预期运行的方式。2016 年 3 月，Docker 开始了针对 [Mac 和 Windows](https://blog.docker.com/2016/03/docker-for-mac-windows-beta/) ¹⁴ 的更集成应用的 beta 计划。它们集成了工具，并且根据我的初步测试，使许多任务变得更简单。最大的优势是 `VirtualBox` 不再是必需的，使用 Docker 的机器上无需再安装它，因为这些程序自带轻量级的嵌入式 Linux。

示例 6-8 中展示的 `Dockerfile` 创建了一个基于 Ubuntu 的容器（本例中使用的是由 Phusion 提供的最小化 Ubuntu 镜像），并安装了 Erlang 和 Elixir。

```
1   FROM phusion/baseimage:0.9.18
2   MAINTAINER Wolfgang Loder @wolfgang_loder

4   ENV REFRESHED_AT 2016-08-08

6   RUN echo /root /etc/container_environment/HOME

8   CMD ["sbin/my_init"]

10   # Set the locale
11   RUN locale-gen en_US.UTF-8
12   ENV LANG en_US.UTF-8
13   ENV LANGUAGE en_US:en
14   ENV LC_ALL en_US.UTF-8

16   # Set versions
17   ENV ERLANG_VERSION=1:19.0
18   ENV ELIXIR_VERSION=1.3.2

20   WORKDIR /tmp

22   # See : https://github.com/phusion/baseimage-docker/issues/58
23   RUN echo 'debconf debconf/frontend select Noninteractive' | debconf-set-selectio\
24   ns

26   # Get prerequisites
27   RUN apt-get update &&  apt-get install -y \
28       git \
29       make \
30       unzip \
31       wget

33   # Set up Erlang
34   RUN wget http://packages.erlang-solutions.com/erlang-solutions_1.0_all.deb && d\
35   pkg -i erlang-solutions_1.0_all.deb
36   RUN apt-get update
37   RUN apt-get install erlang -y \
38     && apt-get clean \
39     && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

41   # Set up Elixir from precompiled zip on GitHub
42   WORKDIR /usr/local/elixir
43   RUN wget https://github.com/elixir-lang/elixir/releases/download/v$ELIXIR_VERSIO\
44   N/Precompiled.zip \
45     && unzip Precompiled.zip \
46     &&  ln  -s  /usr/local/elixir/bin/elixirc  /usr/local/bin/elixirc  \
47     &&   ln  -s  /usr/local/elixir/bin/elixir  /usr/local/bin/elixir  \
48     &&  ln -s /usr/local/elixir/bin/mix /usr/local/bin/mix \
49     &&  ln -s /usr/local/elixir/bin/iex /usr/local/bin/iex \
50     &&  rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* \
51     &&     rm     /usr/local/elixir/Precompiled.zip

53   WORKDIR /
```

在第 17 和 18 行中，设置了两个环境变量来定义要使用的 `Erlang` 和 `Elixir` 版本。如果你想安装与 `Dockerfile` 中所示不同的版本，请在此处更改它们。如果这样做，请小心选择匹配的 `Erlang`/`Elixir` 对。例如，`Elixir 1.0.3` 无法与 `Erlang 17.5` 配合使用。目前（2016 年中）`Erlang` 版本是 `19.2`，`Elixir` 版本是 `1.3.2`，但在本书出版时，版本号将会发生变化。

`Elixir` 需要在启用了 `UTF-8` 的系统上运行；否则它将无法工作。

`Elixir` 版本是从 `GitHub` 下载的预编译 `zip` 文件。也可以在创建 `Docker` 容器期间下载源代码并编译 `Elixir`。

该脚本会尽可能清理临时文件，但创建的容器大小仍然约为 `700MB`。

你可以通过在包含 `Dockerfile` 的文件夹中的命令行上执行示例 6-9 中所示的命令来构建 `Docker` 镜像。

```dockerfile
1   docker build -t bookcompanionee:1.0 .
```

然后可以用示例 6-10 中所示的语句运行该容器。

```bash
docker run -t -i bookcompanionee:1.0 /bin/bash
```

另外，也可以使用预定义的容器。`Docker Hub` 提供了官方镜像，其中包括 `Erlang` 和 `Elixir`。`Elixir` 容器基于 `Erlang` 容器构建，并安装了开发所需的一切，包括 `Rebar3`。可以按照示例 6-11 所示从 `Docker Hub` 仓库中拉取它。

```bash
1   docker pull elixir
```

另一个选项是使用 `Docker Compose` 来生成多个容器，其中一些运行 `Erlang`/`Elixir`，另一些运行数据库。它包括三个步骤：

- 为所有应用程序和服务创建 `Dockerfile`。
- 在 `Docker Compose` 文件中定义应用程序需要运行的所有服务。
- 执行 `composer` 命令以启动或停止所有服务。

示例 6-12 中所示的文件（`docker-compose.yml`）实现了这个场景。

```yaml
1   version: '2'
2   services:
3     elixir:
4       image: elixir
5       links:
6         - postgres
7         - mongo
8   postgres:
9     image: postgres
10     ports:
11     - "5432:5432"
12   environment:
13    POSTGRES_PASSWORD: postgres
14    POSTGRES_USER: postgres
15   mongo:
16     image: mongo
17     ports:
18      - "27017:27017"
```

你定义了三个服务：`Elixir`、`PostgreSQL` 和 `MongoDB`。`Elixir` 服务可以通过定义的端口与数据库服务器通信。

然后使用示例 6-13 中所示的命令来启动所有容器。

```bash
docker-compose run elixir
```

列出所有运行中的容器将显示示例 6-14 中的输出（省略了一些列）。

```text
1   $ docker ps
2   IMAGE        COMMAND                  STATUS          PORTS
3   elixir       "iex"                    Up 43 seconds
4   mongo        "/entrypoint.sh mongo"   Up 43 seconds   0.0.0.0:27017->27017/tcp
5   postgres     "/docker-entrypoint.s"   Up 43 seconds   0.0.0.0:5432->5432/tcp
```

`Elixir` 镜像运行 `iex`，官方数据库镜像通过预定义的脚本提供服务。你没有定义的是数据库文件位于宿主机器上；如果你停止服务，所有数据也将被删除。

当你不再需要这些容器时，可以发出 `down` 命令，如示例 6-15 所示。

```text
1   $  docker-compose  down
2   Stopping docker_elixir_run_1 ... done
3   Stopping docker_mongo_1 ... done
4   Stopping docker_postgres_1 ... done
5   Removing docker_elixir_run_1 ... done
6   Removing docker_mongo_1 ... done
7   Removing docker_postgres_1 ... done
8   Removing network docker_default
```

### 下载还是构建容器？

这个问题的答案当然取决于你对容器维护者的信任程度。使用 `Docker` 工具下载并运行容器更容易。从 `Dockerfile` 构建容器需要花费时间；另一方面，你确切地知道容器中运行了什么。

当然，不一定需要运行 `Docker` 容器。传统的将所有开发所需内容安装在一台机器或一个虚拟机上的方法仍然是一个不错的解决方案。

### 部署

当开发者用 Erlang 或 Elixir 编写代码、完成测试并确认在本地可以正常运行后，下一步就是将应用部署到网络或云端的服务器上。

你可能会惊讶地发现，部署 Erlang/Elixir 应用并非易事。这里没有简单的复制粘贴解决方案，也没有一键部署的便捷方式。原因在于，运行 Erlang 或 Elixir 应用的系统上必须要有 Erlang 虚拟机（即运行时）可用。

![A434453_1_En_6_Figd_HTML.jpg](img/A434453_1_En_6_Figd_HTML.jpg) 什么是应用？

当我们在 Erlang 系统中谈及“应用”时，它并非指可以从命令行直接运行或通过点击图标启动的可执行文件。

应用是一组协同工作的模块集合，但它们并不会被编译成一个单一的二进制文件。

Java 世界的 JVM 和 .Net 世界与此类似，但那些运行时要么由操作系统提供（如 .Net 的情况），要么极有可能是操作系统发行版的一部分，例如 JVM。

在 Erlang/OTP 中，其原则是将代码与嵌入式运行时及其所有依赖项一起打包发布。从保证应用能够启动和运行的角度来看，这是合理的。此外，同一台机器上的不同应用可以运行不同版本的 Erlang。许多开发者都了解版本间不兼容带来的影响；尤其是 Windows 开发者，他们可能经历过“DLL 地狱”。嵌入式运行时的缺点在于，发布包体积较大，并且在分布式系统或集群上进行部署需要仔细规划。

![A434453_1_En_6_Fige_HTML.jpg](img/A434453_1_En_6_Fige_HTML.jpg) 什么是发布包？

发布包会将 Erlang 的二进制文件以及必要的库/Beam 文件/应用复制到一个发布目录中，形成一个自包含的 Erlang 系统。其中包含一个启动脚本，该脚本定义了如何以正确的顺序启动各个应用并使其保持运行状态。

你可以根据设计目标，自由地混合使用 Erlang 和 Elixir 模块。在二进制发布包中，它们之间没有区别，因为所有代码都会被编译成符合 Beam 规范的代码。在进入此阶段之前，你必须了解如何实际处理 Erlang 和 Elixir 源代码以创建发布包。

在第 7 章中，你将了解可用于编译、测试和部署代码的各种工具。

脚注 1

[`www.erlang-solutions.com/downloads/download-erlang-otp`](http://www.erlang-solutions.com/downloads/download-erlang-otp)

[`http://elixir-lang.org/install.html`](http://elixir-lang.org/install.html)

[`www.erlang.org/doc/apps/tools/erlang_mode_chapter.html`](http://www.erlang.org/doc/apps/tools/erlang_mode_chapter.html)

[`https://github.com/elixir-lang/emacs-elixir`](https://github.com/elixir-lang/emacs-elixir)

[`https://github.com/jimenezrick/vimerl`](https://github.com/jimenezrick/vimerl)

[`https://atom.io/packages/language-erlang`](https://atom.io/packages/language-erlang)

[`https://github.com/lucasmazza/language-elixir`](https://github.com/lucasmazza/language-elixir)

[`http://spacemacs.org`](http://spacemacs.org)

[`https://github.com/tonini/alchemist.el`](https://github.com/tonini/alchemist.el)

[`www.jetbrains.com/idea/`](http://www.jetbrains.com/idea/)

[`https://docs.docker.com/installation/windows/`](https://docs.docker.com/installation/windows/)

[`https://docs.docker.com/installation/mac/`](https://docs.docker.com/installation/mac/)

[`https://docs.docker.com/installation/ubuntulinux/`](https://docs.docker.com/installation/ubuntulinux/)

[`https://blog.docker.com/2016/03/docker-for-mac-windows-beta/`](https://blog.docker.com/2016/03/docker-for-mac-windows-beta/)

[`https://hub.docker.com/_/erlang/`](https://hub.docker.com/_/erlang/)

[`https://hub.docker.com/_/elixir/`](https://hub.docker.com/_/elixir/)

[`https://docs.docker.com/compose/overview/`](https://docs.docker.com/compose/overview/)