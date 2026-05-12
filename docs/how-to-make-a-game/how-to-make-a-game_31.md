# Return

大多数人往往忽视了 `return` 关键字的潜力。它的存在自有道理。它不仅可以显著提升代码性能，还能改善代码结构。现在我们重点讨论结构方面。

你几乎在每个函数中都会使用条件语句。通常你会检查某个对象是否不为 `null`，然后执行某些操作。就像下面这样：

```
public bool DoAwesomeThing(Gameobject myObject){
    if(myObject!=null){
        //执行这个
        //执行那个
        //还有那个
        return true;
    }else{
        return false;
    }
}
```

这段代码没问题，但如果做点改进呢？或许，可以不用“如果不为 null 就做什么”，而是告诉代码“如果发现 null 就做什么”。这样会简化代码的外观：

```
public bool DoAwesomeThing(Gameobject myObject){
    if(myObject==null)return false;
    //执行这个
    //执行那个
    //还有那个
    return true;
}
```

你只是改变了条件语句的写法，但代码现在看起来清晰多了。你不再需要那个 `else` 语句。

你也可以使用 `return` 来跳出循环。例如，看看这个搜索函数：

```
public player SearchName(list players,string keyword){
    foreach(var player in players){
        if(player.name==keyword) return player;
    }
    return null;
}
```

在这个循环中，你检查每个玩家的名字。一旦找到目标玩家，就可以立即返回该玩家对象。如果循环结束仍未找到，则返回 `null`。请注意，`foreach` 循环是安全的写法，因为它们总是在遍历完迭代器后自动退出。

