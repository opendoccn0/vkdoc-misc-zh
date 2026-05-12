# 第 5 章 更多交互

### 用于正则表达式的 `match` 函数

Processing 提供了 `match` 函数，用于检查第一个参数中的字符串是否匹配第二个参数中正则表达式指定的模式。在图像测试程序中使用正则表达式可能有些过度，但我认为介绍这个主题很重要。你可以使用正则表达式设置复杂的测试并执行复杂的字符串操作。

### `ArrayList`

`ArrayList` 是一种用于保存值序列的结构，是数组的一种替代方案。从 `ArrayList` 中删除元素更容易，因此它非常适合保存 `Food` 元素集合。在“程序”部分中，你将看到如下声明：

```java
ArrayList<Food> foods = new ArrayList<Food>();
```

当 `Food` 项目随机放置在窗口中时，你将看到 `add` 方法的使用。以下代码片段使用 `ArrayList` 的 `get` 方法来获取对 `foods` 数组中特定槽位中 `Food` 项目的引用，如果它离蛇的头部段落 `closeEnough`，则从 `foods` 数组中移除该项目。你可以在后面给出的完整程序中检查 `closeEnough` 代码。

```java
if (closeEnough(newHeadx, newHeady,
    foods.get(i).fx, foods.get(i).fy)) {
    foods.remove(i);
```

