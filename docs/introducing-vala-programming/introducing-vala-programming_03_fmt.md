# 2. 入门

> 感谢你让一扇简单的门变得非常快乐。
>
> ——道格拉斯·亚当斯，《银河系漫游指南》

秉承由 `Kernighan` 和 `Ritchie`^(⁸) 创立的传统，我们将从必学的“Hello World”程序开始——这个最小的示例不仅能让你初步了解语法，还会讨论从源代码到可执行文件的 `Vala` 方式。我们也会一窥幕后，了解 `Vala` 如何在后台运作并将其翻译成 `C` 语言。

## 安装

当然，在使用 `Vala` 之前，你需要在计算机上进行安装。`Vala` 编译器的具体来源取决于你的操作系统。如果你使用的是 BSD 变体或 Linux 发行版，通常希望使用发行版的包管理器来安装 `Vala`。请确保你至少拥有 `Vala` 版本 `0.46.0`——这是本书写作时的当前开发版本。请注意，如果你的环境配置较为保守，也可以使用长期支持分支（当前版本为 `0.40.x`）。如果你的安装程序没有提供合适的包，请前往 [Vala 主页](http://www.vala-project.org/) 下载所需的源码包进行手动编译和安装。

### FreeBSD

在 FreeBSD 上，`Vala` 可从 [FreshPorts](http://www.freshports.org/) 获取。要安装该 port：

```
1   $ cd /usr/ports/lang/vala/ && make install clean
```

要添加该包：

```
1   $ pkg install vala
```

### macOS

在 macOS 上，你可以使用 [Homebrew](https://brew.sh/index_de.html) 包管理器安装 `Vala`：

```
1   $ brew install vala
```

### Windows

在 Windows 上，软件包由 MSYS2 项目提供。首先，从 [MSYS2 安装程序](https://msys2.github.io/) 开始，并使用 `pacman -S` **package** 来安装所需的软件包。根据处理器架构（64 位与 32 位），有不同的软件包。

对于 64 位 Windows，软件包架构为 `x86_64`。要安装 32 位 Windows 的软件包，请将 `x86_64` 更改为 `i686`。

在 64 位 Windows 上安装 `Vala`：

```
1   $ pacman -S mingw-w64-x86_64-gcc
2   $ pacman -S mingw-w64-x86_64-pkg-config
3   $ pacman -S mingw-w64-x86_64-vala
```

### 验证安装是否正确

要验证您的 `Vala` 安装是否正常工作，请在命令行中输入 `vala`。您应该会看到类似于以下的提示：

```
1   $ vala
2   No source file specified.
```

现在让我们编写第一个 `Vala` 程序。

## Hello World

启动您喜欢的文本编辑器或 IDE^(⁹)，并输入以下内容：

```
// helloWorld.vala

int main( string[] args )
{
    stdout.printf( "Hello World!\n" );
    return 0;
}
```

将其保存到名为 `helloWorld.vala` 的文件中，然后转到命令行提示符并输入 `vala helloWorld.vala`。如果您正确输入了所有内容，您应该会看到：

```
1   $ vala helloWorld.vala
2   Hello World!
```

让我们简要讨论一下这个第一个程序：

```
// helloWorld.vala
```

双斜杠 `//` 在 `Vala` 中引入了一个单行*注释*，该注释会一直持续到行尾。另一种有效的注释形式是内联注释，例如 `/* inline comment */`。这种注释可以跨越多行。

```
int main( string[] args )
```

这开始了一个*函数*定义。`Vala` 中的函数最多可以返回一个值——在本例中是一个**整数**——并且可以接受任意数量的*参数*——在本例中是一个 `string` 数组。要表示一个长度未指定的数组，您可以在基类型后附加方括号 `[]`。`Vala` 中的大多数函数都需要一个主体，该主体用花括号 `{}` 括起来。

```
stdout.printf( "Hello World!\n" );
```

通过这一行，我们在对象 `stdout` 上调用了 `printf` 函数（实际上是面向对象编程中的*方法*），并将字符串 `"Hello World!\n"` 作为参数传递。`Vala` 中的字符串字面量用双引号（`"`）括起来。`Vala` 要求在每个*语句*的末尾使用分号（`;`）。

```
return 0;
```

`return` 语句结束一个函数，并（可选地）向调用者返回一个值——在本例中，返回值是 `0`。

这个小程序通过*标准输出*伪文件 `stdout` 将字符串 *Hello World!* 打印到控制台上。函数定义 `int` `main( string[] args )` 映射到标准入口点 `main()`，该入口点由基于 UNIX 的*便携式操作系统接口*（POSIX）[定义](http://pubs.opengroup.org/onlinepubs/9699919799/)。

现在第一个程序已经可以运行，您可以接着学习面向对象版本的“Hello World”，或者阅读更多关于当您使用 `vala helloWorld.vala` 调用 `Vala` 编译器时幕后发生的事情。

### 幕后

使用名称 `vala` 调用 `Vala` 编译器是快速试用新程序的一种便捷方式，类似于脚本语言。`vala` 通常只是一个指向实际编译器（名为 `valac`）的*软链接*。在我编写本书所使用的机器上，看起来像这样：

```
1   $ ls -l `which vala`
2   lrwxr-xr-x  1 mickey  admin  9 29 Mar 10:23 /usr/local/bin/vala -> vala
-0.46
```

当以 `vala helloWorld.vala` 方式调用时，`Vala` 编译器 `valac` 会在后台执行以下操作：

1.  它将 `helloWorld.vala` 的内容读入内存并分析您的程序。

2.  它在临时文件夹中创建对应的 `C` 文件 `helloWorld.c`。

3.  它调用系统的 `C` 编译器（例如 `gcc`），该编译器在临时文件夹中创建可执行文件 `helloWorld`。

4.  它运行可执行文件 `helloWorld`。

5.  它删除临时文件夹，包括所有临时文件。

如果您在类 UNIX 系统上，并且希望以更接近脚本语言的方式运行 `Vala`，您可以在 `helloWorld.vala` 的最开头插入以下内容：

```
#!/usr/bin/env vala
```

字符 `#!` 是所谓的 UNIX Shebang，它指示您的 *shell*（例如 `bash`， `dash`， `zsh`）调用指定的命令并将文件的其余内容作为输入提供给该命令。如果您随后通过 `chmod a+rx helloWorld.vala` 使该文件*可执行*，您就可以像这样直接从 shell 调用它：

```
1   $ ./helloWorld.vala
2   Hello World!
```

为了探究幕后情况，让我们使用以下命令编译您的示例程序：

```
1   $ valac --save-temps helloWorld.vala
```

使用此命令行调用时，`Vala` 不会运行任何可执行文件，而只编译给定的输入文件。命令行选项 `--save-temps` 指示 `valac` 不要删除任何临时文件，以便我们有机会检查它们：

```
1   $ ls -l
2   total 40
3   -rwxr-xr-x  1 mickey  staff  8524  1 Nov 14:32 helloWorld
4   -rw-r--r--  1 mickey  staff   526  1 Nov 14:32 helloWorld.c
5   -rwxr-xr-x@ 1 mickey  staff    81  1 Nov 11:46 helloWorld.vala
```

查看 `helloWorld` 可执行文件没有太大意义，因为它只是编译后的二进制文件，包含目标平台的机器代码。不过 `helloWorld.c` 文件则是另一回事。

有时，查看生成的 `C` 代码的内容可能会有所启发。^(¹⁰) 现在让我们这样做。它的内容应该类似于：

# 你好，对象世界

让我们将上一节的示例转变为一个面向对象的“Hello World”程序。打开你的文本编辑器，将以下代码保存到一个名为 `helloObjectWorld.vala` 的文件中：

```vala
// helloObjectWorld.vala

class HelloWorld
{
    private string name;

    public HelloWorld( string name )
    {
        this.name = name;
    }

    public void greet()
    {
        var fullGreeting = "Hello " + this.name + "!\n";
        stdout.printf( fullGreeting );
    }
}

int main( string[] args )
{
    var helloWorldObject = new HelloWorld( args[1] );
    helloWorldObject.greet();
    return 0;
}
```

使用 `vala helloObjectWorld.vala --run-args Mickey` 运行它，你应该会看到

```
$ vala helloObjectWorld.vala --run-args Mickey
Hello Mickey!
```

这个程序获取你的第一个命令行参数，并输出一条个性化的问候语。为此，我们创建了一个类，将参数存储在一个私有变量中（用面向对象的说法，即一个实例成员）。让我们看看这是如何实现的：

`class` 关键字引入了一个类声明。类声明需要一个实现 `block {` … `}`。

```vala
class HelloWorld
```

这条语句声明了一个名为 `name`、类型为 `string` 的实例成员。实例成员是每个实例都持有的变量。它们支持一个（可选的）访问修饰符。`private` 确保该成员只对类声明内部的代码可见，也就是说，该成员无法从外部访问。

```vala
private string name;
```

在类声明内部，你可以定义类方法。类方法与函数非常相似，但它们存在于类的作用域中，并且可以访问成员变量以及在同一类中定义的所有其他方法。类方法也有一个访问修饰符。

```vala
public HelloWorld( string name )
```

如果你刚才留意了，你还会注意到两件事：

1.  这个方法定义缺少返回值规范。
2.  这个方法的名字和它所在的类名相同。

这就是指定类构造函数的方式，即当调用者创建该类的新实例时，会执行这个特殊的方法。

```vala
this.name = name
```

这条语句将 `name` 参数的值复制到类的成员变量中——在本例中，成员变量恰好与参数同名（这不是必须的）。如果你想引用一个与当前作用域中的变量同名的成员变量，你必须使用 `this` 来表示当前实例。^(¹¹)

```vala
public void greet()
```

`greet` 方法不接受参数，也不返回任何参数。通过使用可见性分类符 `public`，我们使其可以从类外部调用。

```vala
var fullGreeting = "Hello " + this.name + "!\n";
```

这一行通过声明一个新的字符串变量并为其分配初始内容来组成问候字符串。到目前为止，每当我们需要一个变量时，我们都显式地声明了它的类型（例如，指定 `string` 或 `int`）。关键字 `var` 指示 Vala 编译器通过查看赋值语句的右侧来自动推断该变量的正确类型。

这个特性被称为类型推断，它将为你节省大量输入。它还可以减少视觉上的杂乱：

1.  对于较长的类型名称，你否则就不得不重复类型名称，例如，在创建一个新的类实例时（见下文）。
2.  大多数情况下，变量的类型不如其接口重要，即它支持哪些方法。

如你所见，Vala 支持使用 `+` 运算符进行字符串拼接。^(¹²) 但这只是构建字符串的众多方法之一：

```vala
stdout.printf( fullGreeting );
```

这会将 `fullGreeting` 字符串的值打印到 `stdout` 上——与之前的程序相同。

在 `main()` 函数中，我们可以看到如何创建类的新实例：

```vala
var helloWorldObject = new HelloWorld( args[1] );
```

变量 `helloWorldObject` 被声明，并使用 `HelloWorld` 类的 `new` 实例进行初始化——再次使用了 Vala 的类型推断。如果出于某种原因，你想显式声明类型，在这种情况下，你也可以写成：

```vala
HelloWorld helloWorldObject = new HelloWorld( args[1] );
```

关键字 `new` 负责创建新实例。它还使用指定的参数调用构造函数，在本例中为 `args[1]`，它是传入 `main()` 函数的字符串数组 `args` 的第二个值^(¹³)：

```vala
helloWorldObject.greet();
```

为了让程序实际执行一些操作，我们在新创建的实例 `helloWorldObject` 上调用了公共的 `greet` 方法。这个方法不带任何参数（当然，我们也可以让它接受一个字符串参数作为名字，而不是在构造函数调用中传递值；但这里我只是想介绍成员变量）。

注意一下，如果你在没有必要参数的情况下调用这个示例会发生什么。你应该会看到类似这样的信息：

```
1   $ vala helloObjectWorld.vala
2   ** (process:19026): CRITICAL **:
3       hello_world_construct: assertion 'name != NULL' failed
4   ** (process:19026): CRITICAL **:
5       hello_world_greet: assertion 'self != NULL' failed
```

我们在这里看到几个 `CRITICAL` 级别的运行时警告，由生成的 C 代码中的语句发出。（现在可以随意查看那段代码，但请注意，由于使用了类，代码量相当大。）

显然，这个程序要求 `name` 参数不等于 `NULL`（对应 Vala 中的 `null`）——这是由于 Vala 的*可空性*概念。对于大多数类型，Vala 期望参数具有非 `null` 值。要指定 `null` 是参数的有效值，你需要在类型名称后附加 `?` 修饰符。现在让我们通过将上一个程序中对应的行改为以下内容来做到这一点：

```
public HelloWorld( string? name )
```

运行这个修改后的代码会导致：

```
$ vala ./helloObjectWorld.vala
Hello !
```

运行时警告消失了——尽管通过添加检查来捕获这种情况可能会更好。将 `main()` 函数改为：

```
int main( string[] args )
{
    if ( args.length < 2 )
    {
        stderr.printf( "Usage: %s \n", args[0] );
        return -1;
    }
    var helloWorldObject = new HelloWorld( args[1] );
    helloWorldObject.greet();
    return 0;
}
```

将其保存到文件 `helloObjectWorld2.vala`，然后在没有必要参数的情况下运行它，现在会导致：

```
$ vala helloObjectWorld2.vala
Usage: helloObjectWorld2.vala 
```

我们通过添加一个 `if` 子句来实现这一点，该子句检查传入参数 `args` 的数组长度：

```
if ( args.length < 2 )
```

`If` 子句需要一个*谓词*（一个解析为 *true* 或 *false* 的布尔函数）——在本例中，我们将数组的 `length` 实例变量与数字 `2` 进行比较，以检查是否有足够的参数来继续：

```
stderr.printf( "Usage: %s \n", args[0] );
```

如果布尔条件评估为 `true`，则表示我们没有足够的命令行参数；因此，我们将错误信息发送到 `stderr`——这是专门用于错误消息的伪文件对象。实际的错误消息是一个参数化的字符串，符合 POSIX `sprintf(3)` 类型定义。在命令行使用 `man sprintf` 阅读更多关于可能的格式说明符的信息。

如果你留意了最后一个脚注，你已经了解到 POSIX 将程序的数量作为第一个参数传递；因此 `args[0]` 包含了这个值。

### 你好，GUI 世界

是时候做一些更具视觉效果的尝试了。我们的“Hello World”程序的最终版本展示了如何使用 GTK+ 用户界面库创建一个事件驱动的应用程序：

```
// helloGUIWorld.vala
int main( string[] args )
{
    Gtk.init( ref args );

    var window = new Gtk.Window();
    window.title = "Hello UI World";
    window.border_width = 10;
    window.window_position = Gtk.WindowPosition.CENTER;
    window.set_default_size( 400, 150 );
    window.destroy.connect( Gtk.main_quit );

    var button = new Gtk.Button.with_label( "Click me!" );
    button.clicked.connect( () => {
        button.label = "Thank you!";
    } );

    window.add( button );
    window.show_all();

    Gtk.main();
    return 0;
}
```

将此代码保存到名为 `helloGUIWorld.vala` 的文件中。包含外部库功能的 Vala 程序必须在编译时声明这些库，方法是使用 `--pkg` 命令行参数，后跟库的名称。要编译并运行此程序，通常需要执行以下操作：

```
$ vala --pkg=gtk+-3.0 helloGUIWorld.vala
```

如果此操作失败并显示 `fatal error: 'gtk/gtk.h' file not found`，则说明你缺少 GTK+-3 库的开发头文件。请使用操作系统的包管理器安装它们，然后重试。

当编译命令成功后，你应该能够在桌面上看到一个新的顶级窗口打开，其中包含一个标有“Click me!”的可点击按钮，如图 2-1 所示。

![../images/487875_1_En_2_Chapter/487875_1_En_2_Fig1_HTML.jpg](img/487875_1_En_2_Fig1_HTML.jpg)

图 2-1 由 `helloGUIWorld.vala` 创建的应用程序

点击该按钮会将其文本更改为“Thank you!”。关闭窗口应退出程序。让我们来讨论一下是如何实现的：

```
int main( string[] args )
```

`main` 函数与之前的示例完全相同：

```
Gtk.init( ref args )
```

这是 GTK+ 库的首次实际使用。GTK+ 自带一个*命名空间*，这是一个用于组织程序的 Vala 构造。命名空间可以包含各种声明，并且是可以嵌套的。`.` 运算符用于引用命名空间中的实体。

在使用 GTK+ GUI 应用程序中的任何内容之前，需要先初始化该库。调用 `init()` 并将从 `main()` 获取的命令行参数数组作为参数传入。注意，这里我们使用了 `ref` 关键字；这表示参数是“通过引用”传递的，允许调用函数对其进行操作。有关参数传递的更多信息，请参见第 3 章。

```
var window = new Gtk.Window();
```

在这里，我们实例化了一个 `Gtk.Window` 对象，它代表一个顶级窗口。

```
window.title = "Hello UI World";
window.border_width = 10;
window.window_position = Gtk.WindowPosition.CENTER;
window.set_default_size( 400, 150 );
```

这四条语句通过指定标题、边框宽度、窗口位置和默认大小来配置顶级窗口。^((14)) 请注意，`Gtk.WindowPosition` 是一个 `enum`（带有命名常量的枚举），定义在 `Gtk` 命名空间中，而 `CENTER` 是其值之一：

```
window.destroy.connect( Gtk.main_quit );
```

该子句指定了当窗口管理器信号通知顶级窗口已被“销毁”（例如，有人将其关闭）时应该发生什么。这是通过“连接”一个函数来实现的——此处为 `Gtk.main_quit`，它指示 GTK+ 离开由 `Gtk.main()` 进入的*主循环*（请参见下文）。

`connect()` 方法实际上是更大体系的一部分：Vala 中的*信号*机制，它为松散耦合的组件实现了回调。不要与 UNIX 信号混淆，Vala 信号允许将特定于应用程序的事件与一个或多个*监听器*连接：

```
var button = new Gtk.Button.with_label( "Click me!" );
```

这里，创建了一个 `Gtk.Button` 实例，它代表一个*按钮*。你可能还记得，要实例化一个新对象，必须调用其构造函数。Vala 类可以有多个构造函数。`Button.with_label` 是 `Gtk.Button` 的一个构造函数，带有一个 `string` 参数，用于设置按钮的标签。

```
`button.clicked.connect( () => {
        button.label = "Thank you!";
} );`
```

要使按钮被点击时发生某些事情，我们可以编写另一个方法并将其连接到 `clicked` 信号。由于这样的函数只会在用户事件发生时被调用，因此没有其他调用者。因此，我们实际上不需要为其命名，可以创建一个`匿名`函数——也称为`λ函数`。Vala 的λ函数的通用语法是 `( 参数列表 )=> { 实现块 }`。在此函数的实现块中，我们将按钮的标签更改为字符串 `"Thank you"`：

```
window.add( button );
```

在顶级窗口上调用 `add()` 会将一个 GTK+ UI 元素挂接到控件层次结构中：

```
window.show_all();
```

默认情况下，新添加的 UI 元素处于不可见状态。使用 `show_all()` 方法，可以确保新添加的 `button` 变为可见：

```
Gtk.main();
```

`Gtk` 命名空间中的 `main()` 函数是一种便捷方式，用于创建新的`主循环`并开始处理事件。此函数只有在主循环退出（例如，通过调用 `main_quit()`，见上文）后才会返回：

```
return 0;
```

这将返回代码 `0`（成功）给调用它的 shell。

至此，我们完成了对您第一个用 Vala 编写的 GTK+程序的讨论。恭喜你坚持到了这里！事件驱动的 UI 应用程序是一个庞大的主题，也是使用 Vala 的主要原因之一——我们将在第 7 章中进一步介绍。

最后说一下命名空间：您已经看到，我们必须使用前缀 `Gtk` 来完全限定地引用 `Gtk` 命名空间中的每个实体。如果你不想这样做，可以考虑使用 `using` 指令：

```
using Gtk;
```

通过这条语句，我们指示 Vala 将 `Gtk` 命名空间中的所有声明“导入”到全局命名空间中，这样我们就可以在不加前缀的情况下使用它们。是否这样做主要取决于你的编程风格。显然，这样能为你节省一些打字工作；但你也失去了辨别某个元素来自哪个命名空间的能力。抵制使用 `using` 还有助于防止符号歧义错误，例如 `GLib.Menu` 和 `Gtk.Menu` 之间的冲突。另一方面，在每个文件顶部放置多条 `using` 指令可能有助于快速浏览正在使用哪些外部库。

## 总结

我们展示了必学“Hello World”程序的三种变体。在第一个变体中，你看到了函数定义并学习了如何处理变量。第二个变体介绍了类声明，并解释了如何实例化该类的对象。最后一个变体展示了如何使用 GTK+外部库以交互式 UI 方式创建“Hello World”。

脚注 1   2   3   4   5   6   7