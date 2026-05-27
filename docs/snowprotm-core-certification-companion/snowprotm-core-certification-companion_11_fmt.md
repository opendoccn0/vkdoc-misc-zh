# 7. 数据加载与卸载

在将数据加载到 Snowflake 或从 Snowflake 卸载数据时，你必须理解 Snowflake 是托管在云中的。这意味着在 Snowflake 和其他云存储位置之间加载和卸载数据最为容易。从本地文件加载或卸载数据需要一个额外的步骤，将数据移动到 Snowflake 可访问的云存储位置。

根据用例，有多种将数据加载到 Snowflake 的方法，包括：
* 通过用户界面中的向导加载少量数据
* 使用外部暂存区从云存储位置加载数据文件
* 使用内部暂存区从本地文件系统加载数据文件
* 使用 `Snowpipe` 连续加载
* 使用外部表加载

本章首先描述用于将数据加载到 Snowflake 中的文件格式和文件属性。它回顾了将数据批量加载到 Snowflake 中的不同方法，包括用于暂存、加载和清除数据文件的相关命令。本章还讨论了使用 `Snowpipe` 进行连续加载，探讨了创建外部表作为加载数据的替代方法。最后，本章回顾了如何将 Snowflake 数据卸载到数据文件中。

## 准备用于数据加载的文件

包含要加载到 Snowflake 中的数据的文件可以在本地环境或云存储中准备。如果文件是在本地环境中准备的，则必须先将它们复制到 Snowflake 内部暂存区，然后才能加载到表中。如果文件位于云存储中，则可以直接从以下云存储提供商加载到表中：
* `Amazon S3`：可以从用户创建的存储桶中加载文件。
* `Google Cloud Storage`：可以从用户创建的存储桶中加载文件。
* `Microsoft Azure`：可以从用户在 Blob 存储、Data Lake Storage Gen2、通用 v1 或通用 v2 中创建的容器中加载文件。

### 文件格式和编码

可以加载到 Snowflake 中的文件格式包括：
* 分隔文件，如 `CSV` 和 `TSV`，或使用任何有效分隔符的文件
* 半结构化格式，如 `JSON`、`Avro`、`ORC`、`Parquet` 和 `XML`
* 非结构化格式

对于 `CSV` 和 `TSV` 等分隔文件，默认文件编码是`UTF-8`。你可以使用其他字符集，但必须显式指定数据加载要使用的编码。半结构化文件格式（如 `JSON`、`Avro`、`ORC`、`Parquet` 和 `XML`）仅支持`UTF-8`编码。

### 文件压缩和加密

用于加载数据的文件可以是压缩的或未压缩的。如果文件未压缩，它们将在 Snowflake 暂存区中自动使用`gzip`进行压缩。

对于已经压缩的文件，Snowflake 可以自动检测以下压缩方法：
* `gzip`
* `bzip2`
* `deflate`
* `raw_deflate`

此外，Snowflake 也可以加载使用`Brotli`或`Zstandard`压缩方法压缩的文件，但必须显式指定这些方法。

用于加载数据的文件可以是未加密的或已加密的。如果文件未加密，它们将在 Snowflake 内部暂存区中使用 128 位密钥自动加密。对于更强的加密，可以启用 256 位密钥。

只要用于加密文件的密钥与 Snowflake 共享，已加密的文件就可以从外部云存储加载到 Snowflake 中。加密在第 9 章中有更详细的讨论。

## Snowflake 中的数据加载最佳实践

### 文件大小最佳实践

为确保批量加载数据时获得最佳性能，Snowflake 建议数据文件在压缩后的大小介于 100MB 到 250MB 之间。由于加载是通过并行操作执行的，要加载的数据文件数量应少于加载进程的数量。

Snowflake 建议不要尝试加载非常大的文件，例如 100GB 或更大的文件。加载非常大的文件可能会导致消耗大量信用额度。此外，如果数据加载操作耗时超过最长支持的会话时长（24 小时），操作可能会被中止，且文件中的任何数据都不会被加载。

> **注意**
> 如果必须加载非常大的文件，请尝试在加载前将其拆分为多个较小的文件。

Snowflake 同样建议不要加载大量非常小的文件，因为每个文件都有开销。如果可能，最好将较小的文件合并成较大的文件。

半结构化数据在加载后存储在 Snowflake 的 `VARIANT` 数据类型中。此数据类型有 16MB 的大小限制，这意味着你将无法加载大于 16MB 的半结构化数据文件。

对于 `JSON` 文件，如果文件包含结构相同的文档数组，则有一种方法可以绕过此限制。在这种情况下，你可以将 `STRIP_OUTER_ARRAY` 关键字与 `COPY` 命令结合使用。这将把 JSON 数组中的每个文档作为单独的一行加载，并使用 `VARIANT` 数据类型。这意味着每个 JSON 文档将受限于 16MB 的限制，而不是整个文件。

例如，考虑一个包含两个文档的 JSON 文件，如代码清单 7-1 所示。

```json
[
  {
    "fruit": "Apple",
    "color": "Red"
  },
  {
    "fruit": "Lemon",
    "color": "Yellow"
  }
]
```

**代码清单 7-1**：包含多个文档的示例 JSON 文件

如果不使用 `STRIP_OUTER_ARRAY` 关键字，整个文件的内容将被加载到 Snowflake 中带有 `VARIANT` 列的单个行中，如图 7-1 所示。在这种情况下，文件大小限制为 16MB。

![图 7-1：Snowflake 中将 JSON 文件内容存储在一行的表](img/536134_1_En_7_Fig1_HTML.png)

*一个名为 "one fruit" 的表包含一个 JSON 文件，花括号内读取以下文本。color: red, fruit: apple。color: yellow, fruit: lemon。*

使用 `STRIP_OUTER_ARRAY` 关键字，JSON 文件中的每个文档都将被加载到 Snowflake 中带有 `VARIANT` 列的单独行中，如图 7-2 所示。在这种情况下，文件中的每个文档被限制为 16MB。

![图 7-2：Snowflake 中 JSON 文档存储在不同行的表](img/536134_1_En_7_Fig2_HTML.png)

*一个有两行的表，名为 "one fruit"，包含 JSON 文件，花括号内读取以下文本。color: red, fruit: apple。color: yellow, fruit: lemon。*

### 文件夹结构

Snowflake 建议在为云存储中的文件准备加载时使用逻辑路径。你可以按日期、地理位置或任何其他有助于将文件拆分为逻辑分组的标识符来组织数据。

通过使用逻辑路径（也称为分区）组织数据，你可以独立地加载每个分区中的数据子集。这允许你在加载过程中使用并行操作。

除了从逻辑分区加载数据子集外，如果文件命名允许，你还可以通过文件前缀选择文件子集，或者根据需要通过通配符匹配选择。

### 文件格式

加载文件时，Snowflake 必须知道文件的格式，才能解释数据并将其加载到表的列结构化格式中。你可以在加载数据时通过 `COPY` 命令提供格式。但是，如果你经常加载具有相同格式的文件，也可以创建一个命名格式，定义一次，然后在加载该格式的文件时使用。

命名文件格式是一种封装格式信息的数据库对象。例如，要创建一个名为 `FRUIT_FORMAT` 的文件格式，该格式将加载以分号为分隔符并带有一行标题（加载时将被跳过）的 `CSV` 文件，你可以使用以下 SQL 命令：

```sql
create file format FRUIT_FORMAT
  type = csv
  field_delimiter = ';'
  skip_header = 1;
```

你可以在加载过程中的不同位置指定文件格式。加载操作按以下优先级顺序应用选项，覆盖所有先前的选项：
* `COPY` 语句
* Stage 定义
* 表定义

`CREATE FILE FORMAT` 命令接受许多选项，允许你指定文件格式。有关所有选项的描述，请查看 Snowflake 文件格式参考文档：[`docs.snowflake.com/en/sql-reference/sql/create-file-format.html`](https://docs.snowflake.com/en/sql-reference/sql/create-file-format.html)

### 加载用的示例文件和表

本章接下来的部分将描述将数据加载到 Snowflake 中的不同方法。用于加载的命令将使用一个名为 `fruitbasket.csv` 的示例 `CSV` 文件进行说明。该 CSV 文件的内容如代码清单 7-2 所示。

```csv
Fruit_name;Fruit_color
Apple;Red
Lemon;Yellow
Grape;Blue
```

**代码清单 7-2**：示例 CSV 文件

为了将此 CSV 文件中的数据加载到 Snowflake 的表中，你需要一个接收数据的表。使用以下语句创建一个名为 `FRUITS` 的表。

```sql
create table FRUITS (
  fruit_name varchar(100),
  fruit_color varchar(100)
);
```

## 通过 Web 界面加载数据

一种快速简便的方法来加载少量数据（最多 50MB），即通过用户界面中的向导，将本地文件系统中的文件数据加载到 Snowflake 表中。虽然您之前一直在使用 Snowsight 用户界面，但该界面（目前）尚未提供加载数据的向导。您需要访问经典 Web 界面才能使用数据加载向导。

要打开经典 Web 界面，请在 Snowsight 用户界面的左窗格中点击“经典控制台”选项，如图 7-3 所示。

![图7-3: Snowsight中的“经典控制台”选项](img/536134_1_En_7_Fig3_HTML.png)

图 7-3 显示一个上下文菜单的截图，包含工作表、仪表板、数据、市场、活动、管理以及帮助与支持等选项列表。它高亮显示了位于顶部的名为“工作表”的选项。

将打开一个新窗口，您需要在此使用与登录 Snowsight 用户界面相同的凭据，再次登录到您的 Snowflake 账户。

如果您的账户中未显示“经典控制台”选项，请点击左上角的用户名，选择“个人资料”，并将您的“默认体验”更改为“经典 UI”。登出 Snowflake，然后使用与登录 Snowsight 用户界面相同的凭据再次登录您的 Snowflake 账户。使用完经典 Web 界面后，请登出 Snowflake。下次您登录 Snowflake 账户时，将弹出一个窗口，要求您确认是否已将默认体验更改回 Snowsight。

经典 Web 界面窗口打开后，点击顶部一行的“数据库”图标，如图 7-4 所示。

![图7-4: 经典Web界面中的“数据库”图标](img/536134_1_En_7_Fig4_HTML.png)

图 7-4 显示一个菜单栏的截图，包含数据库、共享、市场、仓库、工作表和历史记录等图标。它高亮显示了数据库图标。

您的账户中的数据库列表将会出现。点击您创建了 `FRUITS` 表的数据库名称。随后将显示模式列表；点击您创建了 `FRUITS` 表的模式名称。最后，将显示表列表；点击 `FRUITS` 表。

然后，您将看到“加载表”选项，如图 7-5 所示。

![图7-5: 经典Web界面中的“加载表”选项](img/536134_1_En_7_Fig5_HTML.jpg)

图 7-5 截图高亮显示了“表”选项卡。底部的表包含 3 列 2 行。它显示了列名、序号和类型的详细信息。

点击“加载表”选项后，将出现一个向导，引导您完成后续步骤。

第一步是选择您想要用于加载数据的仓库。如果您使用的是 30 天免费 Snowflake 试用账户，下拉列表中应该会有默认的 `COMPUTE_WH` 仓库可用。选择此仓库，然后点击“下一步”。

“源文件”窗口将出现，如图 7-6 所示。

![图7-6: 经典Web界面中的“加载数据”向导](img/536134_1_En_7_Fig6_HTML.png)

图 7-6 显示一个向导的截图，标题为“加载数据”。它在顶部表示了 4 个选项卡，其中“源文件”被选中。在底部，它选择了“从您的计算机加载文件”旁边的单选按钮。底部有“取消”、“上一步”和“下一步”三个按钮。

在“从您的计算机加载文件”单选按钮处，点击“选择文件…”按钮。在本地文件系统中导航至 `fruitbasket.csv` 文件，并点击“打开”以上传它。然后在向导中点击“下一步”。

“文件格式”窗口将出现，如图 7-7 所示。

![图7-7: 经典Web界面中的“加载数据”向导](img/536134_1_En_7_Fig7_HTML.png)

图 7-7 显示一个向导的截图，标题为“加载数据”。它在顶部表示了 4 个选项卡，其中“文件格式”被选中。底部的文本框显示 `fruit format`。底部有 4 个按钮，其中“加载”按钮被选中。

由于您之前已经创建了 `FRUIT_FORMAT` 文件格式，它应该出现在下拉列表中供您选择。或者，您可以点击 + 按钮，随后将出现另一个窗口，您可以在其中根据需要定义新的文件格式。

选择文件格式后，点击“下一步”。“加载选项”窗口将出现，如图 7-8 所示。

![图7-8: 经典Web界面中的“加载数据”向导](img/536134_1_En_7_Fig8_HTML.png)

图 7-8 显示一个向导的截图，标题为“加载数据”。它在顶部表示了 4 个选项卡，其中“加载选项”被选中。它选择了在解析文件时遇到错误则停止加载、回滚并返回错误的选项。

根据您希望如何处理任何潜在错误，选择您首选的加载选项。最后，点击“加载”按钮。CSV 文件中的数据将被加载到表中。您还将看到一条消息，通知您数据正在被加密，Snowflake 在加载数据时始终会这样做。加载完成后，将出现一个窗口，显示加载了多少行。

在“加载数据”向导的任何一个窗口中，您都可以点击左下角的“显示 SQL”超链接。这将显示向导在后台生成并在加载过程中执行的 SQL 语句。SQL 可能看起来像这样：

```sql
PUT file://mycsvfiles/fruitbasket.csv @FRUITS/ui1663266395049
COPY INTO FRUITS FROM @/ui1663266395049
FILE_FORMAT = 'FRUIT_FORMAT'
ON_ERROR = 'ABORT_STATEMENT'
PURGE = TRUE;
```

如您所见，生成的 SQL 包含了使用您在向导中选择的选项的 `PUT` 和 `COPY` 命令。`PUT` 和 `COPY` 命令将在本章后面更详细地描述。

## 从云存储加载数据

要加载托管在云存储提供商文件中的数据，您可以使用任何受支持的提供商，包括 Amazon S3、Google Cloud Storage 或 Microsoft Azure，无论您的 Snowflake 账户托管在哪个云平台上。

> **注意**
> 要跟随本节中的示例操作，您必须拥有其中一个受支持的云存储提供商的访问权限。如果您还没有账户，可以注册任何提供商的免费试用账户。

以下示例使用 Microsoft Azure，但使用 Amazon S3 或 Google Cloud Storage 时的过程类似。

### 创建外部阶段

命名的外部阶段是在模式中创建的数据库对象。此对象存储指向云存储中文件的 URL、用于访问云存储账户的设置或凭据，以及可选设置（如描述暂存文件格式的选项）。对于此示例，使用 `CREATE STAGE` 命令创建一个名为 `MY_CSV_STAGE` 的阶段，如下所示：

```sql
create stage MY_CSV_STAGE
URL = 'azure://csvcontainer.blob.core.windows.net/csvfiles/'
CREDENTIALS = (AZURE_SAS_TOKEN = '?sv=...%3D')
file_format = (format_name = 'fruit_format');
```

通过此命令，您已创建一个名为 `MY_CSV_STAGE` 的外部阶段，其 URL 指向 Microsoft Azure blob 存储上名为 `CSVCONTAINER` 的存储容器，以及名为 `CSVFILES` 的路径（文件托管于此）。您还提供了一个 SAS 令牌，该令牌用作凭据，将允许 Snowflake 访问该 Microsoft Azure 存储容器。

有关如何为您选择的存储提供商配置访问凭据的说明，请参阅该云提供商的文档。有关针对每个支持的云存储提供商的 `CREATE STAGE` 命令的具体语法，请参阅此 Snowflake 文档：

[`https://docs.snowflake.com/en/sql-reference/sql/create-stage.html`](https://docs.snowflake.com/en/sql-reference/sql/create-stage.html)

> **注意**：尽管您可以将数据从任何云存储提供商加载到任何 Snowflake 账户，而不受托管 Snowflake 账户的云平台限制，但请注意，当从与您的 Snowflake 账户所在区域或云平台不同的云存储服务中的文件加载数据时，可能会产生一些数据传输费用。

要将数据加载到 Snowflake 中，数据文件必须上传到云存储提供商的位置。这可以使用云存储服务支持的工具来完成。对于此示例，您将手动把示例 CSV 文件 `fruitbasket.csv` 上传到 Microsoft Azure blob 存储容器 `CSVCONTAINER` 中名为 `CSVFILES` 的路径下。

上传文件后，您可以使用 `LIST` 命令查看外部阶段 `MY_CSV_STAGE` 的内容，如下所示：

```sql
list @my_csv_stage;
```

此命令将生成外部阶段中所有文件的列表，连同它们的大小、MD5 哈希值以及文件最后修改的日期，如图 7-9 所示。

![图7-9: LIST命令输出示例](img/536134_1_En_7_Fig9_HTML.png)

图 7-9 显示一个包含 3 列 1 行的表格，表示一个 CSV 文件的名称及其大小和 MD5 的详细信息。

# 图 7-9：外部阶段中的文件列表

## 目录表

目录表是与内部或外部阶段关联的隐式对象。可以在使用 `CREATE STAGE` 命令创建阶段时添加目录表，也可以稍后使用 `ALTER STAGE` 命令添加。例如，要将目录表添加到您之前创建的 `MY_CSV_STAGE` 阶段，请使用以下命令：

```
alter stage my_csv_stage set directory = (enable = true);
```

目录表存储阶段中每个数据文件的元数据。如果您的云存储中提供了事件消息服务，您可以使用它自动刷新目录表的元数据。如果没有，则必须使用 `ALTER STAGE` 命令中的 `REFRESH` 关键字手动刷新元数据，如下所示：

```
alter stage my_csv_stage refresh;
```

执行此命令将同步目录表中的元数据与外部阶段中定位的文件。

您可以使用以下命令查询目录表，以检索阶段中文件的 URL 列表及其相对路径、大小、文件最后修改日期、md5 哈希和 ETag：

```
select * from directory (@my_csv_stage);
```

## 使用 COPY 命令

一旦数据在云存储位置可用并通过阶段被 Snowflake 识别，您就可以使用 `COPY` 命令将其加载到表中。

数据文件不需要具有与目标表相同数量和顺序的列。您可以在加载过程中执行简单的转换，例如：

*   重新排序列
*   省略不需要的列
*   转换为不同的数据类型
*   截断超出目标列长度的字符串

要将已在名为 `MY_CSV_STAGE` 的外部阶段中暂存的示例文件 `fruitbasket.csv` 加载到名为 `FRUITS` 的目标表中，您可以使用以下 `COPY` 命令：

```
copy into fruits
from @my_csv_stage
file_format = (format_name = 'fruit_format');
```

此命令将查找 `MY_CSV_STAGE` 阶段中的所有文件，并使用您之前定义的 `FRUIT_FORMAT` 文件格式将它们加载到 `FRUITS` 目标表中。

`COPY` 命令可以多种方式使用，具有许多不同的选项和参数。您可以在此处的 Snowflake 文档中查看所有选项：

[`https://docs.snowflake.com/en/sql-reference/sql/copy-into-table.html`](https://docs.snowflake.com/en/sql-reference/sql/copy-into-table.html)

让我们看看使用 `COPY` 命令与示例文件的几种不同方式。

如果您尚未创建文件格式，可以在 `COPY` 命令中提供格式，如下所示：

```
copy into fruits
from @my_csv_stage
file_format = (type = csv field_delimiter = ';' skip_header = 1);
```

如果您尚未创建外部阶段，可以在 `COPY` 命令中提供对象存储位置和凭据，如下所示：

```
copy into fruits
from 'azure://csvcontainer.blob.core.windows.net/csvfiles/'
CREDENTIALS = ( AZURE_SAS_TOKEN = '?sv=...%3D')
file_format = (format_name = 'fruit_format');
```

您也可以混合搭配选项。例如，您可以在阶段定义中或在 `COPY` 命令中提供文件格式。

### 复制选项

您还可以向 `COPY` 命令添加选项来控制加载行为。一些最有用的选项包括：

*   `ON_ERROR`：当加载过程中发生错误时，您可以指示 Snowflake 继续加载、跳过该文件或中止加载过程。
*   `SIZE_LIMIT`：您可以指定给定 `COPY` 语句要加载的最大数据量。
*   `PURGE`：您可以根据是否要在加载后从阶段中删除数据文件，将此选项设置为 true 或 false。
*   `MATCH_BY_COLUMN_NAME`：此选项允许将半结构化数据加载到目标表中与数据所表示的相应列匹配的列中。
*   `ENFORCE_LENGTH`：您可以根据是否要截断超出目标列长度的字符串，将此选项设置为 true 或 false。

使用一些复制选项，您可以构建一个 `COPY` 语句，以在加载后从阶段清除已加载的文件，并在出现错误时跳过文件，如下所示：

```
copy into fruits
from @my_csv_stage
file_format = (format_name = 'fruit_format')
on_error = skip_file
purge = true;
```

复制选项可以在不同位置指定，并按以下优先级顺序应用：

*   在加载数据时的 `COPY` 命令中
*   在命名的阶段定义中，通过在 `CREATE STAGE` 命令中设置 `COPY_OPTIONS`
*   在表定义中，通过在 `CREATE TABLE` 命令中设置 `STAGE_COPY_OPTIONS`

如果您在多个位置设置了 `COPY` 选项，只要它们不互相覆盖，所有选项都将被使用。如果它们确实相互覆盖，则将按此处描述的优先级顺序使用。

### 文件列表

`COPY` 命令包含一个 `FILES` 参数，允许您通过文件名选择要加载的文件。

您可以提供一个文件名列表，例如：

```
copy into fruits
from @my_csv_stage
files = ('fruitbasket.csv')
file_format = (format_name = 'fruit_format');
```

除了文件列表，您还可以指定路径以进行更精确的选择。

`COPY` 命令还支持 `PATTERN` 参数，该参数允许您使用正则表达式进行模式匹配来选择文件。例如，要加载所有扩展名为 CSV 的文件，请使用以下命令：

```
copy into fruits
from @my_csv_stage
pattern = '.*\\.csv'
file_format = (format_name = 'fruit_format');
```

**注意**
请记住，`PATTERN` 参数接受的是正则表达式，而不是简单的通配符匹配。因此，您必须用反斜杠转义点号，并用另一个反斜杠转义反斜杠本身，如前面的示例所示。

#### 防止数据重复

`COPY` 命令确保每个文件只被加载一次，从而防止数据重复。为此，Snowflake 会为每个加载数据的表维护元数据，包括：

*   文件名
*   文件大小
*   文件 ETag
*   文件中的行数
*   最后加载时间戳
*   加载过程中的错误（如果有）

加载元数据会保留 64 天。记住这一点很重要，因为如果文件最初暂存或最后修改是在 64 天前（含）之内，`COPY` 命令会知晓其加载状态，不会不必要地重新加载数据。

如果文件最初暂存或最后修改是在 64 天前，但以下任一事件发生在 64 天前之内，Snowflake 仍然可以确定加载状态：

*   文件已成功加载
*   表的初始数据集已加载

然而，如果文件最初暂存或最后修改是在 64 天前 *并且* 表的初始数据集加载也是在 64 天前，`COPY` 命令就无法明确判断文件是否已被加载。在这种情况下，默认的 Snowflake 行为是不加载该文件，以防数据已经加载过而导致重复。

要更改此默认行为，您可以在 `COPY` 命令中将 `LOAD_UNCERTAIN_FILES` 关键字设置为 `TRUE`。另一种确保数据总是被加载的方法是使用 `FORCE` 关键字，它将忽略任何有关先前加载的现有元数据，加载所有文件。

如果您尝试使用与之前相同的 `COPY` 命令第二次将 `fruitbasket.csv` 文件加载到 `FRUITS` 表：

```
copy into fruits
from @my_csv_stage
files = ('fruitbasket.csv')
file_format = (format_name = 'fruit_format');
```

数据将不会再次加载。相反，返回的状态将是 `LOAD_SKIPPED`，消息将是 `"File was loaded before"`。

#### 使用 COPY 命令前的验证

在使用 `COPY` 命令加载数据之前，您可以验证文件中的数据是否能无错误地加载。您可以使用 `VALIDATION_MODE` 参数以验证模式执行 `COPY` 命令。该参数接受以下值：

*   `RETURN_n_ROWS`。将参数中的 `_n_` 替换为一个整数值，指定将验证多少行。验证将在遇到第一个错误时失败。
*   `RETURN_ERRORS`。验证将返回 `COPY` 语句中指定的所有文件中的所有错误。

# Snowflake 数据加载详解

## 验证与清理

### 验证模式
`RETURN_ALL_ERRORS` 是一种验证模式。验证将返回 `COPY` 语句中指定的所有文件中的所有错误，包括先前加载中部分加载文件的错误。

例如，要在实际加载任何数据之前验证示例 `fruitbasket.csv` 文件是否能成功加载，您可以使用以下命令：

```
copy into fruits
from @my_csv_stage
files = ( 'fruitbasket.csv' )
file_format = (format_name = 'fruit_format')
validation_mode = return_errors;
```

### 清除暂存文件
可以使用以下方法从 Snowflake 阶段删除暂存的文件：
*   在 `COPY` 命令中使用 `PURGE` 关键字。这将从阶段中移除已成功加载的文件。
*   在加载完成后执行 `REMOVE` 命令。

Snowflake 建议在成功加载文件后将其从阶段中移除，原因有二：
*   确保文件不会被再次加载。
*   减少 `COPY` 命令必须扫描的阶段中的文件数量。这有助于识别尚未加载的文件，从而提高数据加载性能。

### 加载历史记录
`INFORMATION_SCHEMA` 中的 `LOAD_HISTORY` 视图存储了使用 `COPY` 命令加载到表中的数据历史记录。例如，您可以使用以下命令查看所有为加载数据到 `FRUITS` 表而执行的 `COPY` 命令：

```
select *
from INFORMATION_SCHEMA.LOAD_HISTORY
where table_name = 'FRUITS';
```

## 从本地文件系统加载
从本地文件系统加载数据分两步执行：
1.  使用 `PUT` 命令将数据文件上传到 Snowflake 内部阶段。
2.  使用 `COPY` 命令将暂存文件的内容加载到表中。

### 内部阶段的类型
您可以像创建外部阶段一样创建内部命名阶段。还有一些自动分配给用户和表的内部阶段，您可以在加载前用于暂存文件。每种内部阶段的属性定义如下：
*   **用户阶段**：每个 Snowflake 用户都有一个用户阶段。它供单个用户暂存文件。这些文件中的数据可以加载到多个表中。
*   **表阶段**：在 Snowflake 中创建的每个表都有一个表阶段。它供多个用户暂存文件；这些文件中的数据可以加载到单个表中。
*   **命名阶段**：命名内部阶段是在模式中创建的数据库对象。它可供多个用户暂存文件；这些文件中的数据可以加载到多个表中。

您可以使用 `CREATE STAGE` 命令创建一个命名内部阶段，例如：
```
create stage my_internal_stage
file_format = (format_name = 'fruit_format');
```
文件格式可以在 `CREATE STAGE` 语句中指定，也可以省略；如果省略，则必须在稍后用于从该阶段加载数据的 `COPY` 命令中提供，类似于使用外部阶段时的情况。

为了帮助您在不同情况下选择使用哪种内部阶段类型，表 7-1 提供了每种阶段类型的使用时机及其引用方式的比较。

**表 7-1：内部阶段类型的使用时机与引用方式**

| 阶段类型 | 使用时机                               | 如何引用           |
| :------- | :------------------------------------- | :----------------- |
| 用户阶段 | 文件由单个用户访问，但数据可复制到多个表。 | `@~`               |
| 表阶段   | 文件由多个用户访问，但数据复制到单个表。 | `@%table_name`     |
| 命名阶段 | 文件由多个用户访问，且数据可复制到多个表。 | `@stage_name`      |

### 将文件加载到内部暂存区
您可以使用 SnowSQL 命令行界面中的 `PUT` 命令从本地文件系统上传文件到任意内部暂存区。

以下 `PUT` 命令分别将一个名为 `fruitbasket.csv` 的文件（位于本地文件系统的 `C:\mycsvfiles\` 文件夹中）上传到您的用户暂存区、与 `FRUITS` 表关联的表暂存区，以及名为 `MY_INTERNAL_STAGE` 的命名内部暂存区：

```
put file://C:\mycsvfiles\fruitbasket.csv @~;
put file://C:\mycsvfiles\fruitbasket.csv @%fruits;
put file://C:\mycsvfiles\fruitbasket.csv @my_internal_stage;
```

> **注意**：此示例将示例 CSV 文件加载到所有类型的内部暂存区仅用于说明目的。在实践中，您只会选择并使用其中一种内部暂存区类型。

要查看已上传到每个内部暂存区的文件列表，请使用 `LIST` 命令：
```
list @~;
list @%fruits;
list @my_internal_stage;
```

### 使用 COPY 命令
与外部暂存区类似，您使用 `COPY` 命令将数据从内部暂存区加载到 Snowflake 中的表。例如，要将已暂存的 `fruitbasket.csv` 文件从内部暂存区 `MY_INTERNAL_STAGE` 加载到 `FRUITS` 表，请执行此命令：
```
copy into fruits
from @my_internal_stage
file_format = (format_name = 'fruit_format');
```
可以使用 `COPY` 命令为外部暂存区设置的附加选项（例如复制选项、验证模式等）同样适用于内部暂存区。从暂存区清除文件以及 `LOAD_HISTORY` 视图也适用于内部暂存区。

Snowflake 为上传到任何内部暂存区的每个文件维护以下元数据：
*   文件名
*   文件大小
*   文件时间戳

Snowflake 会保留过去 14 天内所有已执行 `COPY` 命令的历史数据。如果需要，加载过程可以使用此元数据，这与为外部暂存区保留的元数据类似。

### 使用 Snowpipe 进行连续加载
除了按预定计划批量加载数据外，Snowflake 还支持在文件到达暂存区后立即从文件连续加载数据。此功能由 Snowpipe 提供。

Snowpipe 不使用用户管理的虚拟仓库的计算资源，而是使用 Snowflake 提供的计算资源，这些资源按秒计费。Snowflake 决定所需资源量，并根据工作负载无缝调整其规模。

Snowpipe 与批量数据加载的主要区别总结在表 7-2 中。

**表 7-2：Snowpipe 与批量数据加载的比较**

| 属性         | 批量数据加载                               | Snowpipe                                |
| :----------- | :----------------------------------------- | :-------------------------------------- |
| **身份验证** | 使用客户端支持的任何身份验证方法。         | 使用密钥对身份验证。                    |
| **加载历史** | 在元数据中保留 64 天。                     | 在元数据中保留 14 天。                  |
| **事务**     | 每次加载作为单个事务执行。                 | 根据数据量动态组合或拆分为单个或多个事务。 |
| **计算资源** | 使用用户管理的虚拟仓库。                   | 使用 Snowflake 提供的计算资源。         |
| **成本**     | 根据用于加载的用户管理的虚拟仓库计费。     | 根据 Snowflake 提供的计算资源按秒计费。 |

#### 检测暂存文件
为了让 Snowpipe 能够连续加载文件，它必须能够检测新到达的暂存文件。为此，它可以使用以下机制：
*   使用云消息传递
*   调用 Snowpipe REST 端点

云消息传递基于来自云存储提供商的事件通知，以通知 Snowpipe 新文件已可用。为确保不会丢失任何文件，特别是在短时间内到达大量文件时，Snowpipe 会将文件复制到队列中。然后，使用创建 Snowpipe 对象时提供的命令将文件加载到目标表中。

根据托管 Snowflake 账户的云平台不同，并非所有云存储服务都支持云存储消息传递。表 7-3 提供了在每个云平台上托管的 Snowflake 账户与支持自动化 Snowpipe 的云存储服务之间的映射关系。

**表 7-3：每个 Snowflake 平台支持的云存储服务**

| 云存储服务                         | Amazon Web Services | Google Cloud Platform | Microsoft Azure |
| :--------------------------------- | :------------------: | :-------------------: | :-------------: |
| **Amazon S3**                      |         是           |           否          |       否        |
| **Google Cloud Storage**           |         是           |           是          |       否        |
| **Microsoft Azure Blob Storage**   |         是           |           否          |       是        |
| **Microsoft Data Lake Storage Gen2** |         是           |           否          |       是        |
| **Microsoft Azure General-purpose v2** |         是           |           否          |       是        |

从表中可以明显看出，目前只有托管在 Amazon Web Services 上的 Snowflake 账户支持来自其他云提供商的通知。



## Snowpipe 概述

客户端应用程序可以使用带有 Snowpipe 对象名称和文件名列表的 REST 端点来调用 Snowpipe。与使用通知类似，管道对象检测到的新文件会进入加载队列。

Snowflake Kafka 连接器也支持连续数据加载。此连接器使用户能够连接到 Apache Kafka 服务器，从产生行流的 Kafka 主题读取数据，并将数据插入 Snowflake 表。

## Snowpipe 的文件大小调整

由于 Snowpipe 设计为在收到通知后几分钟内加载新数据，因此 Snowflake 建议用户遵循本章前面描述的批量加载的文件大小最佳实践和建议。一般经验法则是，当大约每分钟提供一个数据文件时，加载效率最佳。

当文件非常大时，从这些文件加载数据可能需要很长时间，特别是在还需要解压缩、解密或转换数据的情况下。这可能导致加载延迟。它还会使用更多的计算资源，从而导致更高的计费费用。

每个 Snowpipe 对象管理自己等待加载的文件队列。随着新文件到达，Snowpipe 会将它们追加到队列中。可能有多个进程从队列中拉取文件，因此文件可能不会按先旧后新的顺序加载。Snowpipe 不保证文件以它们到达暂存区的相同顺序加载到表中。

除了资源消耗外，管理 Snowpipe 加载队列中的文件也有开销费用。费用为每 1,000 个排队文件 0.06 个信用点。

## 防止数据重复

与 `COPY` 命令类似，Snowpipe 会跟踪文件加载元数据，以确保文件只加载一次，数据不会重复。使用 Snowpipe 加载的文件的加载历史记录会保留 14 天。

## 创建存储集成

在创建外部阶段时，用户必须提供访问云存储提供商的凭据。这些凭据可能很敏感，不应与大量用户共享。为了让用户无需知晓访问凭据即可访问外部云存储提供商中的文件，Snowflake 提供了存储集成对象。

Snowpipe 也需要存储集成，因为数据是持续加载的，无法持续提供访问外部存储位置的凭据。

存储集成对象由管理员创建，该对象封装了身份验证和访问信息。根据云提供商的不同，在存储集成对象中使用不同的参数来提供所需信息：

*   `AWS`。用于 S3 云存储的身份和访问管理 (IAM) 用户。
*   `GCS`。Snowflake 服务账户对外部云存储进行身份验证。
*   `Azure`。Azure 云存储的服务主体。

> **注意**
>
> 只有 Snowflake 账户管理员或拥有包含 `CREATE INTEGRATION` 权限角色的用户才能创建存储集成。对于 SnowPro Core 考试，您无需了解创建存储集成的详细信息，因为这是在高级考试中测试的内容。

## 创建管道

Snowpipe，简称管道，是 Snowflake 的一个对象，其中包含一个 `COPY` 语句，用于将数据从源数据文件暂存的位置加载到目标表。Snowpipe 可以加载结构化和半结构化数据。

创建管道的前提是配置云存储提供商中的事件通知。这将在有新文件到达时通知 Snowflake。可以使用以下云提供商的消息传递机制来配置通知：

*   `AWS`。配置 S3 事件通知，或创建一个 SNS 主题和一个订阅该主题的 SQS 队列。
*   `GCS`。配置 Pub/Sub 服务。
*   `Azure`。配置带有事件订阅的 Azure 事件网格。

例如，要使用 SNS 主题在 AWS 上创建管道，请使用此命令：

```sql
create pipe my_aws_snowpipe
auto_ingest = true
aws_sns_topic = ''
as
copy into fruits
from @my_csv_stage
file_format = (format_name = 'fruit_format');
```

`AUTO_INGEST` 参数必须设置为 `TRUE`，以允许管道接收从 S3 存储桶发送到 SQS 队列的事件通知（当有新文件可用时）。

在 Azure 和 GCS 中，您必须在 Snowflake 中配置一个通知集成对象。在 GCS 中，通知集成包含配置 Pub/Sub 服务时设定的订阅名称。在 Azure 中，通知集成包含配置事件网格时设定的队列 URL 和租户 ID。

例如，要在 Azure 或 GCS 上创建管道，请使用此命令：

```sql
create pipe my_snowpipe
auto_ingest = true
integration = ''
as
copy into fruits
from @my_csv_stage
file_format = (format_name = 'fruit_format');
```

请注意，此示例使用了您在本章前面创建的 `MY_CSV_STAGE` 外部阶段。Snowpipe 的外部阶段创建与从云存储批量加载的外部阶段创建相同。

一旦创建了管道，它将开始加载新到达的文件。要加载管道创建之前已存在于存储中的文件，请在 `ALTER PIPE` 命令中使用 `REFRESH` 选项：

```sql
alter pipe my_snowpipe refresh;
```

要检查管道的状态，可以使用 `SYSTEM$PIPE_STATUS` 函数。例如：

```sql
select system$pipe_status('my_snowpipe');
```

此函数返回一个包含名称/值对的 JSON 对象，例如管道执行状态、最旧文件的时间戳、待处理文件计数等。

您可以通过在 `ALTER PIPE` 命令中将 `PIPE_EXECUTION_PAUSED` 参数设置为 `TRUE` 或 `FALSE` 来暂停或恢复管道：

```sql
alter pipe my_snowpipe set PIPE_EXECUTION_PAUSED = true;
```

## 删除暂存文件

Snowpipe 不支持在数据加载到目标表后删除暂存文件的功能。它没有像用于批量加载的 `COPY` 命令中的 `PURGE` 选项。

要在 Snowpipe 加载数据后删除暂存文件，您有以下选择：

*   手动执行 `REMOVE` 命令来删除文件，或安排一个进程定期执行此命令。
*   使用云提供商提供的开发或数据生命周期工具实现您自己的功能。

## 使用外部表加载数据

作为数据加载的替代方案，您可以定义外部表，从而能够使用常规的 Snowflake SQL 语句查询存储在外部云存储中的数据。数据物理存储在外部云存储位置，但对 Snowflake 用户可见，就像 Snowflake 中的任何其他表一样。因为外部数据不由 Snowflake 管理，所以无法使用 SQL 查询删除或修改它。

例如，要创建一个名为 `FRUITS_EXT` 的外部表，它表示位于 `MY_CSV_FILES` 外部阶段中的 `fruitbasket.csv` 文件，您可以使用以下命令：

```sql
create external table fruits_ext (
fruit_name varchar(100) as (value:c1::varchar),
fruit_type varchar(100) as (value:c2::varchar),
file_name varchar as metadata$filename)
with location = @my_csv_stage
file_format = (format_name = 'fruit_format')
auto_refresh = false;
```

`value:c1::varchar` 表示法指的是暂存表中的第一列，如 `c1` 所示。类似地，第二列由 `c2` 表示，依此类推。`VALUE` 关键字是每一行的 JSON 表示形式。`::varchar` 结构是将 JSON 的 `VARIANT` 数据类型转换为将在外部表中使用的 `VARCHAR` 数据类型的类型转换。`METADATA$FILENAME` 是每个阶段中的一个伪列，包含文件名和路径。

`CREATE EXTERNAL TABLE` 命令中的 `AUTO_REFRESH` 参数，即使设置为 `TRUE`，也仅在配置了通知时才有效，类似于本章前面解释的 Snowpipe。如果没有通知服务，您必须手动刷新外部表。否则，它将无法检测到云存储中到达的任何新数据。为此，您可以在 `ALTER TABLE` 命令中使用 `REFRESH` 关键字，如下所示：

```sql
alter external table fruits_ext refresh;
```

您可以使用 SQL 语句查询外部表，例如：

```sql
select *
from fruits_ext;
```

此查询返回如图 7-10 所示的数据。

![img/536134_1_En_7_Fig10_HTML.png](img/536134_1_En_7_Fig10_HTML.png)

图 7-10 外部表的内容

如图 7-10 所示，外部表默认包含 `VALUE` 列。

由于访问存储在云位置的数据时存在网络开销，查询外部表可能会很慢。为了提高查询性能，您可以在外部表上创建物化视图。物化视图将在第 8 章中更详细地描述。

## 数据卸载



与数据加载类似，Snowflake 支持将数据从数据库表批量卸载到各种文件格式中，包括 CSV 或 TSV 等分隔文件，以及 JSON 和 Parquet 文件。将数据卸载到文件的过程与加载过程基本相同，只是方向相反：

1. 使用 `COPY` 命令将数据从 Snowflake 数据库表复制到 Snowflake 内部或外部暂存区的一个或多个文件中。

2. 当卸载到内部暂存区时，使用 `GET` 命令从暂存区下载文件，其工作方式与 `PUT` 命令相反。当卸载到外部暂存区时，可以使用云存储提供商提供的任何可用工具来下载数据文件。

数据加载和卸载之间存在一些差异。其中一个差异是，卸载数据时，您不限于卸载单个表。相反，您可以在 `COPY` 命令中指定一个 `SELECT` 语句。查询的结果将被写入输出文件。

### 卸载到单个或多个文件

卸载数据时，您可以创建单个文件或多个文件。当您卸载一个非常大的表，并且不希望所有数据都卸载到单个文件中时，这尤其有用。您可以通过 `COPY` 命令将关键字 `SINGLE` 设置为 `TRUE` 或 `FALSE`，以指示您希望将数据卸载到单个文件还是多个文件。

当您选择卸载到多个文件时，每个文件都将具有唯一的名称。如果在 `COPY` 命令中指定了路径，您可以定义一个文件名前缀，该前缀将用于所有文件名。如果未指定前缀，Snowflake 将使用 `data_` 作为文件名的前缀。将为每个文件名附加一个后缀，以确保文件名是唯一的，即使卸载过程在多个并行线程中执行也是如此。后缀可能采用 `0_1_0` 或类似形式。

当将数据卸载到多个文件时，您还应使用 `COPY` 命令为 `MAX_FILE_SIZE` 关键字提供一个值，以定义每个文件的最大大小。

### 使用 COPY 和 GET 命令

此示例展示了如何从您之前加载的 `FRUITS` 表中卸载数据。首先执行 `COPY` 命令，将表的内容复制到名为 `MY_INTERNAL_STAGE` 的内部暂存区中的文件。使用此命令执行操作：

```
copy into @my_internal_stage/fruitoutput.csv
from fruits
file_format = (format_name = 'fruit_format')
single = true;
```

输出文件名为 `fruitoutput.csv`，并且 `SINGLE` 选项设置为 `TRUE`，因此只会创建一个文件。您必须使用文件格式，以便 Snowflake 知道以何种格式卸载数据。在前面的示例中，您使用了之前创建的 `FRUIT_FORMAT`。但您也可以使用任何其他格式来更改此输出格式。

除了从表中卸载数据外，您还可以使用查询卸载数据。例如，要将指定的 SQL `SELECT` 语句的结果卸载到名为 `fruitsummary.csv` 的输出文件中，您可以执行以下命令：

```
copy into @my_internal_stage/fruitsummary.csv
from (select fruit_name, count(*) as cnt
from fruits group by fruit_name)
file_format = (format_name = 'fruit_format')
single = true;
```

一旦输出文件位于内部暂存区中，您就可以通过在 SnowSQL 中执行 `GET` 命令将其下载到本地文件系统，如下所示：

```
get @my_internal_stage/fruitoutput.csv file://C:\mycsvfiles\;
```

在 `GET` 命令中，内部暂存区名称指定为 `MY_INTERNAL_STAGE`，暂存文件名称为 `fruitoutput.csv`。此示例还指定了您希望文件下载到的本地文件系统位置 `C:\mycsvfiles\`。

## 总结

本章描述了用于将数据加载到 Snowflake 的文件格式和文件属性。它回顾了将数据批量加载到 Snowflake 的不同方法，例如使用 Web 界面加载、从云存储加载以及从本地文件系统加载。它描述了用于暂存、加载和清除数据的命令。还讨论了使用 Snowpipe 进行连续加载，并探讨了创建外部表作为加载数据的替代方法。最后，本章回顾了将数据从 Snowflake 卸载到数据文件的方法。

下一章将介绍 Snowflake 中的各种数据转换功能。

## 8. 数据转换

Snowflake 支持标准 SQL，包括分析扩展。本章不回顾基本的 SQL 命令；而是介绍一些 Snowflake 特有的 SQL 扩展。这些扩展适用于标准数据、半结构化数据和非结构化数据。

本章首先解释可用于标准数据的 Snowflake 数据抽样和估计函数。它演示了如何在 Snowflake 中后处理查询结果。然后，本章重点介绍半结构化数据，包括回顾用于存储半结构化数据的数据类型，以及加载和查询功能。它还讨论了处理非结构化数据。

最后，本章描述了物化视图，可用于提高由常见、重复的查询模式组成的工作负载的性能。

## 数据抽样

Snowflake 的 `SAMPLE` 函数（或同义词 `TABLESAMPLE`）从表中返回随机选择的行样本。您可以指定一个值，表示从表中返回的总行数的百分比。

例如，要从 Snowflake 示例数据库中的 `ORDERS` 表抽样百分之十的行，您可以执行以下命令：

```
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.ORDERS
sample (10);
```

除了按行抽样外，您还可以按块抽样，这将返回表中指定百分比的块。要按块抽样，请在 `SAMPLE` 函数后包含 `BLOCK` 关键字。

您也可以抽样固定数量的行。在这种情况下，返回指定的确切行数。如果表包含的行数少于指定的抽样值，则返回表中的所有行。例如，要从 `ORDERS` 表中抽样一百万行，请执行以下命令：

```
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.ORDERS
sample (1000000 rows);
```

注意

`SAMPLE` 关键字应用于查询正在从中选择的表。当查询包含过滤条件时，`WHERE` 子句在 `SAMPLE` 关键字之后执行。

## 估计函数

当您处理非常大的数据集并希望获得可以快速计算的近似结果时，估计函数非常有用。这代替了等待精确结果，后者可能需要更长的计算时间并消耗更多信用点。各个估计函数将在以下部分中描述。

### 计算不同值的数量

要计算选定列中具有不同值的行的精确数量，您可以使用带有 `DISTINCT` 关键字的 `COUNT` 函数。使用 Snowflake 示例数据库中的 `ORDERS` 表，执行以下命令：

```
select COUNT(DISTINCT o_custkey)
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.ORDERS;
```

该查询返回值 `999,982`。如果您只需要不同值的近似计数，可以使用 `APPROX_COUNT_DISTINCT` 函数，如下所示：

```
select APPROX_COUNT_DISTINCT(o_custkey)
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.ORDERS;
```

该近似查询的执行速度明显快于精确查询，并返回 `1,004,519`。该值与上一个查询返回的值有些不同，但作为近似值，它已经足够接近了。

### 估算两个或多个集合的相似度

估算两个表的相似度对于比较两个非常大的表非常有用。例如，当你将数据从源加载到目标后，想要验证表中的数据是否一致。你可以计算两个表之间的相似系数来判断数据的匹配程度，而不用逐行比较表。

当表完全匹配时，相似系数等于 1；当表完全不匹配时，相似系数等于 0。0 到 1 之间的任何值都表示表的匹配程度。

为了计算近似相似度，Snowflake 对你要比较的每个数据集使用 `MinHash` 函数。让我们计算 Snowflake 示例数据库中 `ORDERS` 表的两个样本数据集的近似相似度，其中每个样本数据集代表从表中随机选择的 50% 的行。

要构建此查询，首先使用以下命令从 `ORDERS` 表中随机选择 50% 的行：

```sql
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.ORDERS
sample (50);
```

然后，使用以下命令计算此样本的 `MinHash`：

```sql
select MINHASH(100, *) mh from (
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.ORDERS
sample (50)
);
```

`MinHash` 函数接受两个参数。第一个参数是将在计算中使用的哈希函数的数量。Snowflake 建议使用 100，如上一个查询所示。你可以尝试其他值（最多 1024）以获得不同的结果。`MinHash` 函数的第二个参数是要用于计算的列列表。此示例指定 `*`，因为你想基于所有列计算相似度。

最后，你通过使用 `APPROXIMATE_SIMILARITY` 函数处理两个数据集的 `MinHash` 将所有内容组合在一起，其中每个数据集代表 `ORDERS` 表中 50% 的随机样本行：
```sql
select APPROXIMATE_SIMILARITY(mh) from
(
select MINHASH(100, *) mh from (
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.ORDERS
sample (50)
)
union
select MINHASH(100, *) mh from (
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.ORDERS
sample (50)
)
);
```

此查询的结果大约是 0.4。由于你使用的是行的随机样本，每次执行查询时都会得到略有不同的结果。该结果表明，在 0 到 1 的范围内，两个数据集的相似度大约为 0.4。

### 估算频繁出现的值

在数据分析中，经常需要计算表中某列值的频率。作为一个例子，使用 Snowflake 示例数据库中的 `PART` 表，你将检查使用前十个容器的零件数量（按降序排列）。

为了使结果更有趣，你将过滤选择 `P_SIZE` 列值为 33 且 `P_BRAND` 列等于 `'Brand#44'` 的行。此分析的查询如清单 8-1 所示。

```sql
select top 10 p_container, count(*) as cnt
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.PART
where p_size = 33 and p_brand = 'Brand#44'
group by p_container
order by 2 desc;
```
清单 8-1

检索使用前十个容器的零件数量的查询

执行清单 8-1 中的查询的结果如表 8-1 所示。

表 8-1

使用前十个容器的零件数量

| `P_CONTAINER` | `CNT` |
| --- | --- |
| `MED CAN` | 68 |
| `WRAP JAR` | 53 |
| `SM BAG` | 52 |
| `MED PKG` | 51 |
| `SM JAR` | 47 |
| `SM PACK` | 47 |
| `LG PACK` | 47 |
| `WRAP BAG` | 46 |
| `LG PKG` | 46 |
| `WRAP BOX` | 46 |

当你处理非常大的数据集时，计算值频率的查询可能需要很长时间才能执行。Snowflake 提供了一种更高效的方法来估计大数据集中近似的频繁值。

例如，要计算使用前十个容器的近似零件数量，你可以使用 `APPROX_TOP_K` 函数：
```sql
with containers as (
select APPROX_TOP_K(p_container, 10, 35) as containers_result
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.PART
where p_size = 33 and p_brand = 'Brand#44'
)
select value[0]::varchar as container,
value[1]::integer as cnt
from containers, lateral flatten(containers_result)
order by 2 desc;
```

`APPROX_TOP_K` 函数的第一个参数是你要计算频率的列名。此示例使用 `P_CONTAINER`。第二个参数指示你将为多少个不同的值计算近似频率。此示例使用十，因为你正在计算前十个容器的频率。

第三个参数由 Snowflake 内部使用，定义在执行计算时将考虑的不同值的最大数量。当你选择的值远大于值的总数时，近似值会更准确。此示例使用 35，但你可以尝试不同的值并查看准确性的差异。

`APPROX_TOP_K` 的结果是 JSON 格式。为了格式化结果使其类似于表 8-2，你可以在查询中添加 `LATERAL FLATTEN` 功能（`LATERAL FLATTEN` 语法将在本章后面介绍）。

表 8-2

使用前十个容器的近似零件数量

| `P_CONTAINER` | `CNT` |
| --- | --- |
| `MED CAN` | 68 |
| `WRAP JAR` | 56 |
| `LG PACK` | 51 |
| `LG BAG` | 50 |
| `SM BAG` | 50 |
| `SM JAR` | 49 |
| `MED PKG` | 48 |
| `WRAP BOX` | 48 |
| `WRAP BAG` | 47 |
| `SM PACK` | 46 |

正如你在表 8-2 中看到的，近似计数与表 8-1 中使用的查询结果接近，但不完全匹配。

### 百分位值估算

百分位值的定义是一个低于该值的数值占比达到特定百分比的数。更具体地说，如果一张表中的某列包含 `N` 个值，那么该列的 `K` 百分位是一个使得 `N*K` 个数字低于此数的数值。

Snowflake 提供了 `PERCENTILE_CONT` 函数，可用于计算百分位值。例如，要使用表 8-1 中展示的前十名容器来找出零件数量的第 50 百分位（或 0.5）值，您可以执行以下 SQL 查询（使用清单 8-1 中的查询作为名为 `CONTAINER_FREQUENCY` 的公共表表达式）：
```sql
with CONTAINER_FREQUENCY as (
select top 10 p_container, count(*) as cnt
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.PART
where p_size = 33 and p_brand = 'Brand#44'
group by p_container
order by 2 desc
)
select PERCENTILE_CONT(0.5) within group (order by cnt)
from CONTAINER_FREQUENCY;
```

结果为 47。您可以直观地验证该结果位于 `CNT` 列的中间位置，如表 8-1 所示。

当您处理非常大的表并希望快速计算近似的百分位值时，可以使用 `APPROX_PERCENTILE` 函数：
```sql
with CONTAINER_FREQUENCY as (
select top 10 p_container, count(*) as cnt
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.part
where p_size = 33 and p_brand = 'Brand#44'
group by p_container
order by 2 desc
)
select APPROX_PERCENTILE(cnt, 0.5)
from CONTAINER_FREQUENCY;
```

结果再次为 47。这个估计的百分位值与通过 `PERCENTILE_CONT` 函数计算出的精确百分位值相同。因为您是出于说明目的而使用了一个小数据集，所以估计结果与精确结果相同并不奇怪。然而，近似函数旨在用于非常大的数据集。在这种情况下，估计结果很可能与精确结果不同，并且会计算得更快。

### 查询结果后处理

Snowflake 支持一项有用的功能，允许您对已执行查询的结果进行进一步处理。后处理可以使用 `RESULT_SCAN` 表函数来执行。该函数将先前查询的结果作为表返回，该表可在新查询中使用。

例如，执行带有 `PARAMETERS` 关键字的 `SHOW` 命令以显示帐户中的所有参数：
```sql
show parameters in account;
```

此语句的结果是一个包含帐户参数及其属性的长列表。您可以使用 SQL 查询对这些结果进行后处理，例如，选择参数值已从默认值更改的行：
```sql
select "key", "value", "default"
from TABLE(RESULT_SCAN(LAST_QUERY_ID()))
where "value" <> "default";
```

此示例使用 `RESULT_SCAN()` 函数，以 `LAST_QUERY_ID()` 作为参数，来对最后执行的查询结果进行后处理。或者，您也可以提供先前执行的查询的查询 ID 作为参数值。该示例还对 `RESULT_SCAN()` 函数应用了 `TABLE()` 函数，以便可以像查询表一样查询结果。此查询的输出可能类似于图 8-1（根据您的设置，您的结果可能有所不同）。

![](img/536134_1_En_8_Fig1_HTML.png)

该表有三列两行。列名分别是 `key`、`value` 和 `details`。第一行是 `ODBC QUERY RESULT FORMAT`、`ARROW` 和 `JSON`。第二行是 `SNOW PARK USE SCOPED TEMP OBJECTS`、`false` 和 `true`。

**图 8-1**

对 `SHOW PARAMETERS` 命令进行后处理后的结果

**注意**

`SHOW` 命令中的列名通常以小写形式存储，这意味着您必须使用双引号来访问它们。

## 半结构化数据

与具有列的表等结构化数据不同，半结构化数据不遵循预定义的模式。各种类型的半结构化数据可以包含标签、名称、键、标签或其他标识数据中各个实体的关键字。此外，半结构化数据可能是嵌套的，并且其结构可能随时间演变。

### 支持的半结构化数据格式

Snowflake 支持存储和查询以下半结构化数据格式：

*   JSON

*   Avro

*   ORC

*   Parquet

*   XML

如第 3 章所述，用于存储半结构化数据的数据类型包括 `ARRAY`、`OBJECT` 和 `VARIANT`。

**注意**

别忘了，`VARIANT` 值的最大长度是 16MB。

让我们简要回顾一下每种半结构化数据格式，并看看 Snowflake 如何支持它们。

`JSON`（JavaScript Object Notation 的缩写）是表示为对象的名称/值对的集合。这些对象包含表示为数组的值列表。JSON 语法使用以下分隔符：

*   对象用花括号 `{}` 括起来

*   名称和值用冒号 `:` 分隔

*   名称/值对用逗号 `,` 分隔

*   数组用方括号 `[]` 括起来

使用这些分隔符，您可以构建一个示例 JSON 对象，该对象括在花括号中，包含两个由逗号分隔的名称/值对。名称必须用双引号括起来。如果值以字符串形式提供，则也必须用双引号括起来，如下所示：

```
{"fruit": "Apple", "color": "Red"}
```

名称/值对中的值可以包含大多数常见数据类型，例如字符串、数字、布尔值、数组以及嵌套对象。值也可能包含 `null`。

让我们也构建一个示例 JSON 数组。您将把它括在方括号中，数组的内容将由几个用逗号分隔的对象表示，例如：

```
[
{"fruit": "Apple", "color": "Red"},
{"fruit": "Lemon", "color": "Yellow"},
{"fruit": "Grape", "color": "Blue"}
]
```

`Avro` 是一种面向行的数据序列化框架，最初是为 Apache Hadoop 生态系统开发的。它使用 JSON 表示法以二进制格式序列化数据。数据和模式都包含在输出格式中，这使得反序列化更容易。

由于 `Avro` 模式使用 JSON 表示法，您可以使用与查询 JSON 数据相同的语法在 Snowflake 中查询 Avro 数据。

`ORC`（Optimized Row Columnar）是一种二进制格式，在其自己的 Apache 项目中开发，作为存储和访问 Hive 数据的一种高效方式。

您可以使用与查询 JSON 数据相同的语法，在 Snowflake 中查询存储在 `VARIANT` 列中的 ORC 数据。

`Parquet` 是一种面向列的数据文件格式，它使用高效的数据压缩和解压缩算法，用于在 Apache Hadoop 生态系统内实现高性能的数据存储和检索。

您可以使用与查询 JSON 数据相同的语法，在 Snowflake 中查询存储在 `VARIANT` 列中的 Parquet 数据。

`XML`（eXtensible Markup Language）是一种标记语言，用于以人类可读和机器可读的格式编码文档。XML 最初设计用于存储文档，但它可用于存储和交换许多不同类型的数据结构。

XML 文档包含用尖括号（`<` 和 `>`）括起来的标签。这些标签根据 XML 标准定义数据结构并包含元数据。

XML 文档中的元素可以以开始标签开头并以匹配的结束标签结尾，或者它们可以仅由单个标签组成。开始标签和结束标签之间的任何内容都是元素的内容。

您可以使用与其他半结构化数据类型类似的语法，在 Snowflake 中查询存储在 `VARIANT` 列中的 XML 数据。

### 加载半结构化数据

您可以将支持的半结构化格式（如 JSON、Avro、ORC、Parquet 和 XML）中的半结构化数据加载到 Snowflake 中。根据您的用例和半结构化数据的复杂性，您可以选择将半结构化数据加载到单个 `VARIANT` 列中，或者提取部分结构并将其加载到具有相应数据类型的多个列中。

如果您决定在加载时将半结构化数据拆分为多个列，那么您：

*   可以使用 Snowflake 处理半结构化数据的命令从源数据中显式提取列。

*   如果您使用的是 Parquet、Avro 或 ORC 格式，您可以使用 Snowflake 功能自动检测和检索列定义，下一节将对此进行更详细的说明。

您可以使用文件格式和暂存区（stage）以类似于加载结构化数据的方式加载半结构化数据。您可以使用 `COPY` 语句将暂存文件中的数据加载到目标表中，如第 7 章所述。例如，在加载 JSON 数据时，您可以将文件格式指定为 `file_format = (type = 'JSON')`，并将目标表列数据类型指定为 `VARIANT`。

您还可以使用 `PARSE_JSON` 函数将数据插入目标表，该函数将源数据（例如表示为字符串的 JSON）转换为 Snowflake 可识别的 `VARIANT` 数据类型；例如，`parse_json('{...}')`。

### 检测列定义

Snowflake 可以自动检测半结构化数据文件中的模式（schema），并为 Parquet、Avro 和 ORC 文件格式检索列定义。为此提供了以下 SQL 函数：

*   `INFER_SCHEMA`。检测暂存数据文件中的列定义并检索元数据，包括列名、数据类型、列的序号位置、是否可为空等。

*   `GENERATE_COLUMN_DESCRIPTION`。使用 `INFER_SCHEMA` 函数的输出生成列列表，格式可用于 `CREATE TABLE` 或 `CREATE VIEW` 语句。

*   `USING TEMPLATE`。可用作 `CREATE TABLE` 语句的一部分，以根据 `INFER_SCHEMA` 函数的输出自动推导列定义。

让我们通过一个示例来说明。首先，要在暂存区中设置一个示例 Parquet 文件，您将创建一个名为 `MY_PARQUET_STAGE` 的内部暂存区。然后，您将从 Snowflake 示例数据库中的 `ORDERS` 表中选择几行，并将其作为 Parquet 文件保存到内部暂存区中，如下所示：

```
create stage MY_PARQUET_STAGE;
copy into @MY_PARQUET_STAGE from (
select top 10 * from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.CUSTOMER
) file_format = (type = parquet) single = true header = true;
```

要检测暂存在 `MY_PARQUET_STAGE` 内部暂存区中的 Parquet 文件的模式，您需要定义一个命名文件格式，然后使用 `INFER_SCHEMA` 函数查看文件中列的名称、数据类型和其他属性：

```
create file format MY_PARQUET_FORMAT type = parquet;
select *
from TABLE(INFER_SCHEMA(
location => '@MY_PARQUET_STAGE',
file_format => 'MY_PARQUET_FORMAT'
)
);
```

要生成可用于创建表、外部表或视图的列定义，请使用 `GENERATE_COLUMN_DESCRIPTION` 函数：

```
select GENERATE_COLUMN_DESCRIPTION(
array_agg(object_construct(*)), 'table') as columns
from TABLE(INFER_SCHEMA(
location => '@MY_PARQUET_STAGE',
file_format => 'MY_PARQUET_FORMAT'
)
);
```

此命令的输出可以通过手动复制粘贴到 DDL 脚本中来使用。在创建表时，一个更无缝的选项是使用 `USING TEMPLATE` 关键字直接从 `INFER_SCHEMA` 函数读取列定义，如下所示：

```
create table MY_NEW_TABLE
using template(
select array_agg(object_construct(*))
from TABLE(INFER_SCHEMA(
location => '@MY_PARQUET_STAGE',
file_format => 'MY_PARQUET_FORMAT'
)
));
```

### 查询半结构化数据

一旦将半结构化数据加载到 Snowflake 表的 `VARIANT` 列中，您就可以对其进行查询。本节探讨使用 JSON 示例数据查询半结构化数据的各种方法。对于此练习，创建一个名为 `FRUIT_INFO` 的表并向其中加载一些示例数据，如下所示：

```sql
create table FRUIT_INFO (fruitbasket variant) as
select parse_json('{
"farmersmarket": "River Edge",
"marketinfo": {"address": "Sloan Blvd 55",
"phone": "555-1234"},
"fruits": [
{"fruitname": "Apple",
"varieties": ["Red delicious", "Gala", "Jonathan"]
},
{"fruitname": "Grape",
"varieties": ["Thompson seedless", "Concord"]
},
{"fruitname": "Banana",
"varieties": ["Chiquita"]}
]
}')
union all
select parse_json('{
"farmersmarket": "Columbus Heights",
"marketinfo": {"address": "Cross St 79",
"phone": "555-9876", "contact": "Alice"},
"fruits": [
{"fruitname": "Apple",
"varieties": ["Gala", "Braeburn"]},
{"fruitname": "Grape",
"varieties": ["Muscat", "Concord"]}
]
}');
```

`FRUIT_INFO` 表包含一个名为 `FRUITBASKET`、数据类型为 `VARIANT` 的列和两条记录。示例数据包括一级元素，例如 `"farmersmarket": "River Edge"`。它还包括嵌套对象，例如 `"marketinfo": {"address": "Sloan Blvd 55", "phone": "555-1234"}`。并且包括嵌套数组，例如 `["Red delicious", "Gala", "Jonathan"]`。

当您使用简单的 `SELECT` 语句查询该表时：

```sql
select * from FRUIT_INFO;
```

您将看到类似于图 8-2 的内容。

水果信息表包含 FRUIT BASKET，花括号内为 farmers market 冒号 river edge，fruits 冒号 fruit name 冒号 apple，varieties 冒号 red delicious, gala，花括号内为 farmers market 冒号 Columbus heights，fruits 冒号 fruit name 冒号 varieties 冒号 gala, Braeburn。

![图 8-2. FRUIT_INFO 表的示例输出。](img/536134_1_En_8_Fig2_HTML.png)

图 8-2 中的输出对于报告或进一步分析来说用处不大。最好查询表，使结果以表格格式结构化呈现。

### 查询半结构化数据

#### 选择一级元素

您可以通过在 `VARIANT` 列名后添加冒号和任何一级元素名称来从半结构化数据中选择一级元素。例如，要选择所有农贸市场（farmers market）的列表，请使用以下查询：

```sql
select fruitbasket:farmersmarket
from FRUIT_INFO;
```

结果如图 8-3 所示。

![图 8-3.](img/536134_1_En_8_Fig3_HTML.jpg)

图 8-3 选择 `FARMERSMARKET` 一级元素的结果

如图 8-3 所示，输出列值被双引号包围。这是因为查询以 `VARIANT` 数据类型返回输出，这不是字符串。相反，`VARIANT` 值包含字符串。如果您只需要字符串值，必须使用以下语法显式转换数据类型（输出列名为 `FARMERSMARKET`）：

```sql
select fruitbasket:farmersmarket::string as FARMERSMARKET
from FRUIT_INFO;
```

`FRUIT_INFO` 数据中的另一个一级元素是 `MARKETINFO`。将此列添加到 `SELECT` 语句中：

```sql
select fruitbasket:farmersmarket::string as FARMERSMARKET,
       fruitbasket:marketinfo as MARKETINFO
from FRUIT_INFO;
```

得到如图 8-4 所示的输出。

![图 8-4.](img/536134_1_En_8_Fig4_HTML.png)

图 8-4 选择 `MARKETINFO` 元素的结果

如图 8-4 所示，`MARKETINFO` 元素是一个对象。您可以使用点表示法从该对象中提取元素，如下所示：

```sql
select fruitbasket:farmersmarket::string as FARMERSMARKET,
       fruitbasket:marketinfo.address::string as ADDRESS,
       fruitbasket:marketinfo.phone::string as PHONE,
       fruitbasket:marketinfo.contact::string as CONTACT
from FRUIT_INFO;
```

此查询的结果如图 8-5 所示。

![图 8-5.](img/536134_1_En_8_Fig5_HTML.png)

图 8-5 从 `MARKETINFO` 元素中选择元素的结果

选择元素的另一种表示法是括号表示法。例如，您可以使用以下查询获得与图 8-5 相同的结果：

```sql
select fruitbasket['farmersmarket']::string as FARMERSMARKET,
       fruitbasket['marketinfo']['address']::string as ADDRESS,
       fruitbasket['marketinfo']['phone']::string as PHONE,
       fruitbasket['marketinfo']['contact']::string as CONTACT
from FRUIT_INFO;
```

无论您使用哪种表示法，半结构化数据中的元素名称都是区分大小写的。

#### 使用 FLATTEN 函数

可以使用 `FLATTEN` 函数解析半结构化对象内的嵌套数组。这是一个表函数，为数组中的每个对象返回一行，您可以将其与 `LATERAL` 修饰符结合使用，以将这些行与对象层次结构中更高级别的任何其他数据连接。

例如，要将每个农贸市场中的所有水果作为输出中的单独行获取，请使用以下查询：

```sql
select fruitbasket:farmersmarket::string as farmersmarket,
       value
from FRUIT_INFO,
     LATERAL FLATTEN(input => fruitbasket:fruits);
```

此查询的结果如图 8-6 所示。

![图 8-6.](img/536134_1_En_8_Fig6_HTML.png)

图 8-6 对嵌套数组使用 `FLATTEN` 函数的结果

如图 8-6 所示，结果是为 `"fruits"` 对象中的每个嵌套数组元素单独一行。`FLATTEN` 函数的输出被引用为 `VALUE`。

您可以通过列出每个水果品种作为单独的行来进一步优化此查询。您可以通过使用 `"varieties"` 数组作为参数添加另一个 `LATERAL FLATTEN` 结构来实现这一点。由于您将在同一个查询中有两个 `FLATTEN` 函数，因此必须为它们使用别名以区分来自每个函数的 `VALUE` 输出。以下是如何编写查询，对第一个 `FLATTEN` 函数使用别名 `fs`，对第二个 `FLATTEN` 函数使用别名 `fv`：

```sql
select fruitbasket:farmersmarket::string as farmersmarket,
       fs.value:fruitname::string as fruitname,
       fv.value::string as variety
from FRUIT_INFO,
     LATERAL FLATTEN(input => fruitbasket:fruits) fs,
     LATERAL FLATTEN(input => fs.value:varieties) fv;
```

此查询的结果如图 8-7 所示。

![图 8-7.](img/536134_1_En_8_Fig7_HTML.png)

图 8-7 在两个级别的嵌套数组上使用 `FLATTEN` 函数的结果

#### 使用 GET 函数

访问对象或数组元素的另一种方法是使用 `GET` 函数。`GET` 函数的一种格式是使用对象或变体（variant）以及字段名作为输入参数。例如，使用 `FRUIT_INFO` 表，您可以通过以下语法列出 `FRUITBASKET` 列中 `"farmersmarket"` 元素的值：

```sql
select GET(fruitbasket, 'farmersmarket')
from FRUIT_INFO;
```

此查询的结果与图 8-3 相同。

`GET` 函数的另一种格式是使用数组或变体（variant）以及索引作为输入参数。例如，要仅获取 `"fruits"` 数组的第一个元素，您可以使用以下语法（请注意，数组的第一个元素索引为 `0`）：

```sql
select GET(fruitbasket:fruits, 0)
from FRUIT_INFO;
```

此查询的结果如图 8-8 所示。

![](img/536134_1_En_8_Fig8_HTML.png)

图 8-8

使用带索引的 `GET` 函数的结果

`ARRAY_SIZE` 函数返回数组的大小，您可以将其与 `GET` 函数结合使用以检索数组的最后一个元素，如下所示：

```sql
select GET(fruitbasket:fruits,
ARRAY_SIZE(fruitbasket:fruits) - 1)
from FRUIT_INFO;
```

## 从暂存区查询半结构化数据

Snowflake 支持直接从暂存文件查询半结构化数据。例如，假设用于填充 `FRUIT_INFO` 表的示例数据存储在名为 `fruit_info.json.gz` 的内部暂存区文件中，您可以直接查询数据，类似于这样：

```
select ...
from @MY_STAGE/fruit_info.json.gz
(file_format => 'MY_JSON_FORMAT');
```

虽然您可以查询半结构化格式的数据并生成适合存储到带列的结构化表中的表格输出，但这并不总是实用或推荐的。根据使用案例，将半结构化数据存储在 `VARIANT` 数据类型中并在以后查询可能更高效。在某些情况下，Snowflake 建议将半结构化数据提取到单独的列中，特别是对于以下类型的数据：

- 日期和时间戳

- 字符串中的数字

- 数组

当日期、时间戳以及字符串中的数字被加载到 `VARIANT` 列时，它们会存储为字符串。这意味着使用此类列的查询将需要更长的执行时间，因为涉及内部数据类型转换。它们也可能会消耗更多存储空间，因为将值存储为字符串无法利用为存储日期、时间戳或数字而设计的更高效的存储选项。

## NULL 值

Snowflake 支持在半结构化数据中使用两种类型的 `NULL` 值：

- `SQL NULL`。类似于结构化数据，半结构化数据中的 `SQL NULL` 也意味着值缺失或未知。

- `JSON NULL` 或 `VARIANT NULL`。为了区分 `JSON NULL` 值和 `SQL NULL` 值，`JSON NULL` 值在 `VARIANT` 列中存储为包含值 `"null"` 的字符串。

为了说明这两种类型的 `NULL` 值，创建一个包含两个 JSON 文档的示例表。在第一个 JSON 文档中，`PHONE` 标签包含一个 JSON null 值。在第二个 JSON 文档中，未提供 `PHONE` 标签。使用以下命令创建表：

```
create table MY_JSON_TABLE (my_json_column variant) as
select parse_json('{
"farmersmarket": "River Edge",
"marketinfo": {"address": "Sloan Blvd 55", "phone": null}
}')
union all
select parse_json('{
"farmersmarket": "Columbus Heights",
"marketinfo": {"address": "Cross St 79"}
}');
```

要从这个表中查询第一级元素，请使用此命令：

```
select my_json_column:farmersmarket as farmersmarket,
my_json_column:marketinfo.address as address,
my_json_column:marketinfo.phone as phone
from MY_JSON_TABLE;
```

您将看到如图 8-9 所示的结果。

![](img/536134_1_En_8_Fig9_HTML.png)

该表有三列和两行。包含一个农贸市场、地址和电话。第一行是 River Edge, Sloan Blvd 55, null，第二行是 Columbus Heights, Cross St 79, null。

**图 8-9** 第一级元素

如图 8-9 所示，第一行的 `PHONE` 列包含值 `"null"`，因为它在 JSON 文档中被提供。第二行包含 `SQL NULL` 值，因为未提供 `PHONE` 标签。

要将 JSON null 值转换为 SQL null 值，请将它们强制转换为字符串，像这样：

```
select my_json_column:farmersmarket::string as farmersmarket,
my_json_column:marketinfo.address::string as address,
my_json_column:marketinfo.phone::string as phone
from MY_JSON_TABLE;
```

您将看到如图 8-10 所示的结果。

![](img/536134_1_En_8_Fig10_HTML.png)

该表有三列和两行。包含一个农贸市场、地址和电话。第一行是 River Edge, Sloan Blvd 55, null，第二行是 Columbus Heights, Cross St 79, null。

**图 8-10** 强制转换为字符串数据类型的第一级元素

现在两行的 `PHONE` 列都包含 SQL null 值。

## 非结构化数据

非结构化数据是指无法基于模式加载到数据模型中的信息，例如图像、视频和音频。您可以通过以下方式在 Snowflake 中处理非结构化数据：

- 当非结构化数据文件存储在受支持的存储提供商之一时，您可以从 Snowflake 安全地访问它们。

- 您可以与用户和应用程序共享文件访问 URL。

- 您可以将元数据（如文件访问 URL 和其他属性）加载到 Snowflake 表中。

非结构化数据文件可以被加载到外部或内部暂存区。暂存区中的文件可以使用以下类型的 URL 访问：

- `作用域 URL`。允许管理员在不授予暂存区权限的情况下，临时访问暂存文件。该 URL 在查询结果缓存中持续存在，并将在 24 小时后过期。

- `文件 URL`。表示暂存文件的永久 URL。只有已被授予暂存区访问权限的角色才能访问该文件。

- `预签名 URL`。此 URL 可用于在无需使用预签名访问令牌向 Snowflake 进行身份验证的情况下访问文件。该 URL 将在此访问令牌过期时过期，该过期时间可使用 `EXPIRATION_TIME` 参数进行配置。

### 使用预签名 URL

本节展示一个预签名 URL 的示例。首先使用 `CREATE STAGE` 命令创建一个内部暂存区：

```
create stage MY_INTERNAL_STAGE;
```

使用 SnowSQL `PUT` 命令上传一个非结构化文件。此示例将本地文件系统 `C:\myimgfiles\` 文件夹中名为 `snowflake.png` 的图像文件上传到内部暂存区：

```
put file://C:\myimgfiles\snowflake.png @MY_INTERNAL_STAGE;
```

要检查文件是否已成功加载，请列出内部暂存区的内容：

```
list @MY_INTERNAL_STAGE;
```

您应该看到类似于图 8-11 的结果。

![](img/536134_1_En_8_Fig11_HTML.png)

该表有三列和一行。包含名称、大小和 M D 5，第一行是 my_internal_stage/snowflake.png.gz, 29264, e1844875fbe8b0497。

**图 8-11** 列出包含非结构化文件的内部暂存区

如图 8-11 所示，文件扩展名为 `.gz`，表明文件已在内部暂存区自动压缩。

要获取文件的预签名 URL，请使用 `GET_PRESIGNED_URL` 函数，如下所示：

```
select GET_PRESIGNED_URL(@MY_INTERNAL_STAGE, 'snowflake.png.gz');
```

此语句将返回一个 URL，该 URL 可用于下载或访问文件，而无需向 Snowflake 进行身份验证或传递授权令牌。此 URL 可用于商业智能应用程序或报告工具，以允许它们显示非结构化文件内容。

## 使用作用域或文件 URL

暂存的非结构化数据文件也可以使用 REST API `GET /api/files/` 检索。要为暂存文件生成作用域 URL，请使用 `BUILD_SCOPED_FILE_URL` 函数。或者，要生成文件 URL，请使用 `BUILD_STAGE_FILE_URL` 函数。

调用 API 的应用程序必须使用 OAuth 或密钥对认证向 Snowflake 进行身份验证。访问文件的授权根据在 `GET` 请求中发送的是作用域 URL 还是文件 URL 而有所不同。使用作用域 URL，只有生成作用域 URL 的用户才能使用该 URL 访问引用的文件。使用文件 URL，任何在暂存区上具有足够权限的角色都可以访问文件。

另一种读取和处理暂存文件中非结构化数据的方法是使用 Java UDF（用户定义函数）或表格式 Java UDF（用户定义表函数）。

## 物化视图

物化视图由 `SELECT` 语句定义，用于预计算并持久化查询结果。这对于频繁执行的查询或执行耗时较长的查询非常有用。由于数据是预计算的，与执行用于定义物化视图的查询相比，用户能更快地获取结果。

**注意**

物化视图需要 Snowflake 企业版或更高版本。

尽管物化视图能显著提升查询性能，但您应仔细考虑是否使用它们。因为结果是预计算并持久化存储的，它们会消耗存储成本，其维护也会消耗`积分`。

Snowflake 建议在查询结果仅包含物化视图所基于表的一个小子集数据时使用物化视图。另一个适用场景是包含复杂转换或其他执行耗时较长的构造的查询，例如：

*   查询半结构化数据

*   聚合海量数据

*   查询外部表

为了降低物化视图的维护成本，另一个考虑因素是在视图的基表不经常变更时使用物化视图。

物化视图由 Snowflake 使用后台服务进行维护，该服务会在查询所使用的表发生变更时持续更新持久化的查询结果。此后台服务可能需要一些时间才能完成，这意味着持久化的结果可能并不总是完全最新的。然而，Snowflake 保证对物化视图的查询始终是当前的，无论后台服务是否完成。当用户查询一个并非完全最新的物化视图时，Snowflake 会尝试立即更新该物化视图，或者使用已持久化的物化视图，并将其与查询所使用表中的最新数据结合起来。

### 与普通视图的比较

当满足以下所有条件时，Snowflake 建议创建物化视图而非普通视图：

*   物化视图的查询结果不常变更。

*   物化视图被查询的频率远高于查询结果变更的频率。

*   该查询消耗大量资源，这意味着当查询结果被物化时，资源仅被消耗一次。

另一方面，当满足以下任何条件时，Snowflake 建议创建普通视图而非物化视图：

*   物化视图的查询结果经常变更。

*   与结果变更的速率相比，物化视图不被频繁查询。

*   该查询不消耗大量资源，因此可以在需要时随时执行。

### 与表和缓存结果的比较

物化视图在某些方面与表类似，因为它们允许创建群集键并消耗存储空间。物化视图与缓存查询结果也有一些相似之处，因为两者都支持存储查询结果以供将来重用。物化视图和普通视图都可用于数据安全，因为它们可以隐藏敏感数据，只暴露允许用户查询的数据。

表 8-3 总结了表、普通视图、缓存查询结果和物化视图之间的主要异同。

#### 表 8-3 表、普通视图、缓存查询结果和物化视图的比较

|   | 表 | 普通视图 | 物化视图 | 缓存查询结果 |
| --- | --- | --- | --- | --- |
| 提升性能 |   |   | 是 | 是 |
| 用于安全目的 |   | 是 | 是 |   |
| 简化查询逻辑 |   | 是 | 是 |   |
| 支持群集 | 是 |   | 是 |   |
| 使用存储空间 | 是 |   | 是 |   |
| 维护消耗积分 |   |   | 是 |   |

### 查询优化器中的物化视图

Snowflake 的查询优化器可以检测到您是否已为给定的 SQL 查询定义了物化视图。在这种情况下，优化器可以自动重写查询，使其使用物化视图而非执行原始查询。即使在复杂查询中，优化器也可以使用物化视图，而不仅仅是参与查询的某一个表。

优化器默认不会选择物化视图来代替执行查询。如果优化器找到一种更高效的执行查询的方式而不使用物化视图，它会采用那种方式。您始终可以通过查看`查询配置文件`来确认优化器是否决定使用物化视图而非执行查询。

### 与物化视图相关的权限

要创建物化视图，您需要在将包含该物化视图的模式上拥有 `CREATE MATERIALIZED VIEW` 权限。

由于物化视图是数据库对象，它们由某个角色所有。要允许其他角色访问物化视图，必须分配相应的授权。然而，当 Snowflake 的查询优化器重写查询以使用物化视图而非基表时，执行查询的用户**不需要**显式拥有使用该物化视图的权限，因为查询重写是由 Snowflake 内部处理的。

与普通视图一样，当用户针对物化视图执行查询时，他们必须仅拥有对该视图的权限，而不一定需要拥有定义该视图的查询所使用的对象上的权限。

### 创建物化视图

要创建物化视图，请使用 `CREATE MATERIALIZED VIEW` 命令。此示例创建了一个名为 `LINEITEM_RAIL` 的物化视图，该视图基于 Snowflake 示例数据库中的 `LINEITEM` 表。此物化视图将筛选出运输方式（shipping mode）等于 `'RAIL'` 的订单行项目。以下是创建该物化视图的 SQL 命令：

```sql
create materialized view LINEITEM_RAIL as
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.LINEITEM
where l_shipmode = 'RAIL';
```

Snowflake 建议在定义物化视图的查询中使用完全限定的表名，以确保引用没有歧义。

物化视图中指定的过滤器可以被对基表执行的、使用相同或更具限制性过滤器的查询所利用。例如，以下对 `LINEITEM` 基表同时过滤运输日期和运输方式的查询，可能会使用该物化视图而非基表：

```sql
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.LINEITEM
where year(l_shipdate) = 2019
and l_shipmode = 'RAIL';
```

根据基表的大小，`CREATE MATERIALIZED VIEW` 语句可能需要很长时间才能完成。一个后台进程会自动维护物化视图中的数据。您可以通过检查 `SHOW MATERIALIZED VIEWS` 命令输出中的 `REFRESHED_ON` 和 `BEHIND_BY` 列来监控物化视图上次刷新的时间：

```sql
show materialized views;
```

使用本章前面描述的 `RESULT_SCAN` 函数，您可以对上一个查询的结果进行后处理：

```sql
select "name", "refreshed_on", "behind_by"
from table(result_scan(last_query_id()))
where "name" = 'LINEITEM_RAIL';
```

此查询的结果如图 8-12 所示。

![](img/536134_1_En_8_Fig12_HTML.png)

该表有三列和三行数据，列名分别为名称（name）、刷新时间（refreshed on）和延迟时间（behind by）。第一行数据是：LINEITEM RAIL，2022 04 15 05:42:49.144 0700，以及 0s。

图 8-12

对 `SHOW MATERIALIZED VIEWS` 命令结果进行后处理

查看物化视图信息的其他方法包括：

*   使用 `SHOW VIEWS` 命令。该命令返回常规视图和物化视图的信息。

*   查询 `INFORMATION_SCHEMA` 中的 `TABLES` 视图。其结果在 `TABLE_TYPE` 列中显示为 `'MATERIALIZED VIEW'`。

**注意**

`INFORMATION_SCHEMA.VIEWS` 不显示物化视图。物化视图由 `INFORMATION_SCHEMA.TABLES` 显示。

您可以通过使用 `SUSPEND` 关键字执行 `ALTER MATERIALIZED VIEW` 命令来暂停物化视图的自动后台维护，如下所示：

```sql
alter materialized view LINEITEM_RAIL suspend;
```

此命令将暂停物化视图的维护并将其标记为无效。当维护被暂停时，您不应查询物化视图，因为它可能未与基表保持最新。您可以使用 `RESUME` 关键字执行 `ALTER MATERIALIZED VIEW` 命令来恢复维护。

当物化视图所基于的基表被删除时，该物化视图将进入暂停状态。如果您正在重新创建基表并希望保留具有相同定义的物化视图，则必须同时重新创建该物化视图。

要监控物化视图的维护成本，您可以查询`INFORMATION_SCHEMA`中的`MATERIALIZED_VIEW_REFRESH_HISTORY`表函数，如下所示：

```sql
select * from table(INFORMATION_SCHEMA.MATERIALIZED_VIEW_REFRESH_HISTORY());
```

此查询的结果将显示物化视图名称，以及使用的额度、物化视图维护的开始时间和结束时间。

### 创建物化视图的限制

物化视图由 Snowflake 维护，因此，您无法对它们执行 DML 操作，如`INSERT`、`UPDATE`或`DELETE`。您也无法截断（truncate）物化视图。

与其他关系数据库类似，在创建物化视图方面也存在一些限制，例如：

*   物化视图只能查询单个表。
*   定义物化视图的查询不能包含任何连接（joins）或嵌套子查询。
*   物化视图不能包含 UDF（用户定义函数）、窗口函数、`HAVING`子句、`ORDER BY`子句或`LIMIT`子句。
*   物化视图定义中不允许使用许多聚合函数（有关支持的聚合函数的详细列表，请参阅 Snowflake 文档）。

### 为物化视图添加聚簇键

为了提高物化视图的性能，您可以根据需要定义聚簇键。这样做时，请记住物化视图被定义为对基表的查询，而该基表可能已经具有聚簇键。如果是这样，只有当物化视图上的聚簇键定义在与基表聚簇键不同的列上时，它才会带来好处。

Snowflake 建议，如果您想为基表及其对应的物化视图定义聚簇键，请先为物化视图创建聚簇键。然后，在为表添加聚簇键之前，监控性能和成本以评估其收益。

关于物化视图聚簇键的另一个建议是，您应先将数据加载到基表中，然后再创建已定义聚簇的物化视图。这将减少额度消耗，因为聚簇将与初始物化同时进行。

## 本章小结

本章回顾了适用于标准数据、半结构化数据和非结构化数据的 Snowflake 特定 SQL 扩展。

它解释了可用于标准数据的 Snowflake 数据抽样和估算函数。讨论了如何在 Snowflake 中对查询结果进行后处理。回顾了半结构化数据，包括用于存储半结构化数据的数据类型，以及加载和查询半结构化数据。还讨论了如何处理非结构化数据。最后，本章描述了可用于改善由常见、重复查询模式组成的工作负载性能的物化视图。

下一章将探讨 Snowflake 中持续数据保护的各个方面。