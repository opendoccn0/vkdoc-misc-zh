# M

## 内存管理

### `memkind` API 与库

- `memkind` API 函数
  - 创建固定大小堆
  - 创建 kind
  - kind 检测
  - 内存 kind 检测 API
  - 创建可变大小堆
- `memkind` 库
- `memkind_config` 结构体
- `memkind_create_pmem()` 函数
- `memkind_create_pmem_with_config()` 函数
- `memkind_destroy_kind()` 函数
- `memkind_detect_kind()` 函数
- `memkind_free()` 函数
- `memkind_realloc()` 函数
- 内存容量特性
- 内存种类泄漏对象泄漏
- 内存管理单元 (MMU)

## 存储引擎

### MariaDB 存储引擎架构

- 创建
- 数据库表
- 数据库表，关闭
- 数据库表，打开
- 数据结构
- DELETE 操作
- 处理提交与回滚
- INSERT 操作
- 新的处理器实例
- SELECT 操作
- UPDATE 操作
- 存储层

## 并发与同步

- 机器检查异常 (MCE)
- 元编程
  - 分配定义
  - 持久指针
  - 快照
  - 事务
- `mtx` 对象
- 多设备驱动程序 (mdadm)
- 互斥锁
  - `libpmemobj` 库
  - `main()` 函数
  - `std::mutex`
  - 同步原语

## 编程与标志

- `main()` 函数
- `MAP_SYNC` 标志