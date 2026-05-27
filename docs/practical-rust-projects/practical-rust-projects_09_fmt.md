# 9. 人工智能与机器学习

人工智能和机器学习一直激发着科幻作家和媒体的想象力。人工智能领域始于 20 世纪 50 年代，经历了多次起伏。最近，由于深度学习方面的技术突破以及市场上面向消费者的应用（如 ChatGPT 和其他高级在线聊天机器人）的出现，它再次获得了媒体的广泛关注。

术语`machine learning`（ML，机器学习）和`artificial intelligence`（AI，人工智能）有时会被互换使用，但它们之间存在细微差别。人工智能侧重于“智能”。一个 AI 系统试图表现得好像拥有人类智能，无论其底层方法或算法是什么。而机器学习则侧重于“学习”，即模型试图从数据中学习模式，而无需人类显式地编程输入知识。例如，早期构建 AI 的一个思路是“专家系统”方法。在专家系统中，特定领域的知识被编写为一组规则，并直接编程到代码中，这样系统就可以像一个领域专家一样回答问题或执行任务。这类系统可能看起来具备一定水平的人类智能，但实际上并没有从数据中“学习”任何东西。因此，专家系统可以被称为 AI 系统，但不能被称为机器学习系统。

研究人员尝试过许多不同的策略来构建不基于机器学习的 AI 系统。但由于几项技术进步，机器学习已成为领先策略。首先，由于硬件技术的创新，现代中央处理器（CPU）和图形处理器（GPU）的计算能力自 20 世纪 50 年代以来呈指数级增长。这意味着以前难以处理的机器学习模型现在可以在合理的时间内完成训练。Web 2.0 的兴起也意味着可以以非常低的成本收集越来越多的数据，因此公司现在拥有了训练机器学习算法（如深度神经网络）所需的海量数据。所有这些因素都促成了当前机器学习应用的蓬勃发展。

## 9.1 机器学习模型的类型

机器学习主要有两个分支：监督学习和无监督学习。在监督学习设置中，你向模型提供一个完全标注的训练数据集，其中标签为每个示例输入提供了“正确答案”。例如，如果你试图区分猫的图片和狗的图片，你需要准备大量带有“猫”或“狗”标签的照片。由于模型可以对照标签（有时被称为“真实值”）检查其预测，算法可以从错误中学习并改进其预测。

但获取完全标注的数据集并非总是易事。除非有自动化的方法可以高精度地收集标签，否则你只能退而求其次，手动标注数据集。这需要耗费大量的时间和金钱。因此，当无法获得高质量、完全标注的数据集时，你可以尝试使用无监督学习模型来完成这项工作。无监督模型接受没有标签的训练数据集，并试图从数据本身学习内在模式。例如，如果你希望区分花卉种类，你可以让模型根据花的颜色、形状、叶片形状等进行分组。但由于没有真实值标签可供对照，一个模型可能会将所有同色的花归为一类，但它无法确切告诉你这具体是什么花。因此，对于某些用例，监督学习比无监督学习更合适。

还有其他类型的机器学习，例如`半监督学习`，它使用部分标注的数据集来获得高准确率，并且数据集准备成本较低。还有`强化学习`，它通过从环境中获取反馈来纠正未来的行为。例如，一个在迷宫中导航的机器人每次成功到达迷宫终点时都会获得奖励。它可以通过寻求最大奖励并避免潜在惩罚来学习导航迷宫的方法。还有`迁移学习`，它允许你将从一个模型中学到的知识迁移到另一个问题中。例如，如果你想构建一个模型从照片中识别特定种类的猫，那么使用一个已在包含猫、狗、兔子等常见家庭宠物的数据集上训练好的现有模型可能会很有帮助。然后，你再用你想要识别的猫咪照片对其进行微调。这不仅减少了训练模型所需的时间，还能用更少的训练数据达到更好的准确率。在本章中，你将主要关注监督学习和无监督学习。

## 9.2 你将构建什么？

你将构建一个监督学习模型和一个无监督学习模型。首先，从一个能够识别不同猫品种的无监督学习模型开始。你将生成来自三个猫品种（波斯猫、英国短毛猫和布偶猫）的虚拟体型测量数据（图 9-1 到 9-3）。由于这三个品种的平均身高和体长略有不同，你将在这两个特征上运行 K-means 聚类模型（详见 9.3 节）。训练好的模型可以自动将猫的体型测量数据聚类成不同的组。由于 K-means 只能看到数据点之间的相似性，它可以将猫分组，但无法确切告诉你哪个组对应哪个猫品种。

![](img/484794_2_En_9_Fig3_HTML.png)

一张布偶猫的照片。

图 9-3 布偶猫

![](img/484794_2_En_9_Fig2_HTML.png)

一张英国短毛猫的照片。

图 9-2 英国短毛猫

![](img/484794_2_En_9_Fig1_HTML.png)

一张波斯猫的照片。

图 9-1 波斯猫

第二个例子是关于监督学习的。与上一个模型类似，你拥有一些体型测量数据，但这次数据来自猫和狗。每个数据点都有一个标签，指示该体型测量数据是来自猫还是狗。使用这个数据集，你将构建一个神经网络模型来学习如何区分猫和狗。在机器学习中，这种任务被称为分类问题。模型训练完成后，即使输入数据不属于训练集，它也能预测给定的体型测量数据最可能来自猫还是狗。为简单起见，你将仅使用身高和体长作为输入。

模型训练和推理只是机器学习的一小部分。机器学习过程还涉及许多其他任务，如数据准备、清洗和可视化。你还将学习如何使用 Rust 生成人工训练数据，以 CSV（逗号分隔值）文件格式读写数据，以及进行数据可视化。演示程序将由几个松散关联的二进制可执行文件组成。它们不会直接通信，而是通过传递 CSV 文件的方式。这样可以将不同步骤之间的依赖关系降至最低。

## 9.3 介绍 `linfa` 和 `rusty_machine`

任何编程语言的机器学习生态系统都依赖于坚实的基础。构建机器学习库不仅涉及机器学习算法本身，还需要许多基础操作，比如数值计算、线性代数、统计学和数据操作。

在本章中，你将使用 `linfa` 和 `rusty_machine` 这两个 crate。`linfa` crate 包含了许多用 Rust 实现的传统机器学习算法。尽管深度学习是当前机器学习领域最热门的话题，但目前还没有成熟且纯基于 Rust 的深度学习库。Rust 中的大多数深度学习库都是其他语言库的绑定，因此 API 设计并不太符合 Rust 风格。虽然 `linfa` 提供了许多达到生产质量的机器学习算法，但它不包含任何与神经网络相关的部分，也没有广泛被接受的主要纯 Rust 编写的神经网络库。我们希望专注于用 Rust 构建程序，而不是编写神经网络库的 Rust 绑定的底层细节。此外，深度学习模型更难直观理解，因为它们涉及更高级的数学理论，这可能会分散我们对代码架构和 Rust API 的注意力。因此，在本章的前半部分，我们将使用广受认可的 `linfa` crate，然后转向较旧且目前已弃用的 `rusty_machine` crate，将其作为学习神经网络的工具。

`linfa` 包含的部分机器学习算法如下：

- 线性回归
- 逻辑回归
- 广义线性模型
- K-means 聚类
- 高斯过程回归
- 支持向量机
- 高斯混合模型
- 朴素贝叶斯分类器
- DBSCAN
- K-最近邻分类器
- 主成分分析

`linfa` crate 使用 `ndarray` crate 进行线性代数运算，后者已被视为 Rust 中旗舰级的线性代数 crate。它还包含了用于数据预处理的有用数据转换工具以及其他实用函数。

## 9.4 使用 K-means 对猫品种进行聚类

我们的第一个项目将使用 K-means 聚类来确定猫的品种。这个算法相对容易推理，且直观易懂，因此可以让我们专注于 Rust 方面。在后续章节中，我们将研究更强大但也更复杂的学习算法。

### K-means 算法简介

你不需要成为猫咪专家就能识别不同的猫品种。波斯猫和英国短毛猫在很多方面都有所不同：它们的毛发长度不同、脸型不同、平均体型也不同。对事物进行分类是人类的本能活动，有助于我们理解这个世界。但机器没有这种本能，因此它们必须依赖于提供给它们的数学分类方法。这类问题被称为聚类问题，而解决该问题的一种流行算法是*K-means*。

由于这本书面向的是广大的 Rust 爱好者，而非数学家，我们将用简单的术语来解释这个概念。你可以通过在网上搜索“K-means”轻松找到正式的数学定义。

K-means 的目标很简单：为了将一组数据点聚类成*k*个组，你需要对它们进行分割，使得每个组内的点彼此接近，而与其它组中的点相距较远。实现这一目标的具体步骤如下：

1.  **随机初始化**：随机分配*k*个点作为“质心”。质心是一个簇的中心点。
2.  **分配**：对于所有其他点，将它们分配到最近质心所在的组。
3.  **更新质心**：对于每个组，找到该组内所有点的中心点（即均值），并将此中心点作为新的质心。
4.  **重复步骤 2 到 3**，直到质心不再显著移动。

可以想象，在每次更新过程中，质心会朝着“点云”的中心移动；而在下一次分配时，由于质心位置发生了变化，一些点可能会被分配到新的质心。你持续这个过程，直到质心不再显著移动；此时，模型即被视为收敛。你可以在图 9-4 中看到一个图形化的示例。

![](img/484794_2_En_9_Fig4_HTML.jpg)

K-means 算法涉及的四个阶段的散点图如下：初始化质心、将点分配给质心、更新质心以及将点分配给质心。

**图 9-4** K-means 算法的一个示例

在实践中，质心的初始位置对最终结果影响很大。如果初始质心分配得不够理想，算法可能会收敛到一个不是最优的结果。^([[172]](#fn172)) 模型也可能需要更长时间才能收敛。你可以使用一种称为 K-means++ 的算法来比随机分配更好地初始化初始质心。其背后的直觉是，你希望将初始质心尽可能分散开来。执行此操作的具体步骤如下：
1.  从所有点中随机选择第一个质心。
2.  对于每个点 `x`，计算其与最近的现有质心的距离，记为 `D(x)`。
3.  要找到下一个质心，选择一个概率与 `D(x)²` 成正比的点。这意味着，如果一个点 `x` 离任何现有质心都更远，那么它的 `D(x)` 就更大，它被选为新质心的概率也就更高。
4.  重复步骤 2 到 3，直到选出所有质心。
通过使用 K-means++ 算法，初始质心会尽可能地相互远离。这通常会导致更好的结果。这也是 `linfa` 使用的默认初始化方法。

## 训练数据

为了准备训练数据，你需要收集大量猫的身体测量数据。由于你可能无法接触到上千只猫，我们将生成一些人工猫身体测量数据用于演示。你需要生成的体测数据如下：
-   `height`：从地面到猫肩部的高度
-   `length`：从猫头部到臀部的长度（不包括尾巴）
这三个品种的平均测量数据如下：
-   波斯猫：身高 22.5 厘米，体长 40.5 厘米
-   英国短毛猫：身高 38.0 厘米，体长 50.0 厘米
-   布偶猫：身高 25.5 厘米，体长 48.0 厘米
为了演示时有足够的数据点，你可以为每个猫品种生成 2000 个样本。这些数据点以平均值附近的**正态分布**生成，并任意选择标准差为 1.8 厘米。这个标准差会生成一个漂亮的、具有轻微重叠的数据点云，这将有助于我们说明 K-means 的工作原理。

为了生成训练数据，你需要设置 `ndarray`，以便轻松处理生成的数组。首先，打开终端并运行以下命令来创建一个 Rust 项目：
```bash
$ cargo new cat-breeds-k-means
$ cd cat-breeds-k-means
```
将以下 crate 添加到项目中：
-   `linfa`：机器学习框架
-   `rand`：用于随机数生成
-   `rand_distr`：用于常见的概率分布，如正态分布
-   `ndarray`：用于处理数组和矩阵
```bash
$ cargo add linfa rand rand_distr ndarray
```
因为此项目将包含多个二进制文件，你不能简单地创建一个 `src/main.rs` 并用 `cargo run` 运行。Cargo 支持项目中的多个二进制文件。只需将文件添加到 `src/bin/` 目录下，例如 `src/bin/generate.rs`。然后你可以使用 `cargo run --bin generate` 运行它。

在 `src/bin/generate.rs` 文件中，复制并粘贴清单 9-1。
```rust
// src/bin/generate.rs
use rand::thread_rng;
use rand::distributions::Distribution; // for using .sample()
use rand_distr::Normal; // split from rand since 0.7
use ndarray::Array2;
use std::error::Error;

fn generate_data(centroids: &Array2,
                 points_per_centroid: usize,
                 noise: f64)
                 -> Result<Array2, Box<dyn Error>> {
    assert!(!centroids.is_empty() , "centroids cannot be empty.");
    assert!(noise >= 0f64, "noise must be non-negative.");

    let rows = centroids.shape()[0];
    let cols = centroids.shape()[1];
    let mut rng = thread_rng();
    let normal_rv = Normal::new(0f64, noise)?; [2]
    let mut raw_cluster_data = Vec::with_capacity(
        rows * points_per_centroid * cols);

    for _ in 0..points_per_centroid { //[3]
        // generate points from each centroid
        for centroid in centroids.rows() {
            // generate a point randomly around the centroid
            let mut point = Vec::with_capacity(
                centroids.shape()[1]
            );
            for feature in centroid.into_iter() {
                point.push(feature + normal_rv.sample(&mut rng));
            }
            // push point to raw_cluster_data
            raw_cluster_data.extend(point);
        }
    }

    Ok(Array2::from_shape_vec((rows * points_per_centroid, cols),
                              raw_cluster_data)?)
}
```
清单 9-1
生成虚假测试数据集的脚本

该脚本的核心是围绕给定平均值并利用正态分布生成训练数据的函数。它具有以下签名（清单 9-2）：
```rust
fn generate_data(centroids: &Array2,
                 points_per_centroid: usize,
                 noise: f64)
                 -> Array2  { ... }
```
清单 9-2
数据生成的接口

如你所见，它接受三个参数：
-   一个包含 `f64` 值的 `Array2`。每一行是一个猫品种的平均身高和体长。其形状应为 (3 × 2)（3 个猫品种 × 每个品种 2 个维度 [身高和体长]）
-   你想要为每个猫品种生成的数据点数量。
-   用于正态分布的标准差，即噪声。
返回值将是一个包含所有生成数据点的 `Array2`。其形状应为（总样本数 × 2）。

逻辑相当简单；你有嵌套的 `for` 循环来遍历三个质心，并为每个质心生成所需数量的样本。如清单 9-1 所示。
该函数首先验证质心矩阵非空且标准差非负（清单 9-3）。
```rust
assert!(!centroids.is_empty() , "centroids cannot be empty.");
assert!(noise >= 0f64, "noise must be non-negative.");
```
清单 9-3
数据生成的验证

然后，你使用预期的容量初始化一个 `raw_cluster_data` 向量。你预先为 `raw_cluster_data` 分配内存，这样向量在增长时就无需调整大小（清单 9-4）。
```rust
let mut raw_cluster_data =
    Vec::with_capacity(rows * points_per_centroid * cols);
```
清单 9-4
生成一个向量

然后你从 `rand` crate 创建随机数生成器，并使用 `rand_distr::Normal` 创建一个正态分布。这个正态分布的均值（平均值）为 `0`，标准差为 `noise`。
```rust
let mut rng = thread_rng();
let normal_rv = Normal::new(0f64, noise).unwrap();
```
稍后，这两个对象将一起使用，以从正态分布中抽取随机样本，如下所示：
```rust
normal_rv.sample(&mut rng)
```
接着是实际的样本生成。外层的 `for` 循环确保你将生成过程重复 *n* 次，其中 *n* 是每个质心所需的样本数。在内层循环中，你遍历质心，为每个质心生成一个样本。这确保你生成的总样本数为 `(质心数量` × `每个质心的样本数)`。在本例中，为 3 × 2000 = 6000 个样本。
```rust
for _ in 0..points_per_centroid {
    // generate points from each centroid
    for centroid in centroids.rows() {
        // ...
    }
}
```
在循环体中，你创建一个大小为二的临时向量来存放身高和体长。对于每个维度，你从刚初始化的正态分布中获取一个随机数。这个随机数以 0 为中心。然后，你将这个随机数加到平均身高或体长上，这样你将获得那些遵循该猫品种平均身高或体长正态分布的样本。最后，将这个 `point` 添加到 `raw_cluster_data` 向量中，如下所示：

# 从一维数组重塑为矩阵

该向量随后将变成一个大型的一维数组。如果用符号 *A*[*h*] 表示猫 *A* 的身高，*A*[*l*] 表示其体长，那么猫 *A*、*B* 和 *C* 的 `raw_cluster_data` 向量将如下所示：

![$$ \left[{A}_h,{A}_l,{B}_h,{B}_l,{C}_h,{C}_l\right] $$](images/484794_2_En_9_Chapter/484794_2_En_9_Chapter_TeX_Equa.png)

但你实际想要的是一个样本矩阵，每行一个样本，如下所示：

![$$ \left[\begin{array}{l}\begin{array}{cc}{A}_h&amp; {A}_l\\ {}{B}_h&amp; {B}_l\end{array}\\ {}{C}_h\kern0.5em {C}_l\end{array}\right] $$](images/484794_2_En_9_Chapter/484794_2_En_9_Chapter_TeX_Equb.png)

为了转换这个，你将一维数组传递给 `Array2::from_shape_vec` 函数。你可以提供所需的形状（行数和列数），然后 `Array2::from_shape_vec` 会将一维数组重塑为你想要的矩阵。最后，你将这个矩阵作为训练数据返回，如下所示：

```
Array2::from_shape_vec(
(rows * points_per_centroid, cols), raw_cluster_data
)?
```

# 导出为 CSV

在 `src/bin/generate.rs` 的 `main()` 函数中，我们希望调用 `generate_data()` 函数并以 CSV 格式将数据输出到标准输出（STDOUT）。CSV（逗号分隔值）是一种用于表格数据的简单格式：行由换行符分隔，列由逗号分隔。大多数编程语言和电子表格软件（例如 LibreOffice Calc 或 Microsoft Excel）都支持此格式。

尽管 CSV 格式相当简单，但在没有库的帮助下手动格式化仍然容易出错。因此，我们将使用 `csv` crate。在终端中运行以下命令：

```
$ cargo add csv
```

这会将 `csv` crate 添加到 `Cargo.toml` 的 `dependencies` 部分。然后，在 `src/bin/generate.rs` 的 `main()` 函数中，添加代码以调用 `generate_data()` 并将输出写入 CSV 文件，如清单 9-5 所示。

```rust
// src/bin/generate.rs
use std::io;
//..
// settings
const CENTROIDS:[f64;6] = [
//身高，身长
22.5, 40.5, // 波斯猫
38.0, 50.0, // 英国短毛猫
25.5, 48.0, // 布偶猫
];
const NOISE:f64 = 1.8;
const SAMPLES_PER_CENTROID: usize = 2000;
fn generate_data(...) // ... 之前的函数
fn main() -> Result> {
let centroids = Array2::from_shape_vec(
(3, 2), CENTROIDS.to_vec()
)?;
let samples = generate_data(
&centroids,
SAMPLES_PER_CENTROID,
NOISE
)?;
let mut writer = csv::Writer::from_writer(io::stdout());
writer.write_record(&["height", "length"])?;
for sample in samples.rows() {
let mut sample_iter = sample.into_iter();
writer.serialize((
sample_iter.next().unwrap(),
sample_iter.next().unwrap()
))?;
}
Ok(())
}
```
清单 9-5：写入 CSV

首先，你将质心从 `const CENTROIDS` 向量转换为数组。理想情况下，所有这些参数都应该可以通过命令行参数进行配置，但我们将在下一节中处理这个问题。现在，你只需在文件开头将这些配置硬编码为 `const` 常量。

然后，你调用 `generate_data()` 函数并将生成的训练数据赋值给变量 `samples`，如下所示：

```rust
let samples = generate_data(
&centroids,
SAMPLES_PER_CENTROID,
NOISE
)?;
```

为简单起见，你将直接把 CSV 写入标准输出。你将在 9.4 节中看到更高级的写入文件用法。要将这些样本写入 CSV 格式，你需要初始化一个 `csv::Writer`：

```rust
let mut writer = csv::Writer::from_writer(io::stdout());
```

要向 CSV 输出写入一行简单的纯文本，你可以使用 `writer.write_record()`。它接受一个字符串数组的引用。因此，你将表头“height”和“length”写入其中。你也可以提供一个可序列化（即实现了 `serde::Serialize`）的结构体，并让它自动转换为有效的 CSV 行。这可以通过 `writer.serialize()` 完成。因此，你遍历样本数组的行，并将每一行写入 CSV，如下所示：

```rust
for sample in samples.rows() {
let mut sample_iter = sample.into_iter();
writer.serialize((
sample_iter.next().unwrap(),
sample_iter.next().unwrap()
))?;
}
```

现在，如果你在终端中运行 `cargo run --bin generate`，你将看到在屏幕上打印出 6001 行（包括一行表头）。你可以通过运行以下命令轻松地将其重定向到文件：

```
$ cargo run --bin generate > training_data.csv
```

# 将配置移到文件中

在上一节中，你将所有配置硬编码为源代码中的 `const` 常量。当你想尝试许多不同的配置时，这就会成为一个障碍。构建机器学习应用程序涉及大量的试验。你通常需要尝试许多不同的参数和设置才能获得最佳结果。如果你在代码中对参数进行硬编码，则需要每次更改它们并重新编译程序。更简单的方法是将这些配置放在一个配置文件中，然后使用命令行参数指定该配置文件。这样，你就可以在运行时轻松选择配置。另一个好处是，你可以将所有配置文件保存在源代码仓库中，以便快速重现特定的实验。

有许多机器可读的配置文件格式可供选择；例如，TOML、JSON、YAML 和 XML。我们选择 TOML 是因为 Cargo 使用它，因此它被 Rust 社区广泛接受。此外，它在 Rust 中拥有出色的解析和反序列化支持。

你可以将 `const` 常量移动到一个名为 `config/generate.toml` 的文件中（清单 9-6）。你会注意到语法与 Rust 略有不同，但它仍然很简单。

```toml
#### config/generate.toml
centroids = [ # 身高，身长
22.5, 40.5, # 波斯猫
38.0, 50.0, # 英国短毛猫
25.5, 48.0, # 布偶猫
]
noise = 1.8
samples_per_centroid = 2000
```
清单 9-6：质心的 TOML 配置

但是 TOML 中的值类型与 Rust 类型并非一一对应。如何确保这些值被解析为 Rust 中的 `[f64;6]`、`f64` 和 `usize`？为此，你可以使用 `toml` crate，它是一个 TOML 解析器，使用 `serde` 将 TOML 文件反序列化为预定义的 Rust 结构体。你需要使用以下命令将 `toml` 和 `serde` crate 添加到项目中：

```
$ cargo add toml
$ cargo add serde --features derive
```

确保 `Cargo.toml` 文件具有下面列出的版本和功能：

#### Cargo.toml

```
[dependencies]
// ...
toml = "0.7.3"
serde = { version = "1.0.159", features = ["derive"] }
```

然后，你可以在 `src/bin/generate.rs` 文件的开头定义 TOML 文件的结构体格式，如清单 9-7 所示。

```
// src/bin/generate.rs
use serde::Deserialize;
// ...
#[derive(Deserialize)]
struct Config {
centroids: [f64;6],
noise: f64,
samples_per_centroid: usize,
}
// ...
```

清单 9-7 用于质心反序列化的结构体

你在 `Config` 结构体上派生了 `serde::Deserialize` trait，这为 `toml` 解析器提供了如何将 TOML 文件解析为 `Config` 结构体的提示。然后，你可以将 `config/generate.toml` 文件读取到一个 `String` 中，并将其引用传递给 `toml::from_str()`，如清单 9-8 所示。

```
// src/bin/generate.rs
use std::fs::read_to_string;
// ...
#[derive(Deserialize)]
struct Config {
//...
}
fn main() -> Result {
let toml_config_str = read_to_string(
"config/generate.toml"
)?;
let config: Config = toml::from_str(&toml_config_str)?;
// ...
}
```

清单 9-8 从磁盘加载配置

因为变量 `config` 具有 `Config` 类型，`toml` 使用派生的 `Deserialize` 实现将字符串解析为 `Config` 结构体。一旦解析完成，你就可以使用点符号访问各个字段；例如，`config.centroids`、`config.noise`。

然后你可以移除所有 `const` 常量，改用 `config`。例如，

```
let centroids = Array2::from_shape_vec(
(3, 2), config.centroids.to_vec()
)?;
let samples = generate_data(
&centroids,
SAMPLES_PER_CENTROID,
NOISE
)?;
```

变为

```
let centroids = Array2::from_shape_vec(
(3, 2), config.centroids.to_vec()
)?;
let samples = generate_data(
&centroids,
config.samples_per_centroid,
config.noise
)?;
```

现在你可以运行

```
$ cargo run --bin generate
```

你应该会看到终端中生成了数据。

#### 在运行时设置配置文件

在之前的示例中，TOML 文件的路径是在 `main()` 函数中硬编码的。你可以使用你在第 2 章学到的 `Clap`，将其变成一个命令行参数。你需要在 `Cargo.toml` 中添加带有 `derive` 特性的 `clap` 依赖，方法是在终端中运行以下命令：

```
$ cargo add clap --features derive
```

然后，在 `src/bin/generate.rs` 中，添加一个名为 `--config-file` 的参数，如代码清单 9-9 所示。

```
// src/bin/generate.rs
// ...
use clap::Parser;
// ...
#[derive(Parser)]
struct Args {
#[arg(
short = 'c',
long = "config-file"
)]
/// 配置文件 TOML
config_file_path: std::path::PathBuf,
}
fn main() -> Result> {
let args = Args::parse();
let toml_config_str = read_to_string(
args.config_file_path
)?;
// ...
}
```

代码清单 9-9 使用 clap 解析命令行参数

在 `main()` 函数中，你可以通过 `Args::parse()` 动态读取配置文件路径，并将其传递给 `read_to_string()`。然后，要运行 `generate` 脚本，你可以在 shell 中使用以下命令：

```
$ cargo run --bin generate -- --config-file config/generate.toml
```

如果你想尝试不同的配置，只需复制粘贴 `config/generate.toml`，更改其中的一些参数，并在 `--config-file` 参数中指定新文件名。每次更改配置时，你不再需要重新编译 `src/bin/generate.rs` 脚本。这种模式在你进行下一节的模型训练时也很有用。机器学习的关键过程之一是超参数调整。这涉及测试机器学习模型的各种超参数，以找到性能最佳的组合。你可以使用这种模式测试许多不同的配置文件。你还可以通过可执行二进制文件、配置文件和训练数据轻松地重新创建模型。

#### 数据可视化

在开始训练模型之前，探索数据的形态至关重要。你可以使用绘图库来可视化数据，并对之后的结果获得一些基本直觉。Rust 最初并没有自己成熟的绘图库，不得不依赖于与其他流行可视化工具的绑定，例如 `gnuplot`。不过，这种情况最近已经发生变化，在纯 Rust 可视化领域出现了一个明显的领导者——`plotters` 包。

首先，你需要在终端中运行以下命令来安装 `plotters` 依赖：

```
$ sudo apt install pkg-config libfreetype6-dev
$ sudo apt install libfontconfig1-dev
```

然后，像往常一样，你需要运行以下命令将 `plotters` 包添加到 `Cargo.toml`：

```
$ cargo add plotters
```

我们将使用版本 `0.3.4`。在 `src/bin` 目录下创建一个名为 `plot.rs` 的新文件。将以下代码复制粘贴到文件中，以在屏幕上绘制一些内容（代码清单 9-10）。

```
use plotters::prelude::*;
use std::error::Error;
fn main() -> Result> {
let mut x: Vec = Vec::new();
let mut y: Vec = Vec::new();
//TODO: 将 CSV 数据读入 x 和 y
let root_drawing_area = BitMapBackend::new(
"plot.png", (900, 600)
).into_drawing_area();
root_drawing_area.fill(&WHITE)?;
let mut chart = ChartBuilder::on(&root_drawing_area)
.build_cartesian_2d(15.0..45.0, 30.0..55.0)?;
chart.configure_mesh().disable_mesh().draw()?;
chart.draw_series(
x.into_iter()
.zip(y)
.map(|point| Cross::new(
point,
3,
Into::::into(&BLUE).stroke_width(2)
)),
)?;
Ok(())
}
```

代码清单 9-10 最小 plotters 绘图

在 `main()` 函数中，你首先创建一个绘图将使用的绘图区域。这里使用了 `BitMapBackend`，它会将绘图保存为一个文件。这是创建绘图最简单的方式，但也有其他后端可用^(173)。接下来，创建一个 `plotters ChartBuilder` 结构体并设置图表的各项参数。笛卡尔 2D 绘图区域需要根据你预期数据分布的区域来指定。网格被配置为禁用，这使我们暂时可以只显示数据而不显示任何坐标轴。最后，使用 `draw_series` 方法来绘制数据。`x` 和 `y` 参数是保存所有点 x 轴和 y 轴坐标的向量。一旦图形配置完成且程序退出，当 `ChartContext` 变量超出作用域并调用其析构函数时，图表将保存创建的图像文件。由于 `x` 和 `y` 仍然是空向量，你只能看到一张空白的图像。

在前面的示例中，你错过的一点是如何获取`x`和`y`。由于你将生成的 CSV 通过管道输出到了 STDOUT，你可以使用 STDIN 读取数据。这样，你可以轻松地将上一节生成的 CSV 通过管道输入到这个`plot.rs`脚本中：

```
cat training_data.csv | cargo run --bin plot
```

CSV 读取代码与写入情况非常相似，只是将写入反转为了读取（代码清单 9-11）。

```
// use ...
use std::io;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut x: Vec<f64> = Vec::new();
    let mut y: Vec<f64> = Vec::new();
    let mut reader = csv::Reader::from_reader(io::stdin());
    for result in reader.records() {
        let record = result?;
        x.push(record[0].parse()?);
        y.push(record[1].parse()?);
    }
    // ... 绘制图形
    Ok(())
}
```
*代码清单 9-11*
*读取 CSV 数据*

首先，你创建一个从`io::stdin()`读取数据的`Reader`。然后，你可以通过`for result in reader.records()`轻松遍历文件的行。然而，迭代器产生的项（即`result`）的类型是`Result<StringRecord, Error>`，所以你需要使用`?`运算符从`Result`中取出`StringRecord`：

```
let record = result?;
```

你可以使用像`record[0]`这样的索引来访问`StringRecord`中的单个列，这会生成一个`str`。因为`x`和`y`需要`Vec<f64>`类型，你可以通过调用`.parse().unwrap()`将`str`转换为`f64`。然后，你可以将解析后的`x`和`y`坐标值分别推入`x`和`y`向量。现在图表看起来像图 9-5。

![](img/484794_2_En_9_Fig5_HTML.jpg)

一个包含三个同类绘图簇的示意图，这些簇密集排列在中心区域。距离较近的两个簇位于区域的左半部分。第三个簇几乎在右上角。

*图 9-5*

一个最小 plotters 绘图

### 添加更多条目的详细信息

为了使图表更易于理解，你可以为图形添加标题、图例和坐标轴标签，如代码清单 9-12 所示。

```
fn main() -> Result<(), Box<dyn std::error::Error>> {
    // ...
    let mut chart = ChartBuilder::on(&root_drawing_area)
        .caption("猫体测量数据", ("sans-serif", 30))
        .x_label_area_size(30)
        .y_label_area_size(40)
        .build_cartesian_2d(15.0..45.0, 30.0..55.0)?;
    chart
        .configure_mesh()
        .x_desc("身高 (cm)")
        .y_desc("宽度 (cm)")
        .disable_mesh()
        .draw()?;
    chart
        .draw_series(
            x.into_iter()
                .zip(y)
                .map(|point| Cross::new(
                    point,
                    3,
                    Into::<RGBColor>::into(&BLUE).stroke_width(2)
                )),
        )?
        .label("猫")
        .legend(|(x, y)| Cross::new(
            (x, y),
            3,
            Into::<RGBColor>::into(&BLUE).stroke_width(2)
        ));
    chart
        .configure_series_labels()
        .position(SeriesLabelPosition::LowerRight)
        .background_style(&WHITE.mix(0.8))
        .border_style(&BLACK)
        .draw()?;
    Ok(())
}
```
*代码清单 9-12*
*添加坐标轴、标签和图例*

大多数函数名称都是自描述的。为 x 轴和 y 轴提供了标签区域。图形上设置了标题，然后为 x 轴和 y 轴提供了轴标签。最后，在创建绘制系列和标签之后，创建了一个带有标签的图例。你需要像实际绘制一样为图例提供要绘制的符号。如果你重新运行脚本，生成的图形将如图 9-6 所示。

![](img/484794_2_En_9_Fig6_HTML.jpg)

一张散点图展示了猫的体宽与体高之间的关系。它由三个聚类组成，其中一个聚类的中心在 (22, 40)，另一个聚类的中心在 (26, 48)，第三个聚类的中心在 (39, 50)。数值均为近似值。

*图 9-6*

带有标题、图例和坐标轴标签的散点图

### 设置 *K*-means

从图 9-6 可以看出，猫的体测数据形成了三个聚类。我们希望 *K*-means 算法能将它们聚成三组。*K*-means 模型位于`linfa_clustering`crate 中，名为`KMeans`。所有无监督模型（包括 *K*-means）都实现了`linfa::traits::Fit`和`linfa::traits::Predict`这两个 trait。这些 trait 具有非常简单的接口，如代码清单 9-13 所示。

```
pub trait Fit<D: DatasetBase> {
    type Object;
    fn fit(&self, dataset: &DatasetBase) -> Result<Self::Object, Self::Error>;
}

pub trait Predict<T> {
    fn predict(&self, x: T) -> T;
}
```
*代码清单 9-13*
*linfa crate 中用于模型的 trait*

`fit()`函数会接收训练数据`dataset`并从中学习。所学的“知识”存储在模型本身中。模型训练完成后，你可以使用`predict()`函数，根据从训练数据中学到的知识来预测（此处为聚类）新数据。

在开始编写 *K*-means 代码之前，你需要添加更多与`linfa`相关的 crate，如下所示，同时还需要`ndarray`作为基本数组结构体：

```
$ cargo add linfa-nn linfa-clustering
```

`linfa-clustering`crate 包含了用于聚类操作的各种模型，而`linfa-nn`crate 则定义了如何计算质心到每个点的距离。

在调用`fit()`之前，你需要配置 *K*-means 中的 *K* 以及其他一些次要参数。*K* 是你期望聚类成的数量。从图 9-6 中可以清楚地看到有三个聚类。因此，你将设置*k* = 3。如第 9.1 节所述，你为 *K*-means 训练和聚类创建了一个单独的二进制文件：`src/bin/cluster.rs`。你可以先编写一个简单的`main()`函数，如代码清单 9-14 所示。

```
use std::error::Error;
use linfa::DatasetBase;
use linfa::traits::Fit;
use linfa::traits::Predict;
use linfa_clustering::KMeans;
use linfa_nn::distance::L2Dist;
use rand::thread_rng;

const CLUSTER_COUNT: usize = 3;

fn main() -> Result<(), Box<dyn Error>> {
    let samples = read_data_from_stdin()?; //待添加
    let training_data = DatasetBase::from(samples);
    let rng = thread_rng();
    let model = KMeans::params_with(CLUSTER_COUNT, rng, L2Dist)
        .max_n_iterations(200)
        .tolerance(1e-5)
        .fit(&training_data)?;

    // 使用通过 `fit` 找到的质心集，将每个点分配到一个聚类
    let dataset = model.predict(training_data);

    let DatasetBase {
        records, targets, ..
    } = dataset;
    export_result_to_stdout(records, targets)?; // 待添加
    Ok(())
}
```
*代码清单 9-14*
*初始 K-means 设置*

`main()` 函数中的步骤非常直接。你使用辅助函数 `read_data_from_stdin()` 从标准输入加载 CSV 数据，我们稍后会讨论这个函数。在将加载的 `Array2` 转换为 `DatasetBase` 并初始化一个随机数生成器之后，你用配置 `K` = `CLUSTER_COUNT` 来初始化一个 `KMeans` 结构体。你还设置了最大迭代次数和容差，然后将训练数据传入以生成拟合模型。现在，可以通过使用 `predict` 函数对每个点进行分类，将相同的训练数据传递给已训练的模型。这会生成一个新的 `DatasetBase`，其中包含每个数据点的聚类 ID 标签（例如猫的品种）。然后，你使用另一个辅助函数 `export_result_to_stdout()` 将结果写入标准输出。在 Rust 中训练一个复杂的数学模型，这些就足够了！

## 用于读取和输出数据的辅助函数

这些用于读取和输出数据的辅助函数，与你之前在生成和可视化脚本中看到的类似。`read_data_from_stdin()` 函数（代码清单 9-15）与 `plot.rs` 函数（代码清单 9-11）几乎相同，区别仅在于你将输出转换为 `Array2`。这是因为 `KMeans` 需要一个可以轻松从 `Array2` 生成的 `DatasetBase`，而 `plotters` 则期望使用迭代器。

```rust
use std::io;
use ndarray::Array2;
// ...
fn read_data_from_stdin() ->
Result<Array2<f64>, Box<dyn std::error::Error>>
{
    let mut points: Vec<f64> = Vec::new();
    let mut reader = csv::Reader::from_reader(io::stdin());
    for result in reader.records() {
        let record = result?;
        points.push(record[0].parse()?);
        points.push(record[1].parse()?);
    }
    let rows = points.len() / 2;
    let cols = 2;
    Ok(Array2::from_shape_vec((rows, cols), points)?)
}
// ...
```
代码清单 9-15
读取用于聚类的数据

输出函数 `export_result_to_stdout()` 也只是简单地调用了 `csv::Writer`（代码清单 9-16）。此函数的关键在于，你需要输出原始的二维身体测量数据以及聚类结果的分类数据。假设有以下三只猫：

![img](images/484794_2_En_9_Chapter/484794_2_En_9_Chapter_TeX_Equc.png)

它们分别被聚类到类别 0、1 和 2：^(¹⁷⁴)

![img](images/484794_2_En_9_Chapter/484794_2_En_9_Chapter_TeX_Equd.png)

你希望输出的 CSV 文件是这两个矩阵 "拼接" 在一起的结果：

![img](images/484794_2_En_9_Chapter/484794_2_En_9_Chapter_TeX_Eque.png)

这是通过 `points.iter_rows().zip(classes)` 这行代码实现的。`.zip()` 函数恰好完成了你需要的拼接操作。接下来，你只需要将数据排列成元组，传递给 CSV 写入器即可。

```rust
use ndarray::Array1;
// ...
fn export_result_to_stdout(
    points: Array2<f64>,
    classes: Array1<usize>,
) -> Result<(), Box<dyn std::error::Error>> {
    let mut writer = csv::Writer::from_writer(io::stdout());
    writer.write_record(&["height", "length", "class"])?;
    for (point, class) in points
        .rows()
        .into_iter()
        .zip(classes.into_iter())
    {
        let mut row_iter = point.into_iter();
        writer.serialize((
            row_iter
                .next()
                .unwrap(),
            row_iter
                .next()
                .unwrap(),
            class
        ))?;
    }
    Ok(())
}
// ...
```
代码清单 9-16
将聚类结果写入标准输出

你可以将结果导出到 CSV 文件以便进行可视化：

```sh
$ cat training_data.csv | cargo run --bin cluster > results.csv
```

为了更清晰地表明哪个点属于哪个类别，你可以为不同类别使用不同的点符号和颜色。你可以将原始的可视化脚本修改为代码清单 9-17 所示的内容。

```
use plotters::prelude::*;
use std::error::Error;
use std::io;
fn main() -> Result<(), Box<dyn Error>> {
    let mut x: [Vec<f64>; 3] = [
        Vec::new(), Vec::new(), Vec::new()
    ];
    let mut y: [Vec<f64>; 3] = [
        Vec::new(), Vec::new(), Vec::new()
    ];
    let mut reader = csv::Reader::from_reader(io::stdin());
    for result in reader.records() {
        let record = result?;
        let class: usize = record[2].parse()?;
        x[class].push(record[0].parse()?);
        y[class].push(record[1].parse()?);
    }
    let root_drawing_area =
        BitMapBackend::new("k-means-result-plot.png", (900, 600))
            .into_drawing_area();
    root_drawing_area.fill(&WHITE)?;
    let mut chart = ChartBuilder::on(&root_drawing_area)
        .caption("猫的身体测量数据", ("sans-serif", 30))
        .x_label_area_size(30)
        .y_label_area_size(40)
        .build_cartesian_2d(15.0..45.0, 30.0..55.0)?;
    chart
        .configure_mesh()
        .x_desc("身高 (cm)")
        .y_desc("身宽 (cm)")
        .disable_mesh()
        .draw()?;
    chart
        .draw_series(x[0].iter().zip(y[0].iter()).map(|point| {
            Cross::new(
                (*point.0, *point.1),
                3,
                Into::<ShapeStyle>::into(&BLUE).stroke_width(2),
            )
        }))?
        .label("猫品种 1")
        .legend(|(x, y)| Cross::new(
            (x, y),
            3,
            Into::<ShapeStyle>::into(&BLUE).stroke_width(2)
        ));
    chart
        .draw_series(x[1].iter().zip(y[1].iter()).map(|point| {
            TriangleMarker::new(
                (*point.0, *point.1),
                5,
                Into::<ShapeStyle>::into(&GREEN).stroke_width(2),
            )
        }))?
        .label("猫品种 2")
        .legend(|(x, y)| { TriangleMarker::new(
            (x, y),
            5,
            Into::<ShapeStyle>::into(&GREEN).stroke_width(2)
        )});
    chart
        .draw_series(x[2].iter().zip(y[2].iter()).map(|point| {
            Circle::new(
                (*point.0, *point.1),
                3,
                Into::<ShapeStyle>::into(&RED).stroke_width(2),
            )
        }))?
        .label("猫品种 3")
        .legend(|(x, y)| Circle::new(
            (x, y),
            3,
            Into::<ShapeStyle>::into(&RED).stroke_width(2)));
    chart
        .configure_series_labels()
        .position(SeriesLabelPosition::LowerRight)
        .background_style(&WHITE.mix(0.8))
        .border_style(&BLACK)
        .draw()?;
    Ok(())
}
```

代码清单 9-17 绘制聚类结果图

大部分代码与代码清单 9-10 相同，只为添加额外的绘图进行了部分重复。在这个版本中，`x` 和 `y` 是一个包含三个独立数组的嵌套数组。每个子数组包含特定聚类的 `x`（或 `y`）坐标。例如，`x[0]` 包含猫聚类 0 的 `x` 坐标，`x[1]` 对应聚类 1，`x[2]` 对应聚类 2。

要使用不同的符号和颜色绘制点，你可以使用一些可选参数，如下所示：

*   `label("猫品种 1")` 为该聚类点设置标题。
*   `ElementType`，如 `Cross`、`Circle` 和 `TriangleMarker`，设置数据点的形状；关键是不要仅仅依靠颜色来进行区分。
*   `ShapeStyle` 用于定义形状的大小和颜色，这属于次要属性，但在支持颜色时很有用。

然后，你可以使用以下命令将数据通过管道传递给新的绘图命令：

```
$ cat results.csv | cargo run --bin cluster > results.csv
```

这为我们提供了图 9-7。

![](img/484794_2_En_9_Fig7_HTML.jpg)

一张散点图展示了猫身体宽度与身高之间的关系。它绘制了猫品种 1、2 和 3 的值，这些值构成了三个聚类。聚类 1 和 3 距离较近，位于中心偏左；聚类 2 则位于右上角附近。

**图 9-7** K-means 算法的聚类结果

如果你放大查看品种 1 (`x`) 和品种 3 (`o`) 之间的边界，你会发现这些点几乎被一条直线分割开来（图 9-8）。正态分布看起来可能不会是这样；一些品种 2 的点可能会落入品种 3 的“云团”中，反之亦然。但这是 K-means 算法固有的局限性。仅凭身高和身长，在没有适当真实标注的情况下，该算法只能基于最近的均值（即质心）来预测品种，导致聚类之间出现看似清晰的界线。

![](img/484794_2_En_9_Fig8_HTML.jpg)

品种 1 和品种 3 聚类放大的示意图，它们用不同的色调表示。在其边界处，绘图点分布稀疏。

**图 9-8** 品种 1 和品种 3 之间的清晰分界

## 9.5 使用神经网络检测猫与狗

现在我们已经编写了一个简单的 K-means 聚类作为无监督模型，是时候转向一个更复杂的神经网络作为我们的监督模型了。神经网络比 K-means 聚类复杂得多，但得益于实用的 Rust 库，我们可以跳过这里的细节，只专注于在数据上使用代码。在简短介绍之后，我们将编写新代码来生成训练和测试数据集，并将它们用于我们新的监督模型。

### 神经网络简介

我们已经了解了无监督模型的工作原理，现在可以将注意力转向监督模型。接下来要介绍的监督模型是人工神经网络模型，简称为神经网络。神经网络的灵感来源于人脑的工作方式。人脑由神经元组成，每个神经元接收刺激并决定是否应该被“激活”。被激活的神经元会向其他连接的神经元发送电信号。如果有一个由相互连接的神经元组成的大型网络，它们可以通过调整连接方式以及对刺激的敏感程度，来学习对不同输入做出反应。

现代神经网络模型遵循相同的基本原理，但更侧重于利用数据解决经验性问题，而不是试图精确模拟人脑。神经网络模型的关键组成部分之一是神经元（有时也被称为*节点*；如图 9-9 所示）。一个节点包含一个或多个输入（`x[i]`）、对应的权重（`w[i]`）、一个输入函数和一个激活函数。输入函数计算所有输入的加权和，并将其传递给激活函数。权重在学习过程中被调整，根据输入信号对学习目标的重要性来放大或抑制信号。输入函数的结果会传递给激活函数，以决定该节点是否应该被激活。

![](img/484794_2_En_9_Fig9_HTML.jpg)

神经网络示意图。输入 X 1 到 X 4 分别带有权重 W 1 到 W 4，求和后经过输入函数，再传递到激活函数，最终产生输出。

**图 9-9** 神经元/节点的结构

这些节点需要组合成一个网络。一个简单的例子是图 9-10，它包含两个输入节点、两个中间层节点和一个输出节点。对于区分猫或狗的例子，你可以将身高和体长值送入两个输入节点，输出节点会给出一个信号，表明输入数据属于猫还是狗。每个节点会根据从上一阶段获得的输入以及权重，决定自身是否应被激活。

![](img/484794_2_En_9_Fig10_HTML.jpg)

一个简单神经网络结构的示意图。标记为“体长”和“身高”的输入节点，连接到中间层的两个节点，再连接到输出节点，输出节点给出“猫”或“狗”的信号。

**图 9-10** 一个简单的神经网络

刚开始，你可以随机设置权重，但这不会比纯粹猜测得到更好的结果。你需要根据训练数据调整节点中的权重。你可以将神经网络的输出与手中真实答案进行比较；如果输出偏差很大，就意味着需要调整权重，以便下次做出更好的预测。通过一个损失函数来评估模型当前表现的好坏。`rusty-machine` 默认采用的是*二元交叉熵*损失函数，如果输出（猫或狗）与真实答案不符，该函数会给出一个较高的值，反之则给出较低的值。目标是通过调整权重来最小化损失（即让损失函数返回尽可能小的值）。为此，你需要使用一种称为*梯度下降*的算法。梯度下降会朝着使损失减少的方向调整权重。

在向神经网络提供大量初始数据后，你可以输入一小批测试数据，并将网络的输出与真实答案进行比对。然后，使用梯度下降调整权重以降低损失。这种输入数据和调整权重的过程会重复多次，以更好地调整网络。当所有数据都输入完毕后，神经网络的节点应具备最能捕捉训练数据特征的权重。当你获得新的身体测量数据时，将其输入网络，输出结果就会告诉你这个身体测量数据是属于猫还是狗。

### 准备训练数据和测试数据

开始下一个示例之前，创建一个新项目，切换到该目录，并添加必要的 crate，操作如下：

```
$ cargo new cat-neural-net
$ cd cat-neural-net
$ cargo add serde --features derive
$ cargo add rand rand_distr ndarray csv toml
$ cargo add clap --features derive
```

为保持示例简单，你将使用与 K-means 示例相同类型的输入：身高和体长。你将创建 2000 个猫的样本和 2000 个狗的样本。但这份数据与 K-means 数据存在一些区别：

*   你需要为每个样本提供“答案”，即真实标签。

*   你需要生成两组数据：训练数据和测试数据。

你需要真实标签，因为神经网络是一种监督模型，这意味着它需要通过将其预测与真实情况进行比较来学习，并努力提高其准确性。

你还需要将数据分为训练集和测试集。训练集用于训练模型。测试集用于验证训练好的模型的实际准确率。关键一点是，在训练阶段，模型绝不能“看到”测试集中的数据。否则，它已经知道了答案，并通过记住测试数据迅速达到 100% 的准确率。即使算法没有刻意去记忆答案，在训练中使用测试数据通常也会导致过拟合。过拟合是指模型过度适应特定的训练数据集，导致无法生成足够通用的模型来处理新的、不完全相同的数据。这意味着模型在相同的训练集上表现非常好，但对于任何未见过的数据（即使略有不同）都会表现得很差。通过分离出一个测试集来验证模型的训练效果，可以保持评估的客观性。

生成训练数据的整体代码结构与代码清单 9-5 类似。唯一的区别在于 `generate_data()` 函数，如代码清单 9-18 所示。与上一个项目一样，你应该将此代码复制到 `src/bin/generate.rs` 文件中。

```rust
use clap::Parser;
use ndarray::Array2;
use rand::distributions::Distribution; // 用于使用 .sample()
use rand::thread_rng;
use rand_distr::Normal; // 自 rand 0.7 版本起分离
use serde::Deserialize;
use serde::Serialize;
use std::fs::read_to_string;
use std::io;
use std::error::Error;

#[derive(Deserialize)]
struct Config {
    centroids: [f64; 4],
    noise: f64,
    samples_per_centroid: usize,
}

#[derive(Debug, Serialize)]
struct Sample {
    // [1]
    height: f64,
    length: f64,
    category_id: usize,
}

fn generate_data(
    centroids: &Array2,
    points_per_centroid: usize,
    noise: f64
) -> Vec {
    assert!(
        !centroids.is_empty(),
        "质心不能为空。"
    );
    assert!(noise >= 0f64, "噪声必须为非负值。");
    let cols = centroids.shape()[1];
    let mut rng = thread_rng();
    let normal_rv = Normal::new(0f64, noise).unwrap();
    let mut samples = Vec::with_capacity(points_per_centroid);
    for _ in 0..points_per_centroid {
        // 从每个质心生成点
        for (centroid_id, centroid) in centroids
            .rows()
            .into_iter()
            .enumerate() {
            // 在质心周围随机生成一个点
            let mut point = Vec::with_capacity(cols);
            for feature in centroid.into_iter() {
                point.push(feature + normal_rv.sample(&mut rng));
            }
            samples.push(Sample {
                height: point[0],
                length: point[1],
                category_id: centroid_id,
            });
        }
    }
    samples
}

#[derive(Parser)]
struct Args {
    #[arg(short = 'c', long = "config-file")]
    /// 配置文件 TOML
    config_file_path: std::path::PathBuf,
}

fn main() -> Result> {
    let args = Args::parse();
    let toml_config_str = read_to_string(args.config_file_path)?;
    let config: Config = toml::from_str(
        &toml_config_str
    ).unwrap();
    let centroids = Array2::from_shape_vec(
        (2, 2),
        config.centroids.to_vec()
    )?;
    let samples = generate_data(
        &centroids,
        config.samples_per_centroid,
        config.noise
    );
    let mut writer = csv::Writer::from_writer(io::stdout());
    for sample in samples {
        writer.serialize(sample)?;
    }
    Ok(())
}
```

代码清单 9-18 — 为神经网络生成训练和测试数据

新数据中的每一行现在都有三列：`length`、`height` 和猫狗标签。猫狗标签将是一个整数；`0`代表狗，`1`代表猫。你可以将所有字段序列化为`f64`类型，但整数标签在 CSV 文件中会变成`0.0`或`1.0`。为了强制将其序列化为美观的`0`或`1`，你需要在模式（schema）中定义这一需求。该模式就是一个实现了`serde::Serialize`特征的`struct`。你在`struct Sample`中定义了它。`generate_data()`函数将返回一个`Vec<Sample>`，而不是`Matrix<f64>`。当你使用`Sample`调用`csv::Writer.serialize()`时，它将使用`serde`将其序列化为类似`25.24`, `60.03`, `1`的格式。

```toml
### config/generate_cats_and_dogs.toml
centroids = [ # 身高、体长
    22.5, 40.5, # 猫
    38.0, 50.0, # 狗
]
noise = 1.8
samples_per_centroid = 2000
```

代码清单 9-19 — 用于生成初始猫狗种群数据的配置

你在`src/bin/generate.rs`中编写的代码将通过运行两次来生成训练和测试数据。你应该总共生成 4000 个训练样本和 4000 个测试样本。你可以继续创建新文件`config/generate_cats_and_dogs.toml`，其中包含两个不同的质心，如代码清单 9-19 所示——一个用于猫，一个用于狗。

请继续通过运行以下命令生成训练和测试数据：

```bash
$ cargo run --bin generate -- \
    --config-file config/generate_cats_and_dogs.toml \
    > training_nn.csv
$ cargo run --bin generate -- \
    --config-file config/generate_cats_and_dogs.toml \
    > testing_nn.csv
```

## 搭建神经网络模型

生成训练和测试数据后，你需要构建模型训练和预测代码。你将把它们放在一个新的二进制文件`src/bin/train_and_predict.rs`中。这个二进制文件需要完成以下工作：

- 将训练数据读取并解析成`Vec`，并将其塑形为`Array`。

- 对训练数据进行归一化处理。

- 初始化神经网络模型。

- 将归一化后的训练数据输入模型进行训练。

- 将测试数据读取并解析成`Vec`，并将其塑形为`Array`。

- 使用与训练数据相同的归一化参数对测试数据进行归一化处理。

- 使用训练好的模型对测试数据进行预测。

由于 Rust 没有用纯 Rust 编写的主要 crate 来提供神经网络的实现，我们将在此示例中使用现已相当陈旧的`rusty-machine` crate。这个 crate 及其配套的线性代数 crate `rulinalg`相当老旧，目前并未积极更新。然而，对于在 Rust 中学习神经网络来说，它们的接口是最简单的。一旦你理解了神经网络模型的基础知识，你就可以继续使用 Rust 绑定到`pytorch`或`tensorflow`，这是两个用 C++编写的流行深度学习框架。这些框架非常先进，因此我们选择不在此处从它们开始。

要获取必要的 crate，请在命令行中运行以下命令：

```bash
$ cargo add rusty-machine
```

我们将在以下小节中讨论每个神经网络子任务。

### 读取训练与测试数据

在 K-means 示例（清单 9-15）中，您从标准输入读取 CSV 数据。然而，在监督学习模型中，您需要两个输入文件：训练数据和测试数据。因此，这次您将通过 CLI 参数传入 CSV 文件路径，并直接从文件中读取。借助 `clap` crate 和您在第 2 章中引入的代码，您可以创建两个参数：`training_data_csv` 和 `testing_data_csv`（清单 9-20）。

```rust
use clap::Parser;
use std::error::Error;
#[derive(Parser)]
struct Args {
#[arg(short = 'r', long = "train")]
/// 训练数据 CSV 文件
training_data_csv: std::path::PathBuf,
#[arg(short = 't', long = "test")]
/// 测试数据 CSV 文件
testing_data_csv: std::path::PathBuf,
}
fn main() -> Result<(), Box<dyn Error>> {
let args = Args::parse();
// ...
Ok(())
}
```

您可能还记得在 9.4 节处理 K-means 时，如何将 Rust 结构体序列化为 CSV 数据。现在您需要做相反的操作：将 CSV 数据反序列化回 Rust 结构体。为此，您需要在 Rust 结构体中定义相同的数据模式，并将其提供给 `csv::Reader`（清单 9-21）。

```rust
use serde::Deserialize;
use rusty_machine::linalg::Matrix;
// ...
#[derive(Debug, Deserialize)]
struct SampleRow { // [1]
height: f64,
length: f64,
category_id: usize,
}
fn read_data_from_csv(
file_path: std::path::PathBuf,
) -> Result<(Matrix<f64>, Matrix<f64>), Box<dyn Error>> {
let mut input_data = vec![];
let mut label_data = vec![];
let mut sample_count = 0;
let mut reader = csv::Reader::from_path(file_path)?; // [2]
for raw_row in reader.deserialize() { // [3]
let row: SampleRow = raw_row?;
input_data.push(row.height);
input_data.push(row.length);
label_data.push(row.category_id as f64);
sample_count += 1
}
let inputs = Matrix::new(sample_count, 2, input_data);
let targets = Matrix::new(sample_count, 1, label_data);
return Ok((inputs, targets));
}
fn main() -> Result<(), Box<dyn Error>> {
let options = Args::parse();
let (training_inputs, training_label_data) =
read_data_from_csv(options.training_data_csv)?;
// ...
Ok(())
}
```

您定义的模式——结构体 `SampleRow`（[1]）——与 `generate_data.rs` 中的完全一致。但这次，您为其派生了 `Deserialize` trait。您创建了工具函数 `read_data_from_csv()` 来从 CSV 文件路径读取数据。实际读取 CSV 文件的代码行在 [2] 处，其中使用了 `csv::Reader::from_path()`。路径参数是从 CLI 选项中获取的 `PathBuf`。文件加载到内存后，您遍历通过调用 `reader.deserialize()`（[3]）获得的每一行。这将把 CSV 行反序列化为 `Result<SampleRow, Error>`。

在循环中，您将数据行分别放入两个向量 `input_data` 和 `label_data`。您将 `height` 和 `length` 放入 `input_data`；将 `category_id` 放入 `label_data`。这两个向量随后被转换为 `rusty-machine` 模型所接受的 `Matrix` 类型。

### 标准化训练数据

在将数据输入神经网络模型之前，有一个不太明显的步骤您必须完成，这一步将显著加快模型的训练速度并提高准确性。这个步骤称为*标准化*。标准化的目标是平移和缩放输入数据，使其均值为 0，标准差为 1。这对于神经网络等模型非常有用，因为当您进行梯度下降时，标准化后的数据集意味着优化过程不会被某个尺度远大于其他维度的单一维度所主导。这也意味着成本函数的形状会更平滑，从而使梯度下降过程更快、更平稳。

标准化过程包含以下步骤：

-   计算数据集的均值，并从所有数据点中减去它。这将数据集的均值平移到 0。

-   计算数据集的标准差，并将每个数据点的坐标除以标准差。这将数据集缩放到标准差为 1。

您必须保留*训练*数据的均值和标准差。当您标准化*测试*数据时，您将使用来自*训练*数据的均值和标准差。这是因为神经网络模型中的所有参数都将针对标准化后的训练数据进行训练。如果测试数据具有不同的均值和标准差，模型的预测可能就会不准确。

您无需自行编写这部分代码。`rusty-machine` 包含一个便捷的 `rusty_machine::data::transforms::Standardizer` 结构体。`Standardizer` 实现了 `Transformer` trait，该 trait 为常用的数据预处理转换定义了一个共享接口。

`Standardizer` 可以通过 `new()` 函数初始化，包含两个选项：目标均值和目标标准差。我们描述的标准化过程要求均值为 0、标准差为 1，但 `Standardizer` 可以将数据缩放到任何其他的均值和标准差。`Standardizer` 实例具有以下由 `Transformer` trait 定义的函数：

-   `fit()`：计算输入数据的均值和标准差，并将其存储在 `Standardizer` 实例内部。

-   `transform()`：使用在 `fit()` 步骤中学习到的均值和标准差，对提供的数据执行转换。

您可以在清单 9-22 中看到 `Standardizer` 的实际应用。

### 数据预处理与标准化

```rust
use rusty_machine::data::transforms::Transformer;
use rusty_machine::data::transforms::Standardizer;
// ...
fn main() -> Result<(), Box<dyn Error>> {
    let options = Args::parse();
    let (training_inputs, training_label_data) =
        read_data_from_csv(options.training_data_csv)?;
    let mut standardizer = Standardizer::new(0.0, 1.0);
    standardizer.fit(&training_inputs).unwrap();
    let normalized_training_inputs =
        standardizer.transform(training_inputs).unwrap();
    // ... 使用 normalized_training_inputs 训练模型 ...
    // 读取 testing_inputs
    let (testing_inputs, expected) =
        read_data_from_csv(options.testing_data_csv)?;
    // 使用训练数据标准化测试数据
    let normalized_test_cases =
        standardizer.transform(testing_inputs.clone())?;
    // ... 使用 normalized_test_cases 进行预测 ...
    Ok(())
}
```

您首先使用训练数据运行 `Standardizer.fit()` 来学习其均值和标准差。然后，使用此配置对训练数据和测试数据运行 `Standardizer.transform()`。接着，您将标准化后的数据（而非直接从 CSV 文件读取的原始数据）输入模型。

### 训练与预测

终于，在完成数据读取、解析和标准化这些准备工作后，你现在可以构建神经网络模型了。与 K-means 只有 `k` 这一个配置参数不同，神经网络模型需要更多的配置选项。对于神经网络模型，你可以设置以下参数：

- 层数及每层的节点数

- 准则，包含激活函数和损失函数

- 优化算法

`rusty_machine::learning::nnet::NeuralNet` 结构体提供了一个 `::default()` 函数。如果你深入查看其内部实现，会发现它选择了类似代码清单 9-23 所示的配置。

```rust
use rusty_machine::learning::nnet::{NeuralNet, BCECriterion};
use rusty_machine::learning::optim::grad_desc::StochasticGD;
use rusty_machine::learning::SupModel;

fn main() -> Result<(), Box<dyn Error>> {
    // ... 加载训练数据和预处理 ...
    let layers = &[2, 2, 1]; // [1]
    let criterion = BCECriterion::default(); // [2]
    let gradient_descent = StochasticGD::new(0.1, 0.1, 20); // [3]
    let mut model = NeuralNet::new(
        layers,
        criterion,
        gradient_descent
    );
    model.train(
        &normalized_training_inputs,
        &training_label_data
    )?;
    // ... 测试 ...
    Ok(())
}
// 代码清单 9-23
// 训练神经网络
```

让我们逐行分解这段代码。在 `[1]` 中，你将网络层定义为 `[2, 2, 1]`，这意味着一个三层架构。第一层有两个输入神经元，中间层有两个神经元，输出层有一个神经元。默认情况下，`NeuralNet` 会选择二元交叉熵准则（`BCECriterion`）（`[2]`），该准则使用 Sigmoid 激活函数和交叉熵误差作为损失函数。最后，在 `[3]` 中选择了随机梯度下降（`StochasticGD`）作为优化算法。随机梯度下降有三个参数：

- 动量（默认值：0.1）

- 学习率^(179)（默认值：0.1）

- 迭代次数（默认值：20）

所有这些参数都会对神经网络模型的性能产生影响。由于本书并非机器学习专著，我们将不深入讨论如何详细调优这些参数，而是直接使用默认值。机器学习专家的核心技能在于理解这些参数的数学含义，以及如何调整它们使模型更准确、更鲁棒。

你可以收集所有这些配置（网络层、准则和梯度下降算法），并将它们传递给 `NeuralNet::new()` 来创建模型。`NeuralNet` 模型实现了 `SupModel` trait。`SupModel` 也实现了 `.train()` 和 `.predict()` 函数。`SupModel` 和 `UnSupModel` 的唯一区别在于前者的 `.train()` 函数多了一个 `target` 参数，该参数包含了真实标签，如下所示：

```rust
pub trait SupModel {
    fn train(&mut self, inputs: &T, targets: &U) -> LearningResult;
    //                              ^---------- 额外参数
    // ...
}

pub trait UnSupModel {
    fn train(&mut self, inputs: &T) -> LearningResult;
    // ...
}
```

因此，你可以通过以下方式训练模型：

```rust
model.train(&normalized_training_inputs, &training_label_data)?;
```

这一步通常需要一些运行时间，因为神经网络正在进行所有复杂的数学计算并训练模型。训练完成后，它会将所有学习到的权重和其他参数存储在自身内部，然后你就可以用它来进行预测了。

### 进行预测

为了检查模型是否训练得当，你使用 `generate_data.rs` 脚本准备了 4000 个新数据点。这次你只将身高和体长数据传递给已训练的神经网络模型。神经网络模型会将这些输入传递给网络，并将所有信号计算到输出节点。然后，输出节点会给出一个介于 0 和 1 之间的信号。0 表示模型认为输入最可能是狗，1 则表示是猫。你可以将此预测结果与提供的答案进行比较，看看模型是否正确。

你从 CSV 加载测试数据，并使用训练期间创建的 `Standardizer` 对其进行标准化。然后，你可以使用 `model.predict()` 来获取预测标签列表（代码清单 9-24）。

```rust
use rusty_machine::linalg::BaseMatrix;
use std::io;
// ...
fn main() -> Result<(), Box<dyn Error>> {
    // 训练模型
    // 测试 ====================
    let (testing_inputs, expected) = read_data_from_csv(
        options.testing_data_csv
    )?;
    // 使用训练数据的均值和方差标准化测试数据
    let normalized_test_cases = standardizer.transform(
        testing_inputs.clone()
    )?;
    let res = model.predict(&normalized_test_cases)?;
    let mut writer = csv::Writer::from_writer(io::stdout());
    writer.write_record(&[
        "height",  // 身高
        "length",  // 体长
        "estimated_category_id", // 预测类别 ID
        "true_category_id",      // 真实类别 ID
    ])?;
    for row in testing_inputs
        .iter_rows()
        .zip(res.into_vec().into_iter())
        .zip(expected.into_vec().into_iter())
    {
        writer.serialize((
            row.0 .0[0], row.0 .0[1], row.0 .1, row.1
        ))?;
    }
    Ok(())
}
// 代码清单 9-24
// 使用神经网络进行预测
```

写好代码后，你可以运行以下命令来训练并测试你的预测：

```bash
$ cargo run --bin train_and_predict -- \
--train training_nn.csv \
--test testing_nn.csv > results.csv
```

`model.predict()`生成的`res`将是一个由 0 或 1 组成的标签列表，这正是你想要的结果。然后，你可以像之前一样将这些数据输出回 CSV，现在还包含预测类别 ID 和真实类别 ID 作为附加列。请注意，在预测过程中你只使用了测试数据的身高和体长部分（即`testing_inputs`）。实际的标签`expected`并没有提供给神经网络。否则，它就会事先知道答案。如果你通过查看第三列和第四列来比较`res`和`expected`，你会发现几乎所有预测都是正确的。在现实应用中，这种情况通常不会出现。之所以能达到 100%的准确率，是因为训练数据和测试数据是人为生成的，对神经网络模型来说相对简单，并且没有噪声干扰。尽管如此，这个例子向我们展示了使用`rusty-machine`训练监督神经网络模型的核心步骤。

## 9.6 替代方案

从本章的示例可以看出，机器学习不仅仅是训练模型。在训练模型前后，还有许多与数据相关的操作。这些操作包括：
- 读取和编写 CSV 或其他结构化数据格式
- 预处理数据（例如归一化）
- 设置和加载模型配置及参数
- 可视化数据

为每个机器学习应用都从零编写所有这些代码并不现实。你需要一个强大的生态系统，其中包含许多预构建的 crate，以帮助快速高效地实现学习部分，而无需担心线性代数和数据操作等基础任务。与 Rust 的其他领域类似，有一个 "Are you learning yet?" 页面^(¹⁸⁰)，用于追踪生态系统的发展状况。正如该页面所述，Rust 中的机器学习领域“适合实验，但生态系统尚不十分完善”。还有一个 Awesome-Rust-MachineLearning 的 GitHub 仓库^(¹⁸¹)，其中浓缩并更新了当前可用于 Rust 中各种机器学习目的的 crate 列表。

在基础数学 crate 方面，`nalgebra` 和 `ndarray` 已被视为事实上的标准。它们提供线性代数及数组/矩阵运算，类似于 Python 中的 `numpy`。许多机器学习算法还依赖于高性能计算（HPC）的代码，这些代码能更充分地利用硬件（CPU、GPU 等）和并行性。该领域有许多实验性工作，例如 `std::simd`、`RustCUDA` 和 `rayon` 等。

如果考虑传统机器学习（这里“传统”指非深度学习），`smartcore` 和 `linfa` crate 都是领先且相对全面的。它们都已实现了几种常用的传统机器学习模型，并持续进行开发，同时也非常注重与 `ndarray` 等 crate 的互操作性。

至于深度学习，目前还没有用 Rust 从头构建的成熟库。我们在本书中使用了 `rusty-machine`，因为它易于安装和使用，适合学习目的，但该库已不再活跃维护。因此，要涉足深度学习领域，目前最好的办法是使用 Rust 绑定其他语言编写的成熟库。TVM 项目有 Rust 绑定，它是一个开源的深度学习编译器栈。此外，还有 TensorFlow 的 `tensorflow/rust` 和 PyTorch 的 `tch-rs`，它们是两个主流的深度学习框架，也可能是目前用 Rust 进行深度学习的最流行工具。

Rust 在实现高性能和安全的机器学习应用方面具有巨大潜力，但要使其生态系统达到生产级就绪状态，仍有大量工作要做。如果你对此感兴趣，我们鼓励你参与开源项目并开始贡献；通常，深入理解某事的最佳方式就是亲自实现它的一部分。

## 9.7 结论

在本章中，你学习了如何使用 Rust 进行机器学习和人工智能。首先，你使用 K-means 聚类创建了一个监督模型，根据测量数据将猫分类为不同品种。然后，你转向无监督模型，使用神经网络分析猫和狗的测量数据，并判断未知新数据点的物种。我们还分享了一些其他库，用于 Rust 中尚处于早期阶段的 AI/ML 生态系统。

脚注 1 2 3 4 5 6 7 8 9 10