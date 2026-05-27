# Snowflake 术语索引

## A

### 账户与安全

- **访问控制**：`ACCOUNTADMIN`角色，账户标识符，账户参数，网络策略，参数管理，安全对象（参见Snowflake安全对象），Snowflake管理员，用户认证。

- **账户标识符**：组织内账户名称格式，遗留格式，Snowflake账户，Snowflake试用账户，账户定位器。

- **激活邮件**

### 管理与监控

- **管理权限**

- **所有使用类型**下拉列表

- **`ALTER STAGE`命令**

- **`ALTER TABLE`命令**

### 数据处理与存储

- **Amazon S3**，**Amazon Web Services (AWS)**

- **ANALYST角色**

- **匿名块**

- **`APPROXIMATE_SIMILARITY()`函数**，**`APPROX_TOP_K()`函数**

- **ARRAY**，**`ARRAY_SIZE()`函数**

- **`AUTO_INGEST`参数**，**`AUTO_REFRESH`参数**

- **自动扩展模式**

- **Avro**

- **AWS PrivateLink服务**

## B

- **BINARY数据类型**

- **绑定**

- **BLOCK关键字**

- **BOOLEAN**

- **从结果读取的字节数**，**扫描的字节数**，**写入的字节数**，**写入结果的字节数**

## C

### 安全与权限

- **调用者权限存储过程**

- **容量账户**

- **CASE语句**

- **`CAST()`函数**

- **`c_custkey`列**

- **变更数据捕获 (CDC)**

- **客户端加密**

### 数据处理与复制

- **克隆表的微分区**

- **克隆**，**聚簇键**，**`CREATE`命令**，数据默认值，序列，外部阶段，外键约束，授予的权限，内部阶段，对象参数，管道，Snowflake流，表，任务，零克隆克隆（数据库）。

- **克隆历史对象**

- **云消息传递**

- **云提供商**

- **云服务**

- **聚簇表**，**聚簇键**

- **命令行界面 (CLI)客户端**

- **计算资源成本**

- **合取 (AND)**

- **消费流**

- **基于消费的定价模型**

### 数据加载与保护

- **持续数据加载**，Snowpipe客户端应用程序，REST端点，云消息传递，云存储服务，Snowflake平台，创建管道，创建存储集成，文件大小，Kafka机制，预定义计划，防止数据重复，删除暂存文件，Snowflake提供的计算资源，Snowpipe与批量数据加载。

- **持续数据保护**，**持续数据保护生命周期**

- **`COPY`命令**，**复制选项**

- **`COUNT()`函数**

- **`CREATE EXTERNAL TABLE`命令**，**`CREATE FILE FORMAT`命令**，**`CREATE OR REPLACE`语法**，**`CREATE ROLE`权限**，**`CREATE SEQUENCE`语句**，**`CREATE SESSION POLICY`命令**，**`CREATE STAGE`命令**，**`CREATE STREAM`语句**，**`CREATE TABLE`命令**，**`CREATE TABLE`语句**，**`CREATE USER`命令**，**`CREATE USER`或`ALTER USER`命令**，**`CREATE VIEW`语句**。

- **`CURRENT_SECONDARY_ROLES()`函数**

- **基于游标的`FOR`循环**，**游标**

### 对象与数据

- **`CUST_CLONED`命令**

- **`CUSTOMER`表**，**客户管理的密钥**，**`CUSTOMERS_FINAL`表**，**`CUSTOMER_WITH_PK`表**，**`CUST_PK_SEQ.NEXTVAL`**

## D

### 数据库与数据管理

- **数据库**

- **数据库复制**：`ACCOUNTADMIN`角色，账户，计费，复制数据，辅助账户的数据库列表，主数据库，复制限制，复制选项卡，场景，辅助账户，辅助数据库，设置。

- **数据缓存**

- **数据聚簇**：聚簇表，聚簇深度，聚簇键，`CUST`表，JSON字符串，元数据，微分区，重聚簇，`SYSTEM$CLUSTERING_DEPTH()`，`SYSTEM$CLUSTERING_INFORMATION()`。

- **数据加密**：客户端加密，客户管理的密钥，端到端加密 (E2EE)，密钥轮换，定期重新加密，场景，加载数据，卸载数据，三重秘密安全。

- **DATAENGINEER**

- **数据交换**，**数据交换管理员**

- **数据帧**

- **数据加载**：外部表，Web界面。

- **数据提供者**

- **数据保留期**：账户，数据库，`DATA_RETENTION_TIME_IN_DAYS`参数，级别，模式，Snowflake账户，Snowflake企业版，Snowflake标准版，表，时间旅行过期，用户，零天。

- **数据采样**

- **数据共享**：直接共享（参见直接共享）。

- **数据溢出**

- **数据存储**

- **数据传输成本**，**数据传输使用量**

- **数据类型**：转换，日期和时间数据，函数/运算符，地理空间数据类型，逻辑数据，数值数据类型，半结构化数据，字符串和二进制数据。

- **数据卸载**：`COPY`命令，分隔文件，`GET()`命令，过程，`SELECT`语句，单文件/多文件。

- **DATE数据类型**，**日期和时间戳**

- **DDL语句**

- **`DEFAULT_SECONDARY_ROLES`关键字**

- **`DEPT_KEY`列**

- **`DESCRIBE USER`命令**

- **有向无环图 (DAGs)**

- **目录表**

### 直接共享

- **直接共享**：`ACCOUNTADMIN`角色，使用者账户，创建，获取数据窗口，组织管理员，读者账户配置，创建，准备获取，Snowsight私有共享选项，选择数据窗口，共享数据窗口。

- **自主访问控制 (DAC)**

- **析取 (OR)**

- **`DISTINCT`关键字**

- **DML命令**，**DML操作**

- **`DROP CLUSTERING KEY`关键字**，**`DROP SEARCH OPTIMIZATION`关键字**

## E

- **经济扩展策略**

- **加密**

- **端到端加密 (E2EE)**

- **估算函数**：计算数量，不同值，估算相似度，两个表，频繁值部分，前十个容器，百分位值。

- **执行计划**：`EXPLAIN`命令，`EXPLAIN`关键字。

- **可扩展标记语言 (XML)**

- **外部扫描字节数**

- **外部表**

## F

- **故障保护**：账户管理员，持续数据保护生命周期，成本，数据保护历史数据。

- **FARMERSMARKET**

- **文件压缩**，**文件编码**，**文件格式**，**文件准备**，数据加载，云存储提供商，加密，文件压缩，文件格式，文件大小最佳实践，文件夹结构，示例CSV文件。

- **`Snowflake FILES`参数**，**文件URL**

- **FIRSTUSER**

- **`FLATTEN()`函数**

- **浮点数**

- **文件夹结构**

- **`FOR`循环**

- **频繁值**

- **`fruitbasket.csv`文件**，**`FRUIT_FORMAT`**，**`fruitoutput.csv`文件**

## G

- **GEOGRAPHY**，**GEOMETRY**

- **地理空间数据类型**

- **`GET()`命令**，**`GET()`函数**

- **全局注销**

- **Google Cloud Platform (GCP)**，**Google Cloud Storage**

- **`GRANT`和`REVOKE`命令**

## H

- **高churn表**

## I

- **身份提供商超时**

- **`INFER_SCHEMA()`函数**

- **`INFORMATION_SCHEMA`**

- **初始克隆**

- **初始化**

- **INTEGER数据类型**，**整数数据类型**

## J

- **JavaScript对象表示法 (JSON)**，**JSON文件**，**JSON NULL/ VARIANT NULL**

## K

- **密钥轮换**

## L

- **遗留格式**

## M

- **加载数据**，云存储，`COPY` 命令，复制选项，创建外部阶段，目录表，文件列表，防止数据重复，删除暂存文件，支持的提供者，验证，`COPY` 命令。

- **加载历史**：`COPY` 命令，`INFORMATION_SCHEMA` 存储。

- **加载数据**，本地文件系统，**将文件加载到内部阶段**，内部阶段类型。

- **加载元数据**

- **LOAD_UNCERTAIN_FILES** 关键字

- **本地磁盘缓存**，**本地磁盘 IO**，**本地文件系统**

- **逻辑数据类型**，**逻辑路径**

- **托管访问模式**

- **MANAGE GRANTS** 权限

- **MARKETDATA**

- **大规模并行处理 (MPP)**

- **物化视图**：聚簇键，与常规视图的比较，与表和缓存结果的比较，`CREATE` 限制，结果后处理，`SHOW MATERIALIZED VIEWS` 命令，权限，查询优化器，查询性能，查询结果，降低成本，`SELECT` 语句，Snowflake，后台服务。

- **METADATA$ACTION**，**METADATA$ISUPDATE**，**METADATA$ROW_ID**，**METADATA$UPDATE**

- **微分区**：优势，列式，连续单元，`CUST` 表和过滤，`DATE` 和 `CUST_NAME` 列，元数据，自然排序，物理存储单元，查询性能，`CUST` 表小规模概念表示。

- **Microsoft Azure (Azure)**

- **MinHash 函数**

- **监控数据存储**

- **最昂贵节点**

- **多集群仓库**：操作，自动扩展模式，具有三个集群的大型仓库，集群信用使用指南，最大化模式，具有三个集群的中型仓库，模式，自动扩展，最大化，属性，推荐，扩展策略，经济，标准。

- **多因素认证 (MFA)**：设备类型，Duo Mobile 应用程序，Duo Security，登录屏幕，登录安全，自我注册，Snowflake 账户，开始 Duo 设置，技术问题，用户 `FIRSTUSER`。

## N

- **网络通信**，**网络策略**

- **NEXTVAL** 关键字

- **NULL 值**

- **NUMBER** 数据类型

- **字符串中的数字**

## O

- **OBJECT**

- **优化的行列式 (ORC)**

- **ORDERS 表**

- **ORGADMIN**

- **组织管理员**

- **所有者权限**存储过程

## P

- **参数管理**：`ACCOUNTADMIN` 角色，`ALTER SESSION` 命令，默认值，级别，对象参数值，`SHOW PARAMETERS` 命令，`TIMEZONE` 参数，`PARAMETERS` 关键字。

- **Parquet**，**Parquet 数据**，**Parquet 文件**

- **PARSE_JSON()** 函数

- **PART 表**

- **分区**

- **Partner Connect**

- **PATTERN** 参数

- **从缓存扫描的百分比**

- **PERCENTILE_CONT()** 函数

- **百分位值**

- **定期重新加密**

- **永久表**

- **个人健康信息 (PHI)** 数据

- **管道**

- **查询结果后处理**

- **预签名 URL**

- **主数据库**，**主角色**

- **权限**

- **配置文件概览**

- **剪枝**

- **PUBLIC 角色**

- **下推**

- **PUT** 命令

## Q

- **查询详细信息选项卡**

- **查询执行参数**

- **查询历史页面**

- **查询历史数据**

- **查询半结构化数据**：`FARMERSMARKET`，第一级元素，第一级元素，第一级元素，转换为字符串数据类型，`FLATTEN()` 函数，`FRUIT_INFO` 表，`GET()` 函数，JSON 示例数据，`MARKETINFO` 元素，NULL 值，选择第一级元素，`SELECT` 语句，阶段。

- **查询优化器**

- **查询处理层**

- **“查询未产生结果”**

- **查询配置文件**：图形表示，查询配置文件选项卡，查询配置文件工具，数据缓存，数据溢出，DML 组，统计信息，执行计划，昂贵节点窗格，图形表示，输入输出操作，解释查询配置文件，微分区剪枝，网络组，处理任务，配置文件概览窗格，剪枝组，查询详细信息窗格，查询执行详细信息，Snowflake 管理员，溢出组，统计信息窗格，用户界面。

## R

- **读者账户**

- **重聚簇**

- **REFRESH** 关键字

- **常规模式**

- **远程磁盘**，**远程磁盘 IO**

- **复制限制**

- **REPORTING** 数据库

- **资源消耗**

- **资源监视器**：账户管理员，操作，条件，信用配额，信用使用，Snowflake，自定义资源监视器，计划窗口，Snowflake 中的一流对象，监视器类型，新资源监视器窗口，规则，计划，Snowsight SQL 命令，挂起/立即挂起操作。

- **结果缓存**

- **RESULT_SCAN()** 函数

- **恢复重聚簇**

- **基于角色的访问控制 (RBAC)**

- **角色**

## S

- **SALES** 数据库

- **SAMPLE()** 函数，**SAMPLE** 关键字

- **标量 UDF**

- **扫描进度**

- **作用域 URL**

- **搜索优化**：访问节点，`SEARCH_OPTIMIZATION_BYTES` 列，`SEARCH_OPTIMIZATION_PROGRESS` 列，搜索优化服务，`ALTER TABLE` 命令，选择查询，选择表，成本，数据类型，外部表，权限，查询性能，搜索访问路径，`SEARCH_OPTIMIZATION_PROGRESS` 列，`SHOW TABLES` 命令，存储和计算成本，使用表。

- **辅助数据库**，**辅助角色**

- **SECONDUSER**

- **安全对象**

- **安全认证功能**：Snowflake 管理员。

- **安全数据共享**：数据库对象，数据提供者，读者账户，设置，共享，Snowflake 功能，Snowflake 共享对象。

- **安全 UDF**：最佳实践，创建，定义，安全函数，内部优化，SQL，Snowflake 查询优化器。

- **安全视图**：最佳实践，创建，数据隐私过滤器，隐藏敏感信息，下推查询，查询表达式。

- **SECURITYADMIN**

- **半结构化数据**：检测列定义，格式，加载。

- **半结构化数据类型**，**半结构化文件格式**

- **序列**

- **会话策略**

- **SHOW 命令**：`SHOW PARAMETERS` 命令，`SHOW TABLES` 命令，`SHOW USERS` 命令，`SHOW VIEWS` 命令。

- **使用 AzureAD 登录**

- **相似系数**

### Snowflake 平台与组件

- **Snowflake** 云服务，云平台，云区域，连接器和驱动程序，功能，版本，SnowSQL，流类型，仅追加，仅插入，标准。

- **Snowflake 账户**：数据库，虚拟仓库。

- **Snowflake 应用程序图标**

- **Snowflake 架构层**

- **Snowflake 企业关键版**

- **Snowflake 认证**

- **Snowflake 社区**

- **Snowflake 文档**

- **Snowflake 版本**：企业关键版，容量账户，信用和数据存储，企业版，按需账户，标准版，VPS。

- **Snowflake 市场**：BI，免费列表，全球天气和气候数据，数据消费者，获取/请求列表，提供者，准备查询列表，数据列表类型。

- **Snowflake 对象**：元数据，检索查询，模式，序列，SQL 数据类型，存储过程，流，表，永久表，行和列，临时表，瞬态表，任务，UDF，视图。

- **Snowflake 执行**

- **SNOWFLAKE_SAMPLE_DATA**

- **Snowflake 的架构层**：云服务，数据库，存储，MPP，查询处理。

- **Snowflake 脚本**：为变量赋值，块，分支，游标，声明变量，异常处理器，全局变量，影响的行数，查询 ID，最后查询。

- **Snowflake 安全对象**：自定义角色，授予和撤销权限，对象和容器的层次结构，`OWNERSHIP` 权限，主角色和辅助角色，设置角色层次结构和权限继承，角色，模式，系统定义的角色，用户管理员。

- **Snowflake 共享对象**

- **Snowflake 的存储保护**

- **Snowflake 阶段**

- **Snowflake 的零克隆克隆功能**

- `Snowflake 超时`

- `Snowflake 用户`

- `Snowflake 虚拟仓库大小`

- `Snowflake Web 界面`：活动，管理员仪表板，数据，数据库，帮助与支持区域，Partner Connect，`Snowflake` 市场，`Snowflake` 操作，用户菜单，工作表。

- `Snowpark`：创建 UDF，数据帧，开发者框架，`Snowflake` 编程语言，UDF，用例。

- `SnowPro 核心认证`：考试格式，考试科目领域，免费试用注册流程，试用账户，试用期满，知识领域，`Pearson VUE` 测试，注册流程，安排考试。

- `Snowflake 认证门户`：账户创建，开始申请，条款和条件，自学材料，科目领域，权重范围。

- `Snowsight`：管理员和仓库选项，市场选项，私有共享选项，选择数据窗口，共享数据窗口，用户界面，`Snowsight` 用户界面。

- `SnowSQL CLI` 客户端：配置，安装，平台，`SnowSQL \`PUT\` 命令`。

- 软件即服务 (SaaS)

- 空间参考系统 (SRS)

- 溢出

- `SQL CREATE TABLE 语句`

- `SQL NULL`

- `SQL 语句`

- 标准注销

- 标准保留期

- 标准扩展策略

- 标准 `SQL` 视图

- 存储集成

- 存储过程：优势，`EXECUTE AS CALLER` 关键字，`EXECUTE AS OWNER` 关键字，`LOG_TABLE` 权限，属性，返回数据类型，`SQL` 语句，语句返回 `NULL`，编写语言。

- 流：CDC，消费，创建，初始状态，表。

- 字符串和二进制数据类型

- `STRIP_OUTER_ARRAY` 关键字

- 挂起重聚簇

- 同步

- `SYSADMIN`

- `SYSTEM$ESTIMATE_SEARCH_OPTIMIZATION_COSTS()` 函数

## T

- `TABLE()` 函数

- `TABLE_STORAGE_METRICS` 视图

- 表式 UDF

- 任务：`ACCOUNTADMIN` 角色，`CREATE TASK` 命令，DAGs，ETL 过程，`EXECUTE TASK` 命令，`EXECUTE TASK` 权限，执行，`PERIODIC_COPY_CUSTOMER`，`SCHEDULE` 参数，计划时间，`SQL` 代码，`TASK_HISTORY()` 表函数，用户定义对象，虚拟仓库。

- 临时表

- `TIME` 数据类型

- `TIMESTAMP_LTZ`，`TIMESTAMP_NTZ` 或 `DATETIME`，`TIMESTAMP_TZ`

- 时间旅行：活动，克隆历史对象，复制查询 ID 选项，`Snowsight`，成本，数据保留期，删除对象，`NATION` 表，查询历史数据，恢复对象，`Snowflake` 标准版支持时间值，`TIMEZONE` 参数，`TO_DATE()` 函数。

- 瞬态表

- 三重秘密安全

- 数据列表类型：免费列表，市场列表，个性化列表。

- 内部阶段类型：如何引用，命名阶段，表阶段，用户阶段。

- 循环类型

## U

- UDF 与存储过程

- 非结构化数据：文件 URL 信息，内部阶段，加载到外部/内部阶段，预签名 URL，作用域 URL，`Snowflake`。

- `USERADMIN`

- 用户管理员

- 用户认证：联合身份提供商，独立认证，MFA，`Microsoft AzureAD`，提供商选项，SAML 2.0 兼容供应商，场景，会话策略，`Snowflake Web 界面`，供应商。

- 用户定义函数 (UDF)：参数，`CUBED()` 函数，`CUSTOMERS_BY_MARKET_SEGMENT()` 函数，数据库对象，影响因素，编程语言，市场细分，查询表达式，`RETURN` 表达式，`SALES` 数据库，`SALESDATA` 模式，标量/表式结果，`SQL` 查询，支持的编程语言，另请参阅安全 UDF。

- 用户定义表函数 (UDTF)

- 用户管理的仓库

- `USE ROLE` 命令

- `USE SECONDARY ROLES` 命令

- `‘US’ to ‘FR’ 语句`

## V

- `VALIDATION_MODE` 参数

- `VALUE` 关键字

- `VARCHAR` 数据类型，`VARCHAR` 关键字

- `VARIANT`，`VARIANT 列`，`VARIANT` 数据类型

- 虚拟私有云 (VPC)，虚拟私有 `Snowflake` (VPS)

- 虚拟仓库：活动图表，自动恢复选项，自动挂起选项，计费，云服务，用户管理的仓库，创建，默认仓库，因素，负载详细信息，间隔期间，负载监控图表，过度信用使用，峰值查询性能，缓慢查询性能，多集群（参见多集群仓库），新仓库窗口，查询，推荐仓库大小，调整大小，资源监视器（参见资源监视器），恢复，角色和仓库下拉列表，横向扩展，纵向扩展，大小，`Snowflake` 客户端，挂起工作负载。

## W

- `Web 界面`：数据库图标，加载数据向导，加载表选项，`Snowflake` 账户，`Snowflake` 表，`Snowsight` 用户界面。

- `WEIGHT_LB` 变量

## X, Y, Z

- `XML 文档`