# 10. 数据共享

## 摘要

本章回顾了 Snowflake 与持续数据保护相关的特性。介绍了时间旅行功能，它允许您访问数据在更改或删除前的历史状态。回顾了故障保障功能，该功能可确保数据免受系统故障或其他意外事件的影响。本章还探讨了数据加密，以防止第三方在数据往返于 Snowflake 传输过程中读取数据。此外，本章概述了零复制克隆，并描述和展示了一个数据库复制的示例。

下一章将讨论以 Snowflake 共享形式进行的数据共享，以及安全视图和安全用户定义函数。

## 安全数据共享

Snowflake 中的数据共享通过共享（`share`）实现。一个`share`由希望共享数据库对象的账户创建，该账户也被称为数据提供者。使用该共享的账户被称为数据消费者。安全数据共享不会在账户之间物理复制任何数据。数据仍存储在提供者账户中，消费者只能查询，但不能修改。

由于数据不会被物理复制到消费者账户，因此在共享后不会消耗任何额外的存储空间。消费者仅需为查询共享数据所使用的计算资源付费。所有与数据共享相关的操作都可以在 Snowflake 的服务层和元数据中完成。

以下数据库对象可以共享：
* 表
* 外部表
* 安全视图
* 安全物化视图
* 安全用户定义函数（UDF）

要设置安全数据共享，提供者需基于账户中的数据库创建一个共享。然后可以通过授予访问权限将选定的对象添加到共享中。添加到共享的对象可以来源于创建该共享的 Snowflake 账户中的多个数据库。创建共享后，一个或多个将与之共享对象的账户会被添加到该共享中。

一旦提供者账户设置好共享并至少添加了一个消费者账户，消费者就可以从该共享创建一个只读数据库。从消费者的角度看，该共享就像他们账户中的另一个数据库，具有查询能力，并使用通常的 Snowflake 基于角色的访问控制进行权限管理。

### Snowflake 共享对象

共享是命名的 Snowflake 对象，包括：
* 授予对将被共享的数据库和模式访问权限的特权。
* 授予对将被共享的选定对象访问权限的特权。
* 与之共享数据库及其对象的消费者账户。

共享由提供者账户创建和管理。在提供者和消费者设置好共享后，共享中的所有对象将对消费者账户中的用户可用。提供者账户可以向共享添加新对象，这些对象将立即对消费者账户中的用户可用。

提供者可以撤销已添加到共享对象中的任何消费者对共享的访问权限。

对提供者可以创建的共享数量或可以添加到共享中的账户数量没有限制。对于消费者账户，可以配置多少来自数据提供者设置的共享也没有限制。消费者账户的唯一限制是每个共享只能设置一个数据库。

### 读者账户

由于数据共享在 Snowflake 账户之间进行，提供者和消费者都必须拥有 Snowflake 账户的访问权限。即使消费者没有 Snowflake 账户，数据共享仍然可以通过创建`读者账户`来实现。

在提供者创建共享后，他们可以创建一个读者账户，该账户随后归属于提供者。读者账户可以像消费者账户一样从共享创建数据库。读者账户只能配置由创建它的提供者所共享的共享。

### 直接共享

使用直接共享数据仅在`同一区域`的 Snowflake 账户之间受支持。不同区域的账户之间无法共享数据；在这种情况下，需使用数据库复制，如第 9 章所述。

要创建共享，您必须使用`ACCOUNTADMIN`角色或已被授予`CREATE SHARES`全局权限的角色。然后，您可以执行相应的命令，如`CREATE SHARE`、`ALTER SHARE`和`GRANT`，或者使用 Snowsight 用户界面。

在进行与其他账户共享数据库的示例之前，您必须有一个可用的数据库以及至少一个已创建的、将与之共享数据库的额外账户。

使用以下命令创建一个名为`SUPPLIERS`的数据库、一个名为`SUPPLIERS_DATA`的模式以及几个表：
```sql
create database SUPPLIERS;
create schema SUPPLIERS_DATA;
create table SUPPLIER as
select * from SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.SUPPLIER;
create table REGION as
select * from SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.REGION;
```

组织管理员或拥有`ORGADMIN`角色的用户必须创建一个额外的账户，您将与之共享数据库。但您现在可以跳过这一步，因为您可以在当前账户中创建一个直接共享，而无需指定将与之共享的账户。您随时可以在以后添加该账户。

#### 创建直接共享

让我们回顾一下如何通过 Snowsight 用户界面创建直接共享。使用 `ACCOUNTADMIN` 角色，在左侧菜单中选择“数据”，然后选择“私有共享”选项，如图 10-1 所示。

![](img/536134_1_En_10_Fig1_HTML.jpg)

图 10-1 Snowsight 中的“私有共享”选项

此时将出现一个包含三个选项卡的窗口，默认选中第一个名为“与我共享”的选项卡。在这里，您很可能会看到已与当前账户共享的数据库：`ACCOUNT_USAGE` 和 `SAMPLE_DATA`。但您目前对这些直接共享不感兴趣。相反，请单击“由我的账户共享”选项卡。要创建新共享，请单击右上角的“共享数据”按钮。将出现一个新窗口，如图 10-2 所示。

![](img/536134_1_En_10_Fig2_HTML.png)

图 10-2 Snowsight 中的“共享数据”窗口

要添加要共享的数据库和选定对象，请单击“+ 选择数据”选项。使用弹出窗口中的导航选择 `SUPPLIERS` 数据库、`SUPPLIERS_DATA` 架构以及此架构中的两个表，如图 10-3 所示。然后单击右下角的“完成”按钮。

![](img/536134_1_En_10_Fig3_HTML.png)

图 10-3 Snowsight 中的“选择数据”窗口

您将返回到“共享数据”窗口，如图 10-4 所示，您可以在“安全共享标识符”文本框中为您的共享命名。此示例将共享命名为 `SUPPLIERS_SHARE`。您可以在“描述”文本框中添加可选的描述。如果您已经知道直接共享将与之共享的区域内的账户，可以立即输入它们。否则，现在可以跳过，因为您稍后可以添加它们。完成后，单击“创建共享”按钮。

![](img/536134_1_En_10_Fig4_HTML.png)

图 10-4 选择数据库对象后的 Snowsight “共享数据”窗口

除了使用 Snowsight 用户界面，您还可以通过执行以下命令来完成前面的步骤：
```sql
create share SUPPLIERS_SHARE;
grant usage on database SUPPLIERS
to share SUPPLIERS_SHARE;
grant usage on schema SUPPLIERS.SUPPLIERS_DATA
to share SUPPLIERS_SHARE;
grant select on table SUPPLIERS.SUPPLIERS_DATA.SUPPLIER
to share SUPPLIERS_SHARE;
grant select on table SUPPLIERS.SUPPLIERS_DATA.REGION
to share SUPPLIERS_SHARE;
```

从这些命令可以看出，使用 `GRANT` 命令授予以下权限来将对象添加到共享中：
*   数据库上的 `USAGE` 权限
*   每个架构上的 `USAGE` 权限
*   每个共享对象上的 `SELECT` 权限，包括表、外部表、安全视图、安全物化视图和安全 UDF

最后，您使用 `ALTER SHARE` 命令将一个或多个消费者账户添加到共享中。这些是您将与之共享已添加到共享中的对象的账户。例如，要将账户 `BH09635` 添加到 `SUPPLIERS_SHARE` 直接共享中，请执行此命令：
```sql
alter share SUPPLIERS_SHARE add accounts = BH09635;
```

现在，该共享已准备就绪，可供指定的账户使用。

如果您更喜欢执行 SQL 语句而不是使用 Snowsight 用户界面，这里有一些用于处理共享的实用命令。

要查看账户中的所有共享，请使用 `SHOW SHARES` 命令，如下所示：
```sql
show shares;
```
此命令的输出将列出所有入站和出站共享及其属性。

要查看单个共享的详细信息，请使用 `DESC` 命令，如下所示：
```sql
desc share SUPPLIERS_SHARE;
```
此命令的输出将列出指定共享中包含的数据库、架构和表。

要查看已分配给共享的权限，请使用 `SHOW GRANTS` 命令，如下所示：
```sql
show grants to share SUPPLIERS_SHARE;
```
此命令的输出将列出已分配给指定共享的权限，例如数据库和架构上的 `USAGE`，以及共享中包含的表上的 `SELECT`。

#### 消费直接共享

# 创建直接共享并添加消费者账户

创建直接共享并将其添加一个或多个消费者账户后，登录其中一个消费者账户。您可以使用 Snowsight 用户界面查看已与该账户共享的数据库。

使用 `ACCOUNTADMIN` 角色，在左侧菜单中选择“数据”，然后选择“私有共享”选项，如图 10-1 所示。

在“与我共享”选项卡上，您将看到使用提供者账户创建的 `SUPPLIERS_SHARE` 直接共享，如图 10-5 所示。它应处于“准备获取”状态。单击包含此共享的框。

![](img/536134_1_En_10_Fig5_HTML.jpg)

图 10-5

准备获取的直接共享

单击该框后，“获取数据”窗口将出现，如图 10-6 所示。

![](img/536134_1_En_10_Fig6_HTML.png)

图 10-6

“获取数据”窗口

在此窗口中，您需要提供数据库名称（因为它将显示在消费者账户中）。您还可以选择除 `ACCOUNTADMIN` 外的任何角色来访问此数据库。输入完信息后，单击“获取数据”按钮。数据库对象将从直接共享创建在消费者账户中。该数据库可以像您账户中的任何其他数据库一样进行查询。

除了使用 Snowsight 用户界面，您还可以通过在消费者账户中执行以下命令来完成前面的步骤：

```sql
create database SUPPLIERS_SHARE
from share AZXZRCJ.GO10133.SUPPLIERS_SHARE;
grant imported privileges on database SUPPLIERS_SHARE
to role PUBLIC;
```

## 创建读者账户

如果您想与非 Snowflake 客户的用户共享 `SUPPLIERS` 数据库，可以为他们创建一个读者账户。您可以在 Snowsight 用户界面中完成此操作。

使用 `ACCOUNTADMIN` 角色，在左侧菜单中选择“数据”，然后选择“私有共享”选项，如图 10-1 所示。接着选择“读者账户”选项卡。点击右上角的 `+ 新建`按钮。将出现一个窗口，如图 10-7 所示。

![](img/536134_1_En_10_Fig7_HTML.png)

一个新建读者账户的窗口，需要提供账户名称、注释、用户名、密码和确认密码。创建账户按钮位于右下角。

图 10-7：新建读者账户窗口

在此窗口中，您在“账户名称”文本框中提供读者账户名称。您可以为该账户添加一个可选注释。然后提供读者账户的用户名和初始密码。输入信息完成后，点击“创建账户”按钮。

创建读者账户后，返回到您之前创建的 `SUPPLIERS_SHARE` 直接共享，并将 `SUPPLIER_READER_ACCOUNT` 添加到该共享中。

现在，您可以使用创建读者账户时指定的凭据登录到新的读者账户。

作为读者，您将从 `SUPPLIERS_SHARE` 直接共享创建一个数据库，就像为消费者账户所做的那样，如前一节所述。

### 配置读者账户

读者账户创建时只有一个在创建账户时定义的用户。此用户是读者账户的管理员，应仅用于账户配置和监控，不应与任何将查询数据的用户共享。为了允许其他用户访问读者账户，账户管理员必须创建用户、自定义角色（如果需要）以及用于执行查询的虚拟仓库。

每个读者账户都包含标准的、系统定义的角色，包括 `SYSADMIN`、`SECURITYADMIN` 和 `PUBLIC`。您可以创建额外的自定义角色，以控制读者账户中用户可以执行的活动和可以访问的对象。您可以使用角色来：

*   向将查询数据的用户授予访问控制权限。

*   授予对用于查询的虚拟仓库的权限。

*   向任何将执行需要此类权限的任务的用户授予额外权限。

然后，您将创建可以登录读者账户并访问数据的用户。根据每个用户在读者账户中被允许执行的操作，授予相应的角色。

为了能够查询共享数据库中的对象，您必须创建一个虚拟仓库，并将该仓库的 `USAGE` 权限授予用户。

由于读者账户不是 Snowflake 客户，提供者账户将承担读者账户消耗的任何信用额度。因此，强烈建议创建一个或多个资源监视器，并决定它们是控制账户中的所有仓库还是单个仓库。

为了能够查询与读者账户共享的数据，您还必须将 `IMPORTED PRIVILEGES` 授予每个从共享创建的数据库给相应的角色，例如：

```sql
grant IMPORTED PRIVILEGES on database SUPPLIERS_SHARE to ;
```

## Snowflake 市场

Snowflake 市场允许第三方数据提供者共享数据，以便直接从 Snowflake 账户访问，用户可以在其中像查询账户中的任何其他数据一样查询这些数据。Snowflake 市场适用于所有托管在非 VPS 区域的 Snowflake 账户。

使用 Snowflake 市场，数据消费者可以：

*   发现和评估可能对其业务案例有用的第三方数据。

*   访问由供应商提供、并已在 Snowflake 中随时可用、可以使用其首选工具查询的数据。

借助 Snowflake 市场，数据始终是最新的，因为它由数据提供者维护，消费者无需付出任何额外努力。

### 数据列表的类型

Snowflake 市场中的数据通过列表提供。数据列表有几种类型，包括：

*   `市场列表`。数据提供者可以列出其数据产品，这些产品可以与许多消费者共享。

*   `免费列表`。消费者可以立即访问数据。

*   `个性化列表`。消费者可以向提供者请求数据，例如因为这是需要付费的高级数据或为消费者定制的数据。

每个列表都包含有关共享数据的信息、示例查询以及数据提供者的详细信息。

要访问免费列表的数据，请在 Snowsight 中点击“获取”按钮（如本章后面所述），为数据库提供一个名称、访问角色，并同意提供者的使用条款和 Snowflake 的消费者条款。数据库会立即在 Snowflake 账户中创建，并像任何其他数据库一样可用。

要访问个性化列表的数据，请通过在 Snowsight 中点击“请求”按钮（如本章后面所述）提交请求，并提供您的联系信息。提交请求后，数据提供者会收到通知。数据提供者将回复其商业条款。一旦接受这些条款，个性化的数据集就会被创建并与提出请求的消费者共享。

### 获取或请求数据产品

只有在您的地区激活了 Snowflake Marketplace，您才能访问它。所有用户都可以浏览 Snowflake Marketplace 中的数据产品，但只有拥有 `ACCOUNTADMIN` 角色或 `IMPORT SHARE` 权限的用户才能获取或请求数据。

如果您没有必要的权限，可以采取以下步骤之一：

*   请您的 Snowflake 账户管理员授予您 `IMPORT SHARE` 权限。

*   请您的 Snowflake 账户管理员获取数据，并授予您该共享所创建数据库上的 `IMPORTED PRIVILEGES` 权限。

要从 Snowsight 访问 Snowflake Marketplace，请点击左侧菜单中的“Marketplace”选项，如图 10-8 所示。

![](img/536134_1_En_10_Fig8_HTML.png)

图 10-8: Snowsight 中的 Marketplace 选项

Snowflake 数据市场窗口将会出现，您可以在其中浏览数据产品。

#### 浏览免费数据产品

让我们探索免费的数据产品，并从中选择一个创建数据库。点击“浏览数据产品”选项卡。然后，在第一个下拉列表（位于“可用性”下方）中，选择“可查询”选项。您将看到一个类似于图 10-9 所示的窗口。

![](img/536134_1_En_10_Fig9_HTML.png)

图 10-9: 可查询的数据产品

您可以滚动浏览可用的数据产品并阅读描述。您也可以点击每个数据产品以查找更多详细信息以及示例查询。一旦选择了想要使用的数据产品，请在其详细信息页面上点击“获取”按钮。

在本例中，我们选择了 Weather Source, LLC 提供的“用于 BI 的全球天气与气候数据”。点击“获取”按钮后，将出现一个类似于图 10-10 所示的窗口。

![](img/536134_1_En_10_Fig10_HTML.png)

图 10-10: 获取“用于 BI 的全球天气与气候数据”免费数据产品

在此窗口中，您可以提供将在您的账户中创建的数据库名称，以及任何将被允许访问该共享的角色。然后，如果您同意窗口底部的条款和条件，请再次点击“获取”按钮。将会出现一条消息，告知您数据已准备好查询。

现在返回左侧的主菜单，点击“数据”选项，并展开 `Databases` 文件夹。您应该能看到新创建的名为 `WEATHER_AND_CLIMATE` 的数据库。

#### 请求个性化数据产品

如果您想访问个性化数据产品，可以像浏览免费数据产品一样进行浏览。但是，要访问这些数据产品，您看到的将不是“获取”按钮，而是一个“请求”按钮。点击后，您需要提供联系信息，并等待数据产品的提供者与您联系，以商定商业条款和条件。

### 成为数据提供者

如果您有数据希望通过 Snowflake Marketplace 共享，可以申请加入成为提供者。首先点击 `Snowsight` 左侧导航面板中的“Marketplace”选项，然后滚动到页面底部，点击“成为提供者”按钮。您需要提供额外信息；一旦获得批准，您就可以使用 `Snowsight` 中的“`Provider Studio`”选项来创建数据产品。

您还可以通过点击 Marketplace 页面底部的“告知我们”按钮，并在出现的表单中填写所需信息，来提交将新数据添加到 Snowflake Marketplace 的请求。

也可以通过以下 URL 直接从网页浏览器访问 Snowflake Marketplace：

`www.snowflake.com/en/data-cloud/marketplace/`

从那里，您可以选择浏览数据产品，或任何提供有关 Snowflake Marketplace 额外信息的选项。

### 数据交换

Snowflake 数据交换是一个数据中枢，Snowflake 客户可用它在他们邀请的成员组之间共享数据。与 Snowflake Marketplace 类似，此功能使提供者能够发布可被消费者发现的数据。

目前，数据交换只能由 Snowflake 支持团队启用。Snowflake 客户必须提交支持请求，并等待数据交换被配置和设置完成。然后，他们可以邀请成员加入交换，并指定成员是否可以消费数据、提供数据，或两者兼可。

数据交换可用于在公司的业务部门之间共享数据、与外部合作伙伴共享数据，甚至与其他数据交换共享数据。

托管数据交换的 Snowflake 账户（也称为数据交换管理员）负责配置数据交换和管理成员。交换的成员是由数据交换管理员添加的 Snowflake 账户，例如提供者和消费者。管理员还可以授予和撤销成员的访问权限、授予和撤销对共享数据的访问权限、审计数据使用情况，并定义对共享数据的任何访问控制。

与在 Snowflake Marketplace 中一样，数据交换中的提供者可以创建数据产品、定义数据产品类型、发布数据产品，并在数据产品非免费时授予访问权限。数据交换中的消费者可以通过浏览可用的数据产品来发现数据，并访问他们从数据产品中选择的数据。

## 安全视图

Snowflake 提供安全视图作为隐藏敏感信息的手段，这些信息可能通过标准视图暴露。例如，Snowflake 的内部优化可能需要访问视图底层基表中的数据，这可能暴露不应被用户看到的数据。

因此，安全视图不使用与标准视图相同的优化方式，以防止数据被意外暴露。使用不同优化方式的一个结果是，安全视图的执行速度通常比标准视图慢。因此，如果视图的目的是简化查询，则不建议使用安全视图。

当视图专门需要用于数据隐私以限制对不应向底层表所有用户暴露的敏感数据的访问时，应将其定义为安全视图。

用于创建标准视图的查询表达式在各种命令和界面对用户可见。如果不想让用户看到视图的底层表或查询详情，则应创建安全视图，其视图定义仅对授权用户可见。

为了解数据如何可能间接暴露，我们回顾一下下推的概念。让我们用以下查询来说明这个概念：

```sql
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.LINEITEM
where l_shipmode = 'RAIL';
```

此查询可能按以下步骤执行：

1.  从 `FROM` 子句开始，将 `LINEITEM` 表中的所有行读入内存。
2.  然后应用 `WHERE` 子句过滤掉所有不匹配 `'RAIL'` 的行。
3.  最后，使用 `SELECT` 子句中的列列表从仍保留在内存中的行中选择列。

采用这种方法，数据先加载后过滤，效率不高。最好尽早过滤。早期过滤也称为将过滤器更深地推入查询计划，或称为 `下推`。

在此示例的查询中，通过首先在 `WHERE` 子句上进行过滤，然后仅将过滤后的行加载到内存中，可能会更高效。这不会节省过滤时间，因为过滤器仍然必须应用，但可以节省内存使用量。因为行数首先被减少，后续处理时间也会减少，因为需要处理的数据更少了。

`下推` 适用于许多不同类型的查询。通常，选择性最高的过滤器会被推得最深以最早执行。

如果 Snowflake 查询优化器应用过滤器的方式允许更具选择性的过滤器在任何用于保护数据的过滤器之前执行，则可能暴露底层数据的详细信息。创建安全视图会告诉优化器不要下推此类过滤器。

### 创建安全视图

安全视图使用 `CREATE VIEW` 或 `CREATE MATERIALIZED VIEW` 命令中的 `SECURE` 关键字定义。例如，要创建一个名为 `LINEITEM_RAIL` 的安全视图，该视图从 Snowflake 示例数据库表 `LINEITEM` 中选择数据，并筛选出运输方式等于 `'RAIL'` 的行，您将使用以下命令：

```sql
create secure view LINEITEM_RAIL as
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.LINEITEM
where l_shipmode = 'RAIL';
```

要验证安全视图是否已创建并且确实是安全的，您可以使用 `SHOW VIEWS` 命令，如下所示：

```sql
show views like '%RAIL%';
```

此命令的输出应包含 `LINEITEM_RAIL` 视图，并且 `IS_SECURE` 列应包含值 `TRUE`。

同样，当您创建安全物化视图时，使用 `SHOW MATERIALIZED VIEWS` 命令并检查 `IS_SECURE` 列以确定视图是否安全。

要将现有视图转换为安全视图，请在 `ALTER VIEW` 或 `ALTER MATERIALIZED VIEW` 命令中设置 `SECURE` 关键字。要将安全视图转换为标准视图，请取消设置 `SECURE` 关键字。例如，要将您之前创建的安全视图 `LINEITEM_RAIL` 转换为标准视图，您使用以下命令：

```sql
alter view LINEITEM_RAIL unset SECURE;
```

要将同一视图设置回安全视图，您使用此命令：

```sql
alter view LINEITEM_RAIL set SECURE;
```

只有被授予拥有安全视图角色的用户才被允许查看安全视图的定义。未经授权的用户将无法通过以下任何方式看到安全视图的定义：

*   执行 `SHOW VIEWS` 或 `SHOW MATERIALIZED VIEWS` 命令。
*   使用 `GET_DDL` 实用函数。
*   从 Information Schema 中的 `VIEWS` 视图中进行选择。
*   从 Account Usage 中的 `VIEWS` 视图中进行选择。

查询配置文件也不会显示任何安全视图详细信息。这甚至适用于安全视图的所有者，因为其他用户可能能够查看所有者的查询配置文件。

Snowflake 不显示涉及安全视图的查询所扫描的数据量或总数据量。这是为了向仅能访问数据子集的用户隐藏数据大小信息，他们可能由此推断出总数据量。

### 使用安全视图的最佳实践

虽然安全视图可以防止用户查看被视图过滤的数据，但数据仍有可能以其他方式暴露。

一个这样的例子是使用序列为表生成主键。如果这些键显示给无法访问所有底层数据的用户，他们可能仍然能够猜测数据分布。例如，使用 Snowflake 示例数据库中的 `ORDERS` 表，让我们创建一个视图来筛选其中一位文员的订单：

```sql
create secure view ORDERS_CLERK682 as
select *
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.ORDERS
where o_clerk = 'Clerk#000000682';
```

假设文员编号 `682` 仅被允许通过安全视图 `ORDERS_CLERK682` 查看他们自己的订单数据。如果名为 `O_ORDERKEY` 的主键列是由 `序列` 生成的，那么该文员仍然可以推断出在该用户有权访问的两个订单创建时间戳之间创建的订单总数。用户可能执行以下查询：

```sql
select o_orderkey, o_orderdate
from ORDERS_CLERK682
order by o_orderdate;
```

根据结果，用户可能通过减去订单键中的序列号来猜测在两个订单日期之间创建了多少订单。如果不想向用户暴露此信息，您可以使用各种方法来隐藏详细信息：

*   如果不需要，不要在视图中包含序列生成的列。
*   用随机标识符替换序列生成的值，或使用 `哈希` 对其进行混淆。

即使通过创建安全视图隐藏了所有敏感数据和查询详细信息，用户仍然可以根据查询执行时间的长短对底层数据量做出观察。

为了防止用户知道从视图查询的执行时间，建议以安全物化视图的形式物化数据，而不是创建安全视图。对于 `ORDERS` 表，可以为每位文员创建一个单独的安全物化视图，其中仅包含该文员可访问的订单，并授予相应的角色以允许每位文员访问该视图。

## 安全用户定义函数

# 安全用户定义函数

与视图类似，SQL 用户定义函数（UDF）的一些内部优化需要访问函数所用表中的底层数据。这可能会导致对 UDF 用户隐藏的数据被暴露。

为确保用户无法访问底层数据，Snowflake 提供了安全 UDF，其定义和详细信息仅对被授予拥有该 UDF 角色的用户可见。

Snowflake 查询优化器在安全 UDF 中使用的优化策略与常规 UDF 不同。这可能会降低安全 UDF 的性能。因此，您只应在希望保护数据或函数详细信息不被用户暴露的情况下创建安全 UDF，而在常规 UDF 足够使用的情况下则不应使用。

如果您通过使用安全对象（如安全视图或安全 UDF）来限制对数据的访问，请确保访问相同数据的所有对象都是安全的。否则，如果一种类型的对象是安全的而另一种不是，数据仍然会被暴露。

## 创建安全 UDF

要创建安全 UDF，请在 `CREATE FUNCTION` 命令中使用 `SECURE` 关键字。例如，假设您需要为少数选定客户计算特殊的客户折扣，但又不希望用户知道应用此折扣的计算方法。为此，您创建了一个名为 `CALC_CUST_DISCOUNT` 的安全函数，该函数基于 Snowflake 示例数据库中 `ORDERS` 表的订单为少数选定客户计算特殊折扣。您可以使用以下命令创建该安全函数：

```sql
create secure function CALC_CUST_DISCOUNT ()
returns table (o_orderkey number, cust_discount number)
language sql
as
$$
select o_orderkey,
case when o_custkey in (22768, 918242, 995239, 1070557)
then o_totalprice * 0.1
else 0 end as cust_discount
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF10.ORDERS
$$
;
```

要验证安全 UDF 是否已创建并且确实是安全的，您可以使用 `SHOW FUNCTIONS` 命令，如下所示：

```sql
show functions like '%DISCOUNT%';
```

此命令的输出应包含 `CALC_CUST_DISCOUNT` 函数，并且 `IS_SECURE` 列应包含值 `'Y'`。

要将现有函数转换为安全函数，请在 `ALTER FUNCTION` 命令中设置 `SECURE` 关键字。要将安全函数转换为标准函数，请取消设置 `SECURE` 关键字。例如，要将您之前创建的名为 `CALC_CUST_DISCOUNT` 的安全函数转换为标准函数，请使用以下命令：

```sql
alter function CALC_CUST_DISCOUNT unset SECURE;
```

要将同一函数设置回安全函数，请使用此命令：

```sql
alter function CALC_CUST_DISCOUNT set SECURE;
```

只有被授予拥有安全 UDF 角色的用户才被允许查看该安全函数的定义。未经授权的用户将无法通过以下任何方式查看安全函数的定义：

*   执行 `SHOW FUNCTIONS` 命令
*   使用 `GET_DDL` 实用程序函数
*   从信息模式（Information Schema）中的 `FUNCTIONS` 视图进行查询

查询配置文件也不会显示任何安全 UDF 的详细信息。这甚至适用于安全 UDF 的所有者，因为其他用户可能能够查看所有者的查询配置文件。

Snowflake 不会显示使用安全 UDF 的查询所扫描的数据量或总数据量。这是为了向只能访问数据子集的用户隐藏关于数据大小的信息，以免他们推断出数据总量。

## 安全 UDF 的最佳实践

尽管安全函数可以防止用户查看被函数过滤掉的数据，但仍有其他方式可能导致数据暴露。

一个这样的例子是在表中使用序列生成主键。与安全视图类似，如果这些键对无法访问所有底层数据的用户可见，他们可能仍然能够猜测数据分布。因此，就像您不会在安全视图中显示它一样，要么隐藏要么不包含序列生成的列作为函数的输出。

# 总结

本章概述了安全数据共享，接着讨论了直接共享、Snowflake Marketplace 和数据交换。还介绍了安全视图和安全用户定义函数（UDF），它们经常与安全数据共享一起使用。

下一章将回顾 SQL 脚本和 Snowpark。

# SQL 脚本和 Snowpark

除了使用 SQL 查询数据外，Snowflake 还支持以编程方式处理数据，形式包括编写过程化代码块、创建存储过程和函数以及创建 API 调用。

本章回顾 Snowflake 脚本和 Snowpark，这两个功能用于在 Snowflake 中以编程方式处理数据。对于 SnowPro Core 考试，您不需要了解编写代码的所有细节，因为这会在高级考试中进行测试。但您需要对 Snowflake 脚本和 Snowpark 有一个概述性的理解，本章将对此进行描述。

## Snowflake 脚本

当仅使用 SQL 语句查询数据无法满足您的需求时，Snowflake 提供了脚本结构，允许您编写过程化逻辑。您可以使用 Snowflake 脚本来编写存储过程、函数和过程化代码块。

## Snowflake 脚本块

一个 Snowflake 脚本块由关键字分隔的部分组成，例如：

```sql
DECLARE
-- （变量、游标、异常、结果集）
BEGIN
-- （Snowflake 脚本和 SQL 语句）
EXCEPTION
-- （处理异常的语句）
END;
```

每个部分可以包含服务于不同目的的各种元素，如下所示：

*   `DECLARE`。在块的这个部分，您可以声明将要使用的任何变量、游标、异常或结果集。这是一个可选部分。
*   `BEGIN … END`。在 `BEGIN` 和 `END` 关键字之间的块部分是您编写 SQL 语句和其他 Snowflake 脚本结构的地方。
*   `EXCEPTION`。在块的这个部分，您可以编写任何异常处理代码，如果您将使用它来捕获异常的话。这是一个可选部分。

最基本的 Snowflake 脚本块只需要 `BEGIN` 和 `END` 关键字。例如，这是一个创建两个名为 `FRUIT` 和 `FRUIT_INVENTORY` 表的代码块：

```sql
BEGIN
create table FRUIT (
fruit_id number,
name varchar,
color varchar
);
create table FRUIT_INVENTORY (
fruit_id number,
inv_date date,
amount_kg number
);
END;
```

要执行该块，只需像在 Snowsight 中执行任何 SQL 查询一样执行它，选择您喜欢的数据库、模式和虚拟仓库。

注意：本章中的示例使用 Snowsight。如果您碰巧使用的是经典 UI，请参阅 Snowflake 文档了解如何格式化和执行代码。

此代码块被称为*匿名*块，因为它可以独立执行且没有名称。或者，您可以在存储过程的主体中使用块。以下是一个包含 Snowflake 脚本块的存储过程示例：

```sql
create procedure CREATE_SAMPLE_TABLES()
returns number
language sql
as
BEGIN
create or replace table FRUIT (
fruit_id number,
name varchar,
color varchar
);
create or replace table FRUIT_INVENTORY (
fruit_id number,
inv_date date,
amount_kg number
);
END;
```

要执行存储过程，请使用 `CALL` 语句，如下所示：

```sql
call CREATE_SAMPLE_TABLES();
```

# 声明变量

在 Snowflake 脚本中，您可以声明变量并定义其数据类型。变量可用于表达式、SQL 语句或 Snowflake 脚本结构中。您可以通过指定确切的数据类型来显式定义变量的数据类型。或者，您可以为变量提供一个初始值，Snowflake 将根据您提供的值来推断数据类型。

您可以通过使用以下语法的一种版本，在代码块的 `DECLARE` 部分声明变量：

```
<variable_name> <data_type>;
<variable_name> <data_type> DEFAULT <value>;
<variable_name> DEFAULT <value>;
```

在这些示例中，`<variable_name>` 是变量的名称，`<data_type>` 是变量的数据类型。数据类型可以是以下之一：

*   SQL 数据类型
*   `CURSOR`
*   `RESULTSET`
*   `EXCEPTION`

以下是一个在代码块的 `DECLARE` 部分声明变量的代码块示例：

```
DECLARE
  weight_lb number;
  weight_kg number;
BEGIN
  weight_lb := 145;
  weight_kg := 0.453592 * weight_lb;
  return weight_kg;
END;
```

此示例声明了两个名为 `WEIGHT_LB` 和 `WEIGHT_KG` 的变量。它将值 `145` 赋给变量 `WEIGHT_LB`。然后，它在计算中使用此变量（将值从磅转换为千克），将计算结果赋给变量 `WEIGHT_KG`，并返回此变量的值。在代码块内部声明的变量不能在代码块外部使用。

您也可以在使用变量之前，在代码块的 `BEGIN` 和 `END` 关键字内，使用 `LET` 命令声明变量，例如：

```
DECLARE
  weight_kg number;
BEGIN
  let weight_lb := 145;
  weight_kg := 0.453592 * weight_lb;
  return weight_kg;
END;
```

当您声明变量而没有显式指定数据类型时，如前面的示例所示，Snowflake 脚本会从您赋给变量的表达式推断数据类型。为避免歧义，特别是当一个表达式可能求出多种数据类型时，Snowflake 建议您显式定义数据类型。

## 为变量赋值

要为变量赋值，请使用 `:=` 运算符，如下所示：

```
<variable_name> := <expression>;
```

您也可以在 SQL 语句中使用变量，这有时被称为*绑定*。在这种情况下，您必须在变量名前加上冒号。例如，要将 `WEIGHT_KG` 变量的值插入表中，请使用以下语法：

```
insert into FRUIT_INVENTORY (amount_kg) values (:weight_kg);
```

变量也可以用作对象的名称，例如表名。在这种情况下，请用 `IDENTIFIER` 关键字包裹变量。例如，要从一个名称存储在 `TABLE_NAME` 变量中的表中选择数据，请使用以下语法：

```
select sum(amount_kg) from identifier(:table_name);
```

如果您在表达式或与 `RETURN` 等 Snowflake 脚本语言元素一起使用变量，则不必在变量前加冒号前缀。例如，要返回 `WEIGHT_KG` 变量的值，不需要冒号前缀：

```
return weight_kg;
```

当代码块在存储过程中使用时，它们可以使用作为参数传递给过程的变量。例如，基于之前用于重量转换的匿名块，创建一个名为 `CONVERT_WEIGHT` 的存储过程：

```
create procedure CONVERT_WEIGHT()
  returns number
  language sql
  as
DECLARE
  weight_lb number;
  weight_kg number;
BEGIN
  weight_lb := 145;
  weight_kg := 0.453592 * weight_lb;
  return weight_kg;
END;
```

当然，这个存储过程不太实用，因为包含磅重量值的 `WEIGHT_LB` 变量是在代码块内部定义的。如果您将 `WEIGHT_LB` 变量的值作为参数提供给过程，会实用得多，像这样：

```
create procedure CONVERT_WEIGHT(weight_lb number)
  returns number
  language sql
  as
DECLARE
  weight_kg number;
BEGIN
  weight_kg := 0.453592 * weight_lb;
  return weight_kg;
END;
```

因为 `WEIGHT_LB` 变量在存储过程中用作参数，所以不需要在代码块中声明。当您在存储过程中使用它时，引用它无需冒号前缀。

要执行存储过程，请使用 `CALL` 语句并提供输入参数的值，像这样：

```
call CONVERT_WEIGHT(145);
```

## 分支与循环

Snowflake 脚本提供了各种分支和循环语句，包括用于分支的 `IF` 和 `CASE` 语句，以及可用于过程逻辑中循环的 `FOR`、`WHILE`、`REPEAT` 和 `LOOP` 语句。

以下是一个 `IF` 语句示例：

```
BEGIN
  let weight_lb := 114;
  IF (weight_lb < 100) THEN
    return 'less than 100';
  ELSEIF (weight_lb = 100) THEN
    return 'exactly 100';
  ELSE
    return 'more than 100';
  END IF;
END;
```

如您所见，`IF` 语句的行为与许多编程语言中的 `IF` 结构类似，包括 `IF`、`THEN`、`ELSEIF` 和 `ELSE` 关键字。

**注意：** 紧接在 `IF` 关键字之后进行求值的表达式必须包含在括号中。

`CASE` 语句的行为类似于 `IF` 语句，但可以有多个条件。在 `CASE` 语句中，您为给定表达式的不同可能值定义不同的 `WHEN` 子句。Snowflake 执行值与表达式匹配的第一个 `WHEN` 子句。

例如，要根据 `FRUIT_NAME` 变量的值执行不同的语句，您可以为该变量的每个可能值定义一个 `WHEN` 子句，并提供要执行的相应语句，像这样：

```
BEGIN
  let fruit_name := 'banana';
  CASE (fruit_name)
    WHEN 'apple' THEN
      return 'red';
    WHEN 'banana' THEN
      return 'yellow';
    WHEN 'avocado' THEN
      return 'green';
    ELSE
      return 'unknown';
  END;
END;
```

`FOR` 循环可以基于计数器，类似于许多编程语言，以计数器的值指定的次数重复一组命令。在 Snowflake 脚本中，`FOR` 循环也可用于遍历结果集的每一行。例如，以下基于计数器的 `FOR` 循环执行五次：

```
DECLARE
  counter integer default 0;
  maximum_count integer default 5;
BEGIN
  FOR i in 1 to maximum_count do
    counter := counter + 1;
  END FOR;
  return counter;
END;
```

一个基于游标的 `FOR` 循环示例将在下一节演示。

Snowflake 脚本还支持其他类型的循环——例如 `WHILE`、`REPEAT` 和 `LOOP`。有关语法详细信息和更多信息，请参阅 Snowflake 文档。

在循环结构中，您可以通过执行 `BREAK` 命令来控制何时提前终止循环。这会停止当前迭代并跳过任何剩余的迭代。您可以使用 `CONTINUE` 命令跳转到循环迭代的末尾，跳过循环中剩余的语句但继续下一次迭代。

## 游标

在 Snowflake 脚本块中，你可以使用 `INTO` 子句将 `SELECT` 语句返回的值赋给变量。例如：

```
DECLARE
    v_id integer;
    v_name varchar;
    v_color varchar;
BEGIN
    select fruit_id, name, color
    into v_id, v_name, v_color
    from FRUIT
    where fruit_id = 1;
END;
```

使用此语法时，第一个变量 `v_id` 被设置为 `SELECT` 语句中第一列的值；第二个变量 `v_name` 被设置为第二列的值；依此类推。然而，此语法仅在 `SELECT` 语句返回单行时才能正确工作——这就是为什么查询中有一个额外的 `WHERE` 条件来筛选单个 `FRUIT_ID`。

当你需要处理从 `SELECT` 语句返回的多行数据时，可以使用游标（cursor）来逐行遍历查询结果。使用游标需要执行以下步骤：

*   在块的 `DECLARE` 部分声明游标，提供游标将要执行的查询。

*   在代码块的主体部分，位于 `BEGIN` 和 `END` 关键字之间，执行 `OPEN` 命令来打开游标、执行查询并将结果加载到游标中。然后执行 `FETCH` 命令来获取每一行，并使用循环命令进行处理。处理完所有行后，执行 `CLOSE` 命令关闭游标。

*   或者，在代码块的主体部分（`BEGIN` 和 `END` 关键字之间），执行基于游标的 `FOR` 循环来遍历结果集。在 `FOR` 循环中使用游标时，你无需显式地打开和关闭游标。

# 使用你之前创建的 `FRUIT` 和 `FRUIT_INVENTORY` 表并插入一些数据

使用你之前创建的 `FRUIT` 和 `FRUIT_INVENTORY` 表并插入一些数据，以便有一个可操作的示例：

```sql
insert into FRUIT values
    (1, 'apple', 'red'),
    (2, 'banana', 'yellow'),
    (3, 'avocado', 'green');
insert into FRUIT_INVENTORY values
    (1, sysdate(), 110),
    (2, sysdate(), 80),
    (3, sysdate(), 145);
```

现在，在块的 `DECLARE` 部分为一个 `SELECT` 语句声明一个游标，然后在块的主体部分使用基于游标的 `FOR` 循环来处理该游标。使用以下语法来实现：

```sql
DECLARE
    c1 cursor for
        select amount_kg from FRUIT_INVENTORY;
    total_amount number default 0;
BEGIN
    FOR record in c1 do
        total_amount := total_amount + record.amount_kg;
    END FOR;
    return total_amount;
END;
```

在此代码块中，你为查询 `select amount_kg from FRUIT_INVENTORY` 声明了一个名为 `c1` 的游标。你声明了一个名为 `total_amount` 的变量，初始值为 `0`。在代码块的主体部分（`BEGIN` 和 `END` 关键字之间），你编写了一个 `FOR` 循环（以 `FOR` 关键字开始，以 `END FOR` 关键字结束），它使用 `record` 变量遍历游标返回的每一行。对于每一行，`amount_kg` 列的值（引用为 `record.amount_kg`）被累加到 `total_amount` 变量中。完成 `FOR` 循环后，一个 `RETURN` 语句返回了 `total_amount` 变量。

除了循环遍历游标的每条记录，你也可以从游标返回一个表。为此，可以将 `RESULTSET_FROM_CURSOR` 函数与 `TABLE` 关键字结合使用，如下所示：

```sql
DECLARE
    c2 cursor for
        select FRUIT.name, FRUIT_INVENTORY.amount_kg
        from FRUIT_INVENTORY
        inner join FRUIT
            on FRUIT.fruit_id = FRUIT_INVENTORY.fruit_id;
BEGIN
    open c2;
    return TABLE(resultset_from_cursor(c2));
END;
```

在此代码中，你为一个连接 `FRUIT` 和 `FRUIT_INVENTORY` 表并在查询结果中返回某些列的查询声明了一个名为 `c2` 的游标。在代码块的主体部分（`BEGIN` 和 `END` 关键字之间），你使用 `OPEN` 语句打开了游标并执行了查询。然后你使用 `RETURN` 语句从代码块中返回了一个表。

## 受影响的行数

每个 DML 命令执行后，Snowflake 脚本会设置以下全局变量：

*   `SQLROWCOUNT`：受上一条 DML 语句影响的行数。
*   `SQLFOUND`：如果上一条 DML 语句影响了一行或多行，则为 `True`。
*   `SQLNOTFOUND`：如果上一条 DML 语句影响了零行，则为 `True`。

以下示例使用代码块更新 `FRUIT_INVENTORY` 表中的一条记录，并返回 `SQLROWCOUNT` 的值，该值指示有多少行已被更新：

```sql
BEGIN
    update FRUIT_INVENTORY
    set amount_kg = 175 where fruit_id = '2';
    return SQLROWCOUNT;
END;
```

在此示例中，更新了一行，因此返回值为 `1`。类似地，你也可以返回 `SQLFOUND` 变量的值，该值将为 `TRUE`。

## 上一个查询的查询 ID

另一个有用的全局变量是 `SQLID`。此变量包含最后执行的查询的查询 ID。

使用前面更新 `FRUIT_INVENTORY` 表的代码块示例，你可以返回 `SQLID` 的值：

```sql
BEGIN
    update FRUIT_INVENTORY
    set amount_kg = 150 where fruit_id = '3';
    return SQLID;
END;
```

在此示例中，`UPDATE` 语句的查询 ID 从代码块中返回。

### 处理异常

与许多编程语言类似，当错误发生时可以引发异常，Snowflake scripting 也允许你在脚本块中引发异常。异常可能因多种原因发生，例如数据库错误、脚本代码中的语法错误、数据类型转换错误等。

由于 Snowflake scripting 块可以嵌套，异常处理程序也可以嵌套。当在 Snowflake scripting 块中引发异常时，Snowflake 会按以下优先级顺序查找异常处理程序：

*   如果发生异常的块自身有能捕获该异常的异常处理程序，则执行该异常处理程序。
*   如果该块没有自己的异常处理程序，则会执行包含当前块的块的异常处理程序。
*   异常处理嵌套会继续，遵循脚本块的嵌套层次结构。每次发生错误时，如果当前块中没有异常处理程序，异常会向外传递一层，直到找到合适的异常处理程序或到达最外层。

要在 Snowflake scripting 中编写异常处理程序，请使用 `EXCEPTION` 子句。在此块的部分中，你可以使用 `WHEN` 子句来处理各个异常。Snowflake scripting 已内置一些常见异常，但如果需要，你也可以声明自己的异常。Snowflake scripting 目前提供以下内置异常：

*   `STATEMENT_ERROR`。因执行语句时出错而引发。
*   `EXPRESSION_ERROR`。因与表达式相关的错误而引发；例如，如果你尝试将表达式的值赋给不兼容数据类型的变量。

关于内置异常的附加信息可通过每个异常返回的几个变量获取：

*   `SQLCODE`。指示错误代码的整数。
*   `SQLERRM`。包含错误消息的字符串。
*   `SQLSTATE`。基于 ANSI SQL 标准的代码。

要处理任何其他未命名的异常，请在 `WHEN` 子句中使用 `OTHER` 关键字。

例如，以下代码块尝试从 `FRUIT` 表中选择多行，并使用 `INTO` 子句将结果存储到变量中。如前所知，此语句将失败，因为你不能在变量中存储多个值。你将在添加到代码块的 `EXCEPTION` 部分中捕获此异常：

```sql
DECLARE
  v_name varchar;
BEGIN
  select name
  into v_name
  from FRUIT;
  return v_name;
EXCEPTION
  WHEN statement_error THEN
    return object_construct('Error type', 'Statement error',
                           'SQLCODE', sqlcode, 'SQLERRM', sqlerrm,
                           'SQLSTATE', sqlstate);
  WHEN expression_error THEN
    return object_construct('Error type', 'Expression error',
                           'SQLCODE', sqlcode, 'SQLERRM', sqlerrm,
                           'SQLSTATE', sqlstate);
  WHEN other THEN
    return object_construct('Error type', 'Other error',
                           'SQLCODE', sqlcode, 'SQLERRM', sqlerrm,
                           'SQLSTATE', sqlstate);
END;
```

执行此代码块后，你应该会看到从 `EXCEPTION` 部分返回的以下值：


```json
{
  "Error type": "Statement error",
  "SQLCODE": 92219,
  "SQLERRM": "A SELECT INTO statement expects exactly 1 returned row, but got 3.",
  "SQLSTATE": "22000"
}
```

与其他编程语言类似，一旦异常被处理，代码块本身不会以错误状态结束。是否发生异常将由下游编程逻辑来检查。

### 更多信息

前面的章节概述了 Snowflake scripting，让你对可用功能有基本的了解。有关 Snowflake scripting 的更多详细信息，请参阅 Snowflake 文档。

## Snowpark

Snowpark 是 Snowflake 的一个开发者框架，它使用户能够使用他们熟悉的编程语言编写代码。他们可以使用 API 在 Snowflake 中查询数据。这非常高效，因为代码是在 Snowflake 内部执行的。Snowpark 的用例包括数据转换、数据扩充、机器学习以及实现业务逻辑的许多方面。

使用 Snowpark，你可以使用支持的编程语言之一，结合你偏好的外部库和自定义模块，创建你自己的用户定义函数（`UDF`）。然后代码在数据存储所在的 Snowflake 中执行。因为你的数据和代码都包含在一个系统中，而不是在平台之间移动，所以系统是安全的，并能抵御外部威胁。因此，它充分利用了 Snowflake 的安全和治理功能。

目前，Snowpark 支持以下编程语言：

*   Scala

*   Java

*   Python

### 创建 UDF

在 Snowpark 中，你可以使用编写客户端代码的相同语言来编写用户定义函数（`UDF`）——例如，在 Scala 中作为匿名函数或在 Python 中作为 lambda 函数。

以下是一个用 Python 语言编写的 `UDF` 示例：

```sql
create or replace function CONVERT_WEIGHT_UDF(weight_lb number)
  returns number
  language python
  runtime_version = '3.8'
  handler = 'f_convert_weight'
  as
$$
def f_convert_weight(weight_lb):
  return weight_lb * 0.453592
$$;
```

如你所见，`LANGUAGE` 关键字指定 Python 为函数中将使用的语言。所有 Python 函数都需要 `RUNTIME_VERSION` 关键字，你在其中指定将用于执行代码的 Python 版本。`HANDLER` 关键字指示将由存储过程调用的 Python 函数的名称；此函数必须在过程的主体中编码。

要执行该函数，请在 `SELECT` 语句中使用它并提供输入参数的值，如下所示：

```sql
select CONVERT_WEIGHT_UDF(145);
```

同样，你可以用其他支持的编程语言编写函数和存储过程。有关每种编程语言的更多信息，请参阅 Snowflake 文档。

### 数据帧

要在 Snowpark 中处理数据，你需要使用数据帧。数据被加载到数据帧中，Snowpark 提供了可用于处理数据的方法。要填充数据帧，你需要使用相应的方法从 Snowflake 检索数据，最常见的是执行 `SELECT` 语句。用于处理数据的方法允许你创建会话、执行 SQL 语句、使用内置函数等。

Snowpark 的另一个好处是代码是延迟执行的。这意味着数据仅在需要时才在 Snowflake 和客户端应用程序之间传输，例如通过在客户端应用程序中调用评估数据帧的方法。在此之前，你代码中的数据帧不会填充数据。

### 更多信息

有关 Snowpark 的更多信息，特别是关于你偏好的编程语言，请参阅 Snowflake 文档。请注意，关于 Snowpark 支持的每种编程语言的细节不会在 SnowPro Core 考试中进行测试。

## 后续步骤

本章回顾了 `Snowflake 脚本` 和 `Snowpark`，这是在 Snowflake 中以编程方式处理数据的两大功能。

这是 SnowPro Core 认证学习指南的最后一章。Snowflake 在持续演进，因此本指南中描述的关于 Snowflake 功能及 Snowsight 用户界面的一些细节，可能在本书编写后已发生变化。有鉴于此，我们建议你在备考时，除阅读本指南外，也参考 Snowflake 官方文档。阅读 Snowflake 文档有两大目的：

*   它将巩固你的知识，因为你将第二次复习这些材料。

*   它能让你查阅到最新的信息，以防本指南编写后某些功能已有更新。

一旦你已研读完本指南的所有章节，并完成了所有练习，且自信已掌握相关内容，你便已准备好参加考试。请回到第[1]章，并按照指引注册考试。
