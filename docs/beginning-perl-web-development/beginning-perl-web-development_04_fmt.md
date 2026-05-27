# 调试 RSS 脚本

在调试阶段，你可能会使用如下代码来检查数据：

```perl
#print $url;
my $rss = XML::RSS->new;
$rss->parse($url);
print $rss->channel('title'), "\n";
foreach my $item (@{$rss->{'items'}}) {
    print "Title: $item->{'title'}\n";
    print "Desc: $item->{'description'}\n";
    print "Link: $item->{'link'}\n";
}
```

程序执行后会产生以下输出：

```
Storm Prediction Center Tornado/Severe Thunderstorm Watches
Title: SPC Severe Thunderstorm Watch 587
Desc: WW 587 SEVERE TSTM KS NE 031245Z - 031800Z
Link: http://www.spc.noaa.gov/products/watch/ww0587.html
Title: SPC Severe Thunderstorm Watch 587 Status Reports
Desc: Storm Prediction Center Severe Thunderstorm Watch 587 Status Reports
Link: http://www.spc.noaa.gov/products/watch/ws0587.html
```

请注意，有些网站会监控特定 `IP` 地址在特定时间段内执行 `RSS` 检索的次数。这是因为一些人滥用 `RSS`，过于频繁地检索更新。例如，一些人曾被记录将其 `RSS` 聚合器设置为每隔几秒请求一次 `RSS` 源。虽然单个用户这样做不太可能导致性能下降，但如果 1000 个用户同时请求持续更新，很快就会导致分布式拒绝服务。因此，在调试脚本时请小心，不要过于频繁地请求 `RSS` 源，以免在此过程中被屏蔽！在下一节中，你将看到一种开发脚本的方法，使脚本不会让网站运营者夜不能寐。

## 开发期间的调试技巧

在开发用于检索 `RSS` 源的脚本时，短时间内多次运行该脚本并不罕见。正如我刚才提到的，在某些网站上，这可能会导致你的 `IP` 地址因滥用 `RSS` 请求而被屏蔽。拥有 `RSS` 源的网站运营者可能无法区分有人正在调试脚本和有人在持续请求 `RSS` 更新。

以下是我的解决方法：在开发脚本时，我使用 `LWP::Simple` 检索 `RSS`，并通过上一节所示的 `print` 语句将生成的 `RSS` 打印到 `STDOUT`。然后，我通过简单的 shell 重定向将输出保存到文件中。

例如，假设你创建了一个用于检索 `RSS` 源的脚本，名为 `get_rss.pl`。该脚本内容如下：

```perl
#!/usr/bin/perl
use strict;
use XML::RSS;
use LWP::Simple;

my $url = get("http://www.spc.noaa.gov/products/spcwwrss.xml");
print $url;
```

运行该脚本后，输出会打印到 `STDOUT`。将该输出重定向到一个文件：

```bash
./get_rss.pl > spc_rssfeed.xml
```

当 `RSS` 内容保存在文件中后，你可以使用 `XML::RSS` 的 `parsefile()` 方法来解析 `RSS` 源，而无需再次向网站请求。回想上一节中的示例。你不再使用 `get()` 方法，而是将其注释掉，改用 `parsefile()` 方法，并传入包含 `RSS` 内容的文件名作为参数，如清单 8-2 所示。

### 清单 8-2 调试 RSS 源脚本

```perl
#!/usr/bin/perl
use strict;
use XML::RSS;
use LWP::Simple;

#my $url = get("http://www.spc.noaa.gov/products/spcwwrss.xml");
```