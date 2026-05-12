# 7. 开发环境搭建

这里所描述的开发环境是一种持续集成环境（见图 7-1）。其目标是编写代码，并在后台自动编译和运行测试。源代码可以位于开发机器上，或者，如果使用了容器，则可以位于容器的主机上，该主机也可能就是开发机器本身。此外，你可能还需要安装一个数据库来运行某些测试。

![A434453_1_En_7_Fig1_HTML.jpg](img/A434453_1_En_7_Fig1_HTML.jpg)

图 7-1.

持续集成

如果你在宿主机（使用容器）的一个文件夹中进行编码，则必须确保有可用的不同 Erlang/Elixir 版本及其组合，用于编译和测试。

本章概述了在 Erlang 和 Elixir 开发过程中使用的各种工具。安装好这些工具，或者使用一个预先配置好的容器之后，你的机器将准备好使用 Erlang 和 Elixir 进行严肃的开发工作。

你将使用示例项目 `erlangexamples` 和 `elixirexamples`，它们可在 [Github](https://github.com/kujua/erlang-elixir-imperative-bookcompanion) 上的 [`https://github.com/kujua/erlang-elixir-imperative-bookcompanion`](https://github.com/kujua/erlang-elixir-imperative-bookcompanion) 找到。



### 持续集成的基本工具

持续集成（CI）比运行 Erlang 或 Elixir 的 REPL 要复杂一些。简而言之，它意味着你希望编写代码，同时有一个进程监控代码文件夹和代码文件，并在任何内容发生变化时调用测试。这些测试可以是简单的单元测试，也可以是更复杂的集成测试。一个用于 Erlang 的 CI 服务器示例可以在 [`https://github.com/greenelephantlabs/kha`](https://github.com/greenelephantlabs/kha) 找到。遗憾的是，该项目已有一段时间未更新，但或许会有人接手并将其升级到最新版本的 Erlang、`Rebar` 以及其他依赖项。

关于 CI 中测试范围有很多讨论，例如这次针对 [持续集成范围](https://www.google.com/search?rls=en&q=ci+scope&ie=UTF-8&oe=UTF-8#q=scope+of+continuous+integration) 的谷歌搜索：[`www.google.com/search?rls=en&q=ci+scope&ie=UTF-8&oe=UTF-8#q=scope+of+continuous+integration`](http://www.google.com/search?rls=en&q=ci+scope&ie=UTF-8&oe=UTF-8#q=scope+of+continuous+integration)。讨论的主题包括

*   是否要始终运行所有测试？
*   是否使用模拟？
*   测试环境中是否包含数据库？
*   源代码应存放在哪里？
*   自动化程度应为多少？
*   团队成员的职责是什么？

我提及这些主题，但不对工具的必要性做出评判。例如，模拟库在测试中有其用武之地，但可能被过度使用，甚至只是为了使用而使用。每个开发团队必须根据管理或技术要求，自行决定是否使用模拟或其他工具。

![A434453_1_En_7_Figa_HTML.jpg](img/A434453_1_En_7_Figa_HTML.jpg) Erlang 和 Elixir 的工具

GitHub 上的以下两个列表提供了工具和库的概览：

[Awesome Elixir](https://github.com/h4cc/awesome-elixir) ¹

[Awesome Erlang](https://github.com/drobakowski/awesome-erlang) ²

这些列表是了解 Erlang/Elixir 社区动态的良好起点。不出所料，Elixir 的列表要大得多，并且经常更新。更多资源可以在附录 B 中找到。

#### Rebar3

`Rebar3` 是 Erlang 用于构建项目的工具，但其功能远不止于构建工具。它可以创建应用模板、运行测试、调用脚本等。之前的版本 `Rebar` 为 Erlang 开发者服务了多年，但一些人因其配置工作以及 `Rebar` 会基于 OTP 标准创建应用这一事实而敬而远之。

`Rebar3` 改变了一些东西，但尽可能保持与旧版本 `Rebar` 兼容。其中一个较大的变化是集成了包管理器 `Hex`，该管理器也用于 Elixir。这使得包含用 Elixir 创建的（二进制）包成为可能。`Rebar3` 的另一个特点是它现在只处理 OTP 应用，并且对项目的文件夹结构要求更为严格，这一事实可能会让一些开发者望而却步。

在本书中，你将仅对 Erlang 项目使用 `Rebar3`，因为最终这个版本将取代旧版本。稳定版 3.0 于 2016 年 2 月发布。在你的机器上安装 `Rebar3` 最简单的方法是克隆 [GitHub 仓库](https://github.com/erlang/rebar3) ³ 并为你的操作系统运行 `bootstrap` 脚本。当然，在此之前必须先安装好 Erlang。或者，从发布页面获取编译好的可执行文件，并将其复制到 PATH 环境变量可访问的文件夹中。你可能还需要设置可执行权限。后一种方法更适合更新，而脚本方法更适合首次安装。

![A434453_1_En_7_Figb_HTML.jpg](img/A434453_1_En_7_Figb_HTML.jpg) 安装 `Rebar3` 会将可执行文件链接到 `rebar3`，以避免与旧版本冲突。

如果你收到“命令未找到”或类似信息，那是因为你使用了 `rebar` 命令而不是 `rebar3`。

目录 `Erlang/erlangexamples` 中的项目 `erlangexamples` 是一个使用 `Rebar3` 构建的 OTP 应用。你可以在 GitHub 仓库中找到这个现成的项目，但让我们逐步了解这个项目的创建和配置过程，以更深入地学习这个工具。

使用 `Rebar3` 构建一个新应用并不困难。该命令将创建一个名为 `erlangexamples` 的目录，并在其下创建 OTP 应用的目录结构和基本文件。参见示例 7-1。

```
rebar3 new app erlangexamples
```

示例 7-1。

在新创建的目录 `erlangexamples` 中运行命令，如示例 7-2 所示，应用将被编译。

```
rebar3 compile
```

示例 7-2。

目前项目中的代码还不多，因为 `Rebar3` 的应用模板只创建了 OTP 应用的骨架。运行该命令，编译后的应用将被整理成适合部署的形式，包括一个用于从命令行运行应用的脚本。对新应用执行此操作，只会启动一个进程，除了 OTP 骨架回调函数外，没有任何可调用的函数，因为你还没有实现任何功能。你将在第四部分深入了解 OTP 代码。现在，请参见示例 7-3。

```
rebar3 release
```

示例 7-3。

在此示例中，你只是创建了一个 OTP 应用，但还有更多选项可以作为参数传递，以便使用 `Rebar3` 创建 Erlang 项目。如示例 7-4 所示，不带任何参数运行该命令将显示机器上所有可用的模板。

```
rebar3 new
```

示例 7-4。

`Rebar3` 的默认安装将打印出示例 7-5 中所示的列表。

```
app (内置): 完整的 OTP 应用结构。
Cmake (内置): 用于在 c_src 中构建 C/C++ 的独立 Makefile
escript (内置): 完整的 escript 化应用结构
lib (内置):  完整的 OTP 库应用（无进程）结构
plugin (内置):  Rebar3 插件项目结构
release (内置):  可执行程序的 OTP 发布结构
```

示例 7-5。

这些是默认的内置模板名称，以及它们所创建内容的简要说明。



### 自定义模板

你可以实现[自定义模板](https://www.rebar3.org/docs/using-templates)。这些模板可能很有用，例如，可以在创建的文件中提供更多样板代码，或确保项目特定的文件头。以下示例展示了如何实现一个自定义模板，用于在现有项目中创建 EUnit 文件。

所有自定义模板都存放在 `~/.config/rebar3/templates` 文件夹中。在 Windows 系统上，`~` 指的是 Rebar3 的安装目录。当你运行 `new` 命令时，系统会自动读取这个 `templates` 文件夹，所有可用的自定义模板会与内置模板一起显示出来。以 `erlangexamples` 为例，输出结果如示例 7-6 所示。

```
app (built-in): Complete OTP Application structure.
cmake (built-in): Standalone Makefile for building C/C++ in c_src
cowboyapp (custom): Cowboy OTP-based application.
escript (built-in): Complete escriptized application structure
kujua_ctsuite (custom): Common Test Suite
kujua_eunit (custom): EUnit Test Suite
kujua_gsrv (custom): OTP gen_server
lib (built-in): Complete OTP Library application (no processes) structure
plugin (built-in): Rebar3 plugin project structure
release (built-in): OTP Release structure for executable programs
```

这里有三个以 `kujua` 为前缀的自定义模板，其中一个将在下文描述，还有一个是为 Web 服务器 `Cowboy` 准备的自定义模板，你将在第四部分用到它。

一个模板需要两个文件才能正常运行：一个后缀为 `.template` 的文件，以及一个默认后缀为 `.erl` 的 Erlang 代码文件。你的示例 `kujua_eunit.template` 如示例 7-7 所示。

```
1   {description, "EUnit Test Suite"}.
2   {variables, [
3     {name, "eunittestsuite"}
4   ]}.
5   {dir, "tests"}.
6   {template, "kujua_eunit.erl", "tests/{{name}}_tests.erl"}.
```

与 Erlang 常见的情况一样，配置条目只是元组：

*   `description` 在你运行 `rebar3 new` 获取所有模板列表时显示。
*   `variables` 以 `{key, “default value”}` 的形式定义变量，这些变量将在文件生成过程中替换 Erlang 文件中的占位符（稍后将展示）。
*   `dir` 用于创建文件夹（如果该文件夹不存在），但请注意，这并非创建的文件会自动复制到的位置。
*   `template` 是配置的核心部分。它告诉生成器使用哪个代码文件、将新文件放在哪里以及使用什么名称。`{{name}}` 表达式是 [Mustache](http://mustache.github.io/)，一种广泛使用的模板语言。

Erlang 文件 `kujua_eunit.erl` 定义了应生成的输出内容，并指定了 Mustache 占位符与实际值的绑定关系，见示例 7-8。

```
1   %%%   @author     {{author_name}} 
2   %%%   @copyright  {{copyright_year}} {{author_name}}
3   %%%   @doc
4   %%%
5   %%%   @end

7   -module({{name}}_tests).
8   -author('{{author_name}} ').

10   -define(NOTEST, true).
11   -define(NOASSERT, true).
12   -include_lib("eunit/include/eunit.hrl").

14   -define(MODNAME,  {{name}}).

16   %%% test generator
17   {{name}}_test_() ->
18     [].
```

在此示例中，你会看到像 `author_email` 这样的占位符，你在模板的变量列表中并未定义它们。这些值取自一个名为 `global` 的文件（无扩展名），该文件用于定义那些在多个模板中都会用到的键值对变量，见示例 7-9。

```
1   {variables, [
2     {copyright_year, "2016"},
3     {author_name, "Wolfgang Loder"},
4     {author_email, "kujuasiokubahatisha@gmail.com"}
5   ]}.
```

`global` 文件中的 `variables` 列表将会与你想要创建的特定模板的变量合并，然后绑定生效。`global` 文件位于上述的 `templates` 文件夹中。

运行示例 7-10 中的语句会在你执行命令的项目的 `tests` 文件夹中创建 `eunittemplate_tests.erl` 文件。

```
rebar3 new kujua_eunit eunittemplate
```

如果 `test` 文件夹不存在，它将在模板处理过程中被创建，见示例 7-11。

```
1   %%%  @author     Wolfgang  Loder   
2   %%%  @copyright  2016  Wolfgang  Loder
3   %%%  @doc
4   %%%
5   %%%   @end

7   -module(eunittemplate_tests).
8   -author('Wolfgang Loder ').

10   -define(NOTEST, true).
11   -define(NOASSERT, true).
12   -include_lib("eunit/include/eunit.hrl").

14   -define(MODNAME, eunittemplate).

16   %%%  test generator
17   eunittemplate_test_() ->
18     [].
```

自定义模板非常实用，而且你会看到 Elixir 工具 Mix 也有类似的机制来创建自定义模板。



### 配置与 Shell

当 `Rebar3` 处理命令时，它依靠配置文件中的信息来了解该做什么或是否需要修改默认值。`erlangexamples` 中的 `rebar.config` 文件如示例 7-12 所示。

```
1   {erl_opts, [debug_info]}.
2   {deps, []}.

4   {relx, [{release, { erlangexamples, "0.1.0" },
5            [erlangexamples,
6             sasl]},
7           {sys_config, "./config/sys.config"},
8           {vm_args, "./config/vm.args"},
9           {dev_mode, true},
10           {include_erts, false},
11           {extended_start_script, true}]
12   }.

14   {profiles, [{prod,  [{relx, [{dev_mode, false},
15                                {include_erts, true}]}]
16               }]
17   }.
示例 7-12.
```

此文件中的大多数命令都与发布有关。前两行声明了选项（此处希望二进制文件中包含调试信息）和依赖项。你将在后续章节中了解如何使用依赖项，还会用到配置文件第 7 行和第 8 行中链接的 `sys.config` 和 `vm.args` 文件，它们位于 `config` 目录中。

配置文件的语法是 Erlang 代码，由键值对和列表组成。当你使用 `rebar3 compile` 编译示例应用程序时，输出如示例 7-13 所示。

```
===>  Verifying dependencies...
===>  Compiling   erlangexamples
示例 7-13.
```

“验证依赖项”指的是 `rebar.config` 中的 `deps` 声明；在你的示例中，这是一个空列表。

生成的 `.beam` 文件位于 `_build` 文件夹中。这个文件夹的结构“并不直观”。暂且不深入细节，`erlangexamples` 项目中的 beam 文件可以从 `Erlang/erlangexamples/_build/default/lib/erlangexamples/ebin` 目录在 Erlang shell 中启动，但还有更好的方法。

`Rebar3` 是用于 OTP 应用程序的工具，这些应用程序手动配置和运行都很困难。因此，`Rebar3` 提供了构建发布版本的功能。命令 `rebar3 release` 会使用另一个名为 `relx` 的工具，并在 `_build` 目录中添加一个名为 `rel` 的文件夹，其中包含用于运行应用程序的脚本等文件。示例 7-14 展示了输出。

```
===> Verifying dependencies...
===>  Compiling  erlangexamples
===> Starting relx build process ...
===> Resolving OTP Applications from directories:
/Users/Wolfgang/Projects/bookcompanion-ee/Erlang/erlangexamples/_build/default/lib
/Users/Wolfgang/Projects/bookcompanion-ee/Erlang/erlangexamples/apps
/usr/local/Cellar/erlang/18.1/lib/erlang/lib
/Users/Wolfgang/Projects/proper
/Users/Wolfgang/Projects/bookcompanion-ee/Erlang/erlangexamples/_build/default/rel
===>   Resolved erlangexamples-0.1.0
===>  Dev mode enabled, release will be symlinked
===>  release successfully created!
示例 7-14.
```

同样，你也可以手动运行脚本，但这很可能以错误消息告终。`Rebar3` 通过示例 7-15 所示的命令帮助我们，而无需依赖发布版本。

```
rebar3 shell
示例 7-15.
```

此命令会打开一个 shell，启动你的应用程序并加载所有必要的依赖项，同时设置环境变量。你会看到自动加载的一个依赖项是 `sasl`，即系统应用程序支持库（System Application Support Library）。对于生产部署，你将按照下一章所述使用脚本。

该 shell 还包含一个 `Rebar3` 代理，因此可以在 shell 中运行示例 7-16 中的命令。

```
r3:do(help).
示例 7-16.
```

此命令会显示 `Rebar3` 的帮助页面。更有用的命令包括 `compile`、`clean` 或 `tree`。你也可以通过这种方式运行测试，例如 EUnit 测试，如示例 7-17 所示。

```
r3:do(eunit).
示例 7-17.
```

示例 7-18 显示了帮助输出的 3.1.1 版本中的命令列表。

```
1   Several tasks are available:

3   as                      Higher order provider for running multiple tasks in a sequence
4    as a certain profiles.
5   clean                   Remove compiled beam files from apps.
6   compile                 Compile apps .app.src and .erl files.
7   cover                   Perform coverage analysis.
8   ct                      Run Common Tests.
9   deps                    List dependencies
10   dialyzer                Run the Dialyzer analyzer on the project.
11   do                      Higher order provider for running multiple tasks in a sequence.
12   edoc                    Generate documentation using edoc.
13   escriptize              Generate escript archive.
14   eunit                   Run EUnit Tests.
15   help                    Display a list of tasks or help for a given task or subtask.
16   new                     Create new project from templates.
17   path                    Print paths to build dirs in current profile.
18   pkgs                    List available packages.
19   release                 Build release of project.
20   relup                   Create relup of releases.
21   report                  Provide a crash report to be sent to the rebar3 issues page.
22   shell                   Run shell with project apps and deps in path.
23   tar                     Tar archive of release built of project.
24   tree                    Print dependency tree.
25   unlock                  Unlock dependencies.
26   update                  Update package index.
27   upgrade                 Upgrade dependencies.
28   version                 Print version for rebar and current Erlang.
29   xref                    Run cross reference analysis.
示例 7-18.
```

这个列表中最常用的命令无疑是 `compile` 和 `shell`。如果你已将书籍配套的 GitHub 仓库克隆到本地，只需进入 `Erlang/erlangexamples` 目录并运行 `rebar3 shell`。此命令将编译源码并启动 shell。然后运行示例 7-19 中的语句。

```
mapsexample:pizza_toppings_map().
示例 7-19.
```

你将获得示例 7-20 所示的返回值。

```
1> mapsexample:pizza_toppings_map().
#{{ham,slices} => 6,
{mozzarella,slices}  =>  8,
{mushroom,spoon} => 2,
{onion,spoon} => 2,
{onionring,spoon} => 2,
{sausage,piece} => 1,
{spinach,spoon} => 2,
{tomatosauce,spoon} =>  3}
示例 7-20.
```

`erlangexamples` 应用程序中每个模块的函数都可以在 shell 中运行。

`Rebar3` 比你刚刚探索的几个命令要高级得多。在本章及本书的其余部分，你将使用它并了解其许多功能。现在，我建议你快速浏览一下 [Rebar3 文档](http://www.rebar3.org/docs)。⁶

### Mix

`Mix` 是用于创建和管理 Elixir 项目的默认工具，类似于 Erlang 中的 `Rebar3` 或 Node.js 中的 `npm`。



### 命令

每个 Elixir 开发者遇到的第一个命令将是 `mix new`。示例 7-21 中的这行代码创建了一个简单项目。

```
mix new testproject
示例 7-21.
```

示例 7-22 中的输出展示了所创建的内容，并给出了一些如何开始的提示。

```
* creating README.md
* creating .gitignore
* creating mix.exs
* creating config
* creating config/config.exs
* creating lib
* creating lib/testproject.ex
* creating test
* creating test/test_helper.exs
* creating test/testproject_test.exs
Your Mix project was created successfully.
You can use "mix" to compile it, test it, and more:
cd testproject
mix test
Run "mix help" for more commands.
示例 7-22.
```

`Mix` 会在其运行的文件夹中创建一个以项目名称命名的子文件夹。或者，也可以提供一个路径。

在示例 7-23 中运行该命令会显示 `new` 命令的帮助页面，其中包含所有相关选项。

```
mix help new
示例 7-23.
```

注意不要像我几次那样写成 `mix new help`；这样会在当前文件夹的子文件夹中创建一个名为 `help` 的项目。下面的帮助页面输出（示例 7-24）已经过格式化；原始输出带有颜色，并且段落之间还有更多行。

```
Creates a new Elixir project. It expects the path of the project as argument.
mix new PATH [--sup] [--module MODULE] [--app APP] [--umbrella]
A project at the given PATH will be created. The application name and module
name will be retrieved from the path, unless --module or --app is given.
A --sup option can be given to generate an OTP application skeleton including a supervision tree. Normally an app is generated without a supervisor and without the app callback.
An --umbrella option can be given to generate an umbrella project.
An --app option can be given in order to name the OTP application for the
project.
A --module option can be given in order to name the modules in the generated
code skeleton.
Examples
mix new hello_world
Is equivalent to:
mix new hello_world --module HelloWorld
To generate an app with supervisor and application callback:
mix new hello_world --sup
Location: /usr/local/Cellar/elixir/1.2.5/lib/mix/ebinß
示例 7-24.
```

重要的选项包括：

*   `--sup` 用于创建带有监控器的 OTP 应用
*   `--umbrella` 用于创建一个包含 `app` 文件夹的项目，以便在其中创建应用

你将在后面的章节中看到这两个选项的使用。不必对这些选项过于兴奋；它们只生成骨架，仅此而已。

`mix new` 的一个有用之处在于，它可以在已有文件的现有文件夹中调用。也许你开始编写了一些代码，后来决定添加对包的工具支持，或者你希望在一个合适的项目中使用这些代码。在你的代码所在的文件夹中运行 `mix new .`（注意点号），它会创建一个项目结构，其中包含测试文件和配置文件等。如果该文件夹中已有 `mix.exs` 文件，`new` 任务会询问你是否要覆盖它。运行该命令后，你仍需手动将代码复制到 `lib` 文件夹中，但这总比手动完成其他所有事情要好。

`Mix` 使用配置文件 `mix.exs` 来定义关于一个项目的所有内容。你之前创建的 `testproject` 项目包含了示例 7-25 中的文件（所有注释都已删除）。

```
1   defmodule Testproject.Mixfile do
2     use Mix.Project

4     def project do
5       [app: :testproject,
6        version: "0.0.1",
7        elixir: "∼> 1.2",
8        build_embedded: Mix.env == :prod,
9        start_permanent: Mix.env == :prod,
10        deps: deps]
11     end

13     def application do
14       [applications: [:logger]]
15     end

17     defp deps do
18       []
19     end
20   end
示例 7-25.
```

这个文件是一个普通的 Elixir 脚本文件，它定义了一个使用 `Mix.Project` 的模块，该模块定义了用于支持任务在项目中工作的函数。`project` 函数是必需的，并且必须定义才能让一个项目正常工作。

`mix.exs` 文件比所展示的基本示例有用得多。例如，可以定义能从项目任何位置调用的函数。我们可能会对全局函数和全局值皱眉头，但有时它们又是必需的。`dar_imagelib` 项目就定义了这样一个函数；见示例 7-26。

```
1   defmodule DarImagelib.Mixfile do
2     use Mix.Project

4     def project do
5       [
6         app:  :dar_imagelib,
7         version: "0.0.1",
8         elixir: "∼> 1.1",
9         build_embedded: Mix.env == :prod,
10         start_permanent: Mix.env == :prod,
11         deps: deps,
12         dialyzer:
13         [
14            plt_apps:   ["erts","kernel","stdlib","crypto","public_key","mnesia"],
15            flags:   ["-Wunmatched_returns","-Werror_handling",
16                      "-Wrace_conditions",   "-Wno_opaque"],
17            paths:   ["."]
18         ]
19       ]
20     end

22     def application do
23       [mod: {DarImagelib.App, []},
24       applications: [:logger,:mogrify]]
25     end

27     defp deps do
28       [
29         {:mogrify,path: "∼/Projects/mogrify"},
30         {:dar_model,path: "∼/Projects/creative-common-dar/Erlang/Libs/dar_model"},
31         {:ex_doc, "∼> 0.11", only: :dev},
32         {:dialyxir, "∼> 0.3", only: [:dev]}
33       ]
34     end

36     def getconstant(c) do
37       globdefs =  %{
38         respath:
39           "∼/Projects/creative-common-dar/Elixir/Libs/dar_imagelib/test/res/"
40       }
41       case c do
42         :respath -> globdefs.respath
43        _  ->  ""
44       end
45     end

47   end
示例 7-26.
```

函数 `getconstant` 提供了一种获取资源全局路径的方法。它可以像示例 7-27 那样在代码中调用。

```
DarImagelib.Mixfile.getconstant(:respath)
示例 7-27.
```

这个示例展示了 `mix` 配置文件的更多特性。在 `deps` 函数中（它返回一个简单的元组列表），你可以看到路径依赖；见示例 7-28。

```
1   {:mogrify, path: "∼/Projects/mogrify"},
2   {:dar_model, path: "∼/Projects/creative-common-dar/Erlang/Libs/dar_model"}
示例 7-28.
```

`Mogrify` 是一个开源的 Elixir 库（我稍后会更深入地讨论它），我当时为了给我的项目添加新特性而对其进行了分叉。另一个依赖是 `dar_model`，这是一个 Erlang 项目。当你使用 `Mix` 编译项目时，所有依赖的本地 Erlang 项目也会被编译。

函数 `project` 在第 12 到 18 行还包含了 `Dialyzer` 的配置。稍后你将了解更多关于 `Dialyzer` 的内容。

命令 `mix help` 显示示例 7-29 中的列表（Elixir 版本 1.3.2，并且已安装 Web 框架 Phoenix 作为归档）。



### Mix 命令参考

```
Mix                            # 运行默认任务（当前为："mix run"）
mix app.start                  # 启动所有已注册的应用
mix app.tree                   # 打印应用树
mix archive                    # 列出已安装的归档文件
mix archive.build              # 将当前项目归档为 .ez 文件
mix archive.install            # 在本地安装一个归档文件
mix archive.uninstall          # 卸载归档文件
mix clean                      # 删除生成的应用文件
mix cmd                        # 执行给定命令
mix compile                    # 编译源文件
mix deps                       # 列出依赖及其状态
mix deps.clean                 # 删除给定依赖项的文件
mix deps.compile               # 编译依赖项
mix deps.get                   # 获取所有过期的依赖项
mix deps.tree                  # 打印依赖树
mix deps.unlock                # 解锁给定的依赖项
mix deps.update                # 更新给定的依赖项
mix do                         # 执行由逗号分隔的任务
mix escript                    # 列出已安装的 escript
mix escript.build              # 为项目构建一个 escript
mix escript.install            # 在本地安装一个 escript
mix escript.uninstall          # 卸载 escript
mix help                       # 打印任务的帮助信息
mix hex                        # 打印 Hex 帮助信息
mix hex.build                  # 在本地构建一个新的包版本
mix hex.config                 # 读取或更新 Hex 配置
mix hex.docs                   # 发布包的文档
mix hex.info                   # 打印 Hex 信息
mix hex.key                    # Hex API 密钥任务
mix hex.outdated               # 显示当前项目过期的 Hex 依赖
mix hex.owner                  # Hex 包所有权任务
mix hex.public_keys            # 管理 Hex 公钥
mix hex.publish                # 发布一个新的包版本
mix hex.registry               # Hex 注册表任务
mix hex.search                 # 搜索包名称
mix hex.user                   # Hex 用户任务
mix loadconfig                 # 加载并持久化给定配置
mix local                      # 列出本地任务
mix local.hex                  # 在本地安装 Hex
mix local.phoenix              # 在本地更新 Phoenix
mix local.public_keys          # 管理公钥
mix local.rebar                # 在本地安装 Rebar
mix new                        # 创建一个新的 Elixir 项目
mix phoenix.new                # 创建一个新的 Phoenix v1.2.0 应用
mix profile.fprof              # 使用 fprof 对给定文件或表达式进行性能分析
mix run                        # 运行给定文件或表达式
mix test                       # 运行项目的测试
mix xref                       # 执行交叉引用检查
iex -S mix                     # 启动 IEx 并运行默认任务
示例 7-29.
```

#### 最重要的命令

*   `mix deps.get`: 它扫描 `mix.exs` 中 `deps` 函数的输出，并将外部依赖项下载到本地机器。这些依赖项会被缓存和重用，因此不会在每次项目需要依赖时都重新下载。Hex 包管理器用于此任务，并且有许多选项可以根据项目需求定制依赖项管理。例如，可以始终覆盖依赖项或使其成为项目本地依赖项。你可以从 `Hex`（默认）、`git`（包括 `github`）或本地（`path`）指定依赖项。
*   `mix compile`: 项目会被编译。如果此任务找不到依赖项，它将显示一条消息，提示先运行 `deps.get` 任务。如果此命令默认自动执行将会很方便。
*   `mix test`: 项目的所有 ExUnit 测试都将运行。目前，没有默认任务来运行 Common Test 套件。
*   `iex -S mix`: 这相当于 `rebar3 shell`。它在 Elixir REPL 中启动项目，并加载配置中定义的所有模块。选项 `-S` 表示运行一个脚本，在此例中是 `mix.exs`。在了解调试和监控时，你将听到更多关于 `iex` 的信息。
*   `mix archive`: 显示所有已注册的归档文件，最值得注意的是 Phoenix 是通过归档文件（后缀 `.ez`）安装的。归档文件本质上是包含应用程序和 beam 文件的 zip 文件。
*   `mix deps`: 列出项目的所有依赖项，包括版本信息，以及它是 `mix`（Elixir）还是 `rebar3`（Erlang）包。它还指示某个包是否是用旧版 Elixir 编译的，例如在更新之后（参见示例 7-30）。
*   `mix deps.tree`: 显示依赖树的图形化表示以及版本信息；参见示例 7-31。

```
* calendar (Hex package) (mix)
locked at 0.16.0 (calendar) cf2dec9f
the dependency was built with an out-of-date Elixir version, run "mix deps.com\ pile"
示例 7-30.
```

*   `mix app.tree`: 显示应用程序树的图形化表示，如示例 7-32 所示。

```
1   elixirexamples
2   ├── poison ∼> 2.0 (Hex  package)
3   ├── dialyxir ∼> 0.3 (Hex package)
4   ├── timex ∼> 2.1.5 (Hex package)
5   │    ├── gettext ∼> 0.10 (Hex package)
6   │    ├── combine ∼> 0.7 (Hex package)
7   │    └── tzdata ∼> 0.1.8 or ∼> 0.5 (Hex package)
8   │         └── hackney  ∼> 1.0 (Hex package)
9   │              ├── ssl_verify_fun 1.1.0 (Hex package)
10   │              ├── mimerl  1.0.2 (Hex package)
11   │              ├── metrics 1.0.1 (Hex package)
12   │              ├── idna  1.2.0 (Hex package)
13   │              └── certifi 0.4.0 (Hex package)
14   └── calendar ∼> 0.16.0 (Hex package)
15        └── tzdata ∼> 0.5.8 or ∼> 0.1.201603 (Hex package)
示例 7-31.
```

```
1   ==> dar_workflow
2   dar_workflow
3   ├── elixir
4   ├── logger
5   │   └── elixir
6   └── gen_state_machine
7       ├── elixir
8       └── logger
示例 7-32.
```

`mix deps.tree` 和 `mix app.tree` 都可以创建一个 . [dot](https://en.wikipedia.org/wiki/DOT_(graph_description_language)) ⁷ 文件，该文件可以借助命令行工具 [dot](http://www.graphviz.org/) ⁸ 转换为其他格式，如示例 7-33 所示。

```
1   mix app.tree --format dot
2   dot -Tpng app_tree.dot -o app_tree.png
示例 7-33.
```

图 7-2 显示了 `dar_workflow` 的应用程序树输出。

![A434453_1_En_7_Fig2_HTML.jpg](img/A434453_1_En_7_Fig2_HTML.jpg)

图 7-2.

应用程序树输出



#### 自定义任务

使用 Rebar3，你可以定义新模板；使用 Mix，你可以做类似甚至更多的事情。我使用以下自定义任务向现有的 Elixir 文件中插入头部（示例 7-34）。这个代码清单很长，但可以轻松用于你自己的自定义任务。

```
1   defmodule Mix.Tasks.Kujua.AddHeader do
2     use Mix.Task

4     @shortdoc "生成文件头部"
5     @moduledoc """
6     生成文件头部。

8       用法：*mix kujua.add_header path/to/file.ex*

10     此命令将向 *file.ex* 写入一个空头部。

12     如果头部已存在，它将被覆盖。
13     只有通过此任务生成的头部才能被删除！

15     ##  选项

17     以下选项填充 @moduledoc 中的字段：
18     * `--description Description` (默认值："")
19     * `--author Author` (默认值："")
20     * `--authoremail Email` (默认值："")

22     以下选项填充 @doc 中的字段：
23     * `--documentation` (默认值："")

25     以下选项不要求确认：
26     * `-- silent true` (默认值：false)
27     """

29   def  run(args)  do
30      {options, filename, _} = OptionParser.parse  args
31      fname = List.first filename
32      if fname == nil, do: display_usage
33      if !File.exists?(fname), do: exit_gracefully
34      text = header_text options
35      silent = String.to_atom(Keyword.get options,:silent, "false")

37      Mix.shell.info """
38        以下头部将被添加到 #{fname}：
39        "#{text}"
40        """
41      case overwrite? fname, silent do
42        true -> write_header fname,text
43        false -> Mix.shell.info "未做任何更改"
44      end
45    end

47     defp header_text(options) do
48       """
49       @moduledoc \"\"\"
50       作者：#{Keyword.get  options,:author,""}
51       邮箱：#{Keyword.get  options,:authoremail,""}
52       日期：#{Keyword.get options,:date,""}
53       #{Keyword.get options,:description,""}
54      \"\"\"
55      @doc \"\"\"
56      #{Keyword.get options,:documentation,""}
57      \"\"\"
58     """
59    end

61     defp write_header(filename, text) do
62       {:ok, file} = File.read filename
63       # if String.contains?(file,"@moduledoc, @doc"), do: l = get_header_endline
64       file
65       # File.write filename, text  file
66       # Mix.shell.info inspect delete_any_header(file)
67       File.write filename, text  delete_existing_header(file, String.contains?
68       (file,"@moduledoc"))
69     end

71     defp exit_gracefully() do
72       Mix.shell.info "文件不存在。未做任何更改。"
73       exit(:shutdown)
74     end

76     defp display_usage() do
77       Mix.shell.info """
78       用法：mix kujua.add_header path/to/file.ex
79       """
80       exit(:shutdown)
81     end

83     defp overwrite?(filename, false) do
84       Mix.Utils.can_write?(filename)
85     end
86     defp overwrite?(_filename, true) do
87       true
88     end

90     def delete_existing_header(file, true) do
91       split  =   String.split(file,"\"\"\"")
92       Enum.at(split,4)
93     end
94     def delete_existing_header(file, false) do
95       file
96     end
97    end
示例 7-34。
```

只需将定义自定义任务的文件复制到 `lib` 文件夹或其任何子文件夹中，即可将其包含到项目中。目前，我还没有发现一个全局文件夹可以让自定义任务在 Mix 管理的任何项目中可用，但可以在一个应用程序中创建所有自定义任务，然后将此应用程序包含到项目中，或将其作为包导入。

自定义任务的唯一要求是包含 `use Mix.Task` 并提供一个 `run` 函数。该函数从控制台接收参数，然后可以相应地处理其任务。当你运行 `mix help` 并且已在项目中包含自定义任务时，它将会出现在列表中。你的示例任务将如示例 7-35 所示。

```
mix kujua.add_header  # 生成文件头部
示例 7-35。
```

描述信息来自 `@shortdoc` 指令（第 4 行）。`@moduledoc` 指令（第 5 行及以后）定义了运行 `mix help kujua.add_header` 命令时显示的内容。所有内置任务都有一个帮助页面，类似于 Unix/Linux/Mac OS 中的 `man` 页面，因此为自己的任务编写一个帮助页面也是良好的实践。

### Rebar 3 和 Mix

语言及其使用依赖于可用的工具。Erlang 有 Rebar3，Elixir 有 Mix 和包管理器 Hex。目前，可以从 Rebar3 使用 Hex，并从 Mix 编译 Erlang 项目。我希望这些工具最终能合并为一个工具，无缝地混合 Erlang 和 Elixir 项目。

### Erlang 的 Common Test 和 EUnit

Common Test 和 EUnit 默认随 Erlang 运行时一起安装。这两个工具的区别在于测试的范围。虽然两者都可以进行所有测试，但 EUnit 更适合测试单元或模块。Common Test 更常用于系统测试，例如测试 OTP 应用程序。

![A434453_1_En_7_Figc_HTML.jpg](img/A434453_1_En_7_Figc_HTML.jpg)测试类型

测试的分类非常庞大，不同的定义可能会交叉重叠。我所参与的任何项目，如果进行测试的话，都有自己关于测试的定义，但这是另一个问题了。

在不深入讨论不同类型的情况下，一种方法是根据测试对被测代码的了解程度来划分测试。单元测试被认为是非常低层次的，而集成测试则是较高层次的。另一种描述是白盒测试（了解代码内部结构）和黑盒测试（不了解代码内部结构）。

根据这些定义，EUnit 处于较低的测试层次，而 Common Test 处于较高的测试层次。使用 EUnit 测试模块的公开接口属于黑盒测试，因此，和通常情况一样，这种区分在仔细审视后便站不住脚了。

Rebar3 可以使用示例 7-36 中所示的命令运行 Common Test 测试。

```
rebar3 ct
示例 7-36。
```

EUnit 测试可以使用示例 7-37 中的命令运行。

```
rebar3 eunit
示例 7-37。
```

即使没有测试存在，这些命令也会运行。那么这些工具如何知道要运行哪些测试呢？最简单的方法是创建一个名为 `test` 的文件夹。在 `erlangexamples` 中，它是 `Erlang/er- langexamples/apps/erlangexamples/test` 文件夹。Rebar3 中的测试运行器遵循约定，但如果需要，这些约定可以被覆盖。

这两个 Rebar3 测试运行器命令都有选项，可以指定运行测试或测试套件的多个方面。例如，选项 `–app appname` 仅对指定的应用程序运行测试。更多信息可以在 [Rebar3 网站](https://www.rebar3.org/docs/commands)⁹ 上找到。



#### EUnit

熟悉 Java、C# 等语言的开发者会认出 xUnit 框架家族的名称，其中 "x" 可以是 "J"、"N" 甚至 "S"，源自 1998 年开创该模式的原始 [Smalltalk](http://sunit.sourceforge.net/) [单元测试框架](http://sunit.sourceforge.net/)¹⁰。在 `EUnit` 中，"E" 显然代表 "Erlang"。

我假设所有读者都知道单元的定义。类似于项目的文件夹结构，单元或更广义的被测系统（SUT）的定义有时会引发激烈争论。在本章中，我将函数和模块定义为 `EUnit` 的单元。库、应用程序或分布式进程不在此定义范围内。此外，一个测试应仅检查一个函数或模块函数。

命令 `rebar3 eunit` 将编译并运行 `test` 目录中的所有测试。你可以从 `erlangexamples` 项目的 `test` 文件夹中获取一个非常简单的测试文件示例，如示例 7-38 所示。

```
1   -module(patternmatching_tests).
2   -include_lib("eunit/include/eunit.hrl").

4   always_return_42_test()   ->
5     ?assertEqual(42,   patternmatching:always_return_42()).

7   return_42_if_when_true_test() ->
8     ?assertEqual(42, patternmatching:return_42_if_when_true(true)).

10   return_42_if_when_true_fails_test()   ->
11     ?assertEqual(0, patternmatching:return_42_if_when_true(false)).
示例 7-38.
```

如果模块中包含示例 7-39 中的这行代码，所有名称以 `_test` 结尾的函数都会被 `EUnit` 执行。

```
-include_lib("eunit/include/eunit.hrl").
示例 7-39.
```

该声明会自动创建一个名为 `test()` 的导出函数，用于运行所有测试。当执行 `eunit` 命令时，`Rebar3` 会调用此函数，但也可以在加载所有依赖后直接从命令行运行测试，如示例 7-40 所示。

```
patternmatching_tests:test().
示例 7-40.
```

在你的 `erlangexamples` 项目中，可以在 `Rebar3` shell 中使用示例 7-41 中的命令实现此操作。

```
1   1> c("apps/erlangexamples/test/patternmatching_tests.erl").
2   {ok,patternmatching_tests}
3   2> patternmatching_tests:tests().
4     All 3 tests passed.
5   ok
示例 7-41.
```

这种方法仅说明可以直接从 shell 运行测试。为此，你必须先编译测试文件，然后运行 `test()` 函数。通常你不会这样做，因为它会在代码文件夹中生成一个 beam 文件，而你更希望调用 `Rebar3` 来运行测试。

当你查看示例中的测试代码时，你会发现可以通过向模块添加 include 声明来混合模块函数和测试函数。与其他开发环境一样，这并不是一个好主意。分离的缺点是私有函数无法被测试；另一方面，这意味着只测试公共接口，因为消费者只能看到模块。

![](img/A434453_1_En_7_Figd_HTML.jpg)测试私有函数？

有时可能有必要测试私有函数。这是任何开发范式（无论是函数式还是命令式）中都会遇到的问题。

我们先搁置这种需求是否由设计缺陷引起的问题，来看看如何实现。

具有反射功能的语言（如 Java、ECMAScript、C#、PHP、Ruby 等）可以使用反射来调用私有方法或通过辅助工具访问私有字段。.Net 或 Java 领域的测试框架可以使用字节码插装技术在运行时注入辅助工具。

Erlang 虚拟机无法从模块外部调用其内部声明的私有函数。一种变通方法是使用 `-ifdef(TEST).` 和 `-endif.`，并在该代码块中放入一个测试函数，该函数将在测试期间被 `EUnit` 调用。另一种更容易出错的方法是在开发期间导出该函数，并在生产环境中将其设为私有（即不导出）。

`Rebar3` 定义了多个用于表达断言的宏。在示例中，使用了 `?assertEqual`。其他断言宏包括 `assertNotEqual`、`assertNot`、`assertMatch`、`assertNotMatch`，以及用于捕获函数抛出的异常的[其他一些宏](http://erlang.org/doc/apps/eunit/chapter.html#Assert_macros)¹¹。

`EUnit` 还定义了一些宏，用于启用或禁用测试或断言，以及在不应编译测试代码时将代码放入条件语句中以避免错误。同样，避免此类变通方法的最佳做法是将测试模块与生产代码模块分离。

大多数情况下，您需要运行多个测试用例，并为这些测试定义状态和运行环境。`EUnit` 通过允许创建 fixture（夹具）和测试生成器来帮助您实现这一点；请参阅示例 7-42。

```
1   -module (fixture_tests).
2   -include_lib("eunit/include/eunit.hrl").

4   fixture1_test_()  ->
5        { setup,
6          fun setup/0,
7          fun cleanup/1,
8          ?_test(
9             begin
10               I =  42,
11               ?assertEqual(42,I)
12             end
13           )
14         }.

16   fixture2_test_()  ->
17        { setup,
18          fun setup/0,
19          fun cleanup/1,
20          [
21            {"assert true",
22            fun() ->
23                ?assert(false)
24            end},
25            {"assert 42",
26            fun() ->
27                I =  42,
28                ?assertEqual(42,I)
29            end}
30          ]
31       }.

33   setup() ->
34       {ok}.

36   cleanup(_Pid)  ->
37       {ok}.
示例 7-42.
```

函数 `fixture1_test_` 和 `fixture2_test_` 定义了每个包含两个测试的 fixture。这些测试没有太多实际功能，仅作为展示结构的示例。这两个函数以 `test_`（注意末尾的下划线）结尾，表明它们定义了一个测试生成器。这仅仅意味着测试被定义了，但不会在源代码中遇到它们时立即执行。实际上，函数被返回以供稍后执行。fixture 函数的作用不仅仅是定义测试；在本例中，它们定义了 setup 和 teardown 函数以及一个测试列表。原子 `setup` 告诉 `EUnit` 为 fixture 运行一次 `setup` 和 `cleanup`。如果你使用原子 `foreach`，它将为每个测试运行一次 setup 和 cleanup。

测试可以使用宏 `?_test`（fixture1）定义，也可以使用内联格式（fixture2）的元组定义：

*   宏将测试包装在一个匿名函数 `fun` 中，并添加了行号等更多信息。代码块位于 `begin` 和 `end` 关键字之间。
*   内联版本中元组的第一个元素是描述信息，将在测试执行期间显示。第二个元素是一个匿名函数。

如果测试可以在一行内作为断言表达，`?_test` 宏语法可以简化为一行，如示例 7-43 所示。

```
?_assertEqual(42,patternmatching:always_return_42())
示例 7-43.
```

`assertEqual` 前的下划线让 `EUnit` 使用 `_test` 宏包装该断言。运行测试 fixture 后，你将获得示例 7-44 所示的输出。



```
$ rebar3 eunit
===> 正在验证依赖项...
===> 正在执行 EUnit 测试...
.F.
失败:
1) fixture_tests:fixture2_test_/0: 断言 true
失败/错误: ?assert(false)
预期结果: true
实际结果: false
%% fixture_tests.erl:36: 位于 'fixture_tests:-fixture2_test_/0-fun-2-/0' 内
输出:
输出:
最慢的 3 个测试 (0.000 秒, 占总时间的 0.0%):
fixture_tests:fixture1_test_/0:21
0.000 秒
fixture_tests:fixture2_test_/0: 断言 42
0.000 秒
fixture_tests:fixture2_test_/0: 断言 true
0.000 秒
完成于 0.021 秒
3 个测试, 1 个失败
===> 运行测试时出错
示例 7-44。
```

一个测试失败，两个测试按预期成功。

EUnit 还有更多功能，比如惰性生成器或嵌套测试。相关信息可在[用户指南](http://erlang.org/doc/apps/eunit/chapter.html)中找到。¹²

#### Common Test

Common Test 框架主要用于集成测试和系统测试。它对项目和测试文件的结构有比 EUnit 更高的要求，并以测试套件的形式组织测试。命令 `rebar3 ct` 会查找以 `_SUITE`（注意是大写）结尾的文件。

示例 7-45 测试了 DAR API 的实现。

```
1   -module(api_SUITE).

3   -compile(export_all).
4   -include_lib("eunit/include/eunit.hrl").
5   -include_lib("common_test/include/ct.hrl").

7   -define (BODY_HOME, "\n \n \n DAR API\n \n \n\n").
9   -define (BODY_TEST_GETASSETS, "\n \n \n Test: get assets\n \
10        \n \n\n").

12   suite() ->
13         [{timetrap,{seconds,10}}].

15   init_per_suite(Config) ->
16   Config.

18   end_per_suite(Config)  ->
19       Config.

21   all() ->
22     [
23       http_get_home_message,
24       http_test_getassets
25     ].

27   %%%  测试

29   http_get_home_message(_Config) ->
30       {ok, {{_Version, 200, _ReasonPhrase}, _Headers, Body}} =
31           httpc:request(get, {"http://localhost:8402", []}, [], []),
32       ?assertEqual(Body, ?BODY_).

34   http_test_getassets(_Config)   ->
35      {ok, {{_Version, 200, _ReasonPhrase}, _Headers, Body}} =
36          httpc:request(get, {"http://localhost:8402/test?testmode=get_apiassets",
37          [\]}, [], []),
38       ?assertEqual(Body, ?BODY_TEST_GETASSETS).
示例 7-45。
```

与 EUnit 类似，你需要在模块中包含 Common Test 的定义文件，如示例 7-46 所示。

```
-include_lib("common_test/include/ct.hrl").
示例 7-46。
```

Common Test 定义了几个用于设置和清理的回调函数。这里使用了 `per_suite` 回调函数，尽管在本示例中它们并未执行任何有用操作。`suite` 函数定义了 `timetrap` 值为 10 秒（第 11 行）。如果某个测试用例（包括设置和清理函数）的执行时间超过了此时间限制，则会抛出超时错误。

函数 `all` 定义了应该运行的测试。如果某个测试不在列表中，它将不会被执行。这些测试本身会向 API 服务器发送请求并检查响应。该示例将 Common Test 与 EUnit 的断言结合使用，但这并非必须。你可以让测试失败，或许还可以向控制台输出一些消息。无论如何，如果你使用命令 `rebar3 ct` 运行测试，Common Test 都会在 `_build/test/logs` 文件夹中生成详细的结果。它会创建 HTML 页面，如图 7-3 所示。

![A434453_1_En_7_Fig3_HTML.jpg](img/A434453_1_En_7_Fig3_HTML.jpg)

图 7-3.

Common Test 结果

可以深入查看每个测试的详细信息，也可以打开日志文件。请注意，如果*不是*通过 Rebar3 运行，而是直接从项目根目录使用 [`ct_run`](http://erlang.org/doc/man/ct_run.html) ¹³ 运行，Common Test 会将 HTML 和 JavaScript 文件放入此文件夹，并在根目录下创建其日志文件夹。

Common Test 还有更多功能，例如通过分组定义测试用例顺序，或并行运行测试。你在项目中会多大程度地使用 EUnit（以及 Elixir 中的 ExUnit）和 Common Test，这取决于你采用 TDD（测试驱动开发）方法的意愿。在 Elixir 社区中，Common Test 似乎尚未成为一种可用的测试工具。如果你在 [Elixir 论坛](http://elixirforum.com/) ¹⁴ 上搜索“Common Test”这个关键词，在撰写本文时，搜索结果为零。



#### ExUnit

`ExUnit` 是 Elixir 中对应 Erlang 的 `EUnit` 的测试框架。当你使用 `Mix` 创建项目时，会得到一个名为 `test` 的文件夹，其中包含一个示例文件。

根据“约定优于配置”的范式，`ExUnit` 会编译并运行所有文件名以 `_test` 结尾的文件中的测试，并读取 `test_helper.exs` 文件的内容来启动测试并进行配置。

![A434453_1_En_7_Fige_HTML.jpg](img/A434453_1_En_7_Fige_HTML.jpg) 后缀为 `exs` 的文件

后缀 `exs` 表明该文件是一个 Elixir 脚本文件，旨在命令行上运行，而不会被编译成文件。例如，使用命令：

```
elixir test_helper.exs
```

脚本文件 `test_helper.exs` 将被执行。脚本文件的代码在执行前仍会被编译，但仅在内存中进行。

示例 7-47 中的 `test_helper.exs` 来自 `dar_db` 库。

```
1   options = [
2       trace: true,
3       capture_log: true,
4       exclude: [wip: true]
5   ]

7   ExUnit.configure(options)
8   ExUnit.start()

10   case :gen_tcp.connect('localhost', 27017, []) do
11      {:ok, socket} ->
12        :gen_tcp.close(socket)
13      {:error,  reason} ->
14        Mix.raise "Cannot connect to MongoDB" 
15                   "  #{:inet.format_error(reason)}"
16   end
```
示例 7-47。

在新创建的项目中，该文件通常只包含第 8 行：`ExUnit.start()`。这个命令用于准备运行测试的环境。

第 1 到 5 行包含一些配置。这是一个简单的键值列表，用于定义输出选项的配置。稍后你会再次用到 `exclude` 键；其他选项只是表明你希望查看日志和跟踪信息。

在 `ExUnit.start` 语句之前，你在第 7 行告诉 `ExUnit` 应用你的配置选项。第 10 行及之后的代码会在任何测试之前运行。在此例中，它会检查是否能与默认端口 27017 上的 MongoDB 服务器建立 TCP 连接。如果可以，就关闭连接并继续运行测试；否则，会抛出一个异常并终止测试运行。该实现使用了 Erlang/OTP 中定义的一个底层服务器来访问 TCP。你将在第 10 章中看到类似的用于 HTTP 和 UDP 的服务器。

在测试启动脚本中运行代码，对于检查数据存储、文件或其他关键依赖项（如 Web 服务器）是否可用以成功运行测试非常有用。

`ExUnit` 定义了许多断言。我们先来看一些更常见的，见示例 7-48。

```
1   defmodule ExUnitAssertions do
2      use ExUnit.Case , async: true

4       @tag :wip
5     test "assert" do
6         assert 1 + 1 == 2
7       end

9     test "refute" do
10        refute 1 + 1 == 3
11       end

13     test "assert_in_delta" do
14        assert_in_delta 1,4,5
15        end

17     test "refute_in_delta" do
18        refute_in_delta  1,4,3
19        end
20   end
```
示例 7-48。

该文件定义了一个模块，并导入了 `ExUnit.Case` 模块，该模块除其他功能外，定义了 `test` 宏用于定义测试用例。注意，`test` 是一个宏，而不是关键字。

![A434453_1_En_7_Figf_HTML.jpg](img/A434453_1_En_7_Figf_HTML.jpg) `use` vs. `require` vs. `alias` vs. `import`

这些指令（`alias`、`require`、`import`）和一个宏（`use`）在 Elixir 中是一个容易混淆的话题。它们都与如何从 Elixir 代码中引用其他模块有关。

*   `alias` 为作为参数传入的模块赋予一个别名，使得在模块中可以使用该别名来代替完整的限定名。
*   `require` 提示作为参数传入的模块是已编译的。根据文档，这是使用该模块中的宏所必需的。
*   `import` 引用作为参数传入的模块的所有函数或部分函数，使得可以在不指定模块名的情况下调用它们。
*   `use` 是一个宏，它会被编译成一个 `require` 语句，然后调用该模块中的一个回调，该回调可以注入一些必要的代码。



我的看法是，`alias`和`import`是为了方便，`require`用于在需要宏时定义编译顺序，而`use`则用于像`ExUnit`这样注入代码（例如`test`宏）的特殊情况。对于一般情况，我认为`import`是正确的做法，但如果有统一的方式来处理这个任务会更好。

你可以在控制台中通过`mix test`运行测试，并将所有输出也打印到控制台。

测试本身很简单：`assert`检查断言是否为真，`refute`检查断言是否为假。有趣的是`assert_in_delta`及其否定形式`refute_in_delta`，它们用于检查两个算术表达式是否在给定的增量（`delta`）之内或之外。

第 2 行的`async: true`配置告诉`ExUnit`运行时可以并发运行测试。这个选项并不总是可行的，例如当使用数据存储或任何其他共享资源时。

示例中第 4 行的`@tag :wip`定义了下方的测试被标记为`wip`。如果你再看一下上面的`test_helper.exs`示例，在选项列表中有一行`exclude: [wip: true]`，它会从测试运行中排除所有带有`wip`标签的测试。同样的效果也可以通过运行`mix test –exclude wip`来实现。也有只包含特定标签测试的原子和参数定义。

![A434453_1_En_7_Figg_HTML.jpg](img/A434453_1_En_7_Figg_HTML.jpg) 基于属性的测试

用`EUnit`和`ExUnit`编写的测试很重要，但它们无法测试所有场景。例如，你无法测试不同值范围内输入参数的所有组合。

工具可以帮助完成这项任务。它们动态地创建输入值并监控程序或函数的执行。一个商业工具（其免费版本不提供商业版的所有功能）是[QuickCheck](http://www.quviq.com/products/erlang-quickcheck/)¹⁵，它最初是为`Haskell`实现的。开源工具有用于`Erlang`的[`PropEr`](https://github.com/manopapad/proper)¹⁶和[`PropCheck`](https://github.com/alfert/propcheck)¹⁷，它是`PropEr`的`Elixir`封装。

到目前为止，你已经了解了最常用的`assert`语句，但`Erlang`和`Elixir`是关于在 actor（参与者）之间发送消息的。`ExUnit`提供了一些`assert`来使测试这些场景更容易；参见示例 7-49。

```
1   defmodule ExUnitAssertionsReceive do
2       use ExUnit.Case, async: true

4       test "assert_receive" do
5           send self, {:hello, "world"}
6           assert_receive {:hello, "world"}
7       end

9       test "refute_receive" do
10           send self, {:hello, "world"}
11           refute_receive {:hello, ""}
12       end

14       test "assert_received" do
15           send self, {:hello, "world"}
16           assert_received {:hello, _}
17       end

19       test "refute_received" do
20            refute_received {:hello, _}
21       end
22   end
Example 7-49.
```

你在这里再次看到了`assert`和`refute`这一对。

*   `receive`断言表明将来会收到一条消息。这些断言有一个名为`timeout`的参数，可以为此目的进行设置。其默认值是`100ms`。
*   `_received_`断言检查邮箱中是否有一条消息。没有设置等待时间，因此测试将在检查邮箱后立即返回。

如果接收到的消息与期望的消息不匹配，所有`receive`测试也会失败。

到目前为止，你已经看到了简单的测试，实际上，项目中的测试通常就是这样的。有时需要更复杂的设置。`ExUnit`像其他单元测试框架一样，提供了回调函数来设置测试上下文；参见示例 7-50。

```
1   defmodule ExUnitContext do
2      use ExUnit.Case, async: true

4      setup_all context do
5          IO.puts "Setup All:"
6           Enum.each context, &IO.puts(inspect &1)
7            {:ok, [arg1: "setupallarg0", arg2: fn x -> x*x end]}
8        end

10      setup context do
11         IO.puts ""
12         IO.puts "Setup:"
13         Enum.each context, &IO.puts(inspect &1)
14          on_exit fn ->
15             IO.puts ""
16             IO.puts "on exit"
17          end
18         {:ok, [setuparg: "setuparg1"]}
19     end

21     test "assert", context do
22         assert 2 + 2 == context.arg2.(2)
23     end

25     test "refute", context do
26         IO.puts "test:"
27         Enum.each context, &IO.puts(inspect &1)
28         refute 2 + 2 == context.arg2.(1)
29     end
30    end
Example 7-50.
```

示例中的回调函数工作方式如下：

*   函数`setup_all`会在测试用例中的任何测试之前被调用。
*   函数`setup`会在每个测试之前被调用。
*   可以定义一个`on_exit`回调函数，它在测试结束时，在测试进程中运行。早期版本中存在`case`进程级别的`teardown`回调，但已被弃用，转而推荐使用`on_exit`。

`setup`回调函数将`context`作为参数，它是一个键值对的元数据映射（map）。示例 7-51 显示了该测试的输出。

```
ExUnitContext
Setup All:
{:case, ExUnitContext}
* refute
Setup:
{:arg1, "setupallarg0"}
{:arg2, #Function}
{:async, true}
{:case, ExUnitContext}
{:file, "/Users/Wolfgang/Projects/creative-common-dar/Elixir/Libs/dar_dblib/test\
/dar_dblib_test.exs"}
{:line, 25}
{:test, :"test refute"} test:
{:arg1, "setupallarg0"}
{:arg2, #Function}
{:async, true}
{:case, ExUnitContext}
{:file,  "/Users/Wolfgang/Projects/creative-common-dar/Elixir/Libs/dar_dblib/test\
/dar_dblib_test.exs"}
{:line, 25}
{:setuparg, "setuparg1"}
{:test, :"test refute"}
on exit
* refute (3.2ms)
* assert
Setup:
{:arg1, "setupallarg0"}
{:arg2, #Function}
{:async, true}
{:case, ExUnitContext}
{:file,  "/Users/Wolfgang/Projects/creative-common-dar/Elixir/Libs/dar_dblib/test\
/dar_dblib_test.exs"}
{:line,  21}
{:test, :"test assert"}
on exit
*assert (0.2ms)
Finished in 0.04 seconds (0.04s on load, 0.00s on tests)
2 tests, 0 failures
Randomized with seed 442205
Example 7-51.
```

`setup_all`中的初始上下文映射仅包含用例名称。你向该映射添加了两个键（`arg1`和`arg2`）。这是通过从函数返回一个元组，其中包含返回原子`:ok`和一个键值对列表来实现的。然后该映射将被传递给`setup`函数，该函数默认会自动添加更多的键，例如文件名或测试名。你也可以看到你添加的键。

你可以在`setup`中添加更多的键，在你的例子中是`setuparg`。所有这些现在都将传递给测试，并在必要时可以使用。上下文可用于传递常量，例如用于测试数据存储的文本或字段名。在你的示例中，你传递了一个函数作为键`arg2`的值。如果该函数来自另一个库，这可以用于动态更改测试断言以覆盖不同的用例。

`ExUnit`的[文档](http://elixir-lang.org/docs/stable/ex_unit/ExUnit.html)¹⁸通过几个示例描述了更多特性。



### Meck

`Meck` 是一个用于 Erlang 的模拟库，也可在 Elixir 中使用。模拟对于许多开发者来说是一个有争议的话题，我在此不会深入讨论。图 7-4 仅展示了一种模拟方式。

![A434453_1_En_7_Fig4_HTML.jpg](img/A434453_1_En_7_Fig4_HTML.jpg)

**图 7-4.** 模拟

左侧展示了实现实体：`dblib client` 依赖于 `dblib`，而该库依赖于 `MongoDB`（驱动和数据库）。右侧展示了客户端和库的测试实例。

当你测试客户端时，需要测试它在不同场景下的行为。例如，库返回文档列表。这个列表可能为空、过大，或包含错误类型。在客户端测试中，你可以模拟库，并为不同的测试用例定制响应。

类似的想法也适用于 `dblib test`，它测试的库又使用了第三方驱动和数据库。模拟 `MongoDB` 可以让你测试连接断开，或数据库（在此情况下指集合）不可用的场景。你还可以精确准备测试所需的数据。

不过，模拟不能替代生产环境中的集成测试。它有助于在单元测试中将模块实现相互隔离，从而减少可能影响测试结果的变量。

#### 测试中的依赖注入 (DI) 怎么样？

许多开发者已经采用了通过配置或运行时注入依赖的测试方法。

在面向对象语言中，接口与有时复杂精巧的 DI 库一起使用。Elixir 定义了类似于接口的东西，称为 `@behaviour`，这并非巧合，但不应将其与 OTP 术语 *行为* 混淆。

DI 的问题在于，注入的实现本身并未经过测试。因此，使用 DI 的测试不能替代生产环境中的测试，并且与模拟库有相同的局限性。DI 能做到的是降低耦合性。针对接口进行测试，即使实现细节发生变化，测试也不会被破坏。

要使用 `Meck`，你需要在 `rebar.config` 中添加依赖，如示例 7-52 所示。

```
{deps, [
{meck,{git, "https://github.com/eproxus/meck.git", {tag, "0.8.4"}}}
]}.
```

**示例 7-52.**

之后，你就可以在测试中使用该库了。请参见 Erlang 示例 7-53。

```
1   -module(meck_mock_tests).

3   -ifdef(TEST).
4   -include_lib("eunit/include/eunit.hrl").

6   -define (FILETESTWRITE, "filetestwrite").
7   -define (FILETESTCONTENT, >).
8   -define (DARDB, "dar").

10   save_to_gfs_mocked_test() ->
11        M = #{name => ?FILETESTWRITE,origin=>"test",timestamp=>100, gfsid=>"66"},
12       ok = meck:new(dar_gfslib_process_files),
13       meck:expect(dar_gfslib_process_files, save_to_gfs, fun(?FILETESTCONTENT,M,?D\
14       ARDB) -> {nodb,?FILETESTWRITE} end),
15       R = dar_gfslib_process_files:save_to_gfs(?FILETESTCONTENT,M,?DARDB),
16      ?assert(meck:validate(dar_gfslib_process_files)),
17      ?assertEqual({nodb,?FILETESTWRITE},  R),
18      ok = meck:unload(dar_gfslib_process_files).

20   dar_model_assetmetadata_empty_mocked_test()  ->
21       ok = meck:new(dar_model),
22       meck:expect(dar_model, assetmetadata_empty, fun() -> changed end),
23       ?assertEqual(dar_model:assetmetadata_empty(),changed),
24        ok = meck:unload(dar_model).

26   -endif.
```

**示例 7-53.**

这些测试展示了各种 `Meck` 函数，并非真正的模拟测试。它们模拟了你所调用模块中的函数，因此或多或少是在测试模拟库本身。

在 `save_to_gfs_mocked_test` 的第 10 行，你创建了一个新的 `mock-entity`，并指示它为模块 `dar_gfslib_process_files` 创建一个模拟实体。此时，这个模拟实体中没有函数，因此你在第 13 行定义了一个。`meck:expect` 行表示，每当调用模块 `dar_gfslib_process_files` 中的函数 `save_to_gfs` 时，就运行你定义的函数。在你的示例中，它仅返回 `{nodb,?FILETESTWRITE}`。`?FILETESTWRITE` 是一个宏，你在模块开头定义。你还确保为模拟函数定义了正确的参数个数，以遵守原始签名。

在第 15 行，你像在代码中一样调用函数 `save_to_gfs`，但实际执行的是模拟函数。第 16 行的语句检查模拟函数是否真的被调用了，虽然在这里意义不大，因为你已经在断言中检查了结果。第 18 行的语句则撤销了 `Meck` 所做的更改。

函数 `dar_model_assetmetadata_empty_mocked_test` 是针对另一个模块的类似测试。它也可以用 Elixir 编写，如示例 7-54 所示。

```
1   defmodule ExUnitMeck do
2      use ExUnit.Case

4      test "dar_model_assetmetadata_empty_mocked_test" do
5          :ok = :meck.new :dar_model
6          :meck.expect :dar_model, :assetmetadata_empty, fn -> :changed end
7          assert :meck.validate :dar_model
8          assert :dar_model.assetmetadata_empty == :changed
9          :ok = :meck.unload :dar_model
10      end
11    end
```

**示例 7-54.**

这与之前的 Erlang 示例等效。被模拟的模块实际上是一个 Erlang 模块（`dar_model`）。

掌握了这些简单示例的知识后，你可以编写带有合适模拟的测试；请参见示例 7-55。

```
1   -module(dar_gfslib_process_files_mock_tests).

3   -ifdef(TEST).
4   -include_lib("eunit/include/eunit.hrl").

6   -define (FILETEST, "filetest").
7   -define (FILETESTWRITE, "filetestwrite").
8   -define (FILETESTCONTENT, >).
9   -define (DARDB, "dar").
10   -define (NOTDARDB, "notdar").

12   save_to_gfs_no_connection_mocked_test() ->
13       M = #{name => ?FILETESTWRITE,origin=>"test",timestamp=>100, gfsid=>"66"},
14       meck:new(mongodb,[passthrough]),
15       meck:expect(mongodb, is_connected, fun(def) -> false end),
16       ?assertError({badmatch,false}, dar_gfslib_process_files:save_to_gfs(?FILETES\
17       TCONTENT,M,?DARDB)),
18       ok = meck:unload(mongodb).

20   read_from_gfs_no_connection_mocked_test()   ->
21       meck:new(mongodb,[passthrough]),
22       meck:expect(mongodb, is_connected, fun(def) -> false end),
23       ?assertError({badmatch,false}, dar_gfslib_process_files:read_from_gfs(?FILET\
24       EST,?DARDB)),
25       ok = meck:unload(mongodb).

27   connect_to_server_mocked_test() ->
28       meck:new(mongodb,[passthrough]),
29       meck:expect(mongodb, is_connected, fun(def) -> false end),
30       R = dar_gfslib_process_files:connect(),
31       ?assert(meck:validate(mongodb)),
32       ?assertEqual(false,  R),
33       ok = meck:unload(mongodb).

35   -endif.
```

**示例 7-55.**

这些测试检查了模块 `dar_gfslib_process_files` 中的函数在数据库连接不存在时的行为。在前面的简单示例中，你模拟了此模块中的一个函数，但现在你模拟的是被此模块中函数所调用的另一个模块。

模块 `mongodb` 是 `erlmongo` 的一部分，用于在你的项目中访问 `GridFS`。在第 14、21 和 28 行，你为此模块创建了一个模拟实体，并在创建模拟实体后的行中定义函数 `is_connected` 应返回 `false`，以表示没有连接。

`dar_gfslib_process_files` 中用于连接 `MongoDB` 的代码如示例 7-56 所示。

```
1   connect() ->
2       mongodb:singleServer(def),
3       mongodb:connect(def),
4       mongodb:is_connected(def).
```

**示例 7-56.**



你可以看到，在 `is_connected` 之前调用了另外两个 mongodb 函数。稍后你会看到关于这个模块的解释，但目前有必要知道，即使没有服务器或没有连接，这个库也会在第 2 行和第 3 行返回原子 `ok`。为了确保你有连接，你必须调用 `is_connected`。这就是为什么你的模拟实体的创建方式如示例 7-57 所示。

```
1   meck:new(mongodb,[passthrough])
示例 7-57.
```

在创建模拟实体的调用中，参数 `passthrough` 表示你希望将所有未被模拟的调用传递到原始模块。当你运行测试时，被调用的函数将经历正常的连接过程，但始终需要处理没有连接的情况。

`Meck` 在某些单元测试场景中确实很有用。始终指明实际测试的内容是一个好习惯；否则，就有可能像上面那些琐碎的示例一样，最终测试并不能达到预期的目的。

### Debugger（调试器）

像 C++、Java 或 C# 这类语言的开发者习惯使用集成了这些语言及语言环境调试功能的 IDE。在 Erlang 和 Elixir 中，你并没有这种便利。

Erlang 有自己的 [调试器](http://erlang.org/doc/apps/debugger/debugger_chapter.html) ¹⁹，它可以在 beam 文件上工作，无论编译成二进制文件前使用的是哪种语言，因此你也可以在 Elixir 开发中使用它。

调试器通过在 Erlang shell 或使用命令 `rebar3 shell` 打开的 shell 中，输入示例 7-58 中的代码来启动。

```
1>   debugger:start().
{ok,}
示例 7-58.
```

这个命令会自动打开一个监视器窗口，如图 7-5 所示。

![A434453_1_En_7_Fig5_HTML.jpg](img/A434453_1_En_7_Fig5_HTML.jpg)

图 7-5.

调试器窗口

启动后，窗口是空的，因此你需要加载一个模块进行调试。你可以使用菜单项“模块 ➤ 解释”来选择 beam 文件，或者使用解释器接口 `int` 来指定一个模块进行调试并设置断点，如示例 7-59 所示。

```
2>    int:ni(mapsexample).
{module,mapsexample}
3>    int:break(mapsexample,38).
ok
示例 7-59.
```

函数 `int:ni` 搜索所有已知节点，而函数 `int:i` 仅搜索当前节点。你在模块 `mapsexample` 的第 38 行设置了一个断点。这一行是函数 `mapsexample:pizza_toppings_match_valid` 中的一个语句，你希望在函数返回之前停止执行。监视器窗口会显示你已定义的内容；见图 7-6。

![A434453_1_En_7_Fig6_HTML.jpg](img/A434453_1_En_7_Fig6_HTML.jpg)

图 7-6.

断点已设置

现在当你运行函数 `mapsexample:pizza_topping_match_valid` 时，执行将会停止，并且你可以双击该断点。会打开另一个窗口，显示有关执行状态的信息；见图 7-7。

![A434453_1_En_7_Fig7_HTML.jpg](img/A434453_1_En_7_Fig7_HTML.jpg)

图 7-7.

已到达断点

一旦到达断点，你可以单步进入其他函数，逐行执行下一条语句，或评估表达式。这个调试器的 UI 当然不如 Visual Studio 这样的 IDE 那么舒适，但它能完成工作。

Elixir 有一个用于开发环境的工具，称为 `IEx.pry` ²⁰。它需要修改源代码才能工作，因此不是生产环境的解决方案。

你使用来自关于列表和元组讨论的 `listsexample.ex` 中的 append 函数；见示例 7-60。

```
1   defmodule ListExample do
2     require IEx

4     def append([h|t], tail) do
5       IEx.pry
6      [h|append(t, tail)]
7     end
8     def append([], tail) do
9         tail
10     end
11   end
示例 7-60.
```

该模块需要 `require` 名为 `pry` 的宏所在的 `IEx` 模块。在第 5 行，你调用这个宏以便在调用 `pry` 时获取执行期间的状态。使用此代码的 `iex` 会话如示例 7-61 所示。

```
1   iex(1)> c("listsexample.ex")
2   listsexample.ex:1: 警告: 正在重新定义模块 ListExample
3   [ListExample]
4   iex(2)> ListExample.append [1,2],[3]
5   Request to pry #PID at listsexample.ex:5

7         def append([h|t], tail) do
8             IEx.pry
9             [h|append(t, tail)]
10         end

12   Allow? [Yn]

14   Interactive Elixir (1.2.5) - press Ctrl+C to exit (type h() ENTER for help)
15   pry(1)> tail
16   [3]
17   pry(2)> h
18   1
19   pry(3)> t
20   [2]
21   pry(4)>  respawn
22   [1,2,3]

24   iex(1)>
示例 7-61.
```

编译模块后，你调用函数 `append`。系统会询问你是否允许 pry；如果你允许，则会启动一个 pry 会话，并且函数的执行将被阻塞。你现在可以像第 15 到 20 行那样检查变量值。调用 `respawn` 将解除执行阻塞并启动一个新的 `iex` 会话。

这个宏在函数未产生预期结果时可以提供帮助。它当然不能替代调试器，但比在代码中插入打印消息要容易得多。



### Dialyzer

Erlang 和 Elixir 是动态类型语言，因此在部署编译后的代码之前需要检查类型。[Dialyzer](http://erlang.org/doc/man/dialyzer.html) 就是用于此任务的工具，它通过从使用情况推断类型，以及借助 `@spec` 属性或指令获取提示来工作。`Dialyzer` 不仅用于查找类型问题；其名称代表 Erlang 程序的差异分析器（DIscrepancy AnalYZer for ERlang programs）。它能够发现死代码、不可达代码、不必要的测试以及其他问题。

`Dialyzer` 与 Erlang 系统一同安装，通常可以立即使用。一旦 `Dialyzer` 存在于开发机器上，需要首次运行以创建核心库及所有其他指定 beam 文件的数据库；参见示例 7-62。

```
dialyzer --build_plt --apps erts kernel stdlib crypto mnesia sasl
```

在早期，这可能需要一些时间，但在拥有 16GB 内存和固态硬盘的时代，它只需要一两分钟。

该数据库称为 PLT（持久查找表，persistent lookup table），用于存储所有指定 beam 文件的分析结果。这个文件数据库会随时间增长，因此也提供了移除某些结果的选项。如果 beam 文件发生变化，该文件的数据库值将被更新。

要了解 `Dialyzer` 的工作方式，请使用示例 7-63。

```
1   -module (specifications).
2   -compile(export_all).

4   -type returnvalue() :: {ok} | {error}.
5   -export_type([returnvalue/0]).

7   -spec numberfunction(number()) -> returnvalue().
8   numberfunction(T) ->
9     case  T  of
10       42 -> {ok};
11       _->  {error}
b      end.

14   callnumberfunction_1()  ->
15     numberfunction("test").

17   callnumberfunction_2()  ->
18     numberfunction({}).

20   callnumberfunction_3()  ->
21     numberfunction(0).

23   callnumberfunction_4()  ->
24     numberfunction(42).
```

![A434453_1_En_7_Figi_HTML.jpg](img/A434453_1_En_7_Figi_HTML.jpg)选项：在 Erlang 中全部编译

有时你会在示例中使用这行代码：

```
-compile(export_all).
```

这是一个选项，用于导出模块中的每一个函数。它只是为了方便，绝不应该在生产代码中使用。

当你在项目 `erlangexamples` 中使用 `Rebar3` 运行 `Dialyzer` 时，你会得到如示例 7-64 所示的结果。

```
1   $  rebar3  dialyzer
2   ===> Verifying   dependencies...
3   ===> Compiling  erlangexamples
4   ===> Dialyzer starting, this may take a while...
5   ===> Updating plt...
6   ===> Resolving  files...
7   ===> Checking 156 files in "∼/Projects/bookcompanion-ee/Erlang/erlangexamples/_b\
8   uild/default/rebar3_18.3_plt"...
9   ===> Doing success typing analysis...
10   ===> Resolving  files...
11   ===> Analyzing   35   files  with   "∼/Projects/bookcompanion-ee/Erlang/erlangexamples/\
12   _build/default/rebar3_18.3_plt"...

14   _build/default/lib/erlangexamples/src/listsexample.erl
15     21: Cons will produce an improper list since its 2nd argument is 'someatom'

18   _build/default/lib/erlangexamples/src/patternmatching.erl
19     31: The test 'a' == 'b' can never evaluate to 'true'
20     32: The pattern 'true' can never match the type 'false'

22   _build/default/lib/erlangexamples/src/recursionexample.erl
23     24: Function nontailrecursiveloop/1 has no local return

25   _build/default/lib/erlangexamples/src/specifications.erl
26     14: Function callnumberfunction_1/0 has no local return
27     15: The call specifications:numberfunction([101 | 115 | 116,...]) breaks the c\
28   ontract (number()) -> returnvalue()
29     17: Function callnumberfunction_2/0 has no local return
30     18: The call specifications:numberfunction({}) breaks the contract (number()) \
31   -> returnvalue()
32   ===> Warnings written to ∼/Projects/bookcompanion-ee/Erlang/erlangexamples/_buil\
33   d/default/18.3.dialyzer_warnings
34   ===> Warnings occured running dialyzer: 8
```

在第 7 行，它显示数据库中已有 156 个文件。这来自于我机器上先前与其他项目的运行。第 11 行显示它正在分析项目中的 35 个文件。共有 8 条警告（第 34 行），并且已将包含所有警告列表的文本文件写入 `build` 文件夹。

你对示例的警告很感兴趣；参见示例 7-65。

```
_build/default/lib/erlangexamples/src/specifications.erl
14: Function callnumberfunction_1/0 has no local return
15: The call specifications:numberfunction([101 | 115 | 116,...]) breaks the
contract (number()) -> returnvalue()
17: Function callnumberfunction_2/0 has no local return
18: The call specifications:numberfunction({}) breaks the contract (number())
-> returnvalue()
```

这些警告告诉你某些函数调用违反了契约。让按照示例 7-66 所示注释掉这行代码来运行 `Dialyzer`。

```
-spec numberfunction(number()) -> returnvalue().
```

你可以只在代码文件所在的文件夹中对一个文件运行 `Dialyzer`；注释掉该行后，你会得到如示例 7-67 所示的结果。

```
$  dialyzer specifications.erl
Checking whether the PLT ∼/.dialyzer_plt is up-to-date... yes
Proceeding with analysis... done in 0m0.52s
done (passed successfully)
```

令人惊讶的是，它成功了。没有规范说明，`Dialyzer` 无法推断出正确的类型。规范说明表明你期望一个数字，然后返回一个值，该值是你通过示例 7-68 中的代码自定义的类型。

```
1   -type returnvalue() :: {ok} | {error}.
2   -export_type([returnvalue/0]).
```

它定义了该值可以是两个元组值之一，并且你导出了此类型以便其他模块使用。

当你取消注释 `@spec` 这行时，你会再次收到警告。如果你用示例进行试验，你会发现大多数时候 `dialyzer` 返回成功。问题在于示例函数实际上并没有对参数做任何操作。如果你在 `numberfunction` 中放入像示例 7-69 中的一行代码，即使没有规范说明，你也会收到警告。

```
T  =  T  +  1
```

警告将如示例 7-70 所示。

```
The call specifications:numberfunction({}) will never return since it differs in the 1st argument from the success typing arguments: (number())
```

分析推断 `T` 必须是一个数字，因为它被用于算术表达式。

你也可以在 Elixir 中使用 `Dialyzer`，因为它分析 beam 文件，并且可以在 Mix 中使用自定义任务 [Dialyxir](https://github.com/jeremyjh/dialyxir) 来运行分析。

示例 7-71 展示了你的示例的 Elixir 版本。

```
1   defmodule Specifications do
2     @type returnvalue :: {:ok} | {:error}
3     @spec numberfunction(number) :: returnvalue

5     def numberfunction(t) do
6       case t do
7          42 -> {:ok}
8         _->   {:error}
9       end
10     end

12     def callnumberfunction_1() do
13        numberfunction("1")
14     end

16     def callnumberfunction_2() do
17       numberfunction({})
18     end

20     def callnumberfunction_3() do
21       numberfunction(0)
22     end

24     def callnumberfunction_4() do
25        numberfunction(42)
26     end
27   end
```

首先，你需要构建数据库。`Dialyxir` 很可能使用与 Erlang 分析不同的文件夹；参见示例 7-72。

```
mix  dialyzer.plt
```

然后你可以运行分析，如示例 7-73 所示。



```
$ mix dialyzer
Starting  Dialyzer
dialyzer --no_check_plt --plt /Users/Wolfgang/.dialyxir_core_18_1.2.5.plt -Wunma\ tched_returns -Werror_handling -Wrace_conditions -
Wno_opaque .
Proceeding with analysis...
specifications.ex:12: Function callnumberfunction_1/0 has no local return
specifications.ex:13: The call 'Elixir.Specifications':numberfunction(>) b\
reaks the contract (number()) -> returnvalue()
specifications.ex:16: Function callnumberfunction_2/0 has no local return
specifications.ex:17: The call 'Elixir.Specifications':numberfunction({}) breaks\
the contract (number()) -> returnvalue()
done in 0m0.82s
done (warnings were emitted)
Example 7-73.
```

意料之中，你得到了与之前相同的警告。该示例仅在语法上有所差异，且很可能会生成与 Erlang 版本相同，或由于内部调用不同而非常相似的字节码。

使用 `Dialyzer` 并非总能给出你可能认为合乎逻辑的结果。浏览代码时，你多半会发现明显的缺陷。而较难发现的问题，则应通过自动化测试和分析来查找。对于动态类型语言，在运行时推断类型非常困难，甚至有时是不可能的。像 `Dialyzer` 这样的工具有助于完成此任务，但并不可完全依赖。最令人沮丧的 `Dialyzer` 输出是，当它判定你提供的规格说明实际上是错误的时候。你清楚这个规格说明就是你想要的，但实现与期望的输入相差甚远，以至于工具简单地认为你给出的提示是错误的。

[1](https://github.com/h4cc/awesome-elixir)  
[2](https://github.com/drobakowski/awesome-erlang)  
[3](https://github.com/erlang/rebar3)  
[4](http://www.rebar3.org/docs/using-templates)  
[5](http://mustache.github.io)  
[6](http://www.rebar3.org/docs)  
[7](https://en.wikipedia.org/wiki/DOT_(graph_description_language))  
[8](http://www.graphviz.org)  
[9](http://www.rebar3.org/docs/commands)  
[10](http://sunit.sourceforge.net)  
[11](http://erlang.org/doc/apps/eunit/chapter.html#Assert_macros)  
[12](http://erlang.org/doc/apps/eunit/chapter.html)  
[13](http://erlang.org/doc/man/ct_run.html)  
[14](http://elixirforum.com)  
[15](http://www.quviq.com/products/erlang-quickcheck/)  
[16](https://github.com/manopapad/proper)  
[17](https://github.com/alfert/propcheck)  
[18](http://elixir-lang.org/docs/stable/ex_unit/ExUnit.html)  
[19](http://erlang.org/doc/apps/debugger/debugger_chapter.html)  
[20](http://elixir-lang.org/docs/stable/iex/IEx.html#pry/1)  
[21](http://erlang.org/doc/man/dialyzer.html)  
[22](https://github.com/jeremyjh/dialyxir)

