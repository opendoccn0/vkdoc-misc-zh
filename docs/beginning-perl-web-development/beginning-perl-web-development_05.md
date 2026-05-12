# 调试

注释掉不调试的代码部分：
```
#print $url;
my $rss = XML::RSS->new;
$rss->parsefile("spc_rssfeed.xml");
print $rss->channel('title'), "\n";
foreach my $item (@{$rss->{'items'}}) {
    print "Title: $item->{'title'}\n";
    print "Desc: $item->{'description'}\n";
    print "Link: $item->{'link'}\n";
}
```

脚本开发和调试完成后，取消对`get()`方法的注释，并将`parsefile()`方法改为`parse()`方法。这额外的工作能让 RSS 源站点的运营者满意，并可以防止你的 IP 被屏蔽。

#### 使用 XML::RSS 编写 RSS

除了解析 RSS 源，`XML::RSS`还可以编写 RSS。解析 RSS 源时使用的许多方法在创建 RSS 时同样适用，另一些则正好相反；不是通过方法读取，而是通过方法写入。

举个例子，让我们看看如何使用美国国家气象局（National Weather Service）的天气预警（Weather Watch）RSS 中的数据来构建一个 RSS 源。我住在威斯康星州，因此我对该州及周边地区的天气事件感兴趣。如果能忽略其他州的警报，只生成包含我所在区域相关项目的 RSS 文件，那就太好了。（幸运的是，在我撰写本章的当天，我所在的地区没有任何天气预警。因此，我还会查询堪萨斯州，因为我知道那里有天气预警，同时也会包含明尼苏达州和爱荷华州。）

使用`XML::RSS`创建 RSS 源时，可以设置 RSS 版本。如果未指定，默认版本为 1.0。由于本程序将重新包装来自 SPC（风暴预测中心）的 RSS 源数据，因此程序的开头部分与前面的示例非常相似：

```
use strict;
use XML::RSS;
use LWP::Simple;

my $url = get("http://www.spc.noaa.gov/products/spcwwrss.xml");
my $rss = XML::RSS->new;
$rss->parse($url);
```

现有的`XML::RSS`对象`$rss`用于解析传入的 RSS 源。因此，你需要一个新的`XML::RSS`对象来创建新的源。我将这个新对象命名为`$rsswriter`：

```
my $rsswriter = XML::RSS->new;
```

由于未指定版本，将使用版本 1.0。但是，如果你想指定版本，对于版本 0.91 的源，语句如下：

```
my $rsswriter = XML::RSS->new(version => '0.91');
```

这一次，不是像前面的示例那样读取频道信息，而是创建你自己的 RSS 频道。

```
$rsswriter->channel(
    title       => "My Watch Summary",
    link        => "http://www.braingia.org/",
    description => "Weather Watches for KS, IA, MN, and WI"
);
```

与前面的示例一样，你需要遍历传入 RSS 源的每个项目。但与将所有项目打印到`STDOUT`不同，这次是要检查每个项目的描述是否包含你感兴趣的四个州之一。如果其中一个州出现在传入项目的描述中，则调用`$rsswriter`对象的`add_item()`方法：

```
foreach my $item (@{$rss->{'items'}}) {
    if ($item->{'description'} =~ /KS|WI|IA|MN/) {
        $rsswriter->add_item(
            title       => $item->{'title'},
            description => $item->{'description'},
            link        => $item->{'link'}
        );
    }
}
```

检查完传入源中的每个项目后，就该编写 RSS 源了。你可以使用`save()`方法，或者使用`as_string()`方法打印源。我选择将 RSS 源保存到一个名为`mywatchsummary.xml`的文件中：

```
$rsswriter->save("mywatchsummary.xml");
```

如果你更愿意将 RSS 打印到`STDOUT`，可以使用`print`语句配合`as_string()`方法：

```
print $rsswriter->as_string;
```

无论使用哪种方法，生成的文件或输出看起来像这样：

```
<?xml version="1.0" encoding="UTF-8"?>
<rdf:RDF
    xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
    xmlns="http://purl.org/rss/1.0/">
    <channel rdf:about="http://www.braingia.org/">
        <title>Watch Summary for Western Great Lakes</title>
        <link>http://www.braingia.org/</link>
        <description>Weather Watches for IA, MN, and WI</description>
        <items>
            <rdf:Seq>
                <rdf:li rdf:resource="http://www.spc.noaa.gov/products/watch/ww0587.html" />
            </rdf:Seq>
        </items>
    </channel>
    <item rdf:about="http://www.spc.noaa.gov/products/watch/ww0587.html">
        <title>SPC Severe Thunderstorm Watch 587</title>
        <link>http://www.spc.noaa.gov/products/watch/ww0587.html</link>
        <description>WW 587 SEVERE TSTM KS NE 031245Z - 031800Z</description>
    </item>
</rdf:RDF>
```

如果你想，还可以使用`output`属性在 RSS 版本之间进行转换。例如，前面显示的输出是版本 1.0。然而，使用`XML::RSS`对象`$rsswriter`的`output`属性，你可以动态地将其更改为不同的版本。例如，在打印输出之前更改版本的代码如下：

```
$rsswriter->{'output'} = '0.91';
print $rsswriter->as_string;
```

生成的输出将显示更改：

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE rss PUBLIC "-//Netscape Communications//DTD RSS 0.91//EN" "http://my.netscape.com/publish/formats/rss-0.91.dtd">
<rss version="0.91">
    <channel>
        <title>My Watch Summary</title>
        <link>http://www.braingia.org/</link>
        <description>Weather Watches for KS, IA, MN, and WI</description>
        <item>
            <title>SPC Severe Thunderstorm Watch 587</title>
            <link>http://www.spc.noaa.gov/products/watch/ww0587.html</link>
            <description>WW 587 SEVERE TSTM KS NE 031245Z - 031800Z</description>
        </item>
    </channel>
```

最终的程序如清单 8-3 所示。

**清单 8-3. 使用 RSS 检索天气预警**

```
#!/usr/bin/perl
use strict;
use XML::RSS;
use LWP::Simple;

my $url = get("http://www.spc.noaa.gov/products/spcwwrss.xml");
my $rss = XML::RSS->new;
$rss->parse($url);

my $rsswriter = XML::RSS->new;
$rsswriter->channel(
    title       => "My Watch Summary",
    link        => "http://www.braingia.org/",
    description => "Weather Watches for KS, IA, MN, and WI"
);

foreach my $item (@{$rss->{'items'}}) {
    if ($item->{'description'} =~ /KS|WI|IA|MN/) {
        $rsswriter->add_item(
            title       => $item->{'title'},
            description => $item->{'description'},
            link        => $item->{'link'}
        );
    }
}

$rsswriter->save("mywatchsummary.xml");
```

`XML::RSS`模块还包含其他方法和属性，对你自己的 RSS 编写项目可能很有帮助。查看`XML::RSS`的`perldoc`文档以获取关于这些方法和属性的更多信息。

#### RSS 的安全性考虑

创建你自己的 RSS 源本身并不会带来特别大的安全风险。当然，你不应该通过 RSS 源发布任何敏感信息，就像你不会通过网页或 CGI 程序允许访问某些数据一样。消费 RSS 源也带有与任何外部数据源相同的固有风险。你应该确保程序外部的所有数据在程序内部使用时是安全的。如果 RSS 源包含恶意数据，在程序中使用它会使程序及系统面临风险。

### 总结

本章通过 Perl 讨论了 RSS 源，涵盖了 RSS 源的创建和消费两个方面。具体来说，你了解了如何使用`XML::RSS`模块来解析和编写 RSS。此外，还有其他的 Perl 模块可用于解析和编写 RSS，例如`XML::RSS::Feed`。

解析 RSS 源时，你需要创建一个新的 RSS 对象来解析 RSS 文件。RSS 文件的检索则留给另一个模块处理。在本章中，你了解了如何使用`LWP::Simple`从互联网站点检索 RSS 源，但你可以使用任何方法将 RSS 源送入解析器，包括使用本地文件。在开发和调试 RSS 源时，建议使用本地文件，这样站点运营者就不会误解重复的检索请求。

解析和编写 RSS 源使用了大量相同的方法。你可以通过在实例化时指定版本或使用`output`属性，来选择并更改编写 RSS 的版本。

本章和前一章都以某种形式涉及了与 XML 相关的服务，并为现实世界中的 XML 应用提供了很好的介绍。在下一章中，你终于将学习如何使用 Perl 直接解析 XML。

---

