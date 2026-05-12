# 使用 GTK+ 进行 UI 编程

> *没有什么比光速更快，坏消息可能是个例外，它遵循自己特殊的法则。*
>
> —道格拉斯·亚当斯，《银河系漫游指南》

本章讨论如何使用 GTK+ 3.0 用 Vala 进行 UI 编程。在介绍了事件驱动系统的基本原理之后（UI 编程是其主要应用之一），我们将展示一个结合了前面几章所学多个方面（例如网络传输和 JSON 解析）的应用程序。

## 事件驱动系统

*事件驱动系统* 是一种系统，其中诸如状态变化之类的事件会触发一个计算单元（例如一个函数）。每个事件驱动系统的核心是一个*事件循环*，它监听来自各种来源（鼠标移动、点击、键盘输入、网络、定时器等）的事件。系统围绕这样一个理念设计：*感兴趣的各方*（即：计算单元）可以订阅特定事件，并在匹配的事件被触发时得到通知（即：运行）。

事件驱动系统是处理用户交互的首选方式。一个*用户界面库*（也称为 *UI 工具包*），例如 GTK+，实现了一个带有事件循环和管理图形实体（如标签、按钮、列表、文本编辑字段等）设施的事件驱动系统。

每个现代专有图形操作系统平台（如 Microsoft Windows 或 Apple macOS）都附带自己的*原生* UI 工具包。类 UNIX 系统起源于命令行是唯一用户交互手段的时代；因此对于这些系统，并没有所谓的原生 UI 工具包。

多年来，为开放（和封闭）系统编写了许多相互竞争的工具包；其中一些可用于多个平台，从而支持*跨平台*开发——值得注意的包括：

- [Qt](https://www.qt.io/)
- [FLTK](http://www.fltk.org/)
- [wxWidgets](https://www.wxwidgets.org)
- [JUCE](https://www.juce.com/)，以及最后但同样重要的，
- [GTK+](http://www.gtk.org/)

虽然所有 UI 工具包都有一种原生编程语言来开发图形应用程序（当然，这是用来编写工具包本身的语言），但许多工具包也支持其他语言的绑定。

## GTK+

GTK+ 最初是在 20 世纪 90 年代中期开发的，作为 *GNU 图像处理程序* *(GIMP)* 的一部分。它用 C 语言编写，并最终移植到其他平台。它主要用于 GNOME 项目。

GTK+ 是一个功能丰富的工具包，包含全面的小部件集合，允许编写各种简单和复杂的桌面应用程序。在本章中，我们将展示一个小型（但不简单）的示例应用程序，它使用了前面章节中介绍的许多技术。

## 示例：流媒体电台客户端

### 概述

这个应用程序将被称为 "NetRadio"——一个用于互联网的流媒体电台客户端。NetRadio 将允许用户浏览由 JSON Web 服务提供的一组电台和流派。当选择一个电台时，将打开与该电台的连接，并且可以听到音频。

### 用户界面

在考虑*如何*构建之前，最好先思考*构建什么*——尤其是在开发 UI 应用程序时。在实现用户界面之前，绘制一些（自然是静态的）*模型图*很有用，这些模型图展示了应用程序在不同状态下的各个部分，然后推导出一组*用户故事*——反之亦然。

让我们从 NetRadio 的一些用户故事开始：

1.  用户希望浏览可用的电台流派。
2.  用户希望浏览属于所选流派的电台。
3.  用户希望“收听”一个电台。
4.  用户希望暂停和恢复当前播放的电台。

基于这些故事，我们决定用户界面应该有三个区域，分别用于*导航*、*内容*和*操作*：

- **导航**：这应该解释我们当前在内容区域看到的内容，并提供一种“返回”上一级的方法。
- **内容**：这应该包含可供选择的事物列表，可以是流派或电台。
- **操作**：这应该允许对选定的电台执行操作。

以下是 NetRadio 的草图（图 6-1）。

![../images/487875_1_En_6_Chapter/487875_1_En_6_Fig1_HTML.jpg](img/487875_1_En_6_Fig1_HTML.jpg)

**图 6-1** NetRadio UI 草图

由于用户应该能够浏览流派列表，我们需要考虑如何表示一个流派。大多数流派都有标题和描述；因此我们采用两行文本。

点击一个流派时，应该显示属于该流派的电台列表。为简单起见，我们重用相同的视觉表示，只是使用不同的标签。标题将从电台名称派生，副标题将是配套网站的地址。

为了激发你的兴趣，这里有一些我们即将构建的最终应用程序的屏幕截图（图 6-2）。

![../images/487875_1_En_6_Chapter/487875_1_En_6_Fig2_HTML.jpg](img/487875_1_En_6_Fig2_HTML.jpg)

**图 6-2** NetRadio UI 屏幕截图



### 架构设计

虽然我们的目标是一个相对较小的程序，但最好还是将功能分解为一组职责明确的类。对于具有图形用户界面的应用程序，一个非常著名的架构模式是 [模型-视图-控制器 (MVC)](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)。它将类分为三类：*模型类*、*视图类*和*控制器类*：

*   **模型类**：包含数据，也就是表示我们的音乐流派和电台。
*   **视图类**：处理数据的可视化表示，例如标签和按钮。
*   **控制器类**：处理应用程序各部分之间的导航（即用户事件）以及数据流。

虽然 MVC 模式并未普遍指导 GTK+ 的开发，但我们仍然希望在此基础上构建我们的应用程序结构。

以下是我们要介绍的所有 `NetRadio` 类的概览（图 6-3）。

![../images/487875_1_En_6_Chapter/487875_1_En_6_Fig3_HTML.jpg](img/487875_1_En_6_Fig3_HTML.jpg)

图 6-3

NetRadio 类

## 模型类

由于大部分数据是从电台目录网络服务下载的，我们可以通过查看 JSON 响应来推导出模型类。为此，我建议使用命令行 HTTP 传输应用程序，例如 `wget`、`curl` 或 `http`。

让我们看一下音乐流派的 JSON 格式：

```
1   $ http https://wellenreiter.vanille.de/netradio/genres

3   [
4       {
5           "count": 150,
6           "haschildren": true,
7           "id": 1,
8           "name": "Alternative",
9           "parentid": 0
10       },
11       {
12           "count": 5583,
13           "haschildren": true,
14           "id": 24,
15           "name": "Blues",
16           "parentid": 0
17       },
18       {
19           "count": 1386,
20           "haschildren": true,
21           "id": 32,
22           "name": "Classical",
23           "parentid": 0
24       },
25       {
26           "count": 2145,
27           "haschildren": true,
28           "id": 44,
29           "name": "Country",
30           "parentid": 0
31       },
32       {
33           "count": 102,
34           "haschildren": true,
35           "id": 212,
36           "name": "Decades",
37           "parentid": 0
38       },

40       . . . . . . . .
41   ]
```

以下是一个收集流派 ID 为 `1` 的“Alternative”流派电台的示例：

```
1   $ http https://wellenreiter.vanille.de/netradio/genres/1

3   [
4       {
5           "br": 128,
6           "ct": "Denis Ramniceanu - Petrece Romaneste - FMRadioManele.Ro",
7           "genre": "International",
8           "genre2": "Top 40",
9           "genre3": "Oldies",
10           "genre4": "Indie Rock",
11           "id": 1454276,
12           "lc": 1650,
13           "logo": "http://i.radionomy.com/document/radios/9/934a/934a38ef
-f874-4be2-bf1d-456962f053f4.png",
14           "ml": 4700,
15           "mt": "audio/mpeg",
16           "name": "Radio Manele Romania wWw.FMRadioManele.Ro"
17       },
18       {
19           "br": 192,
20           "ct": "PIONEER REC - REC006 [7F5]",
21           "genre": "Hardcore",
22           "id": 1638033,
23           "lc": 1218,
24           "ml": 6000,
25           "mt": "audio/mpeg",
26           "name": "Pure Radio Holland - Hardcore Channel (192 kbps)"
27       },
28       {
29           "br": 64,
30           "ct": "Club 8 - You Could Be Anybody",
31           "genre": "Misc",
32           "genre2": "Easy Listening",
33           "genre3": "Electronic",
34           "genre4": "Pop",
35           "genre5": "Indie Pop",
36           "id": 1264969,
37           "lc": 440,
38           "logo": "http://i.radionomy.com/document/radios/b/b2c5/b2c582af-0cc8-418c-bc25-cea5e86c780a.png",
39           "ml": 1200,
40           "mt": "audio/aacp",
41           "name": "Soundstorm-radio.com Relax Radio - Electronic Pop Indie World"
42       },
43       {
44           "br": 128,
45           "genre": "Rock",
46           "genre2": "Electronic",
47           "genre3": "Drum and Bass",
48           "genre4": "Indie Rock",
49           "genre5": "Experimental",
50           "id": 1693740,
51           "lc": 361,
52           "logo": "http://i.radionomy.com/document/radios/f/f8fd/f8fd8583-65f5-41a0-938b-131361b0db1e.png",
53           "ml": 500,
54           "mt": "audio/mpeg",
55           "name": "Radio Kampus 97,1 FM"
56       },
57       . . . . . . .
58   ]
```

为了获取电台的实际流媒体 URL，我们需要进行以下调用：

```
1   $ http https://wellenreiter.vanille.de/netradio/stations/1693740

3   {
4       "url": "http://193.0.98.66:8005"
5   }
```

分析这些响应后，很明显，我们可以通过定义两个模型类 `GenreModel` 和 `StationModel` 来建模最重要的属性：

*   `GenreModel` 封装一个音乐流派，例如“Country”。
*   `StationModel` 表示一个电台，例如“Radio Kampus 97,1 FM”。

所有这些看起来都非常相似；因此我们仅在此展示 `GenreModel`：

```
1   public class GenreModel : Object
2   {
3       public int id { get; private set; }
4       public string title { get; private set; }
5       public string description { get; private set; }
6   }
```

`GenreModel` 有三个重要字段，我们将其建模为只读自动属性（注意私有 `set`）：^(²⁹)

1.  一个整数标识 `id`（用于查询属于特定流派的电台）
2.  一个字符串 `title` 文本
3.  一个字符串 `description` 文本

由于这些模型类主要用于保存（由 JSON 提供的）数据，通常我们只需要一个构造函数，该构造函数接收一个 `Json.Object` 并初始化实例：

```
1   public GenreModel.fromJsonObject( Json.Object json )
2   {
3       this.id = (int) json.get_int_member( "id" );
4       this.title = json.get_string_member( "name" );
5       var count = json.get_int_member( "count" );
6       this.description = @"$count stations in genre";
7   }
```

在构造函数 `fromJsonObject()` 中，我们从 `Json.Object` 中取出值，并将它们赋值给支持类属性的变量。

## 视图类

对于这个例子，我们只需要两个视图类：`FontAwesomeButton` 和 `MainWindow`：

*   `FontAwesomeButton` 是一个派生自标准 GTK+ `Button` 类的特殊按钮。它使用出色的 [FontAwesome](http://www.fontawesome.org/) 图标集来渲染图标。



### 控件布局与自定义控件

### `MainWindow` 概述

`MainWindow` 包含构成布局的各类控件。它负责设置内容、处理用户输入，并协调与控制器类之间的数据流。

### 自定义控件：`FontAwesomeButton`

我们以 `FontAwesomeButton` 为例，简要说明自定义控件的实现：

```vala
1   class FontAwesomeButton : Gtk.Button
2   {
3       private string _icon;
4       private uint _size;
5   
6       public FontAwesomeButton( uint size, string icon )
7       {
8           Object( label: "dummy" );
9           _size = size;
10          this.icon = icon;
11      }
12  }
```

默认构造函数接收一个 `size` 参数和一个 `icon` 字符串。FontAwesome 附带了一种 TrueType 字体，其中每个单独的字形都映射到字符。我们需要确保系统已安装 `FontAwesome.ttf`，这样就不必集成所有可能显示的独立图标文件。我们通过使用通用的 `GLib.Object` 类来链接到父类构造函数，该类允许我们通过一次调用初始化任意数量的属性。在构造函数中，我们调用了 `icon` 属性的 setter，它执行实际工作：

```vala
1   public string icon
2   {
3       get
4       {
5            return _icon;
6       }
7       set
8       {
9            var label = (Gtk.Label) get_child();
10           var markup = @"$value";
11           label.set_markup( markup );
12      }
13  }
```

getter 直接返回支持该属性的私有变量。setter 获取 `Gtk.Button` 的唯一子控件的引用，即 `Gtk.Label`——这是一个同时支持纯文本和（有限形式的）HTML/CSS 标记的标签。

渲染所需字形的最简单方法是构造一个 HTML 字符串，如下所示：

```
1  &#61523;
```

使用 `set_markup()` 设置该字符串将显示一个指向左的 V 形符号（`<`）。

### 主窗口类

现在我们来讨论本例中最大的类。对于主窗口的控件设置和输入/输出逻辑，我们自定义的视图类 `MainWindow` 派生自 `Gtk.ApplicationWindow`，后者是隶属于配套 `Gtk.Application` 对象的顶级窗口的基类：

```vala
1   class MainWindow : Gtk.ApplicationWindow
2   {
3       private Gtk.Box _box;                    // 控件
4       private Gtk.HeaderBar _headerBar;
5       private Gtk.Button _backButton;
6       private Gtk.ScrolledWindow _scrolledWindow;
7       private Gtk.TreeView _treeView;
8       private Gtk.ActionBar _actionBar;
9       private Gtk.Label _infoLabel;
10      private FontAwesomeButton _playButton;
11  
12      private PlayerController _controller;    // 控制器
13  
14      private GenreModel[]? _genres;           // 模型
15      private GenreModel? _genre;
16      private StationModel[]? _stations;
17      private StationModel _station;
18  
19      private bool initialSelectionHack;       // 杂项
20  }
```

我们创建了必要的成员变量来持有控件、控制器类和模型类的引用。

构造函数相当庞大，因为它要完成所有初始化设置工作：

```vala
1   public MainWindow( Gtk.Application app, string title )
2   {
3       Object( application: app, title: title );
4   
5       _box = new Gtk.Box( Gtk.Orientation.VERTICAL, 0 );
6       _box.homogeneous = false;
7       add( _box );
8   
9       _headerBar = new Gtk.HeaderBar();
10      _box.pack_start( _headerBar, false, false );
11  
12      _backButton = new FontAwesomeButton( 18, "&#61523;" );
13      _backButton.clicked.connect( onBackButtonClicked );
14      _headerBar.pack_start( _backButton );
15  
16      _scrolledWindow = new Gtk.ScrolledWindow( null, null );
17      _box.pack_start( _scrolledWindow, true, true );
18  
19      _treeView = new Gtk.TreeView();
20      _treeView.set_grid_lines( Gtk.TreeViewGridLines.HORIZONTAL );
21      _treeView.activate_on_single_click = true;
22      _treeView.get_selection().changed.connect(onTreeViewSelectionChanged );
23  
24      var cell = new Gtk.CellRendererText();
25      cell.set_padding( 4, 10 );
26      _treeView.insert_column_with_attributes(
27           -1, "名称与描述", cell, "markup", 0 );
28      _scrolledWindow.add( _treeView );
29  
30      _actionBar = new Gtk.ActionBar();
31      _box.pack_start( _actionBar, false, false );
32  
33      _infoLabel = new Gtk.Label( "" );
34      _actionBar.set_center_widget( _infoLabel );
35      _playButton = new FontAwesomeButton( 18, "&#61515;" );
36      _playButton.clicked.connect( onPlayButtonClicked );
37      _actionBar.pack_end( _playButton );
38  
39      _controller = new PlayerController();
40      _controller.didUpdateGenres.connect( onControllerDidUpdateGenres );
41      _controller.didUpdateStations.connect( onControllerDidUpdateStations );
42      _controller.didUpdatePlayerState.connect( onControllerDidUpdatePlayerState );
43  
44      _controller.loadPrimaryCategories();
45  }
```

不过别担心，我们现在将逐段讨论这段代码：

```vala
1   public MainWindow( Gtk.Application app, string title )
2   {
3       Object( application: app, title: title );
```

构造函数接收两个参数：应用类的引用和窗口标题。窗口标题并非由 GTK+ 显示，而是提供给平台的窗口管理器（并非所有平台都会遵循此设置）。同样，我们使用通用的 `GLib.Object` 构造函数来初始化父类的必要属性：

```vala
1   _box = new Gtk.Box( Gtk.Orientation.VERTICAL, 0 );
2   _box.homogeneous = false;
3   add( _box );
```

如前所述，GTK+ 将其布局处理为包含在顶级窗口中的控件层次结构。该布局的一个主要概念是容器控件（以 `Gtk.Container` 类表示），它作为其他控件的容器。用于简单布局的容器是 `Gtk.Box`，它将其子控件水平或垂直排列。我们此处采用垂直布局，因此提供了 `Gtk.Orientation.VERTICAL`。第二个参数是子控件之间的额外边距（以像素为单位的图形内边距）。

`Gtk.Box` 使用若干提示来确定其子控件的大小。由于我们选择了垂直布局，所有子控件都将具有容器控件的完整宽度。我们不希望所有子控件具有相同的高度（内容区域应比其他区域占用更多空间），因此我们将 `homogeneous` 设置为 `false`。

`Gtk.ApplicationWindow` 派生自 `Gtk.Bin`，后者是一种特殊的 `Gtk.Container`，只能容纳一个子控件。我们刚刚创建的 `_box` 将成为 `MainWindow` 的唯一子控件。`add()` 方法来自 `Gtk.Container`，用于向容器添加子控件：

```vala
1   _headerBar = new Gtk.HeaderBar();
2   _box.pack_start( _headerBar, false, false );
3   
4   _backButton = new FontAwesomeButton( 18, "&#61523;" );
5   _backButton.clicked.connect( onBackButtonClicked );
6   _headerBar.pack_start( _backButton );
```

在导航区域，我们希望显示标题和副标题。使用 `Gtk.HeaderBar` 可以轻松实现这一点，它支持在居中显示的标题和副标题之前（`pack_start()`）和/或之后（`pack_end()`）放置多个控件。我们创建一个标题栏实例并存储在 `_headerBar` 中，然后将其添加到 `_box` 容器：来自 `Gtk.Box` 的 `pack_start()` 接收三个参数：

1. 要添加的子控件
2. 是否有额外空间时进行扩展
3. 是将额外空间分配给控件内容，还是用于内边距



为了在我们的应用中实现“向后”导航（即，从电台列表返回流派列表），我们在 `Gtk.HeaderBar` 中添加了一个专用按钮。该按钮是前述 `FontAwesomeButton`（继承自 `Gtk.Button` 的自定义控件）的一个实例。所有 GTK+ 按钮都具备 `clicked` 信号，当用户与按钮交互时（通过鼠标点击、触摸板轻点，或当控件获得键盘输入焦点时使用键盘），该信号会被触发。我们将此信号连接到辅助函数 `onBackButtonClicked()`，稍后将对此函数进行讨论：

```
1   _scrolledWindow = new Gtk.ScrolledWindow( null, null );
2   _box.pack_start( _scrolledWindow, true, true );
3   _treeView = new Gtk.TreeView();
4   _scrolledWindow.add( _treeView );
```

布局的核心部分是流派列表或电台列表。`Gtk.TreeView` 是用于显示列表（和树形结构）的合适控件。该控件会根据其内容自动调整大小，这可能是不可取的，因为顶层窗口的大小通常应由用户决定。针对此类情况，GTK+ 提供了 `Gtk.ScrolledWindow`，它仅显示其子控件的一部分。用户可以通过上下和/或左右滚动来选择可见部分。由于滚动窗口应占据其父控件 `Gtk.Box` 的所有额外可用空间，这次我们在调用 `pack_start()` 时提供了 `true` 作为参数：

```
1   _treeView.set_grid_lines( Gtk.TreeViewGridLines.HORIZONTAL );
2  _treeView.activate_on_single_click = true;
3   _treeView.get_selection().changed.connect( onTreeViewSelectionChanged );
4   var cell = new Gtk.CellRendererText();
5   cell.set_padding( 4, 10 );
6   _treeView.insert_column_with_attributes(
7       -1,
8       "名称与描述",
9       cell,
10       "markup",
11       0 );
```

在这里，我们对 `Gtk.TreeView` 进行配置：首先，启用水平网格线，然后激活单击模式。为了在选项发生变化时获得通知，我们将 `onTreeViewSelectionChanged()` 方法 `connect` 到 `Gtk.TreeSelection` 的 `changed` 信号。每当用户调整选择时，我们的方法就会被执行。

如前所述，MVC 架构模式并未普遍指导 GTK+ 开发——然而，`Gtk.TreeView` 是一个显著的例外，因为它包含了不同类型的*存储模型*（模型类）和*单元格渲染器*（视图类），可用于显示结构化数据。内容以行和列的形式提供。每一列都可以有一个专用的单元格渲染器。这可以让你轻松地在第一列显示图片、第二列显示文本、第三列显示复选框，等等。

在我们的案例中，无论对于流派还是电台，我们只需要一个包含文本的列。因此，我们创建一个 `Gtk.CellRendererText` 的实例，添加内边距让文本有些呼吸空间，然后通过调用 `insert_column_with_attributes()` 创建一个列：

```
1   _actionBar = new Gtk.ActionBar();
2   _box.pack_start( _actionBar, false, false );

4   _infoLabel = new Gtk.Label( "" );
5   _actionBar.set_center_widget( _infoLabel );
6   _playButton = new FontAwesomeButton( 18, "&#61515;" );
7   _playButton.clicked.connect( onPlayButtonClicked );
8   _actionBar.pack_end( _playButton );
```

最后，我们配置布局的底部部分。这部分应承载一个状态文本和一个用于播放/暂停当前电台的按钮。`Gtk.ActionBar` 是一个布局控件，可承载多个子控件（类似于水平方向的 `Gtk.Box`），但也指定了一个可选的*居中*控件，该控件位于中间位置并获取所有剩余的额外空间。

我们实例化此对象，并通过 `pack_start()` 将其添加到主 `Gtk.Box`。对于状态文本，我们创建一个简单的 `Gtk.Label` 并将其设置为操作栏的居中控件。此外，我们构建另一个 `FontAwesomeButton`，将其 `clicked` 信号 `connect` 到另一个回调函数，并使用 `pack_end()` 将其添加到操作栏的右侧：

```
1       _controller = new PlayerController();
2       _controller.didUpdateGenres.connect( onControllerDidUpdateGenres );
3       _controller.didUpdateStations.connect( onControllerDidUpdateStations );
4       _controller.didUpdatePlayerState.connect( onControllerDidUpdatePlayerState );

6       _controller.loadPrimaryCategories();
7   }
```

完成所有 UI 设置后，我们需要一个 `PlayerController`（详见后续讨论），它将负责管理网络电台的实际播放。每当 `PlayerController` 加载了一组新的流派或电台时，它会分别发出 `didUpdateGenres` 或 `didUpdateStations` 信号。我们 `connect` 到这些信号。

你可能会疑惑：“直接在调用 `loadPrimaryCategories()` 时返回流派列表不是更简单吗？” 这是因为我们偏好异步通信风格：加载类别会触发网络调用，可能需要一些时间才能响应。我们不想在此时间段内阻塞构造函数。GTK+ 的所有工作都在事件循环中完成，而事件循环仅在构造函数返回*之后*才会运行。如果我们在构造函数期间阻塞，那么在网络调用完成之前，应用程序窗口既不可见，也无法响应用户事件。

我们仍需讨论 `MainWindow` 类中的信号处理程序和一些辅助方法。我们将大体上按照用户的应用逻辑流程进行说明。构造函数中的最后一个操作是调用控制器的 `loadPrimaryCategories()`。稍后我们将讨论其内部工作原理，但现在我们假设该方法已完成工作，随后发出 `didUpdateGenres` 信号，这导致了 `onControllerDidUpdateGenres` 被调用：

```
1   private void onControllerDidUpdateGenres( GenreModel[] genres )
2   {
3       _genres = genres;
4       _stations = null;
5       updateUI();
6   }
```

我们将接收到的流派保存在私有成员变量中，将电台标记为 `null`，并调用辅助方法 `updateUI`：

```
1   private void updateUI()
2   {
3       updateHeader();
4       updateList();
5       updateActionBar();
6   }
```

这又会依次调用三个辅助方法，分别更新导航区域、内容区域和操作区域：

```
1   private void updateHeader()
2   {
3       if ( _genre != null )
4       {
5           _headerBar.title = _genre.title;
6           _headerBar.subtitle = _genre.description;
7           _backButton.sensitive = true;
8       }
9       else
10       {
11           _headerBar.title = "所有流派";
12           _headerBar.subtitle = null;
13           _backButton.sensitive = false;
14       }
15   }
```

尽管大多数网络电台词典实际上支持流派树（即，主流派、次级流派，有些流派甚至还有更多层级），但为了简单起见，在本应用中我们只处理主流派和电台。

一旦选中一个流派，成员变量 `_genre` 就会被设置为非 `null` 的值。此时我们可以确定内容区域显示的是电台列表；因此，我们将 `Gtk.HeaderBar` 的标题设置为当前选中流派的 `title`。

但如果 `_genre` 为 `null`，则尚未选择任何流派。这意味着内容区域显示的是主流派列表；因此我们将标题设置为一个固定字符串。只有当可以返回时（即显示电台列表时），`_backButton` 才应该是 `sensitive`（这是 GTK+ 中表示“启用”的术语，即可点击）。

更新内容区域则更为复杂：


```csharp
private void updateList()
{
    var listmodel = new Gtk.ListStore( 1, typeof(string) );
    _treeView.set_model( listmodel );
}
```

如前所述，`Gtk.TreeView` 可以使用存储模型。在此案例中，我们创建了一个包含单个文本列的 `Gtk.ListStore`（因此使用 `string` 类型）。然后，通过 `set_model()` 将该模型设置到控件上：

```csharp
Gtk.TreeIter iter;
if ( _stations == null )
{
    for( int i = 0; i %s\n\n%s".printf( title, subtitle );
        listmodel.set( iter, 0, str );
    }
}
```

如果没有 `_stations`，我们需要显示流派列表：**for** 循环遍历所有流派，并根据流派的 `title` 和 `description` 创建并 `append` 必要的列表模型数据。虽然所有流派都有标题，但有些缺少描述。在这种情况下，重复使用标题可以使列表更美观。

与 `Gtk.Label` 类似，`Gtk.CellRendererText` 不仅支持纯文本，还支持 HTML 标记。我们构建一个类似于以下的标记字符串：

```
1   title\n\n%s
```

这个标记字符串将文本显示为两行，其中 `title` 比 `subtitle` 更大更粗。

由于我们不知道 `title` 和 `description` 的实际内容，它们可能包含会被逐字误解的字符串。为此，我们编写了辅助方法 `markupSanitize()`，它会扫描字符串并返回一个兼容 HTML 的版本。^(³⁰)

构建的字符串随后通过 `set()` 设置为列表模型的行数据：

```csharp
else
{
     for( int i = 0; i %s\n\n%s".printf( title, subtitle );
         listmodel.set( iter, 0, str );
     }
}
```

**else** 分支在我们需要显示电台列表而非流派列表时执行。这与流派情况非常相似：我们遍历 `_stations`，并使用电台的 `name` 和 `website` 构建标记字符串。

接下来，我们将更新操作区域，特别是文本标签和播放/暂停按钮：

```csharp
private void updateActionBar()
{
    string stateString = "";

    switch ( _controller.state )
    {
        case Gst.PlayerState.STOPPED:
            stateString = "已停止";
            _playButton.icon = "";
            _playButton.set_sensitive( false );
            break;

        case Gst.PlayerState.BUFFERING:
            stateString = "缓冲中...";
            _playButton.icon = "&#61712;";
            _playButton.set_sensitive( false );
            break;

        case Gst.PlayerState.PAUSED:
            stateString = "已暂停";
            _playButton.icon = "&#61515;";
            _playButton.set_sensitive( true );
            break;

        case Gst.PlayerState.PLAYING:
            stateString = "播放中";
            _playButton.icon = "&#61516;";
            _playButton.set_sensitive( true );
            break;
    }

    var str = @"$stateString";
    _infoLabel.set_markup( str );
}
```

播放状态可以通过检查 `PlayerController` 实例的 `state` 属性获得。它告诉我们标签中显示什么、播放/暂停按钮的图标是什么，以及该按钮是否应启用。

到此，`updateUI()` 辅助方法的讨论结束。接下来，我们将查看事件处理器，即那些已 `connect` 到 `signal` 的方法：

```csharp
private void onTreeViewSelectionChanged()
{
    Gtk.TreeModel model;
    var paths = _treeView.get_selection().get_selected_rows( out model );
    if ( paths.length() == 0 )
    {
        return;
    }
    Gtk.TreePath path = paths.first().data;
    int[] indices = path.get_indices();
    var rowIndex = indices[0];

    if ( _genre == null )
    {
         _genre = _genres[rowIndex];
         _controller.loadStationsForGenre( _genre );
    }
    else // 电台已加载
    {
         _station = _stations[rowIndex];
         _controller.playStation( _station );
    }
}
```

当用户在列表控件 `Gtk.TreeView` 中选择一行时，会调用 `onTreeViewSelectionChanged()` 方法。由于该控件支持多选，我们首先必须收集所选行的列表。如果没有选中行，我们提前 **return**。

第一个 `Gtk.TreePath` 包含第一个（在此案例中也是唯一的）选中行的索引。要根据此 `rowIndex` 推导出实际选中的流派或电台，我们需要区分显示流派列表与显示电台列表：如果还没有选中的 `_genre`，则当前显示的是流派列表。我们将 `_genre` 设置为选中的流派，并调用控制器上的 `loadStationsForGenre()` 方法来加载属于该流派的电台。在另一种情况下，我们通过调用 `playStation()` 指示控制器播放选中的电台：

```csharp
private void onBackButtonClicked()
{
    _genre = null;
    _stations = null;
    updateUI();
}
```

如果点击返回按钮，事件处理器 `onBackButtonClicked()` 会被调用。这只有在内容区域显示电台列表时才会发生，即主要流派已经加载完毕。为了让流派列表重新出现，我们只需要清除选中的 `_genre`，将 `_stations` 设置为 **null**，然后再次调用 `updateUI()`：

```csharp
private void onPlayButtonClicked()
{
    _controller.togglePlayPause();
}
```

当播放/暂停按钮被点击时，事件处理器 `onPlayButtonClicked()` 会被调用。在这种情况下，我们调用控制器的 `togglePlayPause()`（这将导致状态改变，最终使按钮图标相应调整）：

```csharp
private void onPlayerStateChanged()
{
    updateActionBar();
}
```

最后但同样重要的是，当播放器控制器的状态改变时，`onPlayerStateChanged()` 方法会被调用。这对导航区域或内容区域没有影响，因此我们只需通过调用 `updateActionBar()` 来更新操作区域。

## 控制器类

本项目的控制器类是 `PlayerController` 和 `DirectoryClient`：

*   `PlayerController` 包含 `MainWindow` 的"业务逻辑"，并提供加载流派、加载电台和播放电台的 API。
*   `DirectoryClient` 处理与互联网电台目录 Web 服务的实际通信，并将 JSON 响应转换为我们模型类。

让我们从 `PlayerController` 开始：

```csharp
class PlayerController : Object
{
    private Gst.Player _player;
    private Gst.PlayerState _state;
    private DirectoryClient _directoryClient;
```

我们将 `PlayerController` 派生自 `GLib.Object`，因为我们想要使用信号和属性。为了播放音频流，该类持有两个成员变量 `_player` 和 `_state`：

*   `Gst.Player` 是多媒体框架 `gstreamer`^(³¹) 中的一个类。它封装了处理互联网电台流和音频硬件的所有底层细节。
*   `Gst.PlayerState` 是一个 `enum` 枚举，表示音频流引擎的不同状态，最值得注意的是 `BUFFERING`、`PLAYING` 和 `PAUSED`。

成员变量 `_directoryClient` 持有对 `DirectoryClient` 的引用，后者处理与互联网电台目录 Web 服务的通信：

```csharp
public signal void didUpdateGenres( GenreModel[] genres );
public signal void didUpdateStations( StationModel[] stations );
public signal void didUpdatePlayerState();
```

我们声明了三个信号：

1.  `didUpdateGenres`，当（可能耗时的）流派数据传输完成时发出。


2.  `didUpdateStations`，在电台数据传输完成时触发

3.  `didUpdatePlayerState`，在播放状态发生改变时触发

```
1   public Gst.PlayerState state {
2       get {
3           return _state;
4           }
5      }
```

由于某种原因，`Gst.Player` 并不包含一个用于保存自身状态的属性。因此，我们必须每当从 `GstPlayer` 接收到状态变更通知时，就保存这个状态。为了取悦我们的 API 使用者，我们为他们提供了这样一个属性。因为 `state` 是严格的只读属性，我们只需要提供一个 getter 方法。

至此，我们对成员变量、信号和属性的讨论就结束了。接下来让我们看看构造函数：

```
1   public PlayerController()
2   {
3       _player = new Gst.Player( null, null );
4       _player.volume = 0.5;
5       _player.state_changed.connect( onPlayerStateChanged );

7       _directoryClient = new DirectoryClient();
8   }
```

在构造函数中，我们创建了一个新的 `Gst.Player` 实例，并将 `volume`（音量）调低了一些。我们想要监听一个信号，即 `state_changed`，该信号在（内部）流播放状态改变时触发。我们还构造了一个 `DirectoryClient` 的实例。

为了转发关于流播放状态变更的信息，信号处理器 `onPlayerStateChanged()` 是按照如下方式创建的：

```
1   public void onPlayerStateChanged( Gst.PlayerState state )
2   {
3       _state = state;
4       didUpdatePlayerState();
5   }
```

我们将状态保存到成员变量中，并触发我们的信号 `didUpdatePlayerState()`，这样感兴趣的相关方就会收到通知。

现在，我们来讨论 `PlayerController` 的公开 API。我们提供了以下四个方法：

1.  `loadPrimaryCategories()`，用于加载主要类别
2.  `loadStationsForGenre()`，用于加载属于某个类别的电台
3.  `playStation()`，用于从一个电台流式传输音频
4.  `togglePlayPause()`，用于暂停和恢复音频流的播放

为了正确实现前两个方法，我们需要在这里引入一个新的 Vala 特性：

**异步方法**：异步方法是一种可以在“某个”点暂停执行，将控制权交还给事件循环，之后再从暂停处恢复执行的方法。这在编写处理网络操作的代码时特别有用——这些操作通常需要等待响应，否则会阻塞主循环在此期间处理更多事件。

在 Vala 中，使用 `async` 关键字声明异步方法：

```
1   public int async thisIsAnAsynchronousMethod( int someParam )
2   {
3       return someParam;
4   }
```

在异步方法内部，使用 `yield` 关键字来指定一个暂停点，和/或调用另一个异步方法。在我们的例子中，我们使用了后一种情况，因为 `DirectoryClient` 也将具备异步方法：

```
1   public async void loadPrimaryCategories()
2   {
3       var genres = yield _directoryClient.loadGenres();
4       if ( genres != null )
5       {
6           print( @"Received $(genres.length) genres\n" );
7           didUpdateGenres( genres );
8       }
9       else
10       {
11           warning( @"Could not get genres" );
12       }
13   }
```

`loadPrimaryCategories()` 将大部分工作委托给了 `DirectoryClient`，并调用其对应的 API。由于这是另一个异步方法，我们在这里使用了 `yield`。如果返回值是一个非空的 `GenreModel` 对象数组，我们会触发 `didUpdateGenres` 信号以通知订阅者：

```
1   public async void loadStationsForGenre( GenreModel genre )
2   {
3       var stations = yield _directoryClient.loadStations( genre );
4       if ( stations != null )
5       {
6           print( @"Received $(stations.length) stations\n" );
7           didUpdateStations( stations );
8       }
9       else
10       {
11           warning( @"Could not get stations" );
12       }
13   }
```

与前面的代码类似，`loadStationsForGenre()` 将工作委托给 `DirectoryClient`，并调用相应的（异步）API。如果结果是一个非空的 `StationModel` 对象数组，我们会触发信号 `didUpdateStations` 以通知事件监听器：

```
1   public async void playStation( StationModel station )
2   {
3       _player.stop();
4       var url = yield _directoryClient.loadUrlForStation( station );
5       _player.uri = url;
6       print( @"Player URI now $url\n" );
7       _player.play();
8   }
```

`playStation()` 首先停止当前正在播放的电台，使用 `DirectoryClient` 从 `StationModel` 加载流媒体 `url`，将其设置为 `Gst.Player` 上的 `uri` 属性，最后调用 `play()` 开始播放：

```
1   public void togglePlayPause()
2   {
3       switch ( _state )
4       {
5           case Gst.PlayerState.STOPPED:
6               break;

8           case Gst.PlayerState.BUFFERING:
9               break;

11           case Gst.PlayerState.PAUSED:
12               _player.play();
13               break;

15           case Gst.PlayerState.PLAYING:
16               _player.pause();
17               break;

19           default:
20               break;
21       }
22   }
```

方法 `togglePlayPause()` 是一种暂停和恢复音频流播放的便捷方式。它根据当前的 `_state`，调用 `Gst.Player` 的 `play()` 或 `pause()` 方法。

最后一个要讨论的类是控制器类 `DirectoryClient`，它负责网络通信：

```
1   const string PrefixURL = "https://wellenreiter.vanille.de/netradio";
2   const string GetPrimaryCategoriesURL = PrefixURL + "/genres";
3   const string GetStationsForGenreURL = PrefixURL + "/genres/%u";
4   const string GetStationURL = PrefixURL + "/stations/%u";
```

首先，我们定义了必要的网络服务 URL。对于这个服务，前缀始终是 [`https://wellenreiter.vanille.de/netradio`](https://wellenreiter.vanille.de/netradio)。获取主要类别的路径是 `/genres`，而获取某个类别电台的路径是 `/genres/<genre-id>`：

```
1   delegate void StringCompletionHandler( uint statusCode, Json.Node rootNode );
```

这声明了一个回调方法，我们将其用于一个内部辅助方法，该方法返回一个 HTTP 状态码和一个 `Json.Node`：

```
1   public class DirectoryClient : Object
2   {
3       private Soup.Session _session;

5       public DirectoryClient()
6       {
7           _session = new Soup.Session();
8       }
9   }
```

对于网络传输，我们将再次使用 `libsoup`（参见第 5 章）。我们声明一个 `Soup.Session` 作为成员变量，并在构造函数中实例化它。

`DirectoryClient` 的公开 API 由以下三个异步方法组成：

1.  `loadGenres()` 加载类别列表，并将 JSON 响应转换为 `GenreModel` 类数组。
2.  `loadStations()` 加载电台列表，并将 JSON 响应转换为 `StationModel` 类数组。
3.  `loadUrlForStation()` 加载具体电台的 URL。

```
1   public async GenreModel[]? loadGenres()
2   {
3       GenreModel[] result = null;

5       var url = GetPrimaryCategoriesURL;
6       loadJsonForURL( url, ( statusCode, rootNode ) => {

8           if ( statusCode == 200 )
9           {
10               var genres = new GenreModel[] {};
11               var array = rootNode.get_array();
12               for ( uint i = 0; i < array.get_length(); ++i )
13               {
14                   var object = array.get_object_element( i );
15                   var genre = new GenreModel.fromJsonObject( object );
16                   genres += genre;
17               }
18               result = genres;
19           }
20       } );

22       return result;
23   }
```



实际加载操作在辅助方法 `loadJsonForURL` 中完成，我们稍后将详细讨论。该方法调用一个接收两个参数的委托（此处以 lambda 方法直接指定）：一个状态码和一个用于根节点的 `Json.Node`。如果状态码等于 `200`（成功），我们通过遍历 `Json.Array`（并为数组中的每个成员调用构造函数 `GenreModel.fromJsonObject()`）来构建 `GenreModel` 对象数组。

如果传输未成功完成（由非 `200` 的 HTTP 状态码指示），我们返回构建好的数组或 `null`：

```
1   public async StationModel[]? loadStations( GenreModel genre )
2   {
3       StationModel[] result = null;

5       var url = GetStationsForGenreURL.printf( genre.id );
6       loadJsonForURL( url, ( statusCode, rootNode ) => {

8           if ( statusCode == 200 )
9           {
10               var stations = new StationModel[] {};
11               var array = rootNode.get_array();
12               for ( uint i = 0; i < array.get_length(); ++i )
13               {
14                   var object = array.get_object_element( i );
15                   var station = new StationModel.fromJsonObject( object );
16                   stations += station;
17               }
18               result = stations;
19           }

21       } );

23       return result;
24   }
```

加载电台的方法在风格上非常相似，区别在于我们构建的是 `StationModel` 实例数组，而非 `GenreModel` 实例数组。

```
1   public async string? loadUrlForStation( StationModel station )
2   {
3       string result = null;
4       var url = GetStationURL.printf( station.id );
5       loadJsonForURL( url, ( statusCode, rootNode ) => {

7           if ( statusCode == 200 )
8           {
9               var object = rootNode.get_object();
10               result = object.get_string_member( "url" );
11           }

13       } );

15       return result;
16   }
```

加载给定电台的 URL 非常简单，因为我们只需要从 JSON 响应中提取 `url` 字段的值即可。你可能会问，为什么服务不直接返回 URL 而是返回一个完整的对象，但这源于 JSON 规范，其中允许的顶层结构必须是 `OBJECT` 或 `ARRAY`。

现在让我们讨论辅助方法 `loadJsonForURL()`：

```
1   public void loadJsonForURL( string url, StringCompletionHandler block )
2   {
3       var message = new Soup.Message( "GET", url );
4       assert( message != null );
5       _session.send_message( message );
6       print( "GET %s => %u\n%s\n",
7          url,
8          message.status_code,
9          (string) message.response_body.data );
10       var rootnode = Json.from_string( (string) message.response_body. data );
11       block( message.status_code, rootnode    );
12   }
```

基于给定的 `url` 构造了一个 `Soup.Message`。我们发送此消息，然后使用 `Json.from_string()` 将生成的 `response_body` 数据输入 JSON 解析器。接着，我们使用接收到的状态码和生成的 `Json.Node` 根节点来调用委托。

#### 注意

这是一个*阻塞型*网络调用，绝不应在事件驱动的 UI 程序中使用。理想情况下，你应该改用异步的 `libsoup` API；不过当我使用 Vala 0.44 和 `libsoup` 2.66.2 实现时，这导致了崩溃。

最后，让我们看看应用程序类 `NetRadio`，它包含在文件 `netRadio.vala` 中，以及 POSIX 标准的 `main()` 函数：

```
1   class NetRadio : Gtk.Application
2   {
3       public NetRadio()
4       {
5           Object( application_id: "de.vanille.valabook.NetRadio" );
6       }

8       protected override void activate()
9       {
10           var win = new MainWindow( this, "NetRadio – Streaming Internet Radio!" );
11           win.set_border_width( 10 );
12           win.set_default_size( 500, 800 );
13           win.show_all();
14       }
15   }
```

我们的 `NetRadio` 应用程序类派生自通用的 GTK+ 应用程序类 `Gtk.Application`。

该类负责处理 GTK+ 初始化、应用程序唯一性、会话管理，并提供一些基本的脚本能力和桌面环境集成。虽然 `Gtk.Application` 能与普通的 `Gtk.Window` 实例配合良好，但仍建议将其与 `Gtk.ApplicationWindow`（它是我们 `MainWindow` 的父类）一起使用——详情请参阅 GTK+ 文档。

在应用程序类中，当初始化完成且应用程序准备好设置 GUI 时，会调用 `activate()` 方法。我们创建一个 `MainWindow` 实例，并配置边框宽度和默认窗口大小：

```
1   int main (string[] args)
2   {
3       var app = new NetRadio();
4       var returnCode = app.run( args );
5       return returnCode;
6   }
```

由于 `Gtk.Application` 会自行创建并配置事件循环（你可能想将其与第 3 章中我们手动操作的 "Hello World" UI 应用程序进行比较），我们所要做的一切就是调用它的 `run()` 方法。该方法会阻塞，直到事件循环退出，然后返回 POSIX 返回码。

## 总结

我们介绍了使用图形 UI 工具包 GTK+ 的基础知识，并以 NetRadio 为例，展示了一个功能完整的图形化网络流媒体广播应用程序。广播电台列表通过远程 Web 服务获取，该服务由作者编写并托管。

请注意，我们只展示了源代码中最相关的部分。本例（以及其他示例）的完整源代码可通过图书产品页面在 GitHub 上获取，地址为 [`www.apress.com/9781484253793`](http://www.apress.com/9781484253793)。

脚注 1 2 3 4 5

