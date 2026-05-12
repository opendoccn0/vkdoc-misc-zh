# 第 4 章 使用容器和类型类

现在你已经准备好构建一个包及其依赖项了。只需运行 `cabal build` 即可：

```
$ cabal build
Build profile: -w ghc-8.10.7 -O1
In order, the following will be built (use -v for more details):
- exceptions-0.10.0 (lib) (requires build)
- ...
Downloading exceptions-0.10.0...
Configuring exceptions-0.10.0 (lib)...
Configuring exceptions-0.10.0 (lib)...
...
Configuring library for chapter4-0.1...
Preprocessing library for chapter4-0.1..
Building library for chapter4-0.1..
```

如果在此步骤中遇到任何错误，请仔细检查 `src` 文件夹是否存在。

第一步会下载并构建所有依赖项（在此示例输出中，是版本为 `0.10.0` 的 `exceptions` 包）。然后，对包本身（本例中为 `chapter4`）进行配置和构建。当然，依赖项只在首次运行或它们发生变更时才会被编译。

在开发 Haskell 项目时，一个非常常见的情况是同时开发多个包。`cabal` 可以帮你应对这种情况：只需将所有包放入同一个文件夹，然后创建一个包含以下内容的 `cabal.project` 文件：

```
packages: chapter4 wonderful
```

接着，你可以通过执行 `new-build` 命令后跟包名来构建某个特定的包。使用 `cabal.project` 文件的一大好处是，如果其中一个包依赖于其他包，`cabal` 知道在哪里找到它。这解决了旧版 `cabal` 行为中的一个问题——在旧版中，全局环境变更曾是同时开发多个相互依赖的包的唯一途径。

#### 使用 Stack 构建包

在我对使用 Stack 构建包的初步描述中，我曾提到过*解析器*的概念。

这实际上是 Stack 的一个核心概念：解析器描述了一组具有特定版本和特定编译器环境的包，它们在这个环境中协同工作。换句话说，解析器通过指定 GHC 版本以及该解析器下所有包的版本进行定义。解析器有两种类型：nightly 版（包含较新版本但稳定性较低）和 LTS 版（保证能正常工作）。我建议在生产环境中始终使用 LTS 版。

要开始将 Stack 与 Cabal 项目结合使用，你需要创建一个 `stack.yaml` 文件。该文件的主要目的是指定要使用哪个解析器。从这一刻起，Stack 会为你的项目创建一个隔离的环境，其中包括由解析器指定的*本地*版本 GHC。

不过，你不需要手动创建该文件。通过运行 `stack init`，Stack 会根据你当前包中的依赖项集合自动推断使用哪个解析器。具体来说，它会尝试使用最新的、所有依赖项都能满足条件的 LTS 解析器。以下是 `chapter4` 项目的输出结果；请注意，它选择了 `lts-13.7` 解析器。

```
$ stack init
Looking for .cabal or package.yaml files to use to init the project.
...
Selecting the best among 21 snapshots...
* Matches lts-19.6
Selected resolver: https://raw.githubusercontent.com/commercialhaskell/
stackage-snapshots/master/lts/19/12.yaml
```

之后，你需要运行 `stack setup`。如有必要，这会下载相应版本的 GHC。

```
$ stack setup
Preparing to install GHC to an isolated location.
This will not interfere with any system-level installation.
... – downloads and installs compilers and utilities
```

