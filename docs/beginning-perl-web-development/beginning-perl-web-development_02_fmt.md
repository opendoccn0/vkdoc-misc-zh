# 排版后的文档

## 无默认值
无默认值

## GET HEAD

若要设置一个或多个属性，可以在调用 `UserAgent` 的 `new()` 方法时，将它们作为键值对传入。示例如下：

```perl
use LWP;
my $browser = LWP::UserAgent->new(agent=>'Mozilla');
print "the browser agent is ", $browser->agent(), "\n";
```

这些属性也可以在浏览器对象创建后进行修改，如下所示：

```perl
use LWP;
my $browser = LWP::UserAgent->new();
$browser->agent("Mozilla");
print "the browser agent is ", $browser->agent(), "\n";
```

**注意：** 有些（设计拙劣）的网站会利用用户代理值来阻止特定浏览器的用户访问。如你所见，用户可以轻易更改用户代理。请遵守像 W3C 这类组织制定的网络标准，这样你设计网站时就无需使用此类拙劣技巧。

在接下来的 LWP 使用示例中，你将看到用户代理对象的众多属性是如何发挥作用的。

## 使用 LWP

现在你已经了解了一些 LWP 组件，本节将介绍 LWP 的一些常见用途，包括：抓取网页、提交 Web 表单、处理 Cookie、处理有密码保护的网站、镜像网站以及处理代理。

### 抓取网页

LWP 使得屏幕抓取过程变得非常简单。屏幕抓取指的是通过程序化方式，而非标准 Web 浏览器，捕获 HTTP 请求中返回的文档。屏幕抓取的一个常见目标是在文档中查找特定文本，并在找到时执行某些操作。清单 5-4 展示了一个实现此功能的示例（`Get.pl`）。

**清单 5-4.** 使用 `get()` 抓取网页

```perl
#!/usr/bin/perl -w
use LWP::Simple;
use strict;
my $webpage = get("http://www.braingia.org/");
if (($webpage) && (grep {/Steve/} $webpage)) {
    print "I found the text\n";
}
```

此示例使用了 `LWP::Simple` 模块中的 `get()` 函数，如前所述，它能让你使用 GET 方法快速轻松地获取网页。程序将对 `http://www.braingia.org/` 网页执行 GET 请求，然后在该页面返回的内容（包括任何 HTML、脚本或其他材料）中搜索特定文本。如果找到该文本，程序将向 STDOUT 打印一条简单消息，内容如下：

`I found the text`

如何处理 `get()` 函数返回的文本，完全取决于你想要用它做什么。

### 设置额外参数

`get()` 函数适用于简单的 GET 方法请求。然而，有些网站要求你设置额外的参数，例如认证、用户代理和其他值。当需要设置这些额外参数时，应使用 `LWP::UserAgent` 类。请参考清单 5-5（`Getua.pl`）中的示例，该示例对 URL 执行 GET 请求，并同时设置了代理参数。

**清单 5-5.** 设置用户代理并抓取网页

```perl
#!/usr/bin/perl -w
use LWP;
use strict;
my $browser = LWP::UserAgent->new(agent => 'Perly v1');
my $result = $browser->get("http://www.braingia.org/ewfojwefoj");
die "An error occurred: ", $result->status_line( ) unless $result->is_success;
#Do something more meaningful with the content than this!
print $result->content;
```

你可能已经认出，这就是本章开头展示的示例。程序会向 Web 服务器报告自己的身份为"Perly v1"。你可以用此方法来模拟任何 Web 浏览器，或者像示例中那样自定义一个。该程序的输出是原始的 HTML 和 JavaScript，如前所示。

**注意：** 欲了解更多关于用户代理字符串的信息，请参见位于 `http://www.mozilla.org/build/revised-user-agent-strings.html` 的文档，标题恰如其分地命名为"用户代理字符串"。

### 设置超时

有时，Web 服务器响应缓慢，或出现其他网络问题导致浏览器超时。你可以将浏览器的超时时间设置为适合你应用程序的值。回想一下，默认值是 180 秒。你可以在创建浏览器对象时设置超时，也可以在其生命周期内的任何时候设置。假设你有一个名为 `$browser` 的浏览器对象。在此示例中，你将超时时间设置为 30 秒，而非默认的 180 秒：

```perl
$browser->timeout(30);
```

### 控制浏览器重定向

通过 `LWP::UserAgent` 类创建的浏览器对象接受 GET 和 HEAD 方法的 HTTP 重定向。你可以更改此行为，以接受其他 HTTP 方法组合的重定向，或完全禁止重定向。`requests_redirectable` 属性接受一个包含可被重定向的 HTTP 方法列表：

```perl
$browser->requests_redirectable([\@methods]);
```

此列表是包含性的，因此，如果你仅用一个方法作为参数调用该函数，将覆盖已有内容。若要接受 POST 方法（将在本章稍后的"提交 Web 表单"一节中讨论）的重定向，可以通过调用 `requests_redirectable` 将其添加到列表中：

```perl
push @{$browser->requests_redirectable}, 'POST';
```

请注意，`requests_redirectable` 属性已经包含两个值：GET 和 HEAD。因此，如果你想向该列表添加一个方法，必须使用 `push` 之类的方法（如本例所示）。如果你不将新值压入栈中，将会替换掉已有的值。这可能会导致极大的混乱。

基于这个注意事项，有时查看特定方法是否确实会为给定的浏览器对象接受重定向会很有帮助。调用 `redirect_ok()` 方法如果为真，则表示给定的方法允许重定向。请考虑以下示例：

```perl
if ($browser->redirect_ok(GET)) {
    print "The browser object would accept a redirect for GET\n";
}
```

### 发送额外的头部信息

在某些情况下，你可能需要在请求 URL 时指定额外的头部行。在这些情况下，你可以将它们作为键值对随请求一起发送。例如，使用 `get()` 函数的 GET 方法通常如下所示：

```perl
$browser->get($url);
```

要包含额外的头部信息，请将它们放在 URL 之后，如下例所示：

```perl
$browser->get($url, Header => Value , Header => Value . . .)
```

此功能的一个用途可能是向服务器发送可接受的字符集：

```perl
$browser->get($url, 'Accept-Charset' => 'iso-9859-1');
```

### 克隆浏览器

如果你的程序中已经设置好了一个符合你要求的浏览器对象，你可以克隆该浏览器对象。假设你已经创建了一个浏览器对象 `$browser`。以下代码将创建该浏览器对象的副本：

```perl
$browser2 = $browser->clone();
```

### 提交 Web 表单

有两种 HTTP 方法用于将表单变量传递给 Web 上的脚本：GET 和 POST。使用 GET 时，参数作为 URL 本身的一部分，以 name=value 的形式传递。使用 LWP 进行这种类型的提交相当简单，可以通过本章前面已展示过的各种 GET 方法来实现。然而，尽管 GET 是最常用的方法，POST 方法也经常使用，尤其是在处理 Web 表单或 Web 服务时。

使用 GET 时，传递给 CGI 应用程序的任何参数都通过 URL 传递。这可能会带来三个主要问题：

-   某些浏览器和服务器限制了 URL 的长度，从而使得复杂的参数传递更加困难。
-   URL 中的所有字符必须经过编码，才能确保 URL 的安全性。
-   无论是否使用 SSL（HTTPS），在 URL 上传递的参数对任何监听者都是可见的。

相比之下，使用 POST 时，所有参数都作为消息体的一部分传递。仅此一点就有效地消除了 GET 的三个问题。通过 POST 传递的参数不受长度限制，也不需要编码。而且，由于参数是在消息体内传递的，因此通过 SSL 传输时它们确实会被加密。

使用 LWP 的 `post()` 方法时，name=value 对作为数组传递——实际上，如你即将看到的，是作为数组引用传递。

处理表单时，页面的 `<form></form>` 标签内会包含许多表单元素。例如，假设位于 `http://www.example.com/form.cgi` 的一个 Web 表单包含用于填写用户姓名、电子邮件地址和邮政编码等信息的文本框。对于一个已填写的表单，name=value 参数可能如下所示：

```
name=Steve Suehring
email=suehring@braingia.com
zip=54481
```

你可以通过 LWP 将这些参数放在 POST 请求中发送，方法是将其作为参数放在浏览器对象的 `post()` 方法调用中，如下所示：

```perl
$result = $browser->post('http://www.example.com/form.cgi',
    [
        'name' => 'Steve',
        'email' => 'suehring@braingia.com',
        'zip' => '54481'
    ]);
```

要分析一个 Web 表单，首要任务是确定目标 URL。这在表单中已经定义。然后，就需要确定需要哪些参数（如果有的话）及其对应的值。当然，由于这是 Perl，通常会用变量来替换参数值。因此，与其硬编码邮政编码，不如设置一个标量变量 `$zip`，该变量会随 Web 表单而变化。自然，如何处理 POST 提交的数据完全取决于你和表单本身。

### 处理 Cookie

如第 1 章所述，网站使用 Cookie 来跟踪有关访问浏览器或用户代理的状态和其他信息。如何处理网站设置并期望的 Cookie 取决于你。LWP 的 `cookie_jar` 属性用于处理设置和读取浏览器 Cookie 的网站。使用 `cookie_jar` 属性，你可以将 Cookie 存储在内存中或写入文件。

当我监控一个游戏机销售网站时（如本章前面所述），我使用了现有的 Cookie 存储。由于该网站需要使用 Cookie 进行身份验证，我能够使用 Firefox 的 Cookie 文件，在脚本内成功认证到该网站。

`cookie_jar` 属性可以仅基于内存读取 Cookie，也可以使用文件中的 Cookie。如果 Cookie 基于内存，它们只存在于程序中创建的用户代理对象的生命周期内。如果 Cookie 基于文件，它们就变成持久的，可以在多个用户代理和程序的多次执行之间保存和读取。

你可以通过调用 `HTTP::Cookies` 对象在内存中创建一个临时的 Cookie 存储。例如，假设有一个名为 `$browser` 的浏览器对象。创建基于内存的 Cookie 存储如下所示：

```perl
$browser->cookie_jar(HTTP::Cookies->new);
```

另一方面，使用文件则如下所示：

```perl
use LWP;
my $browser = LWP::UserAgent->new( );
my $cookie_jar = HTTP::Cookies->new(
    'file' => '/home/suehring/cookies.txt'
);
$browser->cookie_jar($cookie_jar);
```

### 处理有密码保护的网站

有些网站需要通过用户名和密码进行身份验证才能登录并使用其资源。这种身份验证由 401 Authorization Required（需要授权）HTTP 响应提供或指示。通常，会弹出一个要求输入身份验证信息的对话框，而不是一个用户名和密码的 Web 页面。

LWP 包含用于处理使用基本身份验证的网站的属性。通过使用 `credentials()` 方法，你可以以编程方式将这些属性添加到给定的浏览器对象。`credentials()` 方法如下所示：

```perl
$browser->credentials('server:port','realm','username'=>'password');
```

例如，网站 `www.example.com` 有一个订阅者区域，你必须为其提供凭证。该网站使用 `Subscribers` 作为域。

```perl
$browser->credentials('www.example.com:80',
    'Subscribers',
    'suehring' => 'badpassword');
```

现在，当使用 `$browser` 对象访问 `www.example.com` 域内需要凭证的 URL 时，示例中指定的凭证将被发送。

这些凭证在浏览器对象生命周期结束时失效。你可以根据受保护资源的服务器名称和域，在浏览器对象中存储任意数量的凭证。

### 镜像网站

在本章前面，我提到了 `LWP::Simple` 的 `mirror()` 函数，以及 `lwp-mirror` 程序。这两者都适用于镜像整个网站。浏览器对象也有一个 `mirror()` 方法，允许镜像网站，同时利用对象接口的额外功能。

`lwp-mirror` 程序能够以合理且易于理解的方式出色地完成网站镜像任务。对于几乎所有的镜像操作，我推荐使用 `lwp-mirror` 程序。`lwp-mirror` 从你的 shell 调用，接受一个 URL 和一个输出文件作为参数：

```bash
lwp-mirror <url> <output_file>
```

示例如下：

```bash
lwp-mirror http://www.braingia.org/ local_braingia_index.html
```

浏览器对象的 `mirror()` 方法也有两个要求：URL 和输出文件。以下是使用此方法的示例：

```perl
$browser->mirror('http://www.braingia.org','local_braingia_index.html');
```

### 处理代理

有时访问 Internet 服务需要使用代理。LWP 包含一组用于处理代理的方法，允许你为给定的协议或协议集设置代理。

当某个系统需要使用代理时，通常在 Shell 的各个环境变量中设置。LWP 可以使用 Shell 环境变量来获取代理。调用 `env_proxy()` 方法将查找指示要使用的代理服务器的环境变量，例如 `http_proxy`，如下例所示：

```perl
$browser->env_proxy();
```

即使没有为代理环境变量设置任何内容，调用此方法也无害——浏览器对象的代理值仍然为空。

`proxy()` 方法接受两个参数：协议和要使用的实际代理。其格式如下：

```perl
$browser->proxy(protocol , proxy_server);
```

在此示例中，假设你有一个名为 `$browser` 的浏览器对象和一个名为 `proxy.example.com` 的代理服务器。如果你想设置程序内部使用的 HTTP 代理服务器，对 `proxy()` 方法的调用如下所示：

```perl
$browser->proxy("http","http://proxy.example.com");
```

通常，代理服务器用于访问本地网络之外的 URL。在本地网络内部，不应使用代理服务器。对于这些情况，LWP 包含一个 `no_proxy()` 方法，该方法接受一个逗号分隔的域名列表，对于这些域名不应使用代理服务器。假设你有一个位于 `local.example.com` 的服务器，你想直接访问它，而不是通过代理。`no_proxy()` 方法调用如下所示：

```perl
$browser->no_proxy("local.example.com");
```

使用空列表调用 `no_proxy()` 会清除主机列表：

```perl
$browser->no_proxy();
```

##### 从页面中移除 HTML 标签

如果你跟随本章的示例，无疑已经看到，从 GET 请求返回的内容是来自 Web 服务器的原始、未经处理的 HTML（以及其他语言）内容。说这对人类阅读和解释来说很困难，这是一种轻描淡写的说法。遗憾的是，没有一种万无一失的方法可以从网页中提取有用的文本。不过，你有一些选项可以从页面中检索文本。

例如，清单 5-6 展示了本章前面展示的 `Get.pl` 示例，但修改为使用 `HTML::FormatText` 来生成对人更友好的输出。

**清单 5-6.** 使用 `HTML::FormatText` 从页面中检索文本

```
#!/usr/bin/perl -w
use strict;
use HTML::TreeBuilder;
use HTML::FormatText;
use LWP::Simple;

my $webpage = get("http://www.braingia.org/");
my $htmltree = HTML::TreeBuilder->new->parse($webpage);
my $output = HTML::FormatText->new();
print $output->format($htmltree);
```

回想一下，之前运行时，网页检索的输出如下所示：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/
DTD/xhtml11.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=iso-8859-1"/>
```

现在，在 `HTML::FormatText` 的帮助下，输出不再是原始的 HTML 和其他代码，而是网页上的实际文本，目前看起来像这样：

```
Braingia.org - Web Site for Steve Suehring
==========================================
Home | LinuxWorld Magazine | Google Current Work Software My Bookshelf Older Projects Webnotes Contact
Intarweb
```

如你所见，输出对人类来说更易于阅读和解析。

**提示：** 使用带有 `-dump` 选项的 Lynx Web 浏览器也可以获取网页上的文本。

处理网页文本最简单（或者说看起来如此）的方法是使用正则表达式。由于 HTML 和其他语言是已知的实体，几乎总是可以构建一个正则表达式来提取你需要的文本。还有一些 Perl 模块可以帮助从网页中提取文本。名称恰如其分的 `HTML::Parser` 模块和 `HTML::Tokenizer` 模块就用于此目的。然而，这些模块使用起来可能相当繁琐，而且非常专业化。

Perl 模块 `WWW::Mechanize` 也提供了一个良好的接口，使你能够通过 Perl 程序进行浏览。

正则表达式和解析模块都有其局限性。无论你选择哪种方法，你需要解析的每个页面都是独一无二的，都会带来其自身的挑战。

##### 使用 LWP 的安全注意事项

在使用 LWP 时，必须格外小心，以免产生不必要的流量。开始一个镜像过程并消耗大量磁盘空间或网络带宽是很容易的。此外，被镜像网站的管理员可能会认为该网站正受到攻击，并因此采取行动。

显然，适用于其他 Perl 编程的相同规则也适用于使用 LWP。除非绝对必要，否则不要以 root 身份运行，要留意你的操作以免覆盖文件等等。如果你允许通过 Web 表单上传文件，请特别注意这些文件的上传位置以及用户对这些文件能做什么。许多攻击都是从文件上传接口开始的。

### 总结

本章探讨了使用 LWP 模块在 Perl 程序和 Internet 之间进行一些交互的形式。你了解了如何设置一个基于 Perl 的浏览器，以及用户代理等属性。你抓取了网页，并学习了 GET 和 POST 方法。下一章将继续介绍更多通过 Perl 进行的 Internet 交互。

本章主要关注 LWP 和 Web 交互，而下一章将扩展到其他协议，例如 POP3、SMTP 等。