# 文本排版

相等性检查，或更广泛地说等价性检查，可用于将列表维护为集合：每个值只保留一个副本。主要函数包括 `union(By)`（返回一个包含所有初始元素的新集合）、`intersect(By)`（返回仅包含两个集合共有元素的集合）、`insert(By)`（仅向集合添加一个元素），以及 `(\\)`（执行集合的差运算：`x1 \\ x2` 包含所有在 `x1` 中但不在 `x2` 中的元素）。在每个例子中，以 `By` 结尾的版本会接受一个参数，用于指定如何检查元素的等价性，而其他版本则使用默认的比较方式。

## 第三章 提高代码复用性

```
*Chapter3.Lists Data.List> **:{**
*Chapter3.Lists Data.List | **let x1 = [1,2,3,4]**
*Chapter3.Lists Data.List | **x2 = [2,3,5]**
*Chapter3.Lists Data.List | **in (x1 ùnion` x2, x1 ìntersect` x2, x1 \\ x2)**
*Chapter3.Lists Data.List | **:}**
([1,2,3,4,5],[2,3],[1,4])
```

这个例子还展示了 Haskell 语法的一个有趣特性：*中缀表示法*。

每当你有一个两个参数的函数，且其名称并非仅由符号组成（例如 `union` 或 `intersect`），你可以用反引号 `` 将函数名包围起来，并放置在两个参数之间。

最后，`elem` 用于判断某个元素是否属于一个列表的成员。

```
*Chapter3.Lists Data.List> **2 èlem` [1,2,3]**
True
*Chapter3.Lists Data.List> **4 èlem` [1,2,3]**
False
```

**微练习** 使用 `find` 和模式匹配编写 `elem` 函数。

二元谓词的另一个常见含义是排序：`p x y` 表示在某种意义上 `x` 先于 `y`。然而，出于清晰性和性能两方面的考虑，Haskell 中的排序并非通过返回 `Bool` 值来定义，而是通过返回 `Ordering` 值来定义，该值可以是 `LT`（小于）、`EQ`（等于）或 `GT`（大于）。例如，你可以定义一个函数，表示在客户排序中，公司及政府机构排在前面，而个人客户排在后面。在每个层级中，平局则由客户的姓名决定。以下代码实现了该函数，它利用了内置的 `compare` 函数可为字符串定义 `Ordering` 这一事实：

```
compareClient :: Client a -> Client a -> Ordering
compareClient (Individual{person = p1}) (Individual{person = p2})
  = compare (firstName p1) (firstName p2)
compareClient (Individual {}) _ = GT
compareClient _ (Individual {}) = LT
compareClient c1 c2 = compare (clientName c1) (clientName c2)
```

## 第三章 提高代码复用性

在以下示例中，代码将使用我部分客户列表的数据。你可能会猜到，那个时代许多受欢迎的科学家、作家和冒险家都会在这家书店购买或阅读书籍。

```
listOfClients
  = [ Individual 2 (Person "H. G." "Wells")
    , GovOrg 3 "NTTF" -- 国家时间旅行基金会
    , Company 4 "Wormhole Inc." (Person "Karl" "Schwarzschild") "Physicist"
    , Individual 5 (Person "Doctor" "")
    , Individual 6 (Person "Sarah" "Jane")
    ]
```

使用名为 `compareClient` 的辅助函数，你可以通过 `sortBy` 对整个客户列表进行排序。

```
*Chapter3.Lists Data.List> **sortBy compareClient listOfClients**
[ GovOrg { clientId = 3, clientName = "NTTF" }
, Company { clientId = 4, clientName = "Wormhole Inc."
           , person = Person { firstName = "Karl"
                             , lastName = "Schwarzschild" }
           , duty = "Physicist"}
, Individual { clientId = 5, person = Person { firstName = "Doctor"
                                             , lastName = "" }}
, Individual { clientId = 2, person = Person { firstName = "H. G."
                                             , lastName = "Wells" }}
, Individual { clientId = 6, person = Person { firstName = "Sarah"
                                             , lastName = "Jane" }} ]
```

某些类型已经预定义了默认的排序方式。数字和字符就是此类类型的例子，它们可以直接进行比较。在这些情况下，你可以调用 `sort` 函数，该函数无需比较函数。示例如下：

```
*Chapter3.Lists Data.List> **sort [1,4,2,-3]**
[-3,1,2,4]
```

有趣的是，如果元组和列表中的元素具有默认的比较方式，那么针对它们也定义了排序。在这两种情况下，这种排序都是按字典序进行的：值



