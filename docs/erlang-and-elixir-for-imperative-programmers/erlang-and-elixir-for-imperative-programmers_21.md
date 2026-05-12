# 11. 资源处理

在上一章中，您创建了一个允许检索二进制数据的服务器。现在，您需要实现对这些二进制数据的处理。首先，需要将数据保存到数据存储中，在本例中为 PostgreSQL 和 MongoDB。然后，需要实现一个简单的工作流，以实现诸如为图片添加水印和创建 PDF 文档之类的转换。

本章中选择数据库的依据，是作者在使用这些数据存储方面积累的经验，以及具体项目的需求。Erlang 和 Elixir 及其库让您可以与所有主流数据库（无论是关系型还是非关系型）协同工作。此外，本文不讨论像 ODBC 这类技术，虽然 [Erlang](http://erlang.org/doc/man/odbc.html) ¹ 对其提供了支持。

### 数据库访问

DAR 项目使用两种数据存储来保存数据。一个是 MongoDB GridFS ，一个用于存储图片和 PDF 文档的 blob 存储。另一个是元数据存储，它使用 PostgreSQL，采用更偏关系型数据的方法。

#### MongoDB GridFS

GridFS 是 MongoDB 讨论最少的特性之一，但它可能是其最佳特性。许多数据存储（无论是 NoSQL 还是关系型数据库）都有 blob 管理功能，但 GridFS 易于使用，默认支持分块，并且可以进行分片。

据我所知，Elixir 没有支持 GridFS 的库。Erlang 库 [Erlmongo](https://github.com/SergejJurecko/erlmongo) ² 支持它，因此我们选择使用它。

另一种不太令人满意的选择是直接使用控制台应用程序 `mongofiles`，这与您接下来将要对 ImageMagick 进行的操作类似。

用于访问 GridFS 中文档的应用程序是用 Erlang 编写的；请参见示例 11-1。

```
1   -module(dar_gfslib_process_files).

3   -ifdef(TEST).
4     -export([
5                connect/0,
6                read_binary/2,
7                write_binary/3
8            ])
9   -endif.

11   -define (DARDB, "dar").
12   -export([
13                        read_from_gfs/2,
14                        save_to_gfs/3
15               ]).
16   -include_lib("erlmongo/src/erlmongo.hrl").

18   read_from_gfs(Name,DB)  ->
19          DB = ?DARDB,
20          {ok,B} = read_binary(Name,DB),
21          {ok,B,Name}.

23   save_to_gfs(Binary,Meta,DB) ->
24           DB = ?DARDB,
25           {ok, Name} = validate_meta(Meta),
26           {ok,N} = write_binary(Binary,  Name,DB),
27           {ok,N}.

29   validate_meta(M) ->
30         ok = dar_model:validate_meta(M),
31         #{name := Name} = M,
32         {ok,Name}.

34   write_binary(B,N,DB) ->
35         DB = ?DARDB,
36         true = connect(),
37         Mong = mongoapi:new(def,list_to_binary(DB)),
38         Mong:gfsIndexes(),
39         PID = Mong:gfsNew(N),
40         Mong:gfsWrite(PID,B),
41         Mong:gfsClose(PID),
42         {ok,N}.

44   read_binary(Name,DB) ->
45          DB = ?DARDB,
46          true = connect(),
47          Mong = mongoapi:new(def,list_to_binary(DB)),
48          Mong:gfsIndexes(),
49          PID = Mong:gfsOpen(#gfs_file{filename   =   Name}),
50          B = Mong:gfsRead(PID,5000000),
51          Mong:gfsClose(PID),
52          {ok,B}.

55   connect() ->
56           mongodb:singleServer(def),
57           mongodb:connect(def),
58           timer:sleep(200),
59           mongodb:is_connected(def).
示例 11-1.
```

导出的函数位于第 18 行到第 27 行：`read_from_gfs` 和 `save_to_gfs`。它们调用私有函数来读写 GridFS。这些私有函数使用 Erlmongo 来完成工作。MongoDB 数据库的名称硬编码在 `define` 中（第 11 行），并且函数会检查确保没有使用其他数据库。请参见示例 11-2。

```
1   -define (DARDB, "dar").
2   % ...
3   DB = ?DARDB
示例 11-2.
```

主机在 Erlmongo 的记录 `def` 中定义，当您尝试连接到数据存储时，默认值为 localhost。请参见示例 11-3。

```
1   connect() ->
2           mongodb:singleServer(def),
3           mongodb:connect(def),
4           timer:sleep(200),
5           mongodb:is_connected(def).
示例 11-3.
```

私有函数 `connect` 连接到 localhost 上的服务器，并检查是否可以建立连接。语句 `timer:sleep(200)` 是一种临时解决方案，用于让库设置 `is_connected` 标志。如果不暂停，则无法确定连接是否可用。

测试私有函数总是很困难，而且大多数情况下也并非必要。在这种情况下，您需要测试执行实际工作的底层私有函数。这些测试似乎只是在测试对 Erlmongo 库的调用，但如果没有测试，则无法发现检查连接时存在的问题。

EUnit 在测试运行时设置了一个名为 `TEST` 的常量，因此您需要检查这个值，并在测试运行期间导出私有函数；请参见示例 11-4。


```erlang
1   -ifdef(TEST).
2     -export([
3                       connect/0,
4                       read_binary/2,
5                       write_binary/3
6                 ]).
7   -define (FILETEST, "filetest").
8   -endif.
```
示例 11-4.

测试代码如示例 11-5 所示。

```erlang
1   -module(dar_gfslib_process_files_tests).

3   -ifdef(TEST).
4   -include_lib("eunit/include/eunit.hrl").

6   -define (FILETEST, "Test.pdf").
7   -define (FILETESTWRITE, "Test.pdf").
8   -define (FILETESTCONTENT, >).
9   -define (DARDB, "dar").
10   -define (NOTDARDB, "notdar").

12   connect_to_server_test()  ->
13           R =  dar_gfslib_process_files:connect(),
14           ?assertEqual(true, R).

16   read_binary_test() ->
17          R = dar_gfslib_process_files:read_binary(?FILETEST,?DARDB),
18          ?assertEqual({ok,?FILETESTCONTENT}, R).

20   write_binary_test() ->
21        R =   dar_gfslib_process_files:write_binary(?FILETESTCONTENT,?FILETESTWRITE,?D\
22        ARDB),
23             ?assertEqual({ok,?FILETESTWRITE}, R).

25   read_from_gfs_test() ->
26          R = dar_gfslib_process_files:read_from_gfs(?FILETEST,?DARDB).
27          ?assertEqual({ok,?FILETESTCONTENT,?FILETEST}, R).

29   save_to_gfs_test() ->
30          {ok, Bin} = file:read_file("/Users/Wolfgang/Projects/Mats.pdf"),
31         M = #{name => ?FILETESTWRITE,origin=>"test",timestamp=>100,  gfsid=>"66"},
32         R = dar_gfslib_process_files:save_to_gfs(Bin,M,?DARDB),
33         ?assertEqual({ok,?FILETESTWRITE}, R).

35   connect_to_server_noconnection_mocked_test() ->
36           meck:new(mongodb,[passthrough]),
37           meck:expect(mongodb, is_connected, fun(def) -> false end),
38           R  =  dar_gfslib_process_files:connect(),
39           ?assert(meck:validate(mongodb)),
40           ?assertEqual(false,  R),
41          ok = meck:unload(mongodb).

43   save_to_gfs_no_connection_mocked_test() ->
44          M = #{name => ?FILETESTWRITE,origin=>"test",timestamp=>100, gfsid=>"66"},
45          meck:new(mongodb,[passthrough]),
46          meck:expect(mongodb, is_connected, fun(def) -> false end),
47          ?assertError({badmatch,false}, dar_gfslib_process_files:save_to_gfs(?FILETES\
48          TCONTENT,M,?DARDB)),
49             ok = meck:unload(mongodb).

51   save_to_gfs_wrong_db_test() ->
52          M = #{name =>  ?FILETESTWRITE,origin=>"test",timestamp=>100, gfsid=>"66"},
53          ?assertError({badmatch,?DARDB}, dar_gfslib_process_files:save_to_gfs(?FILETE\
54          STCONTENT,M,?NOTDARDB)).

56   read_from_gfs_wrong_db_test() ->
57          ?assertError({badmatch,?DARDB}, dar_gfslib_process_files:read_from_gfs(?FILE\
58          TEST,?NOTDARDB)).

60   read_from_gfs_no_connection_mocked_test()  ->
61          meck:new(mongodb,[passthrough]),
62          meck:expect(mongodb, is_connected, fun(def) -> false end),
63          ?assertError({badmatch,false}, dar_gfslib_process_files:read_from_gfs(?FILET\
64          EST,?DARDB)),
65           ok = meck:unload(mongodb).

67   -endif.
```
示例 11-5.

这些函数使用宏定义作为测试常量，并测试所有函数，包括 `connect`。其中还包含模拟测试，用于验证当无法建立连接或发生其他错误时，函数的行为是否符合预期。

你可以通过 RPC 调用从 Elixir 调用 Erlang 库。`DARGfs` 是一个 `GenServer`，它对外暴露了 `process_message` 函数，该函数由工作流调用。其目的是通过 Erlang 库从 GridFS 获取文件，如示例 11-6 所示。

```elixir
1   defmodule DARGfs do
2       use GenServer

4       def process_message(node,module,function,params) do
5            case :rpc.call(
6                           node,
7                           module,
8                           function,
9                           params) do
10              {:ok, f, fname} -> f
11              _ -> "node down"
12           end
13      end

15       def start_link(name) do
16          GenServer.start_link(__MODULE__, :ok, name: name)
17        end

19       def init(:ok) do
20           {:ok,  ""}
21       end

23       def handle_call({:msg, msg}, _from, state) do
24       {:reply, "", state}
25       end
26   end
```
示例 11-6.

展开参数后的 `process_message` 调用如示例 11-7 所示。

```erlang
1   case :rpc.call(
2                  :"dargfslib@Wolfgangs-MacBook-Pro",
3                  :dar_gfslib_process_files,
4                  :read_from_gfs,
5                  ['filetestwrite','dar']) do
6        {:ok, f, fname} -> f
7        {:badrpc, reason} -> {:error, {:badrpc, reason}}
8        _ -> {:error, {:call, "Call failed"}
9   end
```
示例 11-7.

你使用的是 `rpc.call`，该函数是同步的，并且使用单独的进程。这使得 RPC 服务器能够处理多个调用。此外，还有其他函数可用于阻塞 RPC 服务器（`block_call`）或使用 Promise（`async_call`）。

当调用成功时，二进制数据将被返回给调用者。



#### PostgreSQL

对元数据数据库的访问在`DarMetaData`模块中完成。它使用`Ecto`进行底层工作，并且需要为`Ecto`定义一个模式（schema）以便其了解数据。所有参数（如表名、列名和列类型）都从每个模型的单个模式中延迟获取；参见示例 11-8。

```
1   defmodule MetaData do
2      use Ecto.Schema
3
4      @primary_key {:id, :binary_id, autogenerate: true}
5
6      schema "metadata" do
7          field :name,          :string
8          field :timestamp,     :integer
9          field :origin,        :string
10          field :haspdf,        :boolean
11          field :gfsid,         :string
12      end
13
14      def changeset(meta, params \\ :empty) do
15            meta
16      end
17   end
18
19   defmodule MetaDataImage do
20       use Ecto.Schema
21
22       @primary_key {:id, :binary_id, autogenerate: true}
23
24       schema "metadataimage" do
25           field :name,           :string
26           field :metaid,         :string
27           field :timestamp,      :integer
28           field :gfsid,          :string
29    end
30
31       def changeset(meta, params \\ :empty) do
32             meta
33       end
34   end
Example 11-8.
```

为了让`Ecto`知道使用哪个数据库类型和主机，它需要在`config.exs`中进行配置，如示例 11-9 所示。

```
1   config :dar_metadata, DARMetaData.Repo,
2       adapter: Ecto.Adapters.Postgres,
3       database: "dar",
4       hostname: "localhost"
5
6   config :dar_metadata, ecto_repos: [DARMetaData.Repo]
Example 11-9.
```

该配置没有用户名和密码条目。它们可以在配置文件中硬编码，也可以在运行时从环境变量中获取。与其他 SQL 数据库一样，在 Postgres 中可以使用`create user`命令为用户账户设置密码。

仓库的实现（在配置的第 6 行定义）很简单；参见示例 11-10。

```
1   defmodule DARMetaData.Repo do
2       use Ecto.Repo, otp_app: :dar_metadata
3   end
Example 11-10.
```

语句`use Ecto.Repo`注入了一些用于读写数据的函数。一切就绪，并使用`Ecto.create`初始化数据库后，你就可以创建实际的访问函数了；参见示例 11-11。

```
1   defmodule DarMetaData.DataAccess do
2       import Ecto.Query
3
4       def write_meta meta do
5             metax = %MetaData{
6                  name:  meta.name,
7                  origin: meta.origin,
8                  timestamp: meta.timestamp,
9                  gfsid: meta.gfsid,
10                 haspdf: meta.haspdf
11            }
12            cs  =  MetaData.changeset metax
13            case DARMetaData.Repo.insert!(cs) do
14                   meta  ->
15                           {:ok, meta}
16            end
17       end
18
19       def get_meta id do
20           query = from m in MetaData,
21                        where: m.id == ^id,
22                         select:  m
23           DARMetaData.Repo.all(query)
24       end
25
26       def get_meta_all do
27          query = from m in MetaData,
28                       select:  m
29          DARMetaData.Repo.all(query)
30       end
31
32       def get_imagemeta id do
33           query = from mi in MetaDataImage,
34                        where: mi.metaid == ^id,
35                        select: mi
36           DARMetaData.Repo.all(query)
37       end
38   end
Example 11-11.
```

写入数据就是创建一个包含数据值的变更集（changeset）并调用`Repo`函数`insert`。`get`函数创建查询并调用`all`函数。查询是一种有趣的构造，因为它们使用某些 Elixir DSL 特性来使其看起来像 SQL 中的查询或.NET 中的 Linq。

`DarMetaData`是一个`GenServer`，它启动`Repo`并通过将消息转发到访问模块并将回复发送回调用者来处理消息；参见示例 11-12。

```
1   defmodule DARMetaData do
2      use GenServer
3
4      def process_message(msg) do
5          GenServer.call(server, {:msg, msg})
6      end
7
8      def start_link(name) do
9         DARMetaData.Repo.start_link
10        GenServer.start_link(__MODULE__, :ok, name: name)
11      end
12
13      def init(:ok) do
14          {:ok, ""}
15      end
16
17      def handle_call({:msg, msg}, _from, state) do
18          rep = DarMetaData.DataAccess.process_message(msg)
19          {:reply, rep, state}
20      end
21   end
Example 11-12.
```

`Ecto`有几个支持升级和降级的功能，称为迁移（migrations）。你还可以通过种子脚本（seeds script）填充数据库，该脚本通过`mix`命令`mix run seeds.exs`运行。参见示例 11-13。

```
1   def seed_metadata do
2         t = Calendar.DateTime.now!("Europe/Vienna")
3         meta  =  %MetaData{
4              name:  "TestName2",
5              origin: "Seeds",
6              timestamp: t |> Calendar.DateTime.Format.js_ms,
7              gfsid: "",
8              haspdf: false
9          }
10         DARMetaData.Repo.insert!(meta)
11      end
12
13      def seed_metadataimage do
14          t = Calendar.DateTime.now!("Europe/Vienna")
15         metaimage = %MetaDataImage{
16             metaid: "6a75e636-3e9d-41e7-9462-88980926a832",
17             name:  "TestName",
18             timestamp: t |> Calendar.DateTime.Format.js_ms,
19             gfsid: ""
20        }
21        DARMetaData.Repo.insert!(metaimage)
22     end
23
24   seed_metadata
25   seed_metadataimage
Example 11-13.
```

### 工作流

工作流的实现使用状态机作为底层架构，并使用`gen_statem`作为实现概念。

![A434453_1_En_11_Figa_HTML.jpg](img/A434453_1_En_11_Figa_HTML.jpg) 工作流与有限状态机

有时会出现关于工作流和状态机差异的讨论。它们并不相同，但某些工作流可以表示为状态机。

工作流具有状态，但也需要编排。状态机通常对外部事件做出反应，但也可以在状态处理期间内部切换状态。编排参与者或监督者随后可以引导工作流。

DAR 工作流有几个定义好的状态，可以处于以下任何状态，并且必须处于其中一个状态（图 11-1）。

![A434453_1_En_11_Fig1_HTML.jpg](img/A434453_1_En_11_Fig1_HTML.jpg)

Figure 11-1. 工作流状态

图 11-1 为了清晰起见没有显示错误条件。任何带有绿色背景的状态都可能失败，工作流将进入错误状态。我们假设传递的消息指示了错误。

当你切换到工作流编排的视图时，会得到不同的画面，如图 11-2 所示。

![A434453_1_En_11_Fig2_HTML.jpg](img/A434453_1_En_11_Fig2_HTML.jpg)

Figure 11-2. 工作流编排

工作流基本上是顺序的，但可能存在错误情况以及可选地跳过某些步骤。实现包含三部分：

*   模型定义
*   状态机
*   编排



#### 模型定义

工作流中使用的模型一部分用于与工作流内部模块通信。有些模型会被客户端使用，并作为 JSON 消息发送给 Web 服务器。这些模型完全独立于以 `Ecto.Schema` 格式定义的数据库模型。

工作流的状态被定义为模块常量（实际上是宏）和函数，用它们可以避免拼写错误。不幸的是，这些函数不能在所有情况下使用（例如，在函数默认值中），因为宏展开在这些情况下无法工作。请参见示例 11-14。

```
1   defmodule DARState do
2      @idle :idle
3      @requestreceived :requestreceived
4      @requestvalidated  :requestvalidated
5      @retrievingdata :retrievingdata
6      @dataretrieved :dataretrieved
7      @processingimage  :processingimage
8      @imageprocessed :imageprocessed
9      @creatingdocument  :creatingdocument
10      @documentcreated :documentcreated
11      @validateresponse :validateresponse
12      @requestprocessed:requestprocessed

14      def idle do
15        @idle
16      end

18      # 以下省略
19   end
示例 11-14.
```

`DARModelInternalMessage` 用于工作流处理过程中的内部消息；与其他模型一样，它也是一个结构体。它保存着一些信息，例如，请求的文档是否存在 PDF 格式，以及文档在 `GridFS` 中的 ID（`gfsid`）。为简单起见，大多数 ID 都采用字符串形式，以避免代价高昂的二进制 GUID 转换。请参见示例 11-15。

```
1   defmodule DARModelInternalMessage do
2     defstruct     gfsid:    "",
3                   name:     "",
4                   comment:  "",
5                   has_pdf:  false,
6                   state:    DARState.requestreceived,
7                   actions:  [DARState.retrievingdata],
8                   images:   %DARModelImageProcessing{}
9   end
示例 11-15.
```

第 6 行和第 7 行的字段使用上述的状态函数进行初始化。第 8 行引用了另一个模型，该模型如示例 11-16 所示。

```
1   defmodule DARModelImageProcessing do
2     defstruct name:          "",
3               comment:       "",
4               imagelist:     [],
5               options:       []
6   end
示例 11-16.
```

这是一个简单的结构体，用于保存图像和图像处理选项的相关信息。示例 11-17 中的 `DARModelExternalMessage` 结构体是为与客户端通信而定义的。

```
1   defmodule DARModelExternalMessage do
2     @derive [Poison.Encoder]
3     defstruct gfsid:        "",
4               name:         "",
5               comment:      "",
6               actions:      []
7               use ExConstructor

9     def from_json  m do
10       Poison.decode! m
11     end

13     def to_json m do
14       Poison.encode! m
15     end
16   end
示例 11-17.
```

它使用 `Poison` 库从 JSON 创建内部消息，并将内部消息转换为 JSON 发送给客户端。

#### 编排

工作流需要被编排，以便在各个状态之间转换或处理错误情况。你有一个名为 `DARWorkflow` 的监管者，它处理来自客户端的消息，这些消息通过 Web 服务器上的处理器和 `DARRouter` 传入。请参见示例 11-18。

```
1   defmodule DARWorkflow do
2     use Supervisor

4     def process_message(m) do
5       case m.state do
6          :requestreceived  ->
7            DARWf.start_link m
8            DARWf.new_request

10          :requestvalidated ->
11            DARWf.retrieve_data

13          :dataretrieved  ->
14            if Enum.member?(m.actiongroups, DARActionGroup.images) do
15              DARWf.process_image
16            else
17              if Enum.member?(m.actiongroups, DARActionGroup.document) do
18                DARWf.create_document
19              else
20                DARWf.validate_response
21              end
22            end

24          :imageprocessed ->
25            if Enum.member?(m.actiongroups, DARActionGroup.document) do
26              DARWf.create_document
27            else
28              DARWf.validate_response
29            end

31          :documentcreated ->
32            DARWf.validate_response

34          :requestprocessed ->
35            DARWf.terminate
36            DARModelResponseMessage.get_json m

38          :errorstate  ->
39            DARWf.terminate
40            DARModelInternalMessage.get_json             m
41       end
42      end

44     def start_link do
45       Supervisor.start_link(__MODULE__, [], name: {:global,__MODULE__})
46     end

48     def init(_opts) do
49       children = [
50         worker(DARImageLib,[DARImageLib]),
51         worker(DARPdfLib,[DARPdfLib])
52       ]
53       supervise children, strategy: :one_for_one
54     end
55   end
示例 11-18.
```

工作流监管者在其监管树中维护两个工作者（worker），分别用于图像处理和 PDF 生成。当消息到达时，`process_message` 中采取的操作取决于当前状态。下一步要做什么在这个模块中决定，但实际工作由状态机完成。如果发生错误，状态机将被终止，并向调用者返回一条错误消息。当新消息到达时，会启动一个新的状态机，并用于后续的调用。

工作流监管者可以位于 Web 服务器的监管者树中，或者更佳的做法是作为命名节点运行在不同的机器上。



### 状态机

`DARWf` 被实现为 `GenStateMachine`，并由工作流管理器调用。其内部使用 `GenStateMachine.call` 来调用状态机的回调函数；参见示例 11-19。

```
1   defmodule DARWf do
2     use GenStateMachine

4     # 客户端

6     def start_link(m) do
7        GenStateMachine .start_link(DARWf, {DARState.idle, m}, name: DARWf)
8     end

10     def terminate do
11        GenStateMachine .stop(DARWf, :normal)
12     end

14     def new_request do
15       r = GenStateMachine .call(DARWf, DARState.requestreceived)
16        DARWorkflow .process_message  r
17     end

19     def retrieve_data do
20       r = GenStateMachine .call(DARWf, DARState.retrievingdata)
21        DARWorkflow .process_message  r
22     end

24     def process_image do
25       r = GenStateMachine .call(DARWf, DARState.processingimage)
26        DARWorkflow .process_message  r
27     end

29     def create_document do
30       r = GenStateMachine .call(DARWf, DARState.creatingdocument)
31        DARWorkflow .process_message r
32     end

34     def validate_response do
35       r = GenStateMachine .call(DARWf, DARState.validateresponse)
36        DARWorkflow .process_message  r
37     end

39     # 服务器（回调函数）

41     def handle_event({:call, from}, :requestreceived, state, msg) do
42       case DARWorkflowOperations .validate_request msg do
43         {:ok, res} ->
44           {:next_state, DARState.requestvalidated,
45               %{msg | :state => DARState.requestvalidated, :actiongroups => res},
46               {:reply, from, %{msg | :state => DARState.requestvalidated, :actiong\
47                roups => res}}}
48         {_, err} ->
49           {:next_state, DARState.errorstate,
50               %{msg | :state => DARState.errorstate, :comment => err},
51               {:reply, from, %{msg | :state => DARState.errorstate, :comment => er\
52                r}}}
53        end
54     end

56     def handle_event({:call, from}, :retrievingdata, state, msg) do
57       case DARWorkflowOperations .retrieve_data msg do
58         {:ok, res} ->
59           {:next_state,DARState.dataretrieved,
60               %{msg | :state => DARState.dataretrieved, :metastruct => res},
61               {:reply, from, %{msg | :state => DARState.dataretrieved, :metastruct\
62                => res}}}
63        {_, err} ->
64          {:next_state, DARState.errorstate,
65              %{msg | :state => DARState.errorstate, :comment => err},
66              {:reply, from, %{msg | :state => DARState.errorstate, :comment => er\
67               r}}}
68       end
69     end

71     def handle_event({:call, from}, :processingimage, state, msg) do
72       case DARWorkflowOperations .process_image msg do
73         {:ok, res} ->
74           {:next_state, DARState.imageprocessed,
75               %{msg | :state => DARState.imageprocessed, :images => res},
76               {:reply, from, %{msg | :state => DARState.imageprocessed, :images =>\
77                res}}}
78        {_, err} ->
79            {:next_state, DARState.errorstate,
80                  %{msg | :state => DARState.errorstate, :comment => err},
81                  {:reply, from, %{msg | :state => DARState.errorstate, :comment => er\
82                   r}}}
83       end
84     end

86     def handle_event({:call, from}, :creatingdocument, state, msg) do
87       case DARWorkflowOperations .create_document msg do
88         {:ok, res} ->
89           {:next_state, DARState.documentcreated,
90               %{msg | :state => DARState.documentcreated, :gfsid => res},
91               {:reply, from, %{msg | :state => DARState.documentcreated, :gfsid =>\
92                res}}}
93         {_, err} ->
94           {:next_state, DARState.errorstate,
95               %{msg | :state => DARState.errorstate, :comment => err},
96               {:reply, from, %{msg | :state => DARState.errorstate, :comment => er\
97                r}}}
98       end
99     end

101     def handle_event({:call, from}, :validateresponse, state, msg) do
102       case DARWorkflowOperations .validate_response msg do
103         {:ok, res} ->
104           {:next_state, DARState.requestprocessed,
105               %{msg | :state => DARState.requestprocessed},
106               {:reply, from, %{msg | :state => DARState.requestprocessed}}}
107                {_, err} ->
108           {:next_state, DARState.errorstate,
109               %{msg | :state => DARState.errorstate, :comment => err},
110               {:reply, from, %{msg | :state => DARState.errorstate, :comment => er\
111                r}}}
112       end
113     end

115     def handle_event(event_type, event_content, state, data) do
116       # 调用 GenStateMachine 的默认实现
117       super(event_type, event_content, state, data)
118     end
119   end
示例 11-19.
```

每个状态都有各自的 `handle_event` 回调函数，在此回调中会调用另一个模块来执行具体工作，并检查错误条件。被调用的模块是 `DARWorkflowOperations`；参见示例 11-20。

```
1   defmodule DARWorkflowOperations do
2     def validate_request msg do
3       %{:name => pname} = msg
4       %{:metaid => pgmetaid} = msg
5       %{:actions => pactions} = msg
6       p = {pname,pgmetaid,pactions}
7       case p do
8           {_,_,pactions} when pactions == [] -> {:error, "操作列表为空"}
9           _  ->
10             ag = []
11             ag = if Enum.member?(msg.actions, DARAction.retrieveimage), do: List.\
12             insert_at(ag, 0, DARActionGroup.images), else: ag
13             ag = if Enum.member?(msg.actions, DARAction.retrievetext), do: List.i\
14             insert_at(ag, 0, DARActionGroup.document), else: ag
15             {:ok, ag}
16       end

18     end

20     def retrieve_data msg do
21       if Enum.member?(msg.actions, DARAction.retrievedoclist_all) do
22         metalist = DarMetaData.DataAccess.get_meta_all
23         {:ok, DARModelMetaData.from_schema_list(metalist)}
24       else
25         if Enum.member?(msg.actions, DARAction.retrievedoc) do
26           meta = DarMetaData.DataAccess.get_meta msg.metaid
27           case m = List.first(meta) do
28             nil ->
29               {:error, "检索数据错误"}
30             _  ->
31               {:ok, DARModelMetaData.from_schema(m)}
32           end
33         end
34        end
35     end

37     def process_image msg do
38       metaimage = DarMetaData.DataAccess.get_imagemeta msg.metaid
39       l = (for n <- metaimage, into:          [], do: n.id)
40       res = DARImageLib.Process.process_message l
41       {:ok, res}
42     end

44     def create_document msg do
45       pdfid = DARPdfLib.process_message msg
46       {:ok, pdfid}
47     end

49     def validate_response msg do
50       {:ok,  ""}
51     end
52   end
示例 11-20.
```

该模块是工作流操作的核心，它知道如何访问数据存储和其他工作进程，并且还会验证消息。

工作流实现通过多个模块来分离关注点，并简化测试。未来，相对于状态机，`GenStage` 服务器的实现可能会更具优势。



### 图像处理

在 DAR 中进行的图像处理表明，并非总是需要现成的库；你也可以复用现有的控制台程序。[ImageMagick](http://www.imagemagick.org/) 是一个开源图像处理程序，适用于所有主流操作系统。对于大多数用例，它的功能绰绰有余。

不过，这个方案并非最优。该应用程序需要安装在服务器上，或者安装在网络中能从 Elixir 应用运行的服务器访问到的某个位置。在 Web 服务器上采用类似的方案是不可取的。

你可以使用名为 `Mogrify` 的库来调用控制台应用程序；请参见示例 11-21。

```
1   defmodule DARImageLib.Process do

3     @respath "∼/Projects/creative-common-dar/Backend/dar/apps/dar_imagelib/test/re\
4     s/"

6     defmacro path_resource(file, path \\ @respath) do
7       Path.join(path,file)
8     end

10     # 硬编码用于测试
11     def resize do
12         Mogrify.open(path_resource("test.jpg"))
13             |> Mogrify.copy
14             |> Mogrify.resize("50x50")
15             |> Mogrify.save(path_resource("test_resize.jpg"))
16     end

18     def watermark(imageprocessingmodel) do
19         Mogrify.watermark(
20           getimagelist_as_string(imageprocessingmodel.imagelist),
21           getlist_as_string(imageprocessingmodel.options))

23     end

25     def getimagelist_as_string(imagelist) do
26       {_,s} = Enum.map_reduce(
27         (for n  " "),
28         [],
29         fn(name,acc)  ->  {name,List.insert_at(acc,-1,add_path(name))} end)
30       List.to_string(s)
31     end

33     def getlist_as_string(list) do
34       for n  " "
35     end

37     defp add_path(filename) do
38       Path.join(@respath,filename)
39     end
40    end
示例 11-21.
```

调用命令行工具（例如 `composite`）的代码如示例 11-22 所示。

```
1   defp run_composite(inputfiles, optionlist) do
2     args  =  ∼w(#{optionlist}  #{inputfiles})
3     System.cmd "composite", args, stderr_to_stdout: true
4   end
示例 11-22.
```

`System.cmd` 允许你像从控制台调用命令那样执行命令。

ImageMagick 非常强大，但要整合所有不同的选项略显困难。此外，输出是一个文件，虽然可以将其通过管道传递给二进制数据，但这依赖于操作系统。现在，先将临时文件保存下来作为一个初步方案，尽管它未来将难以扩展。

### PDF 创建

有多种方案可以即时创建 PDF 文档，其中许多是专有和商业性的。幸运的是，在 Erlang 和 Elixir 中，有开源的解决方案：[Erlguten](https://github.com/ztmr/erlguten) 和 [Gutenex](https://github.com/SenecaSystems/gutenex)。请参见示例 11-23。

```
1   {:ok,   pid} = Gutenex.start_link
2     |> Gutenex.set_page(1)
3     |> Gutenex.begin_text
4     |> Gutenex.set_font("Helvetica", 48)
5     |> Gutenex.text_position(40, 180)
6     |> Gutenex.text_render_mode(:fill)
7     |> Gutenex.write_text("ABC")
8     |> Gutenex.set_font("Courier", 32)
9     |> Gutenex.text_render_mode(:stroke)
10     |> Gutenex.write_text("xyz")
11     |> Gutenex.end_text
12     |> Gutenex.move_to(400, 20)
13   bin = Gutenex.export(pid)
14   Gutenex.stop
示例 11-23.
```

可以看到，该库的抽象层次非常低。在工作流中，你有一个名为 `DARPdfLib` 的 GenServer，它像其他工作进程一样处理消息。输出是一个二进制数据，可以缓存在内存中以供分发，或者选择性地存储在 GridFS 中。

## 脚注

1. [`http://erlang.org/doc/man/odbc.html`](http://erlang.org/doc/man/odbc.html)
2. [`https://github.com/SergejJurecko/erlmongo`](https://github.com/SergejJurecko/erlmongo)
3. [`www.imagemagick.org`](http://www.imagemagick.org)
4. [`https://github.com/ztmr/erlguten`](https://github.com/ztmr/erlguten)
5. [`https://github.com/SenecaSystems/gutenex`](https://github.com/SenecaSystems/gutenex)

