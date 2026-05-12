# 3. 创建图形用户界面 (GUI)

命令行工具在不需要太多视觉交互的场景下（如批处理）非常方便。但由于命令行程序只能处理文本输入/输出和文件，因此在需要 3D（甚至 2D）视觉交互时就不太理想了。因此，在本章中，你将突破命令行的限制，实现图形用户界面 (GUI)。

本章的目标是向你展示如何构建一个跨平台的桌面应用程序。虽然有像 Electron 这样的框架，允许你用 HTML、CSS 和 JavaScript 构建桌面应用，但它们实际上是在内部封装了一个浏览器引擎。因此，开发体验会更接近于构建网站或 Web 应用，而不是编写原生桌面应用程序。在本章中，你将使用 GTK 框架，这能让你体验到用 Rust 构建原生应用的感受。

作为命令行程序和真正 GUI 应用之间的桥梁，你将首先学习基于文本的用户界面 (TUI)。TUI 看起来像 GUI，但它是用文本字符绘制的。因此，它可以在终端环境中创建。但由于 TUI 是用文本字符绘制的，分辨率较低，屏幕空间也非常有限。尽管如此，TUI 是理解 GUI 程序中常见的事件驱动架构高级概念的好方法。一旦你掌握了 TUI 程序的结构知识，就可以将这些知识应用于在 GTK 中实现一个功能齐全的 GUI 程序。

## 3.1 你将构建什么？

为了避免复杂业务逻辑的干扰，并专注于代码结构，你将构建 `catsay` 程序的简化版，分别作为 TUI 和 GUI。对于 TUI，你将构建以下内容：

![](img/484794_2_En_3_Fig2_HTML.jpg)

截图显示一个窗口，内容如下。猫说：省略号，你好世界。下方，猫的图像是用键盘符号绘制的。在对话框的右下角，OK 命令被高亮显示。

**图 3-2**

TUI 程序的对话框

![](img/484794_2_En_3_Fig1_HTML.jpg)

截图显示一个对话框，内容如下：请填写猫的表格。下方消息显示：你好世界。“dead”一词后跟问号，带有方括号中的 X。在对话框的右下角，OK 命令被高亮显示。

**图 3-1**

TUI 程序的输入表单

*   一个用于接收消息的交互式表单（图 3-1）。
*   一个用于 `--dead` 选项的复选框。
*   一个显示猫说话消息的对话框（图 3-2）。

然后，你将构建一个与 TUI 程序具有相同输入的 GUI。但这次，将使用真实的猫照片来代替 ASCII 艺术猫（图 3-3）。

![](img/484794_2_En_3_Fig3_HTML.jpg)

截图显示一个对话框，内容为：猫说了什么，GUI 程序生成的回复是：你好世界，喵。“Dead”一词后跟问号，有一个开关按钮处于关闭位置。下方显示一张猫的照片。

**图 3-3**

带有猫照片的 GUI 程序（猫图片来自 [*https://pix-abay.com/photos/cat-kitten-to-sit-isolated-red-2669554/, Pixabay 许可*](https://pix-abay.com/photos/cat-kitten-to-sit-isolated-red-2669554/)）

你将使用 `gtk3-rs`（GTK3 库及其底层库的 Rust 绑定）来构建 GUI。你将首先用纯 Rust 代码构建 GUI，然后切换到 Glade，这是一种用户界面设计工具，可以帮助你以更直观、更易于管理的方式设计布局。



## 3.2 构建基于文本的用户界面

在第 2 章中，你主要使用`println!()`来输出内容。它的问题是每次只能输出一行。虽然你可以通过仔细对齐打印的行来创建 ASCII 艺术图像，但如果要绘制窗口、对话框和按钮，这很难扩展——更不用说处理键盘输入和鼠标点击，并让 UI 对这些输入做出响应了。幸运的是，有一类称为**基于文本的用户界面（TUI）库**，可以帮助你轻松构建 UI 组件。一个例子是用于类 Unix 系统的`ncurses`库。`ncurses`这个名字代表"新 curses"，因为它是 System V Release 4.0（`SVr4`）中旧版`curses`库的"新"（在 20 世纪 90 年代）版本。你将使用`cursive` crate，它隐藏了许多底层细节，因此使用起来非常方便。

`cursive` crate 为不同的 TUI 后端库提供了一个抽象层。在本章中，为简单起见，你将使用默认的`ncurses`后端，但如果你需要跨系统支持 Windows 和/或 macOS，可以选择其他后端，例如`pancurses`或`crossterm`。要使用`ncurses`，你需要在系统上安装它。在 Ubuntu 上，在 shell 中运行以下命令：

```
$ sudo apt install libncursesw5-dev
```

你可以使用`cargo new`创建一个新项目，并通过运行以下命令将`cursive` crate 添加到`Cargo.toml`中：

```
$ cargo new catsay-tui
$ cd catsay-tui
$ cargo add cursive
```

`Cargo.toml`文件应在`dependencies`部分包含`cursive` crate。你应用程序中`cursive`的版本可能不同；你应该仔细检查版本，并将其设置为与示例匹配。

```
#### Cargo.toml
#### ...
[dependencies]
cursive = "0.20.0"
```

现在，用这个最小的骨架代码替换`src/main.rs`文件：

```
// src/main.rs
fn main() {
let mut siv = cursive::default();
siv.run(); // 启动事件循环
}
```

在`main()`函数中，你使用`cursive::default()`创建了一个`Cursive`根对象，并使用`siv.run()`启动事件循环。事件循环是构建用户界面的一个基本概念。对于命令行程序，交互通常限制为一次一个输入和一个输出。如果需要获取用户输入，你必须暂停程序执行，等待用户输入完成。此时无法处理其他操作或输出。但 GUI 程序可能同时监听来自键盘和鼠标的多个输入。由于你无法预测哪个输入会先被触发，程序（概念上）在一个无限循环中运行，处理任何最先被触发的事件。如果你为该特定事件注册了一个事件处理器，那么当该事件发生时，事件循环将调用该处理器。例如，如果对话框中有“确定”按钮，点击它将触发按钮点击事件，该事件可能由一个关闭此对话框的处理器函数处理。

## 3.3 显示对话框

如果现在运行`cargo run`，你将看到一个蓝色屏幕（图 3-4）。但这并不令人兴奋。要关闭程序，你必须在运行`cargo run`的终端中按下`Ctrl+C`，这将发送一个中断信号并强制终止程序。要在屏幕上显示猫咪 ASCII 艺术，你可以将下面列出的代码添加到`src/main.rs`中：

![](img/484794_2_En_3_Fig4_HTML.png)

一张屏幕截图显示了一个空白屏幕。

**图 3-4**：一个空白的`Cursive`屏幕

```
// src/main.rs
use cursive::views::TextView;
fn main() {
let mut siv = cursive::default();
let cat_text = "Meow!
\\
\\
/\\_/\\
( o o )
=( I )=";
// 声明应用布局
siv.add_layer(TextView::new(cat_text));
siv.run();
}
```

请注意，在调用`siv.run()`之前，你使用以下代码设置了应用的内容：

```
siv.add_layer(TextView::new(cat_text));
```

你创建了一个`TextView`来保存猫咪 ASCII 艺术。**视图（Views）** 是`cursive` TUI 程序的主要构建块。`cursive::views`模块中有许多预构建的视图；例如，按钮、复选框、对话框、进度条等。你也可以通过在你的结构体上实现`View` trait 来创建自定义视图。`TextView`用于保存静态文本，静态文本作为构造函数参数传入。但是新创建的`TextView`尚不可见，因为它不是主程序的一部分。你可以通过调用`siv.add_layer()`将其添加为层到主`cursive`程序`siv`中。`Cursive`使用**层（layers）** 来创建组件的堆叠视图（即`View`）。层被堆叠在一起，最顶层的层将处于活动状态并可以接收输入。它们还会渲染出阴影，因此看起来像堆叠在一起的 3D 图层。你可以在图 3-5 中看到一个正在运行的`TextView`。

![](img/484794_2_En_3_Fig5_HTML.jpg)

一张屏幕截图显示了一个窗口，窗口中有一只用键盘符号绘制的猫的图像。图像顶部的文字是带感叹号的“meow”。

**图 3-5**：一个显示猫咪 ASCII 艺术的`TextView`

## 3.4 处理简单的键盘输入

到目前为止，TUI 程序只产生了输出，无法处理任何输入。一个好的输入起点是使程序在优雅地清理状态后，对按下 ESC 键做出响应并自行关闭（目前关闭程序的唯一方法是使用`Ctrl+C`或关闭所在的终端，这两种方式都会突然停止程序，没有任何清理）。按如下方式修改`src/main.rs`文件：

```
// src/main.rs
// ...
use cursive::event::Key;
fn main() {
let mut siv = cursive::default();
let cat_text = // ...
siv.add_layer(TextView::new(cat_text));
// 监听 Key::Esc 并退出
siv.add_global_callback(Key::Esc, |s| s.quit());
siv.run();
}
```

在代码中，你使用`siv.add_global_callback()`设置了一个全局回调。该函数接受两个参数：一个事件和一个回调函数。每当该事件发生时，回调函数就会被执行。`cursive::event::Key::Esc`被分配为事件，当按下 ESC 键时会触发该事件。在回调参数中，你传入了一个闭包`|s| s.quit()`。`s`参数是对`Cursive`结构体本身的可变引用，因此`s.quit()`将优雅地退出程序。

回调不会立即执行。`siv.add_global_callback()`函数也不会阻塞执行。该行只是注册了回调，然后继续执行程序。当下一行`siv.run()`执行时，事件循环启动并等待按键和鼠标点击。通过使用非阻塞的基于事件的架构，用户界面能更快地响应用户输入，并且你不受限于一次只能进行一种交互。你可以设置多个事件处理器，以便它们能够按任意顺序处理不同类型的事件。你将在接下来的章节中看到更多事件处理器的示例。



### 3.5 添加对话框

为了让程序看起来更精致，你可以用`Dialog`包裹`TextView`（图 3-5）。按如下方式修改`src/main.rs`文件：

```rust
// src/main.rs
use cursive::views::{Dialog, TextView};
fn main() {
let mut siv = cursive::default();
let cat_text = // ...
siv.add_layer(
Dialog::around(TextView::new(cat_text))
.button("OK", |s| s.quit())
);
siv.run();
}
```

你使用`Dialog::around()`来包裹`TextView`，这会在`TextView`周围添加一个`Dialog`（图 3-6）。你还可以在对话框上添加一个标签为“OK”的按钮和回调函数（`|s| s.quit()`）。当按钮被点击时，会触发这个回调。`Cursive`的一个优点是其开箱即用地支持键盘和鼠标交互，因此你可以通过焦点在按钮上时按回车（Return）键，或者用鼠标双击按钮来关闭程序。

由于将`TextView`包裹在`Dialog`中显示文本对话框非常常见，`cursive`提供了一种简写语法`Dialog::text()`。因此，你可以将`src/main.rs`中的那行代码重写为：

```rust
siv.add_layer(
Dialog::text(cat_text).button("OK", |s| s.quit())
);
```

### 3.6 多步骤对话框

你并不局限于一次只能有一个静态层。实际上，你可以构建一个多步骤流程。在第一步中，提示用户填写表单并点击“OK”，然后你隐藏表单，并使用表单中提供的信息显示猫的 ASCII 艺术图。按清单 3-1 修改`src/main.rs`文件。

```rust
// src/main.rs
use cursive::traits::Nameable;
use cursive::views::{Checkbox, Dialog, EditView, ListView};
use cursive::Cursive;
// 将所有表单字段值封装到一个结构体中
// 以便于传递
struct CatsayOptions {
message: &'a str,
dead: bool,
}
fn input_step(siv: &mut Cursive) {
siv.add_layer(
Dialog::new()
.title("Please fill out the form for the cat")
.content(
ListView::new()
.child(
"Message:",
EditView::new().with_name("message")
)
.child(
"Dead?",
Checkbox::new().with_name("dead")
),
)
.button("OK", |s| {
let message = s
.call_on_name(
"message",
|t: &mut EditView| t.get_content()
).unwrap();
let is_dead = s
.call_on_name(
"dead",
|t: &mut Checkbox| t.is_checked()
).unwrap();
let options = CatsayOptions {
message: &message,
dead: is_dead,
};
result_step(s, &options) // [2]
}),
);
}
fn result_step(siv: &mut Cursive, options: &CatsayOptions) {
let eye = if options.dead { "x" } else { "o" };
let cat_text = format!(
"{msg}
\\
\\
/\\_/\\
( {eye} {eye} )
=( I )=",
msg = options.message,
eye = eye
);
siv.pop_layer(); // [3]
siv.add_layer( // [4]
Dialog::text(cat_text)
.title("The cat says...")
.button("OK", |s| s.quit()),
);
}
fn main() {
let mut siv = cursive::default();
input_step(&mut siv); // [1]
siv.run();
}
```

这个例子稍微复杂一些，所以让我们稍作分解。以下是高层次流程：

- `main()`：创建`Cursive`对象并调用`input_step()`
- `input_step()`：设置表单布局和回调
- `result_step()`：当点击“OK”时，隐藏表单并显示猫对话框

在`main()`函数中，你没有直接用`add_layer()`设置布局，而是将所有布局代码移到了`input_step(&mut siv)`函数中（[1]）。

在`input_step()`内部，你设置了一个表单，后续会详细讨论。注意它有一个名为“OK”的按钮。在按钮的回调函数中，你调用`result_step(s, &options)`（[2]），该函数处理下一步。

在`result_step()`中，你首先通过调用`siv.pop_layer()`（[3]）隐藏表单。这会从层堆栈中“弹出”现有层（即表单层），然后你添加在`TextView`中显示猫的层（[4]）。这些操作结合起来，实现了一个引导用户经过多个阶段的良好对话框。

### 3.7 读取用户输入

现在你了解了程序如何从一个层切换到另一个层，但用户的输入（消息和“Dead?”标记）是如何从表单传递到猫图片对话框的呢？如果你仔细查看清单 3-1 中的`input_step()`，会发现该步骤由两部分组成。首先，你用以下代码设置输入字段：

```rust
siv.add_layer(
Dialog::new()
.title("Please fill out the form for the cat")
.content(
ListView::new()
.child(
"Message:",
EditView::new().with_id("message")
)
.child(
"Dead?",
Checkbox::new().with_id("dead")
),
)
)
```

和之前一样，你创建了一个层并向其中添加了`Dialog`元素。你使用`.content()`设置`Dialog`的内容。在`Dialog`内部，你创建了两个输入元素：一个`EditView`和一个`Checkbox`。为了正确放置它们，你将它们包裹在`ListView`中，这是一个布局容器，会将其子元素显示在可滚动列表中。请注意，你在`EditView`和`Checkbox`上调用了`.with_name()`，为它们各自赋予了一个唯一名称，以便稍后识别和检索。

然后，你像这样向`Dialog`添加一个按钮：

```rust
Dialog::new()
.title(...)
.content(...)
.button("OK", |s| {
let message = s
.call_on_name(
"message",
|t: &mut EditView| t.get_content()
).unwrap();
let is_dead = s
.call_on_name(
"dead",
|t: &mut Checkbox| t.is_checked()
).unwrap();
let options = CatsayOptions {
message: &message,
dead: is_dead,
};
result_step(s, &options)
}),
```

在这个按钮的回调中，你读取消息和“Dead?”标记的状态，将它们收集到`CatsayOptions`结构体中，然后将`CatsayOptions`结构体传递给`result_step()`以显示最终输出。此时，名称就派上了用场。`s.call_on_name()`调用的第一个参数（`"message"`）是你刚为第一个小部件设置的名称。`call_on_name()`会尝试查找该元素，并将其可变引用传递给回调闭包（第二个参数）。在闭包内部，你使用`t.get_content()`（其中`t`是`&mut EditView`）来获取`EditView`中的文本。你可能找不到任何具有给定名称的元素，在这种情况下`call_on_name()`返回一个包装了闭包返回值的`Option`，这就是为什么你必须`unwrap`它才能获取实际字符串。你对`Checkbox`也做了类似操作。通过在`Checkbox`上调用`is_checked()`，它会返回一个布尔值，指示复选框是否被选中。

然后，你只需将这两个值封装到一个`CatsayOptions`结构体中，以便将它们传递给`result_step()`。在`result_step()`内部（清单 3-1），你使用上一步的选项在`Dialog`中显示猫的 ASCII 艺术图。

还有更多关于回调函数和 UI 模式的内容要讨论。但由于分辨率较低，TUI 相对受限。如果必须将每个像素渲染为一个字符，屏幕上的空间非常有限。此外，对于现代用户来说，它的美观度不高，有时甚至会有点令人望而生畏。然而，如果你想构建一些需要简单交互的小工具，TUI 仍然非常有用。同时，在仅能通过 SSH 访问的服务器上也可能很有用。由于这些限制，我们将结束 TUI 之旅，转向 GUI，即图形用户界面。



## 3.8 转向图形用户界面（GUI）

在本章的后半部分，你将构建刚才所编写 TUI 程序的 GUI 版本。这次，你将能够显示一张真实的猫咪照片！为此，你需要使用 `gtk` 这个 crate，它是 GTK3 库的 Rust 绑定。GTK，最初称为 GTK+ 和 GIMP 工具包，是一个用于构建图形用户界面的免费开源控件工具包。它使用 C 语言编写，并支持 Linux、Microsoft Windows 和 macOS 等多个平台。它提供了许多开箱即用的 UI 控件，你可以轻松地将它们组合成一个 GUI 程序。许多流行程序，如 GNOME 桌面环境，都使用了它。

注意

目前，GTK 有两个活跃版本：GTK3 和 GTK4。GTK4 与 GTK3 相比有不少重大变更，因此从 GTK3 迁移到 GTK4 需要相当多的精力。在撰写本书时，GTK4 还没有像 Glade 这样的官方可视化用户界面设计工具（将在“使用 Glade 设计 UI”一节中讨论）。此外，GTK3 仍在积极维护中，并且拥有为 GNOME 桌面环境等流行 GUI 程序提供支持的悠久历史。因此，本书将坚持使用 GTK3。

GTK3 的 Rust 绑定位于 `crates.io` 上的 `gtk` crate 中，而 GTK4 的绑定位于 `gtk4` crate 中。不要将其与名称 `gtk-rs` 混淆，后者是一个总括性项目，涵盖了 `gtk` 和 `gtk4`。有时这些项目也被称为 `gtk3-rs` 和 `gtk4-rs`，这是它们的 GitHub 仓库名称。

Rust 还有很多其他的 GUI 工具包，但鉴于 `gtk-rs` 的流行度和成熟度，你将使用它。它是 `crates.io` 上下载量最高的 GUI crate 之一，并且由于 GTK 本身的成熟度，它也是该领域最成熟的库之一。它有可能支持跨平台开发（通过为目标平台安装 GTK 库）。使用 `gtk-rs` 的另一个好处是其优秀的文档和社区支持。因为它是基于 C 的 GTK 库的包装器，所以当 Rust 文档不够清晰时，你总能找到 C 文档和网上的许多讨论。我们将在“替代方案”一节中讨论其他替代方案。

## 3.9 创建一个窗口

首先，你将使用 GTK 创建一个窗口。`Gtk3-rs` 依赖于系统 GTK 库。要在 Ubuntu 上安装它，^(¹⁶) 请在终端中运行以下命令：

```
$ sudo apt install libgtk-3-dev
```

然后，使用 `cargo` 创建一个新项目，并将 `gtk` 添加为依赖项：

```
$ cargo new catsay-gui
$ cd catsay-gui
$ cargo add gtk --features v3_24
```

然后，通过直接编辑 `Cargo.toml` 文件来添加 `gtk` crate：

```
#### Cargo.toml
[package]
name = "catsay-gui"
version = "0.1.0"
edition = "2021"
[dependencies.gtk]
gtk = { version = "0.17.1", features = ["v3_24"] }
```

因为 `gtk3-rs` 依赖于系统 `gtk` 库，它使用 Cargo 的“feature”来控制其目标系统 `gtk` 库的版本。因此，我们使用高级 `Cargo.toml` 语法将这些版本配置传递给 `gtk` 依赖项。`version = "0.17.1"` 指定了 `gtk` crate 本身的版本，而 `features=["v3_24"]` 这一行指定了系统 `gtk` 库的版本。如果你不知道安装的系统 `gtk` 库是哪个版本，可以运行以下命令来查看：

```
$ apt list libgtk-3-0
### 或者
$ dpkg -l libgtk-3-0
```

现在你已经完成了准备工作，可以开始编写代码了。打开 `src/main.rs` 文件，复制粘贴以下代码：

```
// src/main.rs
use gtk::prelude::*;
use gtk::{Application, ApplicationWindow};
fn main() {
let app = Application::new(
Some("com.shinglyu.catsay-gui"),
Default::default()
);
app.connect_activate(|app| {
let window = ApplicationWindow::new(app);
window.set_title("Catsay");
window.set_default_size(350, 70);
window.show_all();
});
app.run();
}
```

你可能会注意到，这段代码的结构与 TUI 程序的结构非常相似。首先，你使用 `Application::new()` 创建了一个 GTK 应用程序。你必须在第一个参数中设置一个应用程序 ID。GTK 的应用程序 ID 遵循“反向 DNS”风格。因此，假设该应用程序的公开网站是 `https://catsay-gui.shinglyu.com`，你应该使用 `com.shinglyu.catsay-gui` 作为 ID。当应用程序启动时，会触发 `activate` 事件。你应该在 `activate` 事件处理程序内部设置应用程序的内容。在这里，你创建了一个 `ApplicationWindow`，并设置了它的标题和大小。然后，`window.show_all()` 会显示创建时默认隐藏的窗口。最后，`app.run()` 启动应用程序的主事件循环并显示窗口。

现在，如果你运行 `cargo run`，你应该会看到一个空窗口，如图 3-7 所示。

![](img/484794_2_En_3_Fig7_HTML.jpg)

一张屏幕截图显示了一个标题为“cat say”的空窗口。

图 3-7. 一个空的 GTK 窗口



### 3.10 显示图像

现在，通过将代码清单 3-2 中的代码添加到 `src/main.rs`，在窗口中放置一张猫咪图片。

```rust
// src/main.rs
use gtk::{Application, ApplicationWindow,
Box as GtkBox, Image, Label, Orientation};
// ...
fn main() {
// ...
app.connect_activate(|app| {
let window = ApplicationWindow::new(app);
// ...
// [1]
let layout_box = GtkBox::new(Orientation::Vertical, 0);
let label = Label::new(
Some("喵！\n     \\\n      \\")
);
layout_box.add(&label);
// [2]
let cat_image = Image::from_file(
"./images/cat.png"
);
layout_box.add(&cat_image);
window.add(&layout_box); // [3]
window.show_all();
});
// ...
}
代码清单 3-2
显示文本和一张猫咪图片
```

![](img/484794_2_En_3_Fig8_HTML.jpg)

一张屏幕截图，窗口标题为“猫说”，窗口内显示了一张猫咪照片。图片上方的文字是“喵！”并带有一个感叹号。

**图 3-8** 在 GTK 窗口中显示文本和图片

该代码示例尝试显示一个文本（`Label`）和一张图片（`Image`）。但为了正确控制布局，你需要将它们包裹在一个 `GtkBox` 中。这不是你很可能已经熟悉的 `std::box::Box`。`GtkBox` 是一个容器，可以在单行或单列中显示控件。在第 [1] 行，你创建了一个方向为 `Orientation::Vertical`（垂直方向）的盒子，它会从上到下垂直排列显示控件。第二个参数 `0` 是每个控件之间的间距，此处设置为无间距。

然后，你在一个 `Label` 中创建文本，这类似于 TUI 示例中的 `TextView`。你还使用了 `Image::from_file()` 创建了一个 `Image`。这会创建一个显示 PNG 文件的 GTK 图片控件。你需要在该项目目录下创建一个名为 `images` 的文件夹，并将 `cat.png` 图片放入其中。这两个元素尚未显示，你必须通过 `layout_box.add(&label)` 和 `layout_box.add(&cat_image)` 将它们添加到容器中，然后将布局盒子添加到窗口（`window.add(&layout_box)`）。

在运行此代码之前，你应该创建顶层目录 `images`，然后将一张图片保存为 `images/cat.png`。现在运行 `cargo run`，新窗口应该如图 3-8 所示。

**提示**

你已经在 Rust 代码中定义了控件的布局。但有时，当控件的位置不正确时，仅通过阅读代码很难找出它们偏离的原因。GTK3 提供了一个可视化调试器，这样你就可以查看控件树，并在应用程序窗口中将它们高亮显示。只需设置环境变量 `GTK_DEBUG` 为 `interactive` 来运行你的 GTK 应用程序。例如，`GTK_DEBUG=interactive cargo run`。你会看到程序随调试器窗口一起启动（图 3-9）。在调试器的“对象”选项卡中，你可以看到控件的层次结构。如果你点击某个控件，该控件将在主应用程序窗口中闪烁，以显示其位置和大小。在图 3-10 中，`GtkLabel` 控件被选中，你可以看到它正被高亮显示。这可以帮助我们更轻松地调试和调整控件的布局。

![](img/484794_2_En_3_Fig10_HTML.jpg)

一张屏幕截图，窗口标题为“猫说”，左侧显示了一张猫咪照片。屏幕右侧显示了不同的选项，其中“对象”选项被选中。在“对象”列表中，`GtkApplicationWindow` 下的 `GtkBox` 中的 `GtkLabel` 选项被高亮显示。

**图 3-10** 高亮显示 `GtkLabel` 的 GTK 调试器

![](img/484794_2_En_3_Fig9_HTML.jpg)

一张“猫说”窗口的屏幕截图，左侧显示了一张猫咪照片。屏幕右侧显示了不同的选项，其中“对象”选项被选中。在“对象”列表中，`GtkApplicationWindow` 中的 `GtkBox` 选项被选中。

**图 3-9** 高亮显示 `GtkBox` 的 GTK 调试器



### 3.11 使用 Glade 设计 UI

在清单 3-2 中，我们通过编程方式构建了 UI。这意味着你必须使用代码完成所有工作，包括创建控件、将它们放入容器、将容器放入更大的容器、将它们附加到窗口并显示。这种工作方式非常容易出错，并且随着程序规模增大，维护起来也困难。另一种方法是**声明式地**定义 UI 布局，让 GTK 自行确定如何创建底层的控件和容器。控件层级应如下所示：

*   `GtkApplicationWindow`
    *   `GtkBox`
        *   `GtkLabel`
        *   `GtkImage`

GTK 提供了一种通过 XML（可扩展标记语言）标记来进行声明的方法。XML 文件包含了控件布局的静态声明，可以使用 `GTKBuilder` 对象加载，并在运行时构建 UI。如果你将上一节中的示例应用程序写成 XML 格式，它将如清单 3-3 所示。你可以清晰地看到一个包含 `GtkLabel` 和 `GtkImage` 的 `GtkBox` 的层级结构。

```xml
<interface>
  <object class="GtkBox">
    <child>
      <object class="GtkLabel">
        <property name="label">Meow!</property>
      </object>
    </child>
    <child>
      <object class="GtkImage">
        <property name="file">./images/cat.png</property>
      </object>
    </child>
  </object>
</interface>
```

*清单 3-3*  
Glade XML 示例

但手动编写这种 XML 非常繁琐。相反，你可以使用 GTK3 自带的 UI 设计工具 Glade（图 3-11）来生成 XML。你可以通过以下命令在 Ubuntu 上安装 Glade：`sudo apt install glade`。在 Glade 中，你可以在所见即所得编辑器中拖放控件。你还可以调整单个控件的参数并获得即时反馈。借助 Glade（以及 XML 布局定义），你可以将可视化呈现与行为逻辑分离。你可以将大部分视觉设计和布局保留在 XML 中，而只在 Rust 代码中处理事件处理逻辑。

![](img/484794_2_En_3_Fig11_HTML.jpg)

*图 3-11*  
Glade UI 设计工具

那么，让我们用 Glade 构建一个简单的表单。你可以先试用 Glade UI 设计工具，查看清单 3-3 中的示例。在 Glade 中编排基础表单时，你可以通过拖放操作构建出一个如图 3-12 所示的表单；其控件组织方式如图 3-13 所示。然后点击菜单 **文件**，选择 **另存为...** 将其保存到一个新的 XML 文件中。你实际上不会使用这个文件（为了确保演示正常工作，你将复制粘贴清单 3-4 中的 XML 文件），所以你可以将它保存到任何地方用于练习。

![](img/484794_2_En_3_Fig13_HTML.jpg)

*图 3-13*  
表单的控件层级

![](img/484794_2_En_3_Fig12_HTML.jpg)

*图 3-12*  
使用 Glade 构建表单

```xml
<?xml version="1.0" encoding="UTF-8"?>
<interface>
  <object class="GtkApplicationWindow" id="applicationwindow1">
    <property name="border_width">10</property>
    <child>
      <object class="GtkBox" id="box1">
        <property name="orientation">vertical</property>
        <property name="spacing">6</property>
        <child>
          <object class="GtkLabel" id="label1">
            <property name="label">猫会说什么：</property>
          </object>
        </child>
        <child>
          <object class="GtkEntry" id="entry1">
            <property name="text">喵！</property>
          </object>
        </child>
        <child>
          <object class="GtkCheckButton" id="checkbutton1">
            <property name="label">死了？</property>
          </object>
        </child>
        <child>
          <object class="GtkButton" id="button1">
            <property name="label">生成</property>
          </object>
        </child>
        <child>
          <object class="GtkImage" id="image1">
            <property name="file">images/cat.png</property>
          </object>
        </child>
      </object>
    </child>
  </object>
</interface>
```

*清单 3-4*  
Glade 布局 XML

现在你可以为基于 Glade 的 GUI 创建一个新项目。创建一个新的 Rust 项目，然后像之前一样添加 `gtk` crate：

```
$ cargo new catsay-gui-glade
$ cargo add gtk –features v3_24
```

然后，将清单 3-4 中的 `layout.glade` 文件复制到 `catsay-gui-glade/src/` 文件夹中。接着，将以下代码复制粘贴到 `src/main.rs` 中：

```rust
// src/main.rs
use gtk::prelude::*;

fn build_ui(app: &gtk::Application) {
    let glade_src = include_str!("layout.glade");
    let builder = gtk::Builder::from_string(glade_src);

    let window: gtk::Window = builder.object(
        "applicationwindow1"
    ).unwrap();
    window.set_application(Some(app));
    window.show_all();
}

fn main() {
    let application = gtk::Application::new(
        Some("com.catsay-gui-glade"),
        Default::default()
    );
    application.connect_activate(build_ui);
    application.run();
}
```

对于这个示例，你应该确保 `cat.png` 文件位于 `catsay-gui-glade/images` 文件夹中。如果使用 `cargo run` 运行程序，你应该会看到一个 GTK 应用程序，如图 3-14 所示。注意，你会看到一些警告；对于本示例，可以忽略它们。

![](img/484794_2_En_3_Fig14_HTML.jpg)

*图 3-14*  
由 Glade 创建的 GTK 应用程序

注意，`connect_activate()` 处理程序比之前通过代码设置应用布局的示例简单得多。你不再需要在 Rust 代码中构建控件层级。相反，你在 `build_ui()` 函数中使用 `include_str!()` 加载 Glade XML 文件。内置宏 `include_str!()` 将文件加载到字符串变量 `glade_src` 中。然后你使用 `gtk::Builder::from_string()` 通过 Glade XML 定义字符串来构建 GTK 程序。但是，由于你不在 Rust 代码中构建控件，因此没有任何 Rust 变量指向各个控件，所以你无法调用像 `window.show_all()` 这样的函数，因为 `window` 未被定义。你可以通过控件在构建器所构建的应用程序中的 ID 来识别它们。在清单 3-4 中，`ApplicationWindow` 有一个由 Glade 自动生成的 `id="applicationwindow1"`。你可以使用 `builder.object("applicationwindow1")` 来获取该控件。因为你可能提供一个不存在的 ID，所以该函数返回一个 `Option`，因此请记得对其进行 `unwrap()` 处理，并妥善处理错误情况。由构建器创建的窗口也不知道它属于哪个 `gtk::Application`。你必须使用 `window.set_application(app)` 将应用程序与窗口关联起来。为此，你需要将在 `main()` 函数中创建的 `gtk::Application` 传递给 `build_ui()` 函数。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译为中文。


### 3.12 接受输入和按钮点击

你可以像为 TUI 应用程序添加交互性一样，为 GTK 应用程序添加交互性。我们来为 `build_ui()` 函数中的输入和按钮添加一些事件处理器（请注意，这段代码暂时还无法编译）：

```rust
// src/main.rs
fn build_ui(app: &gtk::Application) {
    let glade_src = include_str!("layout.glade");
    let builder = gtk::Builder::from_string(glade_src);
    let window: gtk::Window = builder.object("applicationwindow1").unwrap();
    window.set_application(Some(app));
    // 输入
    let message_input: gtk::Entry = builder.object("message_input").unwrap();
    // 提交按钮
    let button: gtk::Button = builder.object("generate_btn").unwrap();
    // 输出
    let message_output: gtk::Label = builder.object("message_output").unwrap();
    let image_output: gtk::Image = builder.object("image_output").unwrap();

    button.connect_clicked(|_| {
        message_output.set_text(&format!(
            "{}\n     \\\n      \\",
            message_input.text().as_str()
        ));
        image_output.show();
    });

    window.show_all();
    image_output.hide();
}
```

首先，使用 `builder.object()` 函数获取所需所有部件的句柄，就像之前获取 `ApplicationWindow` 一样：

```rust
let message_input: gtk::Entry = builder.object("message_input").unwrap();
```

你必须在 **Generate** 按钮上创建一个回调函数，以显示猫图和文本消息。你调用 `button.connect_clicked()` 来设置按钮的 `clicked` 事件的回调函数：

```rust
button.connect_clicked(|_| {
    message_output.set_text(&format!(
        "{}\n     \\\n      \\",
        message_input.text().as_str()
    ));
    image_output.show();
});
```

这个回调函数是一个闭包，在其中你需要执行以下操作：

*   从 `message_input.text()` 读取输入（`text()` 返回一个 `glib::GString`，所以你需要使用 `.as_str()` 将其转换为 `&str`）。
*   使用 `message_input` 中的文本设置 `message_output` 的文本。
*   通过 `image_output.show()` 显示图像。

你还希望猫图在点击 **Generate** 按钮之前保持隐藏状态。因此，在 `window.show_all()` 之后立即调用 `image_output.hide()`。这里的顺序很重要，因为你首先显示了所有内容，然后才隐藏了图像。如果你先隐藏图像，然后再调用 `window.show_all()`，那么图像将再次被显示。

虽然代码结构看起来没问题，但这段代码无法编译。当你尝试通过 `cargo build` 编译时，会收到以下错误：

```
error[E0373]: closure may outlive the current function, but it borrows
'image_output', which is owned by the current function
--> src/main.rs:36:28
 |
36 |     button.connect_clicked(|_| {
 |                            ^^^ may outlive borrowed value 'image_output'
...
41 |          image_output.show();
 |          ------------ 'image_output' is borrowed here
 |
 note: function requires argument type to outlive ''static'
 --> src/main.rs:36:5
 |
36 | /     button.connect_clicked(|_| {
37 | |         message_output.set_text(&format!(
38 | |             "{}\n     \\\n      \\",
39 | |             message_input.text().as_str()
40 | |         ));
41 | |         image_output.show();
42 | |     });
 | |______^
 help: to force the closure to take ownership of 'image_output' (and any other referenced variables), use the 'move' keyword
 |
36 |     button.connect_clicked(move |_| {
 |                            ++++
```

这是因为一旦回调函数被设置，它可能在应用程序生命周期的任何时候被触发。但等到回调被触发时，`build_ui()` 函数可能已经执行完毕，而 `image_output` 变量也已超出作用域。为了解决这个问题，你必须将变量的所有权 `move` 到闭包中，这样闭包就能让变量保持存活状态。但是，如果你只是简单地将 `move` 关键字添加到闭包中，那么在将 `image_output` 变量移动到闭包之后，你将无法再访问它，因为所有权已经被转移到闭包中了。例如：

```rust
let image_output: gtk::Image = builder.get_object("image_output").unwrap();
button.connect_clicked(move |_| {
    // ...
    image_output.show();
});
image_output.hide(); // 这行会失败！
// error[E0382]: borrow of moved value: 'image_output'
```

然而，因为 `gtk3-rs` 是 C 语言 GTK 库的一个封装，所以对 `gtk3-rs` 对象进行 Rust 的 `clone` 操作只会复制指针。因此，由于这不是对整个数据结构的开销巨大的深拷贝，你可以简单地克隆句柄并将其移动到闭包中。^((17)) 你可以在这里看到我们如何创建 `image_output_clone`，然后在闭包内部对其调用 `show`：

```rust
let image_output: gtk::Image = builder.get_object("image_output").unwrap();
let image_output_clone = image_output.clone(); // 低开销的克隆
button.connect_clicked(move |_| {
    message_output.set_text(&format!(
        "{}\n     \\\n      \\",
        message_input.text().as_str()
    ));
    // 克隆被移动到了闭包中
    image_output_clone.show();
});
image_output.hide(); // 你仍然保留着它的所有权
Ok(())
```

### 3.13 读取 `gtk::Switch`

在基于 Glade 的设计中，仅缺少一样东西——“Dead?”开关。代码改动非常直接。修改 `src/main.rs` 文件如下：

```rust
// src/main.rs
fn build_ui(app: &gtk::Application) {
    // ...
    let is_dead_switch: gtk::Switch = builder.object("is_dead_switch").unwrap();
    let image_output: gtk::Image = builder.object("image_output").unwrap();
    let image_output_clone = image_output.clone();

    button.connect_clicked(move |_| {
        // ...
        let is_dead = is_dead_switch.is_active();
        if is_dead {
            image_output_clone.set_from_file(Some("./images/cat_dead.png"))
        } else {
            image_output_clone.set_from_file(Some("./images/cat.png"))
        }
        image_output_clone.show();
    });

    window.show_all();
    image_output.hide();
}
```

和之前一样，通过以下代码获取开关的句柄：

```rust
let is_dead_switch: gtk::Switch = builder.object("is_dead_switch").unwrap();
```

然后你可以通过读取 `is_dead_switch.is_active()` 来检查它是否被激活。根据结果是 `true` 还是 `false`，你可以使用 `image_output_clone.set_from_file()` 加载不同的猫图。这允许你在运行时更改图像。请注意，你还需要添加图像 `images/cat_dead.png`。

最后，最终产品看起来将如图 3-15 至图 3-17 所示。

一个标题为“Cat say”的对话框截图。提供了输入字段，内容是“what does the cat say”，回复为“hello world, meow”，“dead”切换按钮处于开启状态，以及一个“generate”按钮。下方有一张猫的照片，上面有文字“Hello world Meow”。猫的眼睛是交叉的。

**图 3-17** 在**Dead?** 开启状态下点击 **Generate** 之后

一个标题为“Cat say”的对话框截图。提供了输入字段，内容是“what does the cat say”，回复为“hello world meow”，“dead”切换按钮处于关闭状态，以及一个“generate”按钮。下方有一张猫的照片，上面有文字“Hello world Meow”。

**图 3-16** 在**Dead?** 关闭状态下点击 **Generate** 之后

一个标题为“Cat say”的对话框，提供了输入字段，用于输入问题“what does the cat say”，以及一个处于开启或关闭状态的“dead”切换按钮。问题下方显示了一个“generate”按钮。

**图 3-15** 使用 Glade 创建的表单



## 3.14 替代方案

至此，我们完成了从构建基于文本的用户界面（TUI）到创建图形用户界面（GUI）的旅程。你学习了基于`ncurses`的 TUI 库和基于 GTK 的 GUI 库，因为它们成熟且稳定，相应的 Rust 库也更具生产就绪性。然而，还有许多令人兴奋的新 Rust 库，它们提供了更符合 Rust 习惯的接口或更好的跨平台支持。

在 TUI 方面，`tui-rs`也是 Cursive 的一个不错替代方案，但它不直接支持输入处理，因此更适合构建不需要用户交互的应用，例如监控仪表盘。还有一些纯 Rust 的替代方案，比如`termion`^(¹⁸)（ReduxOS 的一部分）和`crossterm`^(¹⁹)，它们为`tui-rs`提供了后端支持。如果你正在寻找跨系统支持（包括 Linux 和 Windows），`pancurses`^(²⁰)是一个位于平台特定层之上的抽象层。它在 Linux 下使用`ncurses-rs`^(²¹)，在 Windows 下使用`pdcurses-sys`^(²²)。

在 GUI 方面，有许多设计理念各不相同的 crate。由于 GUI 在软件开发中是一个相当成熟的领域，存在许多并非专门为 Rust 设计的现有 GUI 框架。但有一些 Rust 绑定可以用于这些 crate。选择这类库能让你获得底层 GUI 框架的成熟度和稳定性，但其 API 可能不那么符合 Rust 风格。这些库包括 Qt，一个用 C++编写的跨平台 GUI 库。它有对应的 Rust 绑定，例如`Ritual`^(²³)和`QMetaObject`^(²⁴)。其他绑定还包括`FLTK`^(²⁵)（用于基于 C++的 FLTK^(²⁶)）、`iui`^(²⁷)（用于`libui`^(²⁸)）、`sciter-rs`^(²⁹)（用于 Sciter^(³⁰)）以及`Slint`^(³¹)（用于 Slint，^(³²)原名 SixtyFPS）。

另一个流行的设计灵感来源是 Elm，一种编译为 JavaScript 的函数式编程语言。它用于构建 Web 应用，但其核心理念——Elm 架构，启发了一些 Rust GUI 库，例如`Relm`^(³³)和`iced`^(³⁴)。第 4 章中的`Yew`库也基于 Elm 架构。

你在本章学习的 GTK 库属于一种称为*保留模式 GUI*的 GUI 库类别。还有另一种类别称为*即时模式 GUI*。在保留模式 GUI 库中，你创建像按钮这样的小部件，然后为其附加回调函数。按钮会持续存在（即被保留），并等待点击事件。但在即时模式 GUI 中，每次渲染新帧时按钮都会被重新绘制。这是游戏 GUI 中常见的设计模式。即时模式 GUI 能产生更简洁的代码。例如，保留模式的小部件和回调函数会给 Rust 带来生命周期上的难题。但通常来说，即时模式下的布局管理比保留模式更困难。即时模式的 Rust GUI 库包括`egui`^(³⁵)和`imgui`^(³⁶)（后者是 Dear ImGui 的绑定，Dear ImGui 是一个 C++即时模式 GUI 库）。

还有一些项目旨在创建 Rust 原生 GUI 库，例如`Druid`^(³⁷)和`OrbTk`^(³⁸)（后者是 ReduxOS 项目的一部分）。

值得一提的是 Tauri^(³⁹)。严格来说，Tauri 并非一个 GUI 库；它允许你构建桌面应用，并使用任何基于 Web 的技术来定义用户界面。UI 由嵌入式 Web 浏览器引擎渲染，前端与基于 Rust 的核心交互，该核心控制着原生平台。这与流行的 Electron 框架的概念类似。

在 Rust 中有如此多的选项可用于构建 TUI 和 GUI。根据项目的复杂程度和你偏好的 API 设计，你几乎总能找到适合项目需求的库。

## 3.15 结论

在本章中，你创建了三个项目，作为简单`catsay`程序的视觉界面。第一个应用`catsay-tui`使用了`ncurses`来创建基于文本的用户界面。你学习了如何处理基于文本的用户界面的输入和输出，以及如何通过多步骤对话框对其进行自定义。接着，你转向了一个完整的 GUI，创建了`catsay-gui`项目，该项目使用`gtk`绑定从 Rust 构建了一个简单的 GUI。之后，你继续进行了`catsay-gui-glade`项目，在此项目中你使用了更复杂的基于 XML 的编辑器来定义 UI 呈现，然后从 Rust 端关联了行为逻辑。

脚注 1   2   3   4   5   6   7   8   9   10   11   12   13   14   15   16   17   18   19   20   21   22   23   24   25

