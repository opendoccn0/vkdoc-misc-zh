# 6. 使用 WebAssembly 的高性能 Web 前端

我们已经看到 Rust 如何在后端以多种不同方式帮助我们：静态 Web 服务器、REST API、无服务器计算和 WebSocket。但是，你能在前端使用 Rust 吗？答案是肯定的！随着 `WebAssembly`^(⁸⁹)（缩写为 `Wasm`）的引入，你可以将 Rust 程序编译为 `WebAssembly`，并在浏览器中与 JavaScript 一起运行。

## 什么是 WebAssembly？

`WebAssembly` 是一种针对基于堆栈的虚拟机运行的二进制指令格式的开放标准。其最初的设计目标是在 Web 浏览器中提供接近原生的性能。你可以将其视为 Web 的汇编语言。`WebAssembly` 是万维网联盟（W3C）的推荐标准，并已在所有主流浏览器中实现。

`WebAssembly` 的设计目标是接近原生速度运行。它不要求你使用垃圾回收器（GC）^(⁹⁰)。它可以作为许多语言（如 C、C++ 和 Rust）的编译目标。因此，你可以使用自己喜欢的高级编程语言编写前端应用程序，并获得可预测的性能。

你可能想使用 Rust 编译成 `WebAssembly` 的几个原因包括：

*   在浏览器中享受 Rust 的高级语法和底层控制能力
*   由于 Rust 的最小化运行时，下载体积小巧的 `.wasm` 二进制文件可以节省带宽
*   重用大量现有的 Rust 库集合
*   通过 `wasm-pack` 工具链使用熟悉的前端工具，如 ES6 模块、`npm` 和 `webpack`

关于 `WebAssembly` 也存在一些常见的误解：

*   `WebAssembly` 并不会完全取代 JavaScript。它旨在与 JavaScript 一起运行并作为其补充。
*   尽管 `WebAssembly` 最初针对浏览器，但它并不局限于浏览器。`WebAssembly` 运行时理论上可以在任何地方运行。例如，在服务器端或物联网设备中。

`WebAssembly` 的一个常见用例是加速 JavaScript Web 应用程序的性能瓶颈。用户界面（UI）可以使用 HTML、CSS 和 JavaScript 构建。但是，当应用程序需要执行 CPU 密集型任务时，它会调用 `WebAssembly`。计算的结果可以传回给 JavaScript 进行显示。

有些框架更进一步，允许你用 Rust 编写整个前端应用程序。它们通常从其他流行的前端框架（如 React 和 Elm）中汲取灵感，并使用虚拟 DOM^(⁹¹)。Rust 代码被编译成 `Wasm`，然后由虚拟 DOM 渲染到屏幕上。

## 你将构建什么？

首先，你将构建一个 Hello World 应用程序。该应用程序将从 Rust 创建一个浏览器的 `alert()`。这个示例将向你展示让 `WebAssembly` 程序运行起来的过程。你还将了解 `WebAssembly` 如何与 JavaScript 协同工作。

在第 2 章的 Catdex 示例中，你允许用户上传猫咪照片。但用户可能会上传分辨率非常高的照片，这会占用大量带宽。为了节省带宽，你可以在前端在上传之前调整照片大小。但图像调整大小是一项 CPU 密集型工作，因此在 `WebAssembly` 中实现调整大小算法是合理的。你将构建一个前端应用程序来减小猫咪图像的尺寸。

一旦你理解了 `WebAssembly` 如何与 JavaScript 协同工作，你就可以开始使用一个完全基于 Rust 的前端框架。你将从 hello world 风格的示例开始，熟悉其设置和构建过程。这个示例将包含一个可以增加计数器的按钮。

最后，你将使用 Yew^(⁹²) 框架重新构建猫咪照片调整大小的应用程序。

## Hello WebAssembly！

在 `WebAssembly` 中运行 Hello World 程序需要好几个步骤。从概念上讲，这是将一些 Rust 代码作为 `WebAssembly` 在浏览器中运行的方法：

1.  编写 Rust 代码，向 JavaScript 暴露功能，并处理 JavaScript 与 `Wasm` 之间的数据传递。
2.  使用编译器工具链将 Rust 代码编译成 `.wasm` 二进制文件。
3.  在 Web 服务器上托管 `.wasm` 文件。
4.  编写一个 HTML 和 JavaScript 页面来加载这个 `.wasm` 文件。
5.  在 JavaScript 文件中，`fetch`^(⁹³) 这个 `.wasm` 文件，并使用 `WebAssembly.instantiateStreaming()`^(⁹⁴) API 来编译和实例化 `.wasm` 模块。
6.  在 JavaScript 中，调用 `.wasm` 模块导出的函数。

这些步骤很繁琐，并且感觉不像 `cargo` 或 `npm` 提供的那样灵活易用。幸运的是，有一个名为 `wasm-pack` 的工具，它集成了许多工具，使这个过程更加顺畅。此外，为了避免编写样板代码，你可以使用 `wasm-pack-template`^(⁹⁵) 模板来快速生成项目。

### 设置开发环境

要设置 `wasm-pack`，请访问 `https://rustwasm.github.io/wasm-pack/installer/`。对于 Linux，只需在终端中执行以下命令即可^(⁹⁶)：

```
curl https://rustwasm.github.io/wasm-pack/installer/init.sh \-sSf | sh
```

`Wasm-pack` 帮助你将该项目打包成一个 npm（Node 包管理器）包，因此熟悉现代 JavaScript 开发的开发人员可以轻松上手。为了正确打包和发布该包，你需要像第 5 章那样安装命令行工具 `npm`。

最后，我们需要安装 `cargo-generate`，这是一个 `cargo` 子命令，可帮助你使用模板创建新项目。只需在命令行中运行此命令：

```
cargo install cargo-generate
```

好的，作为一名高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例，将给定的英文文本翻译成中文。

### 创建项目

现在，您已经安装了所有必要的工具。可以通过运行以下命令开始创建项目：

```
cargo generate --git https://github.com/rustwasm/wasm-pack-template
```

该命令让 `cargo-generate` 从 GitHub 下载 `wasm-pack-template` 模板并在本地创建一个项目。`cargo-generate` 会询问您项目名称，可以将其命名为 `hello-wasm`。`cargo-generate` 完成后，您会在当前目录中看到一个 `hello-wasm` 文件夹。

在 `hello-wasm` 文件夹中，您会找到一个相当典型的 cargo 库项目，包含 `Cargo.toml` 和 `src/lib.rs`。但如果您仔细查看清单 6-1 中所示的 `Cargo.toml` 文件，就会发现它有一些有趣的功能。^((97))

```
[package]
name = "hello-wasm"
version = "0.1.0"
authors = ["Shing Lyu"]
edition = "2018"
[lib]
crate-type = ["cdylib", "rlib"]
[features]
default = ["console_error_panic_hook"]
[dependencies]
wasm-bindgen = "0.2.63"
#### console_error_panic_hook crate 通过 console.error 记录 panic
#### 来提供更好的调试体验。这对开发很有帮助，
#### 但需要所有的 std::fmt 和 std::panicking 基础设施，
#### 因此在部署时不利于代码体积。
console_error_panic_hook = {
version = "0.1.6",
optional = true
}
#### wee_alloc 是 wasm 的一个微型分配器，代码体积仅为约 1K，
#### 相比之下，默认分配器的代码体积约为 10K。
#### 但它的速度比默认分配器慢。
#### 目前，在将 wasm 作为目标时，wee_alloc 需要 Rust 的夜间构建版本。
wee_alloc = { version = "0.4.5", optional = true }
[dev-dependencies]
wasm-bindgen-test = "0.3.13"
[profile.release]
#### 告诉 rustc 为代码体积进行优化。
opt-level = "s"
清单 6-1
由 cargo-generate 生成的 Cargo.toml
```

# 构建与前端集成

`crate-type` 是 `cdylib`（C 动态库）和 `rlib`（Rust 库）。`Cdylib` 确保输出是一个遵循 C 外部函数接口 (FFI) 约定的动态库。所有 Rust 特有的信息都会被剥离。这有助于将我们的代码编译为 Wasm 的 LLVM 编译器理解导出的接口。添加 `Rlib` 是为了运行单元测试；编译为 WebAssembly 不需要它。

由于浏览器会通过互联网下载 `.wasm` 二进制文件，因此保持二进制文件体积小至关重要，这样才能加快下载速度。您会注意到，在 `[profile.release]` 中，`opt-level` 选项设置为 `s`，这意味着为代码体积优化。模板还选择使用名为 `wee_alloc` 的自定义内存分配器，该分配器针对代码体积进行了优化。

它还添加了 `wasm-bindgen` crate，用于在 WebAssembly 和 JavaScript 之间生成绑定。您可以在 `src/lib.rs` 文件中看到 `wasm-bindgen` crate 的使用（清单 6-2）。

```rust
mod utils;
use wasm_bindgen::prelude::*;
// 当启用了 wee_alloc 特性时，使用 wee_alloc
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
清单 6-2
模板生成的 lib.rs 文件
```

`src/lib.rs` 中的前几行设置了 `wee_alloc` 分配器，我们不会详细讨论它们。接下来的两个代码块是这个 hello world 示例的关键。该文件试图完成以下工作：

1. 将 JavaScript DOM API `window.alert()` 暴露给 Rust/Wasm。

2. 将一个名为 `greet()` 的 Wasm 函数暴露给 JavaScript。

3. 当 JavaScript 调用 `greet()` Wasm 函数时，从 Wasm 调用 `alert()` 函数，在浏览器中显示一个弹出消息。

清单 6-2 中的以下代码块将 `window.alert()` 函数暴露给 Wasm：

```rust
#[wasm_bindgen]
extern {
    fn alert(s: &str);
}
```

`extern` 代码块告诉 Rust，这个函数被定义为一个外部函数接口（FFI）。Rust 可以调用这个在其他地方定义的 JavaScript 外部函数。

请注意，`alert` 函数接受一个 `&str` 参数。这与接受 JS `String` 的 JavaScript `alert` 函数相匹配。

然而，根据 Wasm 规范，只允许在 JavaScript 和 Wasm 之间传递整数和浮点数。那么，我们如何将 `&str` 作为参数传递呢？这是 `wasm_bindgen` 的魔力所在。`#[wasm_bindgen]` 属性告诉 `wasm_bindgen` 创建一个绑定。`Wasm_bindgen` 生成 Wasm 代码，将 `&str` 编码为整数数组，传递给 JavaScript，然后生成 JavaScript 代码，将整数数组转换回 JavaScript 字符串。

`Wasm_bindgen` 以相反的方式工作：您可以使用 `pub fn greet()` 暴露一个 Rust 函数，并用 `#[wasm_bindgen]` 属性对其进行注解。`Wasm_bindgen` 会将此函数编译为 Wasm 并暴露给 JavaScript。

**注意**

您可能想知道 `src/utils.rs` 和在 `Cargo.toml` 中定义的 `console_error_panic_hook` 特性是做什么的。当 Rust 代码 panic 时，您在浏览器的控制台中只会看到一条通用的 Wasm 错误消息。`console_error_panic_hook` 特性会在浏览器的控制台中打印一条关于 panic 的、包含更多信息的错误消息，这有助于您调试。`console_error_panic_hook` 特性需要显式地初始化一次，因此 `src/utils.rs` 提供了一个小函数来完成此项工作。

如果现在运行 `wasm-pack build`，`wasm-pack` 将确保您拥有正确的工具链（例如，通过 `rustup` 下载正确的编译目标），并将您的代码编译为 Wasm。您会在 `pkg` 文件夹中看到输出。`Wasm-pack` 会生成几个文件：

* `hello_wasm_bg.wasm`：编译后的 Wasm 二进制文件，其中包含您暴露的 Rust 函数。

* `hello_wasm.js`：一些围绕 Wasm 函数的 JavaScript 绑定包装器，使得值传递更方便。

* `hello_wasm_bg.d.ts`：TypeScript 类型定义。如果您想用 TypeScript 开发前端，这很有用。

* `hello_wasm.d.ts`：TypeScript 定义。

* `package.json`：`npm` 项目元数据文件。当您将包发布到 `npm` 时，这会很有用。

* `README.md`：给包用户的简短介绍性说明。如果您发布此包，它会显示在 `npm` 网站上。

**注意**

TypeScript 是一种通过添加静态类型定义来构建于 JavaScript 之上的编程语言。作为一名 Rust 开发者，您已经知道静态类型的力量。由于您为 Wasm 编写的 Rust 代码是类型化的，因此将其与类型化的 TypeScript 一起使用是合理的，而不是 JavaScript，这样您就可以端到端地享受静态类型的强大功能。

`Wasm-pack` 不强制您使用 TypeScript，因此它生成一个包含实现的 `.js` 文件和一个包含 TypeScript 类型定义的 `.d.ts` 定义文件。如果前端使用 JavaScript，它可以只使用 `.js` 文件而忽略 `.d.ts` 文件。但如果前端使用 TypeScript，它就可以引用 `.d.ts` 文件来强制执行类型检查。

由于 TypeScript 是一个需要单独一本书才能讲清楚的主题，在本书中我将坚持使用 JavaScript。

### 创建前端

我们已准备好 Wasm 包，但如何让它运行在网页上呢？由于 Wasm 尚不支持 ES6 的 `import` 语句，你需要先 `fetch` 下载 `.wasm` 文件，然后调用 `WebAssembly.instantiateStreaming()` 这个 Web API 来实例化它。这样做相当繁琐，而且感觉不如 `npm` 风格的工作流自然。相反，我们可以使用 Webpack 来简化将 Wasm 包导入 JavaScript 应用的方式。

Webpack 是一个用于打包 JavaScript 文件的多功能工具。它可以分析你各种 JavaScript 文件以及从 `npm` 安装的包之间的依赖关系，并将它们打包成一个 `.js` 文件。这减少了下载多个 JavaScript 文件的开销，也降低了运行时缺少依赖的风险。我们希望从 Webpack 中获得的最重要特性是使用 ES6 的 `import` 语句来导入 Wasm 包。这样你就可以避免所有那些用于 `fetch` `.wasm` 文件并实例化它的样板代码。

Webpack 需要进行一些配置才能与 Wasm 协同工作。为了省去你的麻烦，我们将使用另一个模板——`create-wasm-app`^(⁹⁸)。这个模板创建了一个前端网页项目，并附带用于 Wasm 的 Webpack 配置。要基于此模板初始化项目，只需在 `hello-wasm` 文件夹内的命令行中运行以下命令：

```bash
npm init wasm-app client
```

此命令将下载 `create-wasm-app` 模板^(⁹⁹)，并在名为 `client` 的文件夹中创建项目。

**提示**

当你运行 `cargo generate` 时，`cargo` 会在创建的项目目录中初始化一个 Git 项目。当你运行 `npm init wasm-app client` 时，`npm` 也会在 `client` 文件夹内初始化一个独立的 Git 仓库。这样你就得到了两个 Git 仓库，一个嵌套在另一个里面。如果你想在单个 Git 仓库中对整个项目进行版本控制，可以删除内部的 `client/.git` 文件夹。

由于该模板创建的是一个前端项目，应该有一个 HTML 文件作为入口点。你可以在 `client` 文件夹中找到 `index.html` 文件，如代码清单 6-3 所示。

## Hello wasm-pack!

```text
Hello wasm-pack!

This page contains webassembly and javascript content,
please enable javascript in your browser.
```

### 代码清单 6-3 模板生成的 `index.html` 文件

`index.html` 文件是一个非常简单的 HTML 页面。它通过一个 `<script>` 标签引入了 `bootstrap.js` 文件，如代码清单 6-4 所示。

```javascript
// A dependency graph that contains any wasm must
// all be imported asynchronously. This 'bootstrap.js'
// file does the single async import, so that no one
// else needs to worry about it again.
import("./index.js")
.catch(e => console.error("Error importing 'index.js':", e));
```

### 代码清单 6-4 `bootstrap.js` 文件

这个 `bootstrap.js` 文件异步地导入 `index.js` 文件。这是 Webpack v4 的限制，导致文件不能同步导入。代码清单 6-5 所示的 `index.js` 文件才是实际使用 Wasm 包的文件。

```javascript
import * as wasm from "hello-wasm-pack";
wasm.greet();
```

### 代码清单 6-5 `index.js` 文件

在 `index.js` 中，模板导入了一个名为 `hello-wasm-pack` 的 npm 上的演示 Wasm 包。但我们想直接使用你在父目录中刚刚构建好的 Wasm 项目。该怎么修改呢？你需要打开 `package.json` 文件并添加一个 `dependencies` 部分，如代码清单 6-6 所示。

```json
{
  "name": "create-wasm-app",
  // ...
  "dependencies": {
    "hello-wasm": "file:../pkg"
  },
  "devDependencies": {
    // Removed the hello-wasm-pack package
    "webpack": "ˆ4.29.3",
    "webpack-cli": "ˆ3.1.0",
    "webpack-dev-server": "ˆ3.1.5",
    "copy-webpack-plugin": "ˆ5.0.0"
  }
}
```

### 代码清单 6-6 在 `package.json` 中添加本地依赖

在 `dependencies` 中，你定义了一个名为 `hello-wasm` 的新包，而 `file:../pkg` 意味着该包位于相同文件系统中的 `../pkg` 文件夹内。别忘了同时从 `devDependencies` 中移除未使用的 `hello-wasm-pack` 演示包。

然后你可以回到代码清单 6-3，将第一行改为：

```javascript
import * as wasm from "hello-wasm";
```

这将加载 `hello-wasm` 包。下一行调用了你从 Rust 导出的 `greet` 函数：

```javascript
wasm.greet();
```

如前所述，没有 Webpack，`import` 语句将无法工作。这个模板已经包含了我们所需的所有 Webpack 配置，包括：

* `webpack.config.js`：Webpack 特定的配置。
* `package.json`
    * `devDependencies`：此部分指定了所有依赖项，例如 `webpack`、`webpack-cli`、`webpack-dev-serve` 和 `copy-webpack-plugin`。
* `scripts`：此部分提供了两个命令：
    * `build`：使用 Webpack 将源代码打包到 `./dist` 文件夹中。
    * `start`：启动一个开发服务器，它立即打包代码并提供服务。它还会监控源代码的变化，并在需要时重新打包。

你需要进入 `client` 文件夹并运行 `npm install` 来安装 Webpack 及其依赖项。一旦依赖安装完成，你就可以运行 `npm run start`，这会调用 `webpack-dev-server`。这个开发服务器会在你的代码发生变化时运行 Webpack 来打包代码，并在地址 `http://localhost:8080` 上提供服务。当你在网页浏览器中打开该 URL 时，应该会看到一个弹出警告，显示消息 `Hello, hello-wasm!`（图 6-1）。

![../images/485175_1_En_6_Chapter/485175_1_En_6_Fig1_HTML.jpg](img/485175_1_En_6_Fig1_HTML.jpg)

**图 6-1** 弹出警告

顾名思义，开发服务器仅供开发使用。如果你想将此网站投入生产，则必须：

* 运行 `npm run build`。
* 将 `./dist` 文件夹中创建的文件部署到生产级 Web 服务器上。

## 使用 WebAssembly 调整图像大小

你刚刚实现的 Hello World 项目可能看起来有些多此一举。为什么 JavaScript 要调用 Wasm，然后让 Wasm 再去调用 JavaScript 的 Web API `alert`，而不是让 JavaScript 直接调用 `alert` 呢？Wasm 真正的用武之地在于它能替代 JavaScript 应用中的性能瓶颈。由于 Wasm 被设计为以接近原生的速度运行，因此将有性能要求的 JavaScript 部分交给 Wasm 处理，而将其他部分保留在 JavaScript 中以保持灵活性和开发便利性，是很有意义的。

前端图像处理就是一个对性能要求很高的例子。图像处理算法通常计算量巨大。如果能够使用 Wasm 来处理核心的图像处理算法，它的运行速度可能会远快于 JavaScript 实现的版本。

你已经实现了猫咪照片上传服务，但如果没有一些基本的图像处理功能，比如调整大小和旋转，这个服务就不完整。因此，你将使用 JavaScript 和 Wasm 构建一个非常基础的图像处理工具。让我们从一个最简单的功能开始：调整大小。

在计算机中表示图像的最简单方式是存储每个像素的颜色值。你可能在基础物理课上学到过，通过将红色、绿色和蓝色以不同的强度相加，可以创造出不同的颜色。如果我们用 8 位整数表示每个颜色分量的强度，那么我们可以表示 2⁸ × 2⁸ × 2⁸ = 256 × 256 × 256 = 1677216 种不同的颜色。

为了节省存储空间，图像可以通过多种方式进行压缩，以便在内存中更高效地表示。同时还有数百种文件格式用于存储图像数据，例如 PNG、JPEG 和 GIF。由于这不是一本关于数字图像处理的书，我们将依赖一个名为 `image` 的现有 Rust 库来处理图像格式的所有细节。`image` 库不仅可以帮助你读写各种图像格式，还提供了一些图像处理算法，如调整大小、旋转、反转等。这也展示了将 Rust 编译为 Wasm 的一个好处：你可以基于 Rust 丰富的库生态系统构建可靠且高性能的库。

首先，你需要使用与之前相同的命令创建一个 Wasm 项目：

```bash
cargo generate --git https://github.com/rustwasm/wasm-pack-template
```

这次，将项目命名为 `wasm-image-processing`。然后将 `image` 库添加到 `Cargo.toml` 的 `[dependencies]` 部分：

```toml
[package]
name = "wasm-image-processing"
//...
[dependencies]
wasm-bindgen = "0.2"
image = "0.23.2"
```

让我们考虑一下暴露给 JavaScript 的 API 应该是什么样子。我们想暴露给 JavaScript 的第一个功能是一个可以调整图像大小的函数。为了简化操作，我们可以让这个函数将图像缩小一半，这样你就不必处理传递不同缩放比例的问题。该函数可能类似于代码清单 6-7 所示。

# 将图像缩小一半的 Wasm API

```rust
extern crate web_sys;
mod utils;
use wasm_bindgen::prelude::*;
// 当启用 wee_alloc 特性时，使用 wee_alloc
// 作为全局分配器。
#[cfg(feature = "wee_alloc")]
#[global_allocator]
static ALLOC: wee_alloc::WeeAlloc = wee_alloc::WeeAlloc::INIT;
#[wasm_bindgen]
pub fn shrink_by_half(
original_image: SomeKindOfImageType,
width: u32,
height: u32
) -> SomeKindOfImageType {
// ...
}
```

`shrink_by_half()` 函数应该接收一个我们尚不知道类型的图像（`SomeKindOfImageType`），确定该图像的宽度和高度^( ¹⁰¹ )（类型为 `u32`），然后返回缩小一半后的图像。

`original_image` 及其返回的图像应该是什么类型？我们可以从将要使用的 `image` 库中的 `resize` 函数得到提示。该函数位于 `image::imageops` 中，其函数签名如代码清单 6-8^( ¹⁰² ) 所示。

```rust
pub fn resize(
image: &I,
nwidth: u32,
nheight: u32,
filter: FilterType
) -> ImageBuffer::Subpixel>>
where
I::Pixel: 'static,
::Subpixel: 'static,
```

`image` 参数接收一个实现了 `GenericImageView` trait 的图像。因此我们知道需要接收某种图像数据，这种数据可以转换为实现了 `GenericImageView` 的类型。返回类型是 `ImageBuffer`，它可以转换为 JavaScript 能够解释为图像的数据。它还接收新的宽度（`nwidth`）和新的高度（`nheight`）作为 `u32` 类型。最后一个参数 `filter` 接收一个名为 `FilterType` 的枚举。这允许你选择用于缩放图像的算法。你可以选择最近邻算法^( ¹⁰³ )，因为它简单且速度快。

所以现在我们知道需要一些可以转换为实现了 `GenericImageView` trait 的数据。也许我们还可以看看前端能提供什么。你可以像之前一样在当前 `wasm-image-processing` 文件夹内创建一个前端项目：

```
npm init wasm-app client
```

在 `client/index.html` 文件中，复制并粘贴以下 HTML 代码（代码清单 6-9）。

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>猫咪图像处理器</title>
  </head>
  <body>
    <noscript>
      此页面包含 WebAssembly 和 JavaScript 内容，
      请在浏览器中启用 JavaScript。
    </noscript>
    <input type="file" id="file-selector" accept="image/*" />
    <button id="shrink-btn">缩小</button>
    <canvas id="canvas"></canvas>
    <script src="./index.js"></script>
  </body>
</html>
```

该页面包含以下元素：

*   `<input type="file">`：这是一个文件选择器，允许你从计算机中选择一张图像。
*   `<button>缩小</button>`：当点击此按钮时，应调用 Wasm 函数来缩小图像。
*   `<canvas>`：此画布用于显示图像。

`<canvas>` 是一个 HTML 元素，可用于使用 JavaScript 绘制图像。你可以使用 JavaScript API 将图像渲染到其上。它还提供了一些 API 来读取渲染后的图像数据，这对于将图像转换为 Rust/Wasm 可以理解的数据非常有用。

让我们将此过程分解为三个步骤：

1.  使用 `<input type="file">` 将本地图像加载到 `<canvas>` 上。
2.  从 `<canvas>` 提取图像数据并将其传递给 Wasm 进行调整大小。
3.  从 Wasm 接收调整大小后的图像数据并将其显示在 `<canvas>` 上。

### 将图像文件加载到 `<canvas>` 上

你可以仅用 JavaScript 将图像文件加载到 `<canvas>` 上。打开 `index.js` 文件并添加清单 6-10 中的代码。

```javascript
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

这段代码定义了一个 `setup()` 函数。如果页面已加载（`document.readyState !== 'loading'`），则立即调用该函数；否则，当 `DOMContentLoaded` 事件触发后才会调用它。

在 `setup()` 函数中，我们监听了 `<input type="file">` 上的 `change` 事件。每当用户通过 `<input>` 选择了一个新文件时，`change` 事件就会触发。`<input type="file">` 有一个 `files` 属性，它返回你选择的文件列表作为 JavaScript 的 `File` 对象。我们可以通过引用 `event.target` 对象（即 `<input type="file">`）来获取这个 `FileList`。

要将此文件绘制到 `<canvas>` 上，你需要将其转换为一个 `HTMLImageElement`（即 `<img>` 元素的 JavaScript 表示）。在编写 HTML 时，你设置 `<img>` 元素的 `src` 属性来指定图像的 URL。但我们刚加载的文件来自本地文件系统。我们如何为其获取一个 URL？`window.URL.createObjectURL()` 方法正是为此设计的。它接收一个 `File` 对象作为输入，并返回一个指向该对象的临时 URL。该 URL 的生命周期与其所创建的 `document` 相关联。因此，下面的代码将加载的图像文件转换为 `HTMLImageElement`：

```javascript
const file = event.target.files[0]
const imageUrl = window.URL.createObjectURL(file)
const image = new Image()
image.src = imageUrl
```

# 图像处理与Wasm

## 将图像加载到画布

在你设置了 `src` 属性并且文件加载完成后，一个 `load` 事件将会触发。在清单 6-10 中，我们监听了 `load` 事件并将图像绘制到画布上。因为我们没有在 HTML 中指定 `<canvas>` 元素的宽度和高度，它默认是 300×150 像素。但图像可能有不同的大小，所以你可以将 `canvas` 的 `width` 和 `height` 设置为 `HTMLImageElement` 的 `naturalWidth` 和 `naturalHeight`。这两个值代表了图像的固有尺寸。

最后，你可以将图像绘制到 `<canvas>` 上。但你无法直接绘制到 `HTMLCanvasElement`（即 `document.getElementById('preview')` 的返回值）上。你首先需要通过调用 `canvas.getContext('2d')` 来获取 2D 绘制上下文。只有在此之后，你才能在该上下文上调用 `.drawImage()` 函数。`drawImage()` 函数可以接受三个参数：

- `image`：你从文件创建的 `HTMLImageElement`。
- `dx`：图像位置左上角的 x 轴坐标。
- `dy`：图像位置左上角的 y 轴坐标。

`dx` 和 `dy` 都被设置为 `0`，这样图像的左上角与画布的左上角重合。

要测试这段代码，请在 `wasm-image-processing` 文件夹中运行 `wasm-pack build`。这将生成供客户端使用的 Wasm 模块。然后在 `wasm-image-processing/client` 目录下依次运行 `npm install` 和 `npm run start`。预配置的 `webpack-dev-server` 将会启动。你可以在浏览器中访问 `http://localhost:8080` 来查看实际效果（图 6-2）。

## 将图像传递给Wasm

现在图像可以加载到 `<canvas>` 上了，但画布能表示什么格式的数据呢？如前所述，图像可以表示为一组像素；每个像素的颜色可以用整数来表示。因此，整数数组是一个很好的选择，因为 JavaScript 和 Rust 都能轻松处理它。

如上所述，表示图像的一种常见方式是将每个像素存储为四个数字：

- **R**：红色通道的强度
- **G**：绿色通道的强度
- **B**：蓝色通道的强度
- **A**：Alpha 通道，表示像素的透明度。Alpha 为 0% 表示完全透明，Alpha 为 100% 表示完全不透明。

如果每个值用 `u8` 表示，其范围可以在 0 到 255 之间。在 Rust 端，这可以用 `Vec<u8>` 表示。在 JavaScript 端，它可以用 `Uint8ClampedArray` 表示。

在 Rust 端，你现在可以完成函数定义，像清单 6-11 那样更新 `lib.rs` 文件。

```rust
extern crate web_sys;
mod utils;
use image::{RgbaImage};
use image::imageops;
use wasm_bindgen::prelude::*;
// ... wee_alloc setup
#[wasm_bindgen]
pub fn shrink_by_half(
    original_image: Vec<u8>,
    width: u32,
    height: u32
) -> Vec<u8> {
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

> 清单 6-11 `shrink_by_half` 函数的完整定义

![../images/485175_1_En_6_Chapter/485175_1_En_6_Fig2_HTML.jpg](img/485175_1_En_6_Fig2_HTML.jpg)
**图 6-2** 将本地图像加载到 `<canvas>` 上

`original_image` 参数是一个一维的 `Vec<u8>`。要从一维数组重建二维图像，你还需要传入宽度和高度。你可以使用 `image::ImageBuffer::from_vec()` 函数将 `Vec<u8>` 转回 `RgbaImage`。因为 `RgbaImage` 类型实现了 `GenericImageView` 特型，你可以将这个 `RgbaImage` 传递给 `imageops::resize` 来调整图像大小。一旦你收到调整大小后的图像，就可以通过 `.into_vec()` 将其转回 `Vec<u8>` 并返回给 JavaScript。

在前端页面上，你可以为“缩小”按钮添加一个事件监听器，来触发对 `shrink_by_half()` Wasm 函数的调用。将 `index.js` 文件设置为清单 6-12 所示。

```javascript
import * as wasmImage from "wasm-image-processing"
function setup(event) {
// ...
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
if (document.readState !== 'loading') {
    setup()
} else {
    window.addEventListener('DOMContentLoaded', setup);
}
```

> 清单 6-12 缩小按钮点击事件处理器

注意，我们导入了 `wasm-image-processing`，这是顶层文件夹中的 crate。当按钮被点击时，你需要首先从 canvas 获取 2D 上下文。该上下文暴露了一个名为 `getImageData` 的函数，它可以检索 canvas 的一部分作为 `ImageData` 对象。前两个参数指定要检索区域右上角的 X 和 Y 坐标。接下来的两个参数指定该区域的宽度和高度。这里我们获取整个 canvas。`ImageData` 有一个只读的 `data` 属性，其中包含 RGBA 值的 `Uint8ClampedArray` 表示。

你可以将这个 `Uint8ClampedArray` 传递给文件开头导入的 `wasmImage.shrink_by_half()` Wasm 函数。返回值将是缩小后图像的 `Vec<u8>` 表示。你可以将其转换回 `Uint8ClampedArray` 并包装成 `ImageData`。

要在 `<canvas>` 上显示这个缩小后的图像，可以按照代码所示的以下步骤操作：

1. 使用 `clearRect()` 清除 canvas。
2. 将 canvas 尺寸设置为新的缩小后尺寸。
3. 使用 `putImageData()` 将新的 `ImageData` 绘制到 `<canvas>` 上。

要测试此应用程序，请执行以下步骤：

1. 在 `wasm-image-processing` 文件夹中，运行 `wasm-pack build`。这会将 Rust 代码编译成位于 `pkg` 文件夹中的 Wasm。
2. 进入 `client` 文件夹，运行 `npm install && npm run start`。
3. 打开浏览器并访问 `http://localhost:8080`（图 6-2）。
4. 点击“选择文件”按钮。会弹出一个文件选择窗口。从你的电脑中选择一个图像文件（PNG）（图 6-3）。

### 注意事项

本节展示的方法并非最高效的方式。根据经验，应尽量避免在 JavaScript 内存和 WebAssembly 线性内存之间进行不必要的复制。引用官方 *Rust and WebAssembly* 书籍^(¹⁰⁸)：

> ...一个好的 JavaScript WebAssembly 接口设计通常是，大型、长期存在的数据结构被实现为 Rust 类型，驻留在 WebAssembly 线性内存中，并以不透明句柄的形式暴露给 JavaScript。JavaScript 调用导出的 WebAssembly 函数，这些函数接收这些不透明句柄，转换其数据，执行重型计算，查询数据，最终返回一个小的、可复制的结果。

因此，你可能想尝试像这个优秀的开源项目那样直接在 Rust/Wasm 中加载图像：[`https://www.imagproc.com/main`](http://www.imagproc.com/main)。

另一个潜在的改进是，我们可以将计算卸载到 Web Worker 上。目前，我们的 JavaScript 代码在主事件循环中调用图像处理函数。当图像处理函数运行时，可能会阻塞进一步的用户交互。Web Worker 是一种允许你在后台线程中运行脚本的 Web 技术，这样就不会阻塞用户界面。你也可以在[`www.imageproc.com`](http://www.imageproc.com)代码中找到 Web Worker 的示例。

![../images/485175_1_En_6_Chapter/485175_1_En_6_Fig4_HTML.jpg](img/485175_1_En_6_Fig4_HTML.jpg)

图 6-4：点击“缩小”按钮后

![../images/485175_1_En_6_Chapter/485175_1_En_6_Fig3_HTML.jpg](img/485175_1_En_6_Fig3_HTML.jpg)

图 6-3：文件已选择

## 用 Rust 编写整个前端

到目前为止，你一直在用 JavaScript 构建网页，并在需要时调用 Wasm 函数。但是，是否可以用 Rust 编写所有内容？答案是肯定的，但这依赖于一种称为 `虚拟 DOM` 的编程模式。

`虚拟 DOM` 是一个由流行的 JavaScript 框架 React^(¹⁰⁹) 推广的概念。当你用纯 JavaScript 构建一个网页并且需要更改屏幕上某些内容时，你需要*命令式地*调用许多 DOM API。这意味着你需要说：“获取这个`<p>`元素并将其文本更改为`foobar`，然后获取那个按钮并将其变为红色。”但是当页面变得越来越复杂时，这种方法可能会导致混乱和人为错误。相反，React 使用一种*声明式*方法。你只需说：“我希望这个`<p>`包含`foobar`，并且我希望按钮是红色的”，然后 React 需要弄清楚如何将页面从当前状态转换到你的期望状态。

每当期望状态发生变化时，React 都会将页面“渲染”到 `虚拟 DOM`，`虚拟 DOM` 是真实 DOM 的内存表示。`虚拟 DOM` 可以找出页面中哪些部分相对于之前的状态发生了变化，并且它可以调用 DOM API 仅更新（或用 React 术语来说，*协调*）真实 DOM 的所需部分。这使得开发人员能够专注于整体 UI 声明，而无需担心 DOM 的哪个部分需要更新。

如果我们用 Rust 构建一个 `虚拟 DOM` 并将其编译为 Wasm，那么我们可以用 Rust 编写页面的其余部分，与 `虚拟 DOM` 进行交互。然后 `虚拟 DOM` 使用像`web-sys`这样的 crate 与真实 DOM API 交互以协调差异。已经有许多尝试。我们将介绍一个最流行的框架，名为 Yew^(¹¹⁰)。Yew 深受 React 和 Elm^(¹¹¹)设计的影响。

### 设置 Yew

首先，让我们用 Yew 设置一个最小项目，并查看一个 hello world 项目。Yew 提供了一个像`wasm-pack`一样的项目模板，因此我们可以轻松设置项目。要开始，请运行以下命令使用`yew-wasm-pack-template`创建一个项目：

```
cargo generate --git https://github.com/yewstack/yew-wasm-pack-template
```

当命令行工具要求你提供项目名称时，你可以将其命名为`yew-image-processing`。

> **注意**
> 你可能会看到一条错误消息，提示“替换占位符时出错”。这是`yew-wasm-pack-template`的一个已知问题，不会影响功能。它可能会在未来的版本中修复。项目文件夹仍会被创建，你可以安全地继续。

Yew 对工具链非常灵活。你可以在 Yew 内部选择要使用的 Wasm 构建工具。选项如下：

*   `wasm-pack`
*   `wasm-bindgen`
*   `cargo-web`

你还可以选择要使用的 Rust 和 Web API 绑定 crate：

*   `web-sys`
*   `stdweb`

在本章中，我们将坚持使用 Rust/Wasm 工作组维护的工具和 crate，即`wasm-pack`和`web-sys`。

该项目包含`wasm-pack`和`webpack`的配置，你已经从`wasm-pack`模板中熟悉了这些。`README`文档建议使用 Yarn 包管理器^(¹¹²)，它是`npm`的替代品。这些包管理器接受相同的`package.json`格式，因此你仍然可以使用`npm`。

该模板还包含一个 TodoMVC^(¹¹³)示例。你可以直接运行以下命令来启动它：

```
npm install && npm run start:dev
```

一个 Webpack 开发服务器将在端口`8000`上启动。你可以打开浏览器并访问`http://localhost:8000`来试用该示例。

#### Hello World 示例

TodoMVC 作为 Hello World 示例过于复杂。让我们按照以下步骤简化示例：

1. 将 `src/app.rs` 的内容替换为清单 6-13。
2. 在 `webpack.config.js` 中将 `todomvc.js` 重命名为 `yew-image-processing.js`。
3. 在 `webpack.config.js` 中将 `todomvc.wasm` 重命名为 `yew-image-processing.wasm`（清单 6-14）。
4. 在 `static/index.html` 中包含 `yew-image-processing.js` 而非 `todomvc.js`。
5. 移除 `static/index.html` 中的 TodoMVC CSS 样式表（清单 6-15）。

```
Yew 图像处理

.
清单 6-15
新的 index.html
```

```
const path = require('path');
const WasmPackPlugin = require('@wasm-tool/wasm-pack-plugin');
const CopyWebpackPlugin = require('copy-webpack-plugin');
const distPath = path.resolve(__dirname, "dist");
module.exports = (env, argv) => {
return {
devServer: {
contentBase: distPath,
compress: argv.mode === 'production',
port: 8000
},
entry: './bootstrap.js',
output: {
path: distPath,
filename: "yew-image-processing.js",
webassemblyModuleFilename: "yew-image-processing.wasm"
},
module: {
rules: [
{
test: /\.s[ac]ss$/i,
use: [
'style-loader',
'css-loader',
'sass-loader',
],
},
],
},
plugins: [
new CopyWebpackPlugin([
{ from: './static', to: distPath }
]),
new WasmPackPlugin({
crateDirectory: ".",
extraArgs: "--no-typescript",
})
],
watch: argv.mode !== 'production'
};
};
清单 6-14
新的 webpack.config.js
```

# 使用 Yew 构建前端

清单 6-13 新的 `src/app.rs`
```rust
use yew::prelude::*;
pub struct App {
    link: ComponentLink,
    value: i64,
}
pub enum Msg {
    AddOne,
}
impl Component for App {
    type Message = Msg;
    type Properties = ();
    fn create(
        _: Self::Properties,
        link: ComponentLink,
    ) -> Self {
        Self { link, value: 0 }
    }
    fn change(&mut self, _props: Self::Properties) -> ShouldRender {
        false
    }
    fn update(&mut self, msg: Self::Message) -> ShouldRender {
        match msg {
            Msg::AddOne => self.value += 1,
        }
        true
    }
    fn view(&self) -> Html {
        html! {
            <div>
                <button onclick={self.link.callback(|_| Msg::AddOne)}>{ "+1" }</button>
                <p>{ self.value }</p>
            </div>
        }
    }
}
```

现在你可以运行 `npm install`，接着运行 `npm run start:dev`，然后刷新浏览器进行测试。你无需显式运行 `wasm-pack build`，因为当你运行 `npm run start:dev` 时，该命令会触发 Webpack。在 Webpack 配置（清单 6-14）中，配置了 `WasmPackPlugin`，因此它将自动为你运行 `wasm-pack build`。

在生产构建中，Webpack 会利用 `wasm-pack` 将 `src/app.rs` 文件和其他样板 Rust 文件编译为 Wasm 模块。然后，它会将其他样板 JavaScript 文件打包到 `yew-image-processing.js` 中。随后 `index.html` 文件加载 `yew-image-processing.js`，该文件再导入 `yew-image-processing.wasm` 并运行 Yew 应用程序。

要理解这个示例的工作原理，首先需要理解影响了 Yew 的 Elm 架构^(114)。Elm 架构包含三个核心概念：

*   `Model`：应用程序的状态。
*   `View`：将状态转换为 UI（HTML）的方式。
*   `Update`：根据用户与 UI 交互触发的消息（`Msg`）来更新状态的方式。

它们之间的交互如图 6-5 所示。Yew 大致遵循此架构。

![图 6-5 Elm 架构](img/485175_1_En_6_Fig5_HTML.png)

这个 Hello World 示例以一个计数器作为其 `Model`。每当用户在浏览器中点击 +1 按钮时，计数器就会递增。计数器也会显示在页面上，因此当 `Model` 发生变化时，数字也会更新（图 6-6）。

![图 6-6 Hello World Yew 应用程序](img/485175_1_En_6_Fig6_HTML.jpg)

这个示例的核心位于 `src/app.rs` 中（清单 6-13），其中定义了一个名为 `App` 的组件。但在深入细节之前，我们先了解它如何加载到页面中。在 `webpack.config.js`（清单 6-14）中，我们看到 `entry` 字段是 `./bootstrap.js`。这意味着该网页的入口点是 `bootstrap.js` 文件（清单 6-16）。`bootstrap.js` 文件仅加载编译后的 Wasm 模块（位于 `./pkg` 中）并调用 `module.run_app()` 函数。

清单 6-16 `bootstrap.js` 文件
```javascript
import("./pkg").then(module => {
    module.run_app();
});
```

`run_app()` 函数定义在 `src/lib.rs`（清单 6-17）中。该函数中最重要的行是：

```rust
yew::start_app::<App>();
```

这行代码通过将 `app::App` 组件挂载到 HTML 页面的 `<body>` 中来启动 Yew 应用程序。

清单 6-17 `lib.rs` 文件定义了 `run_app()` 函数
```rust
#![recursion_limit = "512"]
mod app;

use wasm_bindgen::prelude::*;

// 当启用 wee_alloc 特性时，使用 wee_alloc 作为全局分配器。
#[cfg(feature = "wee_alloc")]
#[global_allocator]
static ALLOC: wee_alloc::WeeAlloc = wee_alloc::WeeAlloc::INIT;

// 这是 Web 应用程序的入口点
#[wasm_bindgen]
pub fn run_app() -> Result<(), JsValue> {
    wasm_logger::init(wasm_logger::Config::default());
    yew::start_app::<App>();
    Ok(())
}
```

最后，我们回到 `src/app.rs`（清单 6-13）。该文件首先声明了一个名为 `App` 的 `struct`，这是渲染到屏幕的唯一组件。此 `struct` 包含一个名为 `value` 的 `Model`。这个 `Model` 是显示按钮点击次数的计数器。

我们还为 `App` 实现了 `Component` trait。第一个函数 `create()` 负责组件的初始化。如你所见，`value` 被初始化为 `0`。`view()` 函数是将模型转换为 HTML 的关键。`html!` 宏允许你在 Rust 中编写 HTML 语法，类似于 React 中的 JSX^(115)。这个 `view()` 函数定义了将渲染一个包含 `<button>` 和 `<p>` 的 `<div>` 的 HTML。请注意，`<p>` 内的文本并非硬编码，而是引用了变量 `self.value`，并用花括号包裹。这告诉 Yew 在调用 `view()` 时用 `self.value` 的值替换该文本。因此，每当 `value` 发生变化时，`view()` 都会被调用，虚拟 DOM 会协调对 DOM 的更改并将其显示在屏幕上。

如何更新状态？在 Yew 中，你可以通过向组件发送消息来更新状态。在同一文件中，我们定义了一个消息 `enum Msg`，它只有一个变体 `AddOne`。`App` 组件上的 `update()` 函数会处理传入的消息并相应地更新状态。在此示例中，`Msg::AddOne` 消息会使 `self.value` 模型递增。

要在点击按钮时发送消息，你需要利用 `ComponentLink` 机制。`ComponentLink` 是一种注册回调的方式，该回调会向组件的 `update` 方法发送消息。如你所见，我们向 `App` 结构体添加了一个 `link: ComponentLink<Self>` 字段。在 `button` 的 `onclick` 事件处理器中，我们调用 `self.link.callback(|_| Msg::AddOne)`。

### 使用 Yew 重写图像处理前端

你也可以用 Yew 重写 `wasm-image-processing` 项目中的 `client` 部分。整个过程相当直接：

1.  创建一个 Yew 组件。
2.  将 HTML 页面移到组件的 `view()` 函数中。
3.  当按钮被点击时，发送 `Msg` 而不是直接调用 JavaScript。
4.  使用 `web-sys` 将 JavaScript 的按钮 `onclick` 处理器转换为 Rust 代码。

首先，让我们清理一下 `src/app.rs`，使其成为一个基本的 Yew 组件骨架，然后添加 `view()` 函数来渲染 HTML，如清单 6-18 所示。

```rust
use image::imageops;
use image::RgbaImage;
use std::rc::Rc;
use wasm_bindgen::prelude::*;
use wasm_bindgen::{Clamped, JsCast};
use yew::services::reader::File;
use yew::{
    html, ChangeData, Component, ComponentLink, Html,
    ShouldRender,
};

pub struct App {
    link: ComponentLink<Self>,
}

pub enum Msg {
    // ...
}

impl Component for App {
    type Message = Msg;
    type Properties = ();

    fn create(
        _: Self::Properties,
        link: ComponentLink<Self>,
    ) -> Self {
        Self { link }
    }

    fn change(&mut self, _props: Self::Properties) -> ShouldRender {
        false
    }

    fn update(&mut self, msg: Self::Message) -> ShouldRender {
        // ...
    }

    fn view(&self) -> Html {
        html! {
            <div>
                <button onclick=self.link.callback(|_| Msg::Shrink)>
                    { "Shrink" }
                </button>
            </div>
        }
    }
}
```

`清单 6-18：一个仅渲染 HTML 的 Yew 组件骨架`

## 组件视图与状态更新

在 `App` 组件的 `view()` 函数中，我们使用 `html!` 宏来渲染 HTML。`html!` 宏类似于 React 中的 JSX，它允许你用另一种语言编写 HTML 语法。然而，`html!` 在语法上比大多数主流浏览器的 HTML 实现更严格，所以你需要记得像 XML 标签那样正确关闭 HTML 标签（例如，使用 `<br />` 而不是 `<br>`）。

一旦 HTML 就位，你就可以开始将 JavaScript 代码迁移到 Rust。让我们先从将图像文件加载到画布上开始。如同 hello world 示例一样，你可以将一个 `ComponentLink::callback()` 附加到 `<input type="file">` 的 `onchange` 处理器上。该回调应发送一条消息给 `update()` 函数，该函数随后应加载图像并将其显示在画布上。这个流程的概要应该如清单 6-19 所示。注意，在 `onchange` 处理器中，事件包含一个 `FileList` 对象，因此我们使用 `js-sys` 将其转换为 `Vec<File>` 以便于处理。

```rust
use image::imageops;
use image::RgbaImage;
use std::rc::Rc;
use wasm_bindgen::prelude::*;
use wasm_bindgen::{Clamped, JsCast};
use yew::services::reader::File;
use yew::{
    html, ChangeData, Component, ComponentLink, Html,
    ShouldRender,
};

pub struct App {
    link: ComponentLink<Self>,
}

pub enum Msg {
    LoadFile(Vec<File>),
    // ...
}

impl Component for App {
    type Message = Msg;
    type Properties = ();

    fn create(
        _: Self::Properties,
        link: ComponentLink<Self>,
    ) -> Self {
        Self { link }
    }

    fn update(&mut self, msg: Self::Message) -> ShouldRender {
        match msg {
            Msg::LoadFile(files) => {
                // ... 将文件加载到画布上
            }
            _ => {}
        }
        true
    }

    fn view(&self) -> Html {
        html! {
            <div>
                <input type="file" onchange=self.link.callback(|change_data| {
                    match change_data {
                        ChangeData::Files(files) => Msg::LoadFile(files),
                        _ => unreachable!(),
                    }
                }) />
                <canvas id="preview"></canvas>
                <button onclick=self.link.callback(|_| Msg::Shrink)>
                    { "Shrink" }
                </button>
            </div>
        }
    }
}
```

`清单 6-19：用 Yew 将图像加载到画布的骨架`

在 `update()` 函数中，如果我们收到 `Msg::LoadFile` 消息，我们需要做 `lst:show-image` 所做的事情，但是用 Rust 来做。你可以在 `web-sys` 的帮助下将所有 JavaScript 转换为 Rust，`web-sys` 是一个定义了 Web API 和 Rust 之间绑定的 crate。Rust 代码如清单 6-20 所示。

```rust
impl Component for App {
    // ...

    fn update(&mut self, msg: Self::Message) -> ShouldRender {
        match msg {
            Msg::LoadFile(files) => {
                let file = &files[0];
                let file_url =
                    web_sys::Url::create_object_url_with_blob(
                        &file
                    )
                    .unwrap();
                let document = web_sys::window()
                    .unwrap()
                    .document()
                    .unwrap();
                let image = Rc::new(
                    document
                        .create_element("img")
                        .unwrap()
                        .dyn_into::<web_sys::HtmlImageElement>()
                        .unwrap(),
                );
                image.set_src(&file_url);

                let image_clone = image.clone();
                let callback = Closure::wrap(Box::new(
                    move || {
                        let canvas = document
                            .get_element_by_id("preview")
                            .unwrap();
                        let canvas: web_sys::HtmlCanvasElement =
                            canvas
                                .dyn_into::<web_sys::HtmlCanvasElement>()
                                .map_err(|_| ())
                                .unwrap();
                        let context = canvas
                            .get_context("2d")
                            .unwrap()
                            .unwrap()
                            .dyn_into::<web_sys::CanvasRenderingContext2d>()
                            .unwrap();
                        canvas.set_width(
                            image_clone.natural_width(),
                        );
                        canvas.set_height(
                            image_clone.natural_height(),
                        );
                        context
                            .draw_image_with_html_image_element(
                                &image_clone,
                                0.0,
                                0.0,
                            )
                            .unwrap();
                    },
                ) as Box<dyn FnOnce()>);

                image.set_onload(Some(
                    callback.as_ref().unchecked_ref(),
                ));
                callback.forget();
            }
            // ...
        }
        true
    }

    // ...
}
```

清单 6-20：将文件加载到画布上

需要指出的一项重要事项是，`Image` 的 `onload` 处理器接受一个 JavaScript 函数作为回调。要在 Rust 中定义它，你需要使用 `Closure`。因为 `image` 需要被移入闭包中，但在定义闭包之后我们仍然需要引用它（当我们调用 `image.set_onload()` 时），所以 `image` 需要被包装在 `Rc` 中以获得共享所有权。此外，因为回调可能是在 `update()` 完成后才被调用，我们需要告诉 Rust 在回调超出作用域时不要丢弃它（即当 `update()` 函数结束时）。因此，我们在函数末尾调用 `callback.forget()`。

因为 `web-sys` 包含大量的 Web API，`web-sys` 将每个 Web API 放在特性标志后面。你应该只启用实际使用的特性，这样就不会浪费时间编译不需要的 Web API。对于这个例子，你需要将以下特性添加到你的 `Cargo.toml` 文件中（清单 6-21）。

```toml
[package]
# ...

[lib]
crate-type = ["cdylib", "rlib"]

[dependencies]
log = "0.4"
strum = "0.17"
strum_macros = "0.17"
serde = "1"
serde_derive = "1"
wasm-bindgen = "0.2.58"
wasm-logger = "0.2"
wee_alloc = { version = "0.4.4", optional = true }
yew = { version = "0.17", features = ["web_sys"] }
image = "0.23.10"
js-sys = "0.3.45"

[dev-dependencies]
wasm-bindgen-test = "0.3"

[dependencies.web-sys]
version = "0.3.4"
features = [
    'KeyboardEvent',
    'HtmlImageElement',
    'Element',
    'Document',
    'Element',
    'EventTarget',
    'HtmlCanvasElement',
    'HtmlElement',
    'MouseEvent',
    'Node',
    'Window',
    'CanvasRenderingContext2d',
    'ImageData',
]
```

清单 6-21：Cargo.toml 中的 web-sys 特性

最后，你也可以将 `Shrink` 按钮的代码从 JavaScript 转换为 Rust（清单 6-22）。

# Rust 中的 Shrink 按钮回调

```rust
// ...

pub enum Msg {
    LoadFile(Vec<File>),
    Shrink,
}

impl Component for App {
    // ...

    fn update(&mut self, msg: Self::Message) -> ShouldRender {
        match msg {
            Msg::LoadFile(files) => {
                // ...
            }
            Msg::Shrink => {
                let document = web_sys::window()
                    .unwrap()
                    .document()
                    .unwrap();
                let canvas = document
                    .get_element_by_id("preview")
                    .unwrap();
                let canvas: web_sys::HtmlCanvasElement = canvas
                    .dyn_into::<web_sys::HtmlCanvasElement>()
                    .map_err(|_| ())
                    .unwrap();
                let context = canvas
                    .get_context("2d")
                    .unwrap()
                    .unwrap()
                    .dyn_into::<web_sys::CanvasRenderingContext2d>()
                    .unwrap();

                let width: u32 = canvas.width();
                let height: u32 = canvas.height();

                let image_buffer = context
                    .get_image_data(
                        0.0,
                        0.0,
                        width.into(),
                        height.into(),
                    )
                    .unwrap()
                    .data();

                let image: RgbaImage =
                    image::ImageBuffer::from_vec(
                        width,
                        height,
                        image_buffer.to_vec(),
                    )
                    .unwrap();

                let output_image = imageops::resize(
                    &image,
                    width / 2,
                    height / 2,
                    imageops::FilterType::Nearest,
                );

                let output_image_data = web_sys::ImageData::new_with_u8_clamped_array(
                    Clamped(&mut output_image.into_vec()),
                    width / 2
                ).unwrap();

                context.clear_rect(
                    0.0,
                    0.0,
                    width.into(),
                    height.into(),
                );
                canvas.set_width(width / 2);
                canvas.set_height(height / 2);

                context
                    .put_image_data(
                        &output_image_data,
                        0.0,
                        0.0
                    )
                    .unwrap();
            }
        }
        true
    }

    fn view(&self) -> Html {
        html! {
            <div>
                <input type="file" onchange=self.link.callback(|change_data| {
                    match change_data {
                        ChangeData::Files(files) => Msg::LoadFile(files),
                        _ => unreachable!(),
                    }
                }) />
                <canvas id="preview"></canvas>
                <button onclick=self.link.callback(|_| Msg::Shrink)>
                    { "Shrink" }
                </button>
            </div>
        }
    }
}
```

*清单 6-22：Rust 中的 `Shrink` 按钮回调*

请注意，你不再需要将 Rust 函数导出到 JavaScript。现在一切都在 Rust 中完成，因此一旦你从 `<canvas>` 读取了图像数据并完成了适当的转换，你就可以直接调用 `image::imageops::resize()`。

## 其他替代方案

WebAssembly 是一个适用于多种应用的多功能平台，因此存在许多针对不同主题的工具和框架。

本章介绍的工具主要由 Rust 与 WebAssembly 工作组维护。^(¹¹⁶) 其中包括 `web-sys` 和 `js-sys` 这两个 crate。但 `web-sys` 提供了非常底层的 API，可能对用户不够友好。其 API 也是对 JavaScript API 的直接映射，因此语法不符合惯用的 Rust 风格。Web API 还有一个名为 `stdweb`^(¹¹⁷) 的替代实现方案。它提供了 Rust 与 Web API 之间的更高级别绑定。它还使用了一个名为 `cargo-web`^(¹¹⁸) 的不同构建系统，该系统不像 `wasm-bindgen` 那样依赖 `npm` 和 `web-pack`。`Stdweb` 从 0.4.16 版本开始与 `wasm-bindgen` 兼容。你可以在基于 `wasm-bindgen` 的项目中使用 `stdweb`，并且它可以使用 `wasm-bindgen` 工具链进行构建。

Rust 与 WebAssembly 工作组也曾致力于构建一个名为 `gloo`^(¹¹⁹) 的高级工具包。然而，该工具包的开发近期似乎不太活跃。

还有许多类似于 Yew 的前端框架。它们大多受到其他语言中流行的前端框架和模式（如 Elm、React 和 Redux）的启发。仅举几例（按字母顺序排列）：

- `Darco`^(¹²⁰)：灵感源于 Elm 和 Redux。

# WebAssembly 的非浏览器应用与工具生态

- `Percy`^(¹²¹)：支持同构 Web 应用，即同一份代码既可在服务端也可在客户端运行。

- `Rust-dominator`^(¹²²)

- `Seed`^(¹²³)：灵感源于 Elm、React 和 Redux。

- `Smithy`^(¹²⁴)

- `Squark`^(¹²⁵)

- `Willow`^(¹²⁶)：灵感源于 Elm

但 WebAssembly 的应用范围并不仅限于浏览器。理论上，Wasm 运行时几乎可以嵌入（或独立运行）到任何地方。一些有趣的例子包括：
- 作为后端 Web 服务器
- 为 `Istio`^(¹²⁷) 插件提供支持
- 在物联网设备上运行
- 驱动机器人

字节码联盟^(¹²⁸) 是一个跨行业联盟，正在推动 WebAssembly 在浏览器之外的基础设施发展。其项目包括：
- `Wasmtime`^(¹²⁹)：一个 Wasm 运行时
- `Cranelift`^(¹³⁰)：一个为 `Wasmtime` 提供支持的代码生成器
- `Lucet`^(¹³¹)：一个 Wasm 编译器和运行时，允许你在沙箱中执行不受信任的 Wasm 代码
- `WAMR`^(¹³²)：WebAssembly 微运行时

这些项目中有许多是使用 Rust 构建的，或者可以与 Rust 协同工作。如果你对 WebAssembly 的发展感兴趣，应该密切关注它们的进展。

脚注 1   2   3   4   5   6   7   8   9   10   11   12   13   14   15   16   17   18   19   20   21   22   23   24   25   26   27   28   29   30   31   32   33   34   35   36   37   38   39   40   41   42   43   44

# 索引

## A

- `actix_web::Error` 帮助器
- `actix-web` 项目
- `actix_web::web::block()` 函数
- `add_cat_form()` 处理器
- `alert()` 函数
- 亚马逊云服务 (AWS) 账户
- `api_config()` 函数
- API 测试
- `App::app_data()` 和 `App::data()`
- `.app_data()` 函数
- `as_pairs()` 函数
- AWS Lambda

## B

- 内置实现
- 字节码联盟

## C

- `cargo-web`
- `cat()` 处理器
- `Catdex`
- `cat_endpoint` 处理器
- `cats` API
- 证书颁发机构 (CA)
- 客户端渲染的 `index.html`
- CloudFormation
- Comet
- `ConnectionManager` 的 `new()` 函数
- `crate-type`
- 跨域资源共享 (CORS)

## D

- 数据库管理员 (DBA)
- 使用 `actix-web` 开发网站
- 添加猫咪，表单
- `async`/`await` 语法
- 猫咪详情页面
- hello world
- ORM
- 渲染动态模板
- 静态文件
- 使用数据库
- web 域名
- Docker
- `\dt` 命令
- DynamoDB

## E

- 回声服务器
- `Cargo.toml` 文件
- `client/index.html` 文件
- `client/index.js` 文件
- 代码意图
- 开发者控制台
- 事件
- Firefox
- `Fn(Message)`
- `Handler` 函数
- Google Chrome
- 关键操作
- `message` 事件
- `open` 事件
- `send()` 函数
- `src/main.rs` 文件
- WebSocket 构造函数
- WebSocket 对象
- `ws-rs`
- 错误处理
- `actix_web::error` 帮助器
- 自定义错误流
- `ResponseBuilder`
- `ResponseError`
- `error_response()` 函数

## F

- `.filter()` 函数
- Firecracker VM
- 外部函数接口 (FFI)

## G

- `gloo`

## H

- `hello()` 处理器
- HTTP 库
- HTTP 协议

## I, J

- 身份与访问管理 (IAM)
- `index()` 处理器
- 基础设施即服务 (IaaS)
- 基础设施即代码 (IaC)
- 输入验证

## K

- `key-no-password.pem` 文件

## L

- Lambda Hello World
- AWS 管理控制台
- AWS 管理
- bootstrap
- `Cargo.toml`
- 控制台
- `Context` 结构体
- 函数
- `main.rs`
- `my_handler()` 函数
- `struct CustomEvent`
- 测试按钮
- 测试事件
- 测试
- 测试输出
- 事件类型
- 上传，zip 文件
- REST API
- API 网关
- 架构
- 前端文件
- HTTP 请求
- 日志记录
- 长轮询
- 方法

## M

- 修改后的 `main()` 函数

## N

- `NamedFile::open()` 函数
- Node 版本管理器 (nvm)

## O

- 对象关系映射 (ORM) 库
- `openssl` 工具

## P, Q

- 平台即服务 (PaaS)
- 轮询
- PostgreSQL 数据库
- Protobuf

## R

- 关系型数据库服务 (RDS)
- Rust
- 选择库
- 成熟度
- 流行度
- 纯 Rust
- 源代码

## S

- 无服务器
- 添加前端
- `Access-Control-Allow-Origin` 头部
- AWS 控制台
- `client/dist/add.html` 文件
- `client/dist/css/index.css` 文件
- `client/dist/index.html` 文件
- CORS 配置
- CORS 头部
- 创建文件
- `--no-cors-change`
- S3 存储桶
- 同源策略
- `serverless-finch`
- `serverless-finch` 插件
- 上传静态文件
- `/cats` API
- `cats/Cargo.toml`
- `cats/src/main.rs`
- `client.scan()`
- DynamoDB
- `iamRoleStatement`
- `items` 字段
- `map`/`collect`
- `npx serverless deploy`
- 分区键
- 资源
- 响应
- `Rusoto`
- `serverless.yml` 文件
- `shing_catdex`
- 测试功能
- 框架
- 访问 AWS 账户
- hello lambda
- IaC
- `npx` 命令
- `nvm`
- `serverless-catdex`
- `serverless` 安装命令
- `serverless.yml` 文件模板
- 第三方服务
- 上传 API
- `cat_post()` 函数
- 创建 lambda
- `dynamodb` 事件
- `post /cat` API 代码
- `RequestBody` 结构体
- 上传图片，S3 预签名 URL
- 优势
- `ChainProvider`
- 凭据
- 生成 IAM 角色
- `image_path`
- `npx serverless deploy`
- POST /cat
- `PutObjectRequest`
- S3 存储桶
- 时序图
- 上传文件
- 服务器发送事件 (SSE)
- 服务器端渲染
- `setup()` 函数
- `shrink_by_half()` 函数
- 软件开发工具包 (SDK)
- `src` 属性
- `static/index.css` 文件
- `static/index.html` 文件
- `status_code()` 函数
- 结构化日志

## T

- 传输层安全协议 (TLS)
- 双向聊天
- 浏览器窗口
- 聊天前端
- `chat.html` 文件
- `chat.js` 文件
- 创建项目
- `DOMContentLoaded` 事件
- DOM 元素
- 事件处理器
- HTML
- 最小聊天服务器

## U

- UNIX 时间
- `update()` 函数
- 用户界面 (UI)

## V

- `validate()` 函数
- 虚拟专用服务器 (VPS)

## W, X, Y, Z

- `#[wasm_bindgen]` 属性
- `wasmImage.shrink_by_half()`
- Wasm 函数
- `Wasm-pack`
- `wasm-pack-template` 模板
- WebAssembly
- 构建 hello world
- 应用定义
- Hello World 示例
- Hello World 程序
- 创建前端
- 创建项目
- Rust 代码
- 搭建开发环境
- 图像处理前端
- 调整图像大小
- API
- alert
- `<canvas>`，加载图像
- 将图像解析为 Wasm
- Wasm API
- Rust
- 搭建
- 查看用例
- 虚拟 DOM
- WebAssembly (WASM)
- `web::block()` 函数
- `web::Data::new()` 函数
- `web::PathConfig::error_handler()`
- Web 安全
- WebSocket
- 优势
- 构建聊天服务器
- crates
- 回声
- echo 服务器
- 帧
- 全双工通信
- HTTP
- 实现
- JSON 数据
- 操作
- broadcast
- `Cargo.toml` 文件
- 选择昵称
- `json!()` 宏
- `main()` 函数
- 消息
- `prompt()`
- 发送消息
- 序列化/反序列化
- `socket.onmessage` 处理器
- `std`
- 结构体格式
- 结构
- 长轮询
- 操作码
- 轮询
- 推送通知
- `broadcaster`
- echo 客户端
- 日志输出
- 接收
- 服务器源代码
- 测试
- 用例
- WebSocket
- SSE
- 无响应客户端
- 检测断开连接
- `Handler`
- 心跳
- 标识
- 多个定时器
- `on_timeout()` 处理器
- 参数
- `ping`/`pong`
- `ping` 定时器
- `self.ping_timeout`
- `timeout()` 方法
- 无响应定时器
- `web-sys`