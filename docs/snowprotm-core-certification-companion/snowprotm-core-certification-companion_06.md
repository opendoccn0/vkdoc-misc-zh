# Snowflake 网页界面

首次登录 Snowflake 时，您会看到名为 **Snowsight** 的 Snowflake 网页界面。通过 Snowsight 网页界面，您可以执行 Snowflake 操作，包括：
*   创建并执行 SQL 查询
*   将数据加载到表中
*   监控查询性能并查看查询历史记录
*   创建和管理用户
*   管理您的用户偏好设置并更改密码
*   创建和使用虚拟仓库
*   创建和修改数据库及数据库对象
*   与其他 Snowflake 账户共享数据
*   使用 Snowflake Marketplace

注意：在 Snowsight 之前，使用的是经典网页界面与 Snowflake 交互。当您搜索有关 Snowflake 功能的信息时，可能仍会看到使用经典网页界面的图像，它与 Snowsight 看起来不同。不要让这阻碍您；只需记住，基本的 Snowflake 功能在两个界面中是相似的。

左侧导航栏（如图 2-1 所示）是在 Snowsight 中导航的主要方式。

![](img/536134_1_En_2_Fig1_HTML.jpg)

一位用户的首个界面的导航栏截图，列出了工作表、仪表板、数据、市场、活动、管理、帮助和支持选项。

**图 2-1** Snowsight 中的左侧导航栏

为帮助您快速开始使用 Snowflake，以下部分简要回顾了用户界面。菜单中提供的大多数功能将在后续章节中更详细地介绍。

## 用户菜单

您可以通过点击左侧导航栏顶部用户名旁边的向下箭头来访问用户菜单。此菜单包含如图 2-2 所示的选项。

![](img/536134_1_En_2_Fig2_HTML.jpg)

一位用户的 Snowsight 用户菜单截图。列出了切换角色为公共、个人资料、文档、支持和退出登录。

**图 2-2** Snowsight 中的用户菜单

您可以通过用户菜单执行以下操作：
*   **切换角色。** 切换您想要使用的角色。
*   **个人资料。** 修改您的用户偏好设置或更改密码。
*   **文档。** 打开 Snowflake 文档。
*   **支持。** 提交并跟进您的支持案例。尽管此菜单选项可用，但当您使用 30 天免费试用 Snowflake 账户时，无法提交支持案例。
*   **退出登录。** 退出 Snowflake 网页界面。

## 工作表

您将花费大部分时间在工作表中编写 SQL 查询和运行命令。不出所料，工作表页面是 Snowsight 中的首页。它允许您创建、查看和管理工作表。

要创建新工作表，请点击 `+Worksheet` 按钮。您创建的每个新工作表都根据创建时的时间戳命名。您可以通过点击屏幕左上角主页图标（灰色房子）旁边的工作表名称并输入名称来重命名工作表。例如，您可以将其命名为 `First worksheet`，如图 2-3 所示。

![](img/536134_1_En_2_Fig3_HTML.jpg)

带有向下箭头的第一个工作表的截图。其中包含主页图标。

**图 2-3** 工作表名称

提示：为每个新工作表重命名一个有意义的名称。这比保留默认的时间戳名称要好。这将帮助您和其他人以后通过描述性名称找到您的工作。

创建新工作表后，您就可以在该工作表中编写、修改和执行 SQL 查询。在键入 SQL 关键字时，您可以使用自动完成功能，按下 `Tab` 键。

在左侧边栏中，有两个选项卡——工作表和数据库——如图 2-4 所示。当您点击“数据库”选项卡时，您将看到您的角色被授权访问的所有 Snowflake 对象列表，例如数据库、模式、表、视图、暂存区等。

![](img/536134_1_En_2_Fig4_HTML.jpg)

用户界面窗口包含 2 个选项卡：工作表和数据库。选中的数据库选项列出了 sales。Sales 列表包含信息模式、公共和 sales 数据。Sales 数据包含 customers 表。

**图 2-4** 数据库选项卡

当您将鼠标悬停在对象名称上时，可以使用三个点菜单将对象的完整限定名称放入您的 SQL 查询中。

要执行查询，请点击屏幕右上角的“播放”按钮（带有向右箭头的蓝色圆圈）。SQL 查询执行后，您将在屏幕下部看到结果数据记录，类似于图 2-5 所示。

![](img/536134_1_En_2_Fig5_HTML.png)

Snowflake 示例数据 T P CH S F1 的截图有 3 个选项：对象、编辑器和结果。下方是一个包含 9 行 3 列（c cust key、c name、c add）的表格。右侧，查询详细信息列出了查询持续时间、c cust key 和 c name。

**图 2-5** 在 Snowsight 中使用工作表

如果您在工作表上设置了上下文，则不必在 SQL 查询中使用完整限定的对象名称。默认情况下，每个新工作表创建时顶部都会显示“未选择数据库”。当您点击此文本旁边的向下箭头时，您会看到一个下拉列表，您可以在其中选择要在该工作表的所有查询中使用的数据库和模式。

在图 2-5 中，数据库和模式名称已更改为 `SNOWFLAKE_SAMPLE_DATA.TPCH_SF1`。您仍然可以在此工作表上编写访问其他数据库和模式的 SQL 查询，但必须使用完整限定名称。

使用完工作表后，点击屏幕左上角的“主页”图标（灰色房子）以返回默认屏幕。您将看到您的工作表列表。在此屏幕上，您可以执行其他操作，例如创建新工作表、将工作表分组到文件夹中、与其他用户共享工作表等。当您不再需要工作表时，也可以删除它们。

## 仪表板

仪表板页面是在 Snowsight 中策划可视化数据集合的入口点。SnowPro Core 考试不涵盖此功能。

## 数据

Snowsight 的“数据”区域允许您探索您的数据库和对象，包括表、视图、暂存区、存储过程等。当您点击一个对象时，根据对象的类型，更多信息将出现在屏幕的右窗格中。您将能够向 Snowflake 账户内的角色授予或撤销对对象的特权，并执行特定于每种对象类型的其他操作。第 3 章和第 4 章将探讨 Snowflake 中的各种对象及其属性。

## Snowflake Marketplace

Snowflake Marketplace 使您能够直接从 Snowflake 账户发现和查询第三方数据。您可以使用查询将第三方数据与您自己的数据连接起来，并使用来自不同供应商的数据，所有这些都位于您 Snowflake 账户中的一个位置。第 10 章更详细地介绍了 Snowflake Marketplace。

## 活动

Snowsight 的“活动”区域允许您监控活动，例如用户执行的查询、查询性能数据和数据加载状态。第 5 章和第 7 章提供了有关“活动”区域的更多信息。



## 管理员

Snowsight 的管理员区域供 Snowflake 管理员执行典型的管理任务，例如：

*   了解 Snowflake 使用情况
*   管理 Snowflake 仓库
*   设置并查看资源监控器的详细信息
*   管理用户和角色
*   管理网络策略并监控会话活动
*   查看账单信息并设置支付方式

后续章节将提供更多关于其中一些任务的详细信息，届时将介绍相关的功能。

## 合作伙伴连接

Snowsight 管理员区域中有一个名为合作伙伴连接的选项。这是 Snowflake 提供的一项便捷功能，允许您轻松试用来自选定 Snowflake 业务合作伙伴的各种第三方工具和服务。您可以通过创建所选合作伙伴的试用账户来实现这一点，从而在承诺购买任何产品之前测试他们的工具和服务。

合作伙伴连接包含在以下类别中提供工具和服务的合作伙伴：

*   机器学习和数据科学
*   安全与治理
*   SQL 开发和管理
*   数据集成
*   商业智能

合作伙伴连接只能由账户管理员访问，且这些管理员在 Snowflake 拥有已验证的电子邮件地址。

Snowflake 合作伙伴连接在不断变化，会添加新的合作伙伴。要获取当前支持的合作伙伴及其类别的完整列表，请访问 Snowflake 的网站以获取最新信息。

## 帮助与支持

当您点击 Snowsight 的帮助与支持区域时，可以选择学习选项。此页面提供指向文档和附加资源的链接，这些资源将帮助您学习 Snowflake。它是对本学习指南所涵盖内容的补充。

## SnowSQL

SnowSQL 是用于连接到 Snowflake 的命令行界面客户端。其主要目的是将数据加载到 Snowflake 中以及从 Snowflake 中卸载数据，但您可以执行任何 SQL 查询和命令来处理 Snowflake。

Snowflake 为以下平台提供 SnowSQL 客户端：

*   Microsoft Windows
*   macOS
*   Linux

SnowSQL 可以通过执行单个命令或在批处理中调用命令来交互式使用。

### 安装 SnowSQL

您使用 SnowSQL 在 Snowflake 中加载和卸载数据，如第 7 章所述。本节回顾下载和运行安装程序包以在 Microsoft Windows 上安装 SnowSQL 的步骤。要在 macOS 或 Linux 上安装 SnowSQL，请参阅 Snowflake 文档。

要下载 Windows 的 SnowSQL 安装程序，请访问以下 URL 的 SnowSQL 下载页面：

[`https://developers.snowflake.com/snowsql/`](https://developers.snowflake.com/snowsql/)

点击 SnowSQL for Windows 按钮。安装程序 MSI 文件将下载到您的计算机。双击 MSI 文件并按照安装程序提供的说明操作。

### 配置 SnowSQL

为了能够将 SnowSQL 与您的 Snowflake 账户一起使用，您必须提供连接信息。您可以在每次启动 SnowSQL 时在命令行中执行此操作。为了避免每次都这样做，您可以使用您的连接信息编辑 SnowSQL 配置文件。

导航到以下文件夹：

```
%USERPROFILE%\.snowsql
```

您应该会在此文件夹中看到一个名为`config`的文件。用您选择的文本编辑器编辑此文件。取消注释您将使用的配置参数，例如账户名、用户名和密码。如果需要，您还可以定义您的默认数据库名、模式名、仓库名或角色。

## 连接器和驱动程序

为了以编程方式访问 Snowflake，有许多连接器和驱动程序可用。这些连接器和驱动程序支持流行的开发平台和编程语言，特别是 Python、Spark、JDBC、ODBC、Kafka、Node.js、Go、.NET、PHP PDO 和 Snowflake SQL API。根据您想要使用的开发平台或编程语言，您将下载相应的连接器或驱动程序，并遵循 Snowflake 文档中提供的说明。

## 设置您的 Snowflake 账户

为了将您的 Snowflake 账户用于后续章节中介绍的实践示例，您必须设置一个初始虚拟仓库并配置 Snowflake 示例数据库。

### 创建虚拟仓库

为了能够运行查询，您需要一个虚拟仓库。为此，创建一个名为`COMPUTE_WH`、大小为 X-Small 的虚拟仓库，并将此仓库的使用权限授予账户中的所有人。如前所述，在 Snowsight 中创建一个新的工作表。键入以下命令并使用 Play 按钮执行每个命令：

```
use role SYSADMIN;
create warehouse COMPUTE_WH with warehouse_size = 'X-Small';
grant usage on warehouse COMPUTE_WH to PUBLIC;
```

创建虚拟仓库的详细信息在第 6 章中有更详细的解释。

### 配置 Snowflake 示例数据库

在 Snowsight 的左侧菜单中点击数据选项并选择数据库，如图 2-6 所示。

![](img/536134_1_En_2_Fig6_HTML.jpg)

数据和数据库 snowsight 选项的屏幕截图列出了工作表、仪表板、数据、市场、活动、管理员以及帮助和支持。数据选项列出数据库、私有共享和提供者工作室。选择了数据库选项。

图 2-6

Snowsight 中的数据和数据库选项

检查出现的数据库列表中是否有`SNOWFLAKE_SAMPLE_DATA`数据库可用。如果可用，您无需执行任何操作。

如果`SNOWFLAKE_SAMPLE_DATA`数据库不可用，您必须从 Snowflake 共享中创建它，并将使用权限授予账户中的所有人。如前所述，在 Snowsight 中创建一个新的工作表。键入以下命令并使用 Play 按钮执行每个命令：

```
use role ACCOUNTADMIN;
create database SNOWFLAKE_SAMPLE_DATA
from share sfc_samples.sample_data;
grant imported privileges on database SNOWFLAKE_SAMPLE_DATA
to role PUBLIC;
```

## 总结

本章回顾了 Snowflake 云数据平台的基本功能。它描述了各种 Snowflake 版本、云平台以及可以托管的区域。它探索了作为与 Snowflake 交互手段的 Web 用户界面，并介绍了命令行界面和 Snowflake 连接器。

它还对 Snowflake 账户进行了简要的初始设置，为后续章节中介绍的实践示例做准备。

下一章将深入探讨 Snowflake 架构，并更详细地解释构成该架构的不同组件。

