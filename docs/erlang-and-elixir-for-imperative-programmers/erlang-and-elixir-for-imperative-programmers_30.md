# -> %Documentrecord{docid: 123, name: "name"}
d.docid # -> 123
%{d | name: "Joe"} # 更新
##### -> %Documentrecord{docid: 123, name: "Joe"}
d # d 未改变 -> %Documentrecord{docid: 123, name: "name"}
is_map(d) # -> true (结构体是带有固定字段集合的映射)
```

### 管道

#### Elixir - 管道

```
"hello world" |> String .upcase |> String .split # -> ["HELLO", "WORLD"]
```

### Erlang Shell

- `erl` - 启动 Shell
- `c(Module).` - 编译模块
- `b().` - 显示所有变量
- `f().` - 移除所有变量绑定
- `i().` - 列出进程
- `memory().` - 打印内存信息
- `q().` - 退出 Shell
- `regs().` - 列出已注册的进程
- `rr(Module).` - 从模块加载记录定义
- `pwd().` - 返回当前工作目录
- `cd(Dir).` - 更改工作目录

### Elixir Shell

- `iex` - 启动 Shell
- `c "filename.ex"` - 编译文件
- `i var` - 打印 `var` 的类型信息
- `v n` - 打印步骤 `n` 的会话历史记录
- `pwd` - 返回当前工作目录

{pagebreak}




# 索引

## A

- 抽象语法树（AST）
- 角色模型
- API 服务器
- Erlang 代码过滤与排序
- Elixir 中的 `gen_udp`
- GET 和 POST HTTP 请求
- HTTP 服务器模块
- `inets`
- OTP
- 参见开放电信平台（OTP）
- 概述
- 使用 `start(4242)` 的 `RawUdpServer` 服务器
- 使用 `Rebar3` 的 `simplewebserver` 模块
- UDP 服务器
- Web 与 REST 框架

## B

- 原子
- `BeefStew` 模块
- 行为模块
- Bogdan 的 Erlang 抽象机（BEAM）
- 布尔表达式
- 内置函数（BIF）

## C

- Calendar 模块
- C 宏
- 代码结构概念
- 并发
- 并发系统
- 约束参数多态
- 持续交付
- 持续集成（CI）
    - 配置与 shell 环境
    - Erlang 和 Elixir 开发工具
- 自定义模板

## D

- DAR
    - 参见数字资产库（DAR）
- `Daractors`
- `Darapi`
- `Dar_dblib`
- `Dar_gfslib`
- `Dar_imagelib`
- `DarMetaData`
- `DARModelInternalMessage`
- `DARRouter`
- `Dar_wflib`
- `DARWorkflow`
- `DARWorkflowOperations`
- 数据库
    - `GenStateMachine`
    - 图像处理模型
    - MongoDB
    - GridFS
    - 编排
    - PDF 创建
    - PostgreSQL
    - 工作流
- 调试器
- 装饰器
- `Defmacrop`
- 部署与分发
    - 安全性
- `Dialyzer`
- 数字资产库（DAR）
    - 商业项目
    - 组件
    - 特性
    - 保险
    - 实时媒体
    - 移动应用
    - 在线商店
    - 注册与归档
    - 需求
    - 安全性
    - 律师
    - 用例
- Distillery
- Docker 容器
- `Dockerfile`
- 领域特定语言（DSL）

## E

- Ecto
- Elixir
    - 原子
    - 二进制
    - 注释
    - 条件语句
    - 文件
    - 自定义任务
    - `Rebar 3` 与 `mix`
    - 函数守卫
    - 列表
    - 映射
    - 数字运算符
    - 模式匹配
    - 管道
    - 项目
    - `mix` 命令
    - 记录
    - Shell
    - 字符串
    - 结构体
    - 工具
    - 变量
- 基于 Elixir 的模块
- 企业服务总线（ESB）
- Erland
- Erlang
    - 原子
    - 二进制
    - 注释
    - 条件语句
    - 函数
    - 守卫
    - 列表
    - 映射
    - 数字运算符
    - 模式匹配
    - 项目
    - 记录
    - Shell
    - 源代码
    - 字符串操作
    - 变量
    - 虚拟机
- Erlang/Elixir/OTP 生态系统
- `erlangexamples`
- Erlang/OTP 与 Elixir 安装
- Erlang 运行时公共测试与 EUnit
- ExUnit
- Erlang 运行时系统（ERTS）
- `Erlmongo`
- `Erlydtl`
- 导出函数，Erlang
- 外部 DSL

## F

- 容错
- 特性/框架/概念矩阵
- 基于流编程（FBP）
- 函数式编程概念
    - 闭包
    - 续延传递
    - 菜谱
    - 声明式风格
    - 特性
    - 高阶函数
    - 不可变性
        - 汇编代码
        - 不良编程
        - 双向数据结构
        - 缓存与共享
        - 代码质量与调试
        - 并发
        - 数据一致性与状态
        - 函数式正确性
        - 哈希键
        - 内存位置
        - 对象实例
        - 面向对象语言
        - 阻力
        - 变通方法
    - 组成部分
    - 惰性求值
    - 列表与元组
    - 映射
    - 对象
    - 模式匹配
    - 递归
    - 引用透明性
- 函数 `read_-binary_test`

## G

- 垃圾回收程序
- 通用代码
- `gen_server`
- `gen_statem`
- `GenStateMachine`
- `gen_udp`
- GitHub 仓库
- GridFS

## H

- Hello World 应用
- 异构系统
- Elixir 的历史
- Erlang 的历史
- 同像性语言
- 热代码替换
- 混合编程语言

## I

- 图像处理模型
- 图像处理状态机
- 命令式编程
    - 菜谱
    - 描述
    - 组成部分
    - 宏汇编语言
    - 内存对象
    - 内部 DSL

## J, K

- JavaScript 对象表示法（JSON）
- Jiffy

## L

- `Lager`
- Linq 表达式
- Linux 容器

## M

- 宏汇编器
- 消息服务
- 元编程
- 微服务
- 混入
- 模拟
- 建模
- 模块
- MongoDB 服务器

## N

- 原生实现函数（NIF）
- 数字函数

## O

- 面向对象编程（OOP）
- Observer
- ODBC 接口
- OO 语言
- 开放电信平台（OTP）
    - 应用
    - 行为
    - Elixir 与 Phoenix
    - Erlang 与 Cowboy
    - Erlang 与 Elixir
    - 通用事件处理器
    - 通用 FSM
    - 通用服务器
    - 通用状态机
    - GenStage
    - 监管者

## P, Q

- 持久化查找表（PLT）
- Phoenix
- Phoenix 路由器
- 多态
- 进程标识符（PID）
- 生产环境
    - 蓝/绿概念
    - 持续交付
    - 监控
    - 发布管理
    - 服务器
- 项目建议

## R

- 读取-求值-输出循环（REPL）
- `Rebar3`
- `RecipeMix` 模块
- 资源
- 返回值
- Riak
- RPC 模块

## S

- `sayhello.erl`
- 秘密 Cookie
- 关注点分离
- 服务特性
- 面向服务架构（SOA）
- `simplewebserver` 模块
- 意大利面条式代码
- 规格说明
- `StewProtocol` 模块
- 严格语法
- 被测系统（SUT）

## T

- 尾调用优化
- `Timex` 模块
- 蹦床函数
- 事务系统
- 转换组件
- 元组
- 类型创建概念

## U, V

- Ubuntu 安装
- UDP 服务器
- 无约束参数多态
- UUID 库

## W, X, Y, Z

- 工作流参与者
- 工作流状态机
- 脚注 1

[`http://oro.open.ac.uk/35805/8/UML%20in%20practice%208.pdf`](http://oro.open.ac.uk/35805/8/UML%20in%20practice%208.pdf)
