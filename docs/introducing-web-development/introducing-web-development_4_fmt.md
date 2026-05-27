# 3. HTML：超文本标记语言

每个网站的基础是其使用的规范语言，即 `HTML`（超文本标记语言）。它结构化网站，当前版本 `HTML5` 可以访问站点的分层对象模型，这些模型通过 `JavaScript` 访问。`CSS`（层叠样式表）则组织站点的图形内容。

这两种语言都非常古老，已无法充分满足当今的需求。因此，`HTML5` 成为了一系列不同标准的集合，补充了各种功能。本章将对此进行概述。此外，还建立了不同的模板系统，试图解决 `HTML` 的缺点。`AngularJS` 试图遵循其开发者的意图行事，类似于一种动态扩展，尽管如果它与 `HTML` 同时被发明，情况会有所不同。

`CSS` 本身也不是新事物。在这里，复杂的样式系统提出了很高的要求，对此有两种应对方案。一方面，开发了像 `LESS` 和 `SASS` 这样的预处理器，它们定义了动态 `CSS`，并为现代浏览器做好了准备。

## HTML 基础

本节介绍 `HTML` 的基础知识，包括一个非常简短的历史概述。

### HTML 历史

`HTML` 标准是 `W3C`（万维网联盟）与 `WHATWG`（Web 超文本应用程序技术工作组）合作的产物。工作组的原则是：

- 标准是 `HTML` + `CSS` + `DOM` + `JavaScript`

- 无插件（无 `Java`、无 `Flash`、无 `Silverlight`，什么都没有！）

- 更多标记，不突兀，更少直接脚本

- 设备无关性

![A434759_1_En_3_Figa_HTML.jpg](img/A434759_1_En_3_Figa_HTML.jpg) 你自己的实现应遵循这些原则！

**表 3-1. HTML 版本历史**

| 版本 | 年份 |
| --- | --- |
| `HTML` | 1991 |
| `HTML+` | 1993 |
| `HTML2` | 1995 |
| `HTML3.2` | 1997 |
| `HTML4.01` | 1999 |
| `XHTML1.1` | 2001 |
| `WHATWG` | 2004 |
| `WHATWG` 与 `W3C` 合作 | 2006 |
| `HTML5` | 2012 |
| `XHTML5` | 2013 |
| `HTML5.2` | 2015 - 2016 |

![A434759_1_En_3_Fig1_HTML.jpg](img/A434759_1_En_3_Fig1_HTML.jpg)

图 3-1. 官方 `HTML5` 标志

## 用于 HTML 的 XML 基础

尽管本章的主题是 `HTML`，但你应该了解 `XML` 文档的基本结构。这两种标准使用相同的理念，并被称为标记语言。这个术语就是 `ML`（标记语言）的由来。与编程语言相反，标记语言用于描述内容。这里仅讨论最必要的特性。

### 标记

所有在 `XML` 中定义其结构的标签组都称为标记：

- 起始标签：`<startTag>`
- 结束标签：`</endTag>`
- 空元素：`<EmptyElement />`
- 实体引用：`&amp;`
- 字符引用：`&x0f;`
- 注释：`<!-- Comment -->`
- `CDATA` 范围限定符：`<![CDATA[ no XML ]]>`
- 文档类型声明：`<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">`
- 处理指令：`<? include ("datei.php") ?>`
- `XML` 声明：`<?xml version="1.0"?>`
- 文本声明：`<?xml encoding="utf-8" ?>`

其余均为文本。三个特殊字符控制着标记：

- `&gt;` 代表 `<`
- `&lt;` 代表 `>`
- `&amp;` 代表 `&`

对于属性值和引号，还增加了两个实体：

- `&quot;` 代表 `"`
- `&apos;` 代表 `'`

`CDATA` 范围代表一个特殊功能。在这些范围内，常规规则被废除，且特殊指示不得进行编码：

```
 ]]>
```

### XML 文档的结构与特性

`XML` 文档结构遵循严格的规则。这些规则使得自动化处理系统能够全面执行。另一方面，其应用应尽可能通用，正如“可扩展标记语言”这一名称所暗示的。

#### 规范性

这些规则允许处理程序在无需了解语言语法的情况下，检查文档的规范性。“规范性”一词意为“格式良好的”，是标记语言的基本特征。如果文档满足以下特性，则被视为规范：

- 所有标签在语法上都是正确的。所有起始标签都有对应的结束标签，且需区分大小写（`<tag></Tag>` 是不允许的）。每个开始标签都必须有一个结束标签（`<tag></tag>`）。或者，一个标签可以直接闭合（`<tag/>`）。

- 所有属性在语法上都是正确的。属性参数必须始终放在引号内（`<tag attr="param">`）。此外，不允许使用无参数的缩写属性。`HTML` 标签 `<hr noshade>` 在 `XHTML`（`XML` 中对应的 `HTML`）中应写为：`<hr noshade="noshade"/>`。

- 正确的嵌套是必要的。标签必须正确互锁。以下代码是错误的：`<b><i></b></i>`。相反，它必须写成：`<b><i></i></b>`。

#### 验证

在第二个处理步骤中，自然需要检查语法。这涉及允许的标签及其可能适用的属性。这一步称为验证。文档在处理前必须可被识别为有效。验证自然需要存在一个规范，解析器可以从中推导出有效性，并且有几种方法可以实现。

### 处理

在处理数据时，存在不同的策略。其中一种将文档表示为层次结构中的对象模型。错误互锁的标签不允许表示为层次结构。层次结构最简单的方式是表示为树状结构。

### “标记”一词

`HTML`、`XML` 和 `XHTML` 都是标记语言，它们都基于 `SGML`。`SGML` 代表标准通用标记语言，于 1986 年开发。`HTML` 和 `XML` 直接源于 `SGML`。`XML` 比 `SGML` 更严格，并作为 `XHTML` 的基础。`XHTML` 与 `HTML` 相同，只是拼写基于 `XML`（参见图 3-2）。

![A434759_1_En_3_Fig2_HTML.jpg](img/A434759_1_En_3_Fig2_HTML.jpg)

图 3-2. 基本标准的发展

空元素是一个特性，但并非必需。

### 空元素

空元素没有内容。它们会产生一个版本，具有标准行为，并且在某些情况下是可塑造的。

最著名的空元素有：

```
<br> <hr> <img> <input>
```

以下空元素在 `HTML` 中很少使用：

```
<area> <base> <col> <command> <embed> <keygen> <meta> <param> <source> <track> <wbr>
```

因此不允许写成 `<br></br>`。作为经典 `HTML` 的替代，`<br>` 始终可以与 `XHTML` 变体中的立即闭合标签一起使用：`<br/>`。到此为止，一切顺利。但为什么这是可能的呢？原因要追溯到很久以前的 `SGML`。`SGML` 中允许使用所谓的空结束标签（`NET`）。它是一种避免结束标签的缩写。使用 `NET`，你可以这样写：

```
<quote/Quoted text/
```

不使用 `NET`，它看起来如下：

```
<quote>Quoted text</quote>
```

无内容元素的简写版本称为 `<quote// (SHORTTAG NETENABL IMMEDNET)`，它对应于 `<quote></quote>`。

`HTML` 试图接管这一特性，并像 `XML` 一样正确关闭元素。这是因为在这种情况下，`<br/` 是错误的，而 `<br/>` 作为 `<br>>` 同样错误。这里的“正确”斜杠反而是错误。在实现过程中，浏览器开发者考虑到了这一点，并未采用 `SGML` 的典型拼写。在这种情况下，`HTML` 更倾向于 `XML`。在 `HTML5` 中，这在理论上仍被允许，但 `SGML` 拼写被明确禁止。

`XML`（以及 `XHTML`）旨在完全避免这种语法带来的问题。为了实现空元素，使用了一种特殊的拼写：`<b/>`。斜杠在结尾处回归，现在它正确地放置在 `<` 和 `>` 分隔符之间。

### 有效性

`HTML` 的有效性来自于标签的正确构造。一个元素被视为一个标签，并遵守某些规则：

- 必须以 `<` 指示符开头。
- 其后必须直接跟上元素名称（`<name>`）。
- 接着是属性，这些属性始终由空格分隔（这是可选的）。
- 如果元素为空，则以 `/>` 闭合，否则以 `>` 闭合。

![A434759_1_En_3_Figb_HTML.jpg](img/A434759_1_En_3_Figb_HTML.jpg) 特别是在 `HTML5` 中，闭合 `/>` 标签结构是可选的。`HTML5` 规范明确定义了哪些元素有内容，哪些没有。

### 正确性

如果你还记得，XHTML 实际上是更好的选择。它有更多规则和更多检查，因此更偏向于使用 `<br/>` 拼写（从更好的意义上讲）。不幸的是，这已不再正确。HTML5 非常明确地定义了空元素，并指出哪些元素不能用斜杠闭合。使用这种拼写，并不能保证生成有效的 XHTML，因为这还涉及更多方面（XML 头部字段、属性等）。因此，这完全毫无意义，并使文档的查看更加困难。如果你看到一个片段，会形成一种印象，即它涉及的是 XHTML。然而，事实并非如此，并会引发一连串不幸的错误。不了解 HTML 的开发人员可能会对其他网站上看似未闭合的特定标签感到困惑。此外，这里必须说明，能够访问 HTML 源代码的人应该自学，而不是依赖基于粗略措施的受保护基础。

早期，人们使用 XML 是因为编辑器能更好地处理它。当前的开发环境如 `Visual Studio` 对 HTML 的掌握已相当不错，不再需要额外的辅导。

#### 特殊情况

实际上，只有一个正确的特殊情况：`<script></script>`。所有其他情况充其量只是令人烦恼。

如果 script 标签仅引用一个脚本文件，它可以为空。然而，此时它不能缩短。因此，以下写法是正确的：

```
<script src="script.js"></script>
```

市场上所有其他浏览器都一致忽略短拼写：

```
<script src="script.js"/>
```

原因是 XHTML 规范。这里指定了一个模式，即元素不能为空。这是合乎逻辑的，因为你可以在标签内部直接编写脚本代码。

## 站点结构

清单 3-1 展示了一个完整 HTML 站点的基本结构。

```html
<html>
  <head>
    <title>Name</title>
  </head>
  <body>
    <h1>Inhalt</h1>
  </body>
</html>
```

`<body>` 标签表示内容区域，`<head>` 标签是控制块。HTML 站点可以被视为文档对象模型（DOM）。

文档对象模型（DOM）是用于访问 HTML 或 XML 文档的接口规范。

在浏览器中，DOM 通过 `JavaScript API` 供你使用。内容区域，即 `<body>` 标签，作为 `document` 对象工作。

### 文档类型

每个文档都必须以文档类型信息开头。浏览器通过文档类型声明（`Doctype`）识别 HTML 文档的类型。

```html
<!DOCTYPE html>
```

`<head>` 元素是必需元素，包含关于 HTML body 之后文档的信息。参见清单 3-2。

```html
<head>
  <meta charset="UTF-8">
  <title>Meine erste HTML5-Seite</title>
</head>
```

### 编码

你应始终明确指定所需的编码。`UTF-8` 是最重要的标准，因为它包含所有特殊字符和亚洲字符。

例如，在旧版 HTML 文档中，你必须将变音符号写成 `ü`、`ä` 等才能正确显示。这些所谓的实体字符已不再是必需，除非你（出于某种原因）无法使用 `UTF-8`。

为了防止网页在手机上以非常小的格式显示，你可以使用 `<meta name="viewport"...>` 来指示缩放，使站点适应视口。这种表示控制及其相关的文档特性将在关于 CSS 的第 4 章中详细讨论。

其他元信息，如 `author`、`keywords` 和 `description`，会被 `Google` 等搜索引擎自动忽略，可以省略。

`<title>` 在浏览器或标签页中显示文件名，因此应具有描述性。考虑一个单页应用，它可以借助 `AngularJS` 实现，并跨多个页面使用。

### HTML5 站点结构

清单 3-3 展示了页面的典型 HTML5 编码。

```html
<!DOCTYPE html>
<html lang="de">
  <head>
    <meta charset="UTF-8">
    <title>HTML5-Seite mit Grundstruktur</title>
  </head>
  <body>
    <header>
      <h1>My Company</h1>
    </header>
    <nav>
      <a href="#">Kontakt</a>
    </nav>
    <footer>&copy; 2016 by Joerg Krause</footer>
  </body>
</html>
```

`<body>` 是网页的可见区域。大多数网页都有一个所谓的页眉，出现在正文之前，通常包含 Logo、标题和导航元素。

此外，还有一个名为 `<footer>` 的元素，它应包含联系方式、版权声明、版本说明，可能还有站点地图。虽然其名称暗示它位于内容下方，但这并非必须。这是一个语义元素，而非布局规定。

```html
<nav>
  <a href="#">Heading</a>
  <ul>
    <li><a href="#">Wiki</a></li>
    <li><a href="#">Blog</a></li>
    <li><a href="#">Forum</a></li>
  </ul>
</nav>
```

导航被包裹在新的 `<nav>` 元素中，该元素也可用于次级导航。

考虑将导航放在文档末尾。然后你可以通过绝对定位将其置于页眉中，从而在移动设备上获得良好的显示效果。

如果将导航放在文档内容之前，你可以使用 `<main role="Main">` 标签标记内容，以便屏幕阅读器直接跳转到页面内容。

```html
<body>
  <header>
    <h1>HTML5 Page with Base Structure</h1>
  </header>
  <nav>...</nav>
  <main>
    <article>
      <h1>Title</h1>
      <section>
        <h2>Heading</h2>
        <p>This is my first HTML5 page</p>
        <p>... more content</p>
      </section>
    </article>
  </main>
  <aside>
    <nav>
      <h2>More links</h2>
      <ul>
        <li><a href="#">Wiki</a></li>
        <li><a href="#">Blog</a></li>
        <li><a href="#">Forum</a></li>
      </ul>
    </nav>
  </aside>
</body>
```

侧边栏或边注在 HTML5 中用 `<aside>` 元素表示。侧边栏放置在哪里（右侧、左侧或下方）并不重要，因为你稍后将通过特定的 CSS 特性来确定其位置。`<aside>` 块包含与网页内容相关的信息，但它们本身不自动成为网页内容的一部分。这同样是一个语义元素。

```html
<body>
  <header>...</header>
  <nav>...</nav>
  <main>
    <article>
      <header>
        <h1>Title</h1>
      </header>
      <section>
        <h2>Heading</h2>
        <p>This is my first HTML5 page</p>
        <p>... more content</p>
      </section>
      <footer>
        <p>Contact</p>
      </footer>
    </article>
    <nav>
      <ul>
        <li><a href="#">Wiki</a></li>
        <li><a href="#">Blog</a></li>
        <li><a href="#">Forum</a></li>
      </ul>
    </nav>
  </main>
  <aside>
    <nav>
      <ul>
        <li><a href="#">Wiki</a></li>
        <li><a href="#">Blog</a></li>
        <li><a href="#">Forum</a></li>
      </ul>
    </nav>
  </aside>
</body>
```

为了区分内容区域，有三个元素：

*   `<main>`：站点的主要内容。
*   `<article>`：一篇包含标题（可能还包括一些自包含的区块，以及页眉和页脚）的文章。
*   `<section>`：一个像章节一样的区块，或是一系列……

如果一段内容已经完结，使用 `<article>`。如果有多个相似的块，使用 `<section>`。

本章示例中的实际内容并不重要。重要的是结构。

## 页面元素

HTML 站点的内容包括文本、文本元素以及图片和视频等外部资源。

本节仅为初学者提供一个紧凑的功能概览，以便为后续内容做铺垫。如果你有疑问并需要更多指导，建议查阅完整的文档。W3Schools 网站 [`http://www.w3schools.com/`](http://www.w3schools.com/) 是一个很好的起点。

### 文本元素

在文本结构下，所有元素都被归纳总结，这反映了网页文本的结构。例如，标题或文本说明。

-   `<h1>` … `<h6>`：六个层级标题
-   `<p>`：文本段落
-   `<pre>`：预格式化文本
-   `<blockquote>`：引用块
-   `<figure>`：图形附加内容，如图表、代码示例和照片
-   `<figcaption>`：对 `<figure>` 元素内容的描述
-   `<hr>`：主题分隔，一条水平线
-   `<ol>`：有序列表（带数字/字母）
-   `<ul>`：无序列表（带列举符号）
-   `<li>`：与 `<ol>` 和/或 `<ul>` 配合创建列表的元素
-   `<dl>`：定义列表
-   `<dt>`：描述列表中描述的术语
-   `<dd>`：对 `<dt>` 的更详细说明；定义数据
-   `<div>`：无语义含义的分组元素

所有这些元素都是块级元素，因此它们无需额外处理便会单独占据一行。以下元素属于块级元素范畴的自由范围。

# 标题 (h1 … h6)

标题（`h` = heading）始终以粗体显示，并通过不同大小加以区分，如图 3-3 所示。

![A434759_1_En_3_Fig3_HTML.jpg](img/A434759_1_En_3_Fig3_HTML.jpg)

图 3-3. 各种标题

```
1   Here we go
2   Headings are not nested
```

## 段落 (p)

段落（`p` = paragraph）是文本块。

```
1   A paragraph.
```

## 预格式化 (pre)

通常，当渲染器检测到多余空白时（只渲染一个空白），会忽略所有其他空格和换行符。但如果需要保留这些空白，可以使用预格式化（`pre` = preformatted）标签。

## blockquote 标签

引用块会以块的形式嵌入并格式化。

## figure 和 figcaption 标签

这是图形的通用形式。用于图表、代码示例、照片等。`<figcaption>` 描述图像或 `<figure>` 元素的内容。

```
4      The Author
```

## hr 标签

这是一个主题分隔，一条水平线。

## ol 和 li 标签

这些标签创建有序列表（`ol` = ordered list，带数字/字母）。列表的每个元素基于 `<li>` 标签（列表项）。列表可以嵌套。

## ul 和 li 标签

这些标签格式化无序列表（`ul` = unordered list，带列举符号）。列表的每个元素基于 `<li>` 标签（无序项）。列表可以嵌套。

```
2     HTML
3     CSS
4     JavaScript
```

## dl, dt 和 dd 标签

描述列表（`DL` = description list）包含两个元素——术语（`dt` = definition term）和术语的定义（`dd` = definition data）。

## div 标签

这是一个没有任何语义含义的分组元素。

# 文本流

流式文本中的元素如同行内的字母，仅在其自身区域内推开后续元素。

- `<a>`：带有 `name` 属性的引用目标
- `<b>`、`<em>`、`<i>`、`<kbd>`、`<mark>`、`<s>`、`<small>`、`<strong>`、`<sub>`、`<sup>` 和 `<u>`：格式，如粗体、斜体、标记、上标和下标。
- `<cite>`、`<q>`：引用
- `<dfn>`、`<abbr>`：定义和缩写
- `<code>`、`<var>` 和 `<samp>`：语义强调
- `<time>`：时间或日期
- `<ruby>`、`<rt>` 和 `<rp>`：亚洲字符的补充信息
- `<bdi>` 和 `<bdo>`：临时改变文本方向。
- `<br>` 和 `<wbr>`：换行
- `<del>` 和 `<ins>`：弱语义含义的变更标记
- `<span>`：无语义含义的分组元素

# 表格

以下标签将信息格式化为表格形式：

- `<table>`：表格元素
- `<caption>`：表格外的标题
- `<col>` 和 `<colgroup>`：列定义
- `<thead>`、`<tbody>` 和 `<tfoot>`：区域定义（表头、表体和表尾）
- `<tr>`：行
- `<th>`、`<td>`：行中的表头元素和/或行中的数据元素

```
4         Month
5         Revenues

10          Total
11          $ 180

16          January
17          $ 100

20          February
21          $ 210
```

# 多媒体和图形

以下标签在网页上格式化多媒体和图形：

- `<img>` 和 `<picture>`：通用图片和/或带有媒体查询的图片替代源（见第 4 章）
- `<canvas>`：用于脚本驱动图形的 2D 显示表面
- `<svg>`：用于矢量图形的显示表面
- `<math>`：数学公式区域
- `<iframe>`、`<embed>`、`<object>` 和 `<param>`：嵌入的数据和网站
- `<audio>`、`<video>`、`<source>` 和 `<track>`：嵌入的媒体及其元素

```
4    var canvas = document.getElementById("myCanvas");
5    var ctx = canvas.getContext("2d");
6    ctx.fillStyle = "#FF0000";
7    ctx.fillRect(0, 0, 80, 80);
```

# 表单

以下标签格式化在表单中呈现的信息：

- `<form>`：带有提交引用的表单
- `<fieldset>` 和 `<legend>`：表单中的分区（组）
- `<label>`：字段标识符
- `<datalist>`：组合框的列表
- `<input>`：通用输入字段
- `<button>`：按钮
- `<select>`、`<optgroup>` 和 `<option>`：下拉菜单或框
- `<textarea>`：多行文本输入框
- `<keygen>`：密钥生成器（仅 Chrome/Firefox）
- `<output>`、`<progress>` 和 `<meter>`：用于值和/或测量值的各种输出格式

![A434759_1_En_3_Fig4_HTML.jpg](img/A434759_1_En_3_Fig4_HTML.jpg)

图 3-4. 带有数据列表的组合框

```
9        ...
```

# 脚本

- `<script></script>`：加载脚本或直接使用

此标签始终需要闭合标签，即使它没有任何内容。这是因为解析器只查找闭合标签，因为内容被当作文本处理，并且可能包含脚本中的任何“类似标签”的部分。因此解析器无法将其视为 HTML 中的常规结构。

# 交互元素

以下标签用于交互元素：

- `<details>` 和 `<summary>`：内容说明
- `<dialog>`：
- `<menu>`、`<menuitem>` 和 `<command>`：

# 通用属性

通用属性在其出现的所有元素中具有固定的含义。然而，在通用属性可能出现的元素方面存在偏差。通用属性可以出现在 `<body>` 元素内，因此它们可以出现在大多数元素中。元素的实际可用性需要参考 HTML 手册。通用属性有：

- `id`
- `class`
- `accesskey`
- `contextmenu`
- `contenteditable`
- `data--属性`
- `itemprop--微数据`

## id 属性

`id` 属性标识文档中的一个元素。它主要用作站点内链接的目标、CSS 选择器中的标识符或 JavaScript 的标识符。`id` 属性的内容在文档中必须是唯一的。

`id` 的名称必须以字母开头，并且可以包含任意数量的其他字符（来自 `[A-Za-z0-9_:-]`）。除 `base`、`head`、`HTML`、`meta`、`script`、`styles` 和 `headlines` 外，所有元素都允许使用。这些元素不可寻址，因为它们不是 DOM 的一部分或只能存在一次。

## `class` 属性

`class` 属性不能是一个不含空格的空字符串。该属性在除 `base`、`head`、`HTML`、`meta`、`script`、`styles` 和 `headlines` 之外的所有元素中均允许使用。`class` 属性将一个元素分配到一个或多个类中。类用于在标记中标记同质元素，目的是能够选择它们。这些元素不一定非得是同质的。

类通常用于 CSS 或作为 JavaScript 的选择器。其他流程可以基于该类来识别此类元素。

![A434759_1_En_3_Figi_HTML.jpg](img/A434759_1_En_3_Figi_HTML.jpg) 滥用 Class

很多时候，类被用作选择元素的通用工具。然而，其使用应仅限于样式模板；也就是说，它们应为 CSS 的选择服务。如果你需要通用选择器，HTML5 中的 `data` 属性更适合这项工作。

清单 3-7 中的示例展示了类是如何被使用的。你可以在第 4 章中了解关于 CSS 的详细信息。

```
```
3     .warning {
4       color: red;
5     }
6     p.warning {
7       border: 1px solid red;
8       background-color: peachpuff;
9     }
```

13     Warning

15     Read more books!

17     Attention: Learn HTML!

Listing 3-7.
Site with Styles
```

该示例将所有带有文本颜色为 `red` 的元素分类。带有 `class warning` 的段落额外添加了红色边框和杏色背景。

#### `accesskey` 属性

使用 `accesskey`，你可以在键盘上设置组合键，用户按下这些组合键即可直接启动元素。它在每个浏览器中的实现方式都不同。同样，快捷键也可能已被浏览器菜单占用。

`accesskey` 属性还有更多缺点。这些问题包括其他功能或网络内容键盘操作的概念，以及缺乏链接分配的标准化。关于哪个键盘快捷键应该用于哪个功能、链接等，并没有普遍接受的约定。这些“标准”在专家之间不断地被讨论，并且 `accesskey` 属性的概念在 HTML 中并不实用。尽管如此，未来 HTML 规范中的快捷键概念仍需要考虑。

#### `contenteditable` 属性

`contenteditable` 属性指定你是否可以编辑元素的内容（进行更改）。可能的值为 `true` 或 `false`（后者是标准值）。

```
2     The heading might be changed.
3     This para can be changed.
```

`section` 元素拥有值为 `true` 的通用属性 `contenteditable`。由于元素 `<h2>` 和 `<p>` 没有设置该属性，因此编辑功能未被激活。

#### `contextmenu` 属性

`contextmenu` 属性指定你是否可以使用鼠标右键打开上下文菜单。

```
4         \
```

![A434759_1_En_3_Figj_HTML.jpg](img/A434759_1_En_3_Figj_HTML.jpg) 支持

目前，`contextmenu` 属性仅适用于 Edge 和 Mozilla Firefox。Chrome 和 Safari 都未采用此过程。

#### `dir` 属性

`dir` 属性定义了文档内的书写方向。希伯来语和阿拉伯语等语言是从右向左书写的。然而，在 Unicode 系统中，书写方向的信息已经存在。如果必须控制元素的书写方向，请使用此元素。CSS 有额外的方法来检查书写方向。

```
1    <q<
```

该值通过使用以下字符序列之一来设置：`ltr` 或 `rtl`（从左到右或从右到左）。

该属性在除 `applet`、`base`、`basefont`、`br`、`frame`、`frame set`、`HR`、`iframe`、`param` 和 `script` 之外的所有元素中均允许使用。

#### `draggable` 属性

`draggable` 属性决定一个元素是否可以通过拖放 API 进行拖动。

- `true`：该元素可以被拖动和移动

- `false`：该元素不能被拖动和移动

#### `dropzone` 属性

`dropzone` 属性指定当一个元素通过拖放被拉动时，它是否可以被移动、复制或链接。

#### `hidden` 属性

`hidden` 属性表示一个元素不再相关，因此被隐藏。你绝不应该使用 `hidden` 属性来隐藏内容，因为用户可以轻松地从源代码中查看文本。

![A434759_1_En_3_Figk_HTML.jpg](img/A434759_1_En_3_Figk_HTML.jpg) 无保护！

使用 `hidden` 属性并不能为你的数据提供任何真正的保护。数据在网站的源文本中是可见的，在大多数浏览器中都可以轻松访问。

#### `lang` 属性

`lang` 属性设置（[`https://w`](http://www.iana.org/)`ww.`[`iana.or`](http://www.iana.org/)`g/)`）特定的语言设置，并固定后续元素的内容。该属性也应在根元素（`HTML`）中为单语言文档定义，并在多语言文档中，从语言发生变化的位置开始的每个元素中定义。

```

```

内容是 IANA 语言快捷方式。该属性在除 `applet`、`base`、`basefont`、`br`、`frame`、`frame set`、`HR`、`iframe`、`meta`、`param` 和 `script` 之外的所有元素中均允许使用。

始终在 HTML 标签中使用语言属性，以指明站点上文本的语言。对于以 XML 形式提供的站点，请改用 `xml:lang` 属性。

#### `spellcheck` 属性

`spellcheck` 属性指定浏览器的内置拼写检查器是否应被激活。该值可以是 `true` 或 `false`。你可以在以下元素中使用此属性：`inputs` 和 `textarea`。

![A434759_1_En_3_Figl_HTML.jpg](img/A434759_1_En_3_Figl_HTML.jpg) 拼写检查器

拼写检查器使用浏览器的“自然”语言。这通常取决于操作系统。对于使用双语的部分用户来说，这可能会很烦人。通常关闭它会很有帮助。如果编辑器字段有拼写检查器，那么它确实应该被使用，并且你应该寻找一个具有可编程功能的商业组件。

#### `style` 属性

`style` 属性的内容是 CSS 代码。通常你将 CSS 写在你自己的 CSS 文件中。但出于某些目的，直接在元素中记录样式规则是有意义的，例如，如果地图上放置了许多图片，并且要确定的位置直接就是它们应该所在的位置。有些人称此为内联样式。与记录的其他变体相比，这可能有限制性。伪属性定义和媒体上下文是不可能的。你应该只在合理的例外情况下使用 `style` 属性。

```

```

此属性允许用于除 `base`、`basefont`、`head`、`HTML`、`meta`、`param`、`script`、`styles` 和 `headlines` 之外的所有元素。

#### `tabindex` 属性

`tabindex` 属性使得可以借助 Tab 键来启动 HTML 文件中的任意元素。使用键盘的操作补充了 `accesskey` 属性，但它在存在键盘的情况下要健壮得多，并且得到全球范围内的广泛支持。

#### title 属性

`title` 属性用于描述一个元素。当用户将鼠标悬停在该元素上时，浏览器会显示描述性文本。这被称为工具提示（tool hint）。通常用于链接注释、为图片提供附加信息或解释缩略语。应在上级元素上经济地使用该属性。

那些无法从 `href` 属性直接看出的附加信息，会显示在 `title` 属性中。

```
1   IPCC
```

缩略语通过 `title` 属性进行描述。

该属性允许用于除以下元素之外的所有元素：`basefont`, `head`, `HTML`, `meta`, `param`, `script`, `styles` 及 `headlines`。

![A434759_1_En_3_Figm_HTML.jpg](img/A434759_1_En_3_Figm_HTML.jpg) 浏览器行为

浏览器对 `title` 属性等内容的表现形式各不相同。Firefox 只显示一行。而 Internet Explorer 在必要时则会显示一个多行文本框。应避免使用过长的文本和激进的风格变化。它们可能会显得突出，并需要借助 CSS 内容和属性进行辅助处理。