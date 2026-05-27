# 布尔值

布尔值是美化代码的最佳方式之一，然而我们却常常用它写出糟糕的代码。几乎令人啼笑皆非的是，我们总喜欢把本就极其简单的事情复杂化。让我们看一个例子，对比新手程序员可能如何编写代码，以及实际上应该如何编写。这是一个用于激活或禁用游戏对象的函数：

```csharp
public void Activate(){
    gameObject.SetActive(true);
}
public void Deactivate(){
    gameObject.SetActive(false);
}
```

`Activate` 函数通过将布尔值设为 `true` 来使游戏对象可见；`Deactivate` 则执行相反操作。

但同时，这违反了 DRY 原则。DRY 代表“不要重复自己”。这两个函数本质上是使用硬编码参数执行相同操作。正确的做法应该是类似下面的代码：

```csharp
public void ChangeState(bool state){
    if(state){
        gameObject.SetActive(true);
    }
    else{
        gameObject.SetActive(false);
    }
}
```

这段代码能工作，但正是我们想要提醒你的部分。这是布尔值代码中常见的错误。我们这样写代码其实挺可笑的。我们完全可以直接将状态设置到 `SetActive` 函数中，而无需检查它是 `true` 还是 `false`，因为这根本无关紧要。我们正在告诉程序：如果为真则设为真，如果为假则设为假。它执行了我们实际上并不需要的多余检查。尽管每次检查的耗时微乎其微，但每次检查确实都需要一定的执行时间。下面才是真正应该的写法：

```csharp
public void ChangeState(bool state){
    gameObject.SetActive(state);
}
```

这里我们移除了不必要的检查。这样一来，机器无需再执行多余的条件判断，可以直接赋值。更少的条件意味着更好的性能。虽然对于单行执行我们通常感觉不到性能提升，但在循环中这将产生显著的性能影响。同时，它也提高了代码的可读性。

让我们更进一步，用表达式 lambda 来替换它：

```csharp
public void ChangeState(bool state)=> gameObject.SetActive(state);
```

使用表达式 lambda 有什么好处？表达式 lambda 不同于普通函数；它会生成表达式树（`https://docs.microsoft.com/zh-cn/dotnet/csharp/programming-guide/concepts/expression-trees`）。它实现了闭包，允许你向函数传递局部状态，而无需增加函数参数或创建一次性使用的对象。表达式对于那些不值得为创建完整方法而额外工作的场景非常有用。因此，尽可能用表达式 lambda 替换这类函数是明智的，因为它能带来性能提升。

那么，如果你想实现相反的效果呢？如果状态为 `true` 但你想隐藏游戏对象？只需加一个 `!`（非运算符）：

```csharp
public void ChangeState(bool state){
    gameObject.SetActive(!state);
}
```