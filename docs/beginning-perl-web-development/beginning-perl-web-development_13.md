# 创建页眉和页脚

清单 13-6 中的代码适用于创建通用的页眉和页脚。例如，版权声明必须显示在网站的每个页面上。

对于本节示例，你将使用三个文件，其中两个是新增的。`myfirstmason.mhtml` 文件将被修改，并分别创建一个名为 `header.mase` 和 `footer.mase` 的页眉和页脚。与 `.mhtml` 扩展名类似，`.mase` 扩展名也是随意选择的，但根据我之前的配置示例，出于安全原因，我已将 Apache 配置为禁止任何直接访问 `.mase` 文件的尝试。

`header.mase` 文件的内容如下：
```html
<html><head><title>我的第一个 Mason</title></head>
<body>
```

请注意，Perl 语句已从页眉中移除。`footer.mase` 文件包含以下代码：
```perl
<%args> $year
</%args> <p>版权所有 (c) <% $year+1900 %>, Steve Suehring</p>
</body> </html>
```

在这段代码中，你会注意到新增了 `<%args>` 部分。这是因为页脚将通过年份参数调用，而年份来自 `localtime()` 函数。这个 `localtime()` 函数现在位于源文件 `myfirstmason.html` 中，该文件现在如下所示：
```perl
<& header.mase &>
% my ($sec,$min,$hour,$mday,$mon,$year,$wday,$yday,$isdst) = localtime(time);
<p>这里都是我的网站上的纯文本。感谢您今天的访问。</p>
<& footer.mase, year => $year &>
```

在此文件中值得注意的是，页眉通过标准的 `<& ... &>` 标签被调用到文件中，接着调用了 Perl 的 `localtime()` 函数，然后是页面的 HTML 内容，最后是对页脚文件的调用。对页脚的调用包含一个年份参数，该参数对应于 `footer.mase` 文件中 `<%args>` 部分中的年份。此页面的结果与图 13-7 所示相同。

以上就是页眉和页脚示例的第一个版本。这个版本刚发布没多久，我就想对它进行改进。例如，真的没有必要将年份作为参数传递给页脚。`localtime()` 函数的 Perl 代码本来也可以直接放在页脚中。然而，在使用 Mason 开发 CGI 时，你很可能会大量使用 `<%args>`，因此我觉得再次展示它可能会有所帮助。

