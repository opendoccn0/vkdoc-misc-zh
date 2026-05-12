# 解决方案：接收 837P 数据 第 2 章

本章将逐步介绍一个完整的端到端解决方案，说明如何构建`BizTalk`以从外部交易伙伴接收`837P`文档并返回确认信息。数据将通过`SFTP`适配器接收、归档、由编排处理，并写入`ECSIF`格式的平面文件。这将介绍许多关键概念，这些概念几乎适用于你可能需要在其中进行开发的任何环境。

你将逐步完成的解决方案将演示如何从外部交易伙伴接收`837P`文档并返回确认信息。数据将以未加密格式在`SFTP`站点上接收，由`BizTalk`编排使用`.NET`库归档，并映射到平面文件格式。这将介绍许多关键概念，这些概念几乎适用于你可能需要在其中进行开发的任何环境。此特定解决方案的概览如图 2-1 所示。

![9781430266075_Fig02-01.jpg](img/9781430266075_Fig02-01.jpg)

图 2-1 入站 837P 解决方案概览

## Visual Studio 解决方案

从一开始就确保你的项目结构和命名空间正确无误至关重要。如果这些内容不符合解决方案的正确架构和组织要求，你将在后续过程中花费大量时间进行重写和重新测试。在此解决方案中，命名空间采用一种你应该能够直接在你自己的解决方案中使用的结构，只需替换措辞，无需更改结构。你还将创建一个`Visual Studio`项目结构，该结构应足够通用，以适应你可能遇到的任何模型。在构建此解决方案时，将使用以下`Visual Studio`项目和命名空间：

- **解决方案名称**：`Company.BizTalk`。这是一个通用解决方案，可以容纳入站和出站项目（参见第 3 章，“解决方案：发送 837P 数据”）。有许多项目是许多项目通用的，因此将所有内容放在一个解决方案中非常有用。
- **架构**：此解决方案将使用两个架构——`BizTalk`自带的`837P 5010`架构和专有的`ECSIF`架构。
  - `837P`架构将包含在其自己的项目中。该项目名称为`Company.BizTalk.Schemas.X837P`。
  - `ECSIF`架构将包含在其自己的项目中。该项目名称为`Company.BizTalk.Schemas.ECSIF`。

![image](img/sq.jpg) **注意**：设置命名空间时，切勿单独使用数字值而不带至少一个前导文本字符（例如`Company.BizTalk.Schemas.837`中的`837`），因为这会导致各种潜在的命名冲突、意外错误和测试困难。如果你想在命名空间中直接引用`EDI`文档类型，请使用诸如前导`X`的模式，例如`X837P`。

- **映射**：映射项目将包含解决方案所需的所有映射和`XSLT`，其命名空间为`Company.BizTalk.Maps.X837.Inbound`。
- **辅助库**：将有一个外部`.NET`程序集项目，其命名空间为`Company.BizTalk.Helper`。
- **编排**：将使用一个编排，它位于其自己的项目中，名为`Company.BizTalk.Orchestrations.X837.Inbound`。
- **管道**：将有一个自定义发送管道项目，名为`Company.BizTalk.Pipelines.X837.Outbound`。

### 架构项目

此项目需要两个架构。第一个是`BizTalk`自带的`837P 5010`架构。`BizTalk`附带数千个`EDI`架构，涵盖所有可用的文档类型和版本。有许多`837P`架构，因此在初次入门时，选择正确的架构可能会比较棘手。请按照以下步骤创建一个项目，其中包含适合你的实现的正确`837P BizTalk`架构：

- 在`Visual Studio`中创建一个名为`Company.BizTalk.Schemas.X837P`的新项目。
- 找到`BizTalk EDI`架构集合中的`HIPPA`文件夹。有两个可用版本：`4010`和`5010`。在本章中，你将使用`5010`。点击`837P`文件夹，注意可以选择“单个”和“多个”。你需要使用的架构将取决于你的批量操作要求（如果有的话）。

例如，如果你正在接收批量的`837P`，需要在某个级别拆分为单独的文档并访问索赔数据，则应使用“多个”版本。通常，最佳方法是先从“单个”版本开始，如果发现批量操作未按预期工作，则尝试“多个”版本。找到正确的`XSD`后，将其添加到你的`Visual Studio`架构项目中。

![image](img/sq.jpg) **注意**：要访问`BizTalk`中的`EDI`架构，请浏览到`Microsoft BizTalk Server 2010`根文件夹，然后进入`XSD_Schema\EDI`目录。在此目录中，你将找到一个名为`MicrosoftEdiXSDTemplates.exe`的文件。运行此文件将提取所有可用的架构。

第二个架构项目将包含专有的`ECSIF`文件架构结构。`ECSIF`文件在较旧的索赔管理系统中非常常见，并且是一种平面文件结构，本书中将在多个映射讨论中引用它。但是，不要被这个名称误导——你可能需要为其创建架构的任何平面文件都将遵循与`ECSIF`所需的完全相同模式——只需在适当位置替换你的平面文件名称即可。`ECSIF`架构结构的示例如图 2-2 所示。

![9781430266075_Fig02-02.jpg](img/9781430266075_Fig02-02.jpg)



## 构建 ECSIF 项目的步骤

图 2-2. ECSIF 平面文件架构结构，显示子分隔符

创建 ECSIF 项目所需的步骤如下：

*   在 Visual Studio 中创建一个名为 `Company.BizTalk.Schemas.ECSIF` 的新项目。
*   向项目添加一个与所需目标平面文件结构匹配的架构。任何需要创建的平面文件架构都可以使用 BizTalk 的“平面文件架构向导”来创建，该向导可在向 Visual Studio 项目添加新项并选择“架构文件”时获得。该向导功能非常强大，几乎支持任何简单或复杂的结构；然而，如何配置它以生成目标架构可能是一个挑战。互联网上有大量优秀资源可帮助您使用此向导。

架构项目（尤其是 `X837P` 项目）是许多其他项目的基础，因为这些项目会引用它们。如果在开发过程中架构发生更改，所有其他项目都将受到影响。请在开发初期尽一切努力正确设置架构的命名空间和结构（您不必担心 `837P` 架构的结构，但必须处理您从头创建的任何架构）。

### 映射项目

映射项目将允许将入站 `837P` 数据映射到 `ECSIF` 格式。因为 `ECSIF` 支持多个声明，且 `837P` 也包含多个声明，所以数据在到达之前无需进行任何拆分。`837P` 数据可以通过任何所需的映射技术直接映射到目标 `ECSIF` 格式。话虽如此，映射 `837P` 数据可能是一项极富挑战的映射任务。这并非因为 BizTalk，而是因为 `837P` 中代表声明的数据在大小和结构上都极其庞大。

第 4 章（“映射数据”）专门讨论映射活动，并详细介绍了 `ECSIF`（或其他平面文件）结构所需的具体内容。请参考该章节以构建正确的映射。

映射项目结构应如下所示：

*   在 Visual Studio 中创建一个名为 `Company.BizTalk.Maps.X837.Inbound` 的新项目。
*   添加对您已创建的两个架构项目的引用，因为您将需要从 `837P` 映射到 `ECSIF`。

### .NET 辅助库项目

.NET 辅助库由编排使用，用于将入站 XML 版本的 EDI 文件以其原生 XML 格式存档到数据库。这是一种非常宝贵的方式，允许通过 SQL Business Intelligence (BI) 平台（如 SSRS）访问和报告数据，而无需将 `837P` 数据推送到传统数据库模型。.NET 类将包含一个单一方法，其代码类似于 清单 2-1 所示。您可以根据报告需求传递任意数量的参数。

![image](img/sq.jpg) **注意** 始终将您的 .NET 类标记为 `[Serializable]`，以便可以从 BizTalk 内的任何位置调用它们。为此，请在辅助库的类声明正上方键入 `[Serializable]`。

**_ 清单 2-1_**. 从编排调用以将数据存档到 SQL 的方法

```
public void ArchiveInboundData(string strSourceFileName, string
strTradingPartner, XmlDocument xmlSource, string strConnectionString)
{
    SqlConnection sqlConnection = new SqlConnection(strConnectionString);
    SqlCommand sqlCommand = sqlConnection.CreateCommand();
    sqlCommand.CommandText = "spInsertInboundData";
    sqlCommand.CommandType = CommandType.StoredProcedure;
    sqlConnection.Open();

    SqlParameter sqlParameter = new SqlParameter();

    sqlParameter.ParameterName = "@vchSourceFileName";
    sqlParameter.SqlDbType = SqlDbType.VarChar;
    sqlParameter.Direction = ParameterDirection.Input;
    sqlParameter.Value = strSourceFileName;
    sqlCommand.Parameters.Add(sqlParameter);

    sqlParameter = new SqlParameter();
    sqlParameter.ParameterName = "@vchTradingPartner";
    sqlParameter.SqlDbType = SqlDbType.VarChar;
    sqlParameter.Direction = ParameterDirection.Input;
    sqlParameter.Value = strTradingPartner;
    sqlCommand.Parameters.Add(sqlParameter);

    sqlParameter = new SqlParameter();
    sqlParameter.ParameterName = "@xmlSourceData";
    sqlParameter.SqlDbType = SqlDbType.Xml;
    sqlParameter.Direction = ParameterDirection.Input;
    sqlParameter.Value = new XmlNodeReader(xmlSource);
    sqlCommand.Parameters.Add(sqlParameter);

    sqlCommand.ExecuteNonQuery();
    sqlConnection.Close();
}
```

从该方法调用的存储过程如 清单 2-2 所示。它简单地接收传递的数据并将其插入到表中。数据进入表后，可以使用标准 T-SQL 和 XQuery 进行查询。查询 `837P` XML 数据以获取清算所跟踪编号（递交声明的常见唯一标识符）的示例显示在 清单 2-3 中。

**_ 清单 2-2_**. 用于归档 837P XML 数据的存储过程

```
CREATE PROCEDURE [spInsertInboundData]
     @vchSourceFileName As varchar(500)
     ,@vchTradingPartner As varchar(50)
     ,@xmlSourceData As xml
AS
BEGIN

    SET NOCOUNT ON;
    INSERT tblInboundData
    (
        vchSourceFileName
        ,vchTradingPartner
        ,xmlSourceData
        ,dtmCreateDate
    )
    VALUES
    (
        @vchSourceFileName
        ,@vchTradingPartner
        ,@xmlSourceData
        ,getdate()
    )
END
```

**_ 清单 2-3_**. 使用 XQuery 查询已归档的 837P XML

```
-- THE FOLLOWING WILL REMOVE NAMESPACE FOR EASE OF QUERYING
SELECT CAST(REPLACE(CAST(@xmlSourceData As varchar(max)),'ns0:','')
 As xml) As SourceData
INTO #XML

-- THE FOLLOWING USES XQUERY TO RETRIEVE SPECIFIC VALUE
SELECT DCN.value('REF02__ClearinghouseTraceNumber[1]','varchar(255)') As DCN
FROM  #XML
CROSS APPLY SourceData.nodes('//REF_TS837Q1_2300_SubLoop') As header(head)
CROSS APPLY head.nodes('REF_ClaimIdentificationNumberForClearingHouses
 AndOtherTransmissionIntermediaries_TS837Q1_2300') as DCN(DCN)
WHERE DCN.value('REF02__ClearinghouseTraceNumber[1]','varchar(255)') IS NOT
NULL
```

构建好 .NET 辅助库后，您可以在编排项目中引用该 DLL，并调用它以存档入站 XML 数据。下一节将展示如何在编排中调用这个被引用的 DLL。

### 编排项目

在此解决方案中，编排将直接接收 `837P`，进行映射，将其存档到数据库，并以最终的 `ECSIF` 格式发送到文件目录。如果不需要存档到数据库，这一切都可以在不使用编排的情况下完成。映射可以直接在接收端口或发送端口上进行。然而，在此解决方案中使用了编排，其示例显示在 图 2-3 中。为使此编排工作，您必须添加对 .NET Helper DLL、两个架构项目以及映射项目的引用，这些均在本章前面创建。

![9781430266075_Fig02-03.jpg](img/9781430266075_Fig02-03.jpg)

图 2-3. 编排



#### 编排中的形状详解

此编排中每个形状背后的细节都必须给出，因为其中几个是表达式形状，并且包含重要的代码。对于如何填充表达式形状没有任何限制，对命名标准也没有要求。在此编排的案例中，所有表达式形状都可以合并为一个——但将它们分开能让您了解如何向此编排添加其他消息类型，并能够重用公共代码。图 2-4 是该编排的一个变体，展示了在`Listen`形状上接收另一种`837I`文档类型，并共享对`Init_Data`和`Archive_Data`表达式形状的调用。

![9781430266075_Fig02-04.jpg](img/9781430266075_Fig02-04.jpg)

图 2-4. 包含共享公共形状的编排变体

##### `Receive_837P`形状

这是一个简单的接收形状，必须将其设置为`837P`模式的编排消息类型（您需要从编排项目中添加对此模式项目的引用）。将此消息命名为`InboundData`。此形状上的`Activate`属性必须设置为`True`。

##### `Set_Vars`形状

此形状设置刚接收到的文档特有的变量，这些变量可立即供编排使用（与从配置文件中获取数据的`Init_Vars`形状不同）。此形状背后的代码设置了作为参数传递给数据归档的几个字段。带注释的代码如列表 2-4 所示。

***列表 2-4*.**  `Set_Vars`表达式形状代码

```
// Get the Trading Partner ID (from the party settings) directly off the
// inbound file
strTradingPartnerID = msg837P(EDI.ISA06);

// Several options for getting the file name
strFileIdentifier = System.IO.Path.GetFileName(msg837P(FILE.ReceivedFileName));
strReceivedFileName = msg837P(FILE.ReceivedFileName);

// getting the original inbound message as XML into a parameter of type XML
// which can be passed into the helper class and written to the database as XML
xmlOriginalEDI = new System.Xml.XmlDocument();
xmlOriginalEDI = (System.Xml.XmlDocument)msg837P;
```

##### `Init_Vars`形状

此形状用于从 BizTalk 配置文件中读取数据。有些变量最好保持可配置。在此案例中，可配置字段是用于连接到 SQL Server 数据库（数据将归档到此数据库）的数据库连接字符串。向配置文件添加键/值对可以快速访问和更改此键。使用 BizTalk 配置文件可以按以下步骤完成：

*   浏览到 BizTalk Server 根文件夹
*   在纯文本编辑器中打开`BTSNTSvc.exe.config`
*   您可以向此文档的`<appSettings>`节点添加新的可配置字段。存储连接字符串的示例如下：

`<add key="Company.BizTalk.Archiving.ConnectionString" value="Data Source=BTSSQLSERVER;Initial Catalog=Archiving;Integrated Security=SSPI;" />`

*   保存修改后的配置文件，然后重新启动 BizTalk 主机实例。现在可以使用列表 2-5 中显示的代码从表达式形状引用此字段。

***列表 2-5*.**  `Init_Vars`表达式形状代码

```
strConnectionString =System.Configuration.ConfigurationSettings.AppSettings["Company.BizTalk.Archiving.ConnectionString"];
```

##### `Archive_Data`形状

此形状调用.NET 库中的代码来执行实际归档，将多个字段作为参数传入。这些参数包括源文件名、业务合作伙伴以及要归档的数据。在此案例中，归档的数据是`837P`数据的 XML 版本，可从入站消息中供编排直接使用。归档代码如列表 2-6 所示。请注意，入站消息（即在`Receive`形状上接收的、类型为`Company.BizTalk.Schemas.X837P`的编排消息）可以转换为 XML 并直接作为参数传入。

***列表 2-6*.**  `Archive_Data`表达式形状代码

```
// the parameter shown here have all been set in previous shapes
objHelper.ArchiveInboundData(strReceivedFileName,
strTradingPartnerID,(System.Xml.XmlDocument)
InboundData,strConnectionString);
```

### 管道项目

最后一个需要的项目是一个简单的自定义平面文件管道，使用 BizTalk 自带的平面文件拆装器组件。在发送端口上使用此管道将允许出站`ECSIF`文档以平面文件格式输出。创建此管道的步骤如下，管道如图 2-5 所示。

*   创建一个名为`Company.BizTalk.Pipelines.X837.Outbound`的新项目。
*   向此项目添加一个新的发送管道。
*   在管道 GUI 界面中，将一个平面文件拆装器组件拖放到`Disassemble`阶段。
*   在拆装器组件的属性中，将`Document Schema`属性设置为此项目之前创建的`Company.BizTalk.Schemas.ECSIF`模式（您可能需要部署模式 DLL 才能访问此模式）。

![9781430266075_Fig02-05.jpg](img/9781430266075_Fig02-05.jpg)

图 2-5. 平面文件管道和拆装器组件

### 设置 BizTalk 组件

完成所有 Visual Studio 项目后，您将拥有多个 BizTalk 组件需要部署和配置。第一步是部署编译 Visual Studio 项目时创建的 DLL。可以通过多种方式完成此操作，但最能提供控制权（且速度最快）的方式如下。此方法可用于添加新的 DLL 和更新现有的 DLL。部署后，请始终重新启动 BizTalk 主机实例。

*   打开 BizTalk 管理控制台，浏览到将部署代码的应用程序。如果不存在，请创建一个名为`Company.BizTalk`的应用程序。
*   右键单击该应用程序，选择`添加`，然后选择`BizTalk 程序集`。
*   在打开的窗口中，单击`添加`按钮，添加此解决方案的所有程序集——两个模式 DLL、一个映射 DLL、一个编排 DLL 和.NET 帮助程序 DLL。
*   勾选`覆盖所有`复选框。
*   单击每个 DLL，确保在`选项`窗口中选中了第一个和第三个复选框。您必须为添加的每个 DLL 执行此操作。图 2-6 显示了正在设置的复选框（对于.NET 程序集，也需要选中第一个和第三个复选框，尽管它会有几个额外的复选框）。

![9781430266075_Fig02-06.jpg](img/9781430266075_Fig02-06.jpg)

图 2-6. 部署程序集时要选择的选项

![image](img/sq.jpg) **注意**   将所有 Visual Studio 项目的编译 DLL 写入同一目录会很有帮助，因为您会频繁将它们部署到 BizTalk 进行测试。这可以通过进入每个项目的项目属性，将生成的输出路径设置为一个公共目录（如名为`Binaries`的自定义文件夹）来完成。

## 参与方设置和协议

配置包含有关数据如何验证以及`837P`信封设置应为何种类型的所有信息的 BizTalk 参与方设置的步骤如下：



## 为 837P 入站和出站解决方案配置 BizTalk

### 设置参与方和协议

*   创建一个新的 BizTalk 参与方，代表您的本地组织。目前，将其命名为 `Company`。您只需设置名称即可。
*   为您的贸易合作伙伴创建一个新的 BizTalk 参与方。在此解决方案中，将其命名为 `Trading Partner`。您需要为每个与之有业务往来的贸易合作伙伴设置一个参与方。只需设置名称即可。
*   您将创建一个协议，代表您的贸易合作伙伴与贵公司之间的信息交换。右键单击 `Company` 参与方并创建一个新协议。将协议类型设置为 `X12`，第一方将自动设置为 `Company`，第二方应设置为您的 `Trading Partner` 参与方。完成此操作后，协议中将出现两个额外的选项卡。一个选项卡用于从贸易合作伙伴到贵公司的入站数据，另一个选项卡用于从贵公司到贸易合作伙伴的出站数据。
*   在代表从贸易合作伙伴到贵公司的入站数据的选项卡上，单击 `Identifiers`、`Envelopes` 和 `Character set` 选项卡，并根据 `837P` 信封的要求输入相应的信息。您可以通过来自贸易合作伙伴的示例实例（只需在记事本中打开并匹配值）或参考贸易合作伙伴实施指南（如果有）轻松获取这些信息。
*   在 `Validation` 选项卡上，将 `Transaction Type` 属性设置为 `837_P - Health Care Claim: Professional`。
*   在 `Envelopes` 选项卡上，设置以下值：
    *   `Transaction Type` 应为 `837_P - Health Care Claim: Professional`。
    *   `Version/Release` 应为 `00501`（如果使用 `4010` 版本，则为 `00401`）。
    *   `Target namespace` 应为 `http://schemas.microsoft.com/BizTalk/EDI/X12/2006`。
    *   `GS1` 应为 `HC-Health Care Claim (837)`。
    *   `GS2`、`GS3`、`GS4` 和 `GS5` 应根据您的贸易合作伙伴的要求进行设置（同样，请参阅贸易合作伙伴实施指南或来自他们的 `837P` 示例实例）。
    *   `GS7` 应为 `X-Accredited Standards Committee X12`。
    *   `GS8` 应为 `005010X222`。

![image](img/sq.jpg) **注意**   `GS8` 属性值可能难以正确设置。如果您正在进行批处理，或者您的贸易合作伙伴在此处要求特定值，您可能会发现必须创建一个自定义管道，以便在将其发送给贸易合作伙伴之前覆盖此值。

### 接收端口

入站数据将通过 `SFTP` 接收端口接收。有关配置此端口（处理加密和非加密数据）的详细信息，请参见第 5 章。此处需要了解的重要信息是，不仅必须创建该端口，还必须将其绑定到业务流程。创建和绑定此端口的步骤如下：

*   创建一个名为 `Company.BizTalk.Receive.X837P.TradingPartner` 的接收端口。此命名模式便于在需要时支持多个贸易合作伙伴。
*   为此端口添加一个接收位置，并赋予与接收端口相同的名称。将其类型设置为 `SFTP`，并配置 `SFTP` 连接的相应设置。由于此处将接收未加密的 `837P` 数据，请将接收管道设置为 `EdiReceive`。

#### 文件发送端口

发送端口将用于发送已在业务流程中映射的最终 `ECSIF` 平面文件。发送端口应为 `File` 类型，并且其 `Send Pipeline` 属性应设置为之前创建的 `Company.BizTalk.Pipelines.X837.Outbound` 管道。此发送端口应命名为 `Company.BizTalk.Send.ECSIF`。

### 业务流程绑定

该业务流程被设置为拾取 `837P` 类型的文件，将其映射为 `ECSIF`，进行存档，然后发送 `ECSIF` 文档。部署后，需要将其绑定到相应的接收端口和发送端口。按照以下步骤将业务流程绑定到刚刚创建的端口：

*   在 BizTalk 管理控制台中，找到您正在使用的应用程序，单击 `Orchestrations` 文件夹，打开您已构建并部署的 `Company.BizTalk.Orchestrations.X837.Inbound` 业务流程。
*   单击 `Bindings` 选项卡，将 `Host` 属性设置为可用的 BizTalk Server 应用程序主机。
*   将 `Receive Port` 属性设置为您创建的接收端口 `Company.BizTalk.Receive.X837P.Receive`。
*   将 `Send Port` 属性设置为您创建的发送端口 `Company.BizTalk.Send.ECSIF`。
*   单击 `OK` 保存这些设置。

### 启用并运行解决方案

至此，所有组件均已部署和设置完毕。您需要做的就是为入站 `SFTP` 启用接收位置，启动用于出站 `ECSIF` 平面文件的发送端口，并启用您的业务流程。所有这些操作都可以通过 BizTalk 管理控制台完成。请确保重新启动 BizTalk 主机实例，以便将所有最新设置和程序集加载到内存中。

## 结论

您刚刚完成了一个完整的实现，用于接收 `837P` 数据并将其映射为内部专有平面文件格式 (`ECSIF`)。接收数据并将其导入系统有时就是实现工作的全部内容。其他时候，则需要将数据发送回贸易合作伙伴。下一章将重点介绍将 `837P` 数据发送给贸易合作伙伴的具体实现，并介绍本章未涉及的许多主题。

