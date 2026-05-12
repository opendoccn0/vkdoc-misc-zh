# 2. 动态网站

本章将快速清晰地介绍调用动态网页时的执行过程，并讨论一些优化方面的内容。在创建网站时，时刻牢记优化是非常有益的。

## 动态网站是如何创建的

动态网页是指在向服务器发送请求时才生成的页面。因此，数据可以交互式地构建到页面中。当需要对用户输入做出响应时，动态网页尤其有用。表单可以立即被评估，并显示下一页的内容。其应用可能性几乎是无限的。是否使用数据库以及使用何种程度，取决于具体目标。动态网页实际上并不需要数据库。作为初学者，不应觉得必须借助数据库来解决所有问题，而专业人士可能会推荐这样做。

本书展示了许多通过最简单的手段——完全不使用数据库——就能获得令人印象深刻效果的示例。我们将借助插图来描述动态网站的产生过程。您应该很好地理解这一执行过程，因为编程中所有其他更复杂的流程都依赖于它。

当用户在浏览器中输入地址时，会发生一个复杂的过程：

1.  浏览器查找名称服务器，以确定该 URL 对应的 IP 地址。
2.  名称服务器可能有必要咨询其他服务器，以获取 IP 地址。
3.  浏览器接收到服务器的 IP 地址。如果使用 `HTTP` 协议，端口地址也是固定的（`端口 80`）。IP 地址和端口构成所谓的套接字。
4.  浏览器从提供商处获取 IP 地址，并为连接形成一个端口。于是，一个套接字就可用。此时，两端之间可以进行 IP 通信。
5.  浏览器通过连接向站点发送请求。这通过 `HTTP` 协议完成。相应的方法为 `GET`，该过程被称为 `request`（请求）。
6.  服务器接收请求并查找文件。如果找到，则将其传送。此过程称为 `response`（响应），在本书中也称为 `answer`（应答）。如果未找到文件，服务器会产生错误。对于缺失的文件，`HTTP` 定义了错误编号 `404`。
7.  浏览器接收数据或错误消息并显示它们。

首先，用户通过其浏览器请求一个程序。整个过程最终是由客户端驱动的。在 Web 服务器上，请求被接受，并创建 HTML 代码或静态内容。至此，该过程结束。双方会“忘记”此过程中发生的一切。当下一个对象被请求时，整个操作序列会重复。名称解析和地址获取的过程完全透明，在编程时几乎注意不到。而站点的实际组装才是有趣的部分。这发生在步骤 6 的信号元素序列表示中。我们将更详细地研究这个步骤。

针对所有问题，不同的编程环境提供了有趣且有用的解决方案。因此，编程相对来说比较简单。然而，这并未改变底层技术的原理。没有浏览器和 Web 服务器之间的“乒乓”交互，一切将无法运行。有时这个过程并不总是可见，但毫无疑问它一直都在执行。应当清楚地记住，当网站请求发送到浏览器时，产生的只是 HTML 代码。

## 优化

在优化过程中，有许多方面需要考虑：

*   开发环境：没有合适的工具，一切免谈！
*   服务器端页面优化：请求、范围和有效载荷
*   客户端页面优化：`DOM` 和 JavaScript



### 工具

尝试理解 Web 的运作方式。此外，除了已涵盖的协议之外，你还需了解其他方面，例如性能、范围和 HTTP 请求的数量，因为当浏览器渲染 CSS 效果时，HTML 和 JavaScript 的行为通常会有所不同。各种工具有助于使这些过程可视化，这极大地帮助我们理解它们。

你应该使用以下工具：

![A434759_1_En_2_Fig1_HTML.jpg](img/A434759_1_En_2_Fig1_HTML.jpg)

图 2-1. 时间线上通信的执行过程

- **Fiddler**：
  - 来自 Telerik，适用于 Windows ( [`http://www.telerik.com/fiddler`](http://www.telerik.com/fiddler) )
  - `Fiddler on Mono` ( [`http://fiddler.wikidot.com/mono`](http://fiddler.wikidot.com/mono) ) 适用于 Linux
- **F12—IE、Chrome、Firefox、Edge 等浏览器中的工具**：
  - 分析器
  - 网络分析
  - CSS 调试器
  - HTML 树
  - JavaScript 调试器
- **也可在线使用**：
  - [Pingdom](http://tools.pingdom.com/fpt) ¹
  - [Browserstack](http://www.browserstack.com/) ²

`Fiddler` 是一个 Web 调试器和协议代理。因此，你可以查看和评估客户端与服务器之间的流量。在时间操作顺序上，请求实际上只是部分并行发生的。只有当浏览器开始处理站点时，某些查询才会被释放。

![A434759_1_En_2_Fig2_HTML.jpg](img/A434759_1_En_2_Fig2_HTML.jpg)

图 2-2. Fiddler 中通信的执行过程

这些效果可以在站点的结构内进行考量。依赖性越小，可用范围越好。

### 服务器端页面优化

服务器端页面优化阶段涉及以下主题：

- 流水线优化
- 进程配置
- CDN
- 捆绑
- 精灵图

#### 流水线优化

其核心在于卸载（停用）不必要的模块。Web 服务器附带一整套模块，用于完成各种可能的任务。这从身份验证开始，到简单的日志记录结束。这些模块的本质决定了它们会处理每个请求。微小的延迟可能产生巨大影响。

对于 ASP.NET 和 IIS，其情况如图 2-3 所示，首先显示的是活动的标准模块。

![A434759_1_En_2_Fig3_HTML.jpg](img/A434759_1_En_2_Fig3_HTML.jpg)

图 2-3. IIS 的模块：未优化

可能实际上只需要其中一部分，如图 2-4 所示。

![A434759_1_En_2_Fig4_HTML.jpg](img/A434759_1_En_2_Fig4_HTML.jpg)

图 2-4. IIS 的模块：已优化

如果你在 Linux 上使用 Apache，请使用命令 `a2dismod`：

```
$ sudo a2dismod autoindex
```

并非总是需要的典型模块如下：

- `PHP`
- `SSL`
- `Rewrite`
- `Perl`
- `Python`
- `Rack/Ruby/Passenger`

#### 进程配置

此处的目标是优化资源利用。此外，你需要根据具体的硬件条件来调整进程配置。对于 Windows 服务器，IIS 涵盖以下步骤：

- `maxWorkerThreads` 每个核心 20 个（4 个核心 == 80 个线程）。如果存在 CPU 密集型工作（例如，大量异步、服务调用），则可以设置更多，值可达 100。
- `maxIOThreads` 每个核心 20 个。对于文件操作、数据库访问、Web 服务调用、内部请求等，在具有快速硬件、SSD 等的环境下，对于 10Gbit 的网络，值可达 100。
- `minWorkerThreads`、`minIOThreads` 标准值为 1。控制请求队列的起始点。必须至少有一个空闲值，以使其不会被排队。
- `memoryLimit` 工作进程可能占用的系统内存百分比。如果应用程序是单独运行的，则该值可以设高一些，例如 80。如果存在许多延迟或其他应用程序，COM 将降低该值。

进程配置的设置发生在 `machine.config` 中，如图 2-5 所示。

![A434759_1_En_2_Fig5_HTML.jpg](img/A434759_1_En_2_Fig5_HTML.jpg)

图 2-5. 进程配置的设置

在 Apache 中，配置类似的值如下：

```
2   ServerLimit              40
3   StartServers              2
4   MaxClients              1000
5   MinSpareThreads          25
6   MaxSpareThreads          75
7   ThreadsPerChild          25
8   MaxRequestsPerChild       0
```

#### CDN（内容分发网络）

内容分发网络（有时称为内容分布网络）是区域分布式的，可以实现在互联网上交付内容，例如脚本、图片和视频。CDN 的目标是更快地响应请求并减少延迟。对于通用文件，如 jQuery、Knockout 等，微软、谷歌等公司会为你提供服务。对于你自己的资源，你需要为诸如 CacheFly（简单、上传/分发）和 EdgeCast（复杂、DNS 缓存）等服务支付费用。

![A434759_1_En_2_Fig6_HTML.jpg](img/A434759_1_En_2_Fig6_HTML.jpg)

图 2-6. 内容分发网络（CDN）的原理

#### 压缩与捆绑

捆绑和压缩是两种可以改善加载时间的技术。这主要通过汇总资源（捆绑）和避免请求来实现。由于 HTTP 协议的开销，分发许多小文件所占用的带宽会比一个大文件更多。

精灵图的创建并非真正可手动控制。因此，提供了适用于所有平台和操作系统的多种工具。理想情况下，你将这些工具作为生产流程的一部分。其具体实现方式取决于开发系统。

#### 精灵图

一个包含多个符号和图片组件的独立图形文件，被称为精灵图或 CSS 精灵图。这些汇总的图形充当图片提供者，旨在最大程度地减少网页的加载时间。这个总图中的各个元素通过 CSS 的 `background-image` 和 `background-position` 特性来定位显示。

由于 HTTP 协议的开销，分发许多小图片比分发一张大图片需要更多的带宽。

以下是使用精灵图的 CSS 示例：

```
1   .flags-canada, .flags-mexico, .flags-usa {
2     background-image: url('../images/flags.png');
3     background-repeat: no-repeat;
4   }

6   .flags-canada {
7     height: 128px;
8     background-position: -5px -5px;
9   }

11   .flags-usa {
12     height: 135px;
13     background-position: -5px -143px;
14   }

16   .flags-mexico {
17     height: 147px;
18     background-position: -5px -288px;
19   }
```

精灵图的创建并非真正可控。因此，提供了适用于所有平台和操作系统的多种工具。你可以在 node 环境下或在已安装 node 的系统上执行此操作。以 `Sprity` 为例。安装方法如下：

```
$ npm install sprity -g
```

然后，你可以将一个文件夹中的所有图片合并成精灵图：

```
$ sprity ./outputfolder/ ./inputfolder/*.png
```

![A434759_1_En_2_Figa_HTML.jpg](img/A434759_1_En_2_Figa_HTML.jpg) 更多示例请访问 [`https://css-tricks.com/css-sprites`](https://css-tricks.com/css-sprites) 。



### 通用与平凡性

通常，你应确保避免使用以下特定技术：

- 尽量避免重定向
- 尽量避免使用框架/内联框架
- 尽量避免 DNS 查询（绝对路径）

将资源分散到不同主机上称为负载分流，样例如下：

- `www.greatsite.com`
- `images.greatsite.com`
- `scripts.greatsite.com`

本质上，浏览器对每个主机只发送一定数量的请求（6 到 13 个之间），如果拥有三个主机，则可用的请求范围将扩大三倍。

对于静态资源，应尽可能避免使用 cookies 和标头。务必使用 Gzip/Deflate 进行压缩。这应该适用于几乎所有系统。然后配置服务器以使用 Gzip。`ETag`（实体标签）并非必需——如果需要，可以移除这个头部字段。

### 客户端优化

以下仅简要概述可行方案。这些只是建议，你可以在互联网上找到更多示例。

#### 图片处理

如果使用现代浏览器，请使用内联图片。尤其对于动态图片、不常用或频繁变化的图片，这种方法更为有利。

Base64 编码是适用的方式，例如 `http://webcodertools.com/imagetobase64converter`。

你绝不要缩放图片，而应始终预先计算（在服务器端）并在交付前进行压缩。

如果可能，请使用字体库，即所谓的符号字体。基于字体的符号更精简，而单独的图片和符号则有更严格的要求。所有符号都以字体形式加载，因此它们存在于一个文件中。不过，符号更像字母。它们的大小可以改变，但只能接受单一颜色。如果你不介意三维效果的字体，那么字体通常没问题。对于快速、现代的网页，Glyph（字形）更为成熟。

一些示例：

- [Font Awesome](http://fortawesome.github.io/Font-Awesome/): 479 个符号
- [Octicons，GitHub 图标](https://octicons.github.com/): 160 个符号
- [Elegant Icon Font](http://www.elegantthemes.com/blog/resources/elegant-icon-font): 350 个符号
- [Typicons](http://typicons.com/): 336 个符号
- [Meteocons](http://www.alessioatzeni.com/meteocons): 40 个天气符号
- [Open Iconic](https://useiconic.com/open): 223 个符号，不可缩减至八像素

这当然只是一个小选择。请务必四处搜索，找到符合你确切需求的选项。

![A434759_1_En_2_Fig7_HTML.jpg](img/A434759_1_En_2_Fig7_HTML.jpg)

图 2-7. 免费符号字体 octicons

如果使用 JPG 文件，请尝试移除任何垃圾数据。这是添加了相机等信息的元数据，部分存在于 Photoshop 等程序中。这样一来会浪费数千字节的信息，例如日期、相机数据等。

通常要注意选择合适的图像格式。

![A434759_1_En_2_Fig8_HTML.jpg](img/A434759_1_En_2_Fig8_HTML.jpg)

图 2-8. 图像大小与图片及颜色处理

#### DOM 处理

JavaScript 语言速度极快。问题是访问站点对象树（文档对象模型，DOM）中的元素。为说明这一点，请看这个 jQuery 示例：

```
$('#dialog-window')
  .width(600)
  .height(400)
  .css('position': 'absolute')
  .css('top', '200px')
  .css('left', '200px');
```

元素 `#dialog-window` 被连续访问了六次。这是非常糟糕的做法。更好的做法是采用以下方式，只需一次访问即可更改所有值：

```
$('#dialog-window').css({
   width: '600px',
   height: '400px',
   position: 'absolute',
   top: '200px',
   left: '200px' });
```

这里在渲染时提供了一批操作。将动态 DOM 块单独提供，并在一步中插入整个树。这会导致屏幕在许多指示过程中刷新。你应该知道，每次更改 DOM 时，浏览器都会重新绘制界面。包含许多小更改的序列需要大量的计算能力。即使具备这种能力，如果你使用移动设备，也意味着会消耗大量电池续航。

脚注：

1. `http://tools.pingdom.com/fpt`
2. `http://www.browserstack.com`
3. `http://fortawesome.github.io/Font-Awesome/`
4. `https://octicons.github.com/`
5. `http://www.elegantthemes.com/blog/resources/elegant-icon-font`
6. `http://typicons.com`
7. `http://www.alessioatzeni.com/meteocons`
8. `https://useiconic.com/open`

