# L

## `libmemkind` vs. `libvmemcache`

## `libpmem`
C 代码示例：
- 复制数据
- CPU 指令
- 刷新
- 头文件
- 内存映射文件

## `libpmemblk`

## `libpmemkv`
- 库组件
- 软件栈

## `libpmemlog`

## `libpmemobj`
### 架构
- ACID 事务
- 原子与事务 API
- 内部分配器接口
- 内存分配
- 内存 OID
- ASLR 转换指针, `PMEMoid` 指针
- 性能问题
- 指针要求
- 模块
- OID `PMEMoids`
- 掉电原子性
- 重做日志
- 撤销日志存储
- 运行时（易失性）状态
- 线程本地存储，使用通道

### 库
- 分配内存
- 数据 API
- 原子操作优势
- 可选标志
- 保留/发布 事务调试与错误处理
- 定义内存池
- `pmemobj_create()`
- `pmempool` 工具 读取和显示字符串
- 内存池集
- `pmemobj_set_funcs()` 函数
- `pmempool` 工具特性
- TOIDs

## `libpmemobj-cpp` 绑定
- 定义
- 目标

## `librpmem` 架构
- 主-备复制架构组件
- 错误处理
- Hello World
- Hello World, 复制延迟
- `libpmemobj` 库
- 池集
- 拉取模型
- RDMA 架构
- `remote_open` 例程
- 远程持久内存
- `rpmemd` 程序
- 同步复制模型

## `libsafec`

## `libvmem`

## `libvmemcache`
- 应用程序特性
- 设计方面
- 基于区间的分配器
- 非连续分配函数
- 工作原理

## Linux 卷管理器 (LVM)

## `loadIndexTableFromPersistentMemory()` 函数

```c
loadIndexTableFromPersistentMemory()
```

## 低级持久性库 (LLPL)