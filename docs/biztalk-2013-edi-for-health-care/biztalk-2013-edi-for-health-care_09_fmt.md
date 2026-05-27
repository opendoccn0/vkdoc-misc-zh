# 数据映射 第 4 章

在各种与医疗保健相关的`EDI`格式中构造和解构数据是一项既需要分析能力又需要开发技能的任务。在索赔管理领域，有些专业人员专门处理以各种格式定义的数据，而作为`EDI`分析师的人员在初始的入站和出站`BizTalk`映射实现过程中将至关重要。

虽然可以查看实施指南并就如何映射数据做出明智的决定，但如果没有`EDI`分析师测试和审查数据，几乎不可能生成贸易合作伙伴能够使用的完全合规的文档。为了在开发过程早期提高生成合规`EDI`文档的机会，请务必执行以下步骤：

-   尽可能获取与你合作的特定贸易合作伙伴正在使用的实际`EDI`文档。实施指南适合作为参考，但作为开发人员，拥有实际文件的价值巨大。它可以让你将`BizTalk`中生成的内容与已知的有效格式进行并排比较。
-   在`837 专业`、`机构`和`牙科`格式以及`834 注册`、`维护`、`对账`和`生效`格式中，有多种填充数据的替代方法，并且通常会有特定于某个贸易合作伙伴的映射需求。准备好应对不同合作伙伴之间入站或出站映射方案可能大相径庭的情况。
-   不同的贸易合作伙伴对交付给他们的数据要求不同级别的验证。`BizTalk`官方支持`HIPAA`合规性验证的级别 1 和级别 2（尽管有争议认为级别 3 和级别 4 在非官方层面也已满足）。如果需要更高级别的合规性，你需要在`BizTalk`中创建级别 2 合规的文档，然后将最终文件（单个或批处理）交付给另一个执行更高级别验证的应用程序。
-   从头开始创建出站`834`或`837`文档的工作可能需要一名开发人员和一名`EDI`分析师。开发人员将专注于`BizTalk`映射的实现，而`EDI`分析师则需要与开发人员合作对数据进行单元测试。医疗保健`EDI`数据映射的测试部分，特别是在处理`837`格式时，所需的时间将与实际开发时间一样长。不要低估对此资源的需求——很少能找到一个人既能进行开发，又能对此类数据进行全面的分析和测试。
-   在某些情况下，最好分多个阶段进行映射。能够在一个映射中将源文档映射到目标`EDI`文档（或反之亦然）固然很好，但这并不总是能带来最简单或最易于维护的解决方案。在开发映射时，请考虑以后可能需要接手这些映射的人。他们能否理解你所做的工作并在需要时进行修改？在规划映射时，考虑如何简化逻辑，并确定创建多个分阶段转换数据的映射是否有助于简化开发。

本章的主题将介绍如何使用多种开发技术来处理`834`和`837`格式的映射（以及一般的映射解决方案）。虽然不可能演示如何完整地映射任何一种格式，但可以介绍一些关键的 foundational 信息，并且凭借一些耐心以及（理想情况下）与`EDI`分析师的合作，你将能够创建出架构良好且使用最合适映射技术的映射。

![image](img/sq.jpg) **注意** 在构建出站映射时，如果你对映射所依据的源数据具有控制权，请尽可能多地预先格式化数据（在源平面文件或数据库结果集中），这样当数据到达 BizTalk 映射时，所需额外映射的工作量就会尽可能少。映射越简单，解决方案的开发、测试和维护就越容易。

## BizTalk 映射技术

你需要熟练掌握多项技术，才能在 BizTalk 中拥有处理与 834 和 837 文档实现相关的复杂映射所需的工具。BizTalk Visual Studio 映射是开发的画布，但数据映射有多种选项。这些映射技术如下：

-   **`Functoid`**。有大量 `Functoid` 可供使用，并且可以在不使用外部脚本的情况下实现几乎所有 834 和 837 映射需求。然而，尝试在不使用外部脚本的情况下实现 837 映射是一个错误，会导致映射极其复杂。在许多场景下，尝试在不使用外部脚本的情况下支持与某些贸易伙伴集成的出站 834 生效和对账几乎是不可能的。
-   **内联 .NET 代码**。映射器中的 `Scripting` `Functoid` 支持多种脚本语言。你可以在这些脚本中完成相当多的工作，但对库的访问有限。在 `Scripting` `Functoid` 中只能使用那些对 `XLANG` 可用的库，而 `XLANG` 是完整 .NET 框架的一个子集。
-   **外部 .NET 程序集**。当你需要完整的 .NET 引擎和相关库的强大功能时，你需要开发一个包含可从映射中调用的方法的实际程序集。某些任务，例如与数据库的交互，通常最好在外部程序集中完成（而不是使用适配器）。
-   **内联 XSLT**。这是一项非常重要且不应被忽视或回避的技能。原本需要许多 `Functoid` 或复杂的外部 .NET 脚本才能完成的任务，可以快速使用 XSLT 完成。在处理更复杂文档时的一些映射问题，甚至不使用 XSLT 就无法解决。虽然学习这种脚本语言需要一些时间投入，但这是值得的。
-   **外部 XSLT**。大多数情况下，你将使用映射中可用的 `Functoid` 和映射选项来完成解决方案。在其他情况下，你可能希望直接调用外部 XSLT 文件来处理映射。
-   **SQL 存储过程**。在处理业务规则、数据级转换或查找时，你可能希望创建存储过程并在其中处理逻辑。从映射中通过外部 .NET 程序集调用存储过程是一种易于构建的架构，并且可以带来巨大的好处。

本章的其余部分将专门通过实际示例来展示映射技术。有了这些具体示例，你应该能够以清晰的实现方向，投入到 834 和 837 医疗保健映射的开发工作中。你将看到几个示例——包括映射到出站 837 的数据，以及从入站 834 和 837 映射过来的数据。第 9 章，“高级 834 映射”介绍了如何映射到出站 834 的高级形式。

## 映射到出站 837

每当发送出站数据时，都需要从内部数据结构映射到 837。第 3 章（“解决方案：发送 837P 数据”）中概述的解决方案讨论了如何从 SQL Server 存储过程创建内部数据结构。然而，源数据可以来自多种来源，例如平面文件、内部 837 文档以及各种数据库结构等。最终，你总是需要从源结构映射到目标 837 架构，并且无论实际数据源是什么，映射需求都是相似的。

## 使用外部 .NET 程序集格式化日期

837 文档中有大量日期字段需要填充。假设源数据由 SQL Server 生成，所有日期的格式都类似于 `2012-10-21T04:00:20.043`。目标日期字段（例如 `BHT04`）需要将此格式转换为 `20121021`。这种格式化必须应用于许多字段，并且每次都需要使用用于将 SQL 格式转换为 EDI 格式的代码。

实现方式有多种，包括使用标准 `Functoid`，但使用最少组件的最合适的解决方案是外部 .NET 程序集。如果使用标准 `Functoid`，你将需要按某种模式使用多个字符串 `Functoid`，并且此模式需要在映射中反复应用。使用外部 .NET 程序集，代码只需编写一次，然后在需要进行转换的地方放置一个 `Scripting` `Functoid` 即可。如果由于某种原因（例如源数据格式更改）需要更改转换逻辑，那么只需在一个地方（被引用的 DLL）进行更改，而不必在所有进行转换的地方进行更改（如果使用 `Functoid` 模式则会出现这种情况）。

为了使用外部 .NET 程序集构建此解决方案，请执行以下步骤。

### 使用外部 .NET 程序集进行映射

本练习将引导你完成调用外部程序集以将日期格式化为符合 EDI 的格式。

1.  创建一个 .NET 类库。将其命名空间设为 `Maps.Helper`，类名设为 `Helper`。
2.  创建一个名为 `FormatDate` 的方法，该方法有一个字符串格式的输入参数。编写代码以将源格式转换为目标 EDI 格式。此代码的示例如代码清单 4-1 所示。
3.  编译该程序集并在你的 Visual Studio 映射项目中引用它。
4.  在映射中，将一个 `Scripting` `Functoid` 拖放到映射表面。将输入从源文档的日期字段拖放到目标文档的日期字段上。
5.  打开 `Scripting` `Functoid` 并单击“脚本 `Functoid` 配置”选项卡。将脚本类型设置为 `外部程序集`，然后从下拉菜单中选择脚本程序集、类和方法。如果未显示你的程序集，请尝试关闭 Visual Studio 并重新打开。在某些情况下，你可能需要将 DLL 安装到全局程序集缓存 (GAC) 中（请参阅下一步）才能看到它。
6.  测试映射。这要求将程序集部署到 GAC。第 2 章，“解决方案：接收 837P 数据”讨论了如何通过 BizTalk 管理控制台部署程序集，这会将它们放入 GAC。

在 `BHT04` 字段上使用此 `Functoid` 的示例如图 4-1 所示。

![9781430266075_Fig04-01.jpg](img/9781430266075_Fig04-01.jpg)

图 4-1. 从映射调用外部程序集

**代码清单 4-1.** 格式化日期

```csharp
public string FormatDate(string dateString)
{
 if (string.IsNullOrEmpty(dateString) == false)
 {
  try
  {
   DateTime date = XmlConvert.ToDateTime(dateString,
    XmlDateTimeSerializationMode.Local);
   return date.ToString("yyyyMMdd");
  }
  catch
  {
   return string.Empty;
  }
 }
 else
 {
  return string.Empty;
 }
}
```

## 使用内联 XSLT 创建 HI 记录

837 文档包含一长串可填充的 HI 记录和代码节点。这些 HI 记录包括诊断代码、病情信息以及其他重复数据类型。本示例将探讨映射诊断代码的一种方案（在 837P BizTalk 架构中称为 `HI_HealthCareDiagnosisCode`）——使用内联 XSLT。内联 XSLT 会检查源数据，并根据现有内容创建目标数据 XML。假设诊断代码的源数据结构如图 图 4-2 所示，则可以使用代码清单 4-2 中的 XSLT 来填充图 4-3 所示映射中的目标 837 架构中的 `HI` 节点结构。请注意，包含内联 XSLT 的 `脚本` `Functoid` 没有任何输入。

![9781430266075_Fig04-02.jpg](img/9781430266075_Fig04-02.jpg)

图 4-2. 源数据中的诊断代码结构

**代码清单 4-2.** 用于创建诊断代码的内联 XSLT

```xml
<xsl:element name="ns0:HI_HealthCareDiagnosisCode">
  <xsl:for-each select="//*[local-name()='DiagnosisCode']">
    <xsl:if test="./@SequenceNumber = '1'">
      <xsl:element name="ns0:C022_HealthCareCodeInformation">
        <xsl:element name="C02201_DiagnosisTypeCode">BK</xsl:element>
        <xsl:element name="C02202_DiagnosisCode"><xsl:value-of
          select="translate(.,'.','')"/></xsl:element>
      </xsl:element>
    </xsl:if>
    <xsl:if test="./@SequenceNumber = '2'">
      <xsl:element name="ns0:C022_HealthCareCodeInformation_2">
        <xsl:element name="C02201_DiagnosisTypeCode">BF</xsl:element>
        <xsl:element name="C02202_DiagnosisCode"><xsl:value-of
          select="translate(.,'.','')"/></xsl:element>
      </xsl:element>
    </xsl:if>
    <xsl:if test="./@SequenceNumber = '3'">
      <xsl:element name="ns0:C022_HealthCareCodeInformation_3">
        <xsl:element name="C02201_DiagnosisTypeCode">BF</xsl:element>
        <xsl:element name="C02202_DiagnosisCode"><xsl:value-of
          select="translate(.,'.','')"/></xsl:element>
      </xsl:element>
    </xsl:if>
  </xsl:for-each>
</xsl:element>
```

![9781430266075_Fig04-03.jpg](img/9781430266075_Fig04-03.jpg)

图 4-3. 使用内联 XSLT 映射至 `HI_HealthCareDiagnosisCode`

XSLT 所做的是遍历源数据中所有可用的源诊断代码，并在 837 EDI 文档中创建与架构完全匹配的 XML 结构的目标代码。根据源代码的 `SequenceNumber`，在 EDI 文档中创建相应的目标代码。使用 XSLT 中的 `translate()` 方法在将源数据放入目标数据之前移除其中的句点。

内联 XSLT 在 BizTalk 映射中，尤其是在处理 837 数据时，非常有用。它提供了对解析和操作数据的必要控制级别。能够查看整个源数据，无论数据在整体层次结构和节点结构中处于何处，都允许构建所需的逻辑，而无需构建极其复杂的 `Functoid` 模式解决方案。

### 使用内联 XSLT 调用模板进行服务线路映射

在前一个示例中，您了解了不需要向 `脚本` `Functoid` 提供任何输入的内联 XSLT。内联 XSLT 可以在不引用任何内容的情况下解析源数据。但是，在某些情况下，您可能需要传递一个或多个参数。服务线路映射就是一个很好的例子，它可能非常复杂。您可能会决定，从 `TS837_2400_Loop` 往下的整个服务线路详情最好使用 XSLT 创建。在目前的情况下，源数据包含多个索赔，每个索赔包含一个或多个服务线路。为了成功映射目标循环，需要将源索赔数据的交易 ID 传递给内联 XSLT 调用模板，以便仅复制与映射中此时正在映射的特定索赔相关联的那些服务线路。

代码清单 4-3 中的代码展示了一个片段，说明如何传递参数以及如何创建目标架构中的服务线路。`TID` 参数从源传入。然后 `xsl:if` 检查该 `TID` 是否与当前数据的 `TID` 匹配（每个数据都有唯一的 ID）。如果匹配，则映射服务线路，否则忽略它，因为它属于其他索赔。

**代码清单 4-3.** 向内联 XSLT 调用模板代码传递参数

```xml
<xsl:template name="ServiceLine">
  <xsl:param name="TID" />
  <xsl:for-each select="//*[local-name()='ServiceLine']">
    <xsl:if test="../../../*/*[local-name()='TransactionID'] = $TID">
      <xsl:element name="ns0:TS837_2400_Loop">
        <xsl:element name="ns0:LX_ServiceLineNumber">
          <LX01_AssignedNumber>
            <xsl:number /> <!-- 将为该行创建编号，按顺序排列 -->
          </LX01_AssignedNumber>
        </xsl:element>
        . . . . . . .
      </xsl:element>
    </xsl:if>
  </xsl:for-each>
</xsl:template>
```

### 使用 Functoid 进行 HL 层级映射

当从包含层级关系的源文档创建出站 837 文档时，设置 `HL01` 和 `HL02` 值可能有点令人望而生畏。准确设置层级值的最佳方法是使用一个 `循环` `Functoid`（您可能已经用它来遍历所有源数据以获取目标数据）和两个 `脚本` `Functoid` 形状。假设 `循环` `Functoid` 已映射到您的目标 `TS837Q1_2000A_Loop`，则可以使用相同的两个 `Functoid` 设置目标文档中的所有 `HL` 层级节点。第一个 `Functoid` 设置 `HL01` 的值，第二个 `Functoid` 设置 `HL02` 的值。目标架构中的每个 `HL01` 都应将源指定为 `HL01` `Functoid`，每个 `HL02` 都应将源指定为 `HL02` `Functoid`。这意味着这两个 `Functoid` 都将有多个输出。两者都没有输入。相反，`HL01` `Functoid` 声明一个全局变量，该变量可供映射中的其他 `Functoid` 使用，而 `HL02` `Functoid` 可以访问此全局变量。

`HL01` `Functoid` 的代码如代码清单 4-4 所示，`HL02` `Functoid` 的代码如代码清单 4-5 所示。此代码作为内联 C# 添加到相应的 `Functoid` 中。图 4-4 显示了映射中的 `Functoid` 配置。

**代码清单 4-4.** `HL01` `Functoid`

```csharp
// 全局变量
int intHL01;

// 每当映射到 HL01 时执行此操作
public int getHL01()
{
  intHL01++;
  return intHL01;
}
```

**代码清单 4-5.** `HL02` `Functoid`

```csharp
// 引用在 HL01 脚本中设置并声明的全局变量
public int getHL02()
{
  return intHL01 - 1;
}
```

![9781430266075_Fig04-04.jpg](img/9781430266075_Fig04-04.jpg)

图 4-4. 映射 HL 段

## 从入站 837 进行映射

# 映射入站数据

将入站 837 报文映射为贵公司系统所需的平面文件或其他格式需要进行一些分析。您希望确保映射尽可能简单、高效且易于维护。这可能意味着您需要使用多个映射将映射过程拆分为逻辑步骤，而不是试图将所有内容强制塞入单一映射中。这也可能意味着您在映射中重度依赖 `XSLT`，并且不过度依赖标准 functoid。鉴于 837 格式的复杂性，最终得到一个完全不可用且无法支持的映射是极其容易的。您最不希望看到的结果就是得到一个像图 4-5 中那样的映射。

![9781430266075_Fig04-05.jpg](img/9781430266075_Fig04-05.jpg)

图 4-5. 一个无法支持且不可接受的入站 837P 数据映射

为了避免最终陷入图 4-5 所示的场景，请采取以下步骤：

- **规划你的架构** - 先不要急于开始开发。直接开始映射是容易且诱人的。你将进行的入站 837 映射中有 80% 是直接的，你会发现大部分实现都能快速推进。考虑到其规模，这 80% 的映射可能只需要几小时的工作。然后，当你开始处理最后的 20% 时，你会开始遇到非常难以克服的障碍，特别是如果你没有为支持这 20% 而构建好映射的其余部分。你会发现你构建的循环和映射的节点必须重写才能满足需求，最初几小时的工作现在变成了几天或几周。所以，简而言之，在开始开发之前规划好你的映射。
- **先从最复杂的节点开始**。评估映射中最复杂的方面是什么，并首先处理它。这将确保你以正确的方法进行开发，并且如果发现必须重新考虑你的方法，你也没有在其他映射上浪费大量时间。
- **使用 `XSLT`**。映射 837 的许多复杂性都可以通过使用 `XSLT` 来减少和简化，因此不计划在映射中广泛使用它将是一个错误。

映射所使用的技术已在之前关于出站映射的部分中概述，并且对于入站映射是相同的。以下是一些对你非常有用的入站数据映射示例。

## 使用多个映射处理单个映射案例

有时，使用多个映射来将单个入站 837 文档映射为内部格式至关重要。`ECSIF` 格式的案例已在第 2 章中提到。这种格式在本质上几乎与 837 一样复杂，并且包含了几乎所有相同的信息。与 837 一样，`ECSIF` 格式也是一种平面文件格式。为了使用两个映射，你需要三个架构。你无论如何都需要访问其中两个架构：与 837 匹配的架构和与 `ECSIF` 平面文件格式匹配的架构。第三个架构是一个中间架构，它是介于 837 和最终 `ECSIF` 之间的半结构化架构，其构建方式旨在辅助转换。

使用三个架构和两个映射将入站 837 映射为平面 `ECSIF` 文件结构的示例如下图所示。第一张图（图 4-6）展示了从 837P 结构到中间 `ECSIF` 架构的映射局部图。图 4-7 展示了中间结构与最终 `ECSIF` 平面文件结构之间的映射图。

![9781430266075_Fig04-06.jpg](img/9781430266075_Fig04-06.jpg)

图 4-6. 第一个映射 - 837P 到 `ECSIF` 中间结构

![9781430266075_Fig04-07.jpg](img/9781430266075_Fig04-07.jpg)

图 4-7. 第二个映射 - `ECSIF` 中间结构到 `ECSIF` 平面文件

当在单个映射需求中使用两个或更多映射时，你很可能希望引入一个业务流程。该业务流程允许你将映射一个接一个地堆叠起来。如果你只使用一个映射，则不需要业务流程，因为映射可以直接在端口上完成。图 4-8 展示了使用两个映射开发业务流程的模式。

![9781430266075_Fig04-08.jpg](img/9781430266075_Fig04-08.jpg)

图 4-8. 用于 `ECSIF` 转换的包含两个映射的业务流程

## 使用外部 `XSLT` 文件进行映射

本章前面有两个使用内联 `XSLT` 的示例，两者都可以与传统的映射结合使用。还有一种映射类型可以在映射内部无法管理时使用。这个选项是跳转到外部 `XSLT` 解决方案，并完全跳过 `BizTalk` 映射器。查看图 4-7 并注意其中没有显示任何映射。这是一个使用外部 `XSLT` 的映射示例。为了使用外部 `XSLT`，请执行以下步骤：

- 打开一个文本编辑器并创建你的 `XSLT`。一个可用作开发模板的 `XSLT` 文件示例如清单 4-6 所示。

> **注意：** 使用外部 `XSLT` 文件进行映射意味着你不必使用 `Visual Studio` 中的 `BizTalk` 映射器界面来测试你的映射。互联网上有许多免费工具，允许你指定一个源 XML 文档进行映射，以及一个要使用的 `XSLT` 文件来生成测试输出数据。

- 创建一个新的 `BizTalk` 映射。点击映射表面的任意位置并选择属性。将 `Custom XSL Path` 设置为你刚刚创建的 `XSLT` 的存储位置。为简单起见，将 `XSLT` 文件添加到与此映射处于同一级别的 `Visual Studio` 项目中。然后可以将该文件引用为 `.\CustomXSLT.xslt`。

**清单 4-6.** 外部 `XSLT` 文件的模板

```xml
<?xml version="1.0" encoding="UTF-16"?>
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
 xmlns:msxsl="urn:schemas-microsoft-com:xslt"
 xmlns:var="http://schemas.microsoft.com/BizTalk/2003/var"
 exclude-result-prefixes="msxsl var s0" version="1.0"
 xmlns:ns0="http://Company.BizTalk.Schemas.ECSIFOB_FF"
 xmlns:s0="http://Company.BizTalk.Schemas.ClaimsIB_ECSIF_XML">

<xsl:output omit-xml-declaration="yes" method="xml" version="1.0" />
 <xsl:template match="/">
  <xsl:apply-templates select="/s0:ECSIFIB_XML" />
 </xsl:template>

<xsl:template match="/s0:ECSIFIB_XML">
  <ns0:ECSIF_FF>

<!-- 在此处放置你的 XSLT 代码 -->

</ns0:ECSIF_FF>
 </xsl:template>
</xsl:stylesheet>
```

## 映射入站 834

837 和 834 之间的大部分概念是相同的；日期需要转换，循环需要结构化。在本节中，你将了解如何将 834 映射为规范结构，这是一种代表 834 内部结构的中间结构。规范架构结构存在一些争议。一些组织简单要求所有可能有两个或多个交易伙伴交付相同文档类型的入站数据必须映射到通用的规范结构。其他组织则更开放，允许通过思考和良好的架构来决定何时使用规范结构，何时不使用。在决定是否在 `BizTalk` 解决方案中引入数据的规范视图时，需要考虑的一些关键项目将在以下部分描述。

### 创建全局内联 C# 变量和方法

#### 在映射中重用方法与变量

在数据映射时，经常需要复用某个方法，或者从映射中的多个脚本化 functoid 访问同一个变量。创建一个全局的内联 C# 脚本化 functoid 是实现方法与变量复用的理想方式。方法很简单：你可以在映射中添加一个脚本化 functoid，并在其中包含希望全局访问的变量和方法。该 functoid 本身不应有任何输入和输出；它应被孤立地放置在映射图面上的某个位置，并在 functoid 的 `Label` 属性中添加适当的注释。图 4-9 展示了一个用于存储全局方法和变量的 functoid 示例，而代码清单 4-7 则展示了一些全局方法的示例。

![9781430266075_Fig04-09.jpg](img/9781430266075_Fig04-09.jpg)

图 4-9. 用于全局可访问变量和方法的脚本化 Functoid

**代码清单 4-7.** 全局可访问函数示例

```csharp
public string GetDate()
{
 System.DateTime date = new System.DateTime();

return date.ToString("yyyy-MM-dd");
}

public string SetGender(string gender)
{
 string result = "N/A";
 if (gender.Equals("M"))
  result = "Male";
 else if (gender.Equals("F"))
  result = "Female";

return result;
}

public string RemoveBadChars(string input)
{
 string result = System.Text.RegularExpressions.Regex.
  Replace(input, @"[⁰-9]+", string.Empty, System.Text.
  RegularExpressions.RegexOptions.None);
 return result;
}
```

![image](img/sq.jpg) **注意** 本章前文关于 `HL` 映射的部分，就提供了一个需要使用公共变量的典型示例。在映射中，你经常需要从多个位置递增一个公共变量，用于求和和比较。

#### 从内联 `XSLT` 中调用内联 C# 方法

`XSLT` 功能强大，但有些操作直接通过 `XSLT` 实现颇具挑战性（甚至不可能），例如数据库查找。能够从 `XSLT` 内部调用 C# 方法，为编码打开了无限可能，并让你在开发映射时拥有完全的自由。代码清单 4-8 展示了一个方法，它根据作为参数传入的原因代码返回维护原因。该原因代码来自 834 文件中的 `INS04_MaintenanceReasonCode` 元素，但直接通过内联 `XSLT` 传入，如下面的代码片段所示（注意 `userCSharp` 指令）：

```xml
<xsl:when test="current()/*[local-name()='INS_
MemberLevelDetail']/*[local-name()='INS04_
MaintenanceReasonCode']!=''">
 <xsl:element name="ns0:MaintenanceReason">
  <xsl:value-of select="userCSharp:GetMaintenanceReason
(current()/*[local-name()='INS_MemberLevelDetail']/*
[local-name()='INS04_MaintenanceReasonCode'])" />
 </xsl:element>
</xsl:when>
```

**代码清单 4-8.** 维护原因

```csharp
public string GetMaintenanceReason(string reasonCode)
{
 string reason="";
 switch (reasonCode)
 {
  case "01":reason = "Divorce"; break;
  case "02":reason = "Birth"; break;
  case "03":reason = "Death"; break;
  case "05":reason = "Adoption"; break;
  case "07":reason = "TermOfBenefits"; break;
  case "08":reason = "TermOfEmployment"; break;
  case "14":reason = "VoluntaryCancel"; break;
  case "22":reason = "PlanChange"; break;
  case "25":reason = "ChangeOfInformation"; break;
  case "28":reason = "Effectuation"; break;
  case "EC":reason = "BenefitSelection"; break;
  case "32":reason = "Marriage"; break;
  case "41":reason = "Re-enrollment"; break;
  case "43":reason = "LocationChange"; break;
  case "59":reason = "NonPayment"; break;
  case "AI":reason = "NoReason"; break;
  case "33":reason = "PersonnelData"; break;
  case "XN":reason = "NotificationOnly"; break;
  case "XT":reason = "Transfer"; break;
  default:reason = "N/A"; break;
 }
 return reason;
}
```

### 映射 `SHOP` 和个人的交易类型

`SHOP` 和个人的 834 文件通常通过相同的映射进行处理。两者的数据几乎相同，你编写的大部分代码在两者之间都可以复用。当通过同一个映射处理两者时，会有几个代码路径需要根据文件类型返回不同的结果。图 4-10 展示了一个此类映射的示例——映射交易类型，而代码清单 4-9 则展示了脚本化 functoid 背后的代码。

![9781430266075_Fig04-10.jpg](img/9781430266075_Fig04-10.jpg)

图 4-10. 用于映射交易类型的脚本化 Functoid

**代码清单 4-9.** 映射交易类型

```csharp
public string GetTransactionType(string BGN08, string N103)
{
 string result = null;
 if (BGN08 == "2")
 {
  if (N103=="24")
   result = "SHOP Enrollment";
  else
   result = "Individual Enrollment";
 }
 if (BGN08 == "4")
 {
  if (N103=="24")
   result = "SHOP Reconciliation";
  else
   result = "Individual Reconciliation";
 }
 return result;
}
```

## 总结

本章概述了如何成功实现你的映射解决方案。它还围绕 837 和 834 文档类型中多个元素的映射给出了具体示例，并为如何在更复杂的映射中实现内联脚本提供了指导。通过恰当运用所概述的技术——尤其是通过使用 `XSLT`——你将能够解决任何可能出现的映射问题。第 9 章“高级 834 映射”介绍了复杂的出站 834 模式，该模式引入了更多你可能希望整合到自己解决方案中的映射概念。