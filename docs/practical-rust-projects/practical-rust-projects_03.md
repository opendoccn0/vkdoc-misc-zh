# 2. 构建命令行程序

命令行程序（也称为 CLI，即命令行界面）可能是 Rust 最自然的应用场景之一。CLI 是一种在命令行中运行的软件，通过文本输入和输出来与之交互。当编译第一个"Hello World"程序时，你已经构建了一个命令行程序。典型的命令行程序通常接收参数、标志，有时也通过标准输入获取输入数据，然后执行核心算法，最后将结果输出到标准输出或文件。所有这些操作都得到了 Rust 标准库以及 Rust 社区包注册表 `crates.io` 上第三方 crate 的良好支持。

用 Rust 构建 CLI 有几个优势。首先，`crates.io` 上丰富的库资源让你无需重复造轮子即可实现许多功能。其次，与其他流行的脚本语言相比，其卓越的性能和安全性保障能够帮助你减少性能瓶颈和程序错误。最后，Rust 程序可以编译成单个、体积小巧、包含二进制代码且与特定平台相关的机器码文件，便于分发，用户无需在系统上安装语言运行时环境。

`ripgrep`^(⁴) 项目就是一个 Rust CLI 的典范。它是一个面向行的搜索工具，类似 GNU `grep`、`ack` 或 The Silver Searcher。`ripgrep` crate 具有卓越的性能，在许多基准测试中甚至超越了基于 C 语言的 GNU `grep`^(⁵)。该项目充分利用了 `crates.io` 上的许多现有库，例如 `regex` crate（负责正则表达式的解析、编译和执行）和 `clap` crate（负责命令行参数解析）。这是一个完美诠释 Rust 如何高效构建高性能软件的范例。

## 2.1 你将要构建什么？

`Cowsay` 是一个有趣的小型命令行程序，最初用 Perl 编写。它接收一条文本消息，然后渲染出一只 ASCII 艺术风格的牛（说实话，我觉得它更像一匹马），让这只牛在对话气泡中说出那条消息（图 2-1）。虽然这个程序看似无用，但在 Unix 服务器管理员中仍然相当流行，他们用它向用户打印轻松愉快的欢迎消息。

![](img/484794_2_En_2_Fig1_HTML.jpg)

一张截图展示了两个命令行，以及一个由键盘符号组成的牛的图形。文本显示：`% cow say`，"Hello world" 用双引号括起，下方有一条实线。`< Hello world >` 位于尖括号中，下方有一条虚线。

**图 2-1** `cowsay` 的输出示例

`Cowsay` 的算法非常简单，因此以它为例，你可以专注于构建命令行程序的机制和工具。由于猫是"互联网的非官方吉祥物"^(⁶)，你将构建一个 `catsay` 工具，让一只猫说出你想表达的消息。它的功能将包括：

*   将消息字符串作为位置参数^(⁷)接收。
*   支持 `-h/--help` 标志以打印帮助信息。
*   支持 `-d/--dead` 标志，使猫的眼睛变成 `xx`，这是表示死亡眼神的滑稽表情。
*   彩色打印输出。
*   错误处理时将错误信息打印到 STDERR。
*   接受 STDIN 以支持管道输入，并将输出通过管道传输给其他程序。
*   执行集成测试。
*   打包并发布到 `crates.io`。

## 2.2 创建二进制项目

虽然你可以直接编写一个 `.rs` 文件并用 `rustc` 编译，但用这种方式处理依赖关系将是一场噩梦。因此，我们将使用 Rust 的包管理器 Cargo 来管理 Rust 项目并处理依赖关系。Cargo 能够创建两种类型的项目：二进制项目和库项目。库用于构建旨在作为其他程序构建块的包。二进制文件是独立使用的独立程序，这正是你将在本章中构建的内容。要创建一个名为 `catsay` 的二进制程序，请在终端中运行以下命令：

```
$ cargo new --bin catsay
```

`--bin` 标志代表"binary"（二进制），它告诉 Cargo 将包创建为一个二进制可执行文件。你可以省略此标志，因为它是默认值。命令运行后，你应该会看到以下输出：

```
Created binary (application) 'catsay' package
```

该命令会创建一个 `catsay` 文件夹和一些基本文件，包括一个 `git` 仓库，结构如下：

```
catsay
|-- Cargo.toml
|-- .git
|-- .gitignore
+-- src
+-- main.rs
```

用你喜欢的任何文本编辑器打开 `main.rs`，你应该会看到由 `cargo` 创建的 Hello World 程序模板。要运行这个 Hello World 示例，首先通过运行以下命令进入 `catsay` 文件夹：

```
$ cd catsay
```

然后运行以下命令，让 `cargo` 编译并运行该程序：

```
$ cargo run
```

你应该会看到类似如下的输出：

```
Compiling catsay v0.1.0
Finished dev [unoptimized + debuginfo] target(s) in 1.77s
Running `target/debug/catsay`
Hello, world!
```

## 2.3 使用 `std::env::args` 读取命令行参数

你要实现的第一件事是打印一只 ASCII 艺术猫的代码，这只猫会说出你作为参数传递的任何字符串。预期的输出如下所示：

```
$ cargo run -- "Hello I'm a cat"
Compiling catsay v0.1.0
Finished dev [unoptimized + debuginfo] target(s) in 1.18s
Running `target/debug/catsay 'Hello I'\"m a cat"`
Hello I'm a cat
\
\
/\_/\
( o o )
=( I )=
```

**注意**

`cargo run` 后面的 `--` 表示选项（对 `cargo` 而言）的结束；`--` 之后的所有参数都将传递给 `main.rs` 中的主程序，该程序会被编译成二进制文件 `target/debug/catsay`。在程序输出开始之前，你看到的 Cargo 输出的最后一行将是：

`Running 'target/debug/catsay 'Hello I'\"m a cat"`

输入 `"Hello I'm a cat"` 被传递给了 `target/debug/catsay`。同时请记住，"Compiling ..."、"Finished ..." 和 "Running ..." 这些行是 Cargo 自身的日志。我们程序的输出从 "Running ..." 行之后开始。

使用 `println!()` 打印文本和猫是非常直接的，但如何真正读取命令行参数呢？感谢 Rust 标准库，你可以使用 `std::env::args()` 来读取参数。将 `src/main.rs` 中的代码替换如下：

```
// src/main.rs
fn main() {
let message = std::env::args().nth(1)
.expect("Missing the message. Usage: catsay <message>");
println!("{}", message);
println!(" \\");
println!("  \\");
println!("     /\\_/\\");
println!("    ( o o )");
println!("    =( I )=");
}
```

`std::env::args()` 函数返回一个命令行参数的迭代器。你可以对其调用 `.nth()` 函数来获取第 *n* 个参数。第零个参数是二进制文件本身的名称，即 `catsay`。第一个参数是你正在查找的字符串参数，因此你可以调用 `.nth(1)` 来获取它。`.nth()` 函数可能失败（例如，如果 *n* 大于参数数量）。因为它返回一个 `Option`，你需要调用 `.unwrap()` 或 `.expect()` 来获取包含的值。然后，将此值赋给一个名为 `message` 的变量，并使用 `println!()` 将其与猫的 ASCII 艺术图形一起打印出来。



## 2.4 使用 `Clap` 处理复杂参数

`std::env::args()` 对于只有少数选项的小型程序来说效果不错。但一旦选项越来越多，手动解析就会变得繁琐。例如，你可能希望标记同时具有长格式和短格式，比如 `--version` 和 `-v`。长格式更利于可读性，而当你熟悉选项后，短格式能帮你少敲几个键。或者，我们可能还需要带值的可选参数（例如 `--option value`）。这类参数在命令行工具中非常普遍，但每次都从头实现确实令人头疼。一个解决方案是使用 `clap` crate。^(⁸) 你可以在 Rust 代码或 YAML 中声明参数的名称和类型，然后 `clap` 会根据你的规范生成命令行解析器。它还会自动添加一些通用选项，比如 `--help` 信息。

为了让我们的工作更轻松，我们将使用 `clap` crate 的 *derive* 特性。`derive` 特性添加了一个 `derive` 宏，可以自动为任何结构体生成一些解析代码。你可以定义一个包含参数名称和类型定义的结构体，然后用 `#[derive(Parser)]` 对其进行注解。`clap` crate 定义的一个宏会为该结构体自动生成所需的命令行参数解析代码。解析器会以你定义的结构体格式输出解析后的参数。这比手动编写所有解析代码更具声明性，并且解析器输出的结构体比单独的变量更易于操作。

要使用 `clap`，请通过运行以下命令将 `clap` crate 添加到 `Cargo.toml` 文件的 `[dependencies]` 部分：

```
cargo add clap --features derive
```

你的 `Cargo.toml` 文件应该类似于以下内容（可能带有一些额外的注释）。请确保 `clap` 版本一致。如果你搞砸了上面的命令，或者不想运行它，你也可以随时手动修改：

```
#### Cargo.toml
[package]
name = "catsay"
version = "0.1.0"
edition = "2021"
[dependencies]
clap = { version = "4.2.1", features = ["derive"] }
```

添加依赖项后，将 `src/main.rs` 修改为以下内容：

```
// src/main.rs
use clap::Parser;
#[derive(Parser)]
struct Options {
message: String // [1]
}
fn main() {
let options = Options::parse(); // [2]
let message = options.message;
println!("{}", message);
// ... 打印猫
}
```

在 `[1]` 中，你定义了一个名为 `Options` 的结构体（不要与 `std::option::Option` 混淆），它有一个名为 `message` 的 `String` 类型字段。该结构体使用了自定义派生属性 `#[derive(Parser)]` 进行注解，表明该结构体就是我们的命令行参数定义。`Parser` derive 宏会相应地生成参数解析器。要在 `main()` 中使用这个解析器来解析参数，你可以调用 `Options::parse()`，它会返回一个填充了已解析参数值的 `Options` 结构体。然后，你可以通过访问该结构体的相应字段（例如 `options.message`）来访问单个参数。

让我们看看实际效果如何。`clap` 免费为你提供的一个好东西是自动生成的 `--help` 命令：

```
$ cargo run -- --help
Finished dev [unoptimized + debuginfo] target(s) in 0.11s
Running 'target/debug/catsay --help'
Usage: catsay <MESSAGE>
Arguments:
  <MESSAGE>
Options:
  -h, --help  Print help
```

如你在帮助信息中所见，在 `Arguments` 部分下有一个名为 `<MESSAGE>` 的位置参数。

如果你忘记提供 `message` 参数，`clap` 足够智能地显示一条错误信息：

```
$ cargo run
Finished dev [unoptimized + debuginfo] target(s) in 0.11s
Running 'target/debug/catsay'
error: The following required arguments were not provided:
  <MESSAGE>
Usage: catsay <MESSAGE>
For more information, try '--help'.
```

但是，当前的帮助信息只告诉用户有一个名为 `message` 的参数，但没有说明它的用途。新用户也不清楚该参数的格式应该是什么。为了改进帮助信息，你可以为该字段添加描述并设置默认值。如果用户没有提供 `message` 参数，则使用默认值。默认值也作为该字段格式的示例。要为 `message` 参数添加描述和默认值，请按如下方式修改 `src/main.rs` 中的 `Options` 结构体：

```
// src/main.rs
// ...
struct Options{
#[clap(default_value = "Meow!")]
/// What does the cat say?
message: String,
}
// ...
```

默认值是通过使用 `#[clap(default_value=" Meow!")]` 注解该字段来设置的。下一行看起来像是 Rust 中的注释，但它以三斜杠“/”开头，而不是双斜杠。这是一个文档注释，通常用于 Rust 文档（例如，使用 `rustdoc` 工具生成文档）。`Clap` 将其用作该字段的描述。

现在帮助信息变成了：

```
Usage: catsay [MESSAGE]
```

**Arguments:**

```
[MESSAGE]  What does the cat say?  [default: Meow!]
```

**Options:**

```
-h, --help  Print help
```

## 2.5 添加布尔标志

`Clap` 也能轻松添加*布尔标志*，也称为开关或切换键，用于打开或关闭某个功能。`Cowsay` 有一个名为 `--dead` (`-d`) 的标记，它会将牛的眼睛从 `o` 符号更改为 `x`，这是一种经典的表示死亡的喜剧效果。你可以通过在 `src/main.rs` 的 `Options` 结构体中添加以下字段来轻松实现这一点：

```
// src/main.rs
// ...
struct Options {
// ...
#[clap(short = 'd', long = "dead")]
/// Make the cat appear dead
dead: bool,
}
```

你添加了一个名为 `dead` 的 `bool` 类型字段。你可以通过使用以下方式注解该字段来分配标志的长格式和短格式：

```
#[clap(short = 'd', long= "dead")]
```

如果你现在运行 `cargo run -- --help`，帮助信息应该包含新添加的 `--dead` 标志：

```
Options:
  -d, --dead  Make the cat appear dead
  -h, --help  Print help
```

目前该标志还没有任何作用。要根据标志改变应用程序的行为，你可以按如下方式修改 `src/main.rs` 中的 `main()` 函数：

```
// src/main.rs
//...
fn main() {
let options = Options::parse();
let message = options.message;
let eye = if options.dead { "x" } else { "o" }; // [1]
println!("{}", message);
println!(" \\");
println!(" \\");
println!(" /\\_/\\");
println!(" ( {eye} {eye} )"); // [2]
println!(" =( I )=");
}
```

当标志具有 `bool` 类型时，其值由其是否存在决定。如果标志存在，其值为 `true`，否则值为 `false`。在 `[1]` 中，你根据 `options.dead` 是 `true` 还是 `false`，将 `eye` 变量赋值为 “`o`” 或 “`x`”。然后，在 `[2]` 中，你使用 `println!()` 将“`{eye}`”部分替换为所需的眼部字符。

如果提供了布尔选项标志，其值为 true，否则为 false，但还有其他类型的参数。另一种常见情况是接受一个名称和一个值（例如 `--name value`）。这将在第 2.8 节中简要讨论。让我们先将注意力转向处理输出。



## 2.6 输出到标准错误（STDERR）

到目前为止，你一直使用 `println!()` 输出内容，它会将信息打印到标准输出（STDOUT）。然而，在类 Unix 系统中，还存在一个用于打印错误信息的标准错误流（STDERR）。Rust 提供了与 `println!()` 对应的 STDERR 版本，即 `eprintln!()`（前缀 `e` 代表“错误”）。例如，当用户试图让猫发出“汪汪”声时，可以这样打印错误信息：

```
// src/main.rs
fn main() {
// ...
if message.to_lowercase() == "woof" {
eprintln!("猫不应该像狗一样叫。")
}
// ...
}
```

你可以通过将 STDOUT 和 STDERR 重定向到不同文件来测试：

```
cargo run "woof" 1> stdout.txt 2> stderr.txt
```

使用 `cat` 命令可以查看这些文件的内容：

```
$ cat stdout.txt
woof
\
\
/\_/\
( o o )
=( I )=
$ cat stderr.txt
正在编译 catsay v0.1.0 (~/catsay)
已完成 dev [未优化 + 调试信息] 目标，耗时 1.89 秒
运行 'target/debug/catsay woof'
猫不应该像狗一样叫。
```

有趣的是，`cargo run` 会将其日志（即“正在编译...，已完成...”消息）打印到 STDERR。这就是为什么在 `stderr.txt` 文件中，你会在自己的错误信息之前看到 `cargo` 的日志。如果你希望在每行末尾不换行打印，可以使用 `print!()` 和 `eprint!()` 替代。

## 2.7 彩色输出

如今，终端（或终端模拟器）通常支持彩色输出。因此，你可以使用 `colored` crate 让 `catsay` 变得更加多彩。首先，运行以下命令将 crate 添加到 `Cargo.toml` 文件中：

```
cargo add colored
```

确认 crate 已添加至你的 `Cargo.toml` 文件，并确保版本号与以下内容一致：

```
// Cargo.toml
[dependencies]
// ...
colored = "2.0.0"
```

`colored` crate 定义了一个 `Colorize` 特征，该特征在 `&str` 和 `String` 类型上实现。该特征提供了多种可链式调用的着色函数，如下所示：

*   文本着色：`.red()`、`.green()`、`.blue()` 等。
*   背景着色：`.on_red()`（即红色背景上的文本）、`.on_green()`、`.on_blue()` 等。
*   亮色版本：`.bright_red()`、`.on_bright_green()` 等。
*   样式化：`.bold()`、`.underline()`、`.italic()` 等。

按如下方式修改 `src/main.rs`，以使用这些着色函数：

```
// src/main.rs
use colored::Colorize;
//...
fn main() {
// ...
println!(
"{}",
message.bright_yellow().underline().on_purple()
);
println!(" \\");
println!(" \\");
println!(" /\\_/\\");
println!(" ( {eye} {eye} )", eye=eye.red().bold());
println!(" =( I )=");
}
```

这将使消息文本显示为亮黄色并带下划线，背景为紫色。猫的眼睛则是血红色且加粗。再次运行 `cargo run`，输出应如图 2-2 所示。

![](img/484794_2_En_2_Fig2_HTML.png)

截图显示了 3 行命令，以及一个使用键盘符号绘制而成的猫的示意图。文本内容为：% cargo run 2 dashes。已完成运行。Dev，未优化 + 调试信息，方括号内，目标耗时 0.06 秒。目标 forward slash debug forward slash cat say，引号内。

**图 2-2** 彩色 `catsay` 的输出示例

## 2.8 从文件读取猫的图片

命令行应用程序的另一个常见操作是读取文件。`Cowsay` 有一个 `-f` 选项，允许你传入自定义的牛图片文件。你将实现一个简化版本，以此学习在 Rust 中如何读取文件。

首先，添加一个可选参数，以便指定图片文件的路径：

```
// src/main.rs
// ...
#[derive(Parser)]
struct Options {
// ...
#[clap(short = 'f', long = "file")]
/// 从指定文件加载猫的图片
catfile: Option,
}
// ...
```

关于这段代码片段，有几个要点需要注意：

*   在 `#[clap(...)]` 注解中，选项的短格式和长格式名称（`-f/--file`）与 `Options` 结构体中的字段名（`catfile`）不同。你可以为用户提供友好的选项和标志名称，同时保持变量名的意义清晰。
*   在 `Option<T>` 中，我们使用的是 `std::path::PathBuf` 而非原始字符串。`PathBuf` 可以帮助我们更稳健地处理文件路径，因为它隐藏了操作系统表示路径方式的许多差异（例如正斜杠与反斜杠的区别）。
*   这个 `catfile` 选项是可选的，因此它被包装在 `Option<T>` 中。如果未提供该字段，它将只是 `Option::None`。

> **注意** 还有其他选项类型，例如 `Vec<T>` 表示参数列表，以及 `u64` 表示某个参数的出现次数；例如 `-v`、`-vv` 和 `-vvv` 通常用于设置详细程度。

现在，如果你再次运行 `cargo run -- --help`，应该会看到一个新的“OPTIONS”部分：

```
$ cargo run -- --help
...
用法：catsay [选项] [消息]
参数：
[MESSAGE]  猫会说什么？[默认值：Meow!]
选项：
-d, --dead            让猫看起来像死了
-f, --file   从指定文件加载猫的图片
-h, --help            打印帮助信息
```

一旦设置了 `--file` 选项，你就可以在 `main()` 中读取指定路径的文件，以加载外部文件并渲染它。按如下方式修改 `src/main.rs`：

```
// src/main.rs
fn main() {
// ...
match &options.catfile {
Some(path) => {
let cat_template = std::fs::read_to_string(path)
.expect(
&format!("无法读取文件 {:?}", path)
);
let eye = format!("{}", eye.red().bold());
let cat_picture = cat_template.replace("{eye}", &eye);
println!(
"{}",
message.bright_yellow().underline().on_purple()
);
println!("{}", &cat_picture);
},
None => {
// ... 像之前一样打印猫
}
}
}
```

在这个例子中，你使用了 `match` 语句来检查 `options.catfile` 是 `Some(PathBuf)` 还是 `None`。如果是 `None`，则像之前一样打印默认的猫。但如果它是 `Some(PathBuf)`，则使用 `std::fs::read_to_string(path)` 将文件内容读取到一个字符串中。你可以在清单 2-1 中看到一个 `catfile` 的示例。为了支持不同的眼睛，在眼睛的位置使用了占位符 `{eye}`。但是你不能简单地使用 `format!()` 将其替换为 `o` 或 `x`，因为 `format!()` 需要在编译时知道格式化字符串，而 `cat_template` 字符串是在运行时加载的。因此，你需要使用 `String.replace()` 函数将眼睛占位符替换为 `o` 或 `x`。

```
\
\                  / )
\ (\__/)         ( (
){eye} {eye} (          ) )
={  Y   }=       / /
)     `-------/ /
(               /
\              |
,'\       ,    ,'
`-'\  ,---\   | \
_) )    `. \ /
(__/       ) )
(_/
```

**清单 2-1** 一个示例 catfile

为了测试这个功能，请将类似上述的 `catfile` 示例保存到项目根目录下，命名为 `catfile.txt`，然后运行以下命令：

```
cargo run -- -f catfile.txt
```



## 2.9 错误处理

到目前为止，你一直在可能失败的函数上使用 `unwrap()` 或 `expect()`（例如 `std::fs::read_to_string`）。当返回值为 `Result::Err` 时，对其使用 `unwrap()` 会导致程序因 `panic!()` 而崩溃。这并不总是可取的，因为你将失去从失败中恢复或提供更佳错误消息以便用户了解情况的能力。`human_panic` crate^(⁹) 可以帮助你生成更易于人类阅读的恐慌消息，但它仍然会硬性崩溃程序。一个更好的方法是使用 `?` 运算符。

通过将 `std::fs::read_to_string(path).expect(...)` 改为 `std::fs::read_to_string(path)?`（注意末尾的 `?`），代码的行为将如下所示（注意：仅此更改尚无法编译）：

```
let cat_template = match std::fs::read_to_string(path) {
    Ok(file_content) => file_content,
    Err(e) => return e.into(), // e: std::io::Error
};
```

`?` 运算符对 `read_to_string()` 返回的 `Result` 执行 `match`。如果值是 `Ok()`，它会解包其中的值。如果值是 `Err()`，函数会提前返回，并带上包装好的错误，该错误可能会转换为包装函数的错误类型。如果你的函数有多个潜在的失败点，这尤其有用。其中任何一个失败都会导致函数因 `Err()` 提前返回，然后函数调用者可以处理该错误，或进一步将错误上报给它的调用者。

然而，你可能注意到 `main()` 函数当前不返回任何东西，如果你刚开始使用 `?` 运算符，代码将无法编译。通过使用 `?` 运算符，`main()` 函数可能会返回一个 `std::io::Error`。为了处理这种情况，其函数签名必须改为 `fn main() -> Result<(), Box<dyn std::error::Error>>`。如果 `main()` 函数成功完成，它不返回任何东西；因此，`Result<T, E>` 中的 `T` 类型是 `()`。`E` 是一个看起来奇怪的 `Box<dyn std::error::Error>`。这是一个装箱的特征对象，这意味着任何实现了 `std::error::Error` 特征的类型都可以在这里使用。你可以将这个类型看作是一个容器，它可以存放任何实现了 `std::error::Error` 特征的类型。通过使用这个特征对象，你可以在 `main()` 函数中使用多个 `?`，每个返回不同类型的错误，它们都会被放入 `Box` 中。另外，别忘了在函数末尾返回一个 `Ok(())` 以满足函数签名中的 `T`。修改 `src/main.rs` 文件，使 `main()` 函数具有正确的函数签名，如下所示：

```
// src/main.rs
// ...
fn main() -> Result<(), Box<dyn std::error::Error>> {
    // ...
    let cat_template = std::fs::read_to_string(path)?;
    // ...
    Ok(())
}
```

如果你现在通过提供一个无效的文件路径来触发错误，你应该会看到如下错误消息：

```
cargo run -- -f no/such/file.txt
Finished dev [unoptimized + debuginfo] target(s) in 0.05s
Running 'target/debug/catsay -f no/such/file.txt'
Error: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

如果你想定义一个更友好的错误，你可以使用 `anyhow` crate（清单 2.9）。首先，通过运行 `cargo add anyhow` 添加 `anyhow` crate。它应该会像这样添加到 `Cargo.toml` 文件中：

```
// Cargo.toml
[package]
// ...
[dependencies]
// ...
anyhow = "1.0.70"
```

`anyhow` crate 提供了一个 `Context` 特征，它用一个人类可读且面向用户的错误解释（称为上下文）来包装原始错误。你可以选择查看机器可读的错误以尝试恢复，或者简单地将人类可读的上下文呈现给用户。要使用 `Context`，你可以在 `std::result::Result` 上调用 `with_context()` 函数，以便定义上下文消息。以下是你如何修改 `src/main.rs` 为错误添加上下文：

```
// src/main.rs
use anyhow::{Context, Result};
// ...
fn main() -> Result<()> {
    // ...
    std::fs::read_to_string(path)
        .with_context(|| format!("Could not read file {:?}", path))?;
    // ...
    Ok(())
}
```

注意，`Result<T, E>` 中的 `E` 类型现在不见了。实际上，来自 `std` 的 `Result` 被 `anyhow::Result` 遮蔽了。这个结构体包含了来自 `read_to_string()` 的 `std::io::Error` 和“无法读取文件 *文件名*”的错误消息（即上下文）。`anyhow` crate 允许你忽略要使用的具体错误类型细节，并轻松地将所有信息放入一个包含不同上下文数据的单一 `Result` 类型中。

现在错误消息看起来更好了：

```
$ cargo run -- -f no/such/file.txt
// ... 常规 cargo 编译输出
Error: Could not read file "catfiles.txt"
Caused by:
    No such file or directory (os error 2)
```

**提示：** `anyhow` crate 及其上下文远不止打印一条友好的人类可读错误消息。如果我们有一个函数调用链，我们可以有一个嵌套的错误链；每个错误都有一个与其抽象层级相关的上下文。它还提供了操作错误链和回溯的符合人体工程学的方法。与内置的 `std::error::Error` 相比，它还能更容易地从通用 `Error` 向下转换为特定类型。如果你的命令行程序变得越来越复杂，值得考虑使用 `anyhow`。

## 2.10 管道传输到其他命令

管道是类 Unix 操作系统中最强大的功能之一，一个命令的文本输出可以直接作为另一个命令的输入发送。这允许命令行程序以模块化方式设计，并且多个程序无需专门协议即可轻松协同工作。为了使 `catsay` 工具支持管道，你需要对程序进行一些修改。

### 不带颜色输出到标准输出

将输出通过管道传输到其他程序的第一个障碍来自着色。在前一节中，你使用了 `colored` crate 为标准输出添加颜色。它的工作原理是向输出中添加 ANSI 颜色转义码，终端解释这些颜色码并将颜色应用于文本。你可以通过将输出管道传输到文件来查看原始颜色码：

```
cargo run > output.txt
```

`output.txt` 的内容应该如下所示：

```
^[4;45;93mMeow!^[[0m
\
\
/\_/\
( ^[[1;31mo^[[0m ^[[1;31mo^[[0m )
=( I )=
```

虽然并非所有命令行工具都能处理这些颜色码，但很多都能处理（事实上，取决于你的开发环境，你可能会很难找到一个能像刚刚那样显示文件的文本编辑器）。它们可能会将颜色码视为原始字符，从而导致意外行为。为了避免这种情况，你可以将 `NO_COLOR` 环境变量设置为 `1` 来关闭着色。这个 `NO_COLOR` 环境变量是一个非正式标准^([¹⁰)，用于切换着色开关。`colored` crate 以及许多其他命令行工具或库已经实现了这个标准。

如果你运行 `NO_COLOR=1 cargo run`，应该不会再看到颜色了。如果你将输出管道传输到文件，也会注意到颜色码不再出现。如果你希望将着色输出管道传输到其他命令行程序，这会很方便。



### 接受标准输入（STDIN）

从标准输入（STDIN）获取输入是与其它程序交互的另一种方式。你可以让 `catsay` 从 STDIN 读取字符串作为消息参数。可以创建一个 `--stdin` 开关来启用此行为。例如，你可以从 `echo` 命令行工具接收字符串，该工具会将字符串输出到标准输出（STDOUT）：

```
echo -n "Hello world" | catsay --stdin
```

`echo` 命令的 `-n` 标志用于指示 `echo` 不要在 STDOUT 输出末尾添加换行符。

你可以在 `src/main.rs` 的 `Options` 结构体中添加一个布尔标志 `--stdin`：

```
// src/main.rs
#[derive(Parser)]
struct Options {
// ...
#[clap(short = 'i', long = "stdin")]
/// 从 STDIN 读取消息，而非从参数读取
stdin: bool,
}
```

然后，在 `main()` 函数中，每当 `options.stdin` 为 `true`（即使用了 `--stdin` 参数）时，你需要从 STDIN 读取消息。如果 `options.stdin` 为 `false`，则保持原有行为，从 `options.message` 参数读取消息。按如下方式修改 `src/main.rs` 以实现这一新逻辑：

```
// src/main.rs
use std::io::{self, Read};
// ...
fn main() -> Result {
let options = Options::parse();
let mut message = String::new(); // [2]
if options.stdin {
io::stdin().read_to_string(&mut message)?; // [1]
} else {
message = options.message;
};
// ...
}
```

在第 [1] 行，你使用 `io::stdin().read_to_string()` 从 STDIN 读取数据并存储到字符串 `message` 中。`read_to_string()` 函数不会直接返回字符串。相反，它会将字符串复制到传递给它的 `&mut String` 参数中。由于参数必须是可变的，函数才能修改它，因此你需要在第 [2] 行添加 `mut`。

这使得你可以从标准输入读取消息。通过管道与其他程序交互的能力将使你的程序更加灵活和可扩展。如果你现在将 `echo` 的输出通过管道传递给 `catsay`，你应该能看到类似下面的输出：

```
$ echo -n "Hello World" | cargo run -- --stdin
Finished dev [unoptimized + debuginfo] target(s) in 0.03s
Running 'target/debug/catsay --stdin'
Meow!
\
\
/\_/\
( o o )
=( I )=
```

### 集成测试

自动化测试是提高代码质量和及早发现错误的重要工具。到目前为止，你一直在 `src/main.rs` 的 `main()` 函数中编写所有代码。但这不太利于测试。为了对业务逻辑进行单元测试，最好将功能拆分为一个单独的库 crate，然后让我们的 `main.rs` 文件导入并使用该 crate。然后，你就可以对包含大部分业务逻辑的另一个 crate 进行内部单元测试。这类单元测试相对容易编写。你可以参考 Rust 官方文档或任何 Rust 入门书籍/课程来学习如何对代码进行单元测试。在本节中，我们将重点介绍如何编写特定于命令行程序的集成测试。

测试命令行程序通常涉及运行命令，然后验证其返回码以及 STDOUT/STDERR 输出。这可以通过编写 shell 脚本来轻松实现。但编写 shell 脚本意味着你必须实现自己的断言、测试结果汇总和报告，而 Rust 在其单元测试框架中已经支持了这些功能。`std::process::Command` 结构体和 `assert_cmd`^(¹¹) crate 将帮助我们测试程序。

首先，运行命令

```
$ cargo add assert_cmd
```

来添加新的 crate。它应该与这里的版本匹配（如果不匹配，请更新）：

```
#### Cargo.toml
[package]
name = "catsay"
version = "0.1.0"
edition = "2021"
[dependencies]
// ...
assert_cmd = "2.0.10"
```

接下来，在项目的根目录下创建一个名为 `tests` 的文件夹来存放测试文件。然后，创建一个名为 `integration_test.rs` 的文件，并将以下代码粘贴进去：

```
// tests/integration\_test.rs
use std::process::Command; // 运行程序
use assert_cmd::prelude::*; // 为 Command 添加方法
#[test]
fn run_with_defaults() {
Command::cargo_bin("catsay")
.expect("binary exists")
.assert()
.success();
}
```

你使用 `use` 命令引入了两个不同的模块：`std::process::Command` 和 `assert_cmd::prelude::*`。`std::process::Command` crate 提供了一个 `Command` 结构体，可以帮助我们在新生成的进程中运行程序。`assert_cmd::prelude::*` 模块导入了一些有用的 trait，这些 trait 扩展了 `Command` 使其更适合集成测试，例如 `cargo_bin()`、`assert()` 和 `success()`，稍后将讨论这些方法。

在测试函数 `run_with_defaults()` 中，你首先使用 `Command::cargo_bin()` 初始化命令，该函数接受一个由 cargo 构建的二进制文件名称，此处为 "catsay"。如果二进制文件不存在，它将返回一个 `Err(CargoError)`。因此，你需要使用 `.expect()` 解包它。然后你在命令上调用 `assert()`，这会生成一个 `Assert` 结构体。`Assert` 结构体提供了各种有用的函数，用于对执行命令的状态和输出进行断言。在这个例子中，使用了最基本的断言 `success()`，它检查命令是否成功执行。

你可以通过在终端中运行 `cargo test` 来运行此测试。你应该会看到如下输出：

```
$ cargo test
Compiling catsay v0.1.0
Finished dev [unoptimized + debuginfo] target(s) in 1.04s
Running target/debug/deps/catsay-bf24a9cbada6cbf2
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
Running target/debug/deps/integration_test- cce770f212f0b7be
running 1 test
test run_with_defaults ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filterd out
```

你刚编写的测试并不激动人心，除了确认代码能运行之外，并没有测试太多内容。下一步是检查 STDOUT，看它是否包含预期的输出。当你运行不带任何参数的 `catsay` 程序时，它会打印出一只猫说出 "Meow!"，因此你可以验证标准输出中是否包含 "Meow!" 字符串。为此，你可以使用 `assert_cmd` 提供的 `stdout()` 函数来获取 STDOUT 输出。然后，使用 `predicates` crate 提供的工具来验证 STDOUT 字符串是否包含你要找的内容。

通过运行以下命令添加 `predicates` crate：

```
$ cargo add predicates
```

现在 `Cargo.toml` 文件应该看起来像这样：

```
// Cargo.toml
[package]
// ...
[dependencies]
// ...
predicates = "3.0.2"
```

然后，按如下方式修改 `tests/integration_test.rs`：

```
// tests/integration_test.rs
// ...
use predicates::prelude::*;
#[test]
fn run_with_defaults() {
Command::cargo_bin("catsay")
.expect("binary exists")
.assert()
.success()
.stdout(predicate::str::contains("Meow!"));
}
```

你不仅可以测试正向案例，还可以测试负向案例和错误处理。例如，下一个示例检查程序是否正确处理了无效的 `-f` 参数：

```
#[test]
fn fail_on_non_existing_file()
-> Result> {
Command::cargo_bin("catsay")
.expect("binary exists")
.args(&["-f", "no/such/file.txt"])
.assert()
.failure();
Ok(())
}
```

你使用 `.args()` 函数向 `-f` 参数传递了一个无效文件 `no/such/file.txt`。这相当于调用 `catsay -f no/such/file.txt`。预期程序会因为读取文件失败而以错误状态退出。因此，你调用 `.assert().failure()` 来检查它是否真的失败了。

### 发布与分发程序

当你对程序感到满意后，你可能希望将其打包，以便任何人都可以轻松地安装并将其作为 shell 中的命令使用。有几种方法可以实现这一点。每种方法在用户使用的便捷性和开发者发布付出的努力之间都有一定的权衡。



#### 从源代码安装

如果在项目文件夹中运行 `cargo install –path ./`，Cargo 将以发布模式编译代码，然后将其安装到 `~/.cargo/bin` 文件夹中。接着，你可以将该路径添加到 `PATH` 环境变量中，`catsay` 命令就可以在你的 shell 中使用了。

**提示：** 可以通过设置 `CARGO_HOME` 环境变量来覆盖 Cargo 安装程序的位置。默认情况下，它被设置为 `$HOME/.cargo`。

你可以将代码发布到任何公共代码仓库服务（如 GitHub），甚至将其作为 tarball 发布在你管理的网页上，然后让用户下载源代码并运行 `cargo install --path ./`。但这种方法存在几个缺点：

*   用户很难自行找到该程序。
*   用户需要安装 Rust 工具链和一台性能强劲的计算机来编译源代码。
*   用户需要知道如何下载源代码并编译。
*   管理程序的不同版本很困难，并且升级也很麻烦。

#### 发布到 crates.io

如今，大多数 Rust 程序员都在 crates.io 上寻找包。因此，为了让你的程序更容易被发现，你可以将其发布到 crates.io。将程序发布到 crates.io 非常简单，用户只需运行 `cargo install <crate 名称>` 即可轻松下载和安装。

要能够在 crates.io 上发布，你需要拥有一个账户并获取一个访问令牌。以下是获取令牌的步骤：

*   在浏览器中打开 `https://crates.io`。
*   点击 **使用 GitHub 登录** 链接（你需要一个 GitHub 账户。如果还没有，请先在 `https://github.com/signup` 注册。）
*   添加一个电子邮件地址并进行验证。
*   登录 `crate.io` 后，点击右上角的头像，选择 **Account Settings**。
*   在 **API Tokens** 部分，你可以通过 **New Token** 生成一个令牌。复制该令牌并妥善保管。

拿到令牌后，你可以运行 `cargo login <token>`（将 `<token>` 替换为你刚刚创建的令牌），以授权 Cargo 代表你访问 crates.io。然后，你可以在项目目录中运行 `cargo package`，它会把你的程序打包成 crates.io 接受的格式。你可以查看 `target/package` 文件夹来了解生成了什么。

要发布到 `crates.io`，还需要一步：你需要在 `Cargo.toml` 文件中添加许可证和描述字段，并将所有代码提交到本地 git 仓库（如果需要，可以使用 `sudo apt install git` 安装 git）。MIT/Apache 许可证实际上允许任何人因任何原因使用你的代码，而无需保持开源；如果你对有哪些可用的许可证感兴趣，可以查看 `https://choosealicense.com/licenses/`。

```
#### Cargo.toml
[package]
// ...
license = "MIT OR Apache-2.0"
description = "一个猫咪说 cli 工具"
// ...
```

当包准备好后，只需运行 `cargo publish` 即可将其发布到 crates.io。

请记住，一旦代码上传到 crates.io，就会永久保留在那里，无法删除或覆盖。要更新代码，你需要在 `Cargo.toml` 中增加版本号并发布一个新版本。如果你意外发布了有问题的版本，可以使用 `cargo yank` 命令将其“撤回”。这意味着你的用户将无法再基于该版本创建新的依赖，但已有的依赖仍然可以正常工作。即使版本被撤回，代码仍然保持公开。因此，切勿在你的 crates.io 包中发布任何秘密信息（例如密码、访问令牌或任何个人信息）。

虽然发布到 crates.io 解决了可发现性问题，并免去了用户手动下载代码的负担，但代码在用户每次安装时仍需从头编译。因此，用户仍然需要在其机器上安装完整的 Rust 工具链。为了给用户提供更大的便利，我们可以将项目预编译成二进制文件并直接发布。

#### 构建用于分发的二进制文件

Rust 编译为机器码，并且默认进行静态链接，因此它不需要像 Java 虚拟机或 Python 解释器那样繁重的运行时。如果你运行 `cargo build ––release`，Cargo 会以发布模式编译你的程序，这意味着相比默认的调试模式，它具有更高的优化级别和更少的详细日志输出。你可以在 `target/release/catsay` 中找到构建好的二进制文件。这个二进制文件可以与使用与你相同平台的用户分享。他们无需安装任何东西即可直接运行它。

请注意“使用相同平台”这一假设。这是因为二进制文件可能无法在不同的 CPU 架构和操作系统组合上运行。理论上，你可以为目标平台进行交叉编译。例如，如果你在搭载 x86_64 CPU 的 Linux 机器上运行，我们可以为搭载 ARM 处理器的嵌入式设备编译程序。使用 Rust 进行交叉编译通常很简单，Cargo 内置了许多资源；请参阅 `https://rust-lang.github.io/rustup/cross-compilation.html`。还有 `cross`^(¹²) 项目，它通过将所有的交叉编译环境封装到 Docker 镜像中来解决这个问题。这会在 Docker 中启动一个轻量级虚拟机，其中配置了所有交叉编译工具链和库，以便交叉编译出最具可移植性的二进制文件。

或者，你也可以使用 `cargo-zigbuild`^(¹³)。这个 crate 使用 Zig（另一种以其交叉编译能力著称的编程语言）作为 Cargo 的链接器。这使得交叉编译更加容易。

如果你不想专门为了编译而搭建一台带 Docker 的 Linux 机器，你可以轻松地将这项任务交给托管的持续集成（CI）服务。如今，你可以轻松免费访问诸如 AWS CodePipelines 之类的 CI 服务，并将它们与 GitHub 连接起来。`trust`^(¹⁴) 项目提供了模板来设置 Travis CI 和 AppVeyor CI 管道，用于构建你的二进制文件。对于 Linux 构建，它实际上在底层使用了 `cross`。对于 Windows 构建，它依赖于基于 Windows 的 AppVeyor CI。

一旦构建好二进制文件，你就可以将其放到网上供用户下载。但通常不同的平台有特定的包格式，这些格式配有包仓库和包管理器。用户可以使用它们轻松地搜索、下载、安装和更新二进制文件。例如，macOS 有 Homebrew formulae，Debian 使用 `apt` 处理 `.deb` 包，RedHat Linux 使用 `yum` 处理 `.rpm` 包。为了让你的程序更易于被发现和更新，将其提交到每个包仓库是个好主意。不同平台的打包和提交方式不同，这超出了本书的范围。你可以在 crates.io 上找到一些辅助工具来帮助你打包成特定格式；例如 `cargo-deb` 和 `cargo-rpm`。



## 2.13 本章小结

在本章中，你学习了如何在 Rust 中构建命令行程序。你首先了解了如何创建二进制项目并读取简单的命令行参数。接着，你改进了命令行解析器，并开始使用 `Clap` 解析更复杂的参数。你研究了如何添加位置参数、布尔标志和选项，以及如何为它们添加描述和默认值。你还学习了如何构建常见的命令行特性，例如着色、读取文件、接受标准输入，以及输出到标准输出和标准错误。然后，你对命令行程序进行了集成测试。最后，你了解了发布和分发程序的多种方式。

脚注 1  2  3  4  5  6  7  8  9  10  11

