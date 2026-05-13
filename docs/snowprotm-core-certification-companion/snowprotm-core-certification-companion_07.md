# 3. Snowflake 架构

Snowflake 独特的架构由三层组成：

*   数据库存储
*   查询处理
*   云服务

与传统的数据库相比，分离成不同的层提供了卓越的灵活性和成本效益。

本章更详细地描述了每个架构层及其用途。然后，它逐步介绍并回顾了存储在 Snowflake 中的各种对象类型。



## 架构层级

Snowflake 将数据存储在一个中央数据仓库中，该仓库可从平台中的所有计算节点访问，这类似于传统的**共享磁盘**架构。查询则使用 MPP（大规模并行处理）计算集群进行处理，集群中的每个节点在本地存储一部分数据，这类似于**无共享**架构。这种组合既提供了共享磁盘架构的数据管理简便性，又兼具无共享架构的更优性能和可扩展性。

除了存储数据和处理查询外，Snowflake 还负责处理云服务，包括身份验证、访问控制、安全性、基础设施管理、查询优化和元数据管理。这三个架构层级如图 3-1 所示，并在以下各节中详细描述。

![](img/536134_1_En_3_Fig1_HTML.jpg)

Snowflake 架构图包含三层：云服务、查询处理和数据库存储。云服务层包含身份验证、访问控制、安全性、基础设施管理、查询优化和元数据管理。查询处理层有三个虚拟仓库。

图 3-1

Snowflake 的架构层级

### 数据库存储

Snowflake 架构的第一层是数据库存储。数据存储在托管 Snowflake 账户的云提供商（AWS、Azure 或 GCP）的对象存储中。当数据加载到 Snowflake 时——无论是结构化、半结构化还是非结构化数据——它都会被重新组织成 Snowflake 内部优化的、压缩的列式格式。

Snowflake 负责数据的内部存储方式。这些内部数据存储组件对用户不可见。数据只能通过执行 SQL 查询和语句来访问。

### 查询处理

Snowflake 架构的第二层是查询处理层。这是处理查询的地方。Snowflake 使用`虚拟仓库`（请勿与数据仓库混淆）来处理查询。每个虚拟仓库都是一个 MPP（大规模并行处理）计算集群，由 Snowflake 从云提供商分配的多个计算节点组成。

每个虚拟仓库都是一个独立的计算集群，不与其他虚拟仓库共享计算资源。这是 Snowflake 可扩展性的基础，因为每个虚拟仓库的性能不受其他虚拟仓库的影响。当用户增多时，可以 provision 更多虚拟仓库，而不会降低整体性能。

关于虚拟仓库的更详细描述见第 6 章。

### 云服务

Snowflake 架构的第三层是云服务层。这是一系列服务的集合，负责协调 Snowflake 中的所有活动，例如处理用户登录、处理用户请求、调度查询以及保障安全。云服务层运行在 Snowflake 从托管其账户的云提供商（AWS、Azure 或 GCP） provision 的计算实例上。

在该层管理的服务包括：

*   身份验证

*   基础设施管理

*   元数据管理

*   查询解析和优化

*   访问控制

后续章节将更详细地描述每一项服务。

## Snowflake 对象

Snowflake 中的所有数据都保存在数据库中。每个数据库由一个或多个模式组成，这些模式是数据库对象（如表和视图）以及其他类型对象（包括函数、存储过程、任务、流、序列等）的逻辑分组。您在 Snowflake 中可以创建的数据库数量、数据库内的模式数量以及模式内的对象数量没有限制。

关于每个数据库中所有对象的元数据都存储在一个名为 `INFORMATION_SCHEMA` 的专用模式中，该模式由 Snowflake 在账户的每个数据库中自动创建。此模式由 Snowflake 维护，并以只读方式提供给用户。数据库中对象的元数据以以下方式存储在 `INFORMATION_SCHEMA` 中：

*   包含数据库中所有对象的视图

*   包含非数据库对象（如角色和仓库）的视图

*   用于历史使用数据的表函数

您可以使用标准 SQL 查询查看存储在 `INFORMATION_SCHEMA` 中的数据。例如，要检索 Snowflake 名为 `SNOWFLAKE_SAMPLE_DATA` 的示例数据库中的所有表列表，您需要执行以下查询：

```sql
select *
from SNOWFLAKE_SAMPLE_DATA.INFORMATION_SCHEMA.TABLES;
```

图 3-2 显示了此查询的部分输出结果。

![](img/536134_1_En_3_Fig2_HTML.png)

一个 Information Schema 表由 3 列和 8 行组成。列标题为 table catalog、table schema 和 table name。

图 3-2

从 INFORMATION_SCHEMA 中的 TABLES 视图中选择

`INFORMATION_SCHEMA` 中视图或表函数的输出取决于授予用户当前角色的权限。仅返回当前角色已被授予访问权限的对象。

以下各节更详细地描述 Snowflake 的主要对象类型。

### 表

Snowflake 中的数据存储在数据库表中。与其他关系数据库类似，表由一组行和列组成。Snowflake 支持定义永久表、临时表或临时表。每种表类型都适用于特定的用例，主要取决于数据需要保留的时间。

#### 永久表

永久表是 Snowflake 中的默认表类型。这些表在用户会话结束后仍然持久存在，并且根据授予的权限可被其他用户访问。永久表中存储的数据受 Snowflake 存储保护的覆盖，可用于时间旅行和故障安全。

要创建表，请使用标准的 `SQL CREATE TABLE` 语句。但在此之前，由于表总是在数据库和模式中创建，您需要先创建一个名为 `SALES` 的新数据库和一个名为 `SALESDATA` 的新模式。对于此练习，您将使用 `ACCOUNTADMIN` 角色，因为它拥有所有必需的权限（您将在第 4 章学习如何创建自定义角色和授予权限）。本章的所有练习都将使用此角色、数据库和模式，所以现在就使用以下 SQL 语句创建它们：

```sql
use role ACCOUNTADMIN;
create database SALES;
create schema SALESDATA;
```

然后创建一个名为 `CUSTOMER` 的表，如下所示：

```sql
create table CUSTOMER (
c_custkey NUMBER(38,0) NOT NULL,
c_name VARCHAR(40),
c_address VARCHAR(255),
c_country VARCHAR(3),
c_mktsegment VARCHAR(255)
);
```

Snowflake 在大多数语句中支持 `CREATE OR REPLACE` 语法，包括 `CREATE TABLE` 语句，允许您无需先删除即可重新创建任何对象。

注意

虽然 Snowflake 支持用于创建主键、外键和唯一约束的标准 SQL 语法，但在将数据插入表时这些约束不会强制执行。只有 `NOT NULL` 约束会被强制执行。



#### 临时表

临时表用于存储仅在当前会话中使用的非永久性数据。一旦会话结束，存储在临时表中的数据将永久丢失，并且无法通过 Snowflake 数据保护功能恢复。临时表对其他用户或会话不可见。

在临时表存在的期间内，它会产生存储成本。

要创建临时表，请在 `CREATE TABLE` 语句中指定 `TEMPORARY` 关键字，例如：

```sql
create temporary table CUSTOMER_TEMP (
c_custkey NUMBER(38,0) NOT NULL,
c_name VARCHAR(40),
c_address VARCHAR(255),
c_country VARCHAR(3),
c_mktsegment VARCHAR(255)
);
```

Snowflake 允许您创建与现有永久表同名的临时表。如果您这样做，在创建临时表的会话期间，该临时表将优先于同名的永久表。这意味着当您执行一个使用表名的查询，而该表名同时被临时表和永久表使用时，查询将使用临时表而非永久表。

#### 瞬态表

瞬态表在数据保留时长和可见性方面介于永久表和临时表之间。瞬态表与永久表的关键区别在于瞬态表没有故障安全期。瞬态表与临时表的关键区别在于，瞬态表中的数据在用户会话结束后仍然保留，并且根据授予的权限，其他用户可以访问。

瞬态表用于不需要与永久表相同级别的数据保护和恢复的非永久性数据。瞬态表的一个用例是创建由 ETL 过程填充的中间表，这些表在每次 ETL 过程执行时被截断并重新填充。

瞬态表会产生存储成本。然而，与永久表相比，存储成本通常较低，因为没有与故障安全数据保护相关的额外成本。

注意：除了瞬态表，Snowflake 还支持创建瞬态数据库和瞬态模式。在瞬态模式中创建的所有表，以及在瞬态数据库中创建的所有模式，都是瞬态的。

要创建一个瞬态表，您需要指定 `TRANSIENT` 关键字，例如：

```sql
create transient table CUSTOMER_TRANSIENT (
c_custkey NUMBER(38,0) NOT NULL,
c_name VARCHAR(40),
c_address VARCHAR(255),
c_country VARCHAR(3),
c_mktsegment VARCHAR(255)
);
```

一旦创建了瞬态表，您将无法将其修改为永久表，反之亦然。原因是表类型是在创建表时定义的。如果您想将永久表转换为瞬态表或将瞬态表转换为永久表，您必须创建一个所需类型的新表，并将数据从源表插入到新表中。

要查看您创建的所有表的列表，您可以像之前一样查询 `INFORMATION_SCHEMA`。另一种方法是使用 `SHOW TABLES` 命令，这通常比查询 `INFORMATION_SCHEMA` 更高效，因为它不需要运行虚拟仓库来执行，并且将结果限制在当前模式：

```sql
show tables;
```

在当前 `SALESDATA` 模式中，此命令的示例输出如图 3-3 所示。

![](img/536134_1_En_3_Fig3_HTML.png)

图 3-3：`SHOW TABLES` 命令的示例输出

表 3-1 总结了永久、瞬态和临时表类型之间的区别。

表 3-1：表类型比较

| 表类型 | 持久性 | 时间旅行 | 故障安全 |
| --- | --- | --- | --- |
| 临时 | 剩余会话时间 | 0 或 1 天 | 0 天 |
| 瞬态 | 直到删除 | 0 或 1 天 | 0 天 |
| 永久（标准版） | 直到删除 | 0 或 1 天 | 7 天 |
| 永久（企业版及以上） | 直到删除 | 0 到 90 天 | 7 天 |

### 视图

Snowflake 支持创建标准 SQL 视图。视图基本上是一个命名的查询定义，它允许将查询的结果当作表来使用。视图的结果是在视图被另一个查询引用时，通过执行该查询创建的。

视图服务于多种目的，例如通过仅公开底层表中数据的子集来保护数据，或者通过将部分查询逻辑隐藏在视图后面（然后该视图在另一个查询中使用）来简化复杂查询。

实际上，任何 SQL 查询都可以用来创建视图。该查询在 `CREATE VIEW` 语句中指定。例如，要创建一个选择所有来自美国的客户（这些客户通过 `c_country` 列包含值 `'US'` 来标识）的视图，可以执行以下语句：

```sql
create view CUSTOMER_VIEW_US as
select
c_custkey,
c_name,
c_address,
c_country,
c_mktsegment
from CUSTOMER
where c_country = 'US';
```

如果未指定模式，Snowflake 会假定该表与视图位于同一模式中。

注意：在许多数据库中，当您创建视图而不指定模式时，数据库将使用当前模式。这种行为与 Snowflake 不同，因此请确保您彻底理解这个概念。

Snowflake 中的视图是只读的，这意味着您不能对视图执行 DML 命令，例如更新视图。

## 数据类型

Snowflake 支持大多数基本的 SQL 数据类型，这些类型可用于列、变量、表达式或参数。Snowflake 中的主要数据类型组是：

- 数值数据类型
- 字符串和二进制数据类型
- 逻辑数据类型
- 日期和时间数据类型
- 半结构化数据类型
- 地理空间数据类型

当数据类型兼容时，用一种数据类型表示的值可以转换为另一种数据类型。例如，`INTEGER` 数据可以转换为 `FLOAT`，或者如果 Snowflake 能够识别所提供字符串中的日期格式，`STRING` 数据可以转换为 `DATE`。

Snowflake 会在可能的情况下隐式完成数据类型转换。用户也可以使用以下任一函数或运算符显式地将值从一种数据类型转换为另一种数据类型：

- `CAST` 函数；例如 `CAST (amount AS INTEGER)`
- `::` 运算符；例如 `amount::INTEGER`
- 相应的 SQL 函数（如果可用）；例如 `TO_DATE('2022-07-04')`

### 数值数据类型

Snowflake 支持定点和浮点数值数据类型。最常用的定点数据类型是 `NUMBER`；它最多可以存储 38 位数字，并带有可选的精度（总位数）和标度（小数点右侧的位数），例如 `NUMBER(18, 2)`。`NUMBER` 的同义词是 `DECIMAL` 和 `NUMERIC`。

要定义整数数据类型，可以使用 `NUMBER(38, 0)`，这表示小数点右侧为零位数字。整数数据类型的同义词包括 `INT`、`INTEGER`、`BIGINT`、`SMALLINT` 等，其中您无需指定精度和标度。

浮点数可以定义为 `FLOAT`、`FLOAT4`、`FLOAT8`、`DOUBLE`、`REAL` 等。在 Snowflake 中，所有这些都表示为 64 位浮点双精度数。



### 字符串与二进制数据类型

Snowflake 支持 `VARCHAR` 数据类型，用于存储包含 Unicode UTF-8 字符的字符串。`VARCHAR` 关键字接受一个可选参数，用于表示将要存储的最大字符数，例如 `VARCHAR(255)`。如果不指定该参数，则将使用最大允许长度 16,777,216。

`VARCHAR` 类型的长度也受到最大字节数的限制，即 16MB。

**注意**
请牢记 16MB 的限制。这不仅是一个字符串的最大允许长度，也是 Snowflake 微分区的大小，它限制了可以作为单个单元存储在 Snowflake 中的所有对象和值的大小。

Snowflake 支持 `BINARY` 数据类型用于存储二进制字符串。二进制字符串的最大长度为 8MB，与编码无关。大小限制设定为 8MB 是为了确保该变量在转换为十六进制字符串时能够适配在 16MB 以内。

### 逻辑数据类型

Snowflake 支持 `BOOLEAN` 作为逻辑数据类型，其值为 `TRUE`、`FALSE` 或 `NULL`。`NULL` 值表示未知值，与其他数据类型中的情况相同。

布尔值可以根据以下映射关系从文本字符串和数值转换为逻辑值：

*   表示 `TRUE` 值的字符串：`'true'`、`'t'`、`'yes'`、`'y'`、`'on'`、`'1'`（不区分大小写）
*   表示 `FALSE` 值的字符串：`'false'`、`'f'`、`'no'`、`'n'`、`'off'`、`'0'`（不区分大小写）
*   表示 `FALSE` 值的数字：`0`（零）
*   表示 `TRUE` 值的数字：任何非零值

### 日期与时间数据类型

Snowflake 支持用于存储日期、时间和时间戳的数据类型。`DATE` 数据类型用于存储不带时间部分的日期。它能识别最常用的日期格式，例如 YYYY-MM-DD、DD-MON-YYYY 等。

Snowflake 支持以下数据类型来存储时间戳：

*   `TIMESTAMP_LTZ`。在内部，该值存储为 UTC 时间戳，但对该值的所有操作都是使用由 `TIMEZONE` 参数定义的当前会话时区执行的。
*   `TIMESTAMP_NTZ` 或 `DATETIME`。在存储时间戳时不考虑时区。有时这也被称为“墙上时钟”时间。
*   `TIMESTAMP_TZ`。存储时间戳及其时区偏移量。如果未提供时区，则使用当前会话 `TIMEZONE` 参数的值。

由于公历的限制，Snowflake 建议您避免在时间戳值中使用 1582 年之前的年份。

`TIME` 数据类型用于存储格式为 `HH:MI:SS` 的时间值。通过添加一个可选的精度参数也支持小数秒，例如 `TIME(9)` 表示纳秒，这也是默认值。对 `TIME` 值的所有操作都不考虑任何时区。

### 半结构化数据类型

以下 Snowflake 数据类型可用于存储半结构化数据：

*   `VARIANT`。可以包含任何数据类型，包括 `OBJECT` 和 `ARRAY`。`VARIANT` 值的最大长度为 16MB。
*   `ARRAY`。包含零个或多个元素，类似于编程语言中使用的数组。每个元素通过其在数组中的位置进行寻址。
*   `OBJECT`。包含键/值对，其中键存储为 `VARCHAR` 数据类型，值存储为 `VARIANT` 数据类型。

`VARIANT`、`ARRAY` 和 `OBJECT` 数据类型的组合使您能够以半结构化格式表示数据，例如 JSON、Avro、ORC、Parquet 和 XML。

第 8 章将更详细地讨论如何处理半结构化数据类型。

### 地理空间数据类型

Snowflake 提供了表示地球表面点、线和多边形的地理空间数据类型。可用的地理空间数据类型如下：

*   `GEOGRAPHY`。使用 WGS 84 标准，其中地球上的点用经度（从 -180 度到 +180 度）和纬度（从 -90 度到 +90 度）表示。目前不支持高度。
*   `GEOMETRY`。坐标表示为实数对，其单位由空间参考系统确定。

如果您想使用各种输入格式（例如经度和纬度、WKT、WKB、GeoJSON 及类似格式）在 Snowflake 中存储地理空间数据，Snowflake 建议您将这些数据转换为地理或几何数据类型。通过利用地理空间功能，这将比查询原始格式的数据提高查询性能。


## 用户定义函数

除了 `Snowflake` 提供的、你可以在 `SQL` 查询中使用的系统定义函数之外，你还可以编写自己的用户定义函数（`UDF`），并以与系统定义函数类似的方式使用它们。

系统定义函数与 `UDF` 的一个关键区别在于，`UDF` 是数据库对象，这意味着它们驻留在特定的数据库和模式中。当你调用一个 `UDF` 而没有使用完全限定名时，`Snowflake` 会在当前会话使用的数据库和模式中查找该 `UDF`。系统定义函数从不使用完全限定名，可以从任何数据库或模式调用。

### 支持的编程语言

`UDF` 可以用以下支持的编程语言之一编写：

*   `SQL`
*   `JavaScript`
*   `Java`
*   `Python`

许多因素会影响你选择哪种编程语言来编写 `UDF`，包括：

*   该语言的功能特性。
*   你是否已有特定语言的代码。例如，如果你已经有一个包含执行所需功能的方法的 `.JAR` 文件，你可能更倾向于选择 `Java` 作为编程语言。
*   该语言是否有可以帮助你完成所需处理的库。例如，如果你使用 `Python` 机器学习库，你可能更倾向于选择 `Python` 作为编程语言。
*   你是否正在从其他数据库系统迁移 `SQL` 存储过程。尽管语法可能不同，但你可能更倾向于选择 `SQL` 作为编程语言，以最大限度地减少需要重写的代码量。

### 返回类型

`UDF` 可以返回标量或表格结果。各自的特性如下：

*   `标量 UDF`。标量函数返回单个列或值。当你在查询中使用标量函数时，它会为每个输入行产生一个输出行。
*   `表格 UDF`。表格函数，也称为 `UDTF`（用户定义表函数），为每个输入行返回零个、一个或多个行。在表格 `UDF` 中，返回语句包含 `TABLE` 关键字。你还必须指定函数将返回的列的名称和数据类型。

### 重载

`UDF` 名称可以被重载，这意味着你可以拥有多个同名但参数不同的 `UDF`，参数的不同可以是数量上的，也可以是数据类型上的。当调用一个重载的 `UDF` 时，正确的函数是根据函数调用中提供的参数来确定的。

### 示例

让我们来看一些例子。与创建表和视图类似，函数必须在数据库和模式中创建。以下示例继续使用 `SALES` 数据库和 `SALESDATA` 模式。

一个 `UDF` 可以使用通用表达式或查询表达式。一个使用通用表达式的 `UDF` 例子是计算整数立方的函数。以下是使用 `SQL` 创建此函数的代码：

```
create function CUBED (x integer)
returns integer
as
$$
x * x * x
$$
;
```

从代码中可以看出，函数的名称是 `CUBED`。该函数接受 `x` 作为输入参数，数据类型为 `INTEGER`。返回的数据类型也是 `INTEGER`。在 `UDF` 的主体中，`$$` 符号之间，你有一个表达式，将输入参数自身相乘三次，从而计算该参数的立方。这里不需要 `RETURN` 表达式，因为函数知道主体中的表达式结果就是要返回的内容。

你可以在查询中使用它来执行该函数，如下所示：

```
select CUBED(3);
```

结果如预期是 27。

另一种 `UDF` 是返回 `SQL` 查询结果的函数，其中查询表达式最多返回一行。例如，你可以使用以下 `SQL` 代码创建一个 `UDF`，用于计算 `Snowflake` 示例数据库中给定市场细分中的客户数量：

```
create function CUSTOMERS_BY_MARKET_SEGMENT (segment varchar)
returns integer
as
$$
select count(c_custkey)
from SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.CUSTOMER
where c_mktsegment = segment
$$
;
```

从代码中可以看出，函数的名称是 `CUSTOMERS_BY_MARKET_SEGMENT`。该函数接受 `segment` 作为输入参数，数据类型为 `VARCHAR`。返回的数据类型是 `INTEGER`，因为返回的将是计数值（一个整数）。在 `UDF` 的主体中，`$$` 符号之间，有一个 `SQL` 查询，它精确地返回一行一列，这就是 `UDF` 将返回的值。`UDF` 中的查询可以引用函数的输入参数，如前面的例子所示，你将市场细分名称作为输入参数提供。请注意，`UDF` 的主体中没有分号。

你可以在查询中使用它来执行该函数，如下所示：

```
select CUSTOMERS_BY_MARKET_SEGMENT ('MACHINERY');
```

结果是一个代表该市场细分中客户数量的数字。你可以通过手动执行函数主体中使用的 `SQL` 查询来测试 `UDF` 是否返回了正确的结果。

## 引用数据库对象

`UDF` 中的查询表达式可以引用数据库对象，如表、视图和序列。如果表达式中的对象未限定名称，它将在包含该 `UDF` 的模式中进行解析。如果表达式引用了不同模式中的对象，则函数的所有者必须具有足够的权限才能访问该对象。与视图类似，调用 `UDF` 的用户不需要拥有访问 `UDF` 内查询表达式中引用对象的权限，只需要有执行该 `UDF` 的权限。

## 存储过程

存储过程允许您编写包含可执行 SQL 语句以及其他编程结构的程序式代码。使用存储过程的一些好处包括：

*   编写 SQL 查询不支持的流程逻辑，例如循环和条件语句。
*   包含错误处理逻辑。
*   创建并执行动态构建的 SQL 语句。
*   编写一系列多个 SQL 语句，作为单个代码单元执行。
*   调用函数或另一个存储过程以获取额外的流程逻辑。

您可以使用以下语言之一编写存储过程：

*   Snowflake Scripting
*   JavaScript
*   Java（使用 Snowpark）
*   Scala（使用 Snowpark）
*   Python（使用 Snowpark）

存储过程可以编写为以过程所有者角色权限执行，或者以调用该过程的角色权限执行。我们将此类存储过程称为**所有者权限存储过程**或**调用者权限存储过程**。每种类型存储过程的属性如下：

*   **调用者权限存储过程**。此类存储过程以调用该过程的角色的权限执行。这意味着过程调用者必须拥有足够的权限来执行存储过程中的所有语句。该过程还可以访问调用者的当前会话，并根据需要使用会话变量。
*   **所有者权限存储过程**。此类存储过程以拥有该过程的角色的权限执行。您可能编写具有所有者权限的过程的原因是，使所有者能够允许调用者执行需要额外权限的特定任务，而无需授予这些权限。在这种情况下，拥有存储过程的角色必须拥有足够的权限来执行存储过程中的所有语句。

通过在创建过程时指定 `EXECUTE AS CALLER` 关键字，可以将存储过程指定为调用者权限存储过程。或者，`EXECUTE AS OWNER` 关键字将存储过程指定为所有者权限存储过程。

以下是一个存储过程的示例，该过程创建 `CUSTOMER` 表的副本，并将记录插入名为 `LOG_TABLE` 的日志表（您必须先创建日志表）：

```sql
create table LOG_TABLE (log_ts timestamp, message varchar(255));
create or replace procedure COPY_CUSTOMER()
returns integer
language sql
execute as caller
as
begin
create or replace table CUSTOMER_COPY as
select * from CUSTOMER;
insert into LOG_TABLE (log_ts, message)
values (CURRENT_TIMESTAMP(), 'Customer copy completed');
end;
```

从代码中可以看出，存储过程的名称是 `COPY_CUSTOMER`。该存储过程不接受任何输入参数。即使存储过程不打算返回值，也必须定义返回数据类型。在此代码中，返回类型定义为 `INTEGER`。存储过程使用 SQL 作为语言编写，并且将以调用者权限执行。

存储过程的主体包含两条 SQL 语句。第一条语句创建一个名为 `CUSTOMER_COPY` 的新表，作为 `CUSTOMER` 表的副本。第二条语句向 `LOG_TABLE` 表插入一条记录。

您可以使用以下语句执行存储过程：

```sql
call COPY_CUSTOMER();
```

该语句返回 `NULL`，因为未指定返回值。要验证存储过程是否成功，您可以检查是否创建了 `CUSTOMER_COPY` 表以及其中是否包含记录。您还可以从 `LOG_TABLE` 表中选择数据，以查看是否插入了包含存储过程执行时间戳的记录。

## 比较 UDF 和存储过程

用户定义函数（UDF）和存储过程都可用于编写模块化代码。每种类型的对象用途不同，执行方式也不同，总结于表 3-2。

表 3-2

UDF 与存储过程的比较

| 比较属性 | UDF | 存储过程 |
| --- | --- | --- |
| 目的 | 计算并返回一个值。 | 执行 SQL 语句。 |
| 返回值 | 始终通过指定表达式显式返回一个值。 | 可能返回一个值（例如错误指示符），但不是必须的。 |
| 用途 | 用于可以使用通用表达式的查询中。 | 作为独立语句调用。 |
| 执行语句 | `select MY_FUNCTION();` | `call MY_PROCEDURE();` |

决定是创建 UDF 还是存储过程时，可以考虑以下一些因素。

何时创建 UDF：

*   当您从现有应用程序迁移函数时。
*   当您需要一个可以作为 SQL 语句的一部分调用的函数时。
*   当您需要为 SQL 语句的每个输入行提供单个输出值时。

何时创建存储过程：

*   当您从现有应用程序迁移存储过程时。
*   当您想要执行诸如 `SELECT`、`UPDATE`、`DELETE` 等 SQL 语句时。
*   当您想要执行 DDL 语句来创建或修改数据库对象时。
*   当您想要执行任何其他类型的语句时，例如创建用户、创建和授予角色等。

## 流

流是 Snowflake 支持变更数据捕获（CDC）的方式。可以在以下类型的表上创建流：

*   标准表
*   外部表
*   目录表
*   视图的基础表（如果我们有一个视图上的流）

当在表上创建流时，该时间点的表快照代表流的初始状态。随后在表中插入、更新或删除数据的每个 SQL 语句都会创建表的一个新版本。流指向给定时间点的每个表版本。

注意

流不包含任何表数据。在表上创建流时，会向表添加隐藏列，这些列存储变更跟踪元数据。


### 创建流

为了说明流的行为方式，让我们通过一个示例来演示。您将首先使用以下语句创建一张表并插入几条初始记录：

```sql
create table CUSTOMERS_FOR_CDC (
c_custkey NUMBER(38,0),
c_name VARCHAR(40),
c_address VARCHAR(255),
c_country VARCHAR(3)
);
insert into CUSTOMERS_FOR_CDC
values (1, 'First Customer', 'Street One', 'US');
insert into CUSTOMERS_FOR_CDC
values (2, 'Second Customer', 'Street Two', 'US');
```

接下来，使用 `CREATE STREAM` 语句在您刚刚创建的表上创建一个流：

```sql
create stream CUSTOMERS_FOR_CDC_STREAM
on table CUSTOMERS_FOR_CDC;
```

因为您刚刚创建了该流，所以流是空的。您可以通过以下查询来验证这一点：

```sql
select * from CUSTOMERS_FOR_CDC_STREAM;
```

此查询返回消息 `"Query produced no results"`。

现在您可以对表执行一个 DML 操作。您将使用以下语句向表中插入一条新记录：

```sql
insert into CUSTOMERS_FOR_CDC
values (3, 'Third Customer', 'Street Three', 'US');
```

因为您向表中插入了新数据，表发生了变化，从而产生了一个新版本。流将记录此更改，您可以再次使用以下语句查看流的内容：

```sql
select * from CUSTOMERS_FOR_CDC_STREAM;
```

现在，流返回的数据如图 3-4 所示。

![](img/536134_1_En_3_Fig4_HTML.png)

一个包含 1 行 7 列的表。列标题为：C CUST KEY, C NAME, C ADDRESS, C COUNTRY, METADATA dollar ACTION, METADATA dollar IS UPDATE, 和 METADATA $ ROW ID。一行数据为：3, third customer, street three, U S, INSERT, FALSE, 和 2 a 121172 e a 72 f 4 b 8 c 38。

图 3-4
插入一条记录后流的结果

在图 3-4 中，您可以看到流返回了其所基于的源表的所有列。此外，还有三个元数据列：

*   `METADATA$ACTION`。包含所执行的 DML 操作的名称。此列的值为 `INSERT` 或 `DELETE`。当在表上执行 `UPDATE` 操作时，流会将此更改记录为：先 `DELETE` 更新前版本的数据，再 `INSERT` 更新后版本的新数据。

*   `METADATA$ISUPDATE`。包含一个布尔值 `TRUE` 或 `FALSE` 的标志，用于指示该操作是否为 `UPDATE` 语句的一部分。

*   `METADATA$ROW_ID`。包含行的唯一 ID。

流仅记录表两个版本之间的差异。如果对一行执行了多次 DML 操作，例如一行被添加然后更新，流将仅记录前一版本与当前版本之间的差异，即该行的新版本。

让我们检查一下当您更新刚刚插入的记录时会发生什么。您将使用以下语句将国家从 `'US'` 更新为 `'FR'`：

```sql
update CUSTOMERS_FOR_CDC
set c_country = 'FR'
where c_custkey = 3;
```

您可以使用此语句再次检查流：

```sql
select * from CUSTOMERS_FOR_CDC_STREAM;
```

流返回的数据如图 3-5 所示。

![](img/536134_1_En_3_Fig5_HTML.png)

一个包含 1 行 7 列的表。列标题为：C CUST KEY, C NAME, C ADDRESS, C COUNTRY, METADATA dollar ACTION, METADATA dollar IS UPDATE, 和 METADATA $ ROW ID。一行数据为：3, third customer, street three, F R, INSERT, FALSE, 和 2 a 121172 e a 72 f 4 b 8 c 38。

图 3-5
更新前一条记录后流的结果

在图 3-5 中，您可以看到流仅显示了一行，就好像更新的记录是最初插入的一样，您可以从 `METADATA$ISUPDATE` 列为 `FALSE` 看出这一点。您先插入一行然后更新它的中间步骤未被包含在内。

我们再来看看当您更新在创建流之前就已存在于表中的记录之一时，流中会发生什么。您将使用此语句更新第一条记录，将国家从 `'US'` 更改为 `'IN'`：

```sql
update CUSTOMERS_FOR_CDC
set c_country = 'IN'
where c_custkey = 1;
```

使用该语句再次检查流：

```sql
select * from CUSTOMERS_FOR_CDC_STREAM;
```

现在流返回的数据如图 3-6 所示。

![](img/536134_1_En_3_Fig6_HTML.png)

一个包含 3 行 7 列的表。列标题为：C CUST KEY, C NAME, C ADDRESS, C COUNTRY, METADATA dollar ACTION, METADATA dollar IS UPDATE, 和 METADATA $ ROW ID。C CUST KEY 列的行值为 3, 1, 和 1。

图 3-6
更新第二条记录后流的结果

在图 3-6 中，您可以看到流现在包含了额外的两条记录，它们都与您更新的 `c_custkey` = 1 的记录相关。一条记录的 `METADATA$ACTION` 为 `DELETE` 且 `METADATA$UPDATE` 为 `TRUE`，另一条记录的 `METADATA$ACTION` 为 `INSERT` 且 `METADATA$UPDATE` 为 `TRUE`。这一对记录代表了 `UPDATE` 操作。

### 消费流

为了消费流在一段时间内积累的更改数据，需要执行一条从流中选择数据并写入目标表的语句。流的所有内容都在一个事务中使用，该事务将数据从流插入到目标表中。仅使用 `SELECT` 语句查询流并不会消费它。

例如，您可以使用以下语句（先创建目标表）将流中的记录插入到目标表 `CUSTOMERS_FINAL` 中：

```sql
create table CUSTOMERS_FINAL like CUSTOMERS_FOR_CDC;
insert into CUSTOMERS_FINAL
select c_custkey, c_name, c_address, c_country
from CUSTOMERS_FOR_CDC_STREAM
where METADATA$ACTION = 'INSERT';
```

流中的所有数据都在一个成功提交的事务中被消费。您可能需要多条语句来消费一个流；例如，您可以将流中的一部分数据写入一个目标表，将另一部分写入另一个目标表。在这种情况下，您必须用显式事务（以 `BEGIN` 开始，以 `COMMIT` 结束）来包裹 `INSERT` 语句。

当多个消费者想要使用来自同一源表的更改数据时，可以为每个消费者创建单独的流。由于流仅跟踪偏移量，而不跟踪底层表的实际数据，因此为一个对象创建额外的流不会干扰每个消费者消费更改记录的方式。

### 流的类型

Snowflake 中提供以下流类型：

*   `Standard`。可以在表、目录表或视图上创建。标准流跟踪源对象的所有更改，包括插入、更新和删除。

*   `Append-only`。可以在标准表、目录表或视图上创建。仅追加流仅跟踪插入操作；它不跟踪更新或删除。

*   `Insert-only`。可以在外部表上创建。仅插入流仅跟踪插入操作；它不跟踪删除操作，例如从外部表的云存储位置移除文件。


## 任务

任务是用户定义的对象，支持 SQL 语句的计划执行。任务可以在创建时定义的计划上执行。如果已定义任务依赖关系，任务也可以由父任务执行。Snowflake 不支持基于事件执行任务。

任务通常与流结合使用，以创建定期加载数据的 ETL 流程。流确保每次 ETL 流程执行时，只有更改的数据会被加载到目标表，而任务则确保加载按计划执行。

任务可以执行不同类型的 SQL 代码，例如：
*   执行单个 SQL 语句
*   调用存储过程
*   使用 Snowflake 脚本执行程序逻辑

任务执行时需要计算资源。这些资源可以是用户通过虚拟仓库管理的，也可以是 Snowflake 管理的（允许 Snowflake 管理计算资源）：
*   `用户管理`。用户通过在创建任务时指定现有的虚拟仓库来管理任务的计算资源。
*   `Snowflake 管理`。Snowflake 根据同一任务的历史运行情况确定每次任务运行的计算资源规模。用户在创建任务时指定一个建议的仓库大小作为初始大小，该大小将一直使用，直到积累足够的历史数据。任务中的 Snowflake 管理计算资源也称为无服务器模式。

Snowflake 在一个时间点始终只执行一个计划任务的实例。如果同一任务的下一次计划时间到来时任务仍在运行，则该次运行将被跳过。

Snowflake 建议不要安排任务在周日凌晨 1 点至 3 点之间运行，因为夏令时变更发生在这些小时内，可能会导致意外的任务执行。或者，如果你确实在这些时段安排了任务，你应该在每年时间变更的周日手动检查计划两次。

要创建任务，请使用 `CREATE TASK` 命令。以下是一个创建任务的示例，该任务将每五分钟执行一次存储过程：
```
create task PERIODIC_COPY_CUSTOMER
warehouse = COMPUTE_WH
schedule = '5 MINUTE'
as
call COPY_CUSTOMER()
;
```
从代码中可以看出，此任务名为 `PERIODIC_COPY_CUSTOMER`。该任务将使用仓库 `COMPUTE_WH` 运行（如果你使用的是 30 天免费的 Snowflake 试用账户，此仓库应该已经创建并可用），并且将按计划每五分钟运行一次。任务主体调用了你之前创建的 `COPY_CUSTOMER()` 存储过程。

注意：在创建任务之前，请确保你在任务主体中提供的语句能按预期执行。这将为你省去后续故障排除的麻烦。

任务创建后，什么也不会发生。每个任务在创建后立即被暂停。如果你想让任务按计划运行，你必须在执行前恢复它。但是，如果你只想检查它是否按预期运行，可以使用 `EXECUTE TASK` 命令手动执行一次：
```
execute task PERIODIC_COPY_CUSTOMER;
```
要恢复任务以允许其按计划运行，请使用 `ALTER TASK` 命令，如下所示：
```
alter task PERIODIC_COPY_CUSTOMER resume;
```
由于本练习使用 `ACCOUNTADMIN` 角色，你已拥有恢复任务所需的权限。使用任何其他角色，此命令很可能会失败，并显示错误消息，指出用户角色没有 `EXECUTE TASK` 权限。此权限默认未启用，除非明确授予，否则典型用户不具有此权限。

解决此问题的一种方法是将 `EXECUTE TASK` 权限授予用户设置为当前角色的角色。另一种方法（也是 Snowflake 推荐的）是创建一个自定义角色，并将 `EXECUTE TASK` 权限授予此角色。然后，可以将此自定义角色分配给将执行任务的用户。

在此示例中，由于你将计划设置为每五分钟一次，任务将在你恢复它后五分钟运行，此后每五分钟运行一次。要检查任务状态并验证其是否按预期执行，请使用 `INFORMATION_SCHEMA` 中的 `TASK_HISTORY()` 表函数，语句如下：
```
select *
from table(INFORMATION_SCHEMA.TASK_HISTORY())
order by scheduled_time desc;
```
此语句的结果可能类似于图 3-7。

![](img/536134_1_En_3_Fig7_HTML.png)

`TASK_HISTORY()` 函数的输出显示了有用的信息，例如任务下次运行的计划日期和时间，以及任务每次先前执行的记录，你可以在其中查看任务是否成功。如果任务未成功执行，将会有一条错误消息。

注意：完成任务测试后，别忘了将其设置为暂停或完全删除任务。如果不这样做，任务将继续每五分钟执行一次，白白消耗资源。

安排任务每 N 分钟运行一次可能不是编排执行最有用的方式。更常见的是，你会安排任务在给定日期的给定时间运行，例如每天晚上 8 点或每周六午夜等。如果你想要这类计划，可以在创建任务时在 `SCHEDULE` 参数中使用 CRON 表达式。

除了创建和安排单个任务外，Snowflake 还支持创建 DAG。DAG 是一个任务树，以层次结构包含一个根任务和一个或多个子任务。要安排 DAG，你只需安排根任务。你不需要安排任何子任务，因为它们会在其前驱完成后依次执行。一个 DAG 最多可包含 1,000 个任务（包括根任务）。一个任务最多可以有 100 个父任务和 100 个子任务。


## 序列

序列用于生成唯一数字，例如生成表中的主键值或生成诸如行号这样的唯一值。Snowflake 生成的序列其值会一致地增加（如果增量为负数则会减少），但不保证没有间隔。序列生成的值始终是唯一的，即使同一个序列在同时执行的不同 SQL 语句中使用也是如此。

要创建序列，请使用 `CREATE SEQUENCE` 语句，例如：

```
create sequence CUST_PK_SEQ;
```

默认起始值为 1，默认增量值也为 1。

你可以使用 `NEXTVAL` 关键字和以下命令检索序列的下一个值：

```
select CUST_PK_SEQ.NEXTVAL;
```

执行使用 `NEXTVAL` 关键字的语句后，序列将推进到下一个值，并且该值不会再次从序列中返回。

序列可在表中用作默认列值，以生成主键或唯一键。例如，你可以创建一个表，其中 `c_custkey` 列使用 `CUST_PK_SEQ.NEXTVAL` 作为默认值：

```
create table CUSTOMER_WITH_PK (
c_custkey NUMBER(38,0) DEFAULT CUST_PK_SEQ.NEXTVAL ,
c_name VARCHAR(40),
c_address VARCHAR(255),
c_country VARCHAR(3)
);
```

向 `CUSTOMER_WITH_PK` 表插入一些 `c_name`、`c_address` 和 `c_country` 列的值，允许 `c_custkey` 列从序列生成（你无需为此列提供值，因为它将使用默认值填充）：

```
insert into CUSTOMER_WITH_PK (c_name, c_address, c_country)
values ('First Customer', 'Street One', 'US');
insert into CUSTOMER_WITH_PK (c_name, c_address, c_country)
values ('Second Customer', 'Street Two', 'US');
```

插入值后，你可以使用以下查询检查表中的记录：

```
select * from CUSTOMER_WITH_PK;
```

此查询的结果如图 3-8 所示。

![](img/536134_1_En_3_Fig8_HTML.jpg)

一个包含 4 列和 2 行的表格。列标题为 C CUST KEY、C NAME、C ADDRESS 和 C COUNTRY。第一行内容为：1、first customer、street one 和 U S。第二行内容为：2、second customer、street two 和 U S。

图 3-8

从 `CUSTOMER_WITH_PK` 表中选择记录的结果

你可以看到 `c_custkey` 列的值是由序列自动填充的。

## 总结

本章描述了 Snowflake 的三层架构（数据库存储、查询处理和云服务）及其用途。回顾了存储在 Snowflake 中的主要对象类型，包括表、视图、用户定义函数、存储过程、流、任务和序列。还逐步讲解了你可以在 Snowflake 中使用的数据类型。

下一章将讨论 Snowflake 账户和安全功能。

