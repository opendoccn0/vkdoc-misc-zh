# 10. 公共接口

本章描述项目的服务器部分。该解决方案的 API 是一个简单的 Web 服务，主要遵循 REST 原则，即具有无状态交互和可缓存结果的统一接口。请参见图 10-1。

![A434453_1_En_10_Fig1_HTML.jpg](img/A434453_1_En_10_Fig1_HTML.jpg)

图 10-1. API 概览

图 10-1 中的蓝色对象代表包含监听器和请求处理器的 API 服务器。客户端（Web、移动端等）向服务器发送请求，以获取或检索资源。

在这种情况下，服务器监听 `GET` 和 `POST` HTTP 请求：

**GET：**

- `/assets` - 获取资源列表
- `/assets/<id>` - 根据 ID 获取资源
- `/assets/<id>/text` - 仅获取资源的文本
- `/assets/<id>/images` - 仅获取资源的图片列表

**POST：**

- `/assets` - 添加新资源
- `/assets/<id>/text` - 为资源添加文本
- `/assets/<id>/images` - 为资源添加图片
- `/assets/<id>/text/<textid>` - 更改资源的文本 `<textid>`
- `/assets/<id>/images/<imageid>` - 更改资源的图片 `<imageid>`

所有 URL 都可以在查询字符串中包含额外的请求命令，如示例 10-1 所示。

```
/assets?page=3&pagesize=20
示例 10-1.
```

这表示服务器应发送列表中页面大小为 20 的第 3 页。其他命令支持过滤和排序。

服务器发送常见的 HTTP 状态码响应：

- `200 OK` - GET 请求处理成功
- `201 Created` - POST 请求处理成功
- `202 Accepted` - 请求已被接受，但尚未处理
- `204 No Content` - 请求没有内容
- `400 Bad Request` - 查询字符串中的命令不受支持
- `403 Forbidden` - 请求不被允许
- `404 Not Found` - 因 ID 不存在，无法处理请求
- `409 Conflict` - 请求内容验证失败
- `500 Internal Server Error` - 服务器端出现任何未处理的错误或异常

处理器将创建一个系统内部消息，并将其发送给需要时处理这些消息的参与者。系统是异步的，因此客户端-服务器连接需要使用异步机制（如 Web 套接字或轮询）来处理。

虽然有可用的 Web 和 REST 框架可以更容易地实现此类服务，但我们首先要从难处着手，尝试使用 Erlang/OTP 和 Elixir 提供的手段来实现简单的服务器。这将有助于你之后理解基于框架的实现。

### 低层级

标准库提供了编写 HTTP 服务器的方法。示例 10-2 中的 Erlang 代码功能不多，但它可以在任意选择的端口 4242 上作为一个 Web 服务器运行。

```
1   %%%-------------------------------------------------------------------
2   %%%  @author  Wolfgang  Loder
3   %%%  @doc
4   %%% inets:start().
5   %%% browse http://localhost:4242/www/simplewebserver/service
6   %%%  @end
7   %%%-------------------------------------------------------------------
8   -module(simplewebserver).

10   -export([start/0,service/3]).

12   start()  ->
13    inets:start(httpd, [
14       {modules, [
15        mod_alias,
16        mod_auth,
17        mod_esi,
18        mod_actions,
19        mod_cgi,
20        mod_dir,
21        mod_get,
22        mod_head,
23        mod_log,
24        mod_disk_log
25       ]},
26    {port,4242},
27    {server_name,"simplewebserver"},
28    {server_root,"."},
29    {document_root,"."},
30    {erl_script_alias, {"/www", [simplewebserver,io]}},
31    {error_log, "error.log"},
32    {security_log, "security.log"},
33    {transfer_log, "transfer.log"},
34    {mime_types,[
35     {"html","text/html"},
36     {"css","text/css"},
37     {"js","application/x-javascript"}
38    ]}
39   ])

41   service(SessionID, _Env, _Input) ->
42    mod_esi:deliver(SessionID, [
43     "Content-Type: text/html\r\n\r\n",
44     "Hello, World!"
45   ])
示例 10-2.
```

模块 `inets` 是按照 OTP 模式实现的；你将在下一章看到示例。正如你在 `inets:start` 的参数中所见，配置起来有点困难，而且你不会用它来编写 Web 应用程序。但作为快速搭建一个可用 HTTP 服务器的权宜之计，它已经足够了。

如果你不是用 Rebar3 而是用 `erl` 启动 `simplewebserver` 模块，那么你需要先启动 `inets`。服务器运行的 URL 位于上述示例文件的头部。它是 `erl_script_alias` 值、模块名和函数名 `service` 的组合。它可以用不同的方式配置，但每当我更改某些内容时，服务器就会报错，所以如果你想尝试这段代码，请多加留意。

示例 10-3 是一个简单的 UDP 服务器。

```
1   -module(rawudp).

3   -export([start/1, client/2]).

5   start(Port)  ->
6      {ok, Socket} = gen_udp :open(Port, [binary, {active, false}]),
7        io:format("server  opened  socket:∼p∼n",[Socket]),
8        loop(Socket).

10   loop(Socket)  ->
11     inet:setopts(Socket, [{active, once}]),
12     receive
13          {udp, Socket, Host, Port, Bin} ->
14              io:format("server received:∼p∼n",[Bin]),
15               gen_udp :send(Socket, Host, Port, >),
16              case Bin of
17                 > -> gen_udp :close(Socket);
18                 _ -> loop(Socket)
19              end
20     end.

22   client(N, Port) ->
23       {ok, Socket} = gen_udp :open(0, [binary]),
24       io:format("client opened socket=∼p∼n",[Socket]),
25       ok = gen_udp :send(Socket, "localhost", Port,  N),
26       Value = receive
27                   {udp, Socket, _, _, Bin} ->
28                       io:format("client received:∼p∼n",[Bin])
29               after 1000 ->
30                       0
31               end,
32        gen_udp :close(Socket),
33       Value.
示例 10-3.
```

UDP 服务器被称为 `gen_udp`，它与 TCP 和 SCTP 服务器一样是内核的一部分。

这个示例很简单。使用 `start(4242)` 启动服务器，它将打开端口 4242 进行通信。客户端使用例如 `client("Hi server, 4242")` 启动，并将第一个参数发送到端口 4242。服务器接收到的任何内容都会回显给客户端；请参见示例 10-4 和 10-5。



```erlang
1   2> rawudp:start(4242).
2   server opened socket:#Port
3   server received:>
4   server received:>
5   server received:>
6   ok
7   3>
示例 10-4.
```

```erlang
1   2> rawudp:client("hi server",4242).
2   client opened socket=#Port
3   client received:>
4   ok
5   3> rawudp:client("stop",4242).
6   client opened socket=#Port
7   client received:>
8   ok
9   4>
示例 10-5.
```

当客户端发送 `“stop”` 作为第一个参数时，服务器会停止并释放端口。你也可以在 Elixir 中使用 `gen_udp`；请参阅示例 10-6。

```elixir
1   defmodule RawUdpServer do
2     use GenServer
3     require Logger

5     def start_link(opts \\ []) do
6       GenServer.start_link(__MODULE__, :ok, opts)
7     end

9     def init (:ok) do
10       {:ok, _socket} = :gen_udp.open(4242)
11     end

13     def handle_info({:udp, _socket, _ip, _port, data}, state) do
14       Logger.info "Received a message: "  inspect(data)
15       {:noreply, state}
16     end
17   end
示例 10-6.
```

暂时忽略 `RawUdpServer` 是作为 `gen_server` 实现的。第 10 行在端口 4242 上打开了一个 `gen_udp` 服务器。所有发送的消息都由 `handle_info` 处理，并记录到控制台。由于你是从 Elixir 中使用 Erlang 模块，因此需要使用原子 `:gen_udp` 来调用这些函数。

你可以使用示例 10-3 中的客户端进行调用，如示例 10-7 所示。

```erlang
rawudp:client("hi  server",4242).
示例 10-7.
```

在通过 `RawUdpServer.start_link` 启动服务器后，你将得到示例 10-8 中所示的响应。

```
1   iex(1)> RawUdpServer.start_link
2   {:ok, #PID}
3   iex(2)>
4   09:16:02.088 [info]  Received a message: 'hi server'
示例 10-8.
```

还有其他可用的底层服务器，如 `gen_tcp`。它们在某些场景下可能很有用，但大多数时候你会使用更高级别的实现，比如 Cowboy 或 Phoenix，这些将在本章后面进行介绍。

### OTP 服务器

OTP 是 Erlang 系统的核心。它为常用设计提供了概念和通用实现；没有它，Erlang 系统就不会如此易于使用。除了最简单的应用程序外，大多数情况下你都会使用 OTP 概念，但也可以在不用这些概念的情况下进行开发。

Erlang 和 Elixir 拥有自己的标准库，并在此基础上构建了更通用的概念。有六个默认的通用实现，它们都可以在 Erlang 和 Elixir 中使用：

- 通用服务器
- 通用 FSM
- 通用状态机
- 通用事件处理器
- 监督者
- 应用

前五个被称为行为，是 Erlang stdlib 的一部分；应用则定义在 kernel 中。Elixir 有一个 Erlang/OTP 中没有的新通用服务器：`GenStage`。

#### 通用服务器

`通用服务器` 是适用于任何类型服务器的常用行为。在面向对象的世界中，这将是其他服务器的基类，但在 Erlang 中，只有概念被继承，而不是实现。

在上一章讨论 `RawUdpServer` 示例时，你已经接触过 `gen_server` 实现。它展示了一些用于创建通用服务器的可被实现的函数（参见示例 10-6）。在 Elixir 中，并非所有回调都必须使用；如果未实现，则会调用默认实现。在 Erlang 中，最小实现如示例 10-9 所示。

```erlang
1   -module(erlangexamples_server).
2   -behaviour(gen_server).

4   -record(state, { }).
5   -export([ start_link/0,
6             init/1,
7             handle_call/3,
8             handle_cast/2,
9             handle_info/2,
10             terminate/2,
11             code_change/3]).
12   -define(SERVER, ?MODULE).

14   start_link()  ->
15        gen_server:start_link({local, erlangexamples_server}, erlangexamples_server,\
16    [], []).

18   init([]) ->
19       {ok, #state{}}.

21   handle_call({F, A}, _From, State) ->
22     Reply = process_request({F,A}),
23     {reply, Reply, State};
24   handle_call(_Request, _From, State) ->
25     Reply = done,
26     {reply, Reply, State}.

28   handle_cast(_Msg, State) ->
29       {noreply, State}.

31   handle_info(_Info, State) ->
32       {noreply, [1]}.

34   terminate(_Reason, _State) ->
35       ok.

37   code_change(_OldVsn, State, _Extra) ->
38       {ok, State}.
示例 10-9.
```

通用服务器回调：

- `handle_call` - 此函数处理需要返回值的同步调用。
- `handle_cast` - 此函数处理无返回值的异步调用。
- `handle_info` - 除 call 和 cast 之外的所有消息均由该函数处理。
- `init` - 此函数在 `gen_server` 启动后被调用，以允许执行初始化工作。
- `terminate` - 此函数在 `gen_server` 即将终止时调用，以允许执行任何必要的清理工作。
- `code_change` - 此函数与热代码交换有关，并允许在更新期间更新 `gen_server` 的内部状态。
- `format_status` - 此回调不是必须实现的。如果实现，它允许你格式化，例如，以紧凑形式显示内部状态，以便在出现错误或其他状态显示时使用。

启动 `gen_server` 有两种方式：

- `start_link` - 这是启动 `gen_server` 的一个函数。可以直接调用，或者更可能由监督者调用。
- `start` - 启动 `gen_server` 的另一个函数，提供与 `start_link` 相同的参数。

这两个函数的区别在于，`start_link` 在调用者和 `gen_server` 之间创建了一个双向链接，并由监督者使用。在这种情况下，`gen_server` 将由监督者自动停止，或者在 `gen_server` 失败时重新启动。否则，需要由调用者通过调用 `gen_server` 的 `stop` 函数来停止它。

两个启动函数都允许你为 `gen_server` 进程命名。

```elixir
GenServer.start_link( MODULE , :ok, name: name)
示例 10-10.
```

示例 10-10 定义了一个带有本地注册名称的选项键 `name`。

```elixir
GenServer.start_link( MODULE  , :ok, name: {:global, name})
示例 10-11.
```

示例 10-11 定义了一个全局注册的名称。

使用 `gen_server` 的好处是代码结构清晰，开发人员可以清楚地看到实现者的意图。服务器和客户端代码可以放在一个模块中，也可以分开，如果这样有助于理解实现的话。



### [通用有限状态机](https://github.com/erlang/otp/blob/maint/lib/stdlib/src/gen_fsm.erl) ² 与 [通用状态机](https://github.com/erlang/otp/blob/maint-19/lib/stdlib/src/gen_statem.erl) ³

通用状态机行为 `gen_fsm` 已被另一种名为 `gen_statem` 的行为所取代。区别在于，后者在数据类型和事件方面的限制更少。建议新应用使用 `gen_statem`，因此本章不介绍 `gen_fsm`。

![A434453_1_En_10_Figa_HTML.jpg](img/A434453_1_En_10_Figa_HTML.jpg) 要求

请注意，使用 `gen_statem` 至少需要 Erlang/OTP 19.0 和 Elixir 1.3。

DAR 工作流被实现为一个状态机。在 Elixir 中，你可以使用 [GenStateMachine](https://github.com/antipax/gen_state_machine) ⁴ 作为 `gen_statem` 的封装，它添加了默认参数等 Elixir 特性。当然，也可以像示例 10-12 那样直接使用 Erlang 回调。

```
:gen_statem.start_link(name, module, args, options)
示例 10-12.
```

所有 Erlang 的 `gen_statem` 函数都可以通过 `:gen_statem` 来使用。

新的状态机行为有两种回调模式：`state_functions` 类似于旧的 `gen_fsm`，而 `handle_event_function` 是数据类型限制更少的一种模式。第二种模式是 `GenStateMachine` 中的默认模式，但必要时可以在代码中设置回调模式。

与所有 OTP 通用服务器一样，你必须实现某些回调才能使该行为正常工作。此实现使用了 Elixir，因此只需编写你需要的函数；参见示例 10-13。

```
defmodule DARWf do
use GenStateMachine
##### 客户端
def start_link(m) do
GenStateMachine.start_link(DARWf, {DARState.idle, m}, name: DARWf)
end
# ... 已截断
##### 服务器（回调）
def handle_event({:call, from}, :requestreceived, state, msg) do
case DARWorkflowOperations.validate_request msg do
{:ok, res} ->
{:next_state,  DARState.requestvalidated,
%{msg | :state => DARState.requestvalidated, :actiongroups => res},
{:reply, from, %{msg | :state => DARState.requestvalidated, :actiong\
roups => res}}}
{_, err} ->
{:next_state, DARState.errorstate,
%{msg | :state => DARState.errorstate, :comment => err},
{:reply, from, %{msg | :state => DARState.errorstate, :comment => er\
r}}}
end
end
# ... 已截断
def handle_event(event_type, event_content, state, data) do
##### 调用 GenStateMachine 的默认实现
super(event_type, event_content, state, data)
end
end
示例 10-13.
```

该示例仅展示了最重要消息的实现；完整代码将在下一章讨论。

使用 `handle_event_function` 回调模式时，需要实现 `handle_event` 回调。其他在 `gen_server` 部分中描述的回调包括：

*   `init`
*   `terminate`
*   `code_change`

这些回调由 `GenStateMachine` 实现，同时还有一个通用的 `handle_event` 回调，可用作全捕获函数。服务器像 `gen_server` 一样通过 `start_link` 调用。可以设置初始状态，并可选择性地注册本地或全局名称，如示例 10-14 所示。

```
GenStateMachine.start_link(DARWf, {DARState.idle, nil}, name: DARWf)
示例 10-14.
```

### [通用事件处理器](https://github.com/erlang/otp/blob/maint/lib/stdlib/src/gen_event.erl) ⁵

这个通用服务器可能是项目中使用最少的服务器，尽管它在 OTP 中用于处理错误日志和警报。它也可能是最被低估的通用服务器之一。

一个事件处理器实现包含三个部分：

*   事件管理器——这是一个管理所有事件处理器的进程。
*   事件处理器——这是一个用于处理事件的回调模块。
*   事件——任何 Erlang 项都可以作为事件。

回调模块可以动态地在事件管理器中注册和注销。事件处理器本身实现了 `gen_event` 行为，并且必须实现与 `gen_server` 相同的回调。同样，在 Elixir 中，所有回调都有默认实现，如果不需要，则无需实现。

让我们看一个示例。首先是示例 10-15 中的 Erlang 版本。

```
1   -module(eventhandler).
2   -behaviour(gen_event).
3   -export([
4     init/1, terminate/2, handle_info/2,
5     handle_call/2, code_change/3, handle_event/2
6   ]).
7   -record(state, {course = "undefined"}).

9   init([])  ->
10      {ok, #state{} }.

12   handle_info(_Info, State)  ->
13     {ok, State}.

15   handle_call(_Request, State)  ->
16     {ok, not_implemented, State}.

18   handle_event(Event,  S) ->
19     io:format("Old State: ∼p∼n", [S]),
20     io:format("Event: ∼s∼n", [Event]),
21     {ok,  S#state{course=Event}}.

23   code_change(_OldVsn, State, _Extra) ->
24     {ok, State}.

26   terminate(_Arg,  S)  ->
27     io:format("State: ∼p∼n", [S]),
28     io:format("Terminate ∼n"),
29     ok.
示例 10-15.
```

当你运行该示例时，你会得到示例 10-16 中的输出。

```
1   1> {ok, Pid} = gen_event:start().
2     {ok,}
3   2> gen_event:add_handler(Pid, eventhandler, []).
4      ok
5   3> gen_event:notify(Pid, "first").
6     Old State: {state,"undefined"}
7      Event: first
8   4> gen_event:notify(Pid, "main").
9     Old State: {state,"first"}
10      Event: main
11   5> gen_event:notify(Pid, "dessert").
12     Old State: {state,"main"}
13      Event: dessert
14   6> gen_event:delete_handler(Pid, eventhandler, ok).
15     State: {state,"dessert"}
16      Terminate
17   7> gen_event:notify(Pid, []).
18     ok
19   8> gen_event:stop(Pid).
20     ok
21   9> gen_event:notify(Pid, []).
22     ok
23   10> gen_event:sync_notify(Pid, []).
24     ** exception exit: noproc
25        in function gen:do_call/4 (gen.erl, line 177)
26        in call from gen_event:rpc/2 (gen_event.erl, line 197)
示例 10-16.
```

在 Elixir 中实现的相同功能，由于默认实现的存在，代码更少，且 Elixir 版本的输出结果相同，只是语法有所不同。参见示例 10-17。

```
1   iex(1)> {:ok, pid} = GenEvent.start_link([])
2   {:ok, #PID}
3   iex(2)> GenEvent.add_handler(pid, GenEventExample, [])
4   :ok
5   iex(3)> GenEvent.notify(pid, "first")
6   Event: first
7   :ok
8   Old State: []
9   iex(4)> GenEvent.notify(pid, "main")
10   Event: main
11   :ok
12   Old State: "first"
13   iex(5)> GenEvent.notify(pid, "dessert")
14   Event: dessert
15   :ok
16   Old State: "main"
17   iex(6)>  GenEvent.remove_handler(pid,GenEventExample,:ok)
18   :ok
19   iex(7)> GenEvent.notify(pid, "")
20   :ok
21   iex(8)> GenEvent.stop pid
22   :ok
23   iex(9)> GenEvent.notify(pid, "")
24   :ok
25   iex(10)> GenEvent.sync_notify(pid, "")
26   ** (exit) no process
27       (stdlib) gen.erl:177: :gen.do_call/4
28       (elixir) lib/gen_event.ex:635: GenEvent.rpc/2
示例 10-17.
```



在第一行和第三行，你创建了事件管理器并将事件处理器添加到管理器进程中。随后你调用了管理器的 `notify` 函数，该函数会转而调用处理器的 `handle_event` 函数。如果你添加了多个处理器，它们都会被调用。你的处理器会更新内部状态，并将发送的事件项打印到控制台。

通过调用 `delete_handler`（Erlang）或 `remove_handler`（Elixir），你可以从管理器中注销事件处理器。有趣的是，后续对管理器的 `notify` 函数的调用并不会返回任何关于实际上没有附加处理器的通知。即使你停止了管理器（例如，在 Elixir 示例的第 21 行），调用 `notify` 时也不会出错。原因在于该函数是异步的，被调用后立即返回。`ok` 更像是对函数已被调用的确认。只有同步的 `sync_notify` 函数会按预期返回错误。

`gen_event` 存在一个问题：所有处理器都在事件管理器的进程中运行。这意味着无法利用并发特性，并且 `gen_server` 比 `gen_event` 更适合用于即席事件管理，而非长期运行的进程。Elixir 的 `GenStage`（请参阅本章后面的描述）可用于实现这些长期运行的事件处理进程。

#### 监督者

Erlang/OTP 中两个最重要的概念是容错和监督者。

创建应用时，你希望将它们放入监督者树中，以确保应用节点在发生故障时能被重启。示例 10-18 展示了一个简单的监督者。

```
1   defmodule DARDataStore do
2     use Supervisor

4     def start_link(name) do
5       Supervisor.start_link(__MODULE__, [], name: {:global, name})
6     end

8     def init(_opts) do
9       children = [
10         worker(DARMetaData, [DARMetaData]),
11         worker(DARGfs, [DARGfs])
12       ]
13       supervise children, strategy: :one_for_one
14     end
15   end
示例 10-18.
```

监督者是一种行为模式，本例实现了监督者所需的所有函数。`start_link` 函数启动监督者服务器并为其指定一个全局名称。名称值由调用者在参数中提供。请参见示例 10-19。

```
1   Supervisor.start_link(__MODULE__, [], name: {:global, name})
示例 10-19.
```

`init` 函数定义了监督者应监控的子进程；请参见示例 10-20。

```
1   children = [
2     worker(DARMetaData, [DARMetaData]),
3     worker(DARGfs, [DARGfs])
4   ]
5   supervise children, strategy: :one_for_one
示例 10-20.
```

在第 5 行，你定义了监督者策略。有几种策略可供选择。其中最重要的是：

*   `one_for_one` - 发生故障的子进程会被重启。
*   `one_for_all` - 所有定义的子进程都会被重启。

使用哪种监督者策略取决于所实现的功能。在你的示例中，子进程相互独立，因此一个子进程发生故障不会影响其他子进程。

#### 应用

应用行为模式定义了在 Erlang 和 Elixir 中运行代码的基本结构，几乎等同于可执行文件。Rebar3 和 Mix 都会创建应用骨架。示例 10-21 展示了来自 `erlangexamples` 的代码；稍后你将看到 `elixirexamples` 的代码。

```
1   -module(erlangexamples_app).
2   -behaviour(application).

4   -export([ start/2,
5               stop/1
6            ]).

8   start(_StartType,  _StartArgs)  ->
9       erlangexamples_sup:start_link().

11   stop(_State) ->
12       ok.
示例 10-21.
```

Rebar3 默认会创建一个监督者，并在 `start` 函数中调用它。这是一个最小化的实现，Application 模块还导出了更多函数，例如 `which_applications`，该函数可在 Erlang shell 中使用。请参见示例 10-22。

```
application:which_applications().
示例 10-22.
```

有关展示所有正在运行应用的 Elixir 代码，请参见示例 10-23。

```
:application.which_applications
示例 10-23.
```

要展示所有已加载的应用，请使用 `loaded_applications` 函数。

其他函数可以操作环境、加载应用甚至权限。其中一个有趣的回调函数是 `config_change`，它允许你在代码变更时修改现有参数的值、添加带默认值的新参数，或删除参数。当然，如果你不谨慎，有足够的选项可以让应用完全无法使用。

Mix 在创建应用时不会隐式声明行为模式，但可以在 `mix.exs` 文件中更改应用设置（如名称）。无论采用何种创建方法和语言，在编译期间都会生成一个 `.app` 文件。它是应用规范，供虚拟机在启动或创建启动脚本时使用。请参见示例 10-24。

```
1   {application,elixirexamples,
2                [{registered,[]},
3                 {description,"elixirexamples"},
4                 {vsn,"1.0.0"},
5                 {modules,['Elixir .Assignment','Elixir.BeefStewB',
6                           'Elixir .BeefStewM','Elixir.CalendarExamples',
7                           'Elixir .ClosuresExample','Elixir.Conditionals',
8                           'Elixir .ContinuationPassing','Elixir.Currying',
9                           'Elixir .Documentrecord','Elixir.HigherOrderFunctions',
10                           'Elixir .Json','Elixir.KeywordLists',
11                           'Elixir .ListExample','Elixir.Macros','Elixir.Maps',
12                           'Elixir .Printer','Elixir.Protocols',
13                           'Elixir .Protocols.Stew','Elixir.Protocols.Stew.Any',
14                           'Elixir .Protocols.Stew.Stewtype','Elixir.RawUdp',
15                           'Elixir .RawUdpServer','Elixir.RawUdpSupervisor',
16                           'Elixir .RecipeMixins','Elixir.Records',
17                           'Elixir .Specifications','Elixir.StewProtocol',
18                           'Elixir .Stewtype','Elixir.TimexExamples',
19                           'Elixir .VegStewB','Elixir.VegStewM']},
20                 {applications,[kernel,stdlib,elixir,logger,timex]}]}.
示例 10-24.
```

这是 `elixirexamples` 应用的规范，其中重要的键如下：

*   `modules` 定义了应用中所有的模块。在你的示例中，它们都是 Elixir 模块，因此带有前缀“Elixir.”。
*   `applications` 列出了在指定应用之前必须加载的所有应用。该列表与 `mix.exs` 中的定义相对应，并默认添加了像 Elixir 这样的重要应用。请参见示例 10-25。


```elixir
1   def application do
2     [
3            applications: [:logger, :timex]
4   ]
5   end
```

示例 10-25.

如果你在 Elixir 中使用受监管的应用程序，就必须像在 Erlang 中一样实现 `start` 回调；参见示例 10-26。

```elixir
1   defmodule DarApi do
2     use Application
4     def start(_type, _args) do
5       import Supervisor.Spec
6       children = [
7         supervisor(DarApi.Repo, []),
8       ]
9       opts = [strategy: :one_for_one, name: DarApi.Supervisor]
10       Supervisor.start_link(children, opts)
11     end
12   end
```

示例 10-26.

其他回调无需实现；你可以使用默认实现。

`Application` 是 Erlang 和 Elixir 中项目的基础。例如，`Kernel` 和 `Stdlib` 就是应用程序：前者包含进程，后者则不包含。无论你创建什么项目，大多数情况下，你都会在项目中实现应用程序行为。

### [GenStage](https://github.com/elixir-lang/gen_stage) ⁸

2016 年，Elixir 发布了 `GenStage` 的预发行版本。这是一种秉承 OTP 精神的通用行为，但与 Erlang 的实现没有直接关系。本质上，它是生产和消费数据的一种抽象。数据可以来自文件、网络服务、数据库，或者仅仅是直接调用。

`GenStage` 提供了并发和监管机制，以超越与 `GenStage` 相关的 `gen_event` 行为所能达到的水平。此外，在 `GenStage` 之上还实现了 `Flow` 模块，以简化对集合的操作。

以下示例使用的是 `GenStage` 0.5 版本（2016 年 8 月），所有模块都在 `Experimental` 命名空间下。请注意，以下代码示例可能会因版本不同而失效。

`GenStage` 服务器实际上是一个 `GenServer`，它提供了所有默认回调的默认实现，但额外定义了两个回调：

*   `handle_demand` - 生产者必须实现此回调，以响应对消费者的需求。
*   `handle_events` - 消费者必须实现此回调，以处理从生产者接收到的事件。

事件是一个有效的 Elixir 项，因此基本上可以是任何适合用例的数据。

示例 10-27 直接取自文档，仅做了微小改动。它的行为类似于 `GenEvent` 服务器，但可以实现额外的功能。`Manager` 是一个生产者，它有一个 `dispatch_events` 函数，用于处理事件队列，直到有需求为止，也就是说，直到有消费者订阅该生产者并请求发送一个事件。

```elixir
1   alias Experimental.GenStage
3   defmodule EventManager do
4     use GenStage
6     def start_link() do
7       GenStage.start_link(__MODULE__, :ok, name: __MODULE__)
8     end
10     def async_notify(event, timeout \\ 5000) do
11       GenStage.call(__MODULE__, {:notify, event}, timeout)
12     end
14   def sync_notify(event, timeout \\ 5000) do
15     GenStage.call(__MODULE__, {:notify, event}, timeout)
16   end
18     def init(:ok) do
19        {:producer, {:queue.new, 0}, dispatcher: GenStage.BroadcastDispatcher}
20     end
22     def handle_call({:notify, event}, from, {queue, demand}) do
23       dispatch_events(:queue.in({from, event}, queue), demand, [])
24     end
26     def  handle_demand(incoming_demand,  {queue,  demand})  do
27       dispatch_events(queue, incoming_demand + demand, [])
28     end
30     defp dispatch_events(queue, demand, events) do
31       with d when d > 0  {:noreply, Enum.reverse(events), {queue, demand}}
38       end
39     end
40   end
```

示例 10-27.

处理器是一个消费者，并在 `init` 函数中订阅了管理器。参见示例 10-28。

```elixir
1   alias Experimental.GenStage
3   defmodule EventHandler do
4     use GenStage
6     def start_link() do
7       GenStage.start_link(__MODULE__, :ok)
8     end
10     def init(:ok) do
11       {:consumer, :ok, subscribe_to: [EventManager]}
12     end
14     def handle_events(event, _from, state) do
15       IO.inspect event
16       {:noreply, [], event}
17     end
18   end
```

示例 10-28.

当你同时运行管理器和处理器时，会得到示例 10-29 中的输出。

```elixir
1   iex(1)> alias Experimental.GenStage
2   Experimental.GenStage
3   iex(2)> {:ok, manager} = EventManager.start_link
4   {:ok, #PID}
5   iex(3)> {:ok, handler} = EventHandler.start_link
6   {:ok, #PID}
7   iex(5)> GenStage.sync_notify manager,"first course"
8   :ok
9   ["first course"]
```

示例 10-29.

在第 7 行，你调用了一个 `GenStage` 函数，向管理器发送一个事件，以触发事件的处理并将其广播给订阅者。

除了消费者和生产者之外，还有一种角色是兼具生产者和消费者双重身份的。对于下一个示例，假设你有一家意大利餐厅，设有厨房、服务人员以及等待披萨、意大利面或沙拉的顾客。厨房是生产者，服务人员（从厨房角度）是消费者，（在服务顾客时）又是生产者。参见示例 10-30。

```elixir
1   alias Experimental.GenStage
3   defmodule  Kitchen  do
4     use GenStage
6     def init({maxpizza,maxpasta,maxsalad}) do
7       {:producer, {maxpizza,maxpasta,maxsalad}}
8     end
10     def handle_demand(demand, {maxpizza,maxpasta,maxsalad}) do
11       {event,state} = case demand do
12         :pizza  -> {:servepizza,{maxpizza-1,maxpasta,maxsalad}}
13         :pasta -> {:servepasta,{maxpizza,maxpasta-1,maxsalad}}
14         :salad -> {:servesalad,{maxpizza,maxpasta,maxsalad-1}}
15          _ -> {:nothingtoserve, {maxpizza,maxpasta,maxsalad}}
16       end
17       {:noreply, [event], state}
18      end
19   end
21   defmodule Service do
22     use GenStage
24     def init(state \\ :idle) do
25       {:producer_consumer, state}
26     end
28     def handle_events(event, _from, state) do
29       event = case event do
30         :servepizza  -> :pizzaserved
31         :servepasta -> :pastaserved
32         :servesalad -> :saladserved
33         _  ->  :nothingserved
34       end
35       {:noreply, [event], state}
36     end
37   end
```

示例 10-30.

顾客只是消费者，在收到订单初始化后，就只是坐着等待。参见示例 10-31。

```elixir
1   alias Experimental.GenStage
3   defmodule Patron do
4     use GenStage
6     def init(order) do
7       {:consumer, order}
8     end
10     def handle_events(event, _from, order) do
11       IO.inspect(event)
12       IO.inspect(order)
13       Process.sleep(1000)
14       {:noreply, [], order}
15     end
16   end
```

示例 10-31.

运行这段代码会产生示例 10-32 中的输出。

```elixir
1   iex(1)> alias Experimental.GenStage
2      Experimental.GenStage
3   iex(2)> {:ok, kitchen} = GenStage.start_link(Kitchen, {10,10,10})
4      {:ok, #PID}
5   iex(3)> {:ok, service1} = GenStage.start_link(Service, :idle)
6      {:ok, #PID}
7   iex(4)> {:ok, patron1} = GenStage.start_link(Patron, 1000)
8      {:ok, #PID}
9   iex(5)>  GenStage.sync_subscribe(service1, to: kitchen)
10      {:ok, #Reference}
11   iex(6)> GenStage.sync_subscribe(patron1, to: service1)
12      {:ok, #Reference}
13      [:nothingtoserve]
```

示例 10-32.

你可以在运行时通过同步链接订阅厨房和服务。名称 `service1` 和 `patron1` 表示你可以有多个服务人员和顾客。厨房始终只会有一个，但你可以有更多的服务人员，并且（希望餐厅如此）更多的顾客。

`GenStage` 仍处于开发的早期“阶段”，因此此处描述的功能可能（并且很可能会）发生变化。未来，你也会看到可以用 `GenStage` 解决哪些用例。

好的，作为一名高级文档工程师和翻译员，我将严格遵守您的格式要求，为您进行翻译。

译文如下：


### Erlang 与 Cowboy

在设计 Erlang 时，它需要满足底层网络通信的需求。几个通用服务器（你在上面的例子中已经看到过一些）让我们能够实现这些底层通信需求。在过去的 10-15 年里，位于 [OSI 模型](https://en.wikipedia.org/wiki/OSI_model) ⁹ 更高层上的 HTTP 协议，对于网络化实现来说一直很重要。

Erlang 已经见证并仍在见证着 Web 服务器实现的发展，例如 [Elli](https://github.com/knutin/elli) ¹⁰ 或 [Chatterbox](https://github.com/joedevivo/chatterbox) ¹¹，但最著名的无疑是 [Cowboy](https://github.com/ninenines/cowboy) ¹²。

DarApi 的第一个版本是使用 Erlang 和 Cowboy 实现的。第一步，一如既往，是在 `rebar.config` 中定义依赖项。参见示例 10-33。

```
1   {erl_opts, [debug_info]}.
2   {deps, [
3     {cowboy, {git, "git://github.com/ninenines/cowboy.git", {tag, "1.0.4"}}},
4     {lager, {git, "git://github.com/basho/lager.git", {tag, "2.2.2"}}},
5     uuid,
6     jsone,
7     daractors
8   ]}

10   {relx, [{release, { darapi, "0.1.0" },
11           [
12            lager,
13            cowboy,
14            jsone,
15            uuid,
16            darapi,
17            sasl,
18            daractors]},
19          {sys_config, "./config/sys.config"},
20          {vm_args, "./config/vm.args"},
21          {dev_mode, true},
22          {include_erts, false},
23          {extended_start_script, true}]
24   }.

26   {profiles, [{prod, [{relx, [{dev_mode, false},
27                               {include_erts, true}]}]
28              }]
29   }.
示例 10-33.
```

你将版本 1.0.4 定义为依赖项。新版 2 的开发工作也在进行中，但那是一个预览版，我在让它正常工作时遇到了一些麻烦。一些函数签名发生了变化，而且几乎所有的示例都是针对版本 1 的。

在第 12 行及之后，你定义了需要加载的模块。DarApi 的 Web 服务器实现使用 `Lager` 来记录 `Cowboy` 和其他模块的日志，因此你需要先加载它们才能访问。

API 服务器是作为一个调用 `Cowboy` 并拥有一个监督者的应用程序来实现的。示例 10-34 展示了 `darapi_app` 模块。

```
1   -module(darapi_app).
2   -behaviour(application).
3   -export([start/2
4             ,stop/1]).
5   -define(
6      ROUTES,
7      [
8         {"/api/assets", darapi_handler_assets, []},
9         {"/api/assets/:id/text", darapi_handler_assets, []},
10         {"/api/assets/:id/images", darapi_handler_assets, []},
11         {"/api/assets/:id/images/:imgid", darapi_handler_assets, []},
12         {"/api/assets/:id", darapi_handler_assets, []},
13         {"/test", darapi_handler_testpage, []},
14         {'_', darapi_handler_home, []}
15      ]
16   ).

18   start(_Type, _Args) ->
19     Dispatch = cowboy_router:compile([{'_', ?ROUTES}]),
20     {ok, _} =  cowboy:start_http(
21                  http,
22                  100,
23                  [{port,  8402}],
24                  [{env,  [{dispatch,  Dispatch}]}]
25                ),
26   darapi_sup:start_link().

28   stop(_State) ->
29       ok.
示例 10-34.
```

第 5-16 行定义了一个用于路由的宏。路由是一个元组列表，定义了路径及其对应的处理器。这个示例包含了几条用于 API 的路由、一条用于测试页面的路由，以及一条“全匹配”路由。

一条路由是一个包含三个元素的元组；参见示例 10-35。

-   第一个元素是一个字符串，表示路由的 URL。其中的 `:id` 片段意味着在运行时将会发生到一个变量的绑定，并且可以获取其值。
-   第二个元素是处理器名称，以原子（atom）的形式表示。
-   第三个元素是一个选项列表。稍后你会看到它的用法。

```
{"/api/assets/:id/text", darapi_handler_assets, []}
示例 10-35.
```

在启动服务器之前，你需要准备好路由；参见示例 10-36。

```
Dispatch = cowboy_router:compile([{'_', ?ROUTES}])
示例 10-36.
```

这个编译过程会创建一个包含内部格式路由的列表；参见示例 10-37。

```
1   % {"/test", darapi_handler_testpage, []}
2   {[>],[],darapi_handler_testpage,[{test,true}]}
示例 10-37.
```

然后你就可以启动服务器了；参见示例 10-38。

```
1   {ok, _} = cowboy:start_http(
2               http,
3               100,
4               [{port,  8402}],
5               [{env,  [{dispatch,  Dispatch}]}]
6             )
示例 10-38.
```

第 3 行定义了一个连接上的最大请求数。先前编译好的路由在第 5 行被注入到服务器环境中。当然，第 4 行的端口可以来自环境变量或任何其他配置。一旦这条语句成功返回，你就可以从浏览器通过 8402 端口调用 URL 了。

“全匹配”路由会导向 `darapi_handler_home` 处理器；参见示例 10-39。

```
1   -module(darapi_handler_home).

3   -export([init/3]).
4   -export([handle/2]).
5   -export([terminate/3]).

7   init(_Type, Req, []) ->
8            {ok, Req, undefined}.

10   handle(Req, State) ->
11     {ok, Body} = homepage_dtl:render([]),
12     Headers = [{>, >}],
13     {ok, Reply} = cowboy_req:reply(200, Headers, Body, Req),
14     {ok, Reply, State}.

16   terminate(_Reason, _Req, _State)  ->
17     ok.
示例 10-39.
```

`init` 函数在初始化时被调用，在这个示例中没有做任何事情。`handle` 函数更有趣一些。通常，它定义了页面头部和正文、设置 HTTP 返回码，并调用 Cowboy 的 `reply` 函数。

同样有趣的还有第 11 行，它使用了一个名为 [Erlydtl](https://github.com/erlydtl/erlydtl) ¹³ 的模板系统来获取正文的标记；参见示例 10-40。

```
{ok, Body} = homepage_dtl:render([])
示例 10-40.
```

这些模板位于 `templates` 文件夹中，文件后缀为 `.dtl`。主页的标记很简单，就是纯 HTML；参见示例 10-41。

```

3       DAR  API

示例 10-41.
```

Erlydtl 使用的模板采用 [Django 模板语法](https://docs.djangoproject.com/en/1.9/topics/templates/#the-django-template-language) ¹⁴，可以在运行时绑定变量。

测试页面的模板就用到了这个功能；参见示例 10-42。

```

3       Test: {{ test }}

示例 10-42.
```

这里的 `{{ test }}` 表示模板在渲染时需要一个名为 `test` 的变量。在这种情况下，渲染的代码行如示例 10-43 所示。

```
{ok, B} = testpage_dtl:render([{test, io_lib:format("∼p", [Test])}])
示例 10-43.
```

`render` 函数接收一个元组列表，这些元组是变量名（原子）和值的键值对。示例中的 `Test` 是一个原子，用来指示要运行哪个测试。

模板在使用前需要先编译。这就是模块名 `testpage_dtl` 的由来。编译可以在 Makefile 中完成，也可以在代码中完成。示例 10-44 中的代码行编译了测试页面模板。

```
erlydtl:compile_file("templates/testpage.dtl", testpage_dtl).
示例 10-44.
```



文件 `templates/testpage.dtl` 被获取，并被指示创建 `testpage_dtl`。

模板将静态标记与在运行时处理的变量相结合。这些变量可以从处理程序传递，并且可能源自用户输入或数据存储等其他来源。

在 `Cowboy` 中，您可以像在其他 Web 服务器中一样，从请求中获取动态输入，但您也可以从路由定义中向处理程序发送硬编码选项。

#### 路由选项

在示例 [10-45] 中，路由定义中的这一行为测试页面处理程序设置了一个选项。键是原子 `testmode`，值是另一个原子，名称为 `get_apiassets`。

```
{"/test", darapi_handler_testpage, [{testmode,get_apiassets}]}
```

函数 `init` 将选项作为第三个参数传入。参见示例 [10-46]。

```
1   -record(state,  {
2        testmode :: get_apiassets | post_apiassets
3   }).

5   init(_Type, Req, Opts)  ->
6     {_, Testmode} = lists:keyfind(testmode, 1, Opts),
7     {ok, Req, #state{testmode=Testmode}}.

9   handle(Req, State=#state{testmode=Testmode}) ->
10     lager:info("test_response state: ∼p∼n", [lager:pr(Testmode, ?MODULE)]),
11     Body = test_response(Testmode),
12     {ok, Reply, State}.
```

您定义一个名为 `state` 的记录，其中包含一个字段 `testmode`。在 `init` 中，您首先从 `Opts` 列表中获取 `testmode` 的值，然后创建一个状态记录。`State` 被传递给处理程序调用，然后可以使用。在此示例中，`testmode` 变量被传递给函数 `test_response`，该函数根据 `testmode` 的值创建 markdown。

这个键值对是在编译时给定的。您可以使用以下方法之一进行更改，以在运行时定义变量。

#### 查询字符串

查询字符串可用于将变量传递给服务器。例如，您可以使用示例 [10-47] 中显示的 URL 调用服务器。

```
/test?testmode=post_apiassets
```

查询字符串键 `testmode` 将覆盖默认值。使用 `cowboy_req:qs_val` 您可以检索一个键的值。如果该键不存在，则返回 `undefined`。

您必须更改处理代码以能够处理不同的值；参见示例 [10-48]。

```
1   {Tqs, _} = cowboy_req:qs_val(<<>>, Req),
2   Body  =
3     case Tqs of
4       undefined -> test_response(Testmode);
5       <<>> -> test_response(Testmode);
6       _ -> test_response(list_to_atom(binary_to_list(Tqs)))
7   end.
```

根据查询字符串的值，使用不同的参数调用函数 `test_response`。您可以像示例 [10-49] 中那样，以列表形式检索所有查询字符串。

```
1   %  /test?testmode=get_apiassets&paged=true&page=2
2   {AllValues, _} = cowboy_req:qs_vals(Req).
3   %  [
4   %  {<<>>,<<>>},
5   %  {<<>>,<<>>},
6   %  {<<>>,<<>>}
7   %  ]
```

当您调用函数 `cowboy_req:qs_vals` 时，第 1 行的查询字符串将返回第 3-7 行的列表。列表中的所有元素（键或值）都是二进制列表，因此需要将它们转换为更有意义的内容。参见示例 [10-50]。

```
1   1> jsone:encode([{<<>>,<<>>},
2                    {<<>>,<<>>},
3                    {<<>>,<<>>}]).

5   >
```

您将返回的查询字符串键值对列表转换为 JSON，然后可以将其发送给其他可以直接处理 JSON 的函数。

#### 请求体数据

在内容类型为 `application/x-www-form-urlencoded` 的请求体中的数据，可以使用 `body_qs` 读取，如示例 [10-51] 所示。

```
1   {ok, B, Req2} = cowboy_req:body_qs(Req),
2   {_, K} = lists:keyfind(k, 1, B).
```

第 2 行试图在返回的请求体值 `B` 的元组中查找键 `k`。该值将在 `K` 中。

#### HTTP 动词

您已经定义了路由和处理程序，并且知道如何从查询字符串或请求体中检索数据。剩下的就是为发送的不同 HTTP 动词定义代码。

一种方法是在处理程序中检查请求的方法；参见示例 [10-52]。

```
1   {Method, Req2} = cowboy_req:method(Req),
2       case Method of
3           <<>> ->
4               %  ...
5           <<>> ->
6               %  ...
7          _  ->
8               %  ...
9       end.
```

对于 REST 服务，更好的解决方案是使用 Cowboy 函数来定义方法；参见示例 [10-53]。

```
1   allowed_methods(Req, State) ->
2     {[<<>>, <<>>], Req, State}.

4   content_types_accepted(Req, State) ->
5       {[{{<<>>, <<>>, []}, post_handler}], Req, State}.

7   content_types_provided(Req, State)  ->
8            {[
9                    {<<>>, get_handler}
10            ], Req, State}.
```

该代码定义了处理程序接受 JSON 请求并同时提供 JSON 响应。为此，它定义了一个 `post_handler` 和一个 `get_handler`（两者均未在代码清单中列出）。

`Cowboy` 不仅对 `Erlang` 有影响，而且作为 Web 框架 `Phoenix` 的基础，也对 `Elixir` 有影响。幸运的是，后者使得实现路由和处理程序变得稍微容易一些。



### Elixir 和 Phoenix

[Phoenix](http://www.phoenixframework.org/) 是一个基于 Elixir 的 Web 框架，它不仅在社区中得到广泛应用，也吸引了许多开发者加入其中。与 Elixir 本身一样，Phoenix 也在不断演进，为其框架引入新功能。Phoenix 是一个现代化的 Web 框架，让构建 API 和 Web 应用程序变得轻松。它使用 Elixir 构建，并被普遍用于支持处理[非常庞大](http://www.phoenixframework.org/blog/the-road-to-2-million-websocket-connections)的[并发用户数量](http://www.phoenixframework.org/blog/the-road-to-2-million-websocket-connections)。

一旦在你的机器上安装了 Phoenix，你就有了 Mix 中的一个新任务，用于创建 Phoenix 应用程序骨架。该任务的帮助页面会显示其选项，请参见示例 10-54。

```
mix help phoenix.new

选项

  --app - OTP 应用程序的名称
  --module - 生成骨架中基础模块的名称
  --database - 为 ecto 指定数据库适配器。可选值包括
    postgres，mysql，mssql，sqlite 或 mongodb。默认为 postgres
  --no-brunch - 不生成用于静态资源构建的 brunch 文件。
    选择此选项时，如果需要构建 HTML 应用，则需要手动处理 JavaScript 依赖
  --no-ecto - 不为模型层生成 ecto 文件
  --no-html - 不生成 HTML 视图
  --binary-id - 在 ecto 模型中使用 binary_id 作为主键类型
```

在 Mix 识别 Phoenix 任务之前，你需要将 Phoenix 安装到 Mix 归档中：`mix archive.install https://github.com/phoenixframework/archives/raw/master/phoenix_new.ez`。这些文件将根据你的操作系统，安装到 `/.mix/archives` 或类似的文件夹中。

你可以使用以下命令创建一个新应用程序，为其传递一个名称和选项 `binary_id`，以便为你的数据库表创建 GUID；参见示例 10-55。

```
mix phoenix.new phoenixskeleton --binary-id
```

输出显示了创建的内容（这是一个很长的列表，此处未打印）以及现在需要做什么；参见示例 10-56。

```
我们已准备就绪！运行你的 Phoenix 应用程序：

    $ cd phoenixskeleton
    $ mix phoenix.server

你也可以在 IEx（交互式 Elixir）中运行你的应用程序：

    $ iex -S mix phoenix.server

在继续之前，请在 config/dev.exs 中配置你的数据库，并运行：

    $ mix ecto.create
```

在撰写本文时，并非所有适配器都已更新到最新版本以兼容最新的 Ecto 版本。任务 `phoenix.new` 会为任何数据库适配器创建骨架，但你应该查看 Ecto 的 GitHub 页面，以确认哪些适配器能与最新版本正常工作。

创建新 Phoenix 应用程序的过程简单明了且解释详尽，因此让我们转向使用 Phoenix 的 DARApi，来查看一个超越基础骨架的应用程序示例。

Phoenix 基于一个受监管的应用程序，该程序使用 Cowboy 作为 Web 服务器，并使用 [plug](https://github.com/elixir-lang/plug) 来组成模块。它默认支持 Web 套接字，并通过频道和一个发布-订阅模块 `Phoenix.PubSub` 对其进行泛化，该模块可用于与第三方服务或 Elixir GenServer 通信。

示例 10-57 中的代码展示了 DarApi 应用程序模块。

```
defmodule DarApi do
  use Application

  def start(_type, _args) do
    import Supervisor.Spec
    children = [
      supervisor(DarApi.Endpoint, []),
      worker(DARRouter, [DARRouter])
    ]
    opts = [strategy: :one_for_one, name: DarApi.Supervisor]
    Supervisor.start_link(children, opts)
  end

  def config_change(changed, _new, removed) do
    DarApi.Endpoint.config_change(changed, removed)
    :ok
  end
end
```

`start` 函数定义了需要被监管的子进程并启动了监管者。在 Phoenix 中，这是一个监管者树，因为端点监管者被定义为一个子进程。通常，你可能会在这里定义仓库监管者子进程，但你并没有直接从 Web 服务器使用数据库。你向定义中添加了一个工作子进程 `DARRouter`，它负责处理传入的消息并调用工作流。其余代码则使用默认选项启动监管者。

当你的端点收到一个请求时，它需要知道该请求是否有效，以及该 URL 是否被定义为有效路由。为此，它使用了定义在 `router.ex` 中的 `DarApi.Router`；参见示例 10-58。

```
defmodule DarApi.Router do
  use DarApi.Web, :router

  pipeline :browser do
    plug :accepts, ["html"]
    plug :fetch_session
    plug :fetch_flash
    plug :protect_from_forgery
    plug :put_secure_browser_headers
  end

  pipeline :api do
    plug :accepts, ["json"]
  end

  scope "/", DarApi do
    pipe_through :browser # 使用默认的浏览器栈
    get "/", PageController, :index
  end

  scope "/api", DarApi do
    pipe_through :api
    resources "/assets", ApiController, except: [:new, :edit, :update, :delete]
    get "/assets/:id/text", ApiController, :get_text_for_id
    get "/assets/:id/images", ApiController, :get_images_for_id
    post "/assets/:id/text/:textid", ApiController, :update_text_for_id
    post "/assets/:id/image/:imageid", ApiController, :update_image_for_id
    post "/assets/:id/text", ApiController, :post_text_for_id
    post "/assets/:id/image", ApiController, :post_image_for_id
    get "/assets/:id/document", ApiController, :get_document_for_id
  end
end
```

这段代码展示了 plug 的用法。它从 Cowboy 获取当前连接，并用该连接及任何参数调用指定的函数或模块。在示例中，管道 `browser` 定义了以 `"html"` 为参数调用 `accepts`，然后调用不带参数的 `fetch_session`，依此类推。

在端点处理请求之前，它会查找一个有效的路由。该示例定义了两种作用域，类似于基础链接前缀，分别用于根路径 `/` 和 `/api`。作用域指定了应该使用哪个管道以及哪些 HTTP 动词绑定到哪些 URL 和控制器。参见图 10-2。

![Phoenix 路由器](img/A434453_1_En_10_Fig2_HTML.jpg)

在这个示例中，根 URL（作用域 `/`）只有一个用来展示的页面 `index`，并使用浏览器管道。作用域 `/api` 使用 API 管道，并定义了本章开头所述的几个路由。除了第一个使用了特殊动词 `resources` 的路由外，其他路由的意义都很明确。要查看运行时将创建哪些路由，你可以使用 Mix 中的一个辅助任务；参见示例 10-59。


```text
`mix phoenix.routes`的输出如下：

```
1   $  mix phoenix.routes
2   page_path  GET   /                               DarApi .PageController :index
3    api_path  GET   /api/assets                     DarApi .ApiController  :index
4    api_path  GET   /api/assets/:id                 DarApi .ApiController :show
5    api_path  POST  /api/assets                     DarApi .ApiController :create
6    api_path  GET   /api/assets/:id/text            DarApi .ApiController
7                                                       :get_text_for_id
8    api_path  GET   /api/assets/:id/images          DarApi .ApiController
9                                                       :get_images_for_id
10    api_path  POST  /api/assets/:id/text/:textid    DarApi .ApiController
11                                                       :update_text_for_id
12    api_path  POST  /api/assets/:id/image/:imageid  DarApi .ApiController
13                                                       :update_image_for_id
14    api_path  POST  /api/assets/:id/text            DarApi .ApiController
15                                                       :post_text_for_id
16    api_path  POST  /api/assets/:id/image           DarApi .ApiController
17                                                       :post_image_for_id
18    api_path  GET   /api/assets/:id/document        DarApi .ApiController
19                                                       :get_document_for_id
```

第 3 至 5 行展示了您使用`resource`定义的路由对应的 REST 路由。两个`GET`路由用于显示所有资产和按 ID 过滤的一个资产，一个`POST`路由用于创建资产。路由定义中的`except: [:new,:edit, :update, :delete]`阻止了`PUT`、`PATCH`、`DELETE`路由以及 URL 中包含`edit`和`new`的路由的创建。

一旦路由被验证，相应的控制器将被调用。根据路由器定义，索引页面的控制器是`PageController`。参见示例 10-60。

```elixir
defmodule DarApi .PageController do
  use DarApi .Web, :controller

  def index(conn, _params) do
    render conn, "index.html"
  end
end
```

这是显示仅包含静态文本页面的最小代码，如图 10-3 所示。

![A434453_1_En_10_Fig3_HTML.jpg](img/A434453_1_En_10_Fig3_HTML.jpg)

**图 10-3.** 索引页面

当控制器函数`index`（路由定义中的`#index`原子）被调用时，它只调用`render`函数，并以页面名称`index.html`作为参数，除了连接参数。渲染函数会查找由`Phoenix.new`任务创建的`templates`文件夹，并在`page`文件夹中查找模板`index.html.eex`（`page`是`PageController`去掉“Controller”后的文件夹名）。参见示例 10-61。

```html
<!-- 示例 10-61 的内容，原文未完整给出 -->
```

这是索引页面的所有标记；页面的其余部分来自`templates/layout`文件夹中的`app.html.eex`文件。该文件的重要标记如示例 10-62 所示。

```html
<!-- 示例 10-62 的内容，原文未完整给出 -->
```

它调用内部`render`函数，并传递视图和模块的参数，然后显示页面，如图 10-3 所示。

![A434453_1_En_10_Figd_HTML.jpg](img/A434453_1_En_10_Figd_HTML.jpg)

### Phoenix 生成器

与其他 Web 框架一样，Phoenix 提供了几个生成器，用于创建模型或带有控制器和视图的 HTML 资源。它还可以为 JSON 资源创建模型。所有生成器都是以`phoenix.gen`开头的`mix`任务，在将 Phoenix 作为依赖项的项目中，可以通过`mix help`显示它们的信息。

研究生成的代码并尝试在不使用生成器的情况下添加特性，以了解底层架构是有意义的。

其他 Web 框架的用户对“约定优于配置”会有相似的体验。Phoenix 使用的模板引擎是[EEx](http://elixir-lang.org/docs/stable/eex/EEx.html)。它是 Elixir 的一部分，提供了一种将 Elixir 代码嵌入到字符串中的方法。

API 路由的控制器有更多代码；我只展示`index`函数，如示例 10-63 所示。

```elixir
defmodule DarApi .ApiController do
  use DarApi .Web, :controller

  def index(conn, params) do
    {:response, {:request, msg}} = DARRouter .process_message(DARRouter, {:get_assets_all, params})
    render conn, response: msg
  end
end
```

第 5 行调用了`DARRouter`（您添加到监督树中的那个）来处理消息。从路由定义可知，此函数处理获取所有资产的请求。参数`params`可能包含更多信息，如过滤器，由查询字符串的键值对填充。

`DARRouter`是一个`GenServer`，它创建工作流的内部消息并将请求发送回 API 控制器；参见示例 10-64。

```elixir
defmodule DARRouter do
  use GenServer

  def start_link(name) do
    GenServer.start_link(__MODULE__, :ok, name: name)
  end

  def process_message(server, msg) do
    case msg do
      {:get_assets_all, params} ->
        GenServer.call(server, {:msg, msg})
      _ -> {:failure, msg}
    end
  end

  def init(:ok) do
    {:ok, ""}
  end

  def handle_call({:msg, msg}, _from, state) do
    {action, params} = msg
    case action do
      :get_assets_all ->
        xmsg = %{
          :name => "",
          :actions => [DARAction.retrievedoclist_all],
          :actionfilter => params,
          :comment => "",
          :metaid => "",
          :gfsid => ""
        }
        ret = DARWorkflow.process_message(DARModelInternalMessage.from_external_message xmsg)
        {:reply, {:response, {:request, ret}}, state}
    end
  end
end
```

我只展示了与获取所有资产相关的代码。由控制器调用的导出函数`process_message`调用其回调函数`handle_call`，实际工作在此完成（第 21 行起）。在第 33 行，调用了工作流，其响应最终被发送回调用者。

这个例子表明，使用 Phoenix 创建 REST API 等是很容易的。Phoenix 端可能涉及大量代码，但几行自定义代码即可实现目标。当然，一个合适的用户界面以及与客户端框架的交互需要更多的工作。这里只是浅尝辄止。

---

**脚注**

1.  [`https://github.com/erlang/otp/blob/maint/lib/stdlib/src/gen_server.erl`](https://github.com/erlang/otp/blob/maint/lib/stdlib/src/gen_server.erl)
2.  [`https://github.com/erlang/otp/blob/maint/lib/stdlib/src/gen_fsm.erl`](https://github.com/erlang/otp/blob/maint/lib/stdlib/src/gen_fsm.erl)
3.  [`https://github.com/erlang/otp/blob/maint-19/lib/stdlib/src/gen_statem.erl`](https://github.com/erlang/otp/blob/maint-19/lib/stdlib/src/gen_statem.erl)
4.  [`https://github.com/antipax/gen_state_machine`](https://github.com/antipax/gen_state_machine)
5.  [`https://github.com/erlang/otp/blob/maint/lib/stdlib/src/gen_event.erl`](https://github.com/erlang/otp/blob/maint/lib/stdlib/src/gen_event.erl)
6.  [`https://github.com/erlang/otp/blob/maint/lib/stdlib/src/supervisor.erl`](https://github.com/erlang/otp/blob/maint/lib/stdlib/src/supervisor.erl)
```


7

[`https://github.com/erlang/otp/blob/maint/lib/kernel/src/application.erl`](https://github.com/erlang/otp/blob/maint/lib/kernel/src/application.erl)

8

[`https://github.com/elixir-lang/gen_stage`](https://github.com/elixir-lang/gen_stage)

9

[`https://en.wikipedia.org/wiki/OSI_model`](https://en.wikipedia.org/wiki/OSI_model)

10

[`https://github.com/knutin/elli`](https://github.com/knutin/elli)

11

[`https://github.com/joedevivo/chatterbox`](https://github.com/joedevivo/chatterbox)

12

[`https://github.com/ninenines/cowboy`](https://github.com/ninenines/cowboy)

13

[`https://github.com/erlydtl/erlydtl`](https://github.com/erlydtl/erlydtl)

14

[`https://docs.djangoproject.com/en/1.9/topics/templates/#the-django-template-language`](https://docs.djangoproject.com/en/1.9/topics/templates/#the-django-template-language)

15

[`www.phoenixframework.org/`](http://www.phoenixframework.org/)

16

[`www.phoenixframework.org/blog/the-road-to-2-million-websocket-connections`](http://www.phoenixframework.org/blog/the-road-to-2-million-websocket-connections)

17

[`https://github.com/elixir-lang/plug`](https://github.com/elixir-lang/plug)

18

[`http://elixir-lang.org/docs/stable/eex/EEx.html`](http://elixir-lang.org/docs/stable/eex/EEx.html)

