# 4. 使用 WebAssembly 实现高性能 Web 前端

我们刚刚看到了 `Rust` 如何帮助我们编写桌面程序的图形用户界面。但如果我们要编写交互式网站呢？`Rust` 在这一领域同样表现出色。随着 `WebAssembly`^(⁴⁰)（缩写为 `Wasm`）的引入，你可以将 `Rust` 程序编译，使其与 `JavaScript` 一起在浏览器中运行。

## 4.1 什么是 WebAssembly？

`WebAssembly` 是一种用于基于栈的虚拟机上执行的二进制指令格式的开放标准。其最初的设计目标是在网络浏览器中提供接近原生的性能。你可以将其视为网络的汇编语言。`WebAssembly` 是万维网联盟（`W3C`）的推荐标准，并且已在所有主流浏览器中实现。

`WebAssembly` 旨在以接近原生的速度运行。它不需要你使用垃圾回收器（`GC`）。^(⁴¹) 它可以作为许多语言（如 `C`、`C++` 和 `Rust`）的编译目标。因此，你可以用你偏爱的高级编程语言编写前端应用程序，并获得可预测的性能。

你可能想要使用 `Rust` 编译成 `WebAssembly` 的原因有几点：

-   在浏览器中享受 `Rust` 的高级语法和底层控制能力。

-   由于 `Rust` 的最小化运行时，下载小巧的 `.wasm` 二进制文件可以节省带宽。

-   重用大量现有的 `Rust` 库。

-   通过 `wasm-pack` 工具链使用熟悉的前端 Web 工具，如 `ES6` 模块、`npm` 和 `webpack`。

关于 `WebAssembly` 也有一些常见的误解：

-   `WebAssembly` 并非旨在取代 `JavaScript`。它被设计为与 `JavaScript` 协同运行，简化浏览器中的某些任务，并在需要时提供额外的性能。

-   `WebAssembly` 并不局限于浏览器，尽管那是最初的目标。`WebAssembly` 运行时理论上可以在任何地方运行，例如服务器或物联网（`IoT`）设备中。这些应用也能从运行时的隔离保证中受益。这种作为更安全的容器/虚拟机技术的用途目前正经历着巨大的增长。^(⁴²)

`WebAssembly` 的一个常见用途是加速基于 `JavaScript` 的 Web 应用程序中的性能瓶颈。用户界面（`UI`）可以用 `HTML`、`CSS` 和 `JavaScript` 构建，而 CPU 密集型任务或函数则用 `WebAssembly` 编写。计算的结果随后可以传回给 `JavaScript` 进行显示。

一些框架将这个想法更进一步，让你可以用 `Rust` 编写整个前端应用程序，例如 `Sycamore`、`Yew` 或 `Percy`。它们通常从其他流行的前端框架（如 `React` 和 `Elm`）中汲取灵感，并使用虚拟 `DOM`。^(⁴³) `Rust` 代码被编译成 `Wasm`，并通过查找虚拟 `DOM` 和真实 `DOM` 之间的差异，然后相应地调整真实 `DOM` 来渲染到屏幕上。这是一种相对高效且快速的方法，因为只需要重新渲染发生变化的元素。

## 4.2 你在构建什么？

首先，你将构建一个简单的 `Hello World` 应用。这个应用将通过 `Rust` 创建一个浏览器 `alert()` 弹窗。这个示例将向你展示启动并运行 `WebAssembly` 程序的流程。你还将学习 `WebAssembly` 如何与 `JavaScript` 协作。

在第 [3] 章的 `catsay` 示例中，你编写了一个向猫咪图片添加文字的应用。这个应用使用了一张预先选定的猫咪图片，但现在你可能想要一个网站，可以上传不同的猫咪图片用于不同的应用（互联网总是需要更多猫咪图片）。然而，其中一些图片可能非常大，这会占用大量带宽和未来的存储空间。你将构建一个前端应用，用于在上传前缩小猫咪图片的尺寸。由于缩小图片尺寸是一项 CPU 密集型工作，因此在 `WebAssembly` 中实现缩放算法是合理的。

一旦你对 `WebAssembly` 如何与 `JavaScript` 协作有了基本了解，你就可以开始使用完全基于 `Rust` 的前端 Web 框架。你将首先从一个 `hello-world` 风格的示例开始，以熟悉搭建和构建流程。这个示例将包含一个可以增加计数的按钮。

最后，你将使用 `Yew`^(⁴⁴) 框架构建一个简单的 `Catdex` 应用，让你能够交互式地向单页应用中添加和移除猫咪图片。

## 4.3 Hello WebAssembly！

在 `WebAssembly` 中运行一个 `Hello World` 程序需要好几个步骤。概念上，这就是如何让一些 `Rust` 代码以 `WebAssembly` 的形式在浏览器中运行的过程：

1.  编写 `Rust` 代码以向 `JavaScript` 暴露功能，并处理 `JavaScript` 和 `Wasm` 之间的数据传递。

2.  使用编译器工具链将 `Rust` 代码编译成 `.wasm` 二进制文件。

3.  在 Web 服务器上提供 `.wasm` 文件服务。

4.  编写一个 `HTML` 和 `JavaScript` 页面来加载这个 `.wasm` 文件。

5.  在 `JavaScript` 文件中，使用 `fetch`^(⁴⁵) 获取 `.wasm` 文件，并使用 `WebAssembly.instantiateStreaming()`^(⁴⁶) API 来编译和实例化 `.wasm` 模块。

6.  在 `JavaScript` 中，调用由 `.wasm` 模块导出的函数。

这些步骤很繁琐，感觉不如 `cargo` 或 `npm`^(⁴⁷) 提供的功能那样人性化。幸运的是，有一个名为 `wasm-pack` 的工具，它集成了许多其他工具，使这个过程更加顺畅。此外，为了避免编写样板代码，你可以使用 `wasm-pack-template`^(⁴⁸) 模板来快速生成一个项目。

### 搭建开发环境

要设置 `wasm-pack`，请访问 [`https://rustwasm.github.io/wasm-pack/installer/`](https://rustwasm.github.io/wasm-pack/installer/)。对于 Linux，只需在终端执行以下命令即可^(⁴⁹)：

```
curl https://rustwasm.github.io/wasm-pack/installer/init.sh -sSf | sh
```

`Wasm-pack` 帮助你将该项目打包成一个 `npm`（Node 包管理器）包，这样熟悉现代 `JavaScript` 开发的开发者可以轻松上手。要正确创建和发布该包，你需要按照以下步骤安装命令行工具 `npm`（如果你不是使用 Ubuntu，可以在 [`https://nodejs.org/en/download`](https://nodejs.org/en/download) 找到在你的平台上安装 `npm` 的指南）。本章我们使用了 `npm` 版本 `8.5.1`，但任何更新的版本应该也能正常工作。

```
sudo apt update
sudo apt install npm
```

### 创建项目

现在你已经安装了所有必要的工具。你可以通过运行以下命令来开始创建项目：

```
wasm-pack new hello-wasm
```

你应该能在终端中看到如下输出：

```
[INFO]: Installing cargo-generate...
Generating a new rustwasm project with name 'hello-wasm'...
Creating project called 'hello-wasm'...
Done! New project created /home/user/hello-wasm
[INFO]: Generated new project at /hello-wasm
```

在内部，该命令会让 `cargo-generate` 从 GitHub 下载 `wasm-pack-template` 并在本地创建一个项目。`Cargo-generate` 会要求你输入项目名称；你可以将其命名为 “hello-wasm”。当 `cargo-generate` 完成后，你会看到当前目录下出现一个 `hello-wasm` 文件夹。

在 `hello-wasm` 文件夹中，你会看到一个相当典型的 `Cargo` 库项目，包含一个 `Cargo.toml` 文件和 `src/lib.rs` 文件。但如果你仔细查看下面列出的 `Cargo.toml` 文件内容，你会发现它有一些有趣的特征：^((50))

# Cargo.toml 配置

```toml
[package]
name = "hello-wasm"
version = "0.1.0"
edition = "2018"
[lib]
crate-type = ["cdylib", "rlib"]
[features]
default = ["console_error_panic_hook"]
[dependencies]
wasm-bindgen = "0.2.63"
# 'console_error_panic_hook' crate 通过使用 'console.error' 记录 panic 来提供更好的调试体验。
# 这非常适合开发阶段，但需要所有 'std::fmt' 和
# 'std::panicking' 基础设施，因此在部署时对代码体积不太友好。
console_error_panic_hook = {version = "0.1.6", optional = true}
# 'wee_alloc' 是一个面向 wasm 的微型分配器，代码体积仅约 1K，
# 而默认分配器约为 10K。不过它比默认分配器速度慢。
#
# 不幸的是，目前 'wee_alloc' 在 targeting wasm 时需要 nightly 版本的 Rust。
wee_alloc = { version = "0.4.5", optional = true }
[dev-dependencies]
wasm-bindgen-test = "0.3.13"
[profile.release]
#### 告诉 'rustc' 优化以减小代码体积。
opt-level = "s"
```

你还应确保将`Cargo.toml`文件中的 Rust edition 改为 2021。这将确保你使用的是所有可用 crate 的最新版本。

`crate-type`是`cdylib`（C 动态库）和`rlib`（Rust 库）。`cdylib`确保输出的是一个遵循 C FFI 约定的动态库。所有 Rust 特有的信息都会被剥离。这有助于将你的代码编译成 Wasm 的“底层虚拟机”（LLVM）编译器理解导出的接口。添加`rlib`是为了运行单元测试；编译成 WebAssembly 时并不需要它。

由于浏览器会通过网络下载`.wasm`二进制文件，因此保持二进制文件体积小至关重要，这样可以加快下载速度。你会注意到在`[profile.release]`中，`opt-level`选项被设置为`s`，这意味着为了减小代码体积而优化。模板还选择使用针对代码体积优化的自定义内存分配器`wee_alloc`。

模板还添加了`wasm-bindgen`库，该库用于在 WebAssembly 和 JavaScript 之间生成绑定。你可以看到`wasm-bindgen`库在`src/lib.rs`文件中被使用：

```rust
mod utils;
use wasm_bindgen::prelude::*;
// 当启用了 'wee_alloc' 特性时，使用 'wee_alloc'
// 作为全局分配器。
#[cfg(feature = "wee_alloc")]
#[global_allocator]
static ALLOC: wee_alloc::WeeAlloc = wee_alloc::WeeAlloc::INIT;
#[wasm_bindgen]
extern {
fn alert(s: &str);
}
#[wasm_bindgen]
pub fn greet() {
alert("Hello, hello-wasm!");
}
```

`src/lib.rs`的前几行设置了`wee_alloc`分配器，我们在此无需详细展开。

接下来的两个代码块是这个 Hello World 示例的关键。该文件试图完成以下功能：

1.  将 JavaScript 的 DOM API `window.alert()`暴露给 Rust/Wasm。

2.  将一个名为`greet()`的 Wasm 函数暴露给 JavaScript。

3.  当 JavaScript 调用`greet()`这个 Wasm 函数时，从 Wasm 中调用`alert()`函数，在浏览器中显示一个弹出消息。

清单 4-3 中的以下代码块将`window.alert()`函数暴露给了 Wasm：

```rust
#[wasm_bindgen]
extern {
    fn alert(s: &str);
}
```

`extern`代码块告诉 Rust 这个函数存在于某处，并且可以通过外部函数接口（FFI）调用。随后，Rust 可以调用这个在其他地方定义的外部 JavaScript 函数。

请注意，`alert`函数接收一个`&str`参数。这与接收一个 JavaScript 字符串的 JavaScript 函数`alert`相匹配。然而，在 Wasm 的规范中，只允许在 JavaScript 和 Wasm 之间传递整数和浮点数。那么，如何将`&str`作为参数传递呢？这就是`wasm_bindgen`的魔力所在。`#[wasm_bindgen]`属性告诉`wasm_bindgen`创建一个绑定。`wasm_bindgen` crate 会生成 Wasm 代码，将`&str`编码成一个整数数组，传递给 JavaScript，然后再生成 JavaScript 代码，将该整数数组转换回 JavaScript 字符串。这是因为在 Rust 中，`String`是 UTF-8 编码的，这意味着每个字符占 1 到 4 个字节，常见的拉丁字母/ASCII 字符集每个字符占 1 个字节。另一方面，JavaScript 以 UTF-16 格式保存字符串，其中每个字符占 2 或 4 个字节（图 4-1）。整数数组被用作一组简单的字节，可以在两种语言之间传递。这只是两种编程语言之间数据表示转换复杂性的一个例子，也很好地说明了为什么拥有一个优秀的库来处理这些转换很有用。

`wasm_bindgen`也可以反向工作：你可以使用`pub fn greet()`暴露一个 Rust 函数，并用`#[wasm_bindgen]`属性进行注解。`wasm_bindgen`会将该函数编译成 Wasm 并暴露给 JavaScript。

> **注意**

> 你可能想知道`src/utils.rs`和在`Cargo.toml`中定义的`console_error_panic_hook`特性的用途。当 Rust 代码发生 panic 时，你只能在浏览器的控制台中看到一个通用的 Wasm 错误消息。`console_error_panic_hook`特性会在浏览器的控制台中打印出关于该 panic 的更具信息性的错误消息，这有助于你进行调试。`console_error_panic_hook`需要显式地初始化一次，因此`src/utils.rs`提供了一个小函数来完成这项工作。

如果你现在运行`wasm-pack build`，`wasm-pack`将确保你拥有正确的工具链（例如，通过`rustup`下载正确的编译目标），并将你的代码编译成 Wasm。你会看到输出位于`pkg`文件夹中。`wasm-pack`会生成几个文件：

*   `hello_wasm_bg.wasm`：编译后的 Wasm 二进制文件，包含你暴露的 Rust 函数。

*   `hello_wasm.js`：围绕 Wasm 函数的一些 JavaScript 绑定包装器，使得传递值更容易。

*   `hello_wasm_bg.d.ts`：TypeScript 类型定义。如果你想用 TypeScript 开发前端，这会很有用。

*   `hello_wasm_bg.js`：生成的 JavaScript 绑定；我们不会直接处理这个文件。

*   `hello_wasm.d.ts`：TypeScript 定义。

*   `package.json`：npm 项目元数据文件。当你将包发布到 npm 时，这会很有用。

*   `README.md`：给包用户的简短介绍性说明。如果你发布此包，它将显示在 npm 网站上。

![图 4-1](img/484794_2_En_4_Fig1_HTML.jpg)

*一个插图描绘了 Rust UTF-8 和 JavaScript UTF-16 字符串的交互，该交互通过整数数组分为三个部分。字符串是“Cat”。整数数组是：`0x43`、`0x61`和`0x74`。*

**图 4-1** Rust UTF-8 和 JavaScript UTF-16 字符串之间的转换

> **注意**

> TypeScript 是一种通过添加静态类型定义来构建于 JavaScript 之上的编程语言。作为一名 Rust 开发者，你已经了解静态类型的力量。由于你为 Wasm 编写的 Rust 代码是类型化的，因此使用 TypeScript 而非 JavaScript 来享受端到端静态类型化的优势是合理的。`wasm-pack`并不强制你使用 TypeScript，因此它会生成一个包含实现的`.js`文件，以及一个包含 TypeScript 类型定义的`.d.ts`定义文件。如果前端使用 JavaScript，它可以只使用`.js`文件而忽略`.d.ts`文件。但如果前端使用 TypeScript，则可以引用`.d.ts`文件来强制类型检查。
>
> 由于 TypeScript 本身是一个值得单独成书的话题，我们在这里将坚持使用 JavaScript。

## 创建前端

现在你已经准备好了 Wasm 包，但如何让它能在网页上运行呢？由于 Wasm 尚不支持 ECMAScript 6（ES6，即 JavaScript 标准的正式名称）中的 `import` 语句，你需要先执行 `fetch` 来下载 `.wasm` 文件，然后调用 `WebAssembly.instantiateStreaming()` 这个 Web API 来实例化它。这种做法相当繁琐，且不符合 `npm` 风格的工作流程。不过，你可以使用 `Webpack` 来简化将 Wasm 包导入 JavaScript 应用的方式。

`Webpack` 是一个用于打包 JavaScript 文件的多功能工具。它可以分析你各个 JavaScript 文件以及从 `npm` 安装的包之间的依赖关系，并将它们打包成一个单一的 `.js` 文件。这减少了下载多个 JavaScript 文件的开销，也降低了运行时缺少依赖的风险。你期望从 `Webpack` 获得的最重要特性是，能够使用 ES6 的 `import` 语句来导入 Wasm 包。这样一来，你就能避免所有那些用于 `fetch` `.wasm` 文件并实例化它的模板代码了。

`Webpack` 需要一些配置才能与 Wasm 配合使用。为了省去你的麻烦，我们将使用另一个模板：`create-wasm-app`。这个模板会创建一个包含用于 Wasm 的 Webpack 配置的前端网页项目。要在该模板的基础上初始化一个项目，只需在 `hello-wasm` 文件夹内的命令行中运行以下命令：

```bash
npm init wasm-app client
```

这会提示你安装 `create-wasm-app`；请同意安装。然后，该命令会下载 `create-wasm-app` 模板，并在一个名为 `client` 的文件夹中创建项目。

**提示**

当你运行 `cargo generate` 时，Cargo 会在创建的项目目录中初始化一个 git 项目。当你运行 `npm init wasm-app client` 时，npm 也会在 `client` 文件夹内初始化一个独立的 git 仓库。最终你会得到两个 git 仓库，一个嵌套在另一个里面。如果你希望在一个 git 仓库中管理整个项目的版本控制，可以删除内部的 `client/.git` 文件夹。

由于这个模板创建的是一个前端项目，因此应该有一个 HTML 文件作为入口点。你可以在 `client` 文件夹中找到 `index.html` 文件，如下所示：

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Hello wasm-pack!</title>
  </head>
  <body>
    <script src="./bootstrap.js"></script>
  </body>
</html>
```

`index.html` 文件是一个非常简化的 HTML 页面。它通过一个 `<script>` 标签引入了 `bootstrap.js` 文件。这个文件需要按照下面的方式导入：

```javascript
// 包含任意 wasm 的依赖图必须
// 全部异步导入。这个 'bootstrap.js'
// 文件负责执行一次异步导入，这样其他文件就不需要再为此操心。
import("./index.js")
  .catch(e => console.error("导入 'index.js' 时出错:", e));
```

这个 `bootstrap.js` 文件异步导入了 `index.js` 文件。这是 Webpack v4 的一个限制：该文件不能被同步导入。下面的 `index.js` 文件才是实际使用 Wasm 包的代码。

```javascript
import * as wasm from "hello-wasm-pack";
wasm.greet();
```

在 `index.js` 中，模板导入了一个名为 `hello-wasm-pack` 的 npm 演示 Wasm 包。但你想直接使用你刚刚在父目录中构建的 Wasm 项目。如何修改呢？你需要打开 `package.json` 文件并添加一个 `dependencies` 部分：

```json
{
  "name": "create-wasm-app",
  // ...
  "dependencies": {
    "hello-wasm": "file:../pkg"
  },
  "devDependencies": {
    // 移除了 hello-wasm-pack 包
    "webpack": "⁴.29.3",
    "webpack-cli": "³.1.0",
    "webpack-dev-server": "³.1.5",
    "copy-webpack-plugin": "⁵.0.0"
  }
}
```

在 `dependencies` 中，你定义了一个名为 `hello-wasm` 的新包，而 `file:../pkg` 意味着该包位于 `pkg` 文件夹中，该文件夹在当前文件所在目录的上一级（这指的是 `hello-wasm` 目录下的 `pkg` 文件夹）。也别忘了从 `devDependencies` 中移除未使用的演示包 `hello-wasm-pack`。

然后，你可以回到 `index.js`，将第一行改为：

```javascript
import * as wasm from "hello-wasm";
```

这将加载 `hello-wasm` 包。下一行调用你从 Rust 中导出的 `greet` 函数：

```javascript
wasm.greet();
```

如前所述，没有 Webpack 的支持，`import` 语句将无法工作。这个模板已经包含了所有你需要的 Webpack 配置，包括：

* `webpack.config.js`：特定于 Webpack 的配置。
* `package.json`
  * `devDependencies`：此部分指定了所有依赖，如 `webpack`、`webpack-cli`、`webpack-dev-server` 和 `copy-webpack-plugin`。
* `scripts`：此部分提供了两个命令：
  * `build`：使用 Webpack 将源代码打包到 `./dist` 文件夹中。
  * `start`：启动一个开发服务器，它会立即打包代码并提供服务。它还会监控源代码的更改，并在必要时重新打包。

你需要进入 `client` 文件夹并运行以下命令序列来安装 Webpack 及其依赖：

```bash
npm install
npm run build
npm run start
```

**图 4-2** 弹窗提示

运行 `npm install` 会安装这些包。然后你应该运行 `npm run build` 来构建包。一旦依赖安装完毕且包构建完成，你就可以运行 `npm run start`，这会调用 `webpack-dev-server`。这个开发服务器会在你的代码发生更改时运行 Webpack 进行打包，并在地址 `http://localhost:8080` 上提供服务。当你在 Web 浏览器中打开该 URL 时，你应该会看到一个弹窗，其中显示消息 “Hello, hello-wasm!”（图 4-2）。

顾名思义，开发服务器仅用于开发阶段。如果你希望将此网站部署到生产环境，你必须：

* 运行 `npm run build`
* 将 `./dist` 文件夹中创建的文件部署到一个适合生产环境的 Web 服务器上。

最后值得一提的是 `npm audit` 命令及其专用版本 `npm audit fix`。安全问题常常被以“这只是一个小的玩具项目”为借口而推迟，结果这个玩具项目却导致了通用漏洞披露（CVE）报告以及一连串的漏洞利用和修补。`npm audit` 命令会检查你的 npm 依赖，确保项目中没有任何版本使用了已知的漏洞，而 `npm audit fix` 命令则会更新它们。这是防止部署一个可能导致数据泄露的易受攻击的 Web 应用的一小步。

## 4.4 使用 WebAssembly 调整图像大小

你刚刚实现的 Hello World 项目可能看起来有些琐碎。为什么 JavaScript 要调用 Wasm，然后让 Wasm 再调用 JavaScript 的 Web API `alert`，而不是直接让 JavaScript 调用 `alert` 呢？现在你已经运行了一个简单的示例，可以深入到一个能展示 Wasm 强大功能的项目中。

Wasm 最适合用来替换 JavaScript 应用中的性能瓶颈。由于 Wasm 旨在以接近原生的速度运行，将 JavaScript 应用中性能关键的部分卸载到 Wasm 中是合理的，而其余部分则保留在 JavaScript 中，以保持灵活性和开发的便捷性。虽然我们将重点放在性能用例上，但 WebAssembly 在 Rust 生态系统中的集成意味着大量通用的 Rust 工具库（`crate`）可以借此编译到 Web 浏览器中。在 Web 浏览器中使用相对任意的 Rust 代码（通常不依赖于 CPU 或操作系统特定功能的代码）的能力，开辟了一个以前仅限于 JavaScript 库的全新世界。完成这个示例后，我们鼓励你尝试你最喜欢的 Rust 库，看看是否能让它通过 WebAssembly 在浏览器中运行。

一个常见的性能关键任务是图像处理，尤其是在前端应用中。图像处理算法通常计算量很大，在 Wasm 中执行这些计算，相比在 JavaScript 中，往往能带来显著的性能提升。

继处理猫咪图片的命令行和 GUI 程序之后，你将使用 JavaScript 和 Wasm 构建一个非常基础的图像处理工具。让我们从最简单的图像操作功能之一开始：调整大小。

在计算机上表示图像最常用的方法是存储每个像素的颜色值。正如你在基础物理课上学到的，不同颜色可以通过将红色、绿色和蓝色光以不同强度叠加而产生。如果用 8 位整数来表示每个颜色分量的强度，那么可以表示 2⁸ × 2⁸ × 2⁸ = 256 × 256 × 256 = 1,677,216 种不同的颜色。

存储图像最简单的方法是使用 8 位数字的三元组来表示每个像素（因此每个像素总共 24 位或 3 个字节）。采用这种朴素格式，一张高清分辨率图像（1920x1080 像素）将占用近 6 兆字节。为了节省存储空间，图像通常以某种更高级的压缩格式存储。有数百种用于存储图像数据的文件格式，其中最常见的有 PNG、JPEG 和 GIF。由于这不是一本关于数字图像处理的书，你将依赖一个名为 `image` 的现有 Rust 库来处理图像格式的所有细节。`image` 库不仅帮助你读写各种图像格式，还提供了几种图像处理算法，例如调整大小、旋转、反色等。这也展示了将 Rust 编译为 Wasm 的优点之一：你可以基于 Rust 充满活力的库生态系统构建可靠且高性能的库。

首先，你需要使用与之前相同的命令创建一个 Wasm 项目：

```
wasm-pack new wasm-image-processing
```

这次，你可以将项目命名为 `wasm-image-processing`。然后，在你的新 `wasm-image-processing` 目录中，运行以下命令将 `image` 库添加到 `Cargo.toml` 的 `[dependencies]` 部分：

```
cargo add image
```

`Cargo.toml` 文件应该类似于这样：

```
[package]
name = "wasm-image-processing"
//...
edition = "2021"
//...
[dependencies]
wasm-bindgen = "0.2.63"
image = "0.24.5"
// ... 其他依赖项 ...
```

你需要确保 `Cargo.toml` 中依赖项的版本与指定版本匹配，以确保代码不会因更新的版本而产生任何问题。你还应该确保在 `Cargo.toml` 文件中指定了 `edition = "2021"`。

让我们首先思考一下暴露给 JavaScript 的 API 应该是什么样的。你想暴露给 JavaScript 的第一个功能是一个能够调整图像大小的函数。为了使这个示例更简单，你可以让函数将图像缩小一半，这样就不必处理传递不同缩放比例的问题。

在深入探讨 Rust 方面之前，你需要弄清楚需要在 JavaScript 端搭建什么样的脚手架。由于你将使用 Rust 做的主要事情是调整图像大小，你应该确定 `original_image` 和它返回的图像的*类型*。你可以从你将使用的 `image` 库的 `resize` 函数中得到提示。该函数位于 `image::imageops` 中，其函数签名如代码清单 4-4 所示。(⁵⁵)

```rust
pub fn resize(
    image: &I,
    nwidth: u32,
    nheight: u32,
    filter: FilterType
) -> ImageBuffer<Vec<<I::Pixel as Pixel>::Subpixel>, Vec<<I::Pixel as Pixel>::Subpixel>>
where
    I::Pixel: 'static,
    <I::Pixel as Pixel>::Subpixel: 'static,
```

`image` 参数接受一个实现了 `GenericImageView` 特质的图像。因此，你知道你需要某种可以转换为实现了 `GenericImageView` 的类型的图像数据。返回类型是 `ImageBuffer`，它可以转换为 JavaScript 可以解释为图像的东西。它还接受新的宽度（`nwidth`）和新的高度（`nheight`）作为 `u32` 类型。最后一个参数 `filter` 接受一个枚举类型 `FilterType`。这允许你选择使用哪种算法来缩小图像。你可以选择最近邻算法，因为它简单且快速。(⁵⁶)

现在你知道，你需要一个可以转换为另一个实现了 `GenericImageView` 特质的类型。你可以转向 JavaScript 前端，看看那里是否有合适的类型可以发送到 Wasm 后端。你可以像之前一样，在当前 `wasm-image-processing` 文件夹内创建一个前端项目：

```
npm init wasm-app client
```

在 `client/index.html` 文件中，你可以复制并粘贴以下 HTML 代码（代码清单 4-4）：

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>猫咪图片处理器</title>
</head>
<body>
  <noscript>此页面包含 webassembly 和 javascript 内容，
    请在浏览器中启用 javascript。</noscript>
  <input type="file" id="file" />
  <button id="shrink">缩小</button>
  <canvas id="canvas"></canvas>
  <script src="./bootstrap.js"></script>
</body>
</html>
```

页面由以下元素组成：

* `<input type="file">`：这是一个文件选择器，允许你从计算机中选择一张图片。

* `<button>缩小</button>`：当此按钮被点击时，你应该调用 Wasm 函数来缩小图片。

* `<canvas>`：此画布用于显示图片。

`<canvas>` 是一个 HTML 元素，可以用于使用 JavaScript 绘制图像。你可以使用 JavaScript API 在其上渲染图像。它还提供了一些读取渲染后图像数据的 API，这对于将图像转换成 Rust/Wasm 能理解的形式非常有用。

让我们把这个过程分解为三个步骤：

1.  使用 `<input type="file">` 元素将本地图片加载到 `<canvas>` 上。

2.  从 `<canvas>` 中提取图像数据，并将其传递给 Wasm 进行大小调整。

3.  从 Wasm 接收调整大小后的图像数据，并将其显示在 `<canvas>` 上。

### 加载图像文件至 `<canvas>`

只需使用 JavaScript 即可将图像文件加载到 `<canvas>` 上。打开 `index.js`^(⁵⁷)，并添加清单 4-4 中的代码（同时，请移除模板添加的 `wasm.greet()` 这一行）。

function setup(event) {
  const fileInput = document.getElementById('image-upload')
  fileInput.addEventListener('change', function(event) {
    const file = event.target.files[0]
    const imageUrl = window.URL.createObjectURL(file)
    const image = new Image()
    image.src = imageUrl
    image.addEventListener('load', (loadEvent) => {
      const canvas = document.getElementById('preview')
      canvas.width = image.naturalWidth
      canvas.height = image.naturalHeight
      canvas.getContext('2d').drawImage(
        image,
        0,
        0,
        canvas.width,
        canvas.height
      )
    })
  })
}
if (document.readState !== 'loading') {
  setup()
} else {
  window.addEventListener('DOMContentLoaded', setup);
}
```

这段代码定义了一个`setup()`函数。如果页面已加载完成（`document.readyState !== 'loading'`），该函数会立即被调用；否则，它将在`DOMContentLoaded`事件触发时被调用。

在`setup()`函数中，你监听了`<input type="file">`上的`change`事件。每当用户通过`<input>`选择了一个新文件，`change`事件就会触发。`<input type="file">`有一个`.files`属性，它返回一个由你选择的文件组成的列表，这些文件是JavaScript的`File`对象。你可以通过引用`event.target`对象（即`<input type="file">`）来获取这个`FileList`。

要将图像文件绘制到`<canvas>`上，你需要将其转换为`HTMLImageElement`（它是`<img>`元素的JavaScript表现形式）。在编写HTML时，你通过设置`<img>`元素的`src`属性来指定图像的URL。但刚刚加载的文件来自本地文件系统，你如何为其获取一个URL呢？`window.URL.createObjectURL()`^(⁵⁸)方法正是为此目的而设计的。它接收一个`File`对象作为输入，并返回该对象的一个临时URL。此URL的生命周期与创建它的`document`绑定。利用这个方法，以下代码将加载的图像文件转换为一个`HTMLImageElement`：

```javascript
const file = event.target.files[0]
const imageUrl = window.URL.createObjectURL(file)
const image = new Image()
image.src = imageUrl
```

在你设置了`src`属性且文件加载完成后，`load`事件将会触发。在清单4-4中，代码监听了`load`事件，并将图像绘制到画布上。由于你没有在HTML中指定`<canvas>`元素的宽度和高度，它默认的像素尺寸是300 x 150。而图像的尺寸可能不同，因此你可以将`canvas`的`width`和`height`设置为`HTMLImageElement`的`naturalWidth`和`naturalHeight`。这两个值代表了图像的固有尺寸。

最后，你可以将图像绘制到`<canvas>`上。但你不能直接绘制到`HTMLCanvasElement`（即`document.getElementById('preview')`的返回值）上。你需要先通过调用`canvas.getContext('2d')`获取一个2D绘图上下文。只有在这之后，你才能在该上下文上调用`.drawImage()`函数。`drawImage()`函数可以接受以下参数：

*   `image`：你从文件创建的`HTMLImageElement`。
*   `dx`：图像位置左上角的x轴坐标。
*   `dy`：图像位置左上角的y轴坐标。

`dx`和`dy`都设置为0，这样图像的左上角就会与画布的左上角对齐。

![](img/484794_2_En_4_Fig3_HTML.jpg)

一张猫咪图像处理器网页的截图，地址栏输入了本地主机8080。下方显示了“选择文件”和“缩小”按钮。

**图4-3**加载本地图像至`<canvas>`

要测试这段代码，请在`wasm-image-processing`文件夹中运行`wasm-pack build`，它会生成供客户端使用的Wasm模块。目前构建时可能会产生一些警告。然后，在`wasm-image-processing/client`目录下依次运行`npm install`和`npm run start`。预配置的`webpack-dev-server`将启动。你可以打开浏览器，访问`http://localhost:8080`查看页面的实际效果（图4-3）。你应该能够上传一张图像并在浏览器中显示它，但“缩小”按钮目前不会有任何作用。

### 将图像传递到Wasm

你已拥有一个基础的JavaScript应用程序，可以将图像加载到`<canvas>`上，但如何将这些数据传输到你的Wasm代码中？如之前所述，图像可以表示为像素的集合；每个像素的颜色可以用整数表示。JavaScript和Rust都非常擅长处理整数数组，因此你将使用这种格式在JavaScript和Rust代码之间传递数据。

你之前了解到，一个像素可以用三个颜色数据来表示：红色（Red）、绿色（Green）和蓝色（Blue）的值，每个值都是一个8位的`u8`。在这里，我们将添加一点额外的信息，并使用以下修改后的格式：

- R：红色通道的强度
- G：绿色通道的强度
- B：蓝色通道的强度
- A：Alpha通道，表示像素的透明度。Alpha为0%表示完全透明，Alpha为100%表示完全不透明。

如果每个值由一个`u8`表示，那么其范围可以在0到255之间。在Rust端，这可以用`Vec<u8>`表示。在JavaScript端，可以用`Uint8ClampedArray`表示。名称中的“Clamped”（钳位）一词意味着该值被“钳制”在0到255的范围内。如果你设置一个大于255的值，它就会变成255；如果你设置一个负数，它就会变成0。

在Rust端，你现在可以完成函数定义，更新`lib.rs`文件，如下所示：

```rust
use image::{RgbaImage};
use image::imageops;
use wasm_bindgen::prelude::*;
// 当启用 'wee_alloc' 特性时，使用 'wee_alloc'
// 作为全局分配器。
#[cfg(feature = "wee_alloc")]
#[global_allocator]
static ALLOC: wee_alloc::WeeAlloc = wee_alloc::WeeAlloc::INIT;
#[wasm_bindgen]
pub fn shrink_by_half(
    original_image: Vec,
    width: u32,
    height: u32
) -> Vec {
    let image: RgbaImage =
        image::ImageBuffer::from_vec(
            width, height, original_image
        ).unwrap();
    let output_image = imageops::resize(
        &image,
        width / 2,
        height / 2,
        imageops::FilterType::Nearest
    );
    output_image.into_vec()
}
```

### 注意

本节所示的方法并非在 JavaScript 和 Wasm 之间移动数据的最有效方式。作为一般规则，你应该尽量避免在 JavaScript 内存和 WebAssembly 线性内存之间进行不必要的拷贝。引用官方 *Rust 和 WebAssembly* 一书^((60))中的话：

> ...一个好的 JavaScript-WebAssembly 接口设计通常是：将大型、长期存在的数据结构实现为 Rust 类型，这些类型存在于 WebAssembly 线性内存中，并作为不透明句柄暴露给 JavaScript。JavaScript 调用导出的 WebAssembly 函数，这些函数接收这些不透明的句柄，转换其数据，执行大量计算，查询数据，并最终返回一个小的、可复制的结果。

因此，你可能希望尝试直接在 Rust/Wasm 中加载图像，就像这个优秀的开源项目所展示的那样：[`https://www.imagproc.com/main`](http://www.imagproc.com/main)。

`original_image` 参数是一个一维的 `Vec<u8>`。要从一维数组重建二维图像，你还需要传递宽度和高度^((59))。你可以使用 `image::ImageBuffer::from_vec()` 函数将 `Vec<u8>` 重新转换为 `RgbaImage`。由于 `RgbaImage` 类型实现了 `GenericImageView` 特征，你可以将此 `RgbaImage` 传递给 `imageops::resize` 来调整图像大小。一旦你得到调整大小后的图像，就可以使用 `.into_vec()` 将其转换回 `Vec<u8>` 并返回给 JavaScript。

在前端页面上，你可以在“缩小”按钮上添加一个事件监听器，使其触发对 `shrink_by_half()` Wasm 函数的调用。你可以修改 `index.js` 文件，使其遵循下面的代码，在文件顶部添加导入语句，并将附加代码添加到 `setup` 函数中：

```javascript
import * as wasmImage from "wasm-image-processing"
function setup(event) {
    // ... setup 函数中的先前代码...
    //
    const shrinkButton = document.getElementById('shrink')
    shrinkButton.addEventListener('click', function(event) {
        const canvas = document.getElementById('preview')
        const canvasContext = canvas.getContext('2d')
        const imageBuffer = canvasContext.getImageData(
            0, 0, canvas.width, canvas.height
        ).data
        const outputBuffer = wasmImage.shrink_by_half(
            imageBuffer, canvas.width, canvas.height
        )
        const u8OutputBuffer = new ImageData(
            new Uint8ClampedArray(outputBuffer), canvas.width / 2
        )
        canvasContext.clearRect(
            0, 0, canvas.width, canvas.height
        );
        canvas.width = canvas.width / 2
        canvas.height = canvas.height / 2
        canvasContext.putImageData(u8OutputBuffer, 0, 0)
    })
}
// ...
```

请注意，你导入了 `wasm-image-processing`，这是顶级文件夹中的 crate。当按钮被点击时，你需要首先从 canvas 获取 2D 上下文。该上下文暴露了一个函数 `getImageData`，它可以获取 canvas 的一部分作为一个 `ImageData` 对象。前两个参数指定你想要获取区域的左上角 X 和 Y 坐标。接下来的两个参数指定该区域的宽度和高度。这里你获取的是整个 canvas。`ImageData` 有一个只读的 `data` 属性，其中包含 RGBA 值的 `Uint8ClampedArray` 表示形式。

你可以将此 `Uint8ClampedArray` 传递给在文件开头导入的 `wasmImage.shrink_by_half()` Wasm 函数。返回值将是缩小后图像的 `Vec<u8>` 表示形式。你可以将其转换回 `Uint8ClampedArray`，并将其包装在 `ImageData` 中。

要在 `<canvas>` 上显示这个缩小后的图像，你可以按照代码中所示的三个步骤操作：

1.  使用 `clearRect()` 清除 canvas。

2.  将 canvas 尺寸设置为新的缩小后的尺寸。

3.  使用 `putImageData()` 将新的 `ImageData` 绘制到 `<canvas>` 上。

作为最后的修改，你需要确保 `client` 目录中的 `package.json` 文件将 Rust 生成的 Wasm 作为依赖项包含。同时，你也可以移除 `hello-wasm-pack` 开发依赖：

```json
{
  "name": "create-wasm-app",
  // ...
  "dependencies": {
    "wasm-image-processing": "file:../pkg"
  },
  "devDependencies": {
    // 移除 hello-wasm-pack
    "webpack": "⁴.29.3",
    "webpack-cli": "³.1.0",
    "webpack-dev-server": "³.1.5",
    "copy-webpack-plugin": "⁵.0.0"
  }
}
```

要测试此应用程序，请遵循以下步骤：

1.  在 `wasm-image-processing` 文件夹中，运行 `wasm-pack build`。这会将 Rust 代码编译为 Wasm，位于 `pkg` 文件夹中。

2.  切换到 `client` 文件夹，运行 `npm install && npm run start`。

3.  打开浏览器，访问 `http://localhost:8080`（图 4-3）。

4.  点击“选择文件”按钮。将弹出一个文件选择窗口。从你的计算机中选择一个图像文件（PNG）（图 4-4）。

5.  点击“缩小”按钮。参见图 4-5。

### 另一项潜在改进：卸载至 Web Worker

另一项潜在改进是你可以将计算任务卸载至`Web Worker`。目前，我们的 JavaScript 代码在主事件循环中调用图像处理函数。当图像处理函数运行时，可能会阻塞后续的用户交互。`Web Worker`是一种网络技术，允许你在后台线程中运行脚本，从而不会阻塞用户界面事件循环。你还可以在[`www.imageproc.com`](http://www.imageproc.com/)的代码中找到`Web Worker`的示例。

### 用 Rust 编写整个前端

到目前为止，你一直在用 JavaScript 构建网页，并在需要时调用`Wasm`函数。但能否全部用 Rust 编写呢？答案是肯定的，但这依赖于一种称为虚拟文档对象模型 `(Virtual DOM)` 的编程模式。

虚拟 DOM 是一个由流行 JavaScript 框架 React 推广的概念。^(⁶¹) 当你用纯 JavaScript 构建网页并需要更改屏幕上的内容时，你需要*命令式地*调用许多 DOM API。这意味着你需要说，“获取这个`<p>`元素并将其文本改为‘foobar’，然后获取那个按钮并将其变为红色。”但随着页面变得越来越复杂，这种方法可能导致混乱和人为错误（也就是 bug）。相反，React 采用了*声明式*方法。你只需说，“我希望这个`<p>`包含‘foobar’，并且我希望按钮是红色的，”而 React 需要自行计算如何将页面从当前状态转换到你的目标状态。

每当目标状态发生变化时，React 会将页面“渲染”到虚拟 DOM，这是真实 DOM 在内存中的表示。虚拟 DOM 可以计算出页面哪些部分相对于先前状态发生了变化，并调用 DOM API 仅更新真实 DOM 中需要更新的部分（在 React 术语中称为*调和*）。这使得开发者能够专注于整体 UI 声明，而无需担心要更新 DOM 的哪些部分。

如果你在 Rust 中构建一个虚拟 DOM 并将其编译为 Wasm，你就可以用 Rust 编写页面的其余部分，并与虚拟 DOM 交互。然后虚拟 DOM 使用诸如 `web-sys` 之类的 crate 与真实 DOM API 交互以完成调和。目前已有许多支持这种架构的 Rust 框架。你将使用其中最流行的框架之一，名为 Yew。^(⁶²) Yew 深受 React 和 Elm 设计理念的影响^(⁶³)；请随时研究这些框架，以更好地理解虚拟 DOM 和响应式架构范型的核心思想。

## Hello World 示例

首先，你将使用 Yew 建立一个最小的 Hello World 项目。与之前使用 `wasm-pack` 的项目不同，你只需使用 Cargo 和一些附加工具即可获得所需的一切（这意味着我们在这里不会调用任何 `npm` 命令）。运行以下命令来下载辅助程序并创建新的 Rust crate：

```
$ cargo new hello-yew-world
$ cd hello-yew-world
$ cargo add yew --features csr
```

现在，你应该进入新创建的 `hello-yew-world` 目录，并按照代码清单 4-6 更新 `Cargo.toml` 文件。与其他项目一样，请确保文件中的依赖版本与下面列出的相匹配。

```
[package]
name = "yew-app"
version = "0.1.0"
edition = "2021"
[dependencies]
yew = { version = "0.20.0", features = ["csr"] }
```

导入依赖后，你现在可以更新 `main.rs` 文件，使其与下面的代码一致。首先，导入 `yew::prelude::*` 以引入常用功能。

```
use yew::prelude::*;
#[function_component(App)]
fn app() -> Html {
html! {  }
}
#[derive(Properties, PartialEq)]
struct ButtonProp {
value: i64
}
#[function_component(Button)]
fn increment_button(button: &ButtonProp) -> Html {
let counter = use_state(|| button.value);
let on_click = {
let counter = counter.clone();
move |_| {
let new_value = *counter + 1;
counter.set(new_value);
}
};
html! {

{ "+1" }

{*counter}

}
}
fn main() {
yew::Renderer::::new().render();
}
```

最后，要实际运行项目，你需要在 `hello-yew-world` 目录中添加一个 `index.html` 文件。该文件应与下面列出的内容一致。这个索引文件将作为极其基础的 HTML 骨架，你其余的 Rust 代码将在此基础上添加内容：

现在你已经设置好了所有基本文件，可以开始构建项目了。为此，你需要使用 `cargo` 安装 `trunk`：

```
$ cargo install trunk
```

`trunk` 包是一个 Wasm Web 应用程序打包工具。现在，你可以使用以下命令同时构建并运行你的应用：

```
$ trunk serve --open
```

该命令将构建项目，启动一个 Web 服务器，并打开一个 Web 浏览器连接到本地主机地址 `http://127.0.0.1:8080` 上运行的服务器（参见图 4-6）。`trunk` 包还会在你修改 Rust 代码时自动重新编译并重新加载网页，为你提供快速的反馈循环，以便迭代设计更改。请注意，你必须通过 `http` 而非 `https` 连接。某些 Web 浏览器（如 Chrome）会默认切换到 `https`，因此可能看起来你的代码没有加载。在这种情况下，只需在 `trunk` 后台运行时，在搜索栏中直接输入该地址即可。

此示例的核心在于 `src/main.rs` 文件，该文件定义了两个组件，一个名为 `App`，另一个名为 `Button`。

与标准的 Rust 程序一样，你的 Yew 应用从调用定义在 `src/main.rs` 文件中的 `main()` 函数开始。该函数包含一行代码：

```
yew::Renderer::::new().render();
```

这一行通过将 `app::App` 组件挂载到 HTML 页面的 `<body>` 上来启动 Yew 应用程序。

我们的 `App` 由以下函数定义：

```
#[function_component(App)]
fn app() -> Html {
html! {  }
}
```

这在 Yew 中被称为“函数式组件”。它通过编写一个返回 `Html` 类型的函数，然后使用 `#[function_component(Name)]` 属性注解该函数来创建，其中 `Name` 是你分配给组件的名称。函数体定义了此组件要返回的 HTML。

`html!{}` 宏允许你在 Rust 中编写 HTML 语法，类似于 React 中的 JSX^(⁶⁴)。这个 `app()` 函数定义了将要渲染 `<Button value=0/>` 的 HTML。现在让我们检查一下按钮组件，看看它是如何工作的。

## Yew 组件属性与状态管理

首先，`Button` 组件有一个 `value` 属性，用于定义其初始值。更一般地说，属性（props）是父组件向子组件传递数据的方式，包括初始静态值和随时间变化的值。在 Yew 中，你将组件的属性表示为一个结构体。

![](img/484794_2_En_4_Fig6_HTML.jpg)

一个服务器网页和 HTTP 链接的截图，地址为 `127.0.0.1:8080`。下方显示一个标有“+1”的按钮和数字 8。

**图 4-6**

由 `trunk serve –open` 启动的浏览器

```
#[derive(Properties, PartialEq)]
struct ButtonProp {
    value: i64
}
```

`ButtonProp` 结构体包含 `Button` 组件每个属性的字段。注意派生的属性标记。`Properties` 属性用于告知 Yew 该结构体代表组件的属性，而 `PartialEq` 是 Yew 框架对所有属性的要求。

最后，我们可以进入定义组件的实际函数：

```
#[function_component(Button)]
fn increment_button(button: &ButtonProp) -> Html {
    let counter = use_state(|| button.value);
    let on_click = {
        let counter = counter.clone();
        move |_| {
            let new_value = *counter + 1;
            counter.set(new_value);
        }
    };
    html! {
        <div>
            <button onclick={on_click}>{"+1"}</button>
            <p>{*counter}</p>
        </div>
    }
}
```

`increment_button` 函数接受一个类型为 `&ButtonProp` 的参数，该参数提供我们组件的属性。函数中的第一行使用 `use_state` 函数定义了一个计数器。`use_state` 的返回值是 Yew 所谓的“钩子（hooks）”。该钩子存储状态（初始状态由评估提供给 `use_state` 的闭包确定）。为什么不能使用一个持有值的普通变量？首先，由于整个组件是在函数中定义的，任何局部变量一旦函数执行完毕就会被丢弃。创建钩子可以告知 Yew 框架为该组件创建一个存储状态信息的地方（在我们的例子中，就是一个简单的计数器）。其次，每当钩子中的值被更新时，Yew 会知道哪些组件基于该钩子显示数据，并且可以触发仅重渲染那些组件。这是响应式编程范式的关键思想（最著名的是来自 React 网页框架）。程序员定义组件及其依赖的数据，然后让框架确定当不同数据片段变化时哪些组件需要更新或重渲染。Yew 版本的钩子紧密遵循了原始 React 实现背后的思想。

# 在钩子之后，我们定义了一个回调 `on_click`。为了正确设置这个回调，用花括号 `{...}` 定义了一个新的作用域，然后克隆 `counter` 并赋值给一个新的变量，该变量遮蔽了外层作用域中的同名变量。钩子是引用计数的，其工作方式类似于 Rust 标准库中的 `Arc`。我们在这里先设置一个新作用域并克隆 `counter` 钩子，以便将这个克隆钩子的所有权移入回调中。如果没有内部作用域而直接将 `counter` 移入回调，之后在 `html!` 宏中将无法再引用它。回调本身只是解引用 `counter`（获取其值），加一，然后使用 `counter` 上的 `set` 方法更新其值。这个 `set` 方法连接到 Yew 框架的其他部分，将自动触发任何基于该钩子显示数据的组件进行重渲染。

最后，让我们来看 `html!` 宏。注意 `<p>` 标签内的文本不是硬编码的，而是引用了一个变量 `*counter`，包裹在一对花括号内。这告诉 Yew 在渲染组件时，用钩子内的值替换该文本。回调 `on_click` 也在此处附加到按钮上。现在，每当 `counter` 的值发生变化（例如由于 `on_click` 回调），Yew 就会更新虚拟 DOM 中的组件，而虚拟 DOM 会将变化同步到实际 DOM 并在屏幕上显示。

至此，你可以在命令行中调用 `trunk serve --open`，一个网页浏览器应会打开并显示你的页面。每次点击按钮，计数器都会增加一。

## 4.7 猫咪管理应用

现在你已经掌握了基本的 Yew 应用，可以创建一些更复杂的实例了。在游戏《宝可梦》中，有一种叫做宝可梦图鉴的设备，它是所有宝可梦的索引/百科全书。在本章的剩余部分，我们将构建一个（你猜对了）名为 Catdex 的猫咪索引。Catdex 应具备以下功能：

*   展示猫咪列表。这演示了如何使用模板渲染列表。
*   上传新猫咪。这展示了我们如何在应用中接收输入并存储状态。
*   删除指定猫咪。这展示了我们如何使用属性（props）将信息传递给子组件，以及使用回调（callbacks）将信息传递回父组件。

我们先快速绕道解释一下“属性”和“回调”这两个术语。“Props”是“properties”的缩写，是许多 UI 框架中使用的术语。我们不会深入探讨其技术细节，就我们目前而言，你可以将属性视为 UI 组件的输入参数。它们被设计用来将父组件的数据向下传递到子组件，并且关键在于能够自动高效地在数据变更时更新子组件。回调则是一个更熟悉的概念。父组件将一个函数或闭包传递给子组件。当子组件需要将信息传递回父组件时，它通过调用回调函数，将需要向上传递的信息作为参数传入。这两个概念共同构成了不同组件之间（不涉及共享全局状态时）通信的核心方式。

在本节中，我们重点关注如何在客户端应用中完成上述一系列操作，但你将在下一章看到如何使用服务端方法创建类似的应用。

首先，让我们创建一个新项目并引入 Yew 依赖，命令如下：

```
$ cargo new catdex-yew
$ cd catdex-yew
$ cargo add yew --features csr
```

你需要在项目顶级目录下添加一个 `index.html` 文件，就像你在上一个项目中所做的那样；你可以再次使用之前用过的 index 文件。

接下来，让我们清理 `src/main.rs` 文件，构建一个用于显示猫咪列表的 Yew 组件骨架：

```
use yew::prelude::*;

#[function_component(App)]
fn app() -> Html {
    let cat_list = use_state(|| Vec::new());
    let on_change = {
        let cat_list = cat_list.clone();
        // ...
    };

    html! {
        <div>
            <h1>{ "Catdex" }</h1>
            <input type="file" onchange={on_change} />
            <div>
                { for cat_list.iter().map(cat) }
            </div>
        </div>
    }
}

#[derive(Clone)]
struct CatDetails {
    name: String,
    image: Vec<u8>,
}

fn cat(file: &CatDetails) -> Html {
    // ...
}

fn main() {
    yew::Renderer::<App>::new().render();
}
```

在 `App` 组件函数中，你使用了一个名为 `use_state` 的钩子来保存当前的 `CatDetails` 列表，该列表包含猫咪的名称和图像数据。你还有一个回调函数 `on_change`（我们稍后会填充其内容），它会在文件输入发生变化时触发。然后，我们有一个 `html!` 宏，它提供了基本的骨架，包括一个用于上传文件的文件输入框，以及一个遍历猫咪列表的部分。请注意，我们可以直接在 `html!` 块中使用 `for` 迭代器来模板化生成多个 HTML 条目。在这个例子中，`cat` 函数提供了一种将 `CatDetails` 转换为 HTML 的简单方法，并且可以应用于每个 `CatDetails` 以生成用于显示该猫咪的 HTML。`CatDetails` 本身仅存储猫咪的名称及其图像。

你可以从下面的 `cat` 函数开始完善这个骨架。为实现此功能，你需要通过 `cargo add base64` 引入 `base64` crate。然后，二进制图像数据的 `Vec<u8>` 可以被 base-64 编码并显示为图像。

```
use base64::{engine::general_purpose, Engine};
// ...

fn cat(cat: &CatDetails) -> Html {
    html! {
        <div>
            <p>{ format!( "{}", cat.name )}</p>
            <img src={ format!("data:image/png;base64,{}", general_purpose::STANDARD.encode(&cat.image)) } />
        </div>
    }
}
```

这个初始设置的最后一步也是最棘手的一步是上传文件并将其保存到猫咪列表中。你可以查看下面的 Rust 代码来了解最后步骤。请注意，完成这些最终步骤需要几个额外的 crate，可以通过以下命令将这些 crate 添加到 Cargo 中：

```
$ cargo add js-sys
$ cargo add gloo-file --features futures
$ cargo add wasm-bindgen-futures
$ cargo add web-sys
```

我们之前见过 `web-sys` 这个库，它用于从 Rust 访问底层 JavaScript 原语。`js-sys` crate 与此类似，而 `gloo_file` crate 则围绕传统的 JavaScript 接口提供更高层次的抽象。这三者都以某种形式需要用于处理加载到浏览器中的文件。最后，由于在撰写本文时 Yew 不支持在钩子中直接使用异步，我们需要使用一个本地异步执行器来运行 `read_as_bytes` 函数，该函数将实际读取文件内容到内存中。

```
use std::ops::Deref;
use gloo_file::File;
use wasm_bindgen_futures::spawn_local;
use web_sys::{FileList, HtmlInputElement};

// ...

fn app() -> Html {
    // ...
    let on_change = {
        let cat_list = cat_list.clone();
        move |e: Event| {
            let cat_list = cat_list.clone();
            spawn_local(async move {
                let input: HtmlInputElement = e.target_unchecked_into();
                let files = upload_file(input.files());
                let mut interior_cat_list = cat_list.deref().clone();
                for file in files {
                    let new_details = CatDetails {
                        name: file.name(),
                        image: gloo_file::futures::read_as_bytes(&file)
                            .await
                            .unwrap(),
                    };
                    interior_cat_list.push(new_details)
                }
                cat_list.set(interior_cat_list);
            })
        }
    };
    // ..
}

// ...

fn upload_file(files: Option<FileList>) -> Vec<File> {
    files
        .map(|files| {
            js_sys::try_iter(&files)
                .unwrap()
                .unwrap()
                .map(|v| web_sys::File::from(v.unwrap()))
                .map(File::from)
                .collect()
        })
        .unwrap_or_default()
}

// ...
```

![img/484794_2_En_4_Fig7_HTML.jpg](img/484794_2_En_4_Fig7_HTML.jpg)

图 4-7：一个网页服务器的截图，其中输入了 http 标签，服务器显示“选择文件”按钮（该按钮已被选中），标题为“Catdex”，下方显示一张来自 png 文件格式的英国短毛猫的照片。

`on_change` 回调需要几层嵌套闭包才能正确处理生命周期。首先，克隆 `cat_list`，以便将克隆的副本传递到实际回调中，该回调从 `move |e: Event|` 这一行开始。我们需要在闭包内部再次克隆 `cat_list`，因为它要被传入 `spawn_local` 中使用的异步块。在那里，我们将事件转换为我们知道它来自的 `HtmlInputElement`，并将其文件列表传递给辅助函数 `upload_file`。该函数从列表中提取出 `File` 类型，并将其转换为 `Vec<File>`，这在 Rust 中更易于处理。然后迭代这个向量，以提取名称并读取字节。为了将这些数据传入我们的钩子，我们首先克隆钩子中的当前状态，将新的猫咪追加到向量末尾，然后通过 `set` 方法将钩子状态设置为这个新增了猫咪的更大向量。这个过程可能有点消耗性能（仅仅为了添加一只新猫咪而复制所有猫咪图像数据是额外的工作），Yew 有其他更复杂但可以优化处理大型数据（如图像）而无需复制的钩子。不过目前你可以坚持使用简单的 `use_state` 钩子，因为性能仍然不错，并且这使得本示例更简单一些。

### CSS 样式美化

我们有了一个基础示例，但页面相当简陋，而且猫的图片最终可能显示成各种不同的大小，每张图片以其原始尺寸垂直排列。我们希望 Catdex 能拥有整齐划一的猫咪阵列，按规则网格布局。为此，我们可以引入一些 CSS 来美化页面。

`Yew` 本身并没有在其 crate 中内置官方的 CSS 支持。不过，有一个庞大的 crate 生态系统允许将 CSS 集成到 `Yew` 项目中。对于本项目，你将使用启用了 `yew` 和 `parser` 特性的 `stylist` crate：

```
$ cargo add stylist --features yew
$ cargo add stylist --features parser
```

添加样式所需的改动相对较小。我们只会在 `App` 组件上执行这些操作，但通常你可以根据需要为任何组件单独应用样式。

```
// ...
use stylist::{yew::styled_component, Style};
#[styled_component(App)]
fn app() -> Html {
const CSS: &str = include_str!("index.css");
let stylesheet = Style::new(CSS).unwrap();
// ...
html! {

{format!("Catdex")}

{ for cat_list.iter().map(cat) }

}
}
```

![](img/484794_2_En_4_Fig8_HTML.jpg)

一个网页服务器页面的截图，其中输入了 http 标签，服务器显示了一个被选中的“选择文件”按钮，该按钮展示了 3 张猫咪照片，包括布偶猫、波斯猫和英国短毛猫，格式为 jpg。

**图 4-8** 添加了 CSS 样式后的 Catdex

在我们的 Rust 代码中，我们用 `styled_component` 替换了 `function_component`。然后我们使用 `include_str!` 宏从 `src` 文件夹加载 `index.css`，并将此字符串转换为样式表。最后，顶层的 `div` 以类属性的形式获取了此样式表。这些相对简单的步骤允许任何组件拥有自己的样式，并且父组件可以按照正常的层叠方式将其样式应用于子组件。你可以在图 4-8 中看到添加这些样式表后的效果。

```
.cats {
display: flex;
}
.cat {
border: 1px solid grey;
min-width: 200px;
min-height: 350px;
margin: 5px;
padding: 5px;
text-align: center;
}
.cat > img {
width: 190px;
}
```

此时，你可以再次运行 `trunk serve --open`，应该能看到页面加载。尝试上传几只猫，看看样式框如何调整它们的大小和显示方式。

### 删除文件

当前页面设计存在一个明显的问题：你可以将猫咪添加到页面，但无法删除任何已添加的猫咪（例如，因为错误上传）。是时候解决这个问题了。

首先，我们需要在顶层的 `App` 组件中创建一个回调，当提供文件名时，该回调会从猫咪列表中移除该猫咪：

```
// ...
fn app() -> Html {
let delete_cat = {
let cat_list = cat_list.clone();
Callback::from(move |name: String| {
let interior_cat_list = cat_list.deref().clone();
let new_cat_list: Vec = interior_cat_list
.into_iter()
.filter(|cat| cat.name != name).collect();
cat_list.set(new_cat_list);
})
};
html! {

{"Catdex"}

{ for cat_list.iter().map(
|val| cat(val, delete_cat.clone())
) }

}
}
// ...
```

创建 Yew 的 `Callback` 需要传入一个闭包，该闭包会在回调被触发时执行。就像我们创建用于添加猫咪的闭包时一样，这里我们克隆一份 `cat_list` 并将其传入闭包。闭包本身相对简单：给定要移除的猫咪名称，闭包会搜索猫咪列表并移除该猫咪，收集剩余的猫咪并使用它们通过 hook 设置一个新的猫咪列表。然后可以将此回调传递给 `cat` 函数，以添加到每个正在显示的猫咪上。

接下来，你需要一个按钮组件，当点击时会触发此回调。类似于 Hello World 示例中的按钮，下面的代码创建了一个可以嵌入到更大应用中的函数式组件 `Button`。利用组件的 props，你可以传入按钮文本、要发送给回调的名称以及要触发的回调。这个通用按钮组件会在点击时触发回调，并发出在 `name` 中设置的任何字符串。`cat` 函数被修改为除了接受 `CatDetails` 外，还接受一个回调，并且为该函数添加了按钮，以用于每只猫咪。请特别注意数据如何向下传递给子组件以及如何向上传递给父组件：在属性（properties）中设置值允许父组件设置子组件的值，而在属性中提供回调则为子组件提供了向父组件回传信息的方法。

```
#[derive(Properties, PartialEq)]
struct ButtonProp {
text: String,
name: String,
on_click: Callback
}
#[function_component(Button)]
fn delete_button(button: &ButtonProp) -> Html {
let on_click = {
let name = button.name.clone();
let callback = button.on_click.clone();
move |_| {
callback.emit(name.clone())
}
};
html! {

{ {button.text.clone()} }

}
}
fn cat(cat: &CatDetails, callback: Callback) -> Html {
html! {

{ format!( "{}", cat.name )}

}
}
```

带有交互式删除按钮的最终结果如图 4-9 所示。添加猫咪后，点击“Delete”按钮会将该猫咪从页面移除。

![](img/484794_2_En_4_Fig9_HTML.jpg)

一个网页服务器页面的截图，其中输入了 http 标签，服务器显示了一个被选中的“选择文件”按钮。它展示了 3 张 jpg 格式的猫咪照片，包括布偶猫、波斯猫和英国短毛猫，并提供了删除按钮。

**图 4-9** 具备删除功能的 Catdex

## 4.8 Wasm 替代方案

WebAssembly 是一个适用于多种应用的通用平台，因此有许多专注于不同主题的工具和框架。

本章介绍的工具大多由 Rust 和 WebAssembly 工作组维护。^(⁶⁵) 其中包括 `web-sys` 和 `js-sys` 这两个 crate。但 `web-sys` 提供了非常底层的 API，可能对用户不太友好。它们的 API 也是 JavaScript API 的直接映射，因此语法并非地道的 Rust 风格。它还使用了一个名为 `cargo-web` 的不同构建系统，^(⁶⁶) 该构建系统不像 `wasm-bindgen` 那样依赖 `npm` 和 `web-pack`。`Stdweb` 自版本 0.4.16 起已兼容 `wasm-bindgen`。你可以在基于 `wasm-bindgen` 的项目中开始使用 `stdweb`，并且可以使用 `wasm-bindgen` 工具链进行构建。我们最终选择使用 `trunk`^(⁶⁷) 进行打包和部署，因为它是构建和部署 Yew 应用程序的默认推荐工具。

Rust 和 WebAssembly 工作组还致力于构建一个名为 `gloo` 的高级工具包，^(⁶⁸) 我们在本章中用它来处理文件操作。虽然 `gloo` 的开发速度比某些其他底层库稍慢，但它仍然是一个重要且有用的库，并且会持续更新。

还有许多与 Yew 类似的前端框架。它们大多受到其他语言中流行的前端框架和模式（如 Elm、React 和 Redux）的启发。仅举几例（按字母顺序排列）：

- `Darco`^(⁶⁹)：受 Elm 和 Redux 启发。
- `Percy`^(⁷⁰)：支持同构 Web 应用，即同一份代码同时在服务器端和客户端运行。
- `Seed`^(⁷¹)：受 Elm、React 和 Redux 启发。
- `Smithy`^(⁷²)
- `rust-dominator`^(⁷³)
- `squark`^(⁷⁴)
- `willow`^(⁷⁵)：受 Elm 启发。

但 WebAssembly 并不仅限于浏览器。理论上，Wasm 运行时几乎可以嵌入（或独立运行）到任何环境中。一些有趣的例子包括：

- 作为后端 Web 服务器提供服务。
- 为 Istio^(⁷⁶) 插件提供支持。
- 在物联网设备上运行。
- 驱动机器人。

有一个跨行业联盟，名为字节码联盟（Bytecode Alliance）^(⁷⁷)，致力于推动 WebAssembly 在浏览器之外的发展。他们的项目包括以下内容：

- `Wasmtime`^(⁷⁸)：一个 Wasm 运行时。
- `Cranelift`^(⁷⁹)：一个为 `Wasmtime` 提供支持的代码生成器。
- `Lucet`^(⁸⁰)：一个 Wasm 编译器和运行时，允许你在沙箱中执行不受信任的 Wasm 代码。
- `WAMR`^(⁸¹)：WebAssembly 微型运行时（WebAssembly Micro Runtime）。

这些项目中有许多是用 Rust 构建的，或者与 Rust 兼容。因此，如果你对 WebAssembly 的发展感兴趣，应该密切关注它们的进展。

## 4.9 结论

在本章中，你学习了如何将 Rust 编译为 WebAssembly，并在 Web 上加以利用。你从创建一个简单的 Hello World 项目开始，该项目演示了如何从 Rust 触发浏览器功能。然后，你使用 Rust 编译了一个 Wasm 模块，该模块接管了 JavaScript 图片缩放前端中的一些较重计算任务。接着，你又使用 `yew` crate 完全用 Rust 编写了整个前端，创建了一个可以从网页加载、显示和删除猫咪图片的应用程序。在接下来的几章中，你将看到在 Web 上使用 Rust 的新方法，重点更多地放在后端。

**脚注**

1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42