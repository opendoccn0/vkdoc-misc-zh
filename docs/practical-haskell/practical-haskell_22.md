# 第 4 章 使用容器与类型类

`Foldable` 在 Haskell 代码中与函子一样无处不在。练习 4-9 要求你为练习 4-8 中相同的类型提供该类的实例。

**练习 4-9. 可折叠的乐趣！**

`Maybe` 和二叉树也可以被折叠。请编写它们对应的 `Foldable` 实例。练习 4-8 中的警告和提示同样适用于此。

正如你在前一章所见，许多不同的算法都可以用折叠来表达。`Data.Foldable` 模块包含了其中大部分算法，例如 `maximum` 或 `elem`。

让你的函数更通用的一个简单方法是隐藏来自 `Prelude` 模块的同名函数，然后通过 `Foldable` 导入名称相似的函数。

**注意：** 你可能会好奇为什么 `Prelude` 包含专门针对列表的定义，而不是使用 `Functor` 和 `Foldable` 的通用版本。原因在于，对于初学者来说，让这些函数仅作用于 `[a]` 有助于他们理解 Haskell 可能遇到的第一批错误消息，因为这些错误不涉及类型类。但现在你已经了解了类型类，就应该追求尽可能高的抽象层次。

在本节中，你为各种数据类型编写了 `Functor` 和 `Foldable` 的实例。由于 `Functor` 和 `Foldable` 使用非常频繁，GHC 的开发者也决定加入这些类型类的自动派生功能。然而，由于 Haskell 报告并未指明这一点，你需要启用一些扩展，即 `DeriveFunctor` 和 `DeriveFoldable`，才能使它们生效。请注意，如果你的类型有多个参数，用于映射或折叠的那个参数总是声明中的最后一个参数。

**类型类百科**

本文讨论的几个类型类，如 `Monoid`、`Functor` 和 `Foldable`，在 Typeclassopedia（Haskell 类型类百科全书）中有深入的文档说明。你可以在线访问 [wiki.haskell.org/Typeclassopedia](http://wiki.haskell.org/Typeclassopedia)。这是一个重要的信息和示例来源。

