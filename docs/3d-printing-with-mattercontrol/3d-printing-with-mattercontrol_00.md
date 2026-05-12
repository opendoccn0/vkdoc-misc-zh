
`![](img/A978-1-4842-1055-0_CoverFigure_HTML.jpg)`

`![A978-1-4842-1055-0_CoverFigure_HTML.jpg](img/A978-1-4842-1055-0_CoverFigure_HTML.jpg)`

琼·霍瓦特（Joan Horvath）与里奇·卡梅隆（Rich Cameron）

3D 打印 with MatterControl

`![A978-1-4842-1055-0_BookFrontmatter_Figa_HTML.png](img/A978-1-4842-1055-0_BookFrontmatter_Figa_HTML.png)`

作者在本文中提及的任何源代码或其他补充材料，读者均可在[`www.apress.com`](http://www.apress.com/)获取。如需了解如何查找本书源代码的详细信息，请访问[`www.apress.com/source-code/`](http://www.apress.com/source-code/)。

ISBN 978-1-4842-1056-7  
电子版 ISBN 978-1-4842-1055-0  
DOI 10.1007/978-1-4842-1055-0

© 2015 年，Apress 出版社

《3D 打印 with MatterControl》

常务董事：Welmoed Spahr  
首席编辑：Michelle Lowman  
开发编辑：James Markham  
编辑委员会：Steve Anglin, Mark Beckner, Gary Cornell, Louise Corrigan, Jim DeWolf, Jonathan Gennick, Jonathan Hassell, Robert Hutchinson, Michelle Lowman, James Markham, Susan McDermott, Matthew Moodie, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Gwenan Spearing, Matt Wade, Steve Weiss  
协调编辑：Kevin Walter  
文字编辑：Corbin Collins  
排版：SPi Global  
索引编制：SPi Global  
美工：SPi Global

如需了解翻译授权，请发送电子邮件至 `rights@apress.com`，或访问[`www.apress.com`](http://www.apress.com/)。

Apress 及 friends of ED 系列的图书可批量采购用于学术、企业或推广用途。大多数图书也提供电子版版本及授权。如需更多信息，请参阅我们的特别批量销售—电子书授权网页：[`www.apress.com/bulk-sales`](http://www.apress.com/bulk-sales)。

本作品受版权保护。出版商保留所有权利，包括但不限于全文或部分内容的翻译、重印、插图复用、朗诵、广播、微缩胶片或其他物理形式的复制、电子信息存储与检索、电子改编、计算机软件，以及现在已知或今后开发的类似或不同方法的权利。以下情况不受此法律限制：与评论或学术分析相关的简短摘录，或专门提供用于输入计算机系统并由购买者专享的资料。未经出版商所在地现行版权法许可，不得复制本出版物或其部分内容，且必须始终获得 Springer 的授权。可通过版权清算中心的 RightsLink 申请使用许可。违反相关版权法将面临起诉。

本书中可能出现商标名称、徽标和图像。我们并未在每个商标名称、徽标或图像出现处使用商标符号，而是仅以编辑方式使用这些名称、徽标和图像，以维护商标所有者权益，无意侵犯商标权。本出版物中使用的商品名称、商标、服务标志及类似术语，即使未被明确标识，也不应被视为对其是否受专有权利保护的表达。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑及出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书内容不作任何明示或暗示的保证。

本书由 Springer Science+Business Media New York 在全球图书贸易中分销，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问 `www.springeronline.com`。Apress Media, LLC 是一家加利福尼亚有限责任公司，其唯一成员（所有者）为 Springer Science + Business Media Finance Inc (SSBM Finance Inc)。SSBM Finance Inc 是一家特拉华州公司。

致 MatterHackers 团队，感谢你们对开源软件的信念

## 引言

过去一年，消费级 3D 打印领域发生了巨大变化。最初还停留在众筹初创企业的阶段，如今的打印机越来越像消费电子产品，而非爱好者套件。不幸的是，与任何成熟行业一样，标准在此过程中出现了分裂。许多一次性的专有系统正涌入市场。开源社区一直在抵制这一趋势。本书聚焦于 MatterControl——一款可用于操控众多符合开源标准的打印机的程序。

3D 打印的定义相当简单：通过逐层堆叠的方式创建物体，而非像用木块加工那样通过切削成型，或像注塑塑料零件那样通过注入模具成型。然而，让 3D 打印真正运行起来远非易事。3D 打印机的设计者可以采取两种基本方法之一。要么他们可以将系统专有化（使用仅限自身的软硬件）并严格控制生态系统，使用户无需（且往往无法）进行过多更改；要么他们可以接受复杂性，要求用户具备更高的技术水平。

本书主要面向后者。MatterControl 向用户隐藏了部分复杂性，但同时为支持它的打印机提供了灵活性。MatterControl 预装了一些打印机的设置，这使得上手使用这些打印机变得尤为简单。

本书旨在成为一本关于运行开源软件的消费级 3D 打印机的独立教程。更具体地说，它是一本针对 MatterControl 及其周围开源 3D 打印软硬件生态系统的“手册增强版”。我们借鉴了之前出版的《精通 3D 打印》(Apress, 2014) 中的部分材料。那本书大部分内容避免了截图和分步说明，因为在其撰写时（大约比本书早一年），大多数软件界面变化太快，不适合纳入传统书籍。随着行业及其软件的成熟，现在有可能创建更具体的分步指南来指导使用特定软件。当然，细节可能会变化，功能也可能会新增。当你读到本书时，MatterControl 可能已经有所进化，但基础功能已经稳固。本书主要关注软件；如果你对硬件及后处理也更感兴趣，不妨也考虑购入《精通 3D 打印》一书。

本书可用作一学期的课程或大学继续教育证书系列课程的教材，内容涵盖 3D 打印及其应用，尤其适合关注 K-12 教育工作者的人群。它可以与针对工程、工业或产品设计方向学生的 3D 计算机辅助设计 (CAD) 软件深度课程搭配使用，也可以与计划从开源 RepRap 打印机起步、并准备为特定应用进行改造的团队配合使用。同样，本书也可与一本涵盖雕刻类 3D 建模程序的教材搭配，用于培养学生在 3D 动画或美术领域的技能。


[第 1 部分](http://dx.doi.org/10.1007/978-1-4842-1055-0_Part1)（第 1 章至第 3 章）介绍了这些打印机的历史背景，讨论了硬件的工作原理，并引入了`MatterControl`软件，包括如何下载并针对特定打印机进行配置。[第 2 部分](http://dx.doi.org/10.1007/978-1-4842-1055-0_Part2)（第 4 章至第 8 章）是关于使用 3D 打印机工作流程的详尽教程：开发 3D 模型，将其切片成打印机逐层创建的层，并实时控制打印机。本部分以特殊情况的讨论作结，例如打印中空物体。[第 3 部分](http://dx.doi.org/10.1007/978-1-4842-1055-0_Part3)（第 9 章至第 12 章）讲述如何让您的 3D 打印机投入工作，包括一些案例研究、课堂经验教训的讨论，以及通过后处理改善 3D 打印作品表面光洁度的方法。本部分还回顾了如何创建更大的项目以及故障排除。为充实全书，我们还准备了两个附录。附录 A 列出了`MatterControl`当前支持的 3D 打印机，附录 B 汇集了书中引用的所有链接，方便您集中查阅。

我们希望您喜欢本书，并希望它能引领您开启 3D 打印的众多冒险之旅。随着软件和硬件开始逐步成熟，我们深知您将能够以前所未有的方式进行发明和原型制作，也希望能以某种微小的方式，助您在这条道路上加速前行。

## 致谢

如果没有开源 3D 打印硬件和软件社区的贡献，消费级 3D 打印生态系统就不会以当前形式存在。特别是，本书是`MatterControl`软件众多开发者共同努力的成果。我们感谢`MatterHackers`团队的支持，尤其感谢`Lars Brubaker`、`Kevin Pope`和`Taylor Landry`在本书写作期间给予的支持。我们还要感谢`OpenSCAD`软件的主要开发者和维护者`Marius Kintel`及其合作者，本书中的许多物体模型都使用了他们的软件。制造者社区整体也给予了大力支持。“关于作者”部分中 Joan 和 Rich 的照片由`Ethan Etnyre`在圣马特奥创客嘉年华拍摄；我们感谢从大小创客活动中各位的作品中获得的所有灵感。

Apress 制作团队在大部分环节都让流程无缝衔接，并在出现问题时及时施以援手。我们与`Kevin Shea`、`Michelle Lowman`、`James Markham`、`Corbin Collins`及`Dhanish Kumar`直接打交道最多，但也同样感谢许多未曾谋面的幕后人员。

我们感谢洛杉矶 Windward 学校的教职员工和学生们给予的灵感，以及他们许多好创意的分享，特别感谢`Regina Rubio`、`Simon Huss`、`Lyn Hoge`、`Cynthia Beals`、`James Lubin`、`Geraldine Loveless`和`Julie Gunther`。我们还要感谢 Windward 学校七、八年级的学生们，他们向我们展示了课堂中可能发生的一切；他们一些作品的照片收录在第 10 章中。

最后，我们感谢家人们容忍我们无休止地头脑风暴，只为了寻求解释某个概念的最佳方式。同样，也感谢所有制造者社区的同事们，他们曾帮助我们思考问题，或提出一些悬而未决的问题，我们在此书中试图给出解答。



