# 13. 使用真实世界应用程序实现持久化

本章将第 4 章（及其他章节）的理论付诸实践。我们通过构建一个持久内存感知的数据库存储引擎来展示应用程序如何利用持久内存。我们使用`MariaDB`（[`https://mariadb.org/`](https://mariadb.org/)），一个流行的开源数据库，因为它提供了可插拔的存储引擎模型。完成的存储引擎不适用于生产环境，也未实现生产级存储引擎应有的所有功能。我们仅实现基本功能，以演示如何使用一个知名的数据库开始持久内存编程。其目的是为您提供一种更具实践性的持久内存编程方法，以便您能够在自己的应用程序中启用持久性内存特性和功能。我们的存储引擎作为一项可选练习留给您去完成。这样做将为`MariaDB`、`MySQL`、`Percona Server`及其他衍生版本创建一个新的持久内存存储引擎。您也可以选择修改现有的`MySQL`数据库存储引擎以添加持久内存功能，或者可能选择一个完全不同的数据库。

我们假设您熟悉前述章节中关于持久内存编程模型和持久内存开发工具包（`PMDK`）的基础知识。在本章中，我们使用`C++`和来自第 8 章的`libpmemobj-cpp`来实现我们的存储引擎。如果您不是`C++`开发者，您仍然会发现这些信息很有帮助，因为其基础原理适用于其他语言和应用程序。

持久内存感知数据库存储引擎的完整源代码可以在`GitHub`上找到：[`https://github.com/pmem/pmdk-examples/tree/master/pmem-mariadb`](https://github.com/pmem/pmdk-examples/tree/master/pmem-mariadb)。

## 数据库示例

大量现有应用程序可以通过多种方式进行分类。就本章而言，我们从通用组件的角度来探讨应用程序，包括接口、业务层和存储。接口与用户交互，业务层是应用程序逻辑实现的层，而存储则是数据保存和处理的组件。

如今有如此多的应用程序可供选择，要挑选一个能够满足所有或大部分要求并写入本书是非常困难的。我们选择使用数据库作为示例，因为统一的数据访问方式是许多应用程序的共同点。



## 不同的持久内存启用方式

持久内存的主要优势包括：

- 提供比闪存固态硬盘更低的访问延迟。
- 吞吐量高于 NAND 存储设备。
- 数据的实时访问可实现对大型数据集的超快读取。
- 断电后数据仍保留在内存中。

持久内存可通过多种方式为众多应用降低延迟：

- **内存数据库：** 内存数据库可利用持久内存更大的容量，并显著减少重启时间。一旦数据库将索引、表及其他文件映射到内存，数据即可立即访问。这避免了传统方式下从磁盘读取数据并分页载入内存后才能访问或处理的漫长启动过程。
- **欺诈检测：** 金融机构和保险公司可对数百万条记录进行实时数据分析，以检测欺诈交易。
- **网络威胁分析：** 企业能够快速检测并防御日益增多的网络威胁。
- **Web 规模化个性化：** 企业可通过返回相关内容与广告来定制在线用户体验，从而提高用户点击率并创造更多电子商务收入机会。
- **金融交易：** 金融交易应用可以快速处理和执行金融交易，从而获得竞争优势并创造更高的收入机会。
- **物联网：** 更快地摄取并实时处理海量数据集，可缩短数据价值实现的时间。
- **内容分发网络：** 内容分发网络是一个高度分布式的边缘服务器网络，战略性地部署在全球各地，旨在向用户快速交付数字内容。凭借内存容量，每个内容分发网络节点可缓存更多数据并减少服务器总数，同时网络能可靠地向用户提供低延迟数据。如果内容分发网络缓存得以持久化，节点可以用热缓存重启，仅同步其在集群离线期间错过的数据。

## 开发支持持久内存的 MariaDB 存储引擎

此处开发的存储引擎并非生产级质量，也未实现大多数数据库管理员期望的所有功能。为演示前述概念，我们保持示例简单，实现了表的 `create()`、`open()` 和 `close()` 操作，以及 `INSERT`、`UPDATE`、`DELETE` 和 `SELECT` SQL 操作。由于没有索引的存储引擎功能相当有限，我们引入了一个使用易失性内存的简单索引系统，以提供对持久内存中数据的更快访问。

尽管 MariaDB 有许多存储引擎可供我们添加持久内存支持，但本章我们将从头构建一个新的存储引擎。要了解更多关于 MariaDB 存储引擎 API 及其工作原理，建议阅读 MariaDB 的“存储引擎开发”文档（`https://mariadb.com/kb/en/library/storage-engines-storage-engine-development/`）。由于 MariaDB 基于 MySQL，您也可以参考 MySQL 的“编写自定义存储引擎”文档（`https://dev.mysql.com/doc/internals/en/custom-engine.html`），从中找到从头创建引擎所需的所有信息。

### 理解存储层

MariaDB 为存储引擎提供了可插拔架构，使得开发和部署新存储引擎更加容易。可插拔存储引擎架构还允许在不重新编译服务器的情况下，创建新存储引擎并将其添加到正在运行的 MariaDB 服务器中。存储引擎为 MariaDB 提供数据存储和索引管理。MariaDB 服务器通过定义良好的 API 与存储引擎通信。

在我们的代码中，我们使用来自持久内存开发工具包（PMDK）的 `libpmemobj` 库，为 MariaDB 实现了一个可插拔的持久内存启用存储引擎原型。

![../images/477774_1_En_13_Chapter/477774_1_En_13_Fig1_HTML.jpg](img/Image00043.jpg)

*图 13-1 — MariaDB 持久内存存储引擎架构图*

图 13-1 展示了存储引擎如何与 `libpmemobj` 通信以管理存储在持久内存中的数据。该库用于将持久内存池转换为灵活的对象存储。

### 创建存储引擎类

此处描述的存储引擎实现是单线程的，以支持单会话、单用户和单表请求。多线程实现会偏离本章重点。第 14 章会更详细地讨论并发性。MariaDB 服务器通过定义良好的处理程序接口与存储引擎通信，该接口包含一个 `handlerton`，它是一个连接到表处理程序的单例 `handler`。`handlerton` 定义了存储引擎，并包含指向适用于持久内存存储引擎方法的指针。

存储引擎需要支持的第一个方法是启用对新处理程序实例的调用，如清单 13-1 所示。

```
117  static handler *pmdk_create_handler(handlerton *hton,
118                                       TABLE_SHARE *table,
119                                       MEM_ROOT *mem_root);

121  handlerton *pmdk_hton;
清单 13-1
ha_pmdk.cc — 创建新的处理程序实例
```

当创建一个 `handler` 实例时，MariaDB 服务器会向该 `handler` 发送命令以执行数据存储和检索任务，例如打开表、操作行、管理索引和事务。当 `handler` 被实例化时，第一个必需的操作是打开一个表。由于该存储引擎是单用户和单线程实现，因此只会创建一个 `handler` 实例。

还实现了各种 `handler` 方法；它们适用于整个存储引擎，而不是像 `create()` 和 `open()` 这样针对每个表进行操作的方法。此类方法的一些示例包括处理提交和回滚的事务方法，如清单 13-2 所示。

```
209  static int pmdk_init_func(void *p)
210  {
...
213    pmdk_hton= (handlerton *)p;
214    pmdk_hton->state=   SHOW_OPTION_YES;
215    pmdk_hton->create=  pmdk_create_handler;
216    pmdk_hton->flags=   HTON_CAN_RECREATE;
217    pmdk_hton->tablefile_extensions= ha_pmdk_exts;

219    pmdk_hton->commit= pmdk_commit;
220    pmdk_hton->rollback= pmdk_rollback;
...
223  }
清单 13-2
ha_pmdk.cc — 包含事务、回滚等的处理程序方法
```

处理程序类中定义的抽象方法被实现以支持持久内存。使用单链表在持久内存中创建对象的内部表示。这种内部表示对于遍历记录以提高性能非常有用。

为了执行各种操作并更快、更轻松地访问数据，我们使用了清单 13-3 所示的简单 `row` 结构，用于在缓冲区中保存指向持久内存的指针和关联的字段值。

```
71  struct row {
72    persistent_ptr next;
73    uchar buf[];
74  };
清单 13-3
ha_pmdk.h — 用于在单链表中存储数据的简单数据结构
```



#### 创建数据库表

`create()` 方法用于创建表。该方法使用 `libpmemobj` 在持久内存中创建所有必要的文件。如代码清单 13-4 所示，我们使用 `pmemobj_create()` 方法为每个表创建一个新的 `pmemobj` 类型池；此方法会创建一个具有给定总 `poolsize` 的事务性对象存储。该表以 `.obj` 扩展名的形式创建。

```c
1247  int ha_pmdk::create(const char *name, TABLE *table_arg,
1248                         HA_CREATE_INFO *create_info)
1249  {

1251    char path[MAX_PATH_LEN];
1252    DBUG_ENTER("ha_pmdk::create");
1253    DBUG_PRINT("info", ("create"));

1255    snprintf(path, MAX_PATH_LEN, "%s%s", name, PMEMOBJ_EXT);
1256    PMEMobjpool *pop = pmemobj_create(path, name,PMEMOBJ_MIN_POOL, S_IRWXU);
1257    if (pop == NULL) {
1258      DBUG_PRINT("info", ("failed : %s error number : %d",path,errCodeMap[errno]));
1259      DBUG_RETURN(errCodeMap[errno]);
1260    }
1261    DBUG_PRINT("info", ("Success"));
1262    pmemobj_close(pop);

1264    DBUG_RETURN(0);
1265  }
代码清单 13-4
创建表的方法
```

#### 打开数据库表

在对表执行任何读取或写入操作之前，MariaDB 服务器会调用 `open()` 方法来打开数据和索引表。此方法在存储引擎启动时，会打开所有与持久内存存储引擎关联的已命名表。新增了一个表类变量 `objtab`，用于保存 `PMEMobjpool`。要打开的表的名称由 MariaDB 服务器提供。在服务器启动时，会通过 `open()` 函数调用并使用 `loadIndexTableFromPersistentMemory()` 函数来填充易失性内存中的索引容器。

使用 `libpmemobj` 中的 `pmemobj_open()` 函数来打开一个现有的对象存储内存池（参见代码清单 13-5）。如果触发了任何读取/写入操作，在创建表的同时也会打开该表。

```c
290  int ha_pmdk::open(const char *name, int mode, uint test_if_locked)
291  {
...
302    objtab = pmemobj_open(path, name);
303    if (objtab == NULL)
304      DBUG_RETURN(errCodeMap[errno]);

306    proot = pmemobj_root(objtab, sizeof (root));
307    // 启动时更新映射
308    loadIndexTableFromPersistentMemory();
...
310  }
代码清单 13-5
ha_pmdk.cc – 打开数据库表
```

一旦存储引擎启动并运行，我们就可以开始向其中插入数据。但我们必须首先实现 `INSERT`、`UPDATE`、`DELETE` 和 `SELECT` 操作。

#### 关闭数据库表

当服务器完成对表的使用后，它会调用 `closeTable()` 方法，使用 `pmemobj_close()` 关闭文件，并释放所有其他资源（参见代码清单 13-6）。`pmemobj_close()` 函数会关闭 `objtab` 所指示的内存池，并删除该内存池句柄。

```c
376  int ha_pmdk::close(void)
377  {
378    DBUG_ENTER("ha_pmdk::close");
379    DBUG_PRINT("info", ("close"));

381    pmemobj_close(objtab);
382    objtab = NULL;

384    DBUG_RETURN(0);
385  }
代码清单 13-6
ha_pmdk.cc – 关闭数据库表
```

#### INSERT 操作

`INSERT` 操作在 `write_row()` 方法中实现，如代码清单 13-7 所示。在 `INSERT` 过程中，行对象被维护在一个单向链表中。如果表已建立索引，则在持久化操作成功完成后，会用新的行对象更新易失性内存中的索引表容器。`write_row()` 是一个重要的方法，因为除了为行分配持久化池存储空间外，它还用于填充索引容器。`pmemobj_tx_alloc()` 用于插入操作。`write_row()` 会以事务方式分配一个给定大小和 `type_num` 的新对象。

```c
417  int ha_pmdk::write_row(uchar *buf)
418  {
...
421    int err = 0;

423    if (isPrimaryKey() == true)
424      DBUG_RETURN(HA_ERR_FOUND_DUPP_KEY);

426    persistent_ptr row;
427    TX_BEGIN(objtab) {
428      row = pmemobj_tx_alloc(sizeof (row) + table->s->reclength, 0);
429      memcpy(row->buf, buf, table->s->reclength);
430      row->next = proot->rows;
431      proot->rows = row;
432    } TX_ONABORT {
433      DBUG_PRINT("info", ("write_row_abort errno :%d ",errno));
434      err = errno;
435    } TX_END
436    stats.records++;

438    for (Field **field = table->field; *field; field++) {
439      if ((*field)->key_start.to_ulonglong() >= 1) {
440        std::string convertedKey = IdentifyTypeAndConvertToString((*field)->ptr, (*field)->type(),(*field)->key_length(),1);
441        insertRowIntoIndexTable(*field, convertedKey, row);
442      }
443    }
444    DBUG_RETURN(err);
445  }
代码清单 13-7
ha_pmdk.cc – 关闭数据库表
```

在每个 `INSERT` 操作中，都会检查字段值是否存在重复。使用 `isPrimaryKey()` 函数（第 423 行）检查表中的主键字段。如果键重复，则返回错误 `HA_ERR_FOUND_DUPP_KEY`。`isPrimaryKey()` 函数的实现在代码清单 13-8 中。

```c
462  bool ha_pmdk::isPrimaryKey(void)
463  {
464    bool ret = false;
465    database *db = database::getInstance();
466    table_ *tab;
467    key *k;
468    for (unsigned int i= 0; i s->keys; i++) {
469      KEY* key_info = &table->key_info[i];
470      if (memcmp("PRIMARY",key_info->name.str,sizeof("PRIMARY"))==0) {
471        Field *field = key_info->key_part->field;
472        std::string convertedKey = IdentifyTypeAndConvertToString(field->ptr, field->type(),field->key_length(),1);
473        if (db->getTable(table->s->table_name.str, &tab)) {
474          if (tab->getKeys(field->field_name.str, &k)) {
475            if (k->verifyKey(convertedKey)) {
476              ret = true;
477              break;
478            }
479          }
480        }
481      }
482    }
483    return ret;
484  }
代码清单 13-8
ha_pmdk.cc – 检查重复的主键
```

#### UPDATE 操作

服务器执行 `UPDATE` 语句时，会先执行 `rnd_init()` 或 `index_init()` 表扫描，直到找到与 `UPDATE` 语句中 `WHERE` 子句的键值匹配的行，然后再调用 `update_row()` 方法。如果表是索引表，则在操作成功后，索引容器也会被更新。在代码清单 13-9 定义的 `update_row()` 方法中，`old_data` 字段将包含之前的行记录，而 `new_data` 将包含新数据。

```c
506  int ha_pmdk::update_row(const uchar *old_data, const uchar *new_data)
507  {
...
540              if (k->verifyKey(key_str))
541                k->updateRow(key_str, field_str);
...
551    if (current)
552      memcpy(current->buf, new_data, table->s->reclength);
...
代码清单 13-9
ha_pmdk.cc – 更新现有行数据
```

索引表也使用代码清单 13-10 中所示的 `updateRow()` 方法进行更新。

```c
1363  bool key::updateRow(const std::string oldStr, const std::string newStr)
1364  {
...
1366     persistent_ptr row_;
1367     bool ret = false;
1368     rowItr matchingEleIt = getCurrent();

1370     if (matchingEleIt->first == oldStr) {
1371       row_ = matchingEleIt->second;
1372       std::pair > r(newStr, row_);
1373       rows.erase(matchingEleIt);
1374       rows.insert(r);
1375       ret = true;
1376     }
1377     DBUG_RETURN(ret);
1378  }
代码清单 13-10
ha_pmdk.cc – 更新现有行数据
```



#### DELETE 操作

`DELETE`操作通过`delete_row()`方法实现。需考虑三种不同场景：

- 从索引表中删除索引值
- 从索引表中删除非索引值
- 从非索引表中删除字段

针对每种场景会调用不同的函数。操作成功时，条目会从索引（如果表是索引表）和持久化内存中同时移除。清单 13-11 展示了实现这三种场景的逻辑。

```cpp
594  int ha_pmdk::delete_row(const uchar *buf)
595  {
...
602    // Delete the field from non indexed table
603    if (active_index == 64 && table->s->keys ==0 ) {
604      if (current)
605        deleteNodeFromSLL();
606    } else if (active_index == 64 && table->s->keys !=0 ) { // Delete non indexed column field from indexed table
607      if (current) {
608        deleteRowFromAllIndexedColumns(current);
609        deleteNodeFromSLL();
610      }
611    } else { // Delete indexed column field from indexed table
612    database *db = database::getInstance();
613    table_ *tab;
614    key *k;
615    KEY_PART_INFO *key_part = table->key_info[active_index].key_part;
616    if (db->getTable(table->s->table_name.str, &tab)) {
617        if (tab->getKeys(key_part->field->field_name.str, &k)) {
618          rowItr currNode = k->getCurrent();
619          rowItr prevNode = std::prev(currNode);
620          if (searchNode(prevNode->second)) {
621            if (prevNode->second) {
622              deleteRowFromAllIndexedColumns(prevNode->second);
623              deleteNodeFromSLL();
624            }
625          }
626        }
627      }
628    }
629    stats.records--;

631    DBUG_RETURN(0);
632  }
Listing 13-11
ha_pmdk.cc – Updating existing row data
```

清单 13-12 展示了`deleteRowFromAllIndexedColumns()`函数如何使用`deleteRow()`方法从索引容器中删除值。

```cpp
634  void ha_pmdk::deleteRowFromAllIndexedColumns(const persistent_ptr &row)
635  {
...
643      if (db->getTable(table->s->table_name.str, &tab)) {
644        if (tab->getKeys(field->field_name.str, &k)) {
645          k->deleteRow(row);
646        }
...
Listing 13-12
ha_pmdk.cc – Deletes an entry from the index containers
```

`deleteNodeFromSLL()`方法使用`libpmemobj`事务从驻留在持久化内存上的链表中删除对象，如清单 13-13 所示。

```cpp
651  int ha_pmdk::deleteNodeFromSLL()
652  {
653    if (!prev) {
654      if (!current->next) { // When sll contains single node
655        TX_BEGIN(objtab) {
656          delete_persistent(current);
657          proot->rows = nullptr;
658        } TX_END
659      } else { // When deleting the first node of sll
660        TX_BEGIN(objtab) {
661          delete_persistent(current);
662          proot->rows = current->next;
663          current = nullptr;
664        } TX_END
665      }
666    } else {
667      if (!current->next) { // When deleting the last node of sll
668        prev->next = nullptr;
669      } else { // When deleting other nodes of sll
670        prev->next = current->next;
671      }
672      TX_BEGIN(objtab) {
673        delete_persistent(current);
674        current = nullptr;
675      } TX_END
676    }
677    return 0;
678  }
Listing 13-13
ha_pmdk.cc – Deletes an entry from the linked list using transactions
```

#### SELECT 操作

`SELECT`是多种方法所需的重要操作。许多为`SELECT`操作实现的方法也会被其他方法调用。`rnd_init()`方法用于为非索引表准备表扫描，将计数器和指针重置到表起始位置。如果表是索引表，MariaDB 服务器会调用`index_init()`方法。如清单 13-14 所示，指针被初始化。

```cpp
869  int ha_pmdk::rnd_init(bool scan)
870  {
...
874    current=prev=NULL;
875    iter = proot->rows;
876    DBUG_RETURN(0);
877  }
Listing 13-14
ha_pmdk.cc – rnd_init() is called when the system wants the storage engine to do a table scan
```

表初始化后，MariaDB 服务器会根据表是否被索引，调用`rnd_next()`、`index_first()`或`index_read_map()`方法。这些方法用当前对象的数据填充缓冲区，并将迭代器更新到下一个值。每扫描一行，这些方法都会被调用一次。

清单 13-15 展示了如何将传入函数的缓冲区填充为内部 MariaDB 格式的表行内容。如果没有更多对象可读取，返回值必须为`HA_ERR_END_OF_FILE`。

```cpp
902  int ha_pmdk::rnd_next(uchar *buf)
903  {
...
910    memcpy(buf, iter->buf, table->s->reclength);
911    if (current != NULL) {
912      prev = current;
913    }
914    current = iter;
915    iter = iter->next;

917    DBUG_RETURN(0);
918  }
Listing 13-15
ha_pmdk.cc – rnd_init() is called when the system wants the storage engine to do a table scan
```

至此，我们基于持久化内存的存储引擎所设定的基本功能已全部实现。我们鼓励您继续开发此存储引擎，以引入更多特性和功能。

## 总结

本章以使用 PMDK 中的`libpmemobj`为流行的开源数据库 MariaDB 创建持久化内存感知存储引擎为例，进行了详细阐述。在应用程序中使用持久化内存，可在系统意外停机时提供连续性，并通过将数据存储在靠近 CPU 的位置（以内存总线速度访问）来提升性能。虽然数据库引擎通常使用内存缓存来提升性能（但需要时间预热），而持久化内存在应用程序启动时即可提供即时可用的“热缓存”。

![Creative Commons](https://creativecommons.org/licenses/by/4.0)

**开放获取** 本章遵循知识共享署名 4.0 国际许可协议 (http://creativecommons.org/licenses/by/4.0/) 的条款进行许可，该协议允许在任何媒介或格式中进行使用、共享、改编、分发和复制，前提是您给予原作者和来源适当的署名，提供指向知识共享许可协议的链接，并注明是否进行了修改。

本章中的图片或其他第三方材料均包含在本章的知识共享许可协议中，除非在材料的署名行中另有说明。如果材料未包含在本章的知识共享许可协议中，并且您的预期使用未得到法定法规的许可或超出了许可范围，您需要直接向版权所有者获取许可。



