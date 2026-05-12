# 第 4 章 使用容器和类型类

### 最廉价二叉树的实现

到目前为止，你在本章中已经将所有客户信息保存在列表中。尽管你现在知道了到哪里去寻找已实现的类型，但本节将退后一步，研究一个完全适合应用需求的自定义容器类型的设计。特别是，其目标是支持折扣模块，该模块需要访问容器中最便宜的元素。在此过程中，你将看到类型类如何实现更高程度的泛化，从而增加可重用性。

在本节中，容器将保存旅行指南。一个旅行指南包括标题、作者列表和价格。你可以使用记录（record）对其进行建模。正如你稍后将看到的，你需要某种小于和大于的概念，因此需要`Ord`实例以及相应的`Eq`实例。

```
data TravelGuide = TravelGuide { title :: String
                               , authors :: [String]
                               , price :: Double }
                               deriving (Show, Eq, Ord)
```

#### 步骤 1：简单的二叉树

第一个解决方案是使用裸列表。它们最大的问题是查询元素成本高昂，因为你唯一的选择是逐个遍历列表元素。在最坏的情况下，你可能需要遍历整个列表才能找到答案。对此的一种解决方案是使用二叉树，它在查询任务中具有更好的复杂度（特别是对数复杂度 vs. 线性复杂度）。

*二叉树* 是一种由节点组成的数据结构。每个节点持有一个值和对两个子树的引用。为了表示节点缺少某些子树，你使用特殊的*叶子*标记。二叉树的特殊性质是：左子树中的任何节点只会持有小于当前节点值的值，而右子树中的值大于当前节点值。这就是你需要为`TravelGuide`类型派生`Ord`的原因。图 [4-3](https://doi.org/10.1007/978-1-4842-8581-7_2#index_split_002.html#p158) 展示了一个二叉树的示例，并在边上指定了节点上的约束。

![图 4-3](img/index-158_1.jpg)

**图 4-3.** 二叉树的图形示例

现在你可以创建旅行指南二叉树的数据结构了。

```
data BinaryTree1 = Node1 TravelGuide BinaryTree1 BinaryTree1
                 | Leaf1
                 deriving Show
```

如解释所述，在二叉树中搜索要快得多，因为通过将要查找的元素与你当前正在探索的节点进行比较，你可以决定在哪个子树中查找，同时确信它永远不会在另一个子树中。

```
treeFind1 :: TravelGuide -> BinaryTree1 -> Maybe TravelGuide
treeFind1 t (Node1 v l r) = case compare t v of
                                EQ -> Just v
                                LT -> treeFind1 t l
                                GT -> treeFind1 t r
treeFind1 _ Leaf1 = Nothing
```

你还需要一种方法来初始创建空树，并在保持不变量的同时向树中插入值。在后一种情况下，算法很简单：你像查找值一样遍历树。如果到达`Leaf1`，则表示该值不存在，并且其位置就在叶子本身的位置。

```
treeInsert1 :: TravelGuide -> BinaryTree1 -> BinaryTree1
```


```haskell
treeInsert1 t n@(Node1 v l r) = case compare t v of
  EQ -> n
  LT -> Node1 v (treeInsert1 t l) r
  GT -> Node1 v l (treeInsert1 t r)

treeInsert1 t Leaf1 = Node1 t Leaf1 Leaf1
```

