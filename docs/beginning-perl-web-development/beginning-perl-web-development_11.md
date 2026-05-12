# Mason 中的组件与语法

组件可以调用其他组件，在它们与当前请求之间传递信息。清单 13-1 所示的示例本身就是一个组件。稍微复杂一点的示例如清单 13-2 所示。

**清单 13-2. 一个稍复杂的 Mason 示例**

```
% my $time = time;
The time is <% $time %>, thanks for visiting.
```

该示例的运行结果如图 13-3 所示。

![](img/image_rsrc3ER.jpg)  
**图 13-3. 清单 13-2 的输出，该示例使用稍复杂的 Mason 语法处理变量**

从清单 13-2 和图 13-3 可以看出，变量`$time`在模板处理时被替换。使用浏览器的刷新功能会看到时间每次刷新都在变化，当然，除非你在同一秒内多次刷新。

在清单 13-2 中，你还看到了另一种语法：单百分号（`%`）。`%`用于表示 Mason 化页面中的单行 Perl 代码。我们将在下一节更详细地介绍组件语法，然后讨论组件的参数和返回值。

#### 语法

考虑到组件的强大功能，其语法实际上相当简单。需要处理的代码块由几种定界符标识，正如你在清单 13-1 和 13-2 的示例中看到的那样。

`<%perl>`和`</%perl>`之间的内容被视为 Perl 代码块进行求值。这种语法通常在需要多行 Perl 代码时使用。`<%`和`%>`之间的内容作为单个表达式进行求值。这种语法常用于在网页文本中插入变量或单条语句。

最后，`%`用于表示页面中的单行 Perl 代码。此语法常与条件语句和循环配合使用。请考虑清单 13-3 中的示例。

**清单 13-3. Mason 页面中的条件语句**

```
% my $name = "Steve";
Welcome to the page,
% if ($name eq "Steve") {
    thank you for visiting again <% $name %>.
% } else {
    it is nice of you to visit.
% }
```

此示例的输出结果如图 13-4 所示。

![](img/image_rsrc3ES.jpg)  
**图 13-4. 使用条件语句的示例**

由于示例中的变量被预定义为`"Steve"`，`if()`语句中的条件得到了满足。如果更改`$name`变量的值，则会执行`else`部分。请考虑清单 13-4 中修改后的代码。

**清单 13-4. Mason 页面中稍作修改的条件语句**

```
% my $name = "sssSteve";
Welcome to the page,
% if ($name eq "Steve") {
    thank you for visiting again <% $name %>.
% } else {
    it is nice of you to visit.
% }
```

此代码的运行结果如图 13-5 所示。

![](img/image_rsrc3ET.jpg)  
**图 13-5. 修改后的条件代码实际运行效果**

> **提示** 在实践中，当只有几行代码需要处理时，我倾向于使用`<%`和`%>`或者每行代码使用单个`%`。我发现每行输入`%`比使用更正式的`<%perl>`和`</%perl>`要简单，除非有特殊原因必须使用`<%perl>`（稍后你会看到一个这样的例子）。

在 Mason 中还有四种常用的标签类型。这些类型包括用于表示调用另一个组件的`<&`和`&>`。可以将这类比作函数调用；参数可以通过调用传递。

另一种类型是`<%init>`和`</%init>`，表示在主页面处理之前要处理的一个代码块。`<%once>`和`</%once>`标签用于在组件加载时仅需运行一次的代码，例如使用`use`指令将`DBI`导入到命名空间（`use DBI;`）。

Mason 的最后一种定界符或标记类型是`<%args>`和`</%args>`，用于处理传入组件的参数。

Mason 还提供了其他类型的标记，但本节描述的这七种标签类型是你在刚接触 Mason 时很可能会遇到的。表 13-2 总结了这七种常用的 Mason 定界符。

**表 13-2. 常用的 Mason 定界符**

| 定界符 | 用途 |
|-----------|---------|
| `<% ... %>` | 执行语句并内联插入值。 |
| `%` | 执行单行 Perl 代码、条件语句和循环。 |
| `<& ... &>` | 调用另一个组件。 |
| `<%args> ... </%args>` | 处理传入组件的参数。 |
| `<%init> ... </%init>` | 在主页面之前处理。 |
| `<%once> ... </%once>` | 在组件初始化时仅处理一次。 |

还有其他可用的标签，例如用于初始化和清理的标签。值得注意的是，`<%shared>`标签在使用 Mason 编写 CGI 程序时很有用。使用`<%shared>`声明的变量在每个请求时初始化，而不是像`<%once>`那样在每个组件初始化时初始化。因此，在 CGI 应用程序中，使用`<%shared>`进行变量声明是一个好方法。

例如，当一个组件第一次被初始化时，你可能希望共享`DBI`命名空间以供组件在其生命周期中使用。然而，CGI 内部使用的任何变量应该只在每个请求的基础上存在。因此，代码看起来会像这样：

```
<%once>
use DBI;
</%once>
<%shared>
my $variable1;
my $othervariable;
</%shared>
```

##### 参数

当你使用 Mason 调用组件时，通常需要传递一个或多个参数。例如，你可能使用 Mason 来管理网页的公共页眉和页脚。页眉的 HTML 需要设置页面标题和其他特定于当前构建页面的参数。在调用组件时，你将类似标题这样的参数传递给被调用的组件。

现在，既然我已经尝试用文字解释这个概念两次了（或许效果有限），我将展示一个代码示例，这可能有助于澄清问题。清单 13-5 中的示例直接取自于我的网站主页`http://www.braingia.org`。

**清单 13-5. 带参数调用 Mason 组件**

```
<& /header.mase, title=>"Braingia.org - Steve Suehring's Home Page",maintitle=> "Intarweb" &>
(HTML continues hereafter...)
```

从清单 13-5 的示例中，你可以看到组件的开始标签`<&`，后面跟着组件名称，这里是`header.mase`。接下来是两个参数：`title`和`maintitle`。然后，这些参数在文件`header.mase`的`<%args> ... </%args>`部分进行定义。

文件`header.mase`的开头声明了这些参数：

```
<%args>
$title
$maintitle
</%args>
```

该文件继续包含 HTML 和 JavaScript，最终在文件内部使用了标准的 HTML `<title> ... </title>`标签：

```
<title><% $title %></title>
```

在`header.mase`包含的标记稍后处，出现了`$maintitle`变量：

```
<%perl>
    unless ($maintitle eq "Intarweb") {
</%perl>
<a href="http://www.braingia.org/">Braingia.org Home </a> /
<% $maintitle %>
<%perl>
    }
</%perl>
```

由于包含在`<%perl>`和`</%perl>`内的行只有一行代码，本可以用单个`%`来写。但是，为了便于阅读，页面源文件进行了缩进；因此，因为`%`需要放在行首，那样会破坏缩进格式。（注意：这里显示的代码示例并未体现缩进。）

当这段 Mason 化代码在 Web 浏览器中查看时，会生成如图 13-6 所示的页面。从图中可以看出，标题和`maintitle`已经显示在页面中了。

![](img/image_rsrc3EU.jpg)  
**图 13-6. 在 Web 浏览器中查看的 Mason 页面**

##### 返回值

Mason 组件在被调用时也可以返回值，这与组件默认返回`undef`的行为不同。`return()`函数使这成为可能。通过使用组件返回值，可以在其自身的组件内定义常用函数，从而实现代码复用。

让组件返回值就像调用 Perl 标准的`return()`函数一样简单。考虑这个返回温度的示例：

```
<%init>
my $temperature = 4;
return $temperature;
</%init>
```

调用带有返回值的组件可能不那么直观。与使用常规的`<& ... &>`语法调用组件不同，你需要使用一种类似函数调用的方式。具体来说，你可以像这样调用一个返回值的组件：

```
my $result = /some/component, arg1=>"value1", arg2=>"value2";
```

请注意，这里使用了组件的路径（`/some/component`），后跟逗号和参数。这种语法允许你捕获被调用组件的返回值，并将其赋给一个变量。



&> 语法，你需要使用即将介绍的 `$m->comp('component_name')` 语法来调用它。例如，要从刚刚展示的代码中获取温度，你可以将组件保存在名为 `get_temp` 的文件中，然后从常规的 Mason 组件中调用该组件：
```
% my $temp = $m->comp('get_temp');
```
在运行时，Mason 会解释这行代码，调用位于 `get_temp` 文件中的函数，并将其返回值放入 `$temp` 变量中。

##### 请求对象

在 Mason 组件中会自动提供两个请求对象：`$r` 和 `$m`。`$r` 请求对象是来自 `mod_perl` 的 Apache 请求对象。因此，在 `mod_perl` 环境中编程时可用的 `$r` 方法会自动传递给 Mason 中的组件。`$r` 和 `$m` 都特定于 Apache 正在处理的当前请求。`$m` 对象是 Mason 特有的对象，它允许访问各种 Mason 参数、方法和其他组件。你可以通过 `$m` 控制缓存、读取文件以及执行许多高级任务。

例如，你可以通过以下语法使用 `$m` 调用其他组件：
```
$m->comp(component_name, arguments)
```
当你以这种方式调用组件时，该组件返回的任何内容都会被发送到正常的输出流。这对于组件返回 HTML 的情况（如前文头部示例所示）是可行的。

然而，当组件的输出不应发送到输出流时，可以使用 `scomp` 函数。使用 `scomp` 调用组件会将其输出发送到字符串而不是输出流：
```
$m->scomp(component_name, arguments)
```

Mason 的 `abort()` 方法用于中止或停止组件的处理。在你想要立即停止处理并在满足特定条件时抛出错误的情况下，这可能会很有帮助——例如，当用户或 IP 地址无权查看文档时。
```
$m->abort()
```
有关 `abort()` 方法的更多信息，请参阅 `HTML::Mason::Exception::Abort` 的 `perldoc` 文档。有关 Apache 请求对象的完整描述，请参阅 `HTML::Mason::Request` 的 `perldoc` 文档，并参考本书的第 10 章和第 11 章。此外，`Apache::Request` 包含通过 `$r` 可用的方法和属性的相关信息。

##### 处理器

处理器用于在组件处理之前或找不到组件时执行代码的特定情况。处理器主要负责处理你可能希望对组件进行预处理或动态加载组件的特殊情况。两种类型的处理器是 `dhandler` 和 `autohandler`，以下小节将对它们进行讨论。

###### Dhandler

你可以使用 `dhandler`（即默认处理器）来创建或处理针对实际不存在且需要动态创建的资源的请求。例如，你可能在 `http://www.example.com/products/item/01` 创建了一个动态网页。但是，你实际上并没有 `/products/item/01` 这个页面，而是依靠 `dhandler` 来服务该请求。

当 Mason 收到一个对不存在的组件的请求时，它会沿着 URI 的路径向后搜索，寻找名为 `dhandler` 的组件。当 Mason 找到它时，`dhandler` 组件会被处理，并传入被调用的原始组件的名称。传递给 `dhandler` 的确切参数取决于 Mason 找到 `dhandler` 的位置。

按照这个例子，这里是原始请求，但没有这样的资源：
`http://www.example.com/products/item/01`
以下搜索在直接目录中进行：
`http://www.example.com/products/item/dhandler`
如果未找到 `dhandler`，则向上移动一级并重试：
`http://www.example.com/products/dhandler`
如果找到了 `dhandler`，则将参数 `'item/01'` 传递给 `dhandler` 并停止搜索。

`dhandler` 通过 `$m->dhandler_arg` 接收其参数。这意味着组件 `'item/01'` 会被传递到 `dhandler` 中，并且可以在运行时从数据库或其他地方动态加载。你可以通过调用 `$m->decline` 来级联或将执行权传递给下一个 `dhandler`。

此外，你可以使用 `dhandler_name` 参数将组件的名称从默认值（`dhandler`）更改。在 Apache 配置中，这将被称为 `MasonDhandlerName`，并接受一个字符串：
```
MasonDhandlerName default_handler_doc
```
你也可以通过将 `MasonDhandlerName` 设置为空字符串来完全禁用 `dhandler`：
```
MasonDhandlerName ""
```

###### Autohandler

Autohandler 实际上会在顶层组件处理之前被处理，通常用于设置公共的页眉或页脚以及全局变量。`autohandler` 在当前请求的目录中搜索名为 `autohandler` 的组件，然后在处理来自请求的顶层组件之前处理该组件。与 `dhandler` 类似，`autohandler` 的名称可以使用 `autohandler_name` 参数从默认的 `autohandler` 更改为另一个有效名称。在 Apache 配置中，此参数称为 `MasonAutohandlerName`。可以有多个 `autohandler`。有关更多信息，请参阅 `http://www.masonhq.com/docs/manual/Devel.html` 的 Mason 开发者手册。

#### 子请求及其他

当你调用一个组件时，它通常不会像顶层组件那样经历相同的步骤，例如一些初始化和搜索处理器。如果你希望被调用的组件经历这些步骤，则需要将其设为子请求。创建和执行子请求是一个两步过程：首先创建子请求本身，然后调用其 `exec` 方法。子请求是通过 `$m` 的 `make_subrequest` 方法创建的，例如：
```
<%perl>
my $subreq = $m->make_subrequest( comp => 'component_name', args => 'arguments' );
$subreq->exec;
</%perl>
```
除了子请求之外，Mason 的其他功能可能在你学习 Mason 和需要额外功能时对你有所帮助。有关这些其他功能的更多信息，请参阅 Mason 网站 `http://www.masonhq.com`。对于希望深入了解 Mason 的管理员和开发人员来说，Mason 网站是一个极好的资源。

#### 使用 Mason 构建网站

你在网站上使用 Mason 的数量和程度将由你的目标和希望在网站上部署的应用程序决定。例如，通过使用公共页眉和页脚在（主要是）静态网站上部署 Mason 是开始学习 Mason 及其语法和结构的一种绝佳方式。显然，使用 Mason 构建一个完整的应用程序会涉及更多内容，并需要使用 Mason 的更多方面。本节将提供一些动手实践的 Masonized 网站示例。

在本节中，我假设你已经使用 Apache 设置好了 Mason 环境。我还假设 Mason 将处理扩展名为 `.mhtml` 的文件。这个假设并非基于偏好，更多的是为了方便起见，为示例选择一种格式并持续使用，所以如果你使用 `.html` 或 `.anything` 作为 Mason 的标准扩展名，你不必觉得需要更改它。

##### 构建页面

最简单的起点可能就是创建一个网页，我将其命名为 `myfirstmason.mhtml`。在该页面中，我会放入一些格式不太规范的 HTML，添加代码来初始化一个变量，为该变量设置一个值，并将该变量连同一些其他文本一起输出到浏览器。清单 13-6 展示了 `myfirstmason.mhtml` 的代码。

**清单 13-6. 第一个 Mason 页面**
```
<html><head><title>我的第一个 Mason</title></head>
% my ($sec,$min,$hour,$mday,$mon,$year,$wday,$yday,$isdst) = localtime(time);
<body> 今天。</p>
<p>版权 © <% $year+1900 %>, Steve Suehring</p>
</body> </html>
```
清单 13-6 是你可能会在网页页脚中实际看到的内容（并且可以打赌它会在本章中再次出现）。



