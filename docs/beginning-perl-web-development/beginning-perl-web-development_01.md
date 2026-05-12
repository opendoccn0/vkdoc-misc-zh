# 使用 Perl 进行 CGI 开发

## 第一部分

### 第 1 章 CGI 模块

`CGI`模块是使用 Perl 进行 Web 开发的核心。事实上，对于某些人来说，`CGI`模块就是他们使用 Perl 进行 Web 开发的全部内容。然而，Perl 在 Web 领域的应用远不止 CGI。你可以通过 Perl 程序以无数种方式与互联网交互。本书将向你展示其中的许多方法。即便如此，`CGI`模块仍是一个很好的起点。

在本章中，你将学习基于 Perl 的 CGI 应用程序开发的基础知识，包括如何使用面向函数和面向对象两种风格，`CGI`模块提供的一些函数，如何使用环境变量，调试和排查 CGI 应用程序问题的技巧，以及至关重要的安全注意事项。让我们从 CGI 的介绍开始。

#### CGI 概述

CGI，即通用网关接口，是 Web 服务器与客户端（例如使用 Web 浏览器的用户）之间的通信标准。随着时间的推移，CGI 已经演变为指代与 Web 服务器协同工作的一类程序。这些程序本身被认为是独立于 Web 服务器或与其分离的，但它们在客户端和服务器之间提供了网关——因此得名“通用网关接口”中的“网关”部分。

CGI 本身就是一个标准。当前的标准提供了一个通用接口，这意味着 CGI 程序可以用多种语言编写。在可用于编写 CGI 程序的语言中，Perl 可以说是最常见的。Perl 提供了易于使用的语法，学习曲线平缓。然而，Perl 及其众多模块具有令人难以置信的强大和健壮性。

通常在 Unix/Linux 系统上运行的 Apache Web 服务器，在互联网上所有 Web 服务器中持续占据主导市场份额。¹ Perl 在这些相同的 Unix/Linux 系统上也非常普遍。可用性和强大性使得 Perl 在 CGI 开发中无处不在。

> **注意** 如果你不熟悉 Perl，请翻到本书的附录以了解该语言的概述。在该附录中，你会找到摘自 James Lee 所著《Beginning Perl, Second Edition》（Apress，2004）的节选。我建议购买一本《Beginning Perl》来全面学习该语言。

¹ Netcraft（http://news.netcraft.com/archives/web_server_survey.html）进行的调查证实了这一事实。

在相当长的一段时间里（以互联网时间计），CGI 经常借助一个名为`cgi-lib.pl`的库来开发。CGI 库，或称`cgi-lib`，是一种面向函数的方式来简化 Perl 中 CGI 程序的开发。开发者可以使用该库的通用函数，而无需从头重写这些函数。`cgi-lib`也使经验较少的开发者能够编写出非常强大的应用程序来与 Web 交互。

随着互联网的发展，基于 Perl 的 CGI 开发者的需求也在增长。`CGI`模块（以模块文件本身的名称命名为`CGI.pm`）为开发者提供了一个非常强大的接口，用于处理常见的 CGI 编写任务。`CGI.pm`随 Perl 5 一起提供。`CGI.pm`既可以像`cgi-lib`那样以面向函数的方式使用，也可以以面向对象的方式使用，允许开发者在程序中使用多个 CGI 对象。

这两种方法的主要区别在于调用方法的方式。使用面向函数的方法，你必须在声明`CGI`模块时调用每个方法。面向对象的方法则使这些方法随时可用，无论你是否事先明确指定要将它们包含在程序中。

当以面向函数的方式使用`CGI`模块时，你可以选择只导入将要使用的个别方法，也可以仅在预定义的逻辑方法组内导入这些函数。`CGI.pm`目前有几个这样的分组，如表 1-1 所示。你将在本章后面看到如何使用这些方法。

**表 1-1.** `CGI.pm` 方法分组

| 分组          | 描述 |
|--------------|-------------|
| `:all`       | 包含`CGI.pm`模块中所有可用的方法 |
| `:cgi`       | 包含特定于 CGI 协议的方法 |
| `:form`      | 包含用于生成表单的方法 |
| `:html`      | `:html2`、`:html3`、`:html4`和`:netscape`组的超集 |
| `:html2`     | 包含使开发者能够快速使用 HTML 2.0 规范中元素的方法 |
| `:html3`     | 与`:html2`组类似，包含使开发者能够快速使用 HTML 3.2 规范中元素的方法 |
| `:html4`     | 包含使开发者能够快速使用 HTML 4.01 规范中元素的方法 |
| `:netscape`  | 包含 HTML 3.2 规范的 Netscape 扩展，包括我最喜欢的 HTML 标签`<BLINK>`的快捷方式 |
| `:multipart` | 包含用于处理 MIME 类型的方法 |
| `:standard`  | 可能是最常用的方法组，是`:html2`、`:html3`、`:html4`、`:form`和`:cgi`组的超集 |

#### 本章所需环境

本章的示例使用`CGI.pm` 3.04 版，运行在基于 Linux 的 Apache（1.3.N 版）服务器上。尽管 Apache 2 已经发布，但 1.3 分支在撰写本文时仍然稳定且非常常见。1.3 分支对初学者来说也更容易上手，因此是本书的良好选择。不过，本章中的例程应该能在许多不同版本的 Apache 或其他兼容 CGI 的 Web 服务器上运行，也能与不同版本的`CGI.pm`模块配合使用。

你始终可以从 http://search.cpan.org/dist/CGI.pm/ 获取最新版本的`CGI.pm`。

你还必须能够在所选的 Web 服务器上执行 CGI 程序。例如，在 Apache 服务器上，你需要一个类似这样的指令：

```
Options ExecCGI
```

任何 CGI 测试都必须在 Apache 中启用了`ExecCGI`选项的目录下进行。²

虽然显而易见（我希望如此），但我还是要指出，你的系统上需要安装 Perl。你还需要知道 Perl 在系统中的位置。Perl 通常位于`/usr/bin`，但有时也会在`/usr/local/bin`或其他地方。如果不确定，可以使用`which`命令来查找 Perl 解释器：

```
% which perl
```

系统将响应其搜索路径中找到的第一个 Perl 实例。在这个例子中，我的系统恰好响应了：

```
/usr/local/bin/perl
```

这让我有点困惑，因为我知道这个系统上也安装了`/usr/bin/perl`。查看`/usr/local/bin/perl`发现它仅仅是指向`/usr/bin`中真实 Perl 的符号链接³：

```
% ls -la /usr/local/bin/perl
lrwxrwxrwx 1 root staff 13 Feb 24 2002 /usr/local/bin/perl -> /usr/bin/perl
```

² 有关为 CGI 配置 Apache 的更多信息，请参阅 Apache 文档 http://httpd.apache.org/docs/howto/cgi.html。
³ 现在，如果我能记得我早在 2002 年为什么要创建那个符号链接就好了。在长寿系统上进行系统管理的乐趣总是让我惊叹不已。

#### Hello World，CGI 风格

在深入探讨之前，为了帮助测试你的 CGI 环境，这里提供了必要的“Hello World”示例。我将向你展示如何使用面向函数和面向对象两种方法创建此示例，以突出这两种方法之间的基本差异。

##### 面向函数的 Hello World

如前所述，面向函数的方法要求开发者在其程序中显式调用或导入所需的函数。有时这是通过导入方法组而不是导入单个方法本身来完成的。回想一下表 1-1 中列出的方法组。

我在实践中看到的最常用的方法分组是`:standard`组。该方法组包含了最常用的方法，包括那些能轻松创建和使用 Web 表单的方法，以及围绕这些表单的 HTML。你将在第一个 Hello World 示例中使用`:standard`组。

> **警告** 新手开发者可能倾向于使用`CGI.pm`中的`:all`方法组。然而，这样做可能会造成安全风险，因为不必要的方法会被导入到你的命名空间中。最好只使用程序功能所必需的方法。在安全性和复杂性之间永无止境的斗争中，`:standard`组提供了一个良好的折衷方案。

###### 创建脚本

面向函数的 CGI 开发方法允许你快速开发小型 CGI 脚本。使用面向函数的方法，脚本中的个别方法可以直接调用，而无需创建通过其调用方法的对象，这可能会增加开发开销。这使得创建第一个脚本相当简单，但它应该能让你初步了解开发 CGI 时所涉及的几个函数。

清单 1-1 中的代码展示了一个使用面向函数方法编写的 Hello World 脚本。

**清单 1-1.** 面向函数风格的 Hello World

```perl
#!/usr/bin/perl -T
use strict;
use CGI ':standard';

print header;
print start_html('Hello World');
print h1('Hello World');
print end_html();
exit;
```

你可以将此代码放入你喜欢的文本编辑器中，并将其保存到 Web 服务器上定义为运行 CGI 脚本的位置。例如，我将此脚本保存为`hello.cgi`，放在运行 Debian 3.0 的服务器的`/usr/lib/cgi-bin`目录下。

不要忘记 CGI 需要正确的权限才能运行。这通常可以通过`chmod 755 <脚本名.cgi>`命令来完成：

```
chmod 755 /usr/lib/cgi-bin/hello.cgi
```

要在 Web 浏览器中查看代码，请将浏览器指向该 CGI 脚本的 URL。例如，我的脚本在 IP 地址为`192.168.1.10`的服务器上。将服务器地址与别名后的脚本位置组合起来，得到以下 URL：

`http://192.168.1.10/cgi-bin/hello.cgi`

显然，你的服务器的 URL 可能会与此示例不同。如果一切顺利，你应该会看到一个类似于图 1-1 的页面。如果不顺利，请跳到本章的“调试和故障排除”部分。

[图片]

**图 1-1.** 在 Web 浏览器中查看的 Hello World 示例

这就是编写第一个 CGI 脚本的全部内容。当然，如果 Perl CGI 模块真的就只有这些，这本书就不会这么厚了。在接下来的章节中，我将详细介绍`CGI`模块，向你展示如何使用它与 Web 表单交互并构建应用程序。

###### 代码回顾

在清单 1-1 中，你看到了 Perl 解释器的标准调用`#!/usr/bin/perl`。然而，调用中还添加了一个`-T`选项：

```perl
#!/usr/bin/perl -T
```

有关`-T`选项的更多信息，请参阅本章后面的“CGI 程序的安全注意事项”部分。现在，只需知道它在那里就足够了。

下一行代码为脚本启用了严格检查：

```perl
use strict;
```

与`-T`选项类似，`strict`指令也与安全有关，将在本章后面的“CGI 程序的安全注意事项”部分中解释。这一行将出现在本章的每个脚本中。

在`use strict;`之后是实际调用`CGI.pm`模块的代码，更具体地说是调用该模块中的`:standard`方法组。

```perl
use CGI ':standard';
```

你可能会看到这个方法组调用使用`qw()`运算符，如下所示：

```perl
use CGI qw(:standard);
```

或者

```perl
use CGI qw/:standard/;
```

`qw()`运算符是一个引号运算符，它根据空白字符将给定的字符串分隔成单独的元素。所有这些调用（以及使用`qw`的其他调用）都是有效的，并且本质上产生相同的结果，即调用`:standard`方法组。除了`qw()`之外，Perl 还有许多引号和类引号字符。关于这些以及所有其他 Perl 运算符的更多信息，请参阅`perlop`文档（http://perldoc.perl.org/perlop.html）。

本脚本使用了`CGI`模块的四个函数，如下所示：

```perl
print header;
print start_html('Hello World');
print h1('Hello World');
print end_html();
```

第一个函数`header()`将`Content-Type`发送到浏览器。在此例中，`header()`函数等同于在脚本中使用以下代码（有关`Content-Type`以及额外换行符原因的更多信息，请参阅第 5 章）：

```perl
print "Content-Type: text/html\n\n";
```

`header()`函数也可用于其他 HTTP 标头，例如 cookie。

接下来使用的 CGI 函数是`start_html()`。此函数开始页面的 HTML 部分，包含`<title>`、`<html>`、`<head>`等元素。在此例中，脚本调用`start_html()`函数并传入字符串参数`'Hello World'`。正如你在图 1-1 中所见，此参数被放置在 Web 浏览器的标题栏中。

本脚本中调用的另一个 CGI 函数是`h1()`。此函数在其参数周围放置一个`<h1>`元素。在这种情况下，传递的参数是`'Hello World'`，正如你在图 1-1 的结果中所见，短语“Hello World”确实被赋予了`<h1>`的大小。

最后，调用`end_html()`函数来提供`</body>`和`</html>`结束标签。

示例中的代码使用分号（`;`）结束每一行，然后用另一个`print`语句开始下一行。这样做是为了使代码更易于阅读。然而，在编写 CGI 应用程序时，使用逗号代替分号是很常见的，因此代码如下所示：

```perl
#!/usr/bin/perl -T
use strict;
use CGI ':standard';

print header,
      start_html('Hello World'),
      h1('Hello World'),
      end_html();
exit;
```

此代码在功能上与清单 1-1 中的形式等效，但确实节省了一些按键操作。

##### 面向对象的 Hello World

在以面向对象的方式编写 CGI 应用程序时，你必须实例化一个新的 CGI 对象。这实际上意味着你可以在程序中使用多个 CGI 对象。

###### 创建脚本

面向对象的 Hello World 脚本，如清单 1-2 所示，只使用了一个 CGI 对象。事实上，在大多数 CGI 程序中使用多个 CGI 对象并不常见。

**清单 1-2.** 面向对象风格的 Hello World

```perl
#!/usr/bin/perl -T
use strict;
use CGI;

my $cgi = new CGI;

print $cgi->header;
print $cgi->start_html('Hello World');
print $cgi->h1('Hello World');
print $cgi->end_html();
exit;
```

与面向函数示例中的代码一样，你可以将清单 1-2 放入你喜欢的文本编辑器中，并将其保存到 Web 服务器上定义为运行 CGI 脚本的位置。例如，我将此脚本保存为`hello-oo.cgi`（`oo`代表面对对象—多有创意），放在运行 Debian 3.0 的服务器的`/usr/lib/cgi-bin`目录下。再次强调，记住 CGI 需要正确的权限才能运行，这通常通过`chmod 755 <脚本名.cgi>`命令完成，如下例所示：

```
chmod 755 /usr/lib/cgi-bin/hello-oo.cgi
```

要在 Web 浏览器中查看代码，请将浏览器指向该 CGI 脚本的 URL，如下例所示，我的服务器 IP 地址为`192.168.1.10`：

`http://192.168.1.10/cgi-bin/hello-oo.cgi`

你应该会看到一个类似于图 1-2 的页面。同样，如果脚本出现问题，请参阅本章后面的“调试和故障排除”部分。

[图片]

**图 1-2.** 在 Web 浏览器中查看的面向对象 Hello World 示例

###### 代码回顾

如果你认为`hello-oo.cgi`的代码与`hello.cgi`的代码惊人地相似，那么你是对的。主要区别在于此版本中调用`CGI`模块内函数的方式。

回想一下，在面向函数的示例中，程序在`use CGI`行调用了方法分组`:standard`。在面向对象模型中，这个调用不是必需的。因此，该行简单地写成：

```perl
use CGI;
```

下一行是面向对象方法的新内容，负责实例化 CGI 对象，以便你可以在稍后调用其方法。这行代码创建了一个名为`$cgi`的 CGI 对象：

```perl
my $cgi = new CGI;
```

注意，脚本可以使用任何标量变量名，不一定要用`$cgi`。许多示例使用`$q`作为此 CGI 对象的变量名。

接下来调用四个 CGI 函数。注意这些调用看起来与面向函数版本中的调用不同。

```perl
print $cgi->header;
print $cgi->start_html('Hello World');
print $cgi->h1('Hello World');
print $cgi->end_html();
```

每个函数调用的实例都必须通过之前创建的 CGI 对象（`$cgi`）进行调用。如果试图在没有通过`$cgi`对象限定的情况下调用这些函数中的任何一个，将导致“内部服务器错误”消息。

与清单 1-1 中的示例一样，此示例中的代码使用分号格式，但逗号格式也是可以接受且常见的。使用逗号格式时，代码如下所示：

```perl
#!/usr/bin/perl -T
use strict;
use CGI;

my $cgi = new CGI;

print $cgi->header,
      $cgi->start_html('Hello World'),
      $cgi->h1('Hello World'),
      $cgi->end_html();
exit;
```

#### 深入探讨 CGI.pm 函数

`CGI`模块拥有大量函数，使程序员的工作更轻松。这些函数范围广泛，从创建 HTML 标签、HTTP 标头和 cookie，到处理 Web 表单。本节将介绍一些最常用的函数。

##### HTML 快捷方式

`CGI`模块中的 HTML 函数节省了时间，并使代码看起来更整洁。如果没有这些 HTML 函数，CGI 程序将不得不包含与 Perl 代码交织的 HTML 片段，读取包含 HTML 的外部文件，或者（更常见地）结合使用这些技术。这使得代码的故障排除和调试变得困难得多。

大多数 HTML 3.2 和 4.0 标签都可以通过`CGI`模块中的函数获得。只需使用`print`语句调用 HTML 函数，它就会被发送到输出的页面。

回想一下清单 1-1 和 1-2 中的 Hello World 示例。这些示例使用`h1()`函数在短语“Hello World”周围创建了一个`<h1></h1>` HTML 标签。查看结果页面的源代码显示如下 HTML：

```html
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML Basic 1.0//EN"
"http://www.w3.org/TR/xhtml-basic/xhtml-basic10.dtd">
<html lang="en-US">
<head><title>Hello World</title>
</head><body><h1>Hello World</h1></body></html>
```

`CGI`模块函数通常会同时创建起始和结束 HTML 标签。但是，如果你希望手动创建这些标签，可以通过在函数调用前加上`start_`或`end_`来实现，如下例所示：

```perl
print start_h1;
print "This is some text";
print end_h1;
```

这段代码产生一个开始`<h1>`标签，后面跟着一些文本，然后是一个结束`</h1>`标签。有关 HTML 元素生成的更多信息，请参阅`CGI`模块文档（在终端窗口中输入`perldoc CGI`）。

你也可以为 HTML 标签定义自己的函数。这允许你定义和调用`CGI`模块中尚未提供的 HTML 标签。例如，假设某个浏览器中有一个新的 HTML 标签`<snow>`可用，并且你想在 CGI 程序中使用它。你只需要定义该函数，如下所示：

```perl
use CGI qw/:standard snow/
```

然后你可以像调用任何其他 HTML 函数一样调用它：

```perl
print snow('Fall');
```

生成的 HTML 看起来像这样：

```html
<snow>Fall</snow>
```

##### 动态页面和表单

就像标准的 HTML 元素可以通过`CGI`模块中的函数获得一样，表单元素也是如此。例如，开始和结束表单的标签、文本字段和其他输入字段的代码以及按钮的代码都可以作为`CGI`模块函数使用。这些函数的语法与调用 HTML 标签函数的语法相同。

考虑清单 1-3 中所示的代码。

**清单 1-3.** 使用 CGI 模块接受输入的代码

```perl
#!/usr/bin/perl -T
use strict;
use CGI qw/:standard/;

print header,
      start_html('Hello'),
      start_form,
      "Enter your name: ",textfield('name'),
      submit,
      end_form,
      hr,
      end_html;
exit;
```

当代码保存到 Web 服务器并通过浏览器查看时，它应该看起来像图 1-3。它看起来像一个普通的表单，但暂时不要费心填写姓名并点击提交。还没有处理它的代码！

[图片]

**图 1-3.** 使用 CGI 模块函数创建的表单

查看结果 HTML 页面的源代码，揭示了这段 Perl 代码在后台所做的工作：

```html
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML Basic 1.0//EN"
"http://www.w3.org/TR/xhtml-basic/xhtml-basic10.dtd">
<html lang="en-US"><head><title>Hello</title>
</head><body><form method="post" action="/cgi-bin/name.cgi"
enctype="application/x-www-form-urlencoded">
Enter your name: <input type="text" name="name" />
<input type="submit" name=".submit" /></form></body></html>
```

如你所见，`start_form()`函数在页面中插入了一个`<form>`标签。它自动将方法设置为`POST`，并将动作设置为其自身——在此例中是`/cgi-bin/name.cgi`。你可以通过在`start_form()`函数的调用中提供这两个参数来更改它们，如下例所示：

```perl
start_form(-method=>'GET',-action=>"/cgi-bin/someothercgi.cgi")
```

然后代码将生成一个如下所示的表单标签：

```html
<form method="get" action="/cgi-bin/someothercgi" enctype="application/x-www-form-urlencoded">
```

但是，对于这个例子，让表单方法和动作保持默认值（`POST`和`/cgi-bin/name.cgi`）。

要使表单实际执行某些操作，意味着你需要在程序中处理参数。为此，你可以简单地检查`param()`函数是否返回真值。

```perl
if (param()) {
    #do something
}
```

清单 1-4 显示了一个更完整的函数，添加到清单 1-3 所示的代码中。

**清单 1-4.** 使用 CGI 模块打印输入的姓名

```perl
#!/usr/bin/perl -T
use strict;
use CGI qw/:standard/;

print header,
      start_html('Hello'),
      start_form,
      "Enter your name: ",textfield('name'),
      submit,
      end_form,
      hr;

if (param()) {
    print "Hello ", param('name'), p;
}

print end_html;
exit;
```

> **提示** 基本的`if (param())`类型的检查通常用于决定是提供默认页面还是处理 CGI 参数。例如，如果`param()`中有参数，那么 CGI 将输出“Hello,”以及`param('name')`中包含的文本字段填写的值。

用这段新代码更新你 Web 服务器上的代码。不要忘记点击 Web 浏览器中的刷新按钮，以确保你拥有新版本的页面。如果在保存新代码后未能重新加载页面，你将无法得到与我们其他人相同的结果。

现在你可以填写你的名字并点击“提交查询”按钮。如果你的名字是 Steve，你将看到如图 1-4 所示的输出。

[图片]

**图 1-4.** 根据提交的内容打印姓名

##### Cookies

Cookie 是在 HTTP 标头中发送的令牌或数据。Cookie 有时会存在于浏览器的易失性内存中，直到浏览器会话结束，也可以作为持久文本文件保存在用户的计算机上。你可以出于多种原因使用 Cookie，包括携带用户信息以增强他们的浏览体验。Cookie 提供了一种非常有用的方式来维护访问之间或会话期间的状态。

> **警告** Cookie 经常被过度使用和不必要地依赖。此外，一些用户高估了允许 Cookie 的风险，并误解了与使用 Cookie 相关的隐私问题。出于这些原因，一些用户会在浏览器中禁用 Cookie。因此，你不应该设计依赖 Cookie 来维护会话状态或其他客户端设置的应用程序。

`CGI`模块包含强大的函数来帮助创建和管理浏览器 Cookie。这里，我将向你展示一些例子。但首先，让我们看看 Cookie 由什么组成。

###### Cookie 的组成部分

Cookie 包含以下最多六个参数：

- **名称（Name）**：这是 Cookie 本身的名称，也是 Cookie 唯一必需的参数。
- **值（Value）**：Cookie 的值是一个可选项目，包含 Cookie 的对象或主题。换句话说，如果你有一个名称为`sessionid`的 Cookie，那么该`sessionid`的值可能是`515093028943`。
- **域（Domain）**：域参数指的是 Cookie 有效的互联网域。Cookie 仅在其设置的域内有效。例如，作为`example.com`的运营者，你无法读取绑定到域`example.net`的 Cookie。
- **安全（Secure）**：安全参数指的是 Cookie 是否可以通过不安全的连接（即不使用 SSL 的连接）传输。此参数的默认值是关闭，意味着 Cookie 可以通过 SSL 和非 SSL 连接传输。
- **路径（Path）**：路径参数进一步限定了域内 Cookie 有效的区域。例如，路径为`/shoppingcart`的 Cookie 将只发送给该域下`/shoppingcart`路径下的页面。该 Cookie 会被发送到`http://www.example.com/shoppingcart/checkout.cgi`，但不会被发送到`http://www.example.com/index.html`，因为`index.html`在 URL 层次结构上并不位于`/shoppingcart`路径之下。
- **过期日期（Expiration date）**：过期日期是 Cookie 不再有效的时间。如果未设置过期日期，或者——这一点很重要——如果过期日期设置错误，Cookie 将在浏览器会话结束时过期。如果过期日期未正确设置，某些浏览器可能根本不会接受 Cookie。过期日期的格式是特定的，如下所示：`Weekday, DD-MM-YYYY HH:MM:SS GMT`。

> **提示** 要清除 Cookie，通常将值设置为空或`""`就足够了。

###### Cookie 的限制

以下是 Cookie 标准本身设定的一些固有限制：

- 任何单个 Cookie 的总大小为 4KB
- 浏览器存储的 Cookie 总数为 300 个
- 任何给定服务器或域的 Cookie 总数为 20 个

虽然其中一些限制只是建议，但在使用 Cookie 时最好记住这些限制。此外，虽然不是必需的，但建议对 Cookie 中的元素进行适当编码。通常，这意味着将保留字符转义为其十六进制等效形式。例如，Cookie 中的单个空格将表示为`%20`。

###### 尝鲜 Cookie

将你的计算机配置为测试 Cookie 意味着配置你的 Web 浏览器，使其在接收 Cookie 时进行提示。你可以通过所选浏览器中的选项或首选项来设置在接收 Cookie 时进行提示。这样做将导致在接收 Cookie 时显示一个对话框。这对于一般浏览来说相当烦人，但在处理 Cookie 以确保 Cookie 使用正确的参数设置时非常有用。

###### 手动烘焙 Cookie

Cookie 作为标头的一部分进行设置。你可以不使用`CGI`模块设置 Cookie，就像你可以不使用`CGI`模块完成编写基于 Perl 的 CGI 应用程序的任何任务一样。要将 Cookie 发送到浏览器，你需要创建一个程序来输出必要的元素。这就像清单 1-5 中所示的代码一样简单。

**清单 1-5.** 一个简单的 Cookie 示例

```perl
#!/usr/bin/perl -T
use strict;

print "Content-type: text/html\n";
print "Set-Cookie: testcookie=testvalue;";
print "\n\n";
print "You've received a cookie<p>\n";
exit;
```

如果你在浏览器中启用了 Cookie 提示（如上一节所建议的），将浏览器指向服务器上的这段代码将导致出现一个类似于图 1-5 的对话框。你可以看到正在设置的 Cookie，其名称为`testcookie`，值为`testvalue`。由于 Cookie 中未包含过期日期参数，该 Cookie 将在会话结束时过期。

[图片]

**图 1-5.** Cookie 正在被设置

###### 使用 CGI.pm 烘焙 Cookie

如你所见，手动设置 Cookie 并不是最难的事情，然而`CGI`模块使其变得更加容易，尤其是在设置过期日期方面。Cookie 函数包含在`CGI`模块的`:standard`方法组中。

与手动向浏览器发送 Cookie 的方法一样，在使用`CGI`模块时，你需要输出必要的元素。清单 1-6 展示了如何使用`CGI`模块重新创建清单 1-5 中设置的简单 Cookie。

**清单 1-6.** 使用 CGI 模块的简单 Cookie 示例

```perl
#!/usr/bin/perl -T
use strict;
use CGI qw/:standard/;

my $cookie = cookie(-name=>'testcookie',-value=>'testvalue');
print header (-cookie=>$cookie);
print "You've received a cookie<p>\n";
exit;
```

注意，在清单 1-5 中，Cookie 的路径被设置为`/cgi-bin/`，即程序运行的目录。然而，在清单 1-6 中，路径被设置为`/`，即程序运行站点的根目录。由于没有显式设置路径，将使用模块的默认值，结果是将根目录设置为路径。与手动示例一样，你可以在启用了 Cookie 提示的浏览器中从服务器查看此代码，以在设置 Cookie 时查看其内容。

###### 消费 Cookie

你现在已经了解了如何手动以及使用`CGI`模块在浏览器中设置简单的 Cookie。了解一下如何实际将这些 Cookie 读回到程序中可能会很好。Cookie 作为请求标头的一部分发送，并且可以作为环境变量访问。正如你可能已经预料到的，`CGI`模块也包含一个用于检索 Cookie 的内置函数。你只需使用 Cookie 的名称作为参数调用`cookie()`函数即可。

清单 1-7 显示了检索名为`testcookie`（在清单 1-6 中创建）的 Cookie 的代码。

**清单 1-7.** 检索 Cookie

```perl
#!/usr/bin/perl -T
use strict;
use CGI qw/:standard/;

my $retrievedcookie = cookie('testcookie');

print header,
      start_html,
      p("You sent a cookie and its value was $retrievedcookie\n"),
      end_html;
exit;
```

但请注意，由于清单 1-6 中设置的 Cookie 没有设置过期日期，如果你关闭了浏览器，Cookie 将消失，这个示例将不起作用！

###### 设置 Cookie 过期

正如我刚刚指出的，因为清单 1-6 中创建的 Cookie 只包含名称和值参数，它会在浏览器会话关闭时过期。当你为 Cookie 设置过期日期时，该 Cookie 将在用户的计算机上一直可用，直到该过期日期，这意味着无论用户是否关闭浏览器，她访问你的应用程序时该 Cookie 都将可用，直到该日期。然而，过期日期的格式非常具体，如果格式不正确，可能导致 Cookie 在会话结束时过期，或者根本无法设置！

假设你想设置一个从现在起七天后过期的日期。在没有`CGI`模块帮助的情况下，你首先需要计算出当前日期，然后加上七天，然后将字符串格式化为 Cookie 过期日期参数的正确格式。代码可能类似于清单 1-8。

**清单 1-8.** 不使用 CGI 模块设置 Cookie 过期

```perl
#!/usr/bin/perl -T
use strict;

my @monthnames = qw/Jan Feb Mar Apr May Jun Jul Aug Sep Oct Nov Dec/;
my @weekdays = qw/Sunday Monday Tuesday Wednesday Thursday Friday Saturday/;
my $nextweek = time+604800;
my ($sec,$min,$hour,$mday,$mon,$year,$dayname,$dayofyear) = gmtime($nextweek);
$year += 1900;

print "Content-type: text/html\n";
print "Set-Cookie: testcookie=testcookievalue;";
printf ("expires=%s, %02d-%s-%d %02d:%02d:%02d GMT",$weekdays[$dayname],$mday, $monthnames[$mon],$year,$hour,$min,$sec);
print "\n\n";
print "You've received a cookie<p>\n";
exit;
```

> **注意** 当然还有其他有效的方法来执行此操作、设置日期和设置过期日期。但是，手动设置 cookie 过期不太常见。相反，你更有可能为此目的使用`CGI`模块。

另一方面，`CGI`模块使得设置过期日期相当容易。你无需担心格式或计算未来的日期，只需使用一个指示 Cookie 何时过期的参数调用 Cookie 方法的`expires()`函数即可。清单 1-9 显示了一个设置与清单 1-8 相同过期日期的示例。

**清单 1-9.** 使用 CGI 模块设置 Cookie 过期

```perl
#!/usr/bin/perl -T
use strict;
use CGI qw/:standard/;

my $cookie = cookie(-name=>'testcookie',value=>'testcookievalue',-expires=>'+7d');

print header (-cookie=>$cookie),
      start_html('CGI Cookie Test'),
      p("You've received a cookie\n"),
      end_html;
exit;
```

首先要注意的是，代码要简单得多。你无需设置月份名称、获取一周后的日期或正确格式化日期。还要注意，这段代码与清单 1-6 中的代码唯一的区别是添加了过期日期的代码：

```perl
my $cookie = cookie(-name=>'testcookie',value=>'testcookievalue',-expires=>'+7d' );
```

使用这种语法，你可以使 Cookie 在几乎任何给定的时间段后过期。Cookie 过期的时间段是：



#### 再次运行程序

再次运行程序会发现该值确实在递增：

```
netserver% ./insert2.pl 42
```

#### 与 Web 交互

到目前为止，本章仅讨论了 `DBI` 的基础知识，这是有充分理由的。理解 `DBI` 的工作原理能让您编写强大的 Web 应用程序。如何处理数据库中包含的数据完全取决于您。

##### 输出到 HTML

通过将 `DBI` 函数与您所学的 CGI 编程知识结合，您可以简单地将语句输出为纯 HTML。

将**清单 3-4** 中的示例改写为一个简单的网页，将得到如**清单 3-8** 所示的结果。

**清单 3-8.** 创建集成了 SQL 数据的网页

```
#!/usr/bin/perl
use DBI;
use strict;
my $password = "dbpassword";
my $dsn = "dbi:mysql:mysql:192.168.1.10";
my $dbh = DBI->connect($dsn,$username,$password) or die "Cannot connect to database: $DBI::errstr";
my $hosttolookup = "%";
my $sth = $dbh->prepare("SELECT host FROM mysql.user WHERE host LIKE ?");
$sth->execute($hosttolookup)
  or die "Cannot execute sth: $DBI::errstr";
my @mysqlhosts;
while (my $hostname = $sth->fetchrow_array()) {
    if ($hostname =~ /%/) {
        push (@mysqlhosts,$hostname);
    }
}
print header,
      start_html('MySQL Hosts Using Wildcards');
my $count = @mysqlhosts;
if ($count == 0) {
    print p("No Hosts Using Wildcards");
}
else {
    while (<@mysqlhosts>) {
        print p("Host Wildcard: $_");
    }
}
print end_html;
$dbh->disconnect();
```

本质上，这个程序与之前展示的程序大体相同。主要区别在于，这个程序不是输出到 `STDOUT`，而是输出 HTML。程序中“HTML 化”部分的核心代码如下：

```
print header,
      start_html('MySQL Hosts Using Wildcards');
my $count = @mysqlhosts;
if ($count == 0) {
    print p("No Hosts Using Wildcards");
else {
    while (<@mysqlhosts>) {
        print p("Host Wildcard: $_");
    }
}
print end_html;
```

在学习了前面关于 CGI 编程的章节后，这些代码对你来说应该不再陌生。如果没有主机使用通配符，程序将输出一条消息指示这一点。如果有主机使用通配符，则该列表将被发送到 HTML 中，如**图 3-1** 所示。

![](img/image_rsrc3DZ.jpg)

**图 3-1.** 脚本的输出表明找到了使用通配符的主机

##### 构建 HTML 表格

**清单 3-8** 的输出对于简单程序来说是不错的，但当您构建更复杂的 CGI 程序时，您可能会发现希望使用 HTML 表格来输出结果。您可以手动构建表格，也可以使用 CGI 的 `table()` 方法。**清单 3-9** 中的示例使用 `table()` 方法以表格格式打印 MySQL 服务器上的每个用户和主机。

**清单 3-9.** 创建 HTML 表格

```
#!/usr/bin/perl
use DBI;
use strict;
my $password = "dbpassword";
my $dsn = "dbi:mysql:mysql:192.168.1.10";
my $dbh = DBI->connect($dsn,$username,$password) or die "Cannot connect to database: $DBI::errstr";
my $sth = $dbh->prepare("SELECT host,user FROM mysql.user");
$sth->execute()
  or die "Cannot execute sth: $DBI::errstr";
print header,
      start_html('MySQL Hosts and Users'),
      table({-border=>1}),
      Tr({-align=>'CENTER',-valign=>'TOP'}, [
        th(['User','Host'])
      ]);
while (my ($hostname,$username) = $sth->fetchrow_array()) {
    if ($hostname eq "") {
        $hostname = "<b>undef</b>";
    }
    print Tr({-align=>'CENTER',-valign=>'TOP'}, [td(["$username","$hostname"])
    ]);
}
print end_html;
$dbh->disconnect();
```

运行此程序显示数据已被放入 HTML 表格中，如**图 3-2** 所示。

在**清单 3-9** 中，首先使用 `CGI.pm` 的 `table()` 方法创建表格：

```
print header,
      start_html('MySQL Hosts and Users'),
      table({-border=>1}),
      Tr({-align=>'CENTER',-valign=>'TOP'}, [
        th(['User','Host'])
      ]);
```

![](img/image_rsrc3E0.jpg)

**图 3-2.** SQL 查询的数据已放入 HTML 表格中。

接下来，迭代结果并动态创建表格：

```
while (my ($hostname,$username) = $sth->fetchrow_array()) {
    if ($hostname eq "") {
        $hostname = "<b>undef</b>";
    }
    print Tr({-align=>'CENTER',-valign=>'TOP'}, [td(["$username","$hostname"])
    ]);
}
```

为了使其在 HTML 表格格式中有意义，必须在 `while()` 循环内创建每一行。

您也可以将在 `while()` 循环中检索到的值放入哈希中，或者使用其他方法，包括 `fetchrow_hashref()` 等。有关其他方法的更多信息，请参阅 `DBI` 文档（在终端窗口中输入 `perldoc DBI`）。

#### 数据库交互故障排除

许多 Perl DBI 开发者都曾对数据库连接感到困惑。排除数据库连接故障与排除其他代码段故障并无不同。好吧，可能有点不同，因为排除数据库连接故障更容易！大多数服务器都有一个数据库的命令行界面 (CLI) 或其它方式，可以让您在不运行程序的情况下测试连接。以下是一些在 Perl 程序中处理数据库连接问题的故障排除技巧：

*   如果无法连接到数据库，您应该做的第一件事是检查来自数据库的错误报告量。确保启用了 `PrintError` 和 `RaiseError`，并尽可能多地使用 `or die()` 结构。
*   最有用的调试和故障排除技巧之一是频繁使用简单的 `print` 语句来帮助确定问题可能出在哪里。在 SQL 语句的上下文中，在语句即将在数据库上运行时将其原样打印出来非常有帮助。这样做可以帮助您发现参数未正确填充，或者可能帮助您发现其他错误。
*   在某些系统上，您可以为某些数据库服务器（如 MySQL）启用所有查询的日志记录。但是，这样做要小心，因为这可能导致大量日志记录，并且还可能记录潜在的敏感信息，具体取决于数据库中存储的内容。
*   具有 CLI 的数据库特别有用。使用与程序相同的用户连接到 CLI，并尝试执行相同的 SQL 语句以查看它是否有效。您会惊讶地发现，通过连接到 CLI 以交互方式模拟程序的行为可以解决多少问题。请参考您的数据库服务器文档，以确定连接到 CLI 的语法。

#### 数据访问的安全考虑

从 Perl 程序（尤其是 Web 上的程序）访问数据库会带来一系列安全风险和挑战。您肯定不希望允许未经授权访问数据库及其包含的数据。本节将探讨一些相关风险，并给出降低这些风险的建议。

##### 存储的凭据

从程序连接数据库最明显的风险之一是凭据（用户名和密码）存储在程序本身或程序可以读取这些值的文件中。不幸的是，没有真正有效的方法来减轻这种风险。如果您在共享服务器（例如某些 Web 托管提供商的服务器）上运行程序，则需要确保其他用户无法读取程序的代码以查看密码。这通常说起来容易做起来难。然而，许多 Web 托管提供商现在让用户在各自的 `chroot` 化 shell 中运行，这意味着其他用户读取您的文件的风险大大降低。（有关 `chroot` 的更多信息，请参阅 `http://www.braingia.org/projects/`。）

##### 不必要的权限

总有人可能获取您程序中存储的凭据。因此，存储在文件中的用户凭证只允许执行该程序任务所需的最小权限是很重要的。例如，如果您有一个程序对目录执行 `SELECT` 语句，另一个程序更新购物车数据库，那么最好为这些程序使用两个独立的用户，每个用户具有独立的权限，而不是拥有一个拥有所有权限的“超级用户”。

> **提示** 仅授予执行手头任务所必需的、在必要的数据库（甚至表）上、从必要的主机上执行的精确权限。

在进行过多次安全审计后，我数不清有多少次看到开发者为其用户授予完全权限（例如，在 MySQL 中使用 `grant option`）。这样做，他们实际上制造了一个甚至有能力添加其他用户的超级用户！我想不出比攻击者获取该用户名和密码后不仅能控制数据库，还能为自己添加隐藏用户以便日后再次入侵更糟糕的情况了！再次强调，保持最小权限并尽可能分离权限非常重要。

##### 未经净化的语句和输入

另一个常见错误是在数据库上执行未经适当净化的语句。`DBI` 包含了 `quote()` 方法，使净化变得容易。每当您要在 SQL 语句中使用变量时，请使用 `quote()` 方法。通过数据库将数据发布到 Web 会放大未经净化输入的问题。当输入可能导致数据库交互时，不正确地检查（或根本不检查）来自 Web 表单或其他地方的输入只会自找麻烦。务必如**第 1 章**所述对数据进行 `untaint`，并务必使用 `quote()` 方法来清理输入并防止用户在数据库上执行超出其权限的操作。

### 总结

本章研究了通过 Perl 进行数据库访问。本章大部分内容专门介绍了 `DBI`，它提供了 Perl 中访问数据库的接口。`DBI` 使用数据库相关代码（即 `DBD`）来连接到各种数据库服务器实现。本章的许多材料并非特定于 Web 编程本身，而是涵盖了如何使用数据库。本章包含了连接数据库、运行查询和检索查询结果的示例。您还看到了一些如何使用 `DBI` 从 SQL 检索的数据创建 HTML 页面的示例。最后一部分讨论了数据访问的安全考虑。确保您使用的任何数据——无论是在 `SELECT` 语句还是任何其他 SQL 语句中——都经过净化，这非常重要。在下一章中，您将学习通过 Perl 程序进行系统交互，特别关注来自 Web 程序的交互。这将包括讨论如何通过 CGI 程序处理文件。

---

## 第 4 章

## 系统交互

对于 Perl 脚本来说，与系统交互意味着很多事情。当然，仅通过执行这个简单行为，Perl 脚本就已经在多个层面上与系统交互了。大多数 Perl 程序员并不关心底层交互的具体方式。Perl 程序员感兴趣的系统交互是那些涉及文件和系统进程的交互。这些类型的系统交互是本章的焦点。

#### Perl 脚本与操作系统

当 Perl 脚本与系统交互时，它通常以执行脚本的用户的权利和权限进行。如果用户是 `root`，那么脚本通常以 `root` 的权限执行。如果脚本以普通用户身份运行，则具有该用户的权限。然而，Perl 脚本可以通过使用诸如 `suidperl` 和 Apache 的 `suEXEC` 功能等机制，在程序内更改其 `userid`（uid），无论是真实的还是有效的。

当 CGI 程序与系统交互时，它通常以 Web 服务器的权限进行。在现代 Linux 系统上，Apache 以非特权用户身份运行，例如 `httpd`、`www-data` 等，而不是 `root` 用户。这意味着作为 Web 应用程序一部分执行的任何 CGI 脚本都将以此非特权用户身份运行，因此它可能无法写入系统上的文件、杀死进程等。

Apache 的 `suEXEC` 功能是一个选项，用于使 CGI 脚本能够以 `httpd` Web 服务器用户以外的用户身份运行。使用 `suEXEC`，CGI 脚本可能由普通用户账户拥有并因此以其身份运行，从而能够读取和写入该用户的目录和文件。

Apache 的 `suEXEC` 机制让管理员和大多数 Web 开发者都感到满意（如果可能的话）。管理员满意是因为 CGI 脚本不是以系统账户（例如 `httpd`）运行的。Web 开发者满意是因为他们可以读取和写入自己的一组文件，而不必担心计算机上的其他开发者覆盖他们的文件。

#### 使用文件句柄

在 Perl 中，文件输入和输出 (I/O) 是通过使用文件句柄来完成的。默认情况下提供了三个文件句柄：`STDIN`、`STDOUT` 和 `STDERR`（分别是标准输入、标准输出和标准错误）。

> **注意** 拥有这三个默认文件句柄意味着您可以使用 shell 重定向字符，例如大于号和小于号（`>` 和 `<`）来接收 Perl 程序的输出并向其发送输入。在大多数情况下，对于 CGI 脚本，不会使用这些重定向功能。

在使用 Perl 编写的 CGI 程序（或任何 Perl 程序）时，除了 `STDIN`、`STDOUT`、`STDERR` 之外，您还可以打开或创建额外的文件句柄。这些文件句柄是文件系统和 Perl 程序之间的逻辑连接。您可以打开文件句柄进行读取、写入（创建并写入）或追加。本节将介绍在 Perl 程序中使用文件句柄处理文件的基础知识。

##### 打开文件句柄

打开文件句柄的调用包含三个主要元素：文件句柄的名称、打开模式以及要打开的文件名。用一个及时的示例最能说明问题：

```
open MYFILE, '<', 'thefilename';
```

这个示例调用打开了一个名为 `MYFILE` 的文件句柄。此名称 `MYFILE` 将在程序内部用于引用该文件句柄。名称 `MYFILE` 位于其自身的命名空间中。文件系统中存在的文件名为 `thefilename`，此文件将被打开的模式是读取。

您也可以使用单个大于号 (`>`) 打开文件进行写入，语法略有不同：

```
open (MYFILE, ">thefilename");
```

过去几年编写的大多数 Perl 程序都将使用此格式用于 `open()` 语句。前面的示例使用了一种较新的语法来打开文件句柄。如果系统中已存在 `thefilename` 文件，它将被覆盖，因为使用了单个大于号。

> **警告** 写入文件时必须格外小心。仅使用单个大于号（覆盖）而不是两个（追加），很可能覆盖重要的系统文件（例如 `/etc/passwd`）。

使用双重大于号 (`>>`) 表示文件将以追加模式打开。沿用前面的示例，使用名为 `MYFILE` 的文件句柄以追加模式打开一个名为 `thefilename` 的文件如下所示：

```
open (MYFILE, ">>myfilename");
```

所有这些示例都假设文件 `myfilename` 与 Perl 脚本位于同一目录中。大多数情况下，文件位于不同的目录中。在这种情况下，您需要告诉 Perl 程序在哪里找到该文件，无论是使用相对于程序自身目录的位置还是绝对路径名。最好使用绝对路径来完全限定位置。这样做可以确保程序始终能够找到该文件（假设它实际存在）。打开 `/tmp` 目录下的文件进行读取如下所示：

```
open (FILE, "/tmp/thefile");
```

文件打开操作成功时返回 `true`，失败时返回 `false`，但 Perl 程序会静默继续，甚至允许您使用尚未成功创建的文件句柄。这可能会对 Perl 程序造成严重破坏，除非检查文件打开操作的状态是否有错误。作为程序员，检查结果是您的职责，这就是 `die()` 函数发挥作用的地方。

##### 使用 `die()` 捕获错误

文件打开操作可能因多种原因失败，包括文件或其路径的某个组件不存在，或者用户没有足够的权限。如果您在 Perl 程序中要打开的文件不存在，会发生什么？对于创建和追加文件操作，如果文件不存在，则会自动创建。请记住，对于创建操作（单个大于号），即使文件已存在，它也会被创建或重新创建。如果要打开的文件的路径不存在，Perl 会静默继续，就像文件已成功创建一样。同样适用于以读取模式打开的文件：无论文件或路径是否实际存在，Perl 都会继续执行。因此，在处理文件和目录时捕获错误非常重要。

使用 `die()` 函数，您可以在打开文件时遇到错误时有效地停止程序的执行。`die()` 函数在被调用时会打印到 `STDERR`。由于 `open()` 函数成功时返回 `true`，失败时返回 `false`，因此您可以在 `open()` 函数返回 `false` 时（即文件打开操作失败时）使用 `die()` 函数。

使用 `die()` 函数最简单的方法是在打开文件时使用逻辑 `OR`，如下例所示：

```
open (MYFILE, ">thefilename") or die "Cannot open file 'thefilename': $!";
```

逻辑 `OR` 也可以写成 `||`。

##### 从文件句柄读取

要从文件句柄读取，基本上就是逐行读取，这与从 `STDIN` 读取的方式非常相似。考虑以下示例：

```
open (FILE, "/tmp/file") or die("Cannot open file: $!");
while (<FILE>) {
    chomp;
    print "The line just read was: $_\n";
}
```

此示例使用了 `chomp()` 函数，它接受一个标量参数，并从末尾删除换行符（假设确实存在换行符）。在此示例的上下文中，`chomp()` 作用于 `$_` 内置变量，该变量保存刚从句柄读取的行内容。从文件读取时，经常使用 `chomp()` 函数来删除换行符。`chop()` 函数也可用，但它在此上下文中不那么有用，因为它会删除行中的最后一个字符，无论该字符是换行符还是其他字符。

##### 写入文件句柄

要写入文件句柄，请将文件句柄放在 `print` 函数调用之后，如下所示：

```
open (NEWFILE, ">/tmp/thenewfile");
print NEWFILE "Printing to the new file like this.\n";
```

##### 关闭文件句柄

到目前为止，所有示例都没有展示如何关闭文件句柄。这是因为 Perl 在程序退出或文件被重新打开时会自动关闭文件句柄。但是，我总是会显式关闭所有打开的文件句柄。我这样做只是为了编码的彻底性。我建议您也这样做。这是一个简单的方法：

```
close (FILEHANDLE);
```

这是一个更好的例子：

```
open (NEWFILE, ">/tmp/thenewfile") or die (Cannot open file: $!");
print NEWFILE "Printing to the new file like this.\n";
close (NEWFILE);
```

#### 使用文件测试

我将要触及的最后一个基本文件使用领域是文件测试，在 `perlfunc` 文档（您可以从中找到更多信息）中被称为“-X”测试。这些函数测试给定的参数（文件名或文件句柄）是否存在某种属性。这听起来可能没什么大不了的，但实际非常有用。使用 `-X` 文件测试，您可以快速确定文件是否存在，它是目录还是符号链接，是文本文件还是二进制文件，它的年龄，以及其他在给定的 Perl 程序中可能发现的有用信息片段。

**表 4-1** 是 `-X` 文件测试的部分列表。

**表 4-1.** 一些 `-X` 文件测试

| 测试 | 描述 |
| :--- | :--- |
| `-e` | 文件或目录存在。 |
| `-z` | 文件为空（大小为零）。 |
| `-s` | 文件非空；函数返回大小（字节）。 |
| `-f` | 参数是一个普通文件。 |
| `-d` | 参数是一个目录。 |
| `-l` | 参数是一个符号链接。 |
| `-p` | 参数是一个命名管道。 |
| `-S` | 参数是一个套接字。 |
| `-b` | 文件是一个块特殊文件。 |
| `-c` | 文件是一个字符特殊文件。 |
| `-t` | 文件句柄是一个打开的 tty (`isatty()`)。 |
| `-r` | 参数可被有效的 `uid/gid` 读取。 |
| `-w` | 参数可被有效的 `uid/gid` 写入。 |
| `-x` | 参数可被有效的 `uid/gid` 执行。 |
| `-o` | 参数由有效的 `uid` 拥有。 |
| `-R` | 参数可被真正的 `uid/gid` 读取。 |
| `-W` | 文件可被真正的 `uid/gid` 写入。 |
| `-X` | 文件可被真正的 `uid/gid` 执行。 |
| `-O` | 文件由真正的 `uid` 拥有。 |
| `-T` | 文件是一个 ASCII 文本文件。 |
| `-B` | 文件是一个二进制文件。 |
| `-u` | 参数设置了 setuid 位。 |
| `-g` | 参数设置了 setgid 位。 |
| `-k` | 参数设置了 sticky 位。 |
| `-M` | 从参数修改时间到 Perl 程序启动时间的天数。 |
| `-A` | 从参数访问时间到 Perl 程序启动时间的天数。 |
| `-C` | 从参数状态改变时间到 Perl 程序启动时间的天数。 |

#### 题外话：目录列表

我知道我说过已经完成了 Perl 中基本文件系统用法的介绍，但在结束本节之前，我想提一下您可能在 Perl 程序中遇到的常见任务：获取目录列表或目录中的文件列表。使用 `readdir`，您可以通过目录句柄获取给定目录中的文件列表。目录句柄与文件句柄非常相似，在 Perl 程序中创建它们的方式也类似。您使用 `opendir()` 函数创建目录句柄：

```
opendir (TMP, "/tmp") or die "Cannot open /tmp";
```

然后，您可以以类似于读取文件的方式从目录句柄中读取：

```
while ($file = readdir(TMP)) {
    print "The file $file is in /tmp\n";
}
closedir(TMP);
```

您还可以使用 `closedir()` 函数关闭目录句柄，如本例所示。

#### 使用 `CGI.pm` 上传文件

到目前为止，本章已经为在 Perl 程序（包括 CGI 和非 CGI）中处理文件打下了一些基础。现在，我们来专门看看如何从 CGI 程序中进行文件系统交互。

通过 Web 浏览器上传文件是一个多方面的任务，许多 Web 开发者都会面对。开发者不仅要对上传的基本框架进行编码，还必须注意安全和其他问题。如果这些文件包含恶意代码，用户随后可以执行这些代码，那么用户很可能能够危及整个 Web 服务器的安全。如果没有对文件设置大小限制，用户可能会上传一个足以填满 Web 服务器磁盘的大文件。

就像 Perl 中几乎所有事情一样，有多种方法可以通过 CGI 程序上传文件。完全有可能构建您自己的文件上传处理程序。但是，CGI 模块包含了协助文件上传的函数。在这里，我将描述如何使用 CGI 模块函数。

> **注意** `Apache::Request` 模块与 `mod_perl` 一起使用，提供了另一种处理上传文件的方法。与 CGI 模块函数相比，它提供了对文件上传过程更强的控制。例如，`Apache::Request` 模块可以帮助限制文件的最大大小，从而使允许上传的整个过程更加安全。**第 11 章** 提供了关于 `Apache::Request` 模块的更多信息。

##### 创建文件上传字段

`CGI.pm` 包含一个函数，用于在 Web 表单中创建文件上传字段，类似于**图 4-1** 所示的字段。然后必须在程序内处理创建的上传字段。

![](img/image_rsrc3E1.jpg)

**图 4-1.** 带有文件上传字段的表单

为了使用名为 `upload()` 的文件上传字段函数，您必须使用特殊的 multipart 编码方案，该方案通过调用 `start_multipart_form()` 来访问，而不是您习惯使用的普通 `start_form()` 函数。及时的代码片段总是有帮助的。以下是 `upload()` 函数的实际应用示例：

```
start_multipart_form();
$handle = $q->upload(-name=>'filename',
                     -default=>'the_initial_text',
                     -size=>75,
                     -maxlength=>150);
```

`upload()` 函数接受四个参数：

*   **`-name`**: 这是字段本身的名称。它将是您在代码中访问该字段时使用的名称。它在网页和您的程序之外没有意义。换句话说，除非用户查看网页的 HTML 源代码，否则他们永远不会看到此名称。`-name` 参数会在您的 Perl 程序中创建一个文件句柄，这意味着您可以像处理 Perl 中任何其他文件句柄一样处理该文件。现在您知道为什么上一节中关于文件句柄的所有材料如此重要了。
*   **`-default`**: 此参数指定要显示在字段中的默认文本。并非所有浏览器都支持此文本，因此您应谨慎使用它，或使用不同浏览器的不同版本进行广泛测试（无论如何您都应该这样做）。
*   **`-size`**: 此参数表示字段在网页上显示的物理大小。请注意，此大小与要上传的文件大小没有关系；它类似于普通表单字段的 `size` 参数。与 `-default` 参数一样，`-size` 参数是可选的。
*   **`-maxlength`**: 此参数指定该字段在网页上接受的最大字符长度。与 `-size` 一样，`-maxlength` 与要上传的实际文件大小无关。并且像 `-size` 参数一样，在调用 `upload()` 时 `-maxlength` 参数是可选的。

因此，在这四个参数中，只有第一个 `-name` 是必需的。其余三个参数不是必需的。事实上，许多浏览器会忽略 `-default` 选项。由于四个参数中有三个是可选的，之前显示的代码示例可以更简洁地编写如下：

```
$handle = $q->upload('filename');
```

如所述，`upload()` 函数会创建一个文件句柄，您需要在代码中处理它。由于它是一个文件句柄，您可以对上传的文件执行一些操作。最常见的是，该文件句柄将用于简单地打印（或输出）到文件系统上的一个文件。扩展刚刚给出的代码示例以及您已经学过的写入文件的知识，下面是一个获取文件句柄并写入标准输出的示例：

```
$handle = $q->upload('filename');
while (<$handle>) {
    print;
}
```

##### 访问上传文件头信息

CGI 模块还包含一个名为 `uploadInfo()` 的函数，它允许您访问可能（也可能不）由 Web 浏览器与上传的文件一起发送的头信息。浏览器发送的头信息实际上是以哈希或关联数组的引用形式发送的。使用 `uploadInfo()` 函数以及像 `Content-Type` 这样的头部信息，可以确定正在上传的文档类型，以便只允许上传特定类型。但是要预先警告，浏览器可能会撒谎。永远不要依赖用户输入或来自用户浏览器的任何数据。正如我在前几章中强调的，任何输入在未经验证之前都不应在程序中使用。

例如，可以将 CGI 程序集成到**图 4-1** 所示的表单中，以便打印正在上传的文件的 `Content-Type`。**清单 4-1** 包含一个用于完成此任务的基本 CGI 脚本。

**清单 4-1.** 打印上传文件的 `Content-Type`

```
#!/usr/bin/perl
use strict;
use CGI qw/:standard/;
my $q = new CGI;
my $filename = $q->param('uploaded_file');
my $contenttype = $q->uploadInfo($filename)->{'Content-Type'};
print header;
print start_html;
print "Type is $contenttype<P>";
print end_html;
```

`Content-Type` 被放入变量 `$contenttype` 中，然后作为示例打印到 HTML 页面的输出流中。**图 4-2** 显示了选择上传 HTML 文件的示例，**图 4-3** 显示了从**清单 4-1** 产生的输出。在实践中，您可能会检查内容类型以确保它是程序期望作为输入的可接受文件类型之一。考虑**清单 4-2** 中的示例。

![](img/image_rsrc3E2.jpg)

**图 4-2.** 上传一个 HTML 文件

![](img/image_rsrc3E3.jpg)

**图 4-3.** 显示 `Content-Type` 的输出

**清单 4-2.** 检查可接受的文件类型

```
#!/usr/bin/perl
use strict;
use CGI qw/:standard/;
my $q = new CGI;
my $filename = $q->param('uploaded_file');
my $contenttype = $q->uploadInfo($filename)->{'Content-Type'};
print header;
print start_html;
if ($contenttype !~ /^text\/html$/) {
    print "Only HTML is allowed<P>";
    print end_html;
    exit;
}
else {
    print "Type is $contenttype<P>";
}
print end_html;
```

当 `Content-Type` 不是 `text/html` 的文件上传到此 CGI 脚本时，其输出指示只允许 HTML 类型，如**图 4-4** 和 **4-5** 所示，其中上传的是一个可执行文件。**图 4-4** 显示了选择上传可执行文件的示例，**图 4-5** 显示了从**清单 4-2** 产生的输出。

![](img/image_rsrc3E4.jpg)

**图 4-4.** 上传一个可执行文件

**图 4-5.** 当上传 `Content-Type` 不是 `text/html` 的文件时产生的输出

##### 保护临时文件

每当文件从 Web 客户端上传到服务器时，该文件的内容都会被存储在服务器上的一个临时位置。这会产生许多问题，其中之一是当文件存储在那个临时位置时，可能会暴露给服务器本地的其他用户。为了减少（但不能完全消除）这种风险，您可以在调用 CGI 命名空间时——换句话说，在通常出现在程序开头的 `use CGI` 行中使用 `private_tempfiles` 编译指示。以前您可能有类似这样的代码：

```
use CGI qw/:standard/;
```

现在您有了这个：

```
use CGI qw/:standard -private_tempfiles/;
```

#### 使用系统进程

“使用系统进程”这个短语特指从您的 Perl 程序中生成外部程序——例如 `cat`、`ls` 等——以便获取信息并与操作系统本身进行交互。当处理进程或 Perl 程序外部的任何事物时，都存在将未知且可能不安全的元素引入程序的固有危险。有关 Perl 编程这一方面的更多信息，请参考本章后面的“系统交互的安全考虑”部分。

由于本书假设您对 Perl 至少有一些熟悉，因此可以合理地假设您有一些从 Perl 程序生成外部进程的经验。本节不会重述关于此类任务的所有信息。相反，本节将提供一些复习材料，以确保我们都在谈论相同的语言。

##### 从 Perl 程序执行系统进程

当 Perl 运行一个系统进程时，它会继承其父进程的特性。回想一下前面关于文件句柄的章节，Perl 程序继承了三个标准的文件句柄：`STDIN`、`STDOUT` 和 `STDERR`。Perl 程序还继承了其他东西，比如父进程的 `uid`、`umask`、当前目录以及其他类似的环境变量。Perl 提供了 `%ENV` 哈希作为访问和更改 Perl 程序继承的环境变量的手段。您可以像遍历任何其他哈希一样遍历此哈希来查看环境变量。

```
foreach $key (keys %ENV) {
    print "Environment key $key is $ENV{$key}\n";
}
```

`fork()` 和 `exec()` 方法是 Perl 中可用于处理系统命令的最灵活的方法。不幸的是，它们也是最复杂且可以说使用最少的，尤其是在 CGI 编程方面。我不打算用对 `fork()` 和 `exec()` 的讨论来填充这些页面，而是建议您参考 `perlfunc` 文档页面，以获取关于 `fork()`、`exec()`、`kill()`、`wait()` 和 `waitpid()` 的更多信息。在这里，我们将研究使用 `system()` 函数、运行引号以及将系统进程作为文件句柄来使用。

###### `system` 函数

`system()` 函数是从 Perl 程序中启动新进程的常见方式。当您使用 `system()` 函数时，会创建一个新进程或将其交给 `/bin/sh`，并且 Perl 程序会等待直到进程运行完毕。`system()` 函数的退出状态会传回给 Perl 程序。重要的是要注意，这个退出状态不是 `system()` 函数实际运行的命令的退出状态，而是运行该命令的 shell 的退出状态。这是一个重要的区别，因为它意味着您不能依赖 `system()` 函数的退出状态来判断该函数运行的实际命令是否成功完成。以下是 `system()` 函数的实际应用示例：

```
system("uptime");
```

###### 运行引号

从 Perl 程序执行系统进程的下一个方法有几个名称——反引号、backticks 或运行引号。我将使用名称运行引号，没有别的原因，只是这是我听到最常用的名称。运行引号与 `system()` 函数不同，因为它们会返回命令的输出。如果您想捕获命令的输出，使用运行引号提供了一种简单的方法来完成此任务，如下例所示：

```
$uptime = `uptime`;
```

执行后，变量 `$uptime` 将包含 `uptime` 命令的输出：

```
21:20:07 up 202 days,
```



`No default`




