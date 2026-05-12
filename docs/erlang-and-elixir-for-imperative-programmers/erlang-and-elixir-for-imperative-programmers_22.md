# 12. 部署

到目前为止，你已经有了一个 API 和几个组件，它们帮助你实现并交付所需的功能。本章将探讨这些组件的部署。



### 安全

前两章介绍了 DAR 的实现及其部分特性。

Web API 是一项公共服务，尽管该服务在开源版本中提供的数据是公开的，但仍有一些方面需要确保安全。

那么，在此语境下，安全意味着什么？

首先，不提供公共接口的机器需要通过硬件访问限制来确保安全。其次，身份验证和授权必须确保并非所有人都能访问非公开的服务器和数据库。

![A434453_1_En_12_Figa_HTML.jpg](img/A434453_1_En_12_Figa_HTML.jpg) 身份验证与授权

一些开发者对身份验证和授权的定义感到困惑。我通常这样解释这两个术语：

身份验证判断我是否被允许进入某个地方。

授权判断在我成功通过身份验证后，我被允许做什么。

`Erlang` 或 `Elixir` 在这方面提供的帮助不多。一种方法是使用 cookie，正如你在 `SayHello` 示例中看到的那样。这些 cookie 组织了对节点的访问，就像一把秘密的访问代码。对于防火墙后面的服务器来说，这没有问题，但像 Web 服务器这样面向公众的服务器，不应使用这种方法来确保安全。在这些情况下，你必须要么自己编写解决方案，要么依赖第三方解决方案。你必须假设服务器在网络中是通过防火墙锁定的。

如果关注点在于 API 服务器的身份验证，你就需要研究第三方库 [`Guardian`](https://github.com/ueberauth/guardian) ¹ 和 [`Openmaize`](https://github.com/elixircnx/openmaize) ²，或者像 [`Auth0`](https://auth0.com/) ³ 这样的商业服务。

`Phoenix` 可以通过将模块插入处理流程的概念，来集成上面提到的这类库。参见示例 12-1。

```
1   pipeline :browser do
2       plug :accepts, ["html"]
3       plug :fetch_session
4       plug :fetch_flash
5       plug :protect_from_forgery
6       plug :put_secure_browser_headers
7       plug Openmaize.Authenticate
8   end
示例 12-1.
```

这是集成了 `Openmaize` 的 Phoenix 路由器的一个片段。在控制器中，需要添加更多的插件，如示例 12-2 所示。

```
1   plug Openmaize.ConfirmEmail,
2      [db_module: Welcome.OpenmaizeEcto, key_expires_after: 30, 3 mail_function: &Mailer.receipt_confirm/1] when action in [:confirm]
4   plug Openmaize.ResetPassword,
5      [db_module: Welcome.OpenmaizeEcto, key_expires_after: 30, 6 mail_function: &Mailer.receipt_confirm/1] when action in [:reset_password]
7   plug Openmaize.Login,
8      [db_module: Welcome.OpenmaizeEcto, unique_id: &Name.email_username/1,
9      override_exp: 10_080] when action in [:login_user]
10   plug Openmaize.OnetimePass,
11      [db_module: Welcome.OpenmaizeEcto] when action in [:login_twofa]
12   plug Openmaize.Logout when action in [:logout]
示例 12-2.
```

安全不仅涉及身份验证和授权，对于公共服务器而言，还包括跨站脚本问题、嗅探攻击等。`Phoenix` 当然会处理这些问题，但能否使其发挥作用，最终还是掌握在开发者手中。在 Web 服务器上暴露数据库和 `Erlang`/`Elixir` 节点，在服务器被攻破的情况下，可能带来比分布式架构更多的问题。

### 分布与部署

从本书开始，我就强调了 `Erlang` 和 `Elixir` 将进程分布到多台机器（称为节点）上的能力。

应用程序运行在一台或多台机器上、通过局域网或广域网运行，都没有区别。当然，在后一种情况下，你必须考虑延迟问题。

在 `Erlang` 创建之初，存在多台机器的集群，但没有我们现在这样的多核机器。`Erlang/OTP` 在 2009 年实现了对对称多处理（SMP）的支持。你可以通过启动 `erl`/`werl` 并查看第一行来判断你的机器是否支持多核：

- `Erlang /OTP 17 [erts-6.3] [64-bit] [smp:8:8] [async-threads:10]`

`smp[8:8]` 表示有八个可用核心，且 `Erlang` 虚拟机可以使用所有这些核心。使用 `–nosmp` 参数启动 `erl` 会限制虚拟机只使用一个核心。

你在运行 `SayHello` 时就使用了节点。你在同一台机器上运行了两个节点，由于为它们指定了名称，它们可以相互通信。节点代码是用哪种语言实现并不重要，因为它们都被编译成了 `Erlang` 虚拟机能够理解的二进制语言。

![A434453_1_En_12_Figb_HTML.jpg](img/A434453_1_En_12_Figb_HTML.jpg) 使用名称和 Cookie 启动 Phoenix 应用程序

`Phoenix` 应用程序可以作为一个具有名称和秘密 Cookie 的命名节点启动，以便在机器上没有保存 Cookie 文件的情况下，节点之间也能相互通信：

```
elixir –sname nodename –cookie secretcookie -S mix phoenix.server

部署可以手动进行，也可以通过脚本进行，尽管在我看来，手动方法似乎是更简单的选择。

当你拥有两个以上的节点并且节点之间进行通信时，被其他节点访问的每个节点都会将其已知的节点信息共享给访问者。因此，如果你有两个不相关的节点集合，并且一个集合中的某个节点与另一个集合中的某个节点进行通信，那么突然之间，两个集合中的所有节点都会互相知道对方。这可能导致意想不到的大型节点集合，并且可能不是所期望的。

网络中的所有问题也同样适用于分布式 Erlang 系统；例如，除了上面讨论的安全问题外，还可能发生硬件故障、延迟或带宽问题。节点之间通过消息进行通信，必须在消息过小和过大之间找到平衡。在 DAR 中，我们处理图像或 PDF 文档：是应该通过节点间的消息来发送，还是应该从层级结构中最顶层的缓存节点中获取？前者可能影响带宽；后者可能存在延迟问题。

分布的一个方面可以是在节点集群上运行同一个应用程序，以应对节点故障或消失的问题。在这种情况下，系统配置文件可以保存故障转移集群的信息；参见示例 12-3。

```
1   [{kernel,
2     [{distributed, [{myapp, 5000, [sayhello1@localhsot, {sayhello2@localhsot, sayh\
3   ello3@localhsot}]}]},
4      {sync_nodes_mandatory, [sayhello2@cave, sayhello2@cave]},
5      {sync_nodes_timeout, 5000}
6     ]
7    }
8   ].
示例 12-3.
```

所有节点都需要拥有这个配置文件，只是在 `sync_nodes_mandatory` 键中的其他节点列表有所不同。此配置确保所有节点同时启动；如果某个节点宕机，内核中的分布式应用控制器进程会尝试将应用程序切换到另一个节点，前提是在设定的超时时间后应用程序重启失败。

该方法在 `Erlang` 和 `Elixir` 中均有效。在 `Elixir` 中，你可以使用示例 12-4 中的代码启动一个应用程序。

```
1   iex –sname sayhello1 -pa _build/dev/lib/sayhello/ebin/
2       –app sayhello –erl "-config config/sayhello1"
示例 12-4.
```

可以使用示例 12-5 中的代码启动 Phoenix 集群应用。

```
1   elixir --name darapi@127.0.0.1 --erl "-config sys.config" -S mix phoenix.server
示例 12-5.
```

脚注 ¹

[`https://github.com/ueberauth/guardian`](https://github.com/ueberauth/guardian)

²

[`https://github.com/elixircnx/openmaize`](https://github.com/elixircnx/openmaize)

³

[`https://auth0.com`](https://auth0.com)

# 第五部分
## 模式与概念



# 13. 概览：模式与概念

接下来的章节将讨论使用 Erlang/OTP 和 Elixir 编程时非常重要的模式和概念。

在面向对象编程（OOP）世界中，模式被广泛使用（以及滥用）。[四人组](http://en.wikipedia.org/wiki/Design_Patterns)[的著作](http://en.wikipedia.org/wiki/Design_Patterns)¹对许多常见的设计实践进行了分类，并长期在该领域占据主导地位。此后还有其他出版物问世，但模式的探索大多由 OOP 实践者进行。函数式编程社区对此并不太感兴趣，这与附录 A 中讨论的建模情况类似。尽管如此，现在有一项新的倡议，旨在收集 [Erlang](http://www.erlangpatterns.org/)[模式](http://www.erlangpatterns.org/)²。实际上，OTP 本身就是最佳实践的集合，其实现可以被标记为模式的一种实现。

大多数时候，我个人会避免使用“模式”这个词，因为它是一个含义繁多的术语。为了避免长篇累牍地讨论某个模式到底算不算模式，我更喜欢谈论“概念”。

虽然所有章节有时会按照顺序相互承接，但每一章都可以独立阅读。概念之间的链接可以让你方便地跳转到任意章节。

适用于本书讨论的所有概念的一条注解：计算机科学中的许多定义并非被普遍认为是正确或有效的，并且存在相互竞争的定义。这相当令人惊讶，因为大多数概念都基于数学原理，但词语本身更容易被解读，不如符号那样精确。因此，如果你听到与本书这部分所讨论内容不同的定义，请记住要遵循本书的语法体系，并考虑到作者知识与经验的局限性。

所讨论的概念分为三大类。这些分类或多或少有些随意，不遵循其他分类方式。它们仅仅用于将所讨论的概念划分为逻辑集合。

**函数式概念**：

*   闭包
*   续延传递
*   高阶函数
*   不可变性
*   惰性求值
*   列表和元组
*   映射
*   模式匹配
*   递归
*   引用透明性

**类型创建概念**：

*   原子
*   行为
*   领域特定语言与元编程
*   动态类型
*   混入
*   多态

**代码结构化概念**：

*   参与者模型
*   并发
*   容错
*   流式编程
*   进程
*   关注点分离
*   面向服务架构
*   从具体到通用

脚注

1
[`http://en.wikipedia.org/wiki/Design_Patterns`](http://en.wikipedia.org/wiki/Design_Patterns)

2
[`www.erlangpatterns.org`](http://www.erlangpatterns.org)

# 14. 函数式概念

### 模式匹配

对于命令式程序员来说，最令人困惑的概念之一就是模式匹配。它的语法看起来像赋值；而“模式”这个词又让人联想到正则表达式。

让我们先研究一下 Erlang。考虑示例 14-1 中所示的表达式。

```
M = 2
```
*示例 14-1.*

你的命令式直觉会告诉你，这是将变量 `M` 初始化为 2。这意味着

```
M = 3
```

会将变量 `M` 简单地赋值为 3。

实际上，在 Erlang shell 中键入这个表达式会返回：

```
exception error: no match of right hand side value 3
```

而变量 `M` 的值仍然是 2。

这是怎么回事？

当你给一个变量赋值时，该变量的状态从未绑定变为已绑定，如图 14-1 所示。

![A434453_1_En_14_Fig1_HTML.jpg](img/A434453_1_En_14_Fig1_HTML.jpg)

*图 14-1. 从未绑定到已绑定*

任何后续的赋值都会尝试将右侧的值与已绑定的值进行匹配。右侧可以是任何有效的表达式或函数调用。考虑示例 14-2 中的函数。

```
1   always_return_42()  ->
2           42.
```
*示例 14-2.*

语句

```
1   L42 = 42.
2   L42 = patternmatching:always_return_42().
```

将返回 42，表示模式匹配成功。

模式匹配是一个非常强大的概念，可以替代命令式语言中的 `if` 和 `while` 及其变体结构。

让我们看一下 Erlang 中带有 `if` 语句的函数；参见示例 14-3。

```
1   return_42_if_when_true(Flag)  ->
2     if
3       Flag =:= true ->
4         42;
5       true ->
6         0
7     end.
```
*示例 14-3.*

如果你将标志设置为 true，它将返回 42。`if` 语句将参数与布尔值 `true` 和 `false` 进行比较，并相应地返回 42 或 0。示例 14-4 将执行成功。

```
L42 = patternmatching:return_42_if_when_true(true).
```
*示例 14-4.*

`if` 语句并不是很直观。Erlang 没有 `else` 分支，因此使用了一个任意的 `true` 语句。`if` 表达式会查找一个结果为 `true` 的分支；如果没有找到，则会抛出异常（在求值 `if` 表达式时未找到 true 分支）。

最好忘记 Erlang 中存在 `if`，因为有更好的替代方案。一个替代方案是 `case`。它比命令式结构 `if` 更进了一步。参见示例 14-5。

```
1   return_42_case_when_true(Flag) ->
2     case Flag of
3       true -> 42;
4       _ -> 0
5     end.
```
*示例 14-5.*

这段代码做了与 `if` 语句相同的事情。它类似于 C#、Java 等语言中的 `switch`/`case` 语句。不同之处在于，所有的 case 分支都在一个块中，用分号分隔，并且使用了占位符 `_`，它充当默认分支的指示符。因此，像之前一样，示例 14-6 将执行成功。

```
L42 = patternmatching:return_42_case_when_true(true).
```
*示例 14-6.*

到目前为止的示例都很简单。Erlang 继承了 Lisp 方言的传统，这些方言以其对列表的处理而闻名（或臭名昭著）。稍后你将学习列表。现在，让我们看看示例 14-7 中两个有效的模式匹配示例。

```
{L42,3} = {patternmatching:return_42_case_when_true(true),3}.
```
*示例 14-7.*

在这里，你将一个包含变量和数字的元组与一个包含函数调用和数字的元组进行比较。现在看看示例 14-8。

```
{L42,_} = {patternmatching:return_42_case_when_true(true),3}.
```
*示例 14-8.*

这个示例与上面的类似；只是在左侧使用了占位符 `_`。这意味着我比较了右侧具有两个成员的元组，但我对其中的第二个成员不感兴趣。

两条语句的返回值都是 `{42,3}`。



一种特殊情况是左侧有一个或多个未绑定的变量。如果左侧和右侧元组的成员数量相同，那么未绑定的值将被初始化并绑定。例如，示例 14-9 将把未绑定变量`X`绑定为`42`，与之前一样。示例 14-10 会失败，因为成员数量不匹配。

```
{X,_} = {patternmatching:return_42_case_when_true(true),3}.
Example 14-9.
```

```
{X,Y,_} = {patternmatching:return_42_case_when_true(true),3}.
Example 14-10.
```

这种对列表或元组进行模式匹配的方式在函数中广泛使用，无论是函数参数还是返回值。参见示例 14-11。

```
1   incorrect_case(a,b) ->
2     case a == b of
3       true -> -1;
4       false -> 0
5     end;
6   incorrect_case(a,Y) ->
7     case Y > 0 of
8       true -> 42;
9       false -> 0
10    end;
11   incorrect_case(_,Y) ->
12    case Y > 0  of
13      true -> 43;
14      false -> 0
15    end.

Example 14-11.
```

对于命令式编程者来说，这看起来没问题，但在 Erlang 中，你会遇到以下情况之一：

*   调用`incorrect_case(a,b)`将始终返回`0`。
*   调用`incorrect_case(42,1)`将返回一个异常（没有匹配的函数子句）。

编译器在编译上述代码时实际上会显示一条警告（该子句的守卫求值为`'false'`），但如果存在更多警告，很容易忽略它。

这些异常的原因在于原子和变量之间的区别，它们只能通过大小写来区分。Elixir 通过为原子添加冒号前缀使这一点更简单。像`incorrect_case(:a,:b)`这样的函数签名使得错误更加明显。

如果你这样调用 Erlang 函数，你将得到另一个异常：没有匹配的函数子句。这意味着没有匹配的函数签名，因为`42`不是一个原子。像`incorrect_case(X,Y)`这样的签名，其中`X`和`Y`表示数字，在支持多态的语言中是可行的。Erlang 有类似的方法，但实现方式不同，它通过模式匹配来实现；参见示例 14-12。

```
incorrect_case(42,3).
Example 14-12.
```

Erlang 是动态类型的，你可以使用守卫来表达多态参数类型，如示例 14-13 所示。

```
1   guard_function(Flag) when Flag == true -> 42;
2   guard_function(Flag) when Flag == false -> 0.
Example 14-13.
```

这段代码使用守卫实现了`if`函数。查看代码，一旦你习惯了分号和句点组成的语法，其意图就非常清晰了。这段代码是特设多态的一个例子。

使用上述哪种概念部分取决于个人决定。我更倾向于在可能的情况下使用守卫，因为它们简洁、易于理解，并且完全省去了`if`语句。`case…of`结构在简单函数中很有用，显然生成的字节码非常相似，两种实现之间并无优劣之分。

如何在 Elixir 中实现这些 Erlang 示例？它们的语法略有不同，但在功能上是等价的，如示例 14-14 所示。

```
1   def always_return_42 do
2     42
3    end
Example 14-14.
```

该函数在`def`块中定义，表示这是一个公有或导出函数。私有函数可以在`defp`块中定义。

这个简单的函数也可以使用不同的语法在一行内定义，如示例 14-15 所示。

```
1   def always_return_42_short, do: 42
Example 14-15.
```

`do:`关键字是必要的，用于告诉编译器函数定义在同一行上。Elixir 中的模式匹配与 Erlang 相同。一个区别在于变量的赋值；参见示例 14-16。

```
1   v1 = 2 # -> 2
2   v1 = 3 # -> 3
3   ^v1 = 4 # -> (MatchError) no match of right hand side value: 4
Example 14-16.
```

在 Erlang 的世界里，第 2 行本应抛出异常，因为`v1`在第 1 行赋值后是不可变的。在 Elixir 中，重新赋值会在后台创建一个新的不可变变量，但保留了变量名。如果你像第 3 行那样使用脱字符（`ˆ`，称为固定运算符），你又回到了 Erlang 的原始行为，并且如果尝试为`ˆv1`赋值，会返回一个异常。

引入这种重新赋值的快捷方式在某些情况下可能导致问题，因此当重新赋值可能产生不利影响时，Elixir 编译器会打印出警告（参见下一节关于不可变性的讨论）。



### 不可变性

`不可变性`是函数式编程"黄金标准"的一部分。在许多函数式开发者看来，`不可变性`是区分优秀编程语言与糟糕编程语言的关键。

那么它到底是什么呢？假设你在编写汇编代码，内存中有一个变量作为方法的参数。汇编代码并不定义变量或方法这类结构。但另一方面，这恰恰是讨论`不可变性`最纯粹的例子；参见图 14-2。

![A434453_1_En_14_Fig2_HTML.jpg](img/A434453_1_En_14_Fig2_HTML.jpg)

图 14-2. 内存位置

你的变量只是一个内存位置，同一程序中的任何代码都可以更改该位置的值。事实上，许多编程语言也是如此，即使它们不像汇编那样简陋。C 语言家族编程语言尤其一直存在可变变量的问题，尽管危险程度不同。非常容易超出数组边界进行覆写（假设你有 8 位内存并采用大端序）。参见图 14-3。

![A434453_1_En_14_Fig3_HTML.jpg](img/A434453_1_En_14_Fig3_HTML.jpg)

图 14-3. 更多内存位置

16 位数据覆盖了红色背景的内存位置，很可能是程序员意料之外的。

面向对象语言也无法避免`不可变性`的问题。一个拥有公共属性、字段（无论它们在语言中如何称呼）的类，无法保护这些值不被类的使用者或派生类覆盖。

大多数开发者都意识到这一点，并小心地通过定义或约定来保护这些值。前者可能内置于语言中，例如 `protected`、`private` 或 `sealed` 关键字；后者则依赖开发团队关注其代码的影响。显然，基于约定的方法容易出错且并不可行。语言层面的保护也仅止于此，还需要开发者预见类、方法或属性的未来用途。

可变内存位置的关键问题在于副作用和运行时难以分析的缺陷。OOP 中的对象或类绑定状态和行为，其中状态可以是公共的或私有的。图 14-4 展示了糟糕的编程方式，但这在许多程序中都能看到。函数 `Peel()` 仅更新属性 `Peeled` 并返回 `void`。

![A434453_1_En_14_Fig4_HTML.jpg](img/A434453_1_En_14_Fig4_HTML.jpg)

图 14-4. 糟糕的编程

下一次调用 `Peel()` 将不会执行任何操作，或者更糟，会抛出异常"已削皮"。程序员在调用该方法之前必须先检查 `Peeled`。对象实例 `Potato` 的状态被改变，如果你在不同使用者之间共享此实例，访问该对象的代码需要以防御性方式实现，以应对可能的副作用。

这是一个简单的例子，它无法通过不可变内存位置来修复。这是 OOP 固有的流程。库函数可以将 `Potato` 的对象实例作为参数编写，如示例 14-17 所示。

```
1   Potato Peel(Potato p) {
2     Potato _p = p.clone();
3    _p.Peel();
4     return _p;
5   }
示例 14-17.
```

此函数返回一个新的 `Potato` 实例，但该属性稍后仍可被更改。只有使用支持`不可变性`的语言才能解决副作用问题。当然，编程纪律也可以防止副作用，但这不应成为程序员的责任，而且这也太容易出错了。

如果你对同一内存位置进行并发访问会发生什么？你不得不开始使用锁和其他变通方法以防止副作用，但这会引入一系列新问题，尤其是死锁。如果你曾在应用程序中使用过并发，你一定记得机器死机需要重启的时候。机器重新运行后，你站在它面前调试程序。将日志写入文件并反复重启机器，曾经是（现在也常常是）"解决方案"，如果管理层没有给你买昂贵的外部调试器的话。

纯函数式概念将写入磁盘或打印数据视为副作用。此外，赋值也被视为副作用，但更务实的方法允许在函数中赋值局部变量，同时禁止全局变量及其修改。

不可变值（"变量"）有哪些优点？

### 代码质量与调试

数据不可变消除了许多陷阱。特别是与 OOP 相比，通过`不可变性`，你只需知道当数据作为参数传入函数时，该数据不会被调用者或函数本身更改。如果，这实际上是第二个优点，你在调试程序时，不会遇到数据突然改变而完全不知道它何时发生以及代码中何处发生的情况。代码也可能更易于阅读。

### 数据一致性与状态

数据一致性与状态实际上是一种范式转变。OOP 关注状态。对象具有仅内部状态或对外暴露的状态。在函数式范式中，你管理的是数据。你传递的是不可变的数据，例如消息。消息可以包含数据模型值，我可以认为数据就是状态。在某种程度上，程序在任何给定时间都有一个状态。在事件溯源的理念中，事件是不可变数据，而调用事件意味着创建或重新创建程序的状态。

### 缓存与共享

由于数据是不可变的，你可以轻松缓存它，而无需担心在回读数据时改变其状态。你可以确信数据的值就是它应有的值。在此期间没有人能更改它。共享也是如此。回到在进程之间发送消息的例子，你可以从主管进程向多个进程发送消息。这些消息不会改变；无论发送给一个进程还是十个进程，它们都是相同的。

### 哈希键

不可变数据非常适合用作键。在 Erlang 的映射中，任何有效项都可以用作键，这完全得益于数据的不可变性。

### 函数正确性

不可变数据有助于确保函数的函数正确性。

并非所有事物都是非真即假，或非黑即白。许多命令式语言实际上是混合型语言，例如 Java、Scala、C#、F# 和 Python。它们将面向对象范式与函数式范式相结合，并支持闭包或 lambda 表达式、函数作为参数，而且可能拥有像字符串这样的不可变数据结构。

在描述了优点之后，所有数据都不可变的纯函数式方法也有缺点。

### 双向数据结构

并非所有东西都能用不可变数据轻松表达，例如双向结构。实现树或有向图这样的结构很容易，但双向结构则更具挑战性。向此类结构添加一个节点，你必须更新（根据定义）不可变的父节点为新创建的子节点。



#### 变通方案

如果要在面向对象语言中使用不可变性，就必须编写变通代码。上述 C# 示例克隆了输入参数以确保其不被修改。实际上，它是在不同的内存位置创建了一个新对象，并对该对象进行操作。返回值就是新对象，而旧对象保持不变。

当然，这并非真正的不可变性；它只是一种让原始对象看似不可变的技巧。调用者仍可以更改返回值，或将值复制回原始对象。

在之前的一个项目中，我不得不发明一个“不可变”列表，以防止其他开发者覆写数值。这本质上意味着创建新列表，并将旧列表的值复制到新列表中。复制操作可能会影响性能，而且无论如何都是一种额外开销。函数式语言也需要进行复制，但这是其语言内置的特性，可以通过引用技巧来避免复制值。

#### 阻力

阻力本身并非此概念真正的缺点，但由于转向不可变性这一概念需要改变固化的编程行为，许多开发者会拒绝这一概念。

“我一直都这么做。我不会改变。”我们听到过多少次这样的说法，或许我们自己也曾说过？

不可变数据需要不同的思维模式和软件设计。在没有支持不可变性的语言的情况下，就需要编写额外的代码，这些代码需要测试，并且可能引入新的缺陷。这种阻力是真实存在的，需要通过培训或使用相关库来克服。

最后几段的讨论只触及了不可变性的部分内容。它最大的优势还未提及。

### 并发

Erlang 也涉及并发进程的处理，为确保不发生数据不一致，你需要使用不可变数据。然而作为 I/O 的副作用，不一致仍有可能发生。如果使用了数据库或可变队列实现，那么语言层面的不可变数据也无济于事。程序员有责任避开这个陷阱。需要纪律性来避免可变性带来的陷阱。

正如你在第 tk 章所见，Elixir 改变了赋值语句的语法，但未改变其含义。即使一个变量被重新赋值为不同的值，编译器仍会在不同的内存位置创建一个不同的变量。

参考示例 14-18。

```
1   def assignment_warning(flag, v1) do
2     ret = if (flag) do
3             v1 = v1 + 21
4             :processed
5           else
6             :notprocessed
7           end
8     {ret, v1}
9   end
示例 14-18.
```

这是用 Elixir 编写的命令式代码。关键行是第 3 行和第 8 行。在第 3 行，参数 `v1` 被重新赋值为其值加 21。在第 8 行，`v1` 被返回给调用者。`v1` 应该是什么值？命令式程序员期望得到第 3 行的值；而函数式程序员则期望得到参数原来的值。

Elixir 编译器会抛出一个警告，如示例 14-19 所示。

```
warning: the variable "v1" is unsafe as it has been set inside
a case/cond/receive/if/&&/||.
Please explicitly return the variable value instead.
示例 14-19.
```

该示例做了输出截断；还有更多文本来解释警告的含义。当你运行该函数时，结果如示例 14-20 所示。

```
1   iex(1)> Assignment.assignment_warning true,21
2   {:processed,  42}
3   iex(2)> Assignment.assignment_warning false,21
4   {:notprocessed,  21}
示例 14-20.
```

这里的问题源于变量可能被重新赋值，这鼓励了命令式编程风格。实现此函数更地道的方式如图 14-21 所示。

```
1   def noassignment_nowarning(flag, v1) do
2     case flag do
3       true -> {:processed, v1+21}
4       _  ->  {:notprocessed,  v1}
5     end
6   end
示例 14-21.
```

根据我与 Joe Armstrong 的一封简短邮件交流，Erlang 和 Elixir 的区别在于，Erlang 会检查引用值，如果值不匹配，则会引发错误。在 Elixir 中，变量名也是一个值的引用，但引用会被改变，以便像命令式语言一样进行重新赋值，尽管存在上下文等限制。



### 映射（Maps）

映射是 Erlang 自第 17 版起引入的一种新类型，并在第 18 版中针对大型映射进行了增强。其他编程语言将其称为哈希表或字典。基本上，映射是键值对的集合。在 Erlang 的早期版本中，记录（records）是表达类似于数据库记录的数据结构的首选方式。而现在，使用映射可以表达例如 JSON 字符串这样的内容，将其作为映射中的键值对，并可以进行模式匹配。

创建映射的语法稍显冗长，但很直观。假设你想烘焙一个带有不同配料的披萨，请参见示例 14-22。

```
1   pizza_toppings_map() ->
2       #{{tomatosauce,spoon} => 3,
3         {mozzarella,slices} => 8,
4         {ham,slices} => 6,
5         {mushroom,spoon} => 2,
6         {spinach,spoon} => 2,
7         {onion,spoon} => 2,
8         {onionring,spoon} => 2,
9         {sausage,piece} => 1
10        }.
示例 14-22.
```

操作符 `=>` 用于设置元素的值，并将键与该值关联起来。一旦定义了映射，你就可以使用它来进行模式匹配、更新值，或从标准库中运行内置函数。

模式匹配通过操作符 `:=` 实现，如示例 14-23 所示。

```
1   pizza_topping_match_valid() ->
2       M = pizza_toppings_map(),
3       #{ {mozzarella,slices} := I} = M,
4      I.
5   %  maps_example:pizza_topping_match_valid(). -> 8
示例 14-23.
```

如果模式不存在，运行时将像其他模式匹配情况一样抛出异常。参见示例 14-24。

```
1   pizza_topping_match_invalid()  ->
2       M = pizza_toppings_map(),
3       #{ {butter,teaspoons} := I} = M,
4       I.
5   %  maps_example:pizza_topping_match_invalid().
6   %  -> exception error: no match of right hand side value #{{ham,slices} =>    6,
7   %  {mozzarella,slices}  =>   8,
8   %  {mushroom,spoon} => 2,
9   %  {onion,spoon}  =>   2,
10   %  {onionring,spoon}  =>   2,
11   %  {sausage,piece}  =>   1,
12   %  {spinach,spoon}  =>   2,
13   %  {tomatosauce,spoon}     =>     3}
示例 14-24.
```

如果你尝试使用 `=>` 操作符进行模式匹配，将会发生“非法模式（illegal pattern）”的编译错误。

这两个操作符都可以用于更新值，但它们的行为略有不同；参见 Joe Armstrong 的这篇博文：[`http://joearms.github.io/2014/02/01/big-changes-to-erlang.html`](http://joearms.github.io/2014/02/01/big-changes-to-erlang.html)。当然，更新操作会创建一个新的列表；原始列表是不可变的。`:=` 操作符将键保存在一个内存位置，由同一映射类型的多个实例共享，并且仅在新映射中为这些键关联值。参见示例 14-25。

```
1   pizza_topping_update_v1() ->
2       M = pizza_toppings_map(),
3       M1 = M#{{mozzarella,slices} := 5},
4       M1.
5   % -> #{{ham,slices} => 6,
6   %   {mozzarella,slices} => 5, % 从 8 改为 5
7   %   {mushroom,spoon} => 2,
8   %   {onion,spoon} => 2,
9   %   {onionring,spoon} => 2,
10   %   {sausage,piece} => 1,
11   %   {spinach,spoon} => 2,
12   %   {tomatosauce,spoon} => 3}

14   pizza_topping_update_v2() ->
15       M = pizza_toppings_map(),
16       M1 = M#{{mozzarella,slices} => 6},
17       M1.
18   % -> #{{ham,slices} => 6,
19   %   {mozzarella,slices} => 6, % 从 8 改为 6
20   %   {mushroom,spoon} => 2,
21   %   {onion,spoon} => 2,
22   %   {onionring,spoon} => 2,
23   %   {sausage,piece} => 1,
24   %   {spinach,spoon} => 2,
25   %   {tomatosauce,spoon} => 3}
示例 14-25.
```

你创建了一个具有相同键但新值的新映射。或者，你可以在更新的同时添加新键；参见示例 14-26。

```
1   pizza_topping_add()  ->
2       M = pizza_toppings_map(),
3       M1 = M#{{mozzarella,slices} := 5, {pepperoni,piece} => 3},
4       M1.
示例 14-26.
```

在这种情况下，你同时使用了两个操作符：`:=` 用于更新并将键保存在一个内存位置，`=>` 用于添加新的键值对。也可以只使用 `:=`，但这样键会被冗余存储。

`:=` 操作符的主要优点是避免意外添加键。编译器会检查键是否存在于映射中，如果不存在，则会停止编译并报错。

创建和模式匹配映射只是基本任务。标准库提供了许多用于处理映射的有用函数。

Elixir 有两种数据结构来表达键值对集合。第一种是类似于 Erlang 的映射。

在 Elixir 中创建你的示例在语法上与 Erlang 相似，如示例 14-27 所示。

```
1   def pizza_toppings_map() do
2       %{{:tomatosauce,:spoon} => 3,
3         {:mozzarella,:slices} => 8,
4         {:ham,:slices} => 6,
5         {:mushroom,:spoon} => 2,
6         {:spinach,:spoon} => 2,
7         {:onion,:spoon} => 2,
8         {:onionring,:spoon} => 2,
9         {:sausage,:piece} => 1
10        }
11   end
示例 14-27.
```

与 Erlang 最大的区别在于，为了实现相同的功能，需要混合使用库调用和映射语法，并且根据键的类型（是否为原子），输出结果也会有所不同。

考虑示例 14-28。

```
1   m1 = %{1 => "m1"}
2   m2 = %{:a1 => "m2"}
3   m1[1]               # -> "m1"
4   m1[2]             # -> nil
5   m2.a1              # -> "m2"
6   m2.b             # -> ** (KeyError) key :b not found in: %{a1: "m2"}
7   m2[:a1]           # -> "m2"
8   m2[:b]         # -> nil
示例 14-28.
```

每行上的注释显示了在 shell 中的输出。点语法，也称为严格语法，仅对原子有效，如果键不存在则会返回一个异常（第 5 和 6 行）。使用动态语法时，输出结果相同，不存在的键将返回 `nil`。

在你的 Erlang 示例中用于处理映射的函数，在 Elixir 中看起来像示例 14-29。

```
1   def pizza_topping_match_invalid() do
2        m = pizza_toppings_map()
3        Map.get m,{:butter,:teaspoons}
4   end

6   def pizza_topping_match_valid() do
7        m = pizza_toppings_map()
8        Map.get m,{:mozzarella,:slices}
9   end

11   def pizza_topping_update() do
12        m = pizza_toppings_map()
13        %{m | {:mozzarella,:slices} => 5}
14   end

16   def pizza_topping_add() do
17        m = pizza_toppings_map()
18        Map.put(m, {:pepperoni,:piece}, 3)
19    end

21   def pizza_topping_get_value() do
22        m = pizza_toppings_map()
23        %{{:mozzarella,:slices} => value} = m
24        value
25   end
示例 14-29.
```

根据用于检索值的方法不同，会产生不同的结果。

第 23 行展示了一种模式匹配的访问方式；`value` 中的值将是该键对应的值。这仅在键存在时有效；否则将引发异常。在第 3 行和第 8 行，你使用了 `Map` 库来获取键的值。如果键不存在，将返回 `nil`。

向映射添加键值对是通过 `Map.put` 实现的。第 13 行的更新语法在键不存在时会返回错误。在 Erlang 中，可以在一条语句中同时完成更新和添加。Elixir 使用 `|` 的更新语法让我们想起了列表处理中的头部和尾部。

Elixir 有一种特殊的数据结构，用于处理以原子为键的有序列表，其中相同的键可以在列表中多次出现。它们被称为关键词列表，你可以在示例 14-30 中看到。

```
1   def create_pizza_order() do
2     [{:margerita, 1},{:calzone, 2}]
3   end
```



```elixir
5   def add_to_order() do
6     kwl = create_pizza_order
7     kwl ++ [roma: 1]
8   end

10   def jump_the_queue() do
11     kwl = create_pizza_order
12     [roma: 1] ++ kwl
13   end

15   def add_the_same() do
16     kwl = create_pizza_order
17     kwl ++ [margerita: 2]
18   end
```

示例 14-30.

第 2 行的 `create` 函数表明，关键字列表实际上是元素为元组的列表。所有列表操作同样可以用于关键字列表。例如，第 7、12 和 17 行展示了连接运算符。关键字列表拥有一个特殊的库模块 `Keyword`，类似于映射和列表。

这种专门的数据结构用于 Elixir 函数中的选项传递。结合可选的圆括号以及作为最后一个参数的关键字列表，它可以用于构建领域特定语言（DSL）。

### 列表与元组

列表和元组是相似的数据类型；主要区别在于元组中元素的数量是固定的，而列表中则不是。不同的语法用于表示这一差异。

示例 14-31 展示了其在 Erlang 中的形式。

```erlang
1   %  tuple
2   {mozzarella,slices, 5, fun(a,b) -> {a,b} end }.

4   %  list
5   [mozzarella,slices, 5, fun(a,b) -> {a,b} end].
```

示例 14-31.

示例 14-32 展示了其在 Elixir 中的形式。

```elixir
1   # tuple
2   {:mozzarella,:slices, 5, fn(a,b) -> {a,b} end}

4   # list
5   [:mozzarella,:slices, 5, fn(a,b) -> {a,b} end]
```

示例 14-32.

如上述示例所示，列表和元组都可以包含任何值类型，混合了原子、数字和函数。

在内部，列表被表示为元素的链表，而元组在内存中按照元素定义的顺序存储。因此，通过索引在元组中获取元素是快速的；而其他与列表相关的操作（如添加或更新）则较慢。由于列表和元组中可以包含相同的值类型，使用哪一种取决于所需执行的操作。

在本书的许多示例中，元组作为函数调用的返回值出现。它们可以携带附加信息，例如在发生错误时。事实上，令人惊讶的是，在命令式语言中，我们在很长一段时间内并没有这样做。哪位年长的 Windows 开发者不记得示例 14-33 中 C/C++ 语句序列呢？

```c
1   #include 
2   #include

4   void ErrorExit(LPTSTR lpszFunction)
5   {
6       LPVOID lpMsgBuf;
7       LPVOID  lpDisplayBuf;
8       DWORD  dw  =  GetLastError();
9       FormatMessage(
10           FORMAT_MESSAGE_ALLOCATE_BUFFER |
11           FORMAT_MESSAGE_FROM_SYSTEM |
12           FORMAT_MESSAGE_IGNORE_INSERTS,
13           NULL,
14           dw,
15           MAKELANGID(LANG_NEUTRAL, SUBLANG_DEFAULT),
16           (LPTSTR)  &lpMsgBuf,
17           0, NULL );
18       lpDisplayBuf = (LPVOID)LocalAlloc(LMEM_ZEROINIT,
19          (lstrlen((LPCTSTR)lpMsgBuf) + lstrlen((LPCTSTR)lpszFunction) + 40)
20                                   * sizeof(TCHAR));
21       StringCchPrintf((LPTSTR)lpDisplayBuf,
22           LocalSize(lpDisplayBuf) / sizeof(TCHAR),
23           TEXT("%s  failed with  error %d:  %s"),
24           lpszFunction, dw, lpMsgBuf);
25       MessageBox(NULL, (LPCTSTR)lpDisplayBuf, TEXT("Error"), MB_OK);
26       LocalFree(lpMsgBuf);
27       LocalFree(lpDisplayBuf);
28       ExitProcess(dw);
29   }

31   void main()
32   {
33       if(!GetProcessId(NULL))
34          ErrorExit(TEXT("GetProcessId"));
35   }
```

示例 14-33.

在 Erlang 或 Elixir 中，你只需像示例 14-34 和 14-35 那样返回代码。

```erlang
1   {error,>}.
```

示例 14-34.

```elixir
1   {:error,"description"}
```

示例 14-35.

特别是在函数式语言中，我们发现列表被实现为单向链表，而面向对象语言则将列表实现为数组，类似于上述描述的元组。链表可以很容易地用于递归函数和不可变数据。其缺点是，在单向链表中，没有简单且高效的方法来更新或删除给定元素之前的元素。这就是为什么我们在 Erlang 和 Elixir 中看到许多使用头尾操作的列表算法。列表的连接意味着将新列表作为尾部链接到现有列表上；请参见示例 14-36。

```erlang
1   append([H|T], Tail) ->
2      [H|append(T, Tail)];
3   append([], Tail) ->
4      Tail.
```

示例 14-36.



该代码接收两个列表作为参数，并递归地分离出头元素和尾元素，直到头元素为空，同时尾元素变为将列表二附加到列表一之后的列表。参见示例 14-37。

```
1   1> listsexample:append([1,2,3],[4,5]).
2   [1,2,3,4,5]
示例 14-37.
```

同样的示例用 Elixir 语言表示，如示例 14-38 所示。

```
1   def append([h|t], tail) do
2       [h|append(t, tail)]
3   end
4   def append([], tail) do
5       tail
6   end
示例 14-38.
```

当然，你并不需要始终手动执行此操作，可以使用运算符，如示例 14-39 所示。

```
1   1> [1,2,3] ++ [4,5].
2   [1,2,3,4,5]
示例 14-39.
```

递归的头尾操作功能将在第 14 章中发挥作用。在本书的引言中，你曾见过一个类似于示例 14-40 的示例。

```
1   [I*10 || I <- lists:seq(1,10), I rem 2 == 0].
示例 14-40.
```

这被称为列表推导式（list comprehension），与 map 和 reduce 算法中的 map 部分相关。该语句的意思是：

*   生成一个包含数字 1 到 10 的列表。
*   通过计算每个列表元素对 2 取模，并取所有能被 2 整除的值来过滤此列表。
*   输出一个包含过滤后元素乘以 10 的新列表。

列表推导式需要一个生成器（generator）

```
I <- lists:seq(1,10)
```

和一个过滤器（filter）

```
I rem 2 == 0
```

同样的列表推导式用 Elixir 表示，如图 14-41 所示。

```
1   def comprehension_ex1() do
2     mod2? = fn(i) -> rem(i, 2) == 0 end
3     for i <- 1.10, mod2?.(i), do: i*10
4    end
示例 14-41.
```

你为了方便定义了一个匿名函数，并在列表推导式中将其用作过滤函数。

Elixir 也支持 `:into` 选项，用于将输出转换为不同的数据结构，因此你可以编写一个连接字符串的示例，如示例 14-42 所示。

```
1   def comprehension_ex2(list) do
2     for n  " "
3   end
示例 14-42.
```

该函数接收一个字符串元素列表，并返回一个由所有列表元素连接而成的字符串。`into` 选项不能转换为任意类型，但对于字符串或映射（map）的转换很有用。

列表的一个重要操作是归约（reduction）。例如，你想对列表中的所有算术值求和，如示例 14-43 所示。

```
1   def reduce(list) do
2   sum = fn(x, y) -> x + y end
3   list |> Enum.reduce(0, sum)
4   end
示例 14-43.
```

`Enum` 模块的 `reduce` 函数接收一个列表、一个累加器和一个函数。

![A434453_1_En_14_Figa_HTML.jpg](img/A434453_1_En_14_Figa_HTML.jpg) 管道操作符（Pipe Operator），`|>`

该操作符将左侧的输出（在示例中是列表）作为第一个参数传递给右侧的函数。

与 Erlang 相比，Elixir 中一些处理列表、映射或元组的库函数参数顺序有所改变。这不仅是为了规范化参数顺序，也是为了管道操作符能够正常工作。第一个参数始终是需要被处理的对象，其余所有参数随后跟上。

如下语句：

```
ListExample.reduce  [2,5,3.14]
```

将返回值 `10.14`，即列表中所有数字的总和。

Elixir 中的 `Enum` 模块有一个 `map_reduce` 函数。示例 14-44 来自项目中的 `dar_imagelib` 模块，用 Elixir 编写。

```
1   def getimagelist_as_string(imagelist) do
2     {_,s} = Enum.map_reduce(
3       (for n  " "),
4       [],
5       fn(name,acc) -> {name,List.insert_at(acc,-1,add_path(name))} end)
6     List.to_string(s)
7   end

9   defp add_path(filename) do
10     Path.join(DarImagelib.Mixfile.getconstant(:respath),filename)
11    end
示例 14-44.
```

该示例接收一个图片名称列表，通过将名称添加到常量路径来计算 URI，并返回每个 URI，末尾带有一个空格。

第 2 行是相关语句。`Enum.map_reduce` 函数接收一个列表（实际上是任何实现了 `Enumerable` 协议的对象），以及一个累加器和一个执行实际工作的函数。

累加器是必要的，用于在递归枚举步骤之间保持结果，因为你正在处理的列表是不可变的。reduce 函数接收已处理的列表参数和累加器作为参数，并返回一个包含元素和更新后累加器的元组。在示例中，新元素并非仅仅追加，而是插入到正确的位置（`-1`），以保持图片列表的原始顺序。

示例 14-45 展示了调用此函数的效果。

```
1   iex(1)> getimagelist_as_string(["image1","image2"])
2   "/path/to/res/image1 /path/to/res/image2 "
示例 14-45.
```

在 Erlang 和 Elixir 库中，还定义了许多其他对列表的操作。它们分别在 [Erlang](http://erlang.org/doc/man/lists.html) ³ 和 [Elixir](http://elixir-lang.org/docs/stable/elixir/Enum.html#content) ⁴ 手册中有详细描述。



### 递归

将递归称为函数式概念有些误导性。实际上，递归是所有编程语言中都会使用的概念。在 Erlang 和 Elixir 这类语言中，不同之处在于：对同一函数的尾部调用不会增加调用栈，因此可用于实现迭代。

什么是尾部调用？示例 14-46 展示了 C/C++ 中一个普通的非递归尾部调用：

```
1   int tailCall(int data) {
2         f1(data);
3         return f2(data);
4   }
示例 14-46.
```

这里，`f2` 是最后（“尾部”）一个调用。示例 14-47 展示了递归版本：

```
1   int recursiveTailCall(int data) {
2        f1(data);
3        return   recursiveTailCall(data);
4   }
示例 14-47.
```

我们的经验会告诉我们：`recursiveTailCall` 将会崩溃，因为它会无限运行，直到栈空间耗尽，运行时环境崩溃。当然，这个例子是故意写错来展示问题的。无限递归必须被视为一个错误。

例如，在 C 和 C++ 等语言中编程，过去和现在都面临着恰好陷入这种栈问题的风险，而且不仅限于递归调用。解决方案过去是，现在也仍然是：要么让编译器插入栈检查代码（这有时会显著影响性能，且并未解决问题），要么完全避免递归。

在 Erlang（和 Elixir）中，每个尾部调用都会被优化，这被称为 **尾部调用优化**。这意味着栈帧将被消除。这也意味着你可以创建无限循环，如示例 14-48 所示：

```
1   tailrecursiveloop(N) ->
2        io:format("∼w∼n", [N]),
3        tailrecursiveloop(N+2).

5   nontailrecursiveloop(N)  ->
6        io:format("∼w∼n", [N]),
7        2 * nontailrecursiveloop(N).
示例 14-48.
```

只有 `tailrecursiveloop` 会使 Erlang VM 的内存消耗保持稳定；`nontailrecursiveloop` 函数则会持续增长内存，最终崩溃，因为递归调用位于一个表达式中，无法被优化。从 Rebar3 shell 运行该示例，然后在你的机器上监控 beam 进程的内存。

如前所述，带尾递归优化的递归是实现循环的良好工具，并广泛用于操作列表或树等数据结构的库中。

示例 14-49 通过递归函数将列表中的所有元素值翻倍：

```
1   doublebody([H|T]) -> [2*H | doublebody(T)];
2   doublebody([]) -> [].
示例 14-49.
```

如果列表参数为空，返回的列表也将是空列表。在其他情况下，第 1 行的语句会递归处理列表，直到尾部 `T` 为空。像这样调用函数

```
recursionexample:doublebody([1,2,3]).
```

的输出将为

```
[2,4,6]
```

这是一个体递归函数的例子。过去，这类函数比尾递归函数慢，但 Erlang/OTP 指南指出现在情况已不再如此（参见[神话](http://erlang.org/doc/efficiency_guide/myths.html)：[尾递归函数比递归函数快得多](http://erlang.org/doc/efficiency_guide/myths.html) ⁵）。

你可以用尾递归方式编写该函数示例，如图 14-50 所示：

```
1   doubletailreversed(L) -> doubletailreversed(L, []).

3   doubletailreversed([],Acc) -> Acc;
4   doubletailreversed([H|T],Acc) -> doubletailreversed(T,[2*H|Acc]).
示例 14-50.
```

该函数接收一个列表作为参数，并调用一个带有累加器作为第二个参数的私有函数。在这个例子中，累加器是一个空列表，但在其他情况下，它可能是一个数字。

为什么要使用累加器？这是构建尾递归的一种概念。每次成功递归调用后，结果都会填充到累加器中。该概念中的另一个要素是必须有一个终止条件来停止递归。对于列表而言，这个条件就是空列表。

在该示例中，第 1 行调用了第 3 行和第 4 行中的私有函数。私有函数的参数是原始列表参数和一个作为累加器的空列表。第 3 行检查待处理的列表是否为空，并返回累加器。如果你向导出函数传递一个空列表，你也会得到一个空列表 `[]` 作为返回值。第 4 行使用列表的头部（第一个元素）和尾部（其余元素），将尾部作为参数进行递归调用（尾部可能为空），并用头元素的翻倍值更新累加器。在你的情况下，更新累加器意味着将结果作为头部添加到累加器列表中。将列表元素附加到列表开头比追加到末尾性能更高（参见列表与元组）。

调用

```
recursionexample:doubletailreversed([1,2,3]).
```

的结果将为

```
[6,4,2]
```

这是你想要的结果吗？对列表的处理导致了顺序反转。修复这个问题很容易；参见示例 14-51：

```
1   doubletail(L) -> doubletail(L,  []).

3   doubletail([],Acc) -> lists:reverse(Acc);
4   doubletail([H|T],Acc) -> doubletail(T,[2*H|Acc]).
示例 14-51.
```

除了函数名之外，唯一的改变在第 3 行。你调用了 `list:reverse` 对累加器进行反转以纠正顺序。

调用

```
recursionexample:doubletail([1,2,3]).
```

现在将按预期输出

```
[2,4,6]
```

有趣的是 Erlang 中 `lists:reverse` 的实现；参见示例 14-52：

```
1   reverse([]  =  L)  ->
2       L;
3   reverse([_]  =  L)  ->
4       L;
5   reverse([A,  B])  ->
6       [B,  A];
7   reverse([A, B | L]) ->
8        lists:reverse(L, [B, A]).
示例 14-52.
```

对于非平凡列表，`lists:reverse(list)`（元数 1）函数会调用元数为 2 的 `lists:reverse` 函数。反转算法实际上作为内置函数（BIF）实现，以利用 C 语言的优势，因为 `reverse` 在递归函数中经常作为尾部调用使用。第 8 行的 `lists:reverse` 调用调用的是 BIF。同样，如果你查看 Elixir 的 enumerable 协议的实现，会发现它也调用了相同的 BIF；参见示例 14-53：

```
1   # 可枚举协议
2   def reverse(enumerable) when is_list(enumerable) do
3   :lists.reverse(enumerable)
4   end
示例 14-53.
```

Elixir 在创建递归函数方面采用了相同的方法。假设你有一个包含嵌套列表和映射的映射，如示例 14-54 所示：

```
1   defmodule NestedMaps do

3    def nested_map() do
4       %{"configs" =>
5         [
6            [%{"kind" => "compute#accessConfig",
7             "name" => "External  NAT",
8             "natIP" => ["146.148.0.0","127.0.0.1"],
9             "type" => "ONE_TO_ONE_NAT"}
10            ],
11          [{:otherconfig,"Router"}]
12       ]
13      }
14     end

16     def get_nested_list(nm) do
17       %{"configs" => nestedmaplist} = nm
18       nestedmaplist
19     end

21     def get_nested_map_from_list(nm, nestedlevel) when nestedlevel < 1 do
22       nm
23     end

25     def get_nested_map_from_list(nm, nestedlevel) do
26       l = List.first(nm)
27       get_nested_map_from_list(l,nestedlevel-1)
28     end

30     def get_nested_map_value(nm, val) do
31       Map.get  nm,val
32       end
33   end
示例 14-54.
```


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。

---


函数`get_nested_map_from_list`接收一个`nestedlevel`数字，用于指示嵌套的列表层级数。当该数字变为 0 时，守卫条件`nestedlevel < 1`生效，并返回嵌套的映射或列表。之后，你可以从中检索所需的值（在此示例中，仅从第一个列表中检索），但该示例可以修改为设置要检索的列表索引，或传递一个将应用于该列表的函数参数。

代码行：

```
1   NestedMaps.nested_map
2     |> NestedMaps.get_nested_map
3     |> NestedMaps.get_nested_map_from_list(2)
4     |> NestedMaps.get_nested_map_value("natIP")
```

返回值`["146.148.23.208","127.0.0.1"]`。

如果一个递归函数调用另一个递归函数，则该函数被称为**蹦床函数（trampolined）**。这一概念在 Lisp 实现中使用，但也可用于在基于栈的语言中实现尾调用递归。在这种情况下，外部函数调用内部函数，但内部函数返回另一个函数的地址，然后由外部函数调用该函数。当返回时，第一个内部函数的栈会被清理。其缺点在于参数需要作为全局变量传递，且性能不如直接调用。这与续延传递风格（continuation passing style）编程相关。

### 高阶函数（Higher Order Functions）

高阶函数是指以其他函数作为参数，或返回一个函数（也可同时具备两者）的函数。该概念源自数学中的 Lambda 演算，但即使不理解其底层理论也可以使用。

从历史上看，高阶函数并非函数式语言的专属领域；请参见示例 14-55。

```
1   #include 
2   #include "printlib.h"

4   int int_print_func(int x)
5   {
6         printf( "%d\n", x );
7   }

9   int main()
10  {
11        // declared in printlib.h as: void print_func(void*(*func)(int));
12        print_func(int_print_func(42));

14       return 0;
15  }
示例 14-55.
```

这个简短的 C++程序定义了一个函数`int_print_func`，它遵循声明`void*(*func)(int)`。该声明是一个函数指针声明，而`int_print_func`实现了它。`_print_func`将实现函数的地址（“指针”）作为参数；它的意思是：给我一个接受 int 类型参数并返回任意类型的函数。这是一个过去的 C++简单示例；如今我们会使用 Lambda 函数，其语法更为复杂。在控制台打印“Hello world”的代码是`auto func = [] () { cout << “Hello world”; }; func();`，如果这段代码包含在一个正常的`main()`函数中。

Erlang 和 Elixir 允许以简单的语法将函数作为参数传递，可以是匿名函数，也可以通过变量传递。请参见示例 14-56。

```
1   call_function(F, A) -> F(A).

3   call_with_fun() ->
4       call_function(fun(N) -> N*N end, 5).

6   call_with_variable() ->
7       Sqfunc = fun(N) -> N*N  end,
8       call_function(Sqfunc,4).

10  direct_call() ->
11      fun(N) -> N*N end(3).
示例 14-56.
```

你定义了一个名为`call_function`的函数，它有两个参数：一个函数`F`和一个供函数`F`使用的参数`A`。函数体随后使用`A`调用`F`。

函数`call_with_fun`使用`call_function`，传入一个匿名函数和参数 5，因此结果是 25。函数`call_with_variable`首先定义了函数变量`Sqfunc`，然后以`Sqfunc`作为第一个参数、4 作为第二个参数调用`call_function`，因此结果是 16。函数`direct_call`直接调用匿名函数并传入参数，返回 9。

Elixir 的实现与 Erlang 的实现等效，但语法上略有差异；请参见示例 14-57。

```
1   def call_function(function,a) do
2       function.(a)
3   end

5   def call_with_fn() do
6       call_function(fn n -> n*n end,5)
7   end

9   def call_with_variable() do
10       sqfunc = fn n -> n*n  end
11       call_function(sqfunc,4)
12  end

14  def direct_call() do
15      fn n -> n*n end.(3)
16   end

18  def call_with_variable_shorthand() do
19       sqfunc = &(&1*&1)
20       call_function(sqfunc,4)
21  end

23  def direct_call_shorthand() do
24      (&(&1*&1)).(3)
25  end
示例 14-57.
```

请注意第 2 行的语法。调用函数时必须使用点号；否则编译器会报错，提示`function/1`未定义。从函数`direct_call`来看，点号也很有意义，其中定义了匿名函数，点号告诉编译器该函数将被调用（第 15 行）。

Elixir 为匿名函数提供了一种简写语法，如第 19 行和第 24 行所示。&符号和括号告诉编译器定义了一个匿名函数，而`&1`表示传入该匿名函数的第一个参数。

你可以在标准库中找到函数参数的使用场景，例如谓词函数用于迭代器、过滤器和归约实现。这对于像 C#这样的面向对象语言同样适用。

关于高阶函数的章节如果不提及柯里化（currying）将是不完整的。这是一种由数学家[哈斯凯尔·库里（Haskell Curry）](https://en.wikipedia.org/wiki/Haskell_Curry)⁶在 20 世纪 60 年代推广的技术。其本质是从具有大于 1 的元数（即多个参数）的函数创建出元数为 1（即一个参数）的函数。

语言 Haskell 不出意外地自动支持柯里化，因此所有函数都只有一个参数。在 Haskell 中，像这样的语句：

```
take 2 [1, 3, 5, 7, 9]
```

会将 2 应用于`take`，并返回一个函数，该函数接受一个列表作为参数，并返回该列表的前 2 个元素。你也可以自行实现，同样在 Haskell 中：

```
take2 = take  2
take2 [1, 3, 5, 7, 9]
```

在 Erlang（示例 14-58）和 Elixir（示例 14-59）中，你可以通过编写额外的函数来实现部分求值，从而达到柯里化的效果。

```
1   multiply(X, Y) -> X*Y.
2   doubler() -> fun(X) -> multiply(2, X) end.

4   curry() ->
5       C = doubler(),
6       C(21).
示例 14-58.
```

```
1   def multiply(x,y) do
2       x*y
3   end

5   def doubler() do
6       fn x -> multiply(2,x) end
7   end

9   def curry() do
10       c = doubler()
11       c.(21)
12  end
示例 14-59.
```

函数`doubler`返回一个函数，该函数以 2 作为第一个参数调用`multiply`。对返回函数的调用随后会调用`multiply`，并将第一个参数固定为 2，从而将第二个参数加倍。两个示例的结果都是 42。你已经将一个元数为 2 的函数（`multiply`）柯里化为了一个元数为 1 的函数（`doubler`）。



### 续延传递

续延传递（continuation-passing）是一种人们在不自知的情况下使用的概念。例如，C# 中的 `async` 和 `await` 关键字（很快也会出现在 ECMAScript 7 中）；参见示例 14-60。

```
1   async Task GetData() {
2           return await LengthyOperation();
3           // 声明为 async Task LengthyOperation()
4   }
示例 14-60.
```

执行过程会在第 2 行暂停，其他操作将继续进行。当接收到返回值时，`GetData()` 会将结果返回给调用函数，该函数也是 `async`。换句话说，我们可以说在第 2 行保存了一个续延，即调用 `LengthyOperation` 时的执行状态。

如果你此刻联想到单子（monad），那是对的（请参见 Haskell 中的 [Continuation Monad](http://hackage.haskell.org/package/mtl-2.0.1.0/docs/Control-Monad-Cont.html) ⁷）。如果你联想到 `goto`，那也是对的。依赖于异步事件在代码中跳转，会使调试或理解程序的控制流变得非常困难。

以续延传递风格（CPS）编写代码，意味着你可以将续延作为函数显式地传递给其他函数。这些续延函数会“告诉它接下来该做什么”。通过调用续延函数，调用函数表示它已经准备好继续执行。

CPS 可以用于界面编程，或者用于耗时较长或时间未知的计算。一个有趣的例子是惰性序列，例如流（streams）。语言 Clojure 以一种[方式](http://clojure.org/reference/lazy) ⁸实现了这一点：一个类似于其他语言中迭代器对象的函数会同时返回一个值和一个续延函数。这有助于遍历可能无限长的序列。

Erlang 和 Elixir 在其语言中并不直接支持续延，但通过匿名函数和尾递归，可以实现续延传递风格。

以下代码展示了通用的续延传递风格示例。函数 `initiate` 依次调用下一个函数，直到你发送停止消息来终止该过程。

对于 Erlang，参见示例 14-61。

```
1   continue(A,F) ->
2       F(A).

4   initiate(A) ->
5        case A of
6           {ok,1} -> continue({ok,2},fun continueB/1);
7          _ -> error
8        end.

10   continueB(A) ->
11       case A of
12          {ok,2} -> continue({stop},fun continueC/1);
13           _ -> error
14       end.

16   continueC(A) ->
17       case A of
18          {stop} -> {stopped}
19       end.
示例 14-61.
```

对于 Elixir，参见示例 14-62。

```
1   def initiate(a) do
2        case  a  do
3            {:ok,1} -> continue({:ok,2},&continueB/1)
4            _  ->  :error
5        end
6   end

8   defp continue(a,f) do
9      f.(a)
10   end

12   defp continueB(a) do
13      case a do
14         {:ok,2} -> continue({:stop},&continueC/1)
15         _ -> :error
16     end
17   end

19   defp continueC(a) do
20      case a do
21         {:stop} -> {:stopped}
22         _ -> :error
23      end
24    end
示例 14-62.
```

这个通用示例非常简单；更高级的代码可以在 Elixir 创始人 Jose Valim 的这个 [stackexchange](http://codereview.stackexchange.com/a/51548) [回答](http://codereview.stackexchange.com/a/51548) ⁹ 中找到。提示：Elixir 示例中的 & 符号表示定义了一个匿名函数（参见高阶函数部分）。

注意：

- 没有尾递归优化的续延传递最终会导致栈增长，并引发运行时问题。
- 使用续延函数意味着一个潜在的并发过程将被分解为多个 lambda 表达式，这些表达式会一个接一个地计算，很可能在单个线程上执行。

### 闭包

闭包的概念是许多编程语言的一部分，无论是函数式还是命令式语言。名称各不相同，从 lambda（Java）到 delegate（C#）再到 block（Objective C）。

闭包通过将值绑定到环境来保持上下文中的不可变状态。值在函数创建时定义于函数外部，并且在函数调用之前不会改变。闭包是函数的一个实例；匿名函数是函数类型的字面量，类似于类和对象实例之间的关系。

以下示例将一个原子列表（`initiate_closure`）映射到匿名函数，并在 `print_closure` 中将其打印到控制台。参见示例 14-63。

```
1   initiate_closure() ->
2       [tomato,onion,cheese].

4   print_closure() ->
5       L = initiate_closure(),
6       lists:map(fun(A)-> io:format("∼p∼n", [A]) end, L).
示例 14-63.
```

得益于管道操作符 `|>`，Elixir 的实现更加直观且易于阅读，尽管匿名的 `&` 操作符使其稍显隐晦；参见示例 14-64。

```
1   def initiate_closure do
2       [:tomato,:onion,:cheese]
3           |> Enum.map &(fn () -> &1 end)
4   end

6   def print_closure do
7       initiate_closure
8           |> Enum.each &(IO.puts(&1.()))
9    end
示例 14-64.
```

在 `initiate_closure` 中，你将原子映射到函数，返回值是一个函数列表。这个列表随后被用来打印出原子字符串。



### 惰性求值

当任何编程语言中的代码遇到一个表达式时，它需要决定（如果它能决定的话）该表达式是立即求值，还是在需要该表达式的值时才求值。

![A434453_1_En_14_Figb_HTML.jpg](img/A434453_1_En_14_Figb_HTML.jpg) 惰性求值 vs. 短路求值

假设你有如下语句：

```
if (1 == 2 && 1 = 1) {do_something();}
```

函数 `do_something()` 绝无可能被调用。你可能会关心第二个表达式 (`1 = 1`) 是否会被求值。如果它不被求值，那么你所说的就是短路求值。

在我们这个行业里，经常会有关于这算不算是惰性求值的讨论。由于本例中的第二个表达式从未被求值，严格来说它当然不属于惰性求值。

当一次性获取结果在时间或内存上开销过大时，就需要延迟求值。例如数据流或列表，尤其是从数据存储中检索时。

在函数式语言中，你可以通过将表达式包装在一个匿名函数中来强制进行惰性求值，如示例 14-65 所示。

```
next(N) -> [N|fun() -> next(N+1) end].
示例 14-65.
```

该表达式仅在调用包装它的函数时才被求值。事实上，这是一个**续体传递**的例子。当你首次调用 `next` 时，调用者并不清楚会返回什么。示例中的匿名函数只给出了下一个数字，但它也可以更复杂，例如，从流中检索下一个值。

匿名函数和递归函数是在实现惰性求值时可能用到的语言特性。

与惰性求值实现相关的还有**记忆化**，这是一种降低程序计算复杂度的优化技术。复杂度通常用大 O 表示法表示，如 `O(n)` 或 `O(n log n)` 等。该技术的核心是缓存计算结果，这样当一个表达式需要被多次求值时，就不必重复计算。据我所知，目前还没有一种编程语言能自动实现记忆化。如果你想使用它，就必须自己实现。如前所述，使用记忆化的唯一原因就是性能。

Elixir 中 `Stream` 模块的库函数使用惰性求值，而 `Enum` 模块中的函数则是**急切求值**的，这意味着它们会立即求值。

### 引用透明性

本章中的函数式编程概念通常基于数学原理。在数学中应用一个函数时，我们可以用函数的值替换该函数，而不会改变整体结果。在编程中，我们并不能总是确保这一点；例如，考虑错误或异常。

编程中的**引用透明性**意味着，我引用一个表达式还是这个表达式的结果并不重要。这对于程序的其余部分应该是透明的，并且完全不应该改变程序的输出结果。

![A434453_1_En_14_Figc_HTML.jpg](img/A434453_1_En_14_Figc_HTML.jpg) 引用透明性、确定性和幂等性

一个**确定性**的程序或函数对于给定的输入总是返回相同的结果。根据这个定义，所有确定性的表达式也是引用透明的。

反之则不成立：一个非确定性函数可能是返回一个随机数，或是基于随机输入（如时间）进行加密的函数。尽管存在争议，但这个函数仍然可以是引用透明的。

**幂等性**与确定性和引用透明性类似：使用相同输入多次运行一个函数，首次运行后，它总会返回相同的结果。第二次对数据存储进行插入操作时，不应更改数据。一个（令人惊讶的）例子是 C 语言的 `include` 文件：如果它在第一次包含后借助 `#ifdef/#define` 阻止了另一次包含，那么它被认为是幂等的。

让我们重新审视之前讨论过的带有**柯里化**的函数。参见示例 14-66。

```
1   def multiply(x,y) when is_number(x) and is_number(y) do
2      x*y
3   end

5   def doubler() do
6      fn x when is_number(x) -> multiply(2,x)   end
7   end
示例 14-66.
```

函数 `multiply` 将两个数相乘，而函数 `doubler` 返回一个将乘数固定为 2 的单参数函数，因此给定的数字将被乘以 2。

你可以用数字调用函数 `doubler`，并且总是得到相同的结果。如果你用字符串作为参数调用，则会得到一个错误；因此，该函数对于所有输入来说并不是确定性的。参见示例 14-67。

```
1   iex(1)> c = Currying.doubler
2   #Function
3   iex(2)> c.(1)
4   2
5   iex(3)> c.("a")
6   ** (FunctionClauseError) no function clause matching in anonymous fn/1 in Curryi\
7   ng.doubler/0
8        currying.ex:18: anonymous fn("a") in Currying.doubler/0
示例 14-67.
```

那么，它现在是否具有引用透明性？有人会说是，也有人会说不是。它显然不纯粹，但这是一个完全不同的话题，我不打算深入讨论。很明显，我们不能简单地将函数调用替换为结果；结果可能是一个数字，也可能是一个异常。另一方面，我们可以为函数添加**守卫**，以表明我们只想处理数字类型的参数。如果我们使用静态类型语言，这个调用根本无法编译通过。因此，上述函数是否具有引用透明性取决于上下文。

在 Erlang 和 Elixir 中，我们可以实现引用透明性，但语言本身并没有给我们带来太多帮助。作为开发者，我们必须确保克服动态类型带来的问题。

一个有趣的想法是将设计单元测试与引用透明性的概念结合起来。如果所有被测试的单元都是引用透明的，那么所有测试的质量可能会更高。否则，我们不得不担心某个副作用或输入变体根本没有被测试到，并可能在运行时作为错误出现。

引用透明性无疑是由函数式编程引入的，但在面向对象编程语言中，并没有限制不能引入同样的思想。

脚注 1

[`http://erlang.org/doc/man/maps.html`](http://erlang.org/doc/man/maps.html)

  2

[`https://msdn.microsoft.com/en-us/library/windows/desktop/ms680582(v=vs.85`)`.aspx`](https://msdn.microsoft.com/en-us/library/windows/desktop/ms680582(v=vs.85).aspx)

  3

[`http://erlang.org/doc/man/lists.html`](http://erlang.org/doc/man/lists.html)

  4

[`http://elixir-lang.org/docs/stable/elixir/Enum.html#content`](http://elixir-lang.org/docs/stable/elixir/Enum.html#content)

  5

[`http://erlang.org/doc/efficiency_guide/myths.html`](http://erlang.org/doc/efficiency_guide/myths.html)

  6

[`https://en.wikipedia.org/wiki/Haskell_Curry`](https://en.wikipedia.org/wiki/Haskell_Curry)

  7

[`http://hackage.haskell.org/package/mtl-2.0.1.0/docs/Control-Monad-Cont.html`](http://hackage.haskell.org/package/mtl-2.0.1.0/docs/Control-Monad-Cont.html)

  8

[`http://clojure.org/reference/lazy`](http://clojure.org/reference/lazy)

  9

[`http://codereview.stackexchange.com/a/51548`](http://codereview.stackexchange.com/a/51548)

# 15. 类型创建概念



### DSL 与元编程

领域特定语言（`DSL`）起源于声明式编程。其理念是沿着逻辑域链条向上延伸，直至拥有极高层次的函数，从而隐藏部分函数实现与调用的复杂性。

一个典型例子是 `SQL`。只需编写 `CREATE TABLE`，提供表名并可选择指定数据库名称，系统便会使用默认设置创建数据库表。用户无需了解其实现原理，非开发人员也能使用这种声明式风格。

开发领域的其他例子包括 `HTML` 和 `CSS`。软件开发之外的 `DSL` 则包括基于文本的冒险或角色扮演游戏。诸如 `turn`、`attack` 和 `view` 等命令，是对游戏中代码里复杂程度不一的功能的快捷方式。通过鼠标点击屏幕上的像素区域来进行攻击或防御，则可定义为一种可视化 `DSL`。

![A434453_1_En_15_Figa_HTML.jpg](img/A434453_1_En_15_Figa_HTML.jpg)

#### 元编程

Meta 一词源于希腊语，本意为“之后”或“超越”。哲学家们探讨形而上学，即超越物理世界的抽象世界。在融入其他语言时，其含义略有演变，常被用作“关于”之意。道格拉斯·霍夫施塔特（《哥德尔、埃舍尔、巴赫》，1979 年）使术语“元”得以流行。在软件开发中，我们常提及元数据，意指关于数据的数据。元编程则是在更高的抽象层次上进行编程，将程序或编程语言视为数据。开发者可以操作代码、在运行时编写代码或对其进行分析。

在编程中，`DSL` 常用于实现元编程。我们首先会探讨宏，然后探索其他更复杂的方式。

自早期编程语言起，宏就已经存在。`MASM` 即宏汇编器。`C` 语言则因其宏而闻名（或臭名昭著，取决于你对 `C` 的喜爱程度），如示例 15-1 所示。

```
#define multiply( x1, x2 ) ( x1 * x2 )
示例 15-1。
```

预处理器在使用宏时会将其展开到源代码中，因此这是一种定义 `DSL` 的方式，但受限于宏定义的约束。

Erlang 语言同样支持宏。其语法略显怪异，但能正常工作。有一些预定义的宏，如 `?MODULE` 或 `?FILE`，它们经常在源代码文件中被使用。

示例 15-2 在第 1 到第 3 行定义了一些宏，并在 `read_binary_test` 函数中使用它们。

```
1   -define (FILETESTCONTENT, >).
2   -define (FILETEST, "filetest").
3   -define (DARDB, "dar").

5   read_binary_test() ->
6       R = dar_gfslib_process_files:read_binary(?FILETEST,?DARDB),
7       ?assertEqual({ok,?FILETESTCONTENT},   R).

9   % 展开为：
10   read_binary_test() ->
11       R = dar_gfslib_process_files:read_binary("filetest","dar"),
12       ?assertEqual({ok,>}, R).
示例 15-2。
```

Erlang 宏的工作原理与 C 宏类似，实际上是在将代码编译成字节码之前，替换代码中的字符串。在示例 15-3 中，宏仅注入了字符串常量，但宏体可以比简单的字符串常量稍微复杂一些。

```
1   -define(IF(A,T,F),
2      begin
3        (case (A) of true->(T); false->(F) end)
4      end).

6   is_true(A) ->
7     ?IF(A,{ok,A},{error,A}).

9   % 展开为：
10   is_true(A) ->
11     case (A) of true->{ok,A}; false->{error,A} end.
示例 15-3。
```

这里定义了一个 `IF` 宏，用于测试布尔表达式是真还是假。`is_true` 函数使用此宏来返回 `ok` 或 `error`。

调用该函数时，你会得到预期的结果，参见示例 15-4。

```
1   1> macrosexample:is_true(1>2).
2   {error,false}
示例 15-4。
```

当然，宏也可以定义其他语句，比如调用函数，参见示例 15-5。

```
1   -define(IF2(B,T,F),
2      begin
3        (case (B) of true-> (T()); false->(F()) end)
4      end).
```



```erlang
6   send_message_to_next_actor(B) ->
7     ValidOrder = {pizza,margherita},
8     T = fun() -> self() ! {order, {pizza,margherita}, takeaway} end,
9     F = fun() -> self() ! {noorder, B} end,
10     ?IF2(B == ValidOrder,T, F).
```
示例 15-5.

此示例定义了宏 `IF2`，该宏期望函数作为参数 `T` 和 `F`，并根据布尔表达式 `B` 调用它们。这些函数向模块自身发送一条消息以便进行测试，但也可以是其他模块或注册节点。

如前所述，宏只是在软件开发中实现元编程的一种方式。另一种方式是直接操作 AST（抽象语法树）。

你也可以在 Erlang 中操作 AST，但 Elixir 将元编程提升到了新高度。该语言的部分功能构建于宏之上，与 Erlang 不同的是，这些宏不仅仅是扩展器，还能操作 AST。这些宏在编译时运行并生成字节码。

![A434453_1_En_15_Figb_HTML.jpg](img/A434453_1_En_15_Figb_HTML.jpg) 同像性语言

术语“同像性语言”指的是，用该语言编写的程序，其内部表示可以通过该语言的语法来表达。这也意味着代码可以作为数据进行操作。例如，[`Lisp`](http://www.mprove.de/diplom/gui/kay69.html) 就是这类语言之一。Elixir 也被认为是一种同像性语言。

在 Elixir 中定义宏的一个简单示例是检查一个数字是否为偶数；见示例 15-6。

```
1   defmodule Macros do
2     defmacrop even?(n) do
3       quote do rem(unquote(n),2) == 0 end
4     end

6     def is_even?(n) do
7       even?(n)
8     end
9   end
```
示例 15-6.

示例中的宏是模块私有的（`defmacrop`），并在函数 `is_even?` 中使用。

神奇之处在于 `quote` 和 `unquote`，它们本身也是宏。`quote` 提供了表达式的内部表示；见示例 15-7。

```
1   iex(1)> num = 3
2   3
3   iex(2)> quote do rem(unquote(num),2) == 0 end
4   {:==, [context: Elixir, import: Kernel],
5    [{:rem, [context: Elixir, import: Kernel], [3, 2]}, 0]}
```
示例 15-7.

该表示是一个包含嵌套列表和元组的元组。

- 示例中的第一个元素是原子 `:==`，即函数名。
- 第二个元素是元数据，在这里是导入该函数的模块。
- 第三个元素是一个参数列表，在这里有两个参数：第一个是函数 `rem` 对应的元组（即 `==` 左侧），第二个是 `0`（即 `==` 右侧）。
- `rem` 函数（原子 `:rem`）具有与 `==` 相同的元数据，并且也包含两个参数的列表。其中第二个参数是 `2`，是宏中的一个常量。
- `rem` 函数的第一个参数是 `num`，即宏的参数。`unquote` 从第 1 行定义的变量中获取值，并将其注入到该表示中。

这个元组实际上就是用 Elixir 表示的抽象语法树，这也是 Elixir 被归为同像性语言的原因。

你还可以获取宏的文本表示形式；见示例 15-8。

```
1   iex(1)> num = 3
2   3
3   iex(2)> Macro.to_string(quote do rem(unquote(num),2) == 0 end)
4   "rem(3, 2) == 0"
```
示例 15-8.

`Macro` 模块中的 `to_string` 函数接收 AST 并返回一个字符串，其中包含将注入代码中的宏文本。

![A434453_1_En_15_Figc_HTML.jpg](img/A434453_1_En_15_Figc_HTML.jpg) 内部 DSL 和外部 DSL

Elixir 中的宏可用于创建内部 `DSL`，这是一种领域特定语言，它利用语言结构使其看起来像另一种语言，或者在 Elixir 的案例中，用于扩展该语言。例如，`defmodule` 虽然看起来像语言关键字，实则是一个宏。

外部 DSL 需要进行解析才能转换为另一种语言。例如，LESS 是一种用于定义网页样式的 `DSL`，然后会被转换为 CSS。

掌握了这些知识可以做什么呢？

示例 15-9 是你可以用 [Ecto](https://github.com/elixir-ecto/ecto)（一种与数据库交互的 DSL）编写的语句。

```
1   query = from w in Weather,
2           where: w.prcp > 0 or is_nil(w.prcp),
3           select: w
```
示例 15-9.

一些读者可能会想起 C#，它在 .Net 框架中拥有用于 Linq 表达式的 DSL。在 C# 中，匿名函数用于实现这种 DSL。Elixir 则使用宏；例如，`from` 就是示例 15-10 中展示的宏。

```
1   # 来自 https://github.com/elixir-lang/ecto/blob/master/lib/ecto/query.ex
2   defmacro from(expr, kw \\ []) do
3       unless Keyword.keyword?(kw) do
4         raise ArgumentError, "second argument to `from` must be a keyword list"
5       end

7       {quoted, binds, count_bind} = From.build(expr,__CALLER__)
8       from(kw,__CALLER__, count_bind, quoted, binds)
9     end
```
示例 15-10.

该宏接收一个表达式（在这里是 `w in Weather`）和一个关键字列表作为参数。示例 15-9 的第 2 行和第 3 行展示了该关键字列表。关键字列表的语法允许在关键字列表是函数的最后一个参数时，将方括号（指示列表）省略。然后，所有参数都被用于构建一个函数调用表达式，调用名为 `from` 的函数；见示例 15-10 的第 8 行。类似的宏也可以在 Web 框架 Phoenix 中找到，例如用于定义路由。

Elixir 中的宏非常强大，因为它们可以在编译时运行代码，因此可用于在编译时引发异常或记录日志。它们还可用于定义混入。


### Mixin（混入）

混入（Mixin）的概念是指在不修改接收者的情况下注入代码，该接收者可以是面向对象语言中的类、JavaScript 等语言中的对象，也可以是 Ruby 中的模块。

使用混入的原因是为了实现通用功能的代码复用，而无需依赖面向对象语言中的继承实现。接口及类似机制并非真正的替代方案，因为它们只定义了行为，需要针对每种情况单独实现。

Erlang 没有提供混入机制。Elixir 利用其宏特性提供了一种定义混入的方式。

当你包含一个模块时，可以通过不同方式实现。使用 `use` 关键字，你可以告诉编译器在你想要包含的模块中运行一个特殊的宏；参见示例 15-11。

```
1   defmodule RecipeMixins do
2     defmacro __using__(_opts) do
3       quote location: :keep do
4         def print(l) do
5            IO.puts(inspect l)
6         end
7         defoverridable [print: 1]
8       end
9     end
10   end

12     defmodule VegetableStew do
13       use RecipeMixins
14       def cook() do
15         l = %{{:carot,:piece} => 3,
16            {:onion,:piece} => 2,
17            {:tomato,:piece} => 2
18           }
19          # do something
20            print(l)
21       end
22     end

24     defmodule BeefStew do
25       use RecipeMixins
26       def cook() do
27         l = %{{:carot,:piece} => 3,
28            {:onion,:piece} => 2,
29            {:tomato,:piece} => 2,
30            {:beef,:grams} => 250
31           }
32           # do something
33           %{{:beef,:grams} => g} = l
34           print(g)
35       end

37       def print(g) do
38       IO.puts(("How much beef? "  inspect g)  " grams")
39       end
40    end
示例 15-11.
```

从第 2 行开始的 `using` 宏定义了一个函数，该函数接受一个变量作为参数，并将其值发送到控制台。

另外两个模块没有定义 `print` 函数，但在执行以下代码后：

```
use RecipeMixins
```

这些模块就可以使用在 `RecipeMixins` 模块的 `using` 宏中定义的 `print` 函数。

示例中的第 7 行将元数为 1 的 `print` 函数定义为可覆盖的：

```
defoverridable [print: 1]
```

`BeefStew` 模块正是这样做的，并覆盖了该函数。当你运行这两个模块的 `print` 版本时，会得到不同的输出；参见示例 15-12。

```
1   iex(1)> VegetableStew.cook
2   %{{:carot, :piece} => 3, {:onion, :piece} => 2, {:tomato, :piece} => 2}
3   iex(2)> BeefStew.cook
4   How much beef? 250 grams
示例 15-12.
```

在面向对象语言中，装饰器模式即使在运行时也可以用来注入行为。其工作方式是定义一个接口，并在应该使用该行为的类型中实现该接口。在 Elixir 中可以采用类似的方法，通过定义一个协议并为某些类型实现它（参见第 tk 章）。

另一种类似于混入的面向对象模式是访问者模式，该模式通过抽象类（C++、C#）或接口（Java）实现。

### 多态

多态是一组不同的概念，许多定义存在重叠。它们的共同点是：一种类型可以在不改变原始功能的情况下改变其表现形式。

在面向对象的世界中，多态通常指子类型（包含多态）和模板或泛型（受限参数多态）。此外还有特设多态（ad hoc polymorphism）这一术语。它可以指运算符重载和函数重载；有时也被称为虚函数。

在 Java、C++ 和 C# 中都可以看到所有这些类型。借助这些机制，面向对象开发者可以构建共享行为或功能的类型层次结构。

在动态类型语言中，如果没有可用的类型信息，我们称之为非受限参数多态，也称为鸭子类型（duck typing）。

Erlang 可以表达多态，但方式与面向对象语言不同。首先让我们看一个基于类型（某种意义上）的多态示例 15-13。

```
1   cookstew_typebased({S,I}) when {S,I} == {vegetable,I} ->
2     io:fwrite("It is a vegetable stew∼n");
3   cookstew_typebased({S,I}) when {S,I} == {beef,I} ->
4     io:fwrite("It is a beef stew∼n");
5   cookstew_typebased(_) ->
6     io:fwrite("Unknown stew∼n").
示例 15-13.
```

函数 `cookstew_typebased` 根据参数的不同表现出不同的行为。要调用它，请使用示例 15-14 中的代码。

```
polymorphism:cookstew_typebased({beef,[]}).
示例 15-14.
```

或者你也可以按照示例 15-15 所示的方式调用它。

```
polymorphism:cookstew_typebased({beef,{ingredients,[]}}).
示例 15-15.
```

它将返回 “It is a beef stew”。

这个示例看起来不太优雅，实际上它不被认为是良好的 Erlang 代码。让我们重构这个函数，改用模式匹配；参见示例 15-16。

```
1   cookstew_patternmatching({vegetable,_I}) ->
2     io:fwrite("It is a vegetable stew∼n");
3   cookstew_patternmatching({beef,_I}) ->
4     io:fwrite("It is a beef stew∼n");
5   cookstew_patternmatching(_) ->
6     io:fwrite("Unknown stew∼n").
示例 15-16.
```

这看起来更像我们期望的 Erlang 风格，尽管限制在于元组的第一个元素必须是正模式原子（positive pattern atoms）之一。此外，参数必须始终是一个元组，并且必须恰好有一个参数。这个结构（与上面带守卫的结构一样）看起来更像是面向对象编程语言中的虚函数，但没有被覆盖的选项。

如果传递的参数是一个记录（record）或映射（map），那么更改记录后仍然可以正匹配，因为额外的字段将被忽略；参见示例 15-17。

```
1   beef_map() ->
2                  #{ stewtype => beef,
3          {beef,grams} => 200
4         }.

6   beef_map_extended() ->
7                   #{ stewtype => beef,
8          {beef,grams} => 200,
9          ingredients => []
10         }.

12   cookstew_map(#{stewtype := vegetable}) ->
13     io:fwrite("It is a vegetable stew∼n");
14   cookstew_map(#{stewtype := beef}) ->
15     io:fwrite("It is a beef stew∼n");
16   cookstew_map(_) ->
17     io:fwrite("Unknown stew∼n").
示例 15-17.
```

你可以使用 `beef_map` 或 `beef_map_extended` 中的映射，它们都可以在函数 `cookstew_map` 中匹配。模式匹配只关心映射中是否存在键 `stewtype` 以及其值是否为 `beef`。

Elixir 可以做到我所描述的 Erlang 能做到的事情，但还增加了协议（protocols）。协议的灵感来源于 Clojure，是一种以动态多态方式定义函数或模块的机制。

根据 [Jose Valim](https://elixirforum.com/t/why-avoid-mocks/1396/9) ⁴ 的说法，



“Elixir 的协议（Protocols）并不是接口（interfaces）。行为（Behaviors）才是最接近接口的概念。然而，类型化契约并非面向对象语言的专利。协议建立在行为之上，增加了数据类型多态性（一种特设多态形式）。多态也并非面向对象所独有的概念。Elixir 中的协议提供了与 Haskell 类型类相同的多态性。”

`协议`看起来确实很像面向对象语言中定义类型或类行为的接口。一旦接口在类中实现，该类的使用者就可以放心地调用接口中定义的方法。

`C#` 中的扩展方法，其定位介于接口与混入（mixin）之间。它们绑定到类型，但作为静态方法，它们在被影响到的类外部定义和实现。不过，扩展方法的实现仍是类的一部分，并且代码会被注入到其自身的实现中。

在 Elixir 中，并非由类型来实现协议，而是协议本身需要为不同的类型来实现；参见示例 15-18。

```
1   defmodule Stewtype do
2     defstruct stewtype: :veg, ingredients: []
3   end

5   defmodule Protocols do
6     defprotocol Stew do
7       def print(data)
8   end

10     defimpl Stew, for: Stewtype do
11       def print(s) do
12          case s.stewtype do
13            :veg ->
14              "这是一份蔬菜炖汤"
15            :beef ->
16              "这是一份牛肉炖汤"
17            _  ->
18               "未知炖汤"
19         end
20       end
21     end
22   end

24     defmodule StewProtocol do
25      def what_is_it?(stew) do
26        Protocols.Stew.print(stew)
27       end
28   end
示例 15-18。
```

这个示例在一个文件中包含了三个模块以便于编译。从第 5 行开始的模块首先定义了协议 `Stew`，然后在第 10-22 行为类型 `Stewtype` 实现了该协议。该类型定义在模块 `Stewtype` 中，它是一个结构体。

示例中协议的实现仅仅是打印一个字符串。有趣的部分在于，这个实现会检查条件（此处指的是传入结构体的是哪些数据），并据此处理数据。

模块 `StewProtocol` 是对该实现的简单使用。函数 `what_is_it?` 使用协议实现，根据数据打印出一个字符串。如果调用这个函数，你会得到示例 15-19 所示的输出。

```
1   iex(1)> s = %Stewtype{}
2   %Stewtype{ingredients: [], stewtype: :veg}
3   iex(2)> Stew.print(s)
4   "这是一份蔬菜炖汤"
5   iex(3)> sb = %{s|stewtype: :beef}
6   %Stewtype{ingredients: [], stewtype: :beef}
7   iex(4)> StewProtocol.what_is_it?(sb)
8   "这是一份牛肉炖汤"
9   iex(5)> su = %{s|stewtype: :chicken}
10   %Stewtype{ingredients: [], stewtype: :chicken}
11   iex(6)> StewProtocol.what_is_it?(su)
12   "未知炖汤"
示例 15-19。
```

第 1 行定义了你要使用的结构体。它为 `stewtype` 键提供了默认值 `:veg`，为 `ingredients` 键提供了一个空列表。第 5 行和第 9 行基于第一个结构体创建了新结构体，只将 `stewtype` 改成了另一个原子。当你调用协议实现时，会得到正确的输出。

Elixir 标准库定义了一些被广泛使用的协议，比如 `Enumerable`。你之前在示例中遇到过一个有趣的协议——检查协议（inspect protocol），如示例 15-20 所示。

```
1   # https://github.com/elixir-lang/elixir/blob/master/lib/elixir/lib/inspect.ex
2   defprotocol Inspect do
3     @fallback_to_any true
4     def inspect(term, opts)
5   end
示例 15-20。
```

该协议定义了函数 `inspect`，它接收一个 Elixir 项（term）和选项。在测试中，你可能会写下类似的代码：

```
Enum.each context, &IO.puts(inspect &1)
```

这行代码会打印出测试上下文中所有的键值对。由于类型不能总是直接表示为字符串，它们需要先被转换。这正是 `inspect` 所做的事情。

示例 15-20 的第 3 行定义了：如果找不到某个特定类型的实现，协议应该回退到类型 `Any` 的实现。

如果像示例 15-21 那样调用示例 15-20，你会得到一个错误。

```
1   iex(1)> StewProtocol.what_is_it?(2)
2   ** (Protocol.UndefinedError) protocol Stew not implemented for 2
3       protocols.ex:5: Stew.impl_for!/1
4       protocols.ex:6: Stew.print/1
示例 15-21。
```

你必须修改协议实现，以便能捕获任何未实现的类型；参见示例 15-22。

```
1   defmodule Protocols do
2     defprotocol Stew do
3       @fallback_to_any true
4       def print(data)
5     end

7     defimpl Stew, for: Stewtype do
8       def print(s) do
9         case s.stewtype do
10            :veg ->
11            "这是一份蔬菜炖汤"
12            :beef ->
13            "这是一份牛肉炖汤"
14          _  ->
15            "未知炖汤"

17         end
18       end
19     end

21     defimpl Stew, for: Any do
22       def  print(_)  do
23          "这不是炖汤数据！"
24       end
25     end
26   end
示例 15-22。
```

为类型 `Any` 实现的代码，结合第 3 行设置为 `true` 的 `@fallback_to_any`，会按预期返回示例 15-23 中的字符串。

```
1   iex(1)> StewProtocol.what_is_it?(2)
2   "这不是炖汤数据！"
示例 15-23。
```

`协议`的实现方式对面向对象开发者来说，可能感觉方向是反的。在面向对象中，一个类了解其类型的一切，包括所有行为。而协议则将这部分逻辑分离到一个不同的模块中，远离了类型本身。这也意味着，如何处理一个行为请求（比如一个函数）的逻辑是在类型外部定义和实现的。这是函数式范式的良好体现：函数处理数据，而非让数据类型处理函数。



### 行为（Behaviours）

到目前为止，你已经了解了两种影响模块或类型原始实现（或行为）的方式：混入（mixins）以及通过模式匹配和协议实现的多态。

Erlang 和 Elixir 有一种称为 behaviour 的构造，其命名与我们在面向对象编程中用于接口的描述容易混淆。此外，Erlang 的 behaviour 与 Elixir 的 behaviour 略有不同。

Erlang behaviour 的思想源于通用部分与特定部分的概念。behaviour 模块是通用部分，而另一个模块（特定模块）实现回调函数。它与 OTP 密切相关，例如定义 `gen_server` 时就会用到；参见示例 15-24。

```
1   -module(darapi).
2   -behaviour(gen_server).
示例 15-24.
```

`behaviour` 关键字表明，通用模块中可能定义了一些回调，这些回调需要在消费模块中实现。

这听起来很熟悉，事实上我们可以说 behaviour 就是一种接口。当某些事件发生时（例如消息到达），就会调用这些回调。我们也可以说 behaviour 定义了通用模块与其实现者之间的契约。

Elixir 的 behaviour 工作方式如上所述，但语法略有不同；参见示例 15-25。

```
1   defmodule Stewtype do
2     defstruct stewtype: :veg, ingredients: []
3   end

5   defmodule Printer do
6     @type stew :: Stewtype.t
7     @callback print(stew) :: {:ok, term} | {:error, term}
8   end
示例 15-25.
```

回调函数的定义是一种规范声明，用于文档化代码，例如为 Dialyzer 提供类型提示。`@type` 声明定义了回调声明中使用的类型。`callback` 声明了一个名为 `print` 的函数，该函数接受第 6 行指定的类型 `stew` 作为参数。双冒号（::）右侧表示返回值。在这个例子中，我们说可能会返回两个元组之一，第一个元素是一个明确指定的原子，第二个元素是一个 term，在 Erlang 和 Elixir 的说法中，这意味着任何有效的表达式。我们将这个示例 behaviour 称为 `Printer`。

该 behaviour 的消费者必须实现回调；否则编译器会抛出错误。参见示例 15-26。

```
1   defmodule VegStew do
2     @behaviour Printer
3     def print(s) do
4        case s.stewtype do
5          :veg ->
6            {:ok, "这是一份蔬菜炖菜"}
7        _  ->
8           {:error, "未知炖菜"}

10       end
11     end
12    end

14     defmodule BeefStew do
15       @behaviour Printer
16       def print(s) do
17          case s.stewtype do
18             :beef ->
19             {:ok, "这是一份牛肉炖菜"}
20         _  ->
21             {:error, "未知炖菜"}
22         end
23       end
24     end
示例 15-26.
```

`@behaviour` 指令表明模块 `VegStew` 和 `BeefStew` 实现了 behaviour `Printer`，因此它们都实现了 `print` 函数。

调用这些模块中的 `print` 函数将返回预期的结果，正如你在之前的示例中所见；这次返回的是一个包含 `:ok` 或 `:error` 原子以及一个字符串的元组。参见示例 15-27。

```
1   iex(1)> s = %Stewtype{}
2   %Stewtype{ingredients: [], stewtype: :veg}
3   iex(2)> sb = %{s|stewtype: :beef}
4   %Stewtype{ingredients: [], stewtype: :beef}
5   iex(3)> su = %{s|stewtype: :chicken}
6   %Stewtype{ingredients: [], stewtype: :chicken}
7   iex(4)> VegStew.print(s)
8   {:ok, "这是一份蔬菜炖菜"}
9   iex(5)> sb = %{s|stewtype: :beef}
10   %Stewtype{ingredients: [], stewtype: :beef}
11   iex(6)> su = %{s|stewtype: :chicken}
12   %Stewtype{ingredients: [], stewtype: :chicken}
13   iex(7)> VegStew.print(sb)
14   {:error, "未知炖菜"}
15   iex(8)> BeefStew.print(sb)
16   {:ok, "这是一份牛肉炖菜"}
17   iex(9)> BeefStew.print(s)
18   {:error, "未知炖菜"}
19   iex(10)> BeefStew.print(su)
20   {:error, "未知炖菜"}
21   iex(11)> VegStew.print(su)
22   {:error, "未知炖菜"}
23   iex(12)> VegStew.print(s)
24   {:ok, "这是一份蔬菜炖菜"}
示例 15-27.
```

在 Elixir 中，协议（protocols）和 behaviour 之间的关系是：前者基于数据进行分发，后者基于函数进行分发。

### 动态类型

在不同编程语言及其类型风格的支持者之间，一直存在着非常古老的讨论。例如，Haskell、Java 和 C# 是静态类型语言，而 Ruby 和 JavaScript 是动态类型语言。如果开发人员能够指明变量、返回值等参数具有某种类型（即使是复杂类型）并希望使用它，编译器可以告诉我任何错误，并且不会编译可执行文件，或者可以给我一个警告。

动态类型意味着类型不是固定的，例如在 Ruby 和 JavaScript 中。这可能意味着编写代码时拥有更多自由度，没有约束，但也随之带来一些问题。使用动态类型，开发人员必须依赖那些在编译后的可执行文件中检查类型的工具。这些工具可以通过静态分析来实现这一点。或者开发人员必须在运行时检查变量的类型以排除异常。动态类型语言需要大量的测试，并且测试代码的行数与实际功能代码的行数相同的情况并不少见。

面向对象语言中的静态类型语言也并非没有麻烦。由于类型的约束，复杂类型的变更可能需要运行时版本控制代码，以便能够处理该复杂类型的多个版本。许多开发人员使用哈希表或字典来规避这个问题。

Erlang 和 Elixir 是动态类型语言，可以使用一个名为 Dialyzer 的工具来查找类型错误以及其他问题。为了给这个工具提供提示，说明使用特殊属性或指令意图实现哪种类型，参见示例 15-28。

```
1   -module (specifications).
2   -compile(export_all).

4   -type returnvalue() :: {ok} | {error}.
5   -export_type([returnvalue/0]).

7   -spec numberfunction(number()) -> returnvalue().
8   numberfunction(T) ->
9     case T of
10       42 -> {ok};
11       _ -> {error}
12   end.
示例 15-28.
```

你在第 4 行定义了一个类型。它被称为 `returnvalue`，是一个包含两个可能值的元组：`{ok}` 和 `{error}`。导出此类型（第 5 行）使得该类型在其他模块中可用。

在第 7 行，你为一个名为 `numberfunction` 的函数定义了一个规范，该函数接受一个数字作为参数，并返回你新定义的自定义类型 `returnvalue`。该示例的最后几行显示了实现。该模块编译成功，你可以像示例 15-29 中那样调用它。

```
1   1> specifications:numberfunction({1}).
2   {error}
示例 15-29.
```

你的调用并未传递规范中定义的数字；至少返回值是 `{error}`，表示出了问题。你已经定义了一个契约，但在运行时这个契约并不会被检查。还有其他捕获错误的方法，例如使用防护（guards），但你不希望有太多防御性代码。

在 Elixir 中，我们可以实现与示例 15-30 中相同的例子。

```
1   defmodule Specifications do
2     @type returnvalue :: {:ok} | {:error}
3     @spec numberfunction(number) :: returnvalue

5     def numberfunction(t) do
6       case t do
7          42 -> {:ok}
8          _ -> {:error}
9       end
10     end
11   end
示例 15-30.
```

无论你向 `numberfunction` 传递什么参数，只要参数不是 42，它都返回 `{:error}`。第 15.5.4 节将解释如何使用规范来检测 Erlang 和 Elixir 中的类型错误。



### 原子

`原子`对许多人来说是一个令人困惑的概念，尽管它们在面向对象编程语言中以不同的语法和名称实现。`原子`的统称是符号。

有时`原子`被视为一种特殊形式的常量。在 Erlang 和 Elixir 中，我们可以用宏来定义常量，但与`原子`不同的是，它们在编译时被处理，并且除了名称之外，还有一个值会被展开到代码中。

关于 Erlang 的示例，请参见示例 15-31。

```
1   -define(LIMIT, 10000).
2   -define(FONT, "Courier")
示例 15-31.
```

关于 Elixir 的示例，请参见示例 15-32。

```
1   defmacro limit do
2     10000
3   end

5   defmacro font do
6    "Courier"
7   end
示例 15-32.
```

`原子`类似于其他语言中的可枚举类型；例如，在 C++ 中，它看起来像示例 15-33。

```
1   enum AfricanAnimal
2   {
3       Lion = -3,
4       Hyena, // 赋值为 -2
5       Giraffe, // 赋值为 -1
6       Hippo = 5,
7       Buffalo = 5, // 与 Hippo 共享相同值
8       Antilope // 赋值为 6
9   };
示例 15-33.
```

Erlang 虚拟机中`原子`的实现旨在通过内存中的查找表实现快速访问，并将值作为数字处理，但无法获取该值，它仅供内部使用。

在 Erlang 中，每个首字母小写的“变量”都是一个原子，但也可以用任何字符定义`原子`，只要它们被单引号或双引号括起来；请参见示例 15-34。

```
1   dog.
2   2dogs.
3   dog_with_collar.
4   "DOG".
5   theDog.
6   '453627'.
7   "&*$%".
示例 15-34.
```

Elixir 使用冒号作为前缀来定义`原子`，可以包含小写和大写字母以及某些特殊字符（`_`、`!`、`@`）。其他组合需要用引号括起来。请参见示例 15-35。

```
1   :dog
2   :"2dogs"
3   :dog_with_collar
4   :DOG
5   :theDog
6   :'453627' # => "453627"
7   :"&*$%"
示例 15-35.
```

原子查找表是用 [C 语言](https://github.com/erlang/otp/blob/e1489c448b7486cdcfec6a89fea238d88e6ce2f3/erts/emulator/beam/atom.c) ⁵ 实现的，最多可容纳 1GB 的原子，单个原子最大长度为 255 个字符。在 Erlang shell 中运行函数 `memory()` 会显示，除其他信息外，还有原子所占用的空间。请参见示例 15-36。

```
1   1> memory().
2   [{total,16300408},
3    {processes,4234480},
4    {processes_used,4233360},
5    {system,12065928},
6    {atom,194289},
7    {atom_used,172278},
8    {binary,124384},
9    {code,4173842},
10    {ets,284464}]
示例 15-36.
```

即使是在没有运行任何应用的 shell 中，系统定义的原子也会占用数 MB 的空间。例如 `false`、`true`，以及 `memory()` 函数打印出的元组中的那些原子。

可以在运行时使用 Erlang 函数 `list_to_atom()` 或 Elixir 函数 `String.to_atom()` 动态创建原子。但**不鼓励**这样做，因为原子表大小有限且原子不会被垃圾回收，因此可能导致内存泄漏。

脚注 1

[`https://en.wikipedia.org/wiki/Abstract_syntax_tree`](https://en.wikipedia.org/wiki/Abstract_syntax_tree)

  2

[`www.mprove.de/diplom/gui/kay69.html`](http://www.mprove.de/diplom/gui/kay69.html)

  3

[`https://github.com/elixir-ecto/ecto`](https://github.com/elixir-ecto/ecto)

  4

[`https://elixirforum.com/t/why-avoid-mocks/1396/9`](https://elixirforum.com/t/why-avoid-mocks/1396/9)

  5

[`https://github.com/erlang/otp/blob/e1489c448b7486cdcfec6a89fea238d88e6ce2f3/erts/emulator/beam/atom.c`](https://github.com/erlang/otp/blob/e1489c448b7486cdcfec6a89fea238d88e6ce2f3/erts/emulator/beam/atom.c)

# 代码结构概念

### 关注点分离

关注点分离是一个古老的概念，很可能是由 [E.​ W.​ 迪杰斯特拉](http://www.cs.utexas.edu/users/EWD/transcriptions/EWD04xx/EWD447.html) ¹ 于 1974 年提出。一般解释是，一个计算单元应该只关注单一功能。

在过去（我希望不要再看到这种情况），我们见过汇编语言或 Basic 语言中的意大利面条式代码，所有内容都放在一个文件中，运行时在源代码中从一行跳转至遥远的另一行。此类程序的调试和维护成本很高；有时用另一种语言重写程序反而更便宜。

为了解决这个问题，我们以不同的方式实现了关注点分离：

*   最简单的形式是函数。它理论上将一个计算与另一个计算分离开来，但很容易被滥用，将所有需要计算的内容都放入一个函数中，并通过 `if/else` 语句进行分支。
*   在 C 语言和后来的 C++ 中，我们有基于文件的导入，通过包含头文件，编译相应的 C/C++ 文件，并将它们链接在一起。这些文件可能只实现了一个关注点，但也可能混合了多个关注点。
*   下一步是创建模块并将函数封装其中。C 语言中的文件做到了这一点，但缺乏命名空间来避免名称冲突。
*   面向对象语言将类型定义为类，以封装状态和行为。Java 或 C# 中的类本身就是命名空间，因为不允许在类外部定义函数。这甚至发展到为通用功能创建类。我相信许多读者都见过名为 `General` 或 `Constants` 的类型。
*   最近，我们看到关注点分离扩展到了服务。虽然 15 年前我们有功能庞大且使用 SOAP 等调用协议开销巨大的服务，但如今的趋势转向功能明确的小型服务，称为微服务。

Erlang 和 Elixir 提供了一种模块化方法，包括模块（实现）和进程（运行时）。

在 Erlang 中，编译依赖于文件名，每个模块都存在于自己的文件中。如果你在 shell 中运行示例 16-1 中的代码，你需要确保 shell 运行的当前目录下有一个名为 `sayhello.erl` 的文件，并且模块名称（通过 `-module` 定义）也为 `sayhello`。

```
1   Erlang/OTP 18 [erts-7.1] [source] [64-bit] [smp:8:8] [async-threads:10] [hipe] [\
2   kernel-poll:false] [dtrace]

4   Eshell V7.1 (abort with ^G)
5   1> c(sayhello).
6   {ok,sayhello}
示例 16-1.
```

如果你将模块名称（但不改文件名）改为 `sayhello2`，则会收到示例 16-2 所示的错误。你可以在第 9 章找到 `sayhello.erl` 的完整代码。

```
1   Erlang/OTP 18 [erts-7.1] [source] [64-bit] [smp:8:8] [async-threads:10] [hipe] [\
2   kernel-poll:false] [dtrace]

4   Eshell V7.1 (abort with ^G)
5   1> c(sayhello).
6   sayhello.beam: Module name 'sayhello2' does not match file name 'sayhello'
7   error
示例 16-2.
```

Elixir 放宽了命名规则，模块名称可以与文件名不同。

关注点分离只是硬币的一面。拥有许多小的计算单元使得有必要具备组合这些单元的手段。例如，UNIX 工具管道或流式接口，它们接收一种类型的数据，处理它，然后返回处理后的数据。

Erlang 虚拟机建立在这样一个前提上：在非操作系统进程的进程中运行模块。借助 OTP，这些进程可以组合成更大的单元，例如应用。同样地，Erlang 和 Elixir 中的模块也可能被滥用，将过多功能打包到一个模块中。



#### 分布式系统中的关注点分离

截至目前，我还没有定义“关注点”究竟是什么。如同软件开发中的许多定义，答案有些模糊，且取决于范围。对许多人而言，功能是主要的区分维度，例如数据存储访问或业务逻辑。

尽管定义存在差异，但其优势似乎显而易见。更小且功能受限的单元，无论是模块、函数还是其他形式，都能降低代码各部分之间的耦合，并使其更易于测试、调试、理解和维护。

### SOA

十几年前，“面向服务架构”（SOA）这个术语声名狼藉。当时的 SOA 与 SOAP 绑定，最终一切失去了控制。它变成了一个什么都能做的服务协议，但随后又需要像发现服务或臭名昭著的 ESB（企业服务总线）等其他服务。大公司在复杂系统之外，还能借此销售培训和咨询。最终，这个概念失败了。

对我来说，SOA 并非这种“大爆炸”式的方法。它始终是那种只做一件事的服务。本着关注点分离的精神，我们不应追求一个包罗万象的服务。例如，我们实现一个通信服务（我承认自己犯过这个错），它处理电子邮件、短信，还有其他功能，然后有人想集成其他社交媒体。最终，代码需要为容纳一切而修改，这很可能会引入新的错误，更别提那些难以测试的内部依赖了。

如今，出现了一个新的流行词：微服务。微服务到底是什么，清楚吗？我不这么认为。有些微服务架构拥有数千个服务，而另一些则只有寥寥数个。我不确定管理数千个服务是否就比管理过去（以及现在，在很多情况下）的大型服务更容易。通常，微服务架构被用来解决人员与管理问题。每个微服务由一个团队负责运行；他们编写代码、部署并维护该服务。这个概念尚未完全成熟，我仍坚持将 SOA 定义为小服务协同工作以解决问题的一种架构。架构和设计决策决定了流程的粒度。

微服务的实现需要服务间的松散耦合、单个服务的可伸缩性以及跨机器的分布。Erlang 及其 OTP 框架支持这种通过消息通信的可伸缩服务概念。它还定义了在节点和进程间传递数据的自有协议，因此无需使用像 JSON 这样更冗长的协议。

话虽如此，引入微服务并非总是最佳方案，因为它也可能带来协调成本。对于在可预见的未来无需扩展的小型项目，有时使用库是更好的方法。此外，前端代码无法访问内部协议，因此需要额外的一层将其转换为前端代码能理解的内容，这很可能是 JSON。

### 参与者模型

参与者模型是 Erlang/OTP 和 Elixir 中的一个重要模式，其中的参与者作为轻量级且独立于操作系统的进程来实现。

在深入细节之前，我们先来看看[卡尔·休伊特](https://arxiv.org/pdf/1008.1459.pdf)对参与者模型的原始定义。该模型有三个公理，一个有效的参与者模型实现必须满足以下公理：

1.  一个参与者可以创建更多参与者。
2.  一个参与者可以向已知的参与者（包括自身）发送消息。
3.  一个参与者可以做出本地决策，并能选择如何处理下一条消息。

一个通用模型如图 16-1 所示。

![A434453_1_En_16_Fig1_HTML.jpg](img/A434453_1_En_16_Fig1_HTML.jpg)

图 16-1. 参与者模型，通用模型

这个图很简单，因为参与者模型在其原始形式上也很简单。请注意以下几点：

*   该模型并未规定参与者从何处获取关于其他参与者的知识。
*   参与者之间直接发送消息。如果存在一个促进参与者间通信的通道，那么它本身就是一个参与者。
*   消息按任意顺序接收，模型中不保证发送的消息一定会到达接收方参与者。消息只会发送一次，到达时间不确定。
*   参与者拥有地址。从概念上讲，地址是参与者仅用于发送消息的能力。
*   如果一个参与者向自身发送消息，它可以利用`future`或`promise`来避免死锁。`future`的一个简单定义是：它是一个围绕计算结果封装的包装器，该结果在未来某个时刻可能会或可能不会有效。如果你现在想到了`Monad`，那就差不多了，但我不会在本书中深入讨论细节。
*   地址与参与者之间的关系，在关系术语中是一种`m-n`关系。一个参与者可以拥有多个地址，一个地址也可以指向多个参与者。其后果是，通过计数地址无法确定系统中任意时刻的参与者数量。
*   根据上一点，地址不是参与者的身份标识。

有时参与者模型被描述为非确定性（非确定论），但根据休伊特的说法，这是不正确的。非确定性意味着存在两条规则，它们引用相同的输入并暗示两个不同的输出。用伪代码表示：

*   如果`x`，则执行`a`
*   如果`x`，则执行`b`

系统只能通过猜测、抛硬币或类似方法来决定。这种情况不会发生在参与者模型中，它是“不确定的”。一个参与者可以根据确定性规则做出决定，但消息的到达时间和顺序无法确定。例如，一个参与者可以向自身发送一条`stop`消息，但无法确定它何时到达，并且另一条消息可能会在`stop`消息之前被处理。

更多规则：

*   参与者模型没有说明系统状态。
*   参与者模型没有说明副作用。
*   参与者模型旨在实现计算的去中心化。
*   参与者模型基于物理世界，而非代数。
*   参与者模型没有规定消息在参与者内部如何存储或是否存储。
*   参与者模型正常工作的一个要求是延迟非常小，以最小化发送和接收消息之间的时间。

到目前为止，这就是对概念性参与者模型的描述。



人们曾多次尝试用某种语言或库来实现该模型，包括 Java 和 C#。如果你在互联网上搜索“Actor 模型”，会发现很多关于纯实现与非纯实现、孰对孰错、编程范式意识形态等方面的讨论。正因如此，我不会评论 Erlang 是否真正实现了 Actor 模型，或者其实现是否正确。普遍的观点是，`Erlang/OTP` 以进程作为 Actor 实现了 Actor 模型。一个进程既可以是一个功能完备的 Web 服务器，也可以是一个小型的计算单元，例如用于提供随机数。OTP 中还有节点（node），它们是分布式进程，并由监管者（supervisor）进行管理。参见图 16-2。

![A434453_1_En_16_Fig2_HTML.jpg](img/A434453_1_En_16_Fig2_HTML.jpg)

图 16-2. `Erlang/OTP` 中的监管者

本书中讨论的数字资产库（Digital Asset Repository）便是一个示例。它拥有多个面向客户端的节点，用于处理和维持 Web 套接字/TCP 连接，并分发工作节点。参见图 16-3。

![A434453_1_En_16_Fig3_HTML.jpg](img/A434453_1_En_16_Fig3_HTML.jpg)

图 16-3. Actor 模型示例

进程之间不在内存中共享状态，但它们会改变状态，并通过消息传递状态，或者将状态持久化以供通用访问。这意味着状态必须是可标识的。例如，与客户端保持一个打开的套接字，就会创建一个状态，该状态在系统内唯一地标识了这个客户端连接。

如果系统设计得当，就不会出现死锁或其他并发问题。同时，为了获得最大的并发性能，也必须有正确的架构设计和实现。

Erlang 和 Elixir 对 Actor 模型的实现，其前提是构建一个具有容错性和可靠性的系统，该系统能在分布式系统中以最优方式运行，其特点是使用轻量级进程作为 Actor，并在它们之间传递消息，且除了消息内容外不共享任何数据。

### 从具体到通用

从具体到通用（Specific to Generic）的概念在 OTP 中被大量使用，它来源于许多开发者过去和现在都有的经验。在编程生涯中，我们常会遇到这样的情况：实现某个函数或类之后，后来又发现其他地方也需要这段代码。当然，我们不想复制粘贴，所以会将其重构为更通用的类、函数、模块、库或其他结构。

这样做是为了能够复用代码。其缺点在于，越通用的代码就越需要覆盖不同的用例，最终可能产生比预期更多的代码和配置工作。事实上，本书就运用了这一概念：在第四部分展示具体实现，然后在第五部分尝试提取并描述通用概念。

在面向对象编程（OOP）中，我们可以实现工厂模式，并将专用代码推入一个类中以获取多态类型。我们也可以使用接口来定义一种通用行为，该行为需要由使用者以特定方式实现。`Erlang/Elixir/OTP` 通过通用服务器和定义行为（behaviors）的方式做到了后者。示例 16-3 在 Erlang 中定义了一个 `gen_server`。

```
1   -module(genservertemplate).

3   -behaviour(gen_server).

5   -export([start_link/0]).
6   -export([init/1,  handle_call/3,  handle_cast/2,  handle_info/2]).
7   -export([code_change/3]).
8   -export([stop/0, terminate/2]).
示例 16-3.
```

该实现需要实现并导出该行为所定义的所有回调函数；参见示例 16-4。

```
1   terminate(normal, _State) ->
2     ok;
3   terminate(shutdown, _State) ->
4     ok;
5   terminate({shutdown, _Reason}, _State) ->
6     ok;
7   terminate(_Reason, _State) ->
8     ok.
示例 16-4.
```

这个示例仅展示了回调函数 `terminate` 的不同函数签名的实现。这段代码不需要考虑服务器实际是如何停止的，它只关心清理已使用的特定进程。在本例中，它只是返回 `ok`。

定义和实现这两部分可以位于不同的模块中，从而将具体部分与通用部分分离，以便于维护。OTP 中的 `gen_` 模板是许多人长期重构的成果，是经过成功验证的最佳实践。此外，还可以自定义行为（behavior），并为服务器或其他需求创建其他通用模板。

OTP 有助于实现复杂的设计。使用模板的一个缺点当然是开发者可能无法理解其底层的概念和实现。另一方面，通用模板内置了一些功能，例如日志记录或统计，这些功能是现成的，无需在每个项目中都重新实现。



### 容错性

Erlang 推广 **“任其崩溃”** 的方法，这听起来并不怎么容错。实际上，这似乎恰恰相反。那么，在数据和进程方面，容错性意味着什么？

-   用户不在乎数据是否丢失，因此从用户的角度来看，无需做任何事情。
-   用户无法知道数据是否丢失。
-   数据可以很容易地重新创建。
-   进程彼此隔离，拥有各自的状态，并且可以在不宕机的情况下重启。

当然，还有关于硬件或网络故障的其他场景，但通常都归结为数据一致性和计算进程可用性。在面向对象编程中，我们进行防御性编程，以在运行时检查代码中的各种故障情况。不这样做会减少代码量，但也会增加崩溃或昂贵异常的可能性。

Erlang 和 Elixir 基于进程间发送消息，这在分布式和并发系统中本质上是容易出错的。没有进一步的措施，就无法发现故障。OTP 提供了监控节点以及重启故障节点或节点树的概念。消息保存在每个进程的队列中，因此重启进程也会删除其队列内容以及其中所有待处理的消息。

每个项目都必须定义自己的容错性。让我们在 Erlang 和 Elixir 中审视几个场景和可能的解决方案。

像 Twitter 和 WhatsApp 这样的消息服务默认是最终一致性系统。消息的发送者不知道消息是否以及何时到达。当然，这些服务不希望被视为丢失消息，因此他们需要软件或硬件解决方案来避免这种情况。

在 Erlang/OTP 中，我们可以通过额外的队列或冗余数据存储中的消息锁定来增强默认机制。我们可以有一个监控者，它将所有消息发送给另一个监控者，后者为这些任务运行进程；见图 16-4。

![A434453_1_En_16_Fig4_HTML.jpg](img/A434453_1_En_16_Fig4_HTML.jpg)

**图 16-4. 日志记录器**

客户端的超时以及后端系统中第一个进程的确认消息，至少给用户提供了一些关于消息是否已到达的保证。如果预期收件人已收到直接消息，可以通知客户端的其他消息。例如，电子邮件系统就是按需这样做的。

在发生故障的情况下，如果尚未超时，则可以从备份队列中检索未处理的消息并进行处理。当消息被处理时，可能需要避免重复处理，因此系统必须处理这一点。

像银行应用这样的事务性系统不能承受丢失请求的代价。在这种场景下，上一个场景的所有机制都是有效的，但此外可能还需要事件日志记录，称为事件溯源。事件数据被存储起来，可以在系统崩溃时用于回放事件。Erlang/OTP 进程可以使用作为 OTP 一部分的复制数据存储 `Mnesia` 来实现这一点。

与其他场景一样，一个良好的设计是拥有小型、可监控的服务，这些服务只做一件事并且易于扩展。当它们失败时，会被一个新的实例替换，且没有副作用。

### 进程

Erlang 虚拟机中的进程并不意味操作系统进程或线程；相反，它们位于操作系统进程或线程之上。

在 Erlang shell 中，我们可以查看一个虚拟机的所有进程及其信息；见示例 16-5。

```
1> rp(registered())
[user,inets_sup,user_drv,erlangexamples_server,
erlangexamples_sup,code_server,application_controller,
standard_error,sasl_sup,erl_prim_loader,httpd_sup,
rebar_agent,kernel_safe_sup,erts_code_purger,inet_db,
release_handler,tls_connection_sup,ssl_sup,alarm_handler,
rex,standard_error_sup,global_group,tftp_sup,kernel_sup,
sasl_safe_sup,global_name_server,httpc_rebar,file_server_2,
ssl_manager,error_logger,httpc_sup,init,disk_log_sup,
httpc_profile_sup,disk_log_server,httpc_manager,
httpc_handler_sup,ssl_listen_tracker_sup,ftp_sup]
ok
2> erlang:process_info(whereis(erlangexamples_server), memory).
{memory,2848}
3> erlang:process_info(whereis(erlangexamples_sup),    memory).
{memory,2888}
4> erlang:process_info(whereis(sasl_sup),    memory).
{memory,7080}
示例 16-5.
```

函数 `registered()` 列出了虚拟机中所有已注册的原子。然后你询问某些进程的内存占用。输出单位是字节，你可以看到 Erlang 中轻量级进程的概念是成立的。SASL 是支持错误处理的支持库应用程序，它稍微大一些。所有值都包含栈和堆。

Erlang 的效率指南提到，一个进程的内存占用为 338 个字，包括 233 个字的堆。在 64 位系统上，一个字等于 8 个字节。

在运行时创建和终止一个进程很容易。你在入门示例中已经做过这个操作，如示例 16-6 所示，名为 `SayHello`。

```
spawn(sayhello, say_hello, ["Hello", 2, InitNode]).
示例 16-6.
```

当一个进程没有要执行的代码时，它会自行终止。进程终止时，会给出一个原因；如果没有错误，这个原因就是原子 `normal`。你可以通过在代码中调用 `exit` 或 `erlang:error` 来主动终止进程。在受监控的 OTP 应用程序中，进程可能会收到原因不是 `normal` 的退出消息，然后它要么自行处理这种情况，要么自我终止。这样，错误就会向上冒泡到监控树中的最高层监控者，该监控者可以根据配置的监控策略决定下一步做什么。

`SayHello` 也展示了进程的注册过程；见示例 16-7。

```
register(precipient, spawn(sayhello, recipient, [])).
示例 16-7.
```

一个名字（在此例中是 `precipient`）与进程关联，并保存在一个网络全局数据存储中。函数 `whereis` 返回进程标识符 (PID)；见示例 16-8。

```
1> whereis(precipient).

示例 16-8.
```

在第 8 章中，你已经了解了进程监控。



### 并发

并发系统有时会与并行系统混淆。当你准备早餐时，你可能会把麦片放进碗里，把牛奶放在炉子上加热，再把水倒进水壶烧开泡茶。所有这些看起来是同时进行的，但实际上你是分时段完成的；你在**并发**地做这些事。而水壶和炉子上加热的牛奶是同时进行的，即**并行**。

最早运行在单核 CPU 上的图形用户界面，试图让我们误以为它们在并行工作，但实际上时间片非常短，以至于我们没有意识到它是并发的。

从计算机科学的角度来看，对并发更严格的定义是：它涉及程序的非确定性组合。我们可能有多个进程或线程共同处理一个问题，但它们的行为是非确定性的。从外部来看，我们无法在任意时刻判断哪个进程正在工作、已完成或刚刚启动。例如，在 Actor 模型系统中，一个 actor 可以根据收到的消息改变行为。在银行应用中，一个 actor 可能负责支付。我们可能为每个客户分配一个 actor 来批准支付，但可能会收到一条消息说该客户已透支。下次该 actor 的行为就会变成不再向该客户支付任何款项。除了事后查看日志文件，我们无法判断该 actor 处于哪种状态。

另一方面，**并行**关注的是具有确定性行为的程序的渐近效率。我们知道，确定性、渐近效率意味着系统趋向于高效，例如一个具有特定内存和 CPU 的计算机系统。程序的并行执行会尽量充分利用机器资源，因为它知道所有程序都是确定性的，且不会改变输入和输出。该系统的管理器可以尝试让这种执行尽可能并行且高效。

Erlang 虚拟机使用基于 actor 的并发模型，这些 actor 被称为进程，它们通过传递消息与其他 actor 通信，并且不共享任何数据或代码。不过，这个概念并非 Erlang 独有。许多用各种语言实现的系统架构，都试图通过使用队列或效率较低的数据存储来间接调用代码片段，从而将进程或线程与消息系统解耦。此外，Erlang 和 OTP 的架构被设计为异步的；之所以说“被设计为”，是因为完全有可能实现一个完全同步且阻塞的解决方案，例如使用 RPC 调用。

有趣的是：Joe Armstrong 在讨论关于[红色和](http://joearms.github.io/2013/04/02/Red-and-Green-Callbacks.html) [绿色回调](http://joearms.github.io/2013/04/02/Red-and-Green-Callbacks.html)⁶时，将并发和并行混为一谈，所以这种区分可能只是学术性的。

### 流式编程

流式编程（FBP）由曾在 IBM 担任工程师的[J.​ Paul Morrison](http://www.jpaulmorrison.com/fbp/) ⁷发明。我在此提及这个概念，是因为它既与函数式编程、Actor 模型以及 Erlang 的进程相关，也与使用电子元器件的硬件设计有关。我建议阅读免费提供的[第一版《流式编程》](http://www.jpaulmorrison.com/fbp/book.pdf) ⁸，该书写于 90 年代，但其思想可追溯到 70 年代。

基本概念很简单；见图 16-5。

![A434453_1_En_16_Fig5_HTML.jpg](img/A434453_1_En_16_Fig5_HTML.jpg)

图 16-5. FBP

数据从 E1 流向 E4，途经 E3，在我们的示例中，还流经两个并发运行的 E2。

该概念的核心思想如下：

-   设计基于数据，描述数据从一个实体到另一个实体的流动。
-   实体是黑盒，可以是进程、函数或类似的东西。
-   每个实体都拥有一定数量的输入端口和输出端口。
-   实体可以被并发访问，并且没有副作用。
-   实体之间的连接是明确定义的。

FBP 是一个概念，已有多种实现，其中一些由 Morrison 本人编程实现。事实上，他仍在为多种编程语言开发 FBP，并将实现发布在 [GitHub](https://github.com/jpaulm/csharpfbp) ⁹ 上。

如前所述，实体是自包含的进程，类似于我们在 Erlang 中所知的那样，而连接则可以是消息。进程需要能够解释消息并处理数据。当设计一个 FBP 系统时，它会创建一个由相互连接的黑盒组成的网络（实际上是一个图）。这种方法甚至发展到在某些实现中，黑盒进程以编译形式交付，以确保它们无法被修改。唯一的接口是输入和输出端口；不一定只有一个输入和一个输出，而是根据不同的用例可以有多个。

有趣的是，这一概念的创立源于对冯·诺依曼体系的批判。即使在 40 年前，该架构的问题就已经很明显，最初出现在大型机世界，随后出现在 PC 世界。这些问题与通过指令同步运行以操作内存位置的范式有关。像 FBP 这样的基于组件的方法，创建了许多独立的冯·诺依曼机器，并将它们组装成一个系统，在这些组件可以相互独立运行，且构建在多个 CPU 或 CPU 核心之上的并发架构中。

这个概念的功能远不止这几段所列出的；你可以在提到的书中阅读到更多细节。目前已有可用的实现，例如 [JavaScript](http://noflojs.org/) ¹⁰ 版本，并且未来是否会出现基于 Erlang/Elixir 的该概念实现，将是一件有趣的事情。



### 接下来该何去何从？

Elixir 建立在 Erlang 语法的基础之上，并宣称能够更好、更轻松地使用 Erlang/OTP 系统。这在很大程度上是一个个人决定，并且很可能也受人们最先学习的语言所影响。就我个人而言，我认为语法并非一个巨大的障碍；每种语言都有其奇怪的构造。作为一个在 80 年代和 90 年代专业使用 `C/C++` 超过 10 年的人，我早已不会被任何语法“吓倒”。

Elixir 社区吸收了部分 Ruby 和 Ruby on Rails 社区的特性，这体现在他们努力将许多 Rails 的优点引入 Elixir 的库中。这未必是件坏事，但它确实过分侧重于 Web 项目。

当前的开发世界呈现出一种异构化的趋势，单体式框架似乎正被推向后台。请看图 16-6。

![A434453_1_En_16_Fig6_HTML.jpg](img/A434453_1_En_16_Fig6_HTML.jpg)

**图 16-6.** 异构系统

我过去几年的工作涵盖了所有这些技术，而像 SOA（或其“现代”形式，微服务）这样的架构正支撑着这种异构方法。只要遵循所支持的协议，API 并不关心它是由手机、台式机、游戏主机还是其他任何设备访问的。基于 `Elixir`、`Erlang` 以及运行在 Erlang VM 之上的[其他](http://lfe.io/)¹¹[语言](http://efene.org/)¹²所构成的 Erlang VM 世界，支持了语言无关的理念，这与 JavaScript 世界类似，在后者中，`TypeScript`、`ClosureScript` 或 `Elm` 等多种语言会被转译成普通的 JavaScript。

`Elixir` 和 `Erlang` 提供了适合后端处理的技术，在应对并发和容错方面表现出色，并能很好地融入这个异构世界。Web 框架 `Phoenix` 使得 Web 应用程序的开发在许多方面都变得简单，并且充分利用了 `Elixir` 的所有特性。

`Erlang` 和 `Elixir` 之间存在差异：

*   `Erlang` 并非为处理字符串而构建，因此 `Elixir` 的字符串库在这方面是一个很好的封装。
*   `Elixir` 的协议是对命令式语言中接口的一种致敬。它们并不完全相同，但为语言带来了多态性。
*   `Mix` 提供了一个现代化的项目管理工具。`Erlang` 社区则以 `Rebar3` 作为回应，相比于旧版本有所改进。希望这些工具最终能够融合，未来软件包的源代码是 `Elixir` 还是 `Erlang` 将无关紧要。

`Elixir` 还超出了 `Erlang/OTP` 的基础范畴：

*   `GenStage` 是一个新的通用服务器，在 `Erlang/OTP` 中没有对应的概念。
*   通用服务器提供了回调函数的默认实现，无需实现所有回调。
*   通过允许同名变量重新赋值，赋值的变量看起来可变。
*   提供了许多用于可枚举数据的辅助函数。
*   宏是该语言的一个组成部分（有时它们被用来实现语言结构）。

`Elixir` 似乎正朝着减少与 `Erlang` 一一对应关系的方向前进，希望这不会使混合 `Erlang` 和 `Elixir` 模块变得不可能。当然，`Erlang` 本身也并非停滞不前，尽管其发展速度比 `Elixir` 慢得多。

`Elixir` 的这种加速发展也使得跟进和调整本书内容变得困难。在过去的几个月里，我自己实现项目时倾向于更多地转向 `Elixir`。这一点也反映在随附本书的代码中。一年前，解决方案中包含了更多的 `Erlang` 库；而现在只剩一个了。

在我开始写这本书时，我希望讨论更多的工具和特性。遗憾的是，它们未能收录在此书中，例如：

*   容器
*   发布版本
*   持续集成与交付（脚本、第三方服务）
*   利用云服务进行分布式部署
*   流式处理
*   安全性

我们将拭目以待，看看未来几个月和几年 `Erlang`/`Elixir`/`OTP` 生态系统会带来什么。社区中现在已经有了许多开发者，未来还会有更多人加入。`Elixir` 的发展是开放的，因此它的未来走向取决于每一位使用该语言的开发者。

**脚注**

1 [`www.cs.utexas.edu/users/EWD/transcriptions/EWD04xx/EWD447.html`](http://www.cs.utexas.edu/users/EWD/transcriptions/EWD04xx/EWD447.html)

2 [`https://arxiv.org/pdf/1008.1459.pdf`](https://arxiv.org/pdf/1008.1459.pdf)

3 [`https://channel9.msdn.com/Shows/Going+Deep/Hewitt-Meijer-and-Szyperski-The-Actor-Model-everything-you-wanted-to-know-but-`](https://channel9.msdn.com/Shows/Going%2BDeep/Hewitt%2DMeijer%2Dand%2DSzyperski%2DThe%2DActor%2DModel%2Deverything%2Dyou%2Dwanted%2Dto%2Dknow%2Dbut%2Dwere%2Dafraid%2Dto%2Dask)`were-afraid-to-ask`

4 [`http://erlang.org/doc/man/mnesia.html`](http://erlang.org/doc/man/mnesia.html)

5 [`http://erlang.org/doc/efficiency_guide/advanced.html#id68294`](http://erlang.org/doc/efficiency_guide/advanced.html#id68294)

6 [`http://joearms.github.io/2013/04/02/Red-and-Green-Callbacks.html`](http://joearms.github.io/2013/04/02/Red-and-Green-Callbacks.html)

7 [`www.jpaulmorrison.com/fbp/`](http://www.jpaulmorrison.com/fbp/)

8 [`www.jpaulmorrison.com/fbp/book.pdf`](http://www.jpaulmorrison.com/fbp/book.pdf)

9 [`https://github.com/jpaulm/csharpfbp`](https://github.com/jpaulm/csharpfbp)

10 [`http://noflojs.org/`](http://noflojs.org/)

11 [`http://lfe.io`](http://lfe.io)

12 [`http://efene.org`](http://efene.org)



## 附录 A：建模

建模与设计：开发者要么爱它，要么恨它。许多人属于后者。

然而，如果几位开发者坐在一起讨论某个软件问题，很可能会有人起身在白板上画图。这或许不是纯粹的 UML，但会是大家认同的某种“方言”。

一项关于 [UML 使用](http://oro.open.ac.uk/35805/8/UML%20in%20practice%208.pdf)的研究得出结论：虽然受访开发者会考虑其他替代方案，但其中相当大比例的人根本不使用 UML。尽管该研究的受访群体规模较小，不足以得出普适结论，但这与我的个人经历相符。我所参与过的大多数项目都没有使用任何建模方式，除了在白板上画一些非正式图表。有时，同事甚至会近乎对抗性地反对使用任何建模。

对我而言，建模是在开始开发前梳理思路的一种方式，同时也能将需求、设计、部署等规范化。我会在编写代码之前进行建模。一旦进入编写测试、编码和重构的循环，保持底层设计文档的及时更新就会变得非常繁琐。可能在大规模部署之前，为了与文档保持一致会更新图表的版本，但这更多是例外而非常态。

建模、UML 或其变体与面向对象编程世界紧密相连。我们当中很少有人真正使用过并发编程，更不用说对这类系统进行建模了。如果不是严格应用，并且以清晰易懂的方式展示设计为目标，UML 及其衍生工具能够处理许多不同的范式。

Erlang/OTP 的核心是进程，这些进程本质上就是**Actor 模型**意义上的 Actor 实现。进程只是其中一层；Actor 本身的实现是通过函数式方式完成的。面向对象编程中对象间发送消息是自上而下建模的；而函数式组合则是自下而上建模的。

无论如何，开发都始于需求，而需求可以很容易地用 UML 表达。下面的示例取自本书，基于需求描述中的这句话：

> 在图像检索过程中，转换功能会生成更小、分辨率更低的图像，而全分辨率图像仅在按需访问时使用。

让我们先来看 OO 模型。

你需要一个转换组件，它接收一个图像对象的实例，对其进行处理，然后输出另一个图像对象的实例。见图 A-1。

![A434453_1_En_BookBackmatter_Figa_HTML.jpg](img/A434453_1_En_BookBackmatter_Figa_HTML.jpg)

**图 A-1.** 转换组件

转换器的模型如图 A-2 所示。

![A434453_1_En_BookBackmatter_Figb_HTML.jpg](img/A434453_1_En_BookBackmatter_Figb_HTML.jpg)

**图 A-2.** 转换对象

该组件接收请求消息，进行处理，然后发回响应消息。这个模型展示了一个支持实际 `transformer` 的 `facade` 类和一个 `helper` 类。实现方式可以不同，只要不影响该组件的使用者即可，使用者仅将消息视为与组件交互的接口。

在 OO 中，会有类图（包含属性和方法）以及交互图来展示这些类如何协同工作。

如何将其转化为 Erlang/OTP/Elixir？不需要转化！

相反，让我们寻找实现此功能所需的函数。见图 A-3。

![A434453_1_En_BookBackmatter_Figc_HTML.jpg](img/A434453_1_En_BookBackmatter_Figc_HTML.jpg)

**图 A-3.** 图像处理

此图假设使用一个外部程序（例如 ImageMagick）将处理后的图像写入临时文件。这里使用了活动图，其中函数表示为活动，控制流表示输入和输出参数。两个主要函数 `resize` 和 `watermark` 拥有两个辅助函数（`getlist_as_string` 和 `getimagelist_as_string`），用于以外部程序能够理解的形式提供参数。这两个辅助函数都返回一个字符串作为外部程序的输入，它们自身的输入是内部模型、选项和图像列表。选项字符串的示例是 `"30% -gravity south"`，图像列表字符串的示例是 `"image.png logo.jpg image_watermark.jpg"`。

这些函数处理一个类型为 `imageprocessingmodel` 的数据，如图 A-4 所示。

![A434453_1_En_BookBackmatter_Figd_HTML.jpg](img/A434453_1_En_BookBackmatter_Figd_HTML.jpg)

**图 A-4.** 图像处理模型类型

这是一个简单的类图，将元素显示为属性。构造型 `<<Map>>` 提示你可以将此模型实现为 `map` 类型。

最后一步是定义实现图像处理功能的高级进程（或 Actor）；见图 A-5。

![A434453_1_En_BookBackmatter_Fige_HTML.jpg](img/A434453_1_En_BookBackmatter_Fige_HTML.jpg)

**图 A-5.** 工作流 Actor

这仅仅说明存在一个工作流进程，它监管（以及其他内容）worker/actor 进程 Process Image。图 A-6 展示了更多细节。

![A434453_1_En_BookBackmatter_Figf_HTML.jpg](img/A434453_1_En_BookBackmatter_Figf_HTML.jpg)

**图 A-6.** 工作流状态机

你可以看到工作流是一个状态机，它会调用另一个名为 Image Processing 的状态机，如图 A-7 所示。

![A434453_1_En_BookBackmatter_Figg_HTML.jpg](img/A434453_1_En_BookBackmatter_Figg_HTML.jpg)

**图 A-7.** 图像处理状态机

这个状态机使用上方图表中的函数来实现。这里不再详细说明是否使用了 OTP 概念。正如本附录开头所述，我使用建模来轻松地完成初始设计。大多数情况下无需深入，因为代码本身记录了实现（有时，源代码文件中的文档会解释更多细节）。

在本书的其他部分，我会使用图表来展示需求，也会使用用例图。这些图表与本文讨论的图表相结合，使得描述一个使用 Erlang 和 Elixir 的系统成为可能。

## 附录 B：资源

[Erlang](http://www.erlang.org/)：`www.erlang.org`

[Elixir](http://elixir-lang.org/)：`http://elixir-lang.org`

GitHub 上的列表：Awesome Elixir：`https://github.com/h4cc/awesome-elixir`

GitHub 上的列表：Awesome Erlang：`https://github.com/drobakowski/awesome-erlang`

[Erldocs（可搜索的 Erlang 文档）](http://erldocs.com/)：`http://erldocs.com`

[Erlang Central](http://erlangcentral.org/)：`http://erlangcentral.org`

Erlang Solutions, 下载：`www.erlang-solutions.com/resources/download.html`

[Libraries.io Elixir](https://libraries.io/languages/Elixir)：`https://libraries.io/languages/Elixir`



### 书籍

Armstrong, Joe. 《Erlang 程序设计》，第 2 版。Pragmatic Bookshelf 出版社，2013 年。

Ballou, Kenny. 《学习 Elixir》。Packt 出版社，2016 年。

Eisenberg, J. David. 《Erlang 练习曲》。O'Reilly Media 出版社，2013 年。

Eisenberg, J. David. 《Elixir 练习曲》。O'Reilly Media 出版社，2014 年。

Jurić, Saša. 《Elixir 实战》。Manning 出版社，2015 年。

McCord, Chris. 《Elixir 元编程》。Pragmatic Bookshelf 出版社，2015 年。

Pereira, Paulo A. 《Elixir 食谱》。Packt 出版社，2015 年。

Thomas, Dave. 《Elixir 程序设计 1.2》。Pragmatic Bookshelf 出版社，2016 年。

Vinoski, Steve 和 Francesco Cesarini. 《使用 Erlang/OTP 设计可扩展系统》。O'Reilly Media 出版社，2016 年。

### 文章与论文

Armstrong, Joe. “Erlang 发展史.” 2007 年, [`dl.acm.org/citation.cfm?id=1238850&dl=ACM&coll=DL&CFID=495241682&CFTOKEN=12700222`](http://dl.acm.org/citation.cfm?id=1238850&dl=ACM&coll=DL&CFID=495241682&CFTOKEN=12700222)

### 在线学习

Learn You Some Erlang: [`learnyousomeerlang.com`](http://learnyousomeerlang.com)

Elixir School: [`elixirschool.com`](https://elixirschool.com)

### 博客

[Plataformatec Elixir](http://blog.plataformatec.com.br/tag/elixir/): [`blog.plataformatec.com.br/tag/elixir/`](http://blog.plataformatec.com.br/tag/elixir/)

[The Erlangelist](http://www.theerlangelist.com/): [`www.theerlangelist.com`](http://www.theerlangelist.com)

[Joe Armstrong](http://joearms.github.io/): [`joearms.github.io`](http://joearms.github.io)

[Robert Virding](http://rvirding.blogspot.com/): [`rvirding.blogspot.com`](http://rvirding.blogspot.com)

[Erlang Solutions](https://www.erlang-solutions.com/blog.html): [`www.erlang-solutions.com/blog.html`](https://www.erlang-solutions.com/blog.html)

### 论坛

[Elixir Forum](https://elixirforum.com/): [`elixirforum.com`](https://elixirforum.com)

[Reddit Erlang](https://www.reddit.com/r/erlang/): [`www.reddit.com/r/erlang/`](https://www.reddit.com/r/erlang/)

[Reddit Elixir](https://www.reddit.com/r/elixir/): [`www.reddit.com/r/elixir/`](https://www.reddit.com/r/elixir/)

[Slack Erlang](http://erlanger.slack.com/): [`erlanger.slack.com`](http://erlanger.slack.com)

[Slack Elixir](http://elixir-lang.slack.com/): [`elixir-lang.slack.com`](http://elixir-lang.slack.com)

## 附录 C：特性/框架/概念矩阵

此图展示了本书中使用的所有特性、概念和模式。虚线表示组内关联，带箭头的实线表示使用关系。

![A434453_1_En_BookBackmatter_Figh_HTML.jpg](img/A434453_1_En_BookBackmatter_Figh_HTML.jpg)

图 C-1. 特性/框架/概念矩阵

左侧部分（第 2 部分有描述）是功能性和非功能性的服务特性。这些特性使用 Erlang/OTP/Elixir 语言结构实现，如图中间部分所示。右侧显示更通用的概念和模式，以及它们在第 5 部分各章节中的分组方式。

## 附录 D：Erlang 与 Elixir 快速指南

以下代码示例展示了 Erlang 和 Elixir 的不同语法。更多信息请参考附录 B，其中列出了学习这两种语言的资源。

### 代码注释

Erlang - 注释

```
% 单行注释或行内注释
%% 用于注释函数
%%% 用于注释模块
% Erlang 没有多行注释结构
```

Elixir - 注释

```
#### 单行注释或行内注释
#### 文档有自己的语法，与注释不同
#### Elixir 没有多行注释结构
```

### 变量

Erlang - 变量

```
% 所有变量名必须以大写字母开头
VarString = "hello world".
```

Elixir - 变量

```
varstring = "hello world"
```

### 原子

Erlang - 原子

```
% 除非使用引号，否则原子以小写字符开头
v.
'atom with space'.
is_atom('atom with space'). % -> true
is_atom(false). % -> true
```

Elixir - 原子

```
:v
:"atom with space"
is_atom(:"atom with space") # -> true
is_atom(false) # -> true
```

### 数据类型

Erlang - 字符串

```
S1 = "hello world".
S2 = [104,101,108,108,111,32,119,111,114,108,100]. % 整数列表
S3 = [$h,$e,$l,$l,$o,$ ,$w,$o,$r,$l,$d]. % 字符的 ASCII 值
S4 = <<"hello world">>. % 每字符一个字节
```

Elixir - 字符串

```
s1 = "hello world"
s2 = [104,101,108,108,111,32,119,111,114,108,100] # 整数列表
s3 = [?h,?e,?l,?l,?o,?\s,?w,?o,?r,?l,?d] # 字符的 ASCII 值
s4 = <<"hello world">> # 每字符一个字节
```

Erlang - 字符串操作

```
S = "hello world".
string:len(S). % -> 11
string:equal(S,"hello"). % -> false
string:concat("hello", " world"). % -> "hello world"
string:tokens(S,[$ ]). % -> ["hello","world"]
string:to_upper(S). % -> "HELLO WORLD"
```

Elixir - 字符串操作

```
s = "hello world"
String.length(s) # -> 11
String.equivalent?(s,"hello") # -> false
"hello" <> " world" # -> "hello world"
String.split(s) # -> ["hello","world"]
String.upcase(s) # -> "HELLO WORLD"
```

Erlang - 数字

```
V1 = 1.0.
V2 = 3.
N1 = 16#FF. % -> 255; 基数为 16
V1 + V2. % -> 4.0
```

Elixir - 数字

```
v1 = 1.0
v2 = 3
n1 = 0xFF # -> 255; 基数为 16
v1 + v2 # -> 4.0
```

Erlang - 二进制

```
% Bin 是一个包含三个整数的列表，分别用 8 位、8 位和 3 位编码
Bin = <<16,2,1:3>>. % -> <<16,2,1:3>>
% BinList 是一个包含三个整数的列表，分别用 8 位编码
BinList = <<16,2,1>>. % -> <<16,2,1>>
binary_to_list(BinList). % -> [16,2,1]
```

Elixir - 二进制

```
