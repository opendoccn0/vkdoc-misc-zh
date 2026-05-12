# 第 13 章：使用 Mason 构建 Perl 网站

本章介绍了多个可用的插件，它们极大地扩展了工具包的实用性。如你所见，模板工具包的应用远不止于简单的网页生成。如果本章激发了你对模板工具包的兴趣，我建议你阅读该软件提供的优秀文档。从`Template::Manual`的 perldoc 开始，它将引导你查阅模板工具包各个方面的更具体文档。

---

Mason 软件程序通过允许将 Perl 代码插入 HTML 来创建动态网站。PHP 或 ASP.NET 等编程语言基于类似的理念运行。虽然这些语言各有优势，但它们都不是 Perl。由于本书专门介绍 Perl，因此我将只讨论使用 Perl 和 Mason 构建动态网站。

我使用 Mason 运营自己的网站（http://www.braingia.org），并且曾为一些客户提供咨询，Mason 被推荐为他们网站的解决方案。Mason 不仅易于使用，而且功能强大。页眉和页脚（网站页面顶部和底部的文本）、站点地图、版权声明、条款与条件、联系信息等元素（有时统称为网站的“外观和感觉”）在特定网站的每个页面中都是相当常见的。

使用 Mason，开发人员可以快速创建，例如，一个在网站所有页面中通用的页眉和页脚。然而，尽管页面相似，但它们并不完全相同。例如，页面的标题通常因页面而异。Mason 允许将参数传递到其组件中以处理此类差异。正如你将在本章中了解到的，组件是使用 Mason 的核心。

现在，是时候快速介绍 Mason 了。然后你将学习如何安装 Mason，接着介绍 Mason 的语法。最后，你将逐步使用 Mason 构建一个示例网站。

#### 介绍 Mason

如前所述，Mason 允许将 Perl 代码穿插在 HTML 和其他此类 Web 语言中。尽管它可以在其他模式下运行，但 Mason 需要`mod_perl`才能运行。开发者的意图是创建动态网站，在运行时或请求/响应周期时进行渲染。

例如，这是一个功能完整的网页，可以通过运行`mod_perl`和 Mason 的 Apache 服务器提供：

```
<html><head><title>歌曲列表</title></head>
% my $song = "Driven";
% my $artist = "Rush";
<body>
<h1>史蒂夫的音乐流</h1>
<p>史蒂夫的 Apache 音乐流当前播放的歌曲是 <% $song %>，由 <% $artist %> 演唱。</p>
</body>
</html>
```

在 Web 浏览器中查看时，此代码的输出如图 13-1 所示。

![](img/image_rsrc3EN.jpg)  
*图 13-1. Mason 示例*

稍后你将了解到，Mason 围绕一个称为*组件*的对象构建，它只是一个由 Mason 处理的文件。在该文件中，可以是一两行代码、HTML 或其他完全不同的内容。或者，组件也可以是一个复杂的 Perl 程序。组件本质上是你创建的任意形式。

在组件层次结构的顶部是所谓的*顶级组件*。当 Mason 处理对页面的请求时，顶级组件是第一个被调用的组件。它可以是一个简单的 HTML 页面；一个包含一些 Perl 代码的页面（如前例所示）；或者是一个调用其他组件的组件，这些组件又调用其他组件，依此类推。

Mason 的功能远不止前面示例所示。例如，你可以加载数据库查询、在组件之间传递值，以及完全动态地使用 Mason 处理页面——页面甚至不需要存在于文件系统中！

本章的剩余部分将向你展示 Mason 的基本语法，但请注意，Mason 的功能远比我本章所能涵盖的要多。我建议你使用 Mason perldocs 和 Mason 网站上的信息来补充本章的内容。

#### 安装 Mason

Mason 已包含在许多 Linux 发行版中，无需从源代码安装。例如，Debian 在`libhtml-mason-perl`包以及其他包含文档和示例的包中包含了 Mason。使用你的发行版中的包搜索功能，了解 Mason 是否可作为包与你的发行版一起使用。如果你的发行版没有提供 Mason，或者出于其他原因想要从源代码编译，你可以从 http://www.masonhq.com 下载 Mason。

虽然技术上讲并非使用 Mason 所必需，但你需要 Apache 和`mod_perl`。没有它们你仍然可以使用 Mason，但本章不会涉及任何其他用法。你还需要 Perl 来安装 Mason（不过我想，如果到现在你还没有 Perl，那么前 12 章可能会让你遇到麻烦！）。

安装 Mason 还需要一些额外的模块，包括：

- `Class::Container`
- `Exception::Class`
- `File::Spec`（可能已包含在你的 Perl 版本中）
- `Params::Validate`
- `Scalar::Util`

你也可以选择安装以下模块：

- `Test::More`
- `Cache::Cache`

你可以从你喜欢的 CPAN 镜像获取这些模块。

**注意：** `Apache::Request`和`CGI.pm`在技术上并不是编译 Mason 软件所必需的，但如果你想跟随本章的示例进行操作，则需要它们，并且你在使用 Mason 编程时很可能也会需要它们。（你很可能已经安装了这两个模块。）

##### 编译 Mason

Mason 以 gzip 压缩的 tar 归档文件形式下载，文件名类似于`HTML-Mason-N.NN.tar.gz`，其中`NNN`是版本号，例如`1.28`。解压并解归档该文件：

```
tar -zxvf HTML-Mason-1.28.tar.gz
```

并进入`HTML-Mason-N.NN`目录：

```
cd HTML-Mason-1.28
```

进入目录后，通过输入以下命令运行 Perl 风格的 `Makefile.PL`：

```
perl Makefile.PL
```

输出：

```
正在检查 Scalar::Util...通过
正在检查 File::Spec...通过
正在检查 CGI...通过
正在检查 Cache::Cache...通过
正在检查 Exception::Class...通过
正在检查 Test::More...通过
正在检查 Params::Validate...通过
正在检查 Class::Container...通过
正在检查 Apache::Request...通过
正在检查工具包是否完整...
看起来不错
正在为 HTML::Mason 编写 Makefile
```

如果你缺少任何先决条件，系统会通知你，并且很可能需要在继续之前安装缺失的先决条件。

如果你收到 make 文件已写入的通知，如示例所示，则可以通过输入以下内容继续安装：

```
make
```

虽然明显依赖于可用资源，但`make`过程会很快完成。此时，你可以直接安装软件，但我建议在安装软件之前先运行可用的测试。这样做可以避免以后软件莫名其妙无法运行时的麻烦。通过输入以下内容运行测试：

```
make test
```

测试将运行，产生类似于以下的输出：

```
PERL_DL_NONLAZY=1 /usr/bin/perl "-MExtUtils::Command::MM" "-e" "
\$ENV{PORT}=8228; \$ENV{APACHE_DIR}=q^^; \$ENV{MASON_MAINTAINER}=0; test_harness(0, 'blib/lib', 'blib/arch')" t/*.t
t/01-syntax...........ok t/02-sections.........ok t/02a-filter..........ok t/04-misc.............ok t/05-request..........ok t/06-compiler.........ok t/06a-compiler_obj....ok t/07-interp...........ok t/08-ah...............skipped all skipped: no reason given
t/09-component........ok t/09a-comp_content....ok t/10-cache............ok t/10a-cache-1.0x......ok t/11-inherit..........ok t/12-taint............ok t/13-errors...........ok t/14-cgi..............ok t/14a-fake_apache.....ok t/15-subclass.........ok t/16-live_cgi.........skipped all skipped: no reason given
```


`t/17-print............ok`  
`t/18-leak.............ok`  
`t/19-subrequest.......ok`  
所有测试均通过，2 个测试被跳过。  
`Files=23, Tests=393, 33 wallclock secs (15.66 cusr + 0.96 csys = 16.62 CPU)`  

如果任何测试失败，请参考 `http://www.masonhq.com` 上的 Mason 文档。事实上，在这个阶段测试失败的情况相当少见，但仍有可能发生。  

如果测试成功（如示例输出所示），您就可以安装该软件了。安装该软件通常需要以 root 用户身份操作。通过输入以下命令来运行安装：  

```
make install
```

下一节将指导您完成配置 Mason 与 Apache 集成所需的步骤。  

#### 配置 Apache 和 Mason

借助 Apache 中的配置，可以自动调用 Mason 来解释或处理各种扩展名的文件，也可以处理整个目录或站点的文件。使用 Apache 指令来加载 Mason Apache 模块，然后为特定文件或目录配置处理器。在 Mason 相关的 Apache 配置中，您可以使用（并且很可能需要使用）Mason 特有的配置参数来配置和更改 Mason 处理模板时的行为。  

Apache 的配置可能如下所示：  

```
PerlModule HTML::Mason::ApacheHandler
<FilesMatch "\.mhtml$">
SetHandler perl-script
PerlHandler HTML::Mason::ApacheHandler
</FilesMatch>
```

此配置应放置在 Apache 的 `httpd.conf` 文件中，扩展名为 `.mhtml` 的文件将由 Mason 处理。您也可以将此处理限制在特定目录中的文件，如下所示：  

```
PerlModule HTML::Mason::ApacheHandler
<Directory /path/to/mason/files>
<FilesMatch "\.mhtml$">
SetHandler perl-script
PerlHandler HTML::Mason::ApacheHandler
</FilesMatch>
</Directory>
```

在实践中，您会发现将某些类型的文件（需由 Mason 处理）限定在特定目录或站点内是很有帮助的。例如，上面显示的配置可以放置在 Apache 配置文件中的 `<VirtualHost>` 指令内。这样，您就不必为 Mason 文件定义特殊的文件扩展名。  

在 Apache 配置文件内的 Mason 配置区域中，您可能需要设置一个或多个其他 Mason 特有的配置参数。这些参数可以在 Apache 配置文件中设置，也可以在发起子请求时设置，或者在 Mason 脚本中设置。根据设置位置的不同，参数有不同的名称。例如，如果在子请求中设置，参数名称为 `args_method`；如果在 Apache 配置文件中设置，则名称为 `MasonArgsMethod`。  

在本节中，我们将使用参数在 Apache 配置文件中的名称。您可以在 Mason 网站 `http://www.masonhq.com/docs/manual/Params.html` 上找到完整的配置参数列表。  

您可能需要在 Apache 配置文件中设置的一些参数列于表 13-1 中。  

**表 13-1. 用于 Mason 的精选配置参数**

| 参数 | 取值 | 描述 |
|-----------|--------|-------------|
| `MasonArgsMethod` | `mod_perl` 或 `CGI` | 用于设置解包 GET 和 POST 参数的方式。默认值为 `mod_perl`。在将站点转换为与 Mason 协同工作时，可能需要将该值设置为 `CGI`。 |
| `MasonAutoSentHeaders` | `true` 或 `false` | 用于决定 Mason 是否自动向客户端发送 HTTP 标头。默认值为 `true`。 |
| `MasonCompRoot` | 无默认值 | 用于设置组件根目录的默认路径。组件根目录将在后面解释。 |
| `MasonDataDir` | 无默认值 | 用于设置 Mason 用于为某些功能写入临时文件的目录。 |
| `MasonUseStrict` | `true` 或 `false` | 用于配置 Mason 文件是否应利用 `use strict` 编译指示。默认值为 `true`。 |

在 Apache 配置文件中使用参数时，必须使用 `PerlSetVar` 和 `PerlAddVar` 指令。例如，要设置 `MasonCompRoot` 参数，您需要将以下行添加到 Apache 配置文件中：  

```
PerlSetVar MasonCompRoot /path/to/comp_root
```

在我自己的配置中，我在 chroot 环境中运行 Apache，并且服务器上运行着多个虚拟主机，这些虚拟主机与主 Apache 服务器进程的配置不同。因此，我在服务器上的 `<VirtualHost>` 配置中同时设置了 `MasonCompRoot` 和 `MasonDataDir` 参数。  

我现在使用 Mason 来提供站点上所有扩展名为 `.html` 的文件，这是通过前面展示的 `<FilesMatch>` 指令配置的。然而，在我最初迁移到 Mason 时，我使用的是 `.mhtml` 的 `<FilesMatch>` 指令。  

我还需要将一些旧的 CGI 脚本迁移到站点上。在迁移过程中，我发现需要将 `MasonArgsMethod` 从默认的 `mod_perl` 设置为 `CGI`。我怀疑（或者说希望）当您读到本书时，我会有时间将这些脚本移植到 `mod_perl`。  

除了这些基本配置之外，我还通过发送“404: Not Found”错误来加强站点的安全性，只要有人试图访问我可能使用或不使用的 Mason 特定组件。我通过使用 `<LocationMatch>` 指令和 `Apache::Constants::NOT_FOUND`（如 `HTML::Mason::Admin` 的 `perldoc` 文档所示）来实现这一点。  

以下是我 `httpd.conf` 中 Mason 的完整配置。您的配置可能与此不同，但我希望传递一些关于 Mason 实际实现的有用信息。  

```
PerlModule HTML::Mason::ApacheHandler
<FilesMatch "\.html$">
SetHandler perl-script
PerlHandler HTML::Mason::ApacheHandler
PerlSetVar MasonCompRoot /home/suehring/www
PerlSetVar MasonDataDir /home/suehring/mason
#sws 5/27/2005
PerlSetVar MasonArgsMethod CGI
</FilesMatch>
<LocationMatch "(\.m(html|pl|ase)|dhandler|autohandler)$">
SetHandler perl-script
PerlInitHandler Apache::Constants::NOT_FOUND
</LocationMatch>
```

完成适合您 Apache 安装环境的配置后，即可重启 Apache 服务器。  

#### Mason 语法

现在，让我们创建一个“Hello World”示例，采用 Mason 风格。不过，总的来说，我已经厌倦了“Hello World”示例，所以我将创建一个更令人恼火的东西：一个使用 `<blink>` HTML 标签的页面。我将通过在页面内的 `<%perl>` 块中包装输出来实现这一点。  

清单 13-1 显示了此页面的简单文本。  

**清单 13-1. 使用 `<%perl>` 打印闪烁标签的 Mason 风格页面**

```
<%perl>
print "<blink>This is the blinkin' example.</blink><P>\n";
</%perl>
```

可以将此页面保存在您配置为 `MasonCompRoot` 的目录中，然后在 Web 浏览器中查看。  

当我查看页面时，看到了闪烁的文本。然而，在截图中很难说明闪烁的文本，因此图 13-2 显示了文本出现时的样子。  

![](img/image_rsrc3EP.jpg)  

**图 13-2. `<blink>` 标签示例的输出**

与任何此类简短的示例一样，它仅用于表明您的 Mason 安装正在工作，没有更多意义。此外，有多种方法可以创建图 13-2 所示的输出。我选择了一种较为冗长的方法来实现，因为它可以很好地过渡到本节稍后展示的一些更简洁的方法。  

在本节中，我们首先探讨组件，然后继续研究请求对象、处理程序和子请求。  

### 组件

如前所述，使用 Mason 的核心是组件对象。Mason 开发者手册将组件描述为“Perl 和 HTML 的混合体”，以及“基本构建块和计算单元”。一个组件可以是包含 Mason 部分的页面的一部分，也可以是整个页面，或者介于两者之间的任何内容。



