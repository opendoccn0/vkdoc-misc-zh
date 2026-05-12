# 8. 明智编程：良好编程实践

既然你已经知道如何搭建项目，那么我们来谈谈如何在实际代码中避免出错。我们假设你已经懂得如何编码，或者至少掌握了基础知识。无论你当前处于何种编程技能水平，本章都将对你大有裨益。在编码中犯错是正常的，因为这严格来说与你在该领域的经验成正比。为了加速提升你的编码技能，我们来聊聊编码中一些常见的错误。

本章将涵盖以下内容：

1. 硬编码
2. 循环
3. 布尔值
4. 返回值
5. Try-catch 语句
6. 数组与列表
7. Text 与 TextMeshPro（仅限 Unity）
8. Unity 特有约定
9. 通用最佳实践

## 硬编码

硬编码并不意味着困难的 (!) 代码。它指的是将静态信息编入代码。什么是静态信息？就是不会变化的信息。例如，PI 的值总是 3.1416。那么当我们需要使用 PI 值时该怎么做？由于它永远不会改变，我们便直接将其写入代码中。这是一个非常常见的错误；即使是专业人士，也常因懒惰而犯此错误。这是软件工程中最大的不良习惯之一。你绝不应硬编码信息。绝不！

让我们先看几个硬编码的例子，然后讨论如何修正。最常见的错误是硬编码字符串。在任何游戏中，都会有需要展示给玩家的文本。你将这些文本存储在哪里？像这样吗？

```
MessageBox.Show("我的消息");
```

这段代码存在几个问题。第一个问题：如果你想更改文本该怎么办？你必须打开代码，修改文本，然后重新编译代码才能看到任何更新。无论你对自己说多少次“我不会再去修改这个字符串”，你最终还是会发现自己一次又一次地这样做。

让我们快速修正一下。与其直接传递字符串，不如将字符串存储在一个可以从编辑器中修改的变量里：

```
public string message;
public void ShowMessage(){
MessageBox.Show(message);
}
```

这样能达到同样的效果，但你现在可以从 Unity 的检视器窗口中修改消息了。因此，任何时候你想更改字符串，都可以在检视器中进行。主要的好处是，你不再需要每次修改后都重新编译代码。

但这还没完。你听说过本地化吗？记得那些支持多种语言的游戏吗？你可以在设置中更改语言，然后所有 UI 元素立刻显示为另一种语言。这就叫本地化。本地化是一个让你游戏内容适应不同地区的过程。由于不同国家使用不同语言，我们需要考虑到这一点。这个例子将严格讨论文本本地化。

如何进行文本本地化？一种方法是根据所选语言存储多个变量，就像这样：

```
public string SelectedLanguage="en";
public string messageEN;
public string messageRU;
public string messageJA;
public void ShowMessage(){
if(SelectedLanguage=="en") MessageBox.Show(messageEN);
if(SelectedLanguage=="ru")MessageBox.Show(messageRU);
if(SelectedLanguage=="ja")MessageBox.Show(messageJA);
}
```

从长远来看，这并不是管理本地化的好方法，因为你每次更新时都不想输入所有支持的编程语言。如果你需要以这种方式支持法语，该怎么办？是否要添加一个新变量，并再次手动从检视器中更新字符串？

不，你应该使用最初的代码。简单的代码：

```
public string message;
public void ShowMessage(){
MessageBox.Show(message);
}
```

最大的问题往往有最简单的解决方案。如果你有一种方法可以在字符串传递给函数之前更新它，那会怎样呢？如果不是通过 Unity 检视器，而是由其他东西——即不同的代码——替你完成这件事呢？

现在我们来谈谈现实中本地化是如何完成的。对于这类字符串，你应该将它们转换为资源。所谓资源，是指它们应该存在于二进制文件之外。它们应当按需加载。游戏中的所有字符串都应有独立的字典文件。这只是一个键值对。每当需要显示字符串时，你打开一个文件并查找固定的键。你应该知道这个键，但不需要知道它的值。你直接显示该键所对应的值即可。图 8-1 展示了一个例子。

![../images/499184_1_En_8_Chapter/499184_1_En_8_Fig1_HTML.jpg](img/499184_1_En_8_Fig1_HTML.jpg)

**图 8-1** 本地化内容文件夹



`.qm`文件扩展名通常归类为数据文件，包含源文本和另一种语言的翻译，并以紧凑的二进制格式存储。但根据你的需求，并非必须使用这种特定文件格式。此外，你也不希望玩家随意修改本地化文件，因此你可能已经实施了一些加密措施，并使用自己的文件格式，而不是我们在第 6 章中介绍的易于阅读的文件格式（如`.txt`、`.json`、`.xml`、`.xls`）。请注意，这并非绝对必要（因为这不会破坏游戏机制），但最好还是正确处理。我们在此不讨论加密；建议你自行查阅相关资料。

由于这些文件是加密的，我们无法直接打开它们，但可以展示文件内容。英文文件内容大致如图 8-2 所示。

![../images/499184_1_En_8_Chapter/499184_1_En_8_Fig2_HTML.jpg](img/499184_1_En_8_Fig2_HTML.jpg)

**图 8-2** 英文（默认）本地化

在本例（英文）中，键和值大致相同。但它们不必完全相同。键仅用于查找。代码将搜索键，并在游戏中显示对应的值。

对于其他语言，情况会有所不同。让我们看看它们的样子（图 8-3 至 8-5）。

![../images/499184_1_En_8_Chapter/499184_1_En_8_Fig5_HTML.jpg](img/499184_1_En_8_Fig5_HTML.jpg)

**图 8-5** 德语本地化

![../images/499184_1_En_8_Chapter/499184_1_En_8_Fig4_HTML.jpg](img/499184_1_En_8_Fig4_HTML.jpg)

**图 8-4** 日语本地化

![../images/499184_1_En_8_Chapter/499184_1_En_8_Fig3_HTML.jpg](img/499184_1_En_8_Fig3_HTML.jpg)

**图 8-3** 西班牙语本地化

每个文件应包含完全相同的键，但值将根据语言不同而改变。

下一步很简单。在你的代码中，根据玩家选择的语言加载对应的本地化文件。不再显示硬编码的字符串，而是从加载的文件中查找键，并显示其中的值。

这样做有多个好处。

首先，你现在可以更改值而无需修改任何游戏代码。因此，如果测试人员发现游戏中的拼写错误，你只需打开本地化文件并更新其中的值，游戏就会更新，而无需修改游戏代码。

其次，你不需要手动完成所有翻译。其他人可以代劳。既然你已经将字符串与游戏解耦，你可以只给翻译人员一个 Excel 表格。他们提供更新后的文件后，你只需将其放入项目输出目录即可。

如果不从项目中移除硬编码的字符串，你几乎不可能添加此功能。

还有其他容易发现的硬编码示例。每当你发现在代码中写入某个值时，你就做错了。你绝不应该在代码中直接写入值。如果绝对必须这样做，请为其声明一个变量，并在所有地方使用该变量。

让我们举一个整数的例子。

你正在为游戏制作一个难度设置，其中敌人的生命值会根据难度增加。以下是示例代码：

```csharp
public void healthModifier(int difficulty){
if(difficulty==1)enemy.health*=1;
if(difficulty==2)enemy.health*=1.5;
if(difficulty==3)enemy.health*=2;
}
```

问题来了。如果后来你发现这些值需要更改，因为敌人太难或太容易了怎么办？

你至少有五种不同的敌人，它们可能需要不同类型的调整。硬编码难度倍数并不是一个好主意，对吗？

让我们看看这个问题的快速解决方案。你定义三个不同的变量，以便可以从检视面板中修改它们：

```csharp
public float easyMultiplier = 1f ;
public float mediumMultiplier = 1.5f ;
public float difficultMultiplier = 2f ;
public void healthModifier(int difficulty){
if(difficulty==1)enemy.health*=easyMultiplier ;
if(difficulty==2)enemy.health*=mediumMultiplier ;
if(difficulty==3)enemy.health*=difficultMultiplier ;
}
```

现在你对如何修改每个敌人的生命值有了更多控制。由于将它们存储在变量中，你甚至可以通过在检视面板中为不同敌人存储不同值来对其进行不同的调整。

但等等。这还不是理想的代码。它还可以大幅改进。让我们用字典来实现：

```csharp
Dictionary<int, float> difficultyMultiplier = new Dictionary<int, float>(){
{1, 1f},
{2, 1.5f},
{3, 2f}
};
public void healthModifier(int difficulty){
enemy.health*=difficultyMultiplier[difficulty];
}
```

你可以从检视面板中修改字典的值（要从检视面板编辑字典，你需要使用像 Odin Inspector 这样的工具），并且生命值修改函数现在被解耦了。它不再需要知道有多少个难度设置。也许你想增加一个难度设置。现在你可以在不修改代码的情况下做到这一点。

让我们多谈谈字典。它是一种以键值对形式存储数据的`DataStructure`。通用字典的语法是`Dictionary<TKey, TValue>`。这里的`TKey`可以是任何你想要的类型，`TValue`可以是任何你希望存储的类型。但需要注意，如果你将类作为`TKey`传递，字典的行为会略有不同。明智的做法是使用值类型，如`int`、`string`、`float`或结构体。如果你确实必须使用类作为`TKey`，你将需要重写`GetHashCode`和`Equals`方法。

```csharp
//来源：https://stackoverflow.com/questions/46023726/dictionary-with-class-as-key
class Foo
{
    public string Name { get; set; }
    public int FooID { get; set; }
    public override int GetHashCode()
    {
        return FooID;
    }
    public override bool Equals(object obj)
    {
        return Equals(obj as Foo);
    }
    public bool Equals(Foo obj)
    {
        return obj != null && obj.FooID == this.FooID;
    }
}
```

到现在，你应该意识到目标是确保代码中没有任何固定值。值会变化，并且在开发过程中会持续变化。尽最大努力确保你的代码库中没有硬编码的值。

## 循环

循环可能是程序员最好的朋友，但对于游戏开发者来说，它们是一种令人畏惧的工具。它们很容易出错。一个错误的循环就会导致编辑器崩溃，你会丢失所有未保存的数据。

每当你想要在游戏中使用循环时，多次问自己如何避免使用它。如果你遇到别无选择只能使用循环的情况，务必确保循环在特定迭代次数后退出，如下所示：

```csharp
public List<Player> players;
void DoSomethingInLoop(){
    int MaxIteration = 20;
    for (int i = 0; i < players.Count; i++){
        MaxIteration--;
        if(MaxIteration <= 0) break;
        //执行你的操作
    }
}
```

在这段代码中，`MaxIteration`变量对游戏本身没有价值，但它确保循环运行次数不超过 20 次。当函数运行时，它将`MaxIteration`设置为 20，并在执行到循环后，每次迭代计数减 1。20 次后，计数变为零，此时循环中断。

无论你多么确信循环是安全的，都没有用。这是游戏崩溃/停止运行的主要原因之一。玩家讨厌游戏崩溃。bug 比崩溃更容易被宽容。

因此，在游戏中编写任何循环的经验法则是：确保循环无论如何都会在固定的迭代次数后退出。如果可能，最好尽可能避免使用循环。



