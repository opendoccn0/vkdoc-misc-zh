# `patterns`

在前面的章节中，你了解了默认值习惯用法，因此可能想知道是否存在用于处理此问题的类型类。答案在`Data.Default`模块中，该模块位于`data-default`包中，提供了一个`Default`类，其中只有一个成员`def`，它会返回默认值。如果你还记得第[2](https://doi.org/10.1007/978-1-4842-8581-7_2)章关于连接选项的讨论，那么使用类型类的解决方案将使用以下内容，而不是`connDefault`：

```
instance Default ConnOptions where
    def = ConnOptions TCP 0 NoProxy False False NoTimeOut
```

2 Haskell 平台相当完整，因此它还包括一个复数类型，你可以在`Data.Complex`模块中找到它。此定义仅用于说明。

