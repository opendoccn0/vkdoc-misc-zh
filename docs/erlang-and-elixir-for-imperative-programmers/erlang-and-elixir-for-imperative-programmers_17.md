# 8. 生产环境设置

生产环境同时也是预发布环境。参见图 8-1。

![A434453_1_En_8_Fig1_HTML.jpg](img/A434453_1_En_8_Fig1_HTML.jpg)

**图 8-1.** 持续交付

你将采用蓝绿部署概念，其中一台服务器运行生产代码，另一台运行预发布代码（即与另一台服务器版本不同的代码）。蓝色和绿色服务器可以组成集群。当部署新版本时，蓝色角色和绿色角色会在服务器之间进行切换。

此处的服务器实际上指的是一组服务器，因为部署目标可能由多台机器构成，例如一台 Web 服务器和一台或多台应用服务器或节点。此外，数据库可能包含在部署中，也可能（更可能）被排除在部署之外。

你现在正转向持续交付，这不仅意味着部署，还涉及执行诸如更新源代码控制、准备数据库等类似任务。

在 Erlang 和 Elixir 中，部署意味着创建部署包，并且根据你的情况，还可以选择性地创建 Docker 容器。



### 发布管理

多数情况下，最简单的做法是在一台机器上开发应用，即便生产代码永远不会在类似开发机的环境中运行。不仅硬件规格不同，操作系统也可能存在差异。包括我在内的许多开发者，都在搭载 OS X 系统的 Mac 上开发软件，而该系统甚至没有服务器版本。

在 Erlang 和 Elixir 中，你可以创建包含项目运行所需一切内容的发布包，包括用于启动项目相关应用的脚本。除了部署功能外，Erlang 虚拟机及其上层构建的所有语言都支持通过特定包和脚本对系统进行升级或降级。通常，甚至在系统运行时也可以修改代码，这被称为热代码替换。

在 Erlang 中，你可以使用 `Rebar3` 为项目 `erlangexamples` 创建发布包，如示例 8-1 所示。

```
1   $ rebar3 release
2   ===> 正在验证依赖项...
3   ===> 正在编译 erlangexamples
4   ===> 正在启动 relx 构建过程 ...
5   ===> 正在解析 OTP 应用目录：
6             ~/Projects/bookcompanion-ee/Erlang/erlangexamples/_build/default/lib
7             ~/Projects/bookcompanion-ee/Erlang/erlangexamples/apps
8             /usr/local/Cellar/erlang/19.0.2/lib/erlang/lib
9             ~/Projects/proper
10             ~/Projects/bookcompanion-ee/Erlang/erlangexamples/_build/default/rel
11   ===> 已解析 erlangexamples-1.0.0
12   ===> 发布包创建成功！
示例 8-1.
```

它会像往常一样编译项目，然后使用 `relx` 运行构建过程。`Relx` 可以作为一个独立的工具使用，拥有自己的配置文件，但如果通过 `Rebar3` 调用，则可以在 `rebar.config` 中进行配置。参见示例 8-2。

```
1   {relx, [{release, { erlangexamples, "1.0.0" },
2               [erlangexamples,sasl]},
3           {sys_config, "./config/sys.config"},
4           {vm_args, "./config/vm.args"},
5           {dev_mode, false},
6           {include_erts, false},
7           {extended_start_script, true}]
8   }.
示例 8-2.
```

这些键定义了创建发布包所需的值。比较有趣的是 `dev_mode` 键，它定义了应用和配置是从源代码进行符号链接（`true`）还是复制到发布文件夹（`false`）。

构建过程会在以下文件夹中创建发布包：`erlangexamples/_build/default/rel/erlangexamples/`。

用于启动发布包的脚本可以在以下文件夹中找到：`erlangexamples/_build/default/rel/erlangexamples/bin/erlangexamples`。

当你启动脚本 `elixirexamples` 时，会得到示例如 8-3 所示的输出，用于显示选项。

```
1   $ ./erlangexamples
2   用法: erlangexamples {start|start_boot |foreground|stop|restart
3             |reboot|pid|ping|console|console_clean|console_boot 
4             |attach|remote_console|upgrade|escript|rpc|rpcterms|eval}
示例 8-3.
```

让我们运行这个脚本。参见示例 8-4。

```
1   $ epmd -names
2      epmd: 已在端口 4369 上启动并运行，数据如下：
3   $ ./erlangexamples start
4   $ epmd -names
5      epmd: 已在端口 4369 上启动并运行，数据如下：
6      name erlangexamples at port 60477
7   $  ./erlangexamples   remote_console
8      Erlang/OTP 19 [erts-8.0.2] [source] [64-bit] [smp:8:8] [async-threads:10] [hi\
9      pe] [kernel-poll:false] [dtrace]

11     Eshell V8.0.2  (使用 ^G 中断)
12     (erlangexamples@WL)1>

14   $ epmd -names
15      epmd: 已在端口 4369 上启动并运行，数据如下：
16      name remshc958bdf4-erlangexamples at port 60495
17      name erlangexamples at port 60477
示例 8-4.
```

首先，通过运行 `epmd` 确认机器上没有正在运行的节点。在第 3 行，你使用 `start` 选项启动了节点。虽然没有给出任何正面的反馈，但你可以再次使用 `epmd` 检查节点 `erlangexamples` 是否已启动。现在，你可以使用 `remote_host` 启动一个控制台；在这个例子中，你在同一台物理机器上，但你可以从网络中的另一台机器运行远程 shell。打开另一个 shell 并运行 `epmd` 会显示现在有两个节点正在运行（第 14 到 17 行）。

你刚刚检查了一个最基本的发布包，但大多数情况下需要更多的功能。`Relx` 提供了定义特定于操作系统的变量，或者定义需要复制额外脚本或文件（例如用于在云服务上部署）的方法。

一个问题是针对其他操作系统进行编译。编译过程、脚本以及包含的 ERTS（Erlang 运行时系统）都特定于构建运行的操作系统。键 `include_erts`（参见示例 8-tk）可以是一个布尔值，也可以是一个指向 Erlang 系统的路径，而另一个键 `system_libs` 可以指向 Erlang 系统库的路径。因此，通过在配置中提供正确的文件，就可以在 Mac 上为 Linux 编译发布包。通过 `include_src` 键，你可以决定是否复制源代码（`true`）或不复制（`false`）。

一旦你测试了发布包，就可以创建一个用于部署到其他机器的压缩包（tarball）；参见示例 8-5。

```
1   rebar3 tar
示例 8-5.
```

这会在 `_build/default/rel/erlangexamples/erlangexamples-1.0.0.tar.gz` 创建一个压缩归档文件。如果不包含 ERTS，`erlangexamples` 的大小为 4.8MB；包含 ERTS 的情况下，大小为 7.5MB。

在 Elixir 中，你可以使用 `Mix` 创建发布包，但首先需要向 `mix.exs` 添加一个依赖项，如示例 8-6 所示。

```
1   {:exrm, "~> 1.0.8"}
示例 8-6.
```

发布工具 `Exrm` 是许多 Elixir 开发者的首选工具，尽管有一个名为 `Distillery` 的新项目，它将在未来取代 `Exrm`。由于 `Distillery` 仍处于测试阶段，我们将在本章中继续使用 `Exrm`。

一旦你添加了依赖项（`mix deps.get`）并进行了编译（`mix deps.compile`），`Mix` 中就会出现新的任务；参见示例 8-7。

```
1   $ mix release
2      正在使用 MIX_ENV=dev 构建发布包。
3      ==> 发布包 elixirexamples-1.0.0 已准备就绪！
4      ==> 你可以通过以下命令启动运行发布包的控制台：
5          `$ rel/elixirexamples/bin/elixirexamples console`
示例 8-7.
```

任务 `mix release` 会在 `rel` 文件夹中创建一个发布包，其中包含脚本，无需任何额外配置。在 `Elixir/elixirexamples/rel/elixirexamples/releases/1.0.0` 中，你可以找到一个大小为 16.9MB 的压缩包。有四种不同的方式来配置 `Exrm`，而 `Distillery` 又增加了一种方式，因此我不打算详细讨论如何使用不同的选项来配置发布包。

`Exrm` 创建的用于启动发布节点的脚本与 `Rebar3` 相同；参见示例 8-8。

```
1   $ ./elixirexamples start
2   $ epmd -names
3      epmd: 已在端口 4369 上启动并运行，数据如下：
4      name elixirexamples at port 62762
5   $ ./elixirexamples remote_console
6      Erlang/OTP 19 [erts-8.0.2] [source] [64-bit] [smp:8:8] [async-threads:10] [hi\
7      pe] [kernel-poll:false] [dtrace]
8      Interactive Elixir (1.3.2) - 按 Ctrl+C 退出 (输入 h() 再按 ENTER 获取帮助)
9      iex(elixirexamples@127.0.0.1)1>

11   $ empd -names
12      epmd: 已在端口 4369 上启动并运行，数据如下：
13      name remsh-elixirexamples at port 62777
14      name elixirexamples at port 62762
示例 8-8.
```

然后，可以通过 `./elixirexamples stop` 停止该节点，对于 `erlangexamples`，则使用 `./erlangexamples stop`。



### 监控

在开发过程中，你可以访问源代码并使用调试器等工具。而在生产环境中，你必须监控一个正在运行的应用程序，该应用通常分布部署在多个节点上。

Erlang 提供了跟踪机制，用于查看应用程序内部的运行状况。一个名为 `dbg`（不要与调试器混淆）的工具是对跟踪模块的封装，可以通过示例 8-9 所示的命令启动。

```
1> dbg:tracer().
{ok,}
```

这将启动应用程序和用于接收跟踪信息的服务器。默认情况下，该应用程序会在本地节点启动，但通过使用参数，可以指定对任意节点进行跟踪。

你还需要告诉 `dbg` 要跟踪什么内容，参见示例 8-10。

```
1   2> dbg:tp(darapi_handler_assets,get_handler,2,[]).
2   {ok,[{matched,nonode@nohost,1}]}
3   3> dbg:p(all,c).
4   {ok,[{matched,nonode@nohost,198}]}
```

在第 1 行，你定义了模块 `darapi_handler_assets` 中元数为 2 的函数 `get_handler` 作为跟踪目标。第 3 行表示，所有当前及未来创建的进程都将被跟踪其函数调用。进程可以限制为单个进程 PID，跟踪模式可以设置为发送的消息、接收的消息以及其他类型。

运行应用时（在本例中，当 `dar_api` 通过 `localhost:8402/api/assets/1` 访问 Web 服务器时），会打印出如示例 8-11 所示的跟踪信息。

```
4> ) call darapi_handler_assets:get_handler({http_req,#Port,
ranch_tcp,keepalive,,>,'HTTP/1.1',
{{127,0,0,1},61219},
>,undefined,8402,>,undefined,>,
undefined,
[{id,>}],
[{>,>},
{>,>},
{>,>}],
[{>,undefined},
{>,undefined},
{>,undefined},
{>,undefined},
{>,[{{>,>,[]},1000,[]}]}],
undefined,
[{media_type,{>,>,[]}},{charset,undefined}],
waiting,>,undefined,false,waiting,
[{>,[>,>,>,>]}],
>,undefined},undefined)
```

仅靠跟踪不足以监控一个系统，尤其是当跟踪信息和日志条目混杂在一起打印到控制台时。`Observer` 将跟踪信息与其他数据结合起来，以图形界面形式提供运行系统的概览。它可以在 Erlang 环境中通过示例 8-12 所示的命令启动。

```
1>  observer:start().
```

在 Elixir 环境中，你可以通过示例 8-13 所示的命令启动它。

```
iex(1)> :observer.start
```

启动后，图形界面如图 8-2 所示。

![A434453_1_En_8_Fig2_HTML.jpg](img/A434453_1_En_8_Fig2_HTML.jpg)

图 8-2. Observer

所监控节点的所有运行中的应用程序都会显示出来。在应用程序的菜单中，如果已知其他节点（除了本地节点），则可以选择要观察的节点。

其他选项卡显示关于内存使用、系统、内存数据存储 `ets` 的信息，并提供图表和进程列表，如图 8-3 所示。

![A434453_1_En_8_Fig3_HTML.jpg](img/A434453_1_En_8_Fig3_HTML.jpg)

图 8-3. Observer

这里我突出显示了 `darapi` 监管者。

双击此条目将显示关于该进程的更多详细信息，如图 8-4 所示。

![A434453_1_En_8_Fig4_HTML.jpg](img/A434453_1_En_8_Fig4_HTML.jpg)

图 8-4. Observer

`Observer` 也可以监控远程节点。“Nodes”菜单项会列出已知节点；选择其中一个节点后，观察器将切换到该节点。随后，你可以像读取本地节点一样读取该节点的所有信息。在此之前，可能需要设置一个 SSH 隧道，用于将本地机器的端口链接到远程机器。

## 脚注

1: `https://github.com/erlware/relx`
2: `https://github.com/bitwalker/distillery`
3: `http://erlang.org/doc/man/dbg.html`
4: `http://erlang.org/doc/apps/observer/observer_ug.html`

