
![](img/978-1-4842-6324-2_CoverFigure.jpg)

`ISBN 978-1-4842-6323-5` e-`ISBN 978-1-4842-6324-2` [`doi.org/10.1007/978-1-4842-6324-2`](https://doi.org/10.1007/978-1-4842-6324-2) © Carleton DiLeo, Peter Cooper 2021. 本作品受版权保护。出版社保留所有权利，涉及材料全部或部分的任何权益，特别是翻译、重印、重用插图、朗诵、广播、微缩胶片复制或其他任何物理形式的复制，以及传输或信息存储与检索、电子改编、计算机软件，或现在已知或未来开发的类似或不同方法。在本出版物中使用通用描述性名称、注册商标名称、商标、服务标志等，即使未作明确声明，也不意味着此类名称不受相关保护性法律和法规的约束，因此可自由使用。出版社、作者及编辑假定本书中的建议和信息在出版之日是真实准确的。出版社、作者及编辑对本书所载材料或可能存在的任何错误或遗漏不提供任何明示或暗示的担保。出版社对于已出版地图和机构归属中的管辖权主张保持中立立场。本书全球图书贸易由 Apress Media, LLC 分销，地址：1 New York Plaza, New York, NY 10004, U.S.A. 电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

*致 Laura、Penny 和 Imogen*

*——Peter*

*致 Jennifer 和我的父母*

*——Carleton*

## 前言

![../images/340896_4_En_BookFrontmatter_Figb_HTML.jpg](img/340896_4_En_BookFrontmatter_Figb_HTML.jpg)

![../images/340896_4_En_BookFrontmatter_Figc_HTML.jpg](img/340896_4_En_BookFrontmatter_Figc_HTML.jpg)

![../images/340896_4_En_BookFrontmatter_Figd_HTML.jpg](img/340896_4_En_BookFrontmatter_Figd_HTML.jpg)

> why the lucky stiff

## 引言

> *我希望在编程时尽量减少挫败感，因此我想在编程中付出最少的努力。这是我设计 Ruby 的主要目标。我希望自己编程时能乐在其中。*
> 
> > —Yukihiro Matsumoto (Matz)，Ruby 创始人

> *Ruby 是一种“集大成者”的语言，它汇聚了其前辈语言中最优秀、最强大的编程特性。*
> 
> > —Jim White

> *Ruby 让我微笑。*
> 
> > —Amy Hoy (slash7.com)

Ruby 是一个有趣的玩具，同时它也是一门严肃的编程语言。Ruby 就像一位乐呵呵的叔叔，平日里在建筑工地踏实工作十二小时，但无论天气好坏，都能把孩子们逗得开开心心。对于成千上万的程序员来说，Ruby 已成为一位好朋友和一位值得信赖的仆人，并揭示了一种思考编程和软件开发的新方式。它很有趣，而且*确实管用*。

就像吉他一样，人们常说 Ruby 是一门易学难精的语言。我同意这种说法，但有所保留。如果你还不会任何编程语言，Ruby 会让你惊讶地发现它非常易学。如果你已经熟悉 PHP、Python、C# 或 Golang 等语言，那么 Ruby 中的某些概念对你来说可能似曾相识，但 Ruby 采取的独特视角一开始可能会让你感到不适应。就像口语之间的差异一样，Ruby 与大多数其他编程语言的不同之处不仅在于语法，还在于文化、语法和习惯。事实上，Ruby 与 LISP 和 Smalltalk 这类更小众的语言有更多共通之处，而与 PHP 和 C# 这类更知名的语言反而差异更大。

尽管 Ruby 的根源可能与其他语言不同，但它在众多行业中都得到了广泛使用和尊重。以某种方式使用或支持 Ruby 的公司包括英特尔、微软、苹果和亚马逊等知名企业。Ruby on Rails 网络框架是一个使用 Ruby 作为基础语言开发网络应用的系统，它驱动着数百个大型网站。Ruby 也被用作命令提示符下的通用语言。语法学家、生物化学家、数据库管理员以及成千上万的其他专业人士和爱好者都使用 Ruby 来简化他们的工作。Ruby 是一门真正的国际化语言，拥有几乎无限的应用场景。

本书旨在同时满足编程新手和具有其他语言编程经验的读者。Ruby 的文化与其他语言迥然不同，因此本书的大部分内容对这两类读者都很有用。对于已经有经验的程序员可以跳过的较大部分，文中会加以说明。无论如何，我建议所有程序员至少快速浏览那些对他们来说可能显而易见的章节，因为 Ruby 与你以往接触的语言在某些方面存在令人惊讶的差异。

在阅读本书时，请准备好接受一些非正式的内容、一些古怪的例子以及大量的实用主义。Ruby 是一门极其实用的语言，不太注重形式，更关心开发的便捷性和有效的结果。有时，为了说明问题，我会向你展示如何在 Ruby 中采用“错误”的方式做事，但大多数时候，你将使用遵循“Ruby 方式”的代码。当我刚开始学习 Ruby 时，我主要通过示例来学习，对于像 Ruby 这样原创且富有习语特色的语言来说，这是为未来养成良好习惯的最简单方法。然而，条条大路通罗马，所以如果你认为本书中的某些代码可以用另一种更符合你思维方式的方式重写，那就试试看吧！

当你开始阅读本书时，请准备好以新的方式思考，并感到有动力为了乐趣和收益而开始编码。Ruby 已经帮助许多感到疲惫的开发者重新变得高效。无论你是编程新手，还是那些疲惫的程序员之一，你几乎一定会看到 Ruby 如何既能带给你乐趣，又能提高你的生产力。

最后，如果你接触过 JavaScript、PHP 或 Python 等其他现代脚本语言，你可能想在阅读第一章之前先跳到附录 A。该附录涵盖了 Ruby 与其他脚本语言的主要差异，这可能有助于你更轻松地阅读本书的前面章节。

祝你好运，希望你喜欢这本书。我们第一章见。

## 致谢

我想感谢我的父母 Ken 和 Margaret DiLeo，感谢他们在我很久以前开始踏上软件工程师之路时给予的支持。感谢我的密友 Jennifer Reyes、Joseph Guetierrez 以及他们的女儿 Madison Guetierrez，感谢你们成为我的倾听者，并在困难时期鼓励我继续前行。感谢我的合著者 Peter Cooper，以及我们的出版商 Apress。

最后，感谢阅读这本书的你们。我希望你们能像我一样，在深入探索广阔的软件开发世界时，找到同样的乐趣和满足感。

> —Carleton DiLeo

人们常说写作是一项孤独的任务，但只有当你真正写一本书时，才会意识到这个过程绝不能*是*孤独的。如果没有支持这本书的庞大团队给予我的帮助和鼓励，以及对我个人的支持，这本书是无法完成的。


## 致谢

我首先要感谢 Keir Thomas，他在 2005 年找到我，提出了编写一本 Ruby 书的想法。他给了我在书的范围和规格上极大的自由，并且是让这本书获得批准以及在早期阶段安排好一切的最关键一环。

Apress 的 Beth Christmas 和 Mark Powers 值得特别感谢，感谢他们在本书迄今为止三个版本编写过程中的项目管理和 reassurance。如果没有他们的时间表和保证一切按计划进行，我可能早已 nervous wreck。

Jonathan Gennick、Tim Fletcher、Peter Marklund、Alan Bradburne、Ronald Petty 和 Peter Szinek 值得高度赞扬，感谢他们在本书开发的各个阶段对本书章节进行了 seemingly endless 的阅读和重读。我还要赞扬 Susannah Davidson Pfalzer，她在编辑本书第一版时勤勉地修改了我的代词，删除了我过度使用的诸如 *however* 和 *therefore* 等词汇，使本书读起来不至于让人发疯。由于本书的第一版是我为 Apress 撰写的第一本书，我在很大程度上依赖 Susannah 对 Apress 惯例的深入了解。对于本书的第二版，我感谢 Damon Larson 出色地担任了同样的角色；对于第三版，感谢 Kezia Endsley。

自然，还要感谢所有与我直接合作编写本书的人，无论他们来自 Apress 还是独立人士——排名不分先后：Michelle Lowman、Laura Esterman、Candace English、Nancy Bell、Jason Gilmore、Lori Bring、Nancy Sixsmith 和"why the lucky stiff"。

除了本书本身，我还要感谢 Ruby 社区中的许多人，他们与我并肩工作，制作了我使用的工具，或者仅仅让 Ruby 语言更具吸引力——排名不分先后："why the lucky stiff"（ unforgettable foreword）、Yukihiro "Matz" Matsumoto、Zach Inglis、Satish Talim、Amy Hoy、Evan Weaver、Geoffrey Grosenbach、Obie Fernandez、Gregg Pollack、Jason Seifer、Damien Tanner、Chris Roos、Martin Sadler、Pat Eyler、Ian Ozsvald、Caius Durling、Jeremy Jarvis、Nic Williams、Shane Vitarana、Josh Catone、Ryan Tomayko、Karel Minarik、Jonathan Conway、Alex MacCaw、Benjamin Curtis、David Heinemeier Hansson，以及已故的 James Golick 和 Jim Weirich。我担心我遗漏了一些名字，特别是随着本书三个版本之间 Ruby 社区人口的激增，所以如果你从这个名单中缺失，我 humble apologize。

在我的个人生活中，也有许多人通过忍受我不规律的工作时间和烦人的习惯、以及询问关于本书的问题、给我提供食物或只是在那里与我交谈，给予了我极大的支持。在这方面，我要感谢——同样排名不分先后：Laura Cooper、Clive Cooper、Ann Cooper、David Sculley、Michael Wong、Dave Hunt、Chris Ueland、Ben Neumann、Rob Willie、Kristian Roebuck、Graham Craggs、Lorraine Craggs 和 Robert Smith。Laura Cooper 值得特别提及，因为她在本书写作期间不得不几乎 24 小时忍受我；她太棒了。

最后，有必要感谢 *你*，读者，感谢你选择购买这本书，因为如果没有人购买它，这些致谢和许多人在写作过程中的努力都将白费。谢谢！如果可能的话，我和 Apress 的所有优秀同事都会很高兴，如果你能在 Amazon.com、Amazon.co.uk 或你所在地区流行的任何在线书店上为本书发布一篇简短评论。阅读这些评论让我们的一天都变得美好！

> ——Peter Cooper

关于作者 关于技术审阅者

