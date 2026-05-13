# 7. 部署

本书的前半部分主要聚焦于物联网开发的云端部分，而在后半部分，我们将重点编写与后端交互的设备端代码。然而，为了让这一切顺利运作，我们需要将应用程序从个人电脑部署到云端，更重要的是，要安全地部署。云端显然是任何应用程序的最终归宿，但对于物联网应用而言，可扩展性变得至关重要；你最不希望看到的就是客户购买了昂贵的设备却无法正常使用。此外，它还需要具有成本效益。虽然我们通常采用订阅模式，但很多时候你在设备上赚了钱，却在云端亏损了。Netflix 就是一个典型例子，它花费大量精力确保下载的数据不仅经过压缩、仅包含你所需的内容，而且其过程不会导致云端部署成本过高。为什么要在不必要的地方亏钱呢？

在本章中，我们将介绍如何将应用程序部署到云端，并以最佳且最可复现的方式执行此操作。“可复现”是什么意思呢？简单来说，我不确定你计划部署到哪个云服务，或者是否计划部署到自己的基础设施上。我们将使用`Docker`和`Kubernetes`，通过`helm charts`来实现轻松的可复现部署，最后使用`gitlab-ci`来完成应用程序的部署。

## 部署内容

我们已经开发了本书将使用的所有微服务，并完成了配置以满足设备的需求。此外，我们还使用了多种数据服务。所有这些都需要在云端部署和使用，才能让我们的应用程序运行起来。对于我们的解决方案，也对于你的方案，我们应该采取一种组合方法。我们当然会部署所有应用程序，但对于数据服务，我们将结合使用云服务和部署我们自己的版本（我们稍后会详细说明）。

### 微服务

让我们从微服务开始；我们为后端应用程序创建了四个微服务，每个都需要部署到云端。我们的微服务如下：

*   `http`检索服务
*   `rpc`检索服务
*   `mqtt`服务
*   上传服务

所有这些微服务都需要正确部署和扩展，以提供最佳的最终用户体验。

### 数据服务

数据服务包括我们的应用程序使用的所有数据存储交互和发布订阅（`pub sub`）服务。这些服务并非我们自己创建，而是基于我们使用并自定义了设置的镜像。因此，我们在云端使用这些服务有几种选择。许多服务，比如数据库，通常由云提供商提供。使用云提供商的一个好处是通常能保证可靠性、自动扩展和自动数据备份。对于许多数据存储来说，额外的成本是值得的，因为它省去了很多麻烦。

当然，另一种方式就是自己部署和管理。这样做的好处是你对服务的配置和使用有更高程度的控制。很多时候，这并不是非此即彼的选择。让我们回顾一下到目前为止在我们的应用程序中使用的三种数据服务：

*   `Event Store`
*   `PostgreSQL`数据库
*   `eMQTT`

`EventStore`有点特殊，并非所有云提供商都提供，因此我们必须自己部署它。对于`PubSub`，有很多不同的实现可以使用，云提供商经常提供现成的解决方案，因为`PubSub`对于任何物联网解决方案都至关重要。对于我们的解决方案，我们将使用自己的`PubSub`，因为我更喜欢`eMQTT`带来的优化。`Erlang MQTT`是一个高度可扩展且卓越的代理，能够处理更高级别的流量。剩下的就是`Postgres`数据库，我们将使用云提供商的服务。额外的成本将换来更高的可靠性。此外，我们也需要了解两种方式如何运作。

## 部署方式

将服务部署到云端的方法有很多，可供选择的服务也很多。传统的方法是购买一个服务实例，创建`Linux`环境（或利用现有的环境），然后直接将应用程序部署到那里。或者你也可以简单地在数据中心设置自己的服务器，建立并维护应用程序，然后直接部署。这几乎是二十年前每个人都采用的方法，维护和使用成本相当高。如今，一些非常大的公司仍在使用这种方法，但即使这种情况也在减少。许多大公司也使用主流提供商之一的云解决方案。

主流提供商包括`Amazon Web Services`（`AWS`）、`Google Cloud Platform`（`GCP`）和`Microsoft Azure`。如果你做过任何云开发，可能都听说过这三家。在中国，还有像阿里云（`Aliyun`）这样的提供商。这些提供商非常出色；他们在世界各地都有数据中心，具有高正常运行时间可靠性，而且大多数都提供很好的服务和支持选项。如果你是一个大规模（甚至是小规模）的初创公司，这些都是很好的选择。但它们非常昂贵。如果你正在为爱好、原型或一本书设计一个应用，不想每月花费成百上千美元，那么还有其他选择。

还有一些规模较小的公司为用户和公司提供云服务，更适合爱好者或非常小的公司使用。`eApps`和`DigitalOcean`就是两个很好的例子，它们能让你部署到云端、运行应用程序，而不会让你破产。因此，我们将使用`DigitalOcean`，我将在后面逐步介绍账户设置和创建过程。

## 部署选项

我们之前讨论了直接将服务部署到带有托管系统的云端的选项；然而，这正变得越来越过时。另一种日益流行的方法是使用`Kubernetes`或任何类型的容器编排系统。这允许我们为云架构提供基于配置的描述。此外，我们将能够使用这些工具轻松地在任何云端甚至本地复现部署。

## 目标

我们在本章结束时的首要目标是将所有内容部署到云端。这是一个相当大的目标，因此本章篇幅较长，而且我们将要讨论的许多主题，如`Docker`和`Kubernetes`，都有专门的书籍进行论述。我们将浅尝辄止以满足需求，但我会尽量涵盖足够多的内容，让新手能够理解正在发生的事情。

完成本章后，应完成以下细节：

1.  为我们的每个微服务创建`Docker`镜像
2.  为部署应用程序创建`Kubernetes` `YAML`文件
3.  为`Kubernetes`部署创建`Helm`脚本，以便能够按环境进行配置
4.  配置一个`CI/CD`管道来部署整个后端


## Docker

如果你在过去几年里从事过后端应用开发，那么你很可能使用过或者至少听说过 `docker`。`Docker` 是一个平台即服务（`PaaS`）产品，它利用操作系统虚拟化技术来创建容器，这些容器包含了操作系统虚拟化环境以及我们所需的任何其他构件。`Docker` 于 `2013` 年在 `PyCon` 大会上首次亮相，不久后便正式发布。这一切意味着什么？我们为什么需要它？让我们回溯时光，看看不使用 `docker` 的生活是什么样的。

`docker` 部署和无 `docker` 部署的一个共同点是都使用了构件。无论你如何用 `Rust` 部署代码，我们总是会创建发布版本；对于像 `Java` 这样的语言，它可能是一个 `jar` 或 `war` 文件。你在构建服务器上创建构件，然后可以将其推送通过开发环境和 `qa` 环境的测试流程，最终将构件推送到生产环境。当我们到达生产环境时，我们假设它应该能正常工作，因为我们在每个系统上都测试了完全相同的代码。然而，事实并非总是如此；失败的情况屡见不鲜，你不得不找出原因。如果构件是相同的，那问题出在哪里呢？罪魁祸首通常是虚拟机（因为我们很少只部署到一台特定的完整服务器上）。可能是服务器设置不同，安装了额外的软件，甚至虚拟机的版本完全不同。你根本无法总是知晓所有差异。这正是容器化技术试图解决的问题。容器让你能够保持相同的虚拟化环境，无论你是在本地测试、在测试环境中，还是在生产环境中。图 7-1 说明了这种情况。

表 7-1

RESTful 端点

| 类型 | 描述 |
| --- | --- |
| `ReadWriteOnce` | 创建的卷可被单个节点用于读写操作。 |
| `ReadOnlyMany` | 创建的卷可用于只读目的，但可被多个节点访问。 |
| `ReadWriteMany` | 创建的卷可被多个节点用于读写操作。 |

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig1_HTML.jpg](img/481443_1_En_7_Fig1_HTML.jpg)

图 7-1

比较虚拟机与 `Docker` 构件的示意图

拥有容器不仅让你能够自主管理从开发到测试的部署流程，它们还提供了一种复现方式，并确保虚拟机恰好包含你想要的内容，不多不少。

### 什么是容器化

容器最初是使用 Linux 容器来成功打包镜像并将其部署到 Linux 上执行的一种方式。这是在 `Docker` 世界的开端，即 `2013` 年；自那时起，`docker` 通过与 `Windows` 等其他系统的合作而得到广泛传播。容器的核心在于提供一个抽象层，可以在一个“服务器”上运行一个操作系统和多个应用程序。我们经常将它们与虚拟机进行比较，因为它们最常取代的就是虚拟机，而虚拟机本身又取代了完整的物理机器。

#### 完整物理机器

我所说的完整物理机器，是指数据中心中的一个机架或一台服务器，其硬件 100% 专用于我们正在编写的应用程序，最常见于数据中心，有时也在某人的家中或办公桌旁。大约二十年前，你会拥有一台服务器，运行一个操作系统，然后可以在该系统上运行多个应用程序。然而，这阻碍了应用程序之间的沙盒隔离。它们可以访问相同的系统文件和相同的系统配置，几乎无法为自己的应用程序自定义系统设置。此外，你的代码与其他人的代码位于同一文件系统上，如果不小心，可能会导致安全问题。虽然如果你们都在同一家公司工作，这并不是大问题，但如果你是一个出售服务的服务器农场，这就非常严重了。图 7-2 反映了这种结构。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig2_HTML.jpg](img/481443_1_En_7_Fig2_HTML.jpg)

图 7-2

我们最初的应用程序部署示意图

#### 虚拟机

第一个问题的解决方式是虚拟机。事实上，如果你现在正在使用 `Docker`，你的系统上就安装了一个虚拟机。我知道这听起来有点令人困惑，因为我们说过 `docker` 取代了对虚拟机的需求，但我们稍后会详细说明。如果你是一个使用了十多年 `Mac` 的用户，你可能曾在某个时候通过 `VMware` 之类的软件在你的计算机上运行一个运行着 `Windows` 操作系统的 `VM`。虚拟机通过使用一套通用的基础设施（你的 `CPU`、硬盘、`RAM` 等），并在其上放置一个虚拟机监控器来工作。虚拟机监控器，通常称为 `hypervisor`，负责创建和运行虚拟机。这些虚拟机拥有自己的 `OS` 和自己的硬盘分区，并获得特定数量的共享 `ram` 和共享 `cpu`。然后你可以在这些 `VMs` 中放入任何你想要的应用程序。这些是真正的沙盒环境，如图 7-3 所示。它们多年来运行良好。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig3_HTML.jpg](img/481443_1_En_7_Fig3_HTML.jpg)

图 7-3

我们的虚拟机架构示意图

它们的问题与完整物理机器类似；虽然你至少可以将多个应用程序和团队隔离在不同的物理服务器上，但在虚拟机内部，你所有的资源都是共享的。在同一个 `VM` 上，你的应用程序仍然可以访问相同的文件系统，并且一个应用程序可能会启动占用所有资源（`ram`、磁盘空间、`cpu`）的进程。此外，你仍然需要手动更新 `OS` 并保持软件补丁的最新状态。另外，由于它是一个 `VM`，你将需要安装支持所有应用程序的库。这意味着一个应用程序可能安装了其他应用程序不需要的库。而现在，如果那个库存在安全漏洞，那么所有应用程序都将变得脆弱，而不仅仅是那个特定的应用程序。虚拟机帮助我们解决了问题，特别是在企业规模上，将我们的团队甚至项目隔离在一台服务器上，但它仍然在应用程序级别给我们留下了所有的脆弱性。



## 容器

这就引出了容器的概念。所有容器都使用同一台机器上的相同操作系统内核和底层基础设施。然而，运行容器的不是虚拟机管理程序，而是一个容器化管理器；对我们来说，这就是 `docker`。`docker` 允许我们配置容器以及每个容器能够使用的操作系统基础设施的量。这使得我们能够拥有小型、快速、紧凑的应用程序，并且数量比传统虚拟机环境中更多。

你会注意到在图 7-4 中，我在几个应用程序旁边放了一个 Ubuntu 和 Linux 的符号。每个容器都可以包含一个构建在系统内核之上的基础操作系统镜像。这让你的应用程序可以根据其需要，运行在自己独立的操作系统依赖环境中。这适用于标准特性，如你的 `bash`，使用哪种 `scp`，等等。更底层的内核细节，如内存管理、文件系统和网络，仍然由内核运行，并且很难与之分离。因此请记住，如果你需要特定的芯片组架构或使用特定内核的功能，你必须针对 `docker` 和编排器所运行的底层机器来定位它。如果你注意到，有两个应用程序我没有附加任何操作系统，这些被称为**空白容器**，意味着它们除了从内核继承的部分外，不包含任何额外组件。我们稍后会讨论如何使用这两种方式。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig4_HTML.jpg](img/481443_1_En_7_Fig4_HTML.jpg)
*图 7-4：我们的 docker 架构示意图*

使用虚拟机和容器并不是相互排斥的。当你从 GCP、AWS、DigitalOcean 或其他众多公司购买账户时，你购买的并不是一整台机器；对大多数个人和小型公司来说，那样做成本过高。你购买的仍然是一台带有虚拟机的机器，只不过我们将在其上安装的应用程序是一个容器编排器，它允许我们运行带有多个应用程序的 `docker`。此外，每个容器都可以定义内存和 CPU 的使用量，并为每个容器分配磁盘空间，这样你可以防止一个应用程序占用所有资源。另一个巨大的好处是，容器是包含操作系统信息和应用程序代码的独立镜像；如果你因为负载、地区甚至测试目的需要更多容器，这使得启动它们变得非常容易和快速。这种结构为我们提供了部署和应用程序方面的灵活性，而无需花费巨资。

图 7-5 展示了一个在完整机器上部署多个虚拟机的典型示意图。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig5_HTML.jpg](img/481443_1_En_7_Fig5_HTML.jpg)
*图 7-5：部署到带有多台虚拟机和容器的机器上的示意图*

如果我不提及所有这一切的一个反面观点，我会觉得有所疏漏。请记住，每增加一个层，你就会增加该层的资源使用量。一个运行在 `docker` 上、虚拟机上和完整机器上的应用程序，显然比直接运行在完整机器上的应用程序，能使用的 CPU、RAM 和磁盘空间更少。有些人因此更喜欢直接部署到虚拟机上，尤其是当他们只需要控制一个或几个应用程序时。

我确信十年后我们仍然会有 `docker`，但同时也会出现其他获得广泛应用的选择。服务端应用程序开发自诞生以来，就是一个为了优化、安全和成本而快速变化的系统。而这正是容器和沙盒环境所帮助实现的；它们通过更严密的安全性和出色的性能来降低成本。

## Docker 层

`docker` 的威力部分在于你不需要为每个服务都配备独立的虚拟机，另一部分在于其分层的概念。看之前的图；我们展示了每个 `docker` 容器可以包含一个底层操作系统。实际上，每个 `docker` 容器可以包含许多项目，并且在编写微服务时，你的容器通常都包含共同的部分。它们可能获取相同的证书或任何自定义内容。这些层以镜像的形式存在，你可以自己创建，也可以从 `docker.com` 的仓库或你自己的仓库中拉取。Gitlab、Google 等都提供可以使用的私有镜像仓库。

虽然公共仓库上的镜像，特别是经过认证的那些，如果你有资源审查的话是相当安全的，但我建议维护自己的基础镜像仓库，这些镜像从镜像的源代码构建（并经过审查），以确保镜像永远不会在你不知情的情况下被更改。由于它们是公共镜像，有人可能无意或有意地推送恶意漏洞。通常，你只会根据应用程序的语言和类型（Web、批处理、后端等）来定制你的基础镜像。你可以让安全或 SRE 团队先审查这些镜像。我也见过镜像被更改并以相同的版本号推送；因此，镜像本质上是在你完全不知情的情况下改变了。

你的层可以简单到一个 Ubuntu OS 或一个精简的 Ubuntu OS。但最常见的是，我们为我们正在创建的应用程序设置层，这些层包括操作系统以及编译和运行应用程序所需的所有工具。例如，`rust-lang` 维护着多个 docker 镜像，它们基于从 `slim` 到使用 `buildpack-deps`（包含各种构建依赖项）的不同基础镜像。

让我们看看其中一个是什么样子。在代码清单 7-1 中，我有一个用于创建带有 rust 的 debian 镜像的 dockerfile，即 `rust:1.37` 镜像。

*   ① 此 dockerfile 的基础镜像。
*   ② 设置我们用于构建 rust 应用程序的 `rustup` 和 `cargo` 所需的环境变量。
*   ③ 设置 rust 语言的 URL 并获取 rust 语言和工具链的归档文件。
*   ④ 初始化 `rustup`，这将允许我们使用 `cargo` 运行或创建发布版本。

```dockerfile
FROM buildpack-deps:buster ①
ENV RUSTUP_HOME=/usr/local/rustup \ ②
CARGO_HOME=/usr/local/cargo \
PATH=/usr/local/cargo/bin:$PATH \
RUST_VERSION=1.37.0
RUN set -eux; \
dpkgArch="$(dpkg --print-architecture)"; \
case "${dpkgArch##*-}" in \
amd64) rustArch='x86_64-unknown-linux-gnu'; rustupSha256='a46fe...c9076' ;; \
armhf) rustArch='armv7-unknown-linux-gnueabihf'; rustupSha256='6af5a...caea1' ;; \
arm64) rustArch='aarch64-unknown-linux-gnu'; rustupSha256='51862...77a1b' ;; \
i386) rustArch='i686-unknown-linux-gnu'; rustupSha256='91456c...182be' ;; \
*) echo >&2 "unsupported architecture: ${dpkgArch}"; exit 1 ;; \
esac; \
url="https://static.rust-lang.org/rustup/archive/1.18.3/${rustArch}/rustup-init"; \ ③
wget "$url"; \
echo "${rustupSha256} *rustup-init" | sha256sum -c -; \
chmod +x rustup-init; \
./rustup-init -y --no-modify-path --default-toolchain $RUST_VERSION; \ ④
rm rustup-init; \
chmod -R a+w $RUSTUP_HOME $CARGO_HOME; \
rustup --version; \
cargo --version; \
rustc --version;
```
*代码清单 7-1：`rust:1.37.0` 的 Dockerfile（为书籍篇幅，我缩写了 SHA 值）*



## Docker 镜像层与 Rust 应用容器化

这不是一个小镜像；其大小为 1.66 GB，这就是为什么我们想要使用分层技术，这样每次我们进行 Rust 构建时，其总文件大小就不会是我们的 Rust 代码加上 1.66 GB。Docker 镜像分层的美妙之处在于，我们只需在文件系统上下载一次镜像，就可以在多个应用程序中重复使用它。

构建任何应用程序时，都有多种镜像可供选择，更不用说 Rust 应用程序了。事实上，你可以从一个标准的 Debian 镜像开始，构建你自己的编译镜像。通常，镜像遵循类似的命名格式；你经常会看到使用`slim`后缀的那个，例如`rust:1.37-slim`。精简版包含了操作系统所需的最基本组件，所以包含了你通常需要的所有东西，但没有其他多余的东西。对于 Rust 来说，要使用它，你需要一个 C++编译器以及一些其他二进制文件。前述 Rust 架构的精简版会获取一个精简的 Debian 实例，并添加我们需要的二进制文件。在清单 7-2 中，我们有了起始的`rust:1.37-slim`镜像。

*   ① 使用 Debian 精简包。

*   ② 安装 Rust 所需的二进制包。

```
FROM debian:stretch-slim ①
ENV RUSTUP_HOME=/usr/local/rustup \
CARGO_HOME=/usr/local/cargo \
PATH=/usr/local/cargo/bin:$PATH \
RUST_VERSION=1.37.0
RUN set -eux; \
apt-get update; \
apt-get install -y --no-install-recommends \ ②
ca-certificates \
gcc \
libc6-dev \
wget \
; \
# ... 其余的 Rust 架构获取步骤
清单 7-2
用于 rust::1.37.0-slim 的 Dockerfile
```

最终生成的镜像大小变为 1.06 GB，为我们节省了大约半 GB 的空间，并且在部署时减少了潜在的攻击面。通常，在创建你自己的 dockerfile 时，你会从一个大镜像开始，然后逐步优化。

你注意到 dockerfile 中已经有一些`RUN`和`ENV`命令了；我们不会深入讲解所有命令，但还有一些你应该知道的命令，以及每当运行一个关键字时会发生什么（如果你注意到在几个 RUN 命令中，他们使用了&&将它们组合成一个，这不仅仅是为了编写干净的脚本）。

在每条命令处，我们都会创建一个不同的镜像，这些镜像可以堆叠起来；这有助于我们在使用缓存时检测是否有任何更改。在上面的清单中，你注意到他们实际上将通常的几个 Linux 命令放在一个`RUN`语句中运行；这样做的原因是为了避免为每一行创建一个单独的镜像。这样，在 RUN 结束时，你就拥有了构建 Rust 应用程序所需的所有额外库。这并不意味着你希望在 dockerfile 中只有一个`RUN`命令，而是要将它们逻辑地分组。

以下是我们将使用的其他几个命令：

*   `COPY` – 此命令将本地目录中的运行形式复制到 Docker 容器中。这是你将代码放入 Docker 的开始方式。

*   `RUN` – 如前所述，此命令在容器内运行命令。

*   `WORKDIR` – 用于设置命令应从哪个目录运行。

*   `ENTRYPOINT` – 这设置了你希望执行命令的目录。

*   `CMD` – 这是在对容器运行`docker run`时要执行的命令。

我们已经在书中使用了`docker run`来运行之前的应用程序，如 emqtt、postgres 等。这将是我们为本地 Docker 测试执行 Rust 微服务的方式。

## 创建我们自己的容器

前面的内容是为了让你对 Docker 的工作原理以及我们试图通过镜像分层实现什么有一个基本的了解。我们将有三个微服务需要添加 Docker 镜像。在此之前，让我们先看看实现我们之前提到的基础镜像的基础知识。为了测试，我们将使用一个基本的 hello world 应用程序，就是当我们输入`cargo new basic`时创建的那个，来创建和测试一个基本的 hello world。

我们知道如何使用`cargo build`构建应用程序；然而，那只是编译应用程序，之后还需要`cargo run`。这不是你在生产环境中想要做的。事实上，在生产环境中，我们还希望之后删除所有源代码，这样万一你的容器被攻破，黑客也无法访问源代码。Cargo 提供了一个额外的标志，允许我们将所有应用程序编译成一个文件，即一个 release 文件。该标志是`--release`；在清单 7-3 中，我们使用`--release`标志来构建我们的基本应用程序。

```
➜ cargo build --release
Compiling basic v0.1.0 (/Users/joseph/Library/Mobile Documents/com~apple~CloudDocs/work/rust-iot/code/ch07/basic)
Finished release [optimized] target(s) in 9.57s
➜ ls -al target/release/basic
-rwxr-xr-x  1 joseph  staff  273360 Sep  2 15:10 target/release/basic
清单 7-3
使用 cargo build --release 构建的输出
```

这里我们有了一个可以运行和创建的 release。那么让我们用学到的知识来创建我们的第一个 dockerfile。在清单 7-4 中，我们有了为这个小型示例应用程序构建的第一个 release。我们用`docker build -t basic_run -f Dockerfile.run .`执行此代码，其中`Dockerfile.run`是该 dockerfile 的名称。

*   ① 使用精简的 Rust 镜像作为基础镜像，这将允许我们编译 Rust。

*   ② 将我们的本地代码复制到容器中。

*   ③ 为容器构建一个 release 版本。

*   ④ 从镜像中删除源代码。

*   ⑤ 在运行`docker run`时执行该 release 版本。

```
#  docker build -t basic_run -f Dockerfile.run . ①
FROM rust:1.37.0-slim ②
COPY ./ ./ ③
RUN cargo build --release ④
RUN rm -rf src ⑤
CMD ["./target/release/basic"]
清单 7-4
构建可执行的基本 Rust 应用程序的 Dockerfile
```

这是一组相当直接的命令；为了更好地理解，让我们看一下在清单 7-5 中运行此命令的输出，并稍作讲解。

*   ① 将 dockerfile 发送到 docker 守护进程进行解析和处理。

*   ② 由于这是我们第一次使用`rust:1.37.0-slim`，它会从 docker hub 拉取该库。

*   ③ 你将看到每个步骤的输出，因为这是我们构建 release 文件时看到的输出。

```
➜ docker build -t basic_run -f Dockerfile.run .
Sending build context to Docker daemon  8.704kB ①
Step 1/5 : FROM rust:1.37.0-slim
1.37.0-slim: Pulling from library/rust ②
1ab2bdfe9778: Pull complete
c4720cf120d0: Pull complete
Digest: sha256:6033d46860ec7793dabf22dde84ef84692f233e25c2e11e67aca39e7d88b3e03
Status: Downloaded newer image for rust:1.37.0-slim
---> 17110364e319
Step 2/5 : COPY ./ ./
---> 6e0fdec3bf73
Step 3/5 : RUN cargo build --release
---> Running in c3c3d608b02e
Compiling basic v0.1.0 (/) ③
Finished release [optimized] target(s) in 1.38s
Removing intermediate container c3c3d608b02e
---> 66cc36d9ebbd
Step 4/5 : RUN rm -rf src
---> Running in 564723612b30
Removing intermediate container 564723612b30
---> d909b7de775d
Step 5/5 : CMD ["./target/release/basic"]
---> Running in 693c925a57ba
Removing intermediate container 693c925a57ba
---> 4a1e0f6396b0
Successfully built 4a1e0f6396b0
Successfully tagged basic_run:latest
清单 7-5
执行 dockerfile 的构建
```

你还会注意到每个层级都有一个镜像标签；正如我们讨论过的，每一步都会创建另一个可以在此基础上构建的层。这最终创建了一个大小为 1.05 GB 的容器。我们也可以使用`docker history <image>`查看镜像的每一条历史记录。


##### Scratch 容器

对我来说，这个 1.05 GB 的文件仍然有点太大，即使对于一个精简版本来说也是如此，而且它包含了许多我们运行时根本不需要的项。由于这是构建了一个 Rust 可执行文件，我们不仅不需要源代码，也不需要 `rustup` 或任何与之相关的东西。此外，我们运行了像 `rm -rf` 这样的命令，使用它们需要一个 shell。对于生产环境，我们真正需要的是一个直接针对底层内核的可执行文件。为此，我们引入两个概念：

*   多阶段构建

*   Scratch 容器

第一个概念，多阶段构建，允许我们在一个 Dockerfile 中拥有多个构建阶段，并且每个阶段在需要时可以访问前一个阶段，但默认情况下，构建产物和任何复制的文件不会出现在后续阶段中。这让你可以创建一个独立的容器，在其中放入运行应用程序可执行文件所需的一切。

第二部分，Scratch 容器，是空白容器。我们之前提到过一点；它们没有底层操作系统；它们仅仅包含你决定复制进去的内容。让我们结合这两个概念来重新设计我们的 Dockerfile；代码清单 7-6 展示了它。

*   ① `FROM` 看起来很相似，但添加了 `as build`，用于命名构建阶段。

*   ② 使用 `--from` 来指定我们要从中复制文件的容器。

```
#  docker build -t basic_scratch -f Dockerfile.scratch . ①
FROM rust:1.37.0-slim as build
COPY ./ ./
RUN cargo build --release
FROM scratch as release ②
COPY --from=build /target/release/basic .
CMD ["/basic"]
代码清单 7-6
构建应用程序然后将其复制到 scratch 容器的 Dockerfile
```

就命令而言，这包含了我们第一个 Dockerfile 中的几乎所有内容。区别在于，它为我们构建了一个最终的容器，我们只能运行和部署其中包含的 `basic` 发布文件。因此，最终镜像只有 2.47 MB 大。从 1 GB 减少到大约 2.5 MB 是一个呈指数级的大小缩减，非常惊人。然而，有一个小陷阱；现在让我们尝试运行创建的应用程序；代码清单 7-7 显示了输出结果。

```
➜ docker run basic
standard_init_linux.go:211: exec user process caused "no such file or directory"
代码清单 7-7
运行基于 scratch 容器的 Dockerfile 的输出
```

这显然不是我们期望的输出。问题在于，虽然运行 Rust 应用程序的发布构建不需要 `rustup` 或 `cargo` 之类的东西，但这并不意味着你什么都不需要。运行和执行 Rust 应用程序需要一些 C 库，这些库在大多数 Linux 系统上都有安装，但在 scratch 容器中，它们并不存在。

***MUSL***

这个问题可以通过使用 `musl` 来解决。`musl` 被设计为一个标准库，用作静态链接库，专门在 Linux 内核上工作。我们可以为构建开启静态链接；然后我们编译应用程序，但针对一个特定的系统，在本例中是 `x86_64-unknown-linux-musl`。当以此系统为目标时，它将添加 `musl` 库并编译以瞄准一个精简的容器。幸运的是，有人已经创建了一个包含所有 `musl` 依赖项和默认目标的容器，所以我们只需更改第一个 `FROM` 和复制命令，因为发布版本将被编译到 `musl` 目标的不同位置。代码清单 7-8 展示了我们修改后的基于 scratch 的 Dockerfile。

*   ① 我们改用了一个不同的、包含 `musl` 库的 Rust 镜像。

*   ② 修改目标复制路径，指向 `musl` 目标目录。

```
#  docker build -t basic_scratch2 -f Dockerfile.scratch2 . ①
FROM ekidd/rust-musl-builder:1.34.2 as build
COPY ./ ./
RUN cargo build --release
FROM scratch as release ②
COPY --from=build /home/rust/src/target/x86_64-unknown-linux-musl/release/basic .
CMD ["/basic"]
代码清单 7-8
构建应用程序并将其复制到 scratch 容器的、可工作的 Dockerfile
```

最终生成的镜像只有 1.93 MB 大，并且这个镜像实际上可以执行了。

***忽略文件***

关于 Docker 的最后一个事项，我想向你介绍一个最终文件：`.dockerignore`。这实际上是一个相当关键的文件。如果你回想一下，当我们复制源代码时，我们复制了目录中的所有内容。这包括 `.git` 子目录、我们的 IntelliJ 或其他 IDE 文件，但也包含了 `target` 目录，该目录在本地可能相当大，甚至在部署时，如果你在创建容器之前先运行测试，它也会很大。这就是 `.dockerignore` 发挥作用的地方，它允许我们在 `COPY` 过程中忽略文件，从而创建更小的中间镜像并执行得更快。代码清单 7-9 展示了我们用于基础应用程序和其他示例的 `.dockerignore` 文件。你可以根据需要复制和修改它。

```
./.gitignore
.git
Dockerfile
README.md
.idea
target
*.iml
代码清单 7-9
我们应用程序的 .dockerignore 文件
```

这是对 Docker 的一个广泛概述；如果你想了解更多，Apress 出版了许多关于 Docker 的书籍，但这应该能为你提供基础知识，以理解我们接下来为实际应用程序构建镜像的步骤。

### 在我们的应用程序中使用 Docker

让我们回到我们的应用程序；我们需要为三个应用程序创建 Docker 文件。每个应用程序都将创建一个我们可以在其中运行、部署和测试的 Docker 镜像。我们将在本章后面自动化这个过程。但首先，我们将创建三个 Dockerfile：

1.  上传服务

2.  MQTT 服务

3.  检索服务

它们中的每一个都有其独特之处；到目前为止我们已经涵盖了基础知识，那么让我们开始编写它们。

## 上传服务

我们将从上传服务开始；这将直接遵循我们刚才回顾的方案。代码清单 7-10 展示了我们用于创建 `upload_svc` 的 Dockerfile。

```
#FROM rust:1.34.0 as build
FROM ekidd/rust-musl-builder:1.34.2 as build
COPY ./ ./
# Fix permissions on source code.
RUN sudo chown -R rust:rust /home/rust
#RUN cargo build --target x86_64-unknown-linux-musl --release
RUN cargo build --release
FROM scratch
COPY --from=build /home/rust/src/target/x86_64-unknown-linux-musl/release/upload_svc .
EXPOSE 3001
CMD ["/upload_svc"]
代码清单 7-10
upload_svc 的 Dockerfile
```

如你所见，这创建了 Dockerfile 和一个可运行的 `upload_svc`。

这里的 `EXPOSE` 实际上并不起作用；它更多是作为文档，告诉用户他们可以连接哪个端口。

如果你回想前面的章节，我们使用了 `clap` 参数库来为我们的应用程序设置参数。在之前创建它时，我们使用了相当多的默认值，但现在我们开始使用其中一个来运行应用程序。特别是，我们将更新 `RETRIEVAL_URL` 以指向我们将在网络中部署的检索服务。代码清单 7-11 展示了用于测试应用程序是否工作的运行命令。

```
docker run -p 3000:3000 \
-e RETRIEVAL_URL="http://localhost:3001" \
--name up_svc --net=iot -d local/upload_svc
代码清单 7-11
运行 upload_svc 的 docker 命令
```

## MQTT 服务

接下来是 MQTT 服务；为此，我们将像之前设置那样进行初步配置，但有两个主要不同点：

1.  Cap’n Proto
2.  SSL 证书

如果你还记得第 5 章，当使用 Cap’n Proto 时，我们也需要安装 `capnproto` C++ 库。这是创建和编译我们的 Cap’n Proto 模式文件所必需的，因此我们需要为应用程序添加这个二进制文件并编译它。同样，因为我们为 MQTT 通信使用了 SSL 证书，我们将引入一个稍有不同的 musl；这个将包含 OpenSSL。在代码清单 7-12 中，我们展示了带有 Cap’n Proto 的 docker 构建。

*   ① 使用带有 OpenSSL 的 `rust-musl-builder`。
*   ② 动态拉取 Cap’n Proto 并在我们的系统中构建它。

```dockerfile
## MUSL with OpenSSL ①
FROM ekidd/rust-musl-builder:1.34.2-openssl11 as build
# Fix permissions on source code.
# Also on where we are installing CAPNP
RUN sudo chown -R rust:rust /home/rust
# need to instapp capnp
# Install capnproto 0.6.1 ②
RUN echo "Intalling Cap'n Proto" && \
cd /tmp && \
CAPN_PROTO_VERSION=0.7.0 && \
curl -O "https://capnproto.org/capnproto-c++-$CAPN_PROTO_VERSION.tar.gz" && \
tar zxf "capnproto-c++-$CAPN_PROTO_VERSION.tar.gz" && \
cd "capnproto-c++-$CAPN_PROTO_VERSION" && \
./configure && \
make -j6 check && \
sudo make install && \
rm -r /tmp/*
# add the source code for the build
COPY ./ ./
RUN cargo build --release
FROM scratch
COPY --from=build /home/rust/src/target/x86_64-unknown-linux-musl/release/mqtt_service .
EXPOSE 8883
CMD ["/mqtt_service"]
```
代码清单 7-12
`mqtt_service` 的 Dockerfile

现在，我们可以通过传入代码清单 7-13 中的 MQ 证书来运行此服务，以执行 MQTT 服务。

```bash
docker run -p 8883:8883 --name mq_svc --net=iot \
-v ~/book_certs:/etc/ssl/certs/ \
-e ROOT_CA="\/etc\/ssl\/certs\/RootIOTRootCA.pem" \
-e CLIENT_KEY="\/etc\/ssl\/certs\/PiDevice.key" \
-e CLIENT_CRT="\/etc\/ssl\/certs\/PiDevice.pem" \
-d mqtt_svc
```
代码清单 7-13
`mqtt_svc` 的 Docker 运行命令

## 检索服务

最后，在代码清单 7-14 中，我们有检索服务；它与 MQTT 服务类似，也使用了 Cap’n Proto，但 SSL 的需求是在数据库端，而不是 MQTT 端。

*   ① 安装编译 Cap’n Proto 所需的文件。

```dockerfile
#FROM ekidd/rust-musl-builder:1.34.2 as build
#FROM clux/muslrust:1.34.2-stable as build
FROM clux/muslrust:stable as build
①RUN apt-get update && apt-get install -y capnproto
COPY ./ ./
RUN cargo build --release
FROM scratch
COPY --from=build /volume/target/x86_64-unknown-linux-musl/release/retrieval_svc.
EXPOSE 3000
CMD ["/retrieval_svc"]
```
代码清单 7-14
`retrieval_svc` 的 Dockerfile

这次我使用了一个稍有不同的 Dockerfile；主要原因是它似乎与数据库配合得更好，而且由于它是 debian 核心，我可以直接通过 `apt-get` 安装 `CapnProto`。但是，为了使其工作，我们不得不进行一处代码更改。`diesel` 要求我们在使用 musl 系统时引入一个 OpenSSL crate。为了使用它，你需要在 `Cargo.toml` 中添加 crate `openssl = "0.10.24"`，并在 `main.rs` 顶部添加 `extern crate openssl;`。然而，正如你在代码清单 7-15 中看到的，这将使应用程序运行良好。

```bash
-e DATABASE_URL="postgres://user:password@localhost:5432/rust-iot-db" \
-e RETRIEVAL_URL="http://localhost:3000" \
-d retrieval_svc
```
代码清单 7-15
检索服务的 Docker 运行命令

现在，我们所有的 Docker 容器都已构建、标记好，并准备好在 Kubernetes 系统中本地使用了。

## 使用 Kubernetes 部署

同时处理几个微服务可能很麻烦，但要规模化地管理整个生态系统几乎是不可能的，尤其是当你需要部署到可能分布在多个不同云环境中的多台虚拟机时。当你考虑到，即使在大服务商之间，不同地域的支持也可能不同，所提供的虚拟机支持和配置也可能各异。这可能迫使你不得不根据部署的地区和平台创建不同的部署脚本。你可能也不想创建部署脚本将你锁定在特定的云服务商，这会使切换服务商的成本高昂得多。而这是 Google 早期遇到的一个问题。这个必须规模化管理的问题，导致了 Kubernetes 的创建和使用，Kubernetes 在希腊语中是“舵手”或“领航员”的意思，这也解释了其舵轮符号的由来。

简单的历史背景，Google 曾创建了一个名为 Borg 的系统来处理应用程序的调度和启动。在 Docker 出现后，他们决定整合相关部分并创建一个系统，该系统已成为跨公司部署和管理大规模应用程序的事实标准。在 2014 年，汲取了从 Borg 和其他系统学到的经验，他们发布了 Kubernetes。

当 Kubernetes 刚起步时，微服务还不像今天这样普遍，但在许多方面，Kubernetes 在提供支持微服务的基础设施方面是超前的。或者，也许正是这种部署微服务的简便方法，导致了其更广泛的使用。

### Kubernetes 工作原理

如果你从未使用过 Kubernetes，我认为至少了解一下其工作原理是重要的。Kubernetes 提供容器编排，以及一种让我们拥有负载均衡器和伸缩能力的全规模系统的方法，而无需了解不同环境中的自定义类型和代码；它是一个强大的抽象层。

## Pod

它是如何实现这一点的？我喜欢从反向思考这些问题。我们的最终目标是部署应用程序来运行。根据上一节内容，我们的应用程序运行在容器中，因此我们需要一个能够部署和管理这些容器的系统。我们将把 Docker 容器存储在 **Pod** 中。一个 Pod 通常包含一个容器，但也可以包含任意数量的关联容器。例如，你可以有一个运行应用程序的容器、另一个运行数据库迁移脚本的容器，以及还有一个为所有传入和传出请求将流量升级到 **https** 的容器。但归根结底，所有这些容器都在同一个 Pod 上。它们共享相同的 **IP** 地址和可能的文件系统。一个 Pod 如图 7-6 所示。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig6_HTML.jpg](img/481443_1_En_7_Fig6_HTML.jpg)

**图 7-6**

展示 Pod 架构的图表

在 Pod 中，容器可以顺序运行，也可以同时运行；我们稍后会讨论这些选项。但重要的是要记住，虽然你可以在一个 Pod 中运行多个容器，但每个 Pod 只有一个唯一的内部派生 **IP** 地址。这意味着 Pod 内的所有容器都可以通过 `localhost` 相互通信。还要记住，虽然我们使用 Docker 容器作为容器机制，但 Kubernetes 也支持替代容器，尽管 **Docker** 仍然是其使用最广泛的容器。Pod 也会被赋予一个唯一的 **ID**。Pod 的目的是执行我们的工作；你将看到的许多其他功能支持我们如何创建它们以及它们的路由。

这里需要记住的重要一点是，虽然一个 Pod 可以运行多个容器，但它并不是为了通过运行同一容器的多个实例来实现水平扩展。换句话说，我们不使用 Pod 中的更多容器来扩展系统，而是使用更多容器来添加更多功能。为了水平扩展，我们添加更多具有相同配置的 Pod。这通过副本（replicas）数量来定义。

Pod 可以是长期运行的也可以是短暂的；虽然它们通常可用数月甚至一年，但其本质决定了它们并非持久的。它们需要处理停机、重启和销毁。事实上，你很少会直接创建一个 Pod。

## Node

你的 Pod 本身将运行在一个 **Node** 中，多个 Pod 全部驻留在一个 Node 上。Node 是运行集群一部分的实际物理或（在大多数情况下）虚拟机硬件。为了水平扩展，你可以添加更多 Node；为了垂直扩展，你可以向现有 Node 添加更多内存和 **CPU**。事实上，稍后当我们设置云服务时，我们将选择所需的 Node 数量和大小。在大多数大规模应用程序中，你将拥有多个 Node，上面运行着任意数量的 Pod。对于具有相同 Pod 多个实例的 Pod 集合，它们可能全部位于一个 Node 上，也可能分布在多个 Node 上。图 7-7 显示了 Node 及其内部的 Pod。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig7_HTML.jpg](img/481443_1_En_7_Fig7_HTML.jpg)

**图 7-7**

展示 Node 架构的图表

Node 不仅仅是一个放置 Pod 的场所；Node 本身必须管理 Pod。有几个进程和应用程序帮助管理 Pod：

1.  `Kubelet` – 在 Node 上运行的后台进程，负责管理 Pod。`Kubelet` 负责创建、销毁和监控所有 Pod 及其容器。
2.  `Container runtime` – 帮助 Node 检索用于创建 Pod 的容器镜像的运行时。可以配置为 `docker`、`rkt` 或其他几种容器类型。
3.  `Proxy` – 代理管理器分配和管理 Node 本身的 **IP** 地址。每个 Node 创建时都有一个特定的 **CIDR** 块，用于确定 Node 可以分配给 Pod 的 **IP** 地址范围。在大多数 **Kubernetes** 管理的系统中，你永远不必自己设置 **CIDR** 块；相反，你管理每个 Node 允许运行的 Pod 数量。按照默认规则，允许的 **IP** 数量是 Pod 数量的两倍。如果你最多有 110 个 Pod，你将获得一个 **/24** 的 **CIDR** 块，允许 256 个地址。原因在于，当你想要部署一组新代码来替换现有代码时，你实际上并不是只更改 Pod。你是创建一个新 Pod；系统验证新 Pod 启动后，再删除旧 Pod。在最坏的情况下，如果你一次性更新所有内容，它将需要两倍于 Pod 数量的 **IP** 地址。
4.  `cAdvisor` – 默认情况下不启用，但可用作监控工具，收集有关容器的数据以帮助确定它们是否正在运行、是否在响应。它监控 Pod 的健康状况和就绪探针，以及许多可配置的因素，以帮助你了解网络状况以及是否存在任何问题。无论你是使用 `cAdvisor` 还是 **Prometheus**（另一个监控工具），你都需要使用一些工具来监控你的基础设施，以便在故障发生时做出反应，并在客户向你吐槽之前修复任何问题。

Node 是你 **Kubernetes** 部署应用程序的核心，但正如我提到的，你可以拥有多个 Node，所以必须有一个位于它们之上的管理机制。

## 控制平面

控制平面是负责调度和管控所有节点的软件集合。每当您需要对 Kubernetes 集群进行更改时，您都会与 Kubernetes 的 `kube-apiserver` 进行交互。它是连接外部与节点之间的主要桥梁，由以下四个核心服务组成：

*   `kube-apiserver`

*   `etcd`

*   `kube-scheduler`

*   `kube-controller-manager`

在图 7-8 中，我们绘制了这种架构的布局图。当与 Kubernetes 交互时，我们会使用一个名为 `kubectl` 的应用程序；该应用程序接收命令并将其发送到 `kube-apiserver` 以执行操作。这些操作范围广泛，从读取 Pod、配置 Pod 到删除 Pod。这是进入系统的主要网关。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig8_HTML.jpg](img/481443_1_En_7_Fig8_HTML.jpg)

图 7-8

展示节点架构的图表

`etcd` 是一个分布式键值存储，具有高弹性、极轻量和快速的特点。它将存储我们所有的配置数据和集群的当前状态。建议备份这些数据，以防部署的集群发生灾难性故障。拥有备份可以减少停机时间。

调度器为每个创建新 Pod 的请求分配一个工作节点。调度器会考虑多种因素，以平衡集群中所有节点的分布。调度器与控制器管理器协同工作。最后，控制器管理器运行控制器。这些是管理 Pod 和节点的进程。它们确保当接收到创建 Pod 的请求时，其会被安排创建、创建我们的命名空间，并确保所有 Pod 都处于启动和运行状态。实际上，这需要完成相当多繁重的工作。

这就是 Kubernetes 系统的基本架构。这也引出了一些人们对 Kubernetes 持有的缺点。假设您只想部署一个应用程序。为管理一个应用程序（特别是如果您只有一个应用程序实例）就需要做大量工作并管理多个服务。此外，当您从提供商处购买集群时，请意识到您购买的部分 CPU/内存将用于运行 Kubernetes 集群本身，因此您的应用程序本身并未完全拥有您所购买的全部计算能力。因此，您需要为这个额外的编排层支付更多费用。

一般来说，在微服务架构中，我认为这些问题并不算大，并且在大多数情况下，使用容器化编排环境的利大于弊。现在，让我们运用这些概念，将我们的应用程序部署到 Kubernetes。

## 部署到 Kubernetes

我们将介绍如何部署到外部托管的 Kubernetes 实例，但现在，我们将在本地 Kubernetes 上进行测试。我们有多种选择，包括 Minikube，但最简单的方法是直接使用与 Docker 捆绑的 Kubernetes。让我们首先确保您已启用它。在您正在运行的 Docker 图标上，点击“preferences”（首选项），然后点击“Kubernetes”。您应该看到 Kubernetes 已启用并成功运行，如图 7-9 所示。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig9_HTML.jpg](img/481443_1_En_7_Fig9_HTML.jpg)

图 7-9

Docker 控制界面上的 Kubernetes 选项卡

如果未启用，请启用它；如果已启用但未运行，请尝试重启 Docker 或您的计算机——这固然是一个非常通用的解决方案，但从书本角度来看是最简单的调试方法。

虽然我们将在此设置 Kubernetes 来运行，但请注意，在本地测试时，针对本地运行的 Docker 镜像进行测试仍然要容易得多。这样开销更小，也更容易替换。您确实需要保留 Kubernetes 来测试您部署的基础设施以及 Pod 之间可能需要测试的任何其他通信。

既然我们已经设置好了 Kubernetes，让我们开始使用它。

### Kubectl

开始与 Kubernetes 交互的最简单方式是通过命令行工具 `kubectl`，它是 Kube Control 的缩写（发音如此，有时也读作 kube cuttle）。`kubectl` 使用存储在 `~/.kube` 目录中的证书来访问各种集群。让我们首先下载并安装 Kubernetes。在清单 7-16 中，提供了 OSX 的安装方法。

```
➜ brew install kubernetes-cli
清单 7-16
在 OSX 上安装 kubectl
```

在清单 7-17 中是 Linux 的安装步骤。

```
➜ curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
➜ chmod +x ./kubectl
➜ sudo mv ./kubectl /usr/local/bin/kubectl
清单 7-17
在 Linux 上安装 kubectl
```

现在我们已经安装了 `kubectl`，您可以运行 `kubectl version`；请确保它已正确安装并且您拥有最新版本。同时，让我们确保 `kubectl` 指向我们的桌面。在清单 7-18 中，我们将检索 `~/.kube/config` 中配置的所有上下文；如果这是您第一次使用此应用程序，您可能只有一个。

```
➜ kubectl config get-contexts
CURRENT   NAME                 CLUSTER          AUTHINFO        NAMESPACE
*         docker-for-desktop   docker-desktop   docker-desktop
清单 7-18
为 dockerfile 执行构建
```

名称可能显示为 `docker-desktop` 或 `docker-for-desktop`；两者相同，都是您 Docker 的 Kubernetes 实例。如果您以前使用过 Kubernetes，您可能有其他列表；`*` 表示当前系统指向的实例。现在，它应该指向 `docker-for-desktop`；如果不是，请使用命令 `kubectl config use-context docker-for-desktop` 将其指向 Docker Kubernetes 上下文。我们将使用 `kubectl` 来启动和创建文件。

### Kubernetes 配置

现在我们手头有了工具，也具备了理解 Kubernetes 的背景知识，并且已经启动了本地集群。让我们开始部署到集群。在本节中，我们将以 `upload_svc` 为例，以多种不同的方式将其部署到集群。这将作为背景知识，并帮助我们学习如何设计系统。目前，我们将使用较小的示例；在下一节中，当我们使用 Helm 时，我们将深入探讨完整的代码集及示例。Kubernetes 配置文件是 YAML 文件，我们在其中指定服务所需的内容；Kubernetes 控制平面随后可以解析 YAML 来设置我们的控制器、服务等。

虽然我们将介绍 Kubernetes 的几种不同 `kind`，但这并非所有可用的类型，也并非每种类型的所有选项。我们将只介绍配置应用程序所需的内容以及再多一点的内容。


## 命名空间

首先需要理解的是命名空间的概念。在部署微服务时，你很可能需要部署多个服务（就像我们的应用程序一样）。但所有这些微服务都与部署到一个特定应用程序或部分相关。同时，你可能还需要部署包含多个微服务的多个应用程序。

实现这一点的一种方法是，将包含多个微服务的不同应用程序部署到它们自己的集群上。实际上，这种方案在关注点分离、安全性和管理方面有不少优势。如果需要对某个集群执行重大操作，只会影响到一个应用程序。此外，分配内存、CPU 限制等也更容易。

话虽如此，这种情况也可能很快、很容易变得麻烦。原本只需升级一个集群，现在可能要升级五个。而且，根据应用程序的规模，成本可能会高出不少。原本适合一个中等规模集群的资源，现在要分到五个较小的集群上。另外，如果集群之间需要通信，如果没有良好的服务网格，这可能会变得更加困难。

提供这种隔离的另一种方式是命名空间。一个集群上可以有多个命名空间，这允许你将多个微服务放在一个命名空间中，并且一个集群上可以有多个命名空间。还可以按命名空间控制内存和 CPU。我们的应用程序将只使用一个命名空间。

让我们创建一个 `iot` 命名空间；在清单 7-19 中，我们创建了 `iot` 命名空间。

```
➜ kubectl create ns iot
namespace/iot created
清单 7-19
创建 iot 命名空间
```

现在命名空间已经创建，我们可以在使用 `kubectl` 命令时开始使用它；从现在起，对于任何想要应用到该命名空间的命令，我们将使用 `kubectl -n iot <command>` 格式；试试 `kubectl -n iot get pods`；它应该返回空，因为我们还没有创建任何 Pod（这些就是我们之前讨论过的相同的 Pod）。为简洁起见，每当我处理一个应用程序时，我会为 `kubectl` 命令创建一个别名，通常是 `k`；对于 `kubectl -n iot` 命令，我会使用 `ki`。因此，从这里开始，所有使用 `ki` 的示例都指的是针对 `iot` 命名空间的 `kubectl` 命令。

## 控制器

我们已经设置好了命名空间，但 Pod 里还没有任何东西。如果你还记得我之前说的，我们实际上不会自己创建 Pod；我们使用控制器来创建 Pod 并管理 Pod 本身。我们将通过两种方式创建 Pod：`Deployment`（部署）或 `StatefulSet`（有状态集）。一般来说，`Deployment` 用于无状态应用程序，而 `StatefulSet` 用于需要状态或需要特定名称和顺序的 Pod 的应用程序。

### Deployment

让我们从最简单的 Pod 部署类型开始，即 `Deployment` 类型。对于这些示例，我们将使用 `upload_svc` 并测试部署它的各种方法，访问健康检查端点以检查并证明它已启动并正在运行。让我们创建一个能创建无状态 Pod 的部署。我们将使用我们创建的 `local/upload_svc` 镜像，并需要定义我们暴露的 Web 端口。在清单 7-20 中，我们列出了部署的规格；我们将逐行讲解其中重要的部分。

*   ① 这是我们使用的 API 版本；它会根据我们使用的 Kubernetes 配置类型而有所不同。
*   ② `kind` 告诉我们正在创建的 Kubernetes 配置类型。由于这是一个 Deployment，所以这里是 `Deployment`。
*   ③ `metadata` 允许我们附加标签或注解，以唯一标识此配置文件。
*   ④ `matchLabels` 用于匹配配置的部署。我们可以在配置内部进行匹配，也可以将其匹配到需要引用此部署的其他服务。
*   ⑤ `replicas` 告诉我们想要创建多少个 Pod；记住这不是 Pod 本身，只是关于如何创建 Pod 的指令。
*   ⑥ 这里的标签需要与你在第 4 点中写的 `.spec.selector.matchLabels` 相匹配。
*   ⑦ 这是容器，是应用程序定义和部署的核心。每个容器只能有一个镜像，尽管我们可以有 init 容器来准备环境。
*   ⑧ 这是镜像的名称及其版本，格式为 `image:version`。由于我们之前没有指定版本，所以我们使用 `latest`。这对于开发来说通常没问题，但对于生产环境，你会希望指定一个特定版本。
*   ⑨ 这是定义何时拉取镜像；默认是 `IfNotPresent`；对我们来说，我们需要 `Never`，因为我们使用的是本地 Docker，没有地方可以拉取。如果你希望它总是拉取（生产环境中经常如此），可以将其设置为 `Always`。
*   ⑩ 暴露给 Kubernetes 网络的端口。这应该是我们在 Docker 镜像代码中使用的相同端口。

```
apiVersion: apps/v1 ①
kind: Deployment ②
metadata:
  name: upload-dep-basic ③
  namespace: iot
spec:
  selector:
    matchLabels: ④
      app: upload-service # 必须匹配 .spec.template.metadata.labels
  replicas: 1 ⑤
  template:
    metadata:
      labels: ⑥
        app: upload-service # 必须匹配 .spec.selector.matchLabels
    spec:
      terminationGracePeriodSeconds: 10
      containers: ⑦
      - name: upload-service
        image: local/upload_svc:latest ⑧
        # Docker Desktop 需要此项
        # https://github.com/kubernetes/kubernetes/issues/1293#issuecomment-357326426
        imagePullPolicy: Never ⑨
        ports:
        - containerPort: 3001 ➉
          name: web
清单 7-20
创建 iot 命名空间
```

这是我们基本的部署配置；在清单 7-21 中，我们将应用此部署，这将部署 Pod。我们使用 `ki apply -f <YAML_FILE>` 来应用此部署。然后，你可以使用我们之前运行的命令 `ki get pods` 来查找我们命名空间中的所有 Pod。



## 部署与存储

```
ki apply -f basic_deploy.yaml ①
deployment.apps/upload-dep-basic created
➜ ki get pods                               ②
NAME                            READY     STATUS             RESTARTS   AGE
upload-dep-basic-8bb5f7cdf-ttcts  0/1       ContainerCreating  0          3s
➜ ki get pods                                 ③
NAME                               READY     STATUS    RESTARTS   AGE
upload-dep-basic-8bb5f7cdf-ttcts   1/1       Running   0          5s
代码清单 7-21
部署我们的基础 Deployment（basic_deploy.yaml），并检查 Pod 是否已创建
```

总结一下，创建过程相当直接，但之后我们需要检查 Pod。你会注意到创建 Pod 并让它们准备好接受访问确实需要几秒钟。同时请注意，Pod 的名称是我们定义的 `metadata.name`，后面跟着一个随机 GUID。GUID 的第一部分是为创建的 deployment 生成的，而第二组是为 Pod 随机生成的。如果一个 Pod 对你来说不够，我们可以创建多个 Pod；回到你的 YAML 文件，将 `replicas` 行设置为 2（`replicas: 2`），然后重新部署 Pod 配置：`ki apply -f basic_deploy.yaml`；你会注意到它会启动另一个 Pod，并且你应该能看到两个 Pod 被列出，如代码清单 7-22 所示。

```
ki get pods
NAME                          READY     STATUS    RESTARTS   AGE
upload-dep-6d989454d9-2p77f   1/1       Running   0          37m
upload-dep-6d989454d9-mt6bk   1/1       Running   0          37m
代码清单 7-22
为应用程序部署两个 Pod
```

副本（replicas）是我们根据需要水平扩展系统的一部分方式，并有助于提高应用程序的吞吐量。

现在回想一下我之前说过的话；我们并没有直接创建 Pod；我们创建了一个 deployment，由它来控制 Pod 的创建。那么，如果我们删除 Pod 会发生什么？在代码清单 7-23 中，我们用命令 `kubectl delete pod <pod_name>` 删除了 Pod，然后紧接着，我们重新查询所有 Pod。

```
➜ ki delete pod upload-dep-basic-8bb5f7cdf-ttcts
pod "upload-dep-basic-8bb5f7cdf-ttcts" deleted
➜ ki get pods
NAME                               READY     STATUS    RESTARTS   AGE
upload-dep-basic-8bb5f7cdf-wmbfv   1/1       Running   0          15s
代码清单 7-23
删除 Pod，然后重新查询所有 Pod
```

如你所见，从 ID 可以看出，我们之前的 Pod 已被删除，但 Pod 随即被重新创建。这是因为控制器仍然存活。当你查询 `kubectl get deployment` 时可以看到这个控制器，如代码清单 7-24 所示。

```
ki get deployment
NAME               READY     UP-TO-DATE   AVAILABLE   AGE
upload-dep-basic   1/1       1            1           117m
代码清单 7-24
查询所有 deployment
```

这给了我们基础的 deployment。你会注意到 `get` 命令是重复的；它们后面总是跟着我们要获取的资源类型。对于我们涵盖的所有不同 `kind`，你都可以使用相同的模式。现在让我们尝试真正删除这个 deployment；我们将使用与删除 Pod 类似的命令。一旦删除 deployment，它也应该删除该 deployment 的所有 Pod；在代码清单 7-25 中，我们将删除 `upload-dep-basic`。

```
➜ ki delete deployment upload-dep-basic
deployment.extensions "upload-dep-basic" deleted
➜ ki get pods
NAME                               READY     STATUS        RESTARTS   AGE
upload-dep-basic-8bb5f7cdf-wmbfv   1/1       Terminating   0          7m6s
➜ ki get pods
No resources found.
代码清单 7-25
删除 upload-dep-basic deployment
```

如你所见，删除成功，Pod 将开始终止并运行其关闭序列，以删除容器和相应的 Pod。

### 持久卷

如果你还记得我们关于 Pod 的讨论，它们有自己附加到 Pod 的文件系统。对于 docker 镜像定义的任何内容来说，这个文件系统已经足够大了。但如果你还记得 `upload-svc`，它正在下载文件并需要存储。更重要的是，要认识到在 Pod 删除之间，默认情况下文件不会持久化。Pod 上存在的任何内容都将被删除。我们需要的是一种有保证的存储机制，它也可以在 Pod 创建和删除之间持久化。

为了做到这一点，我们将使用持久卷和持久卷声明；这两者将携手合作，建立一种可以持续超出 Pod 生命周期的永久性存储。持久卷是存储的声明，将与它所托管的 kube 系统交互。其创建顺序如图 7-10 所示。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig10_HTML.jpg](img/481443_1_En_7_Fig10_HTML.jpg)

图 7-10
从 Pod 到文件系统的图示流程

在某些系统中，你必须先创建它，然后将存储分配给持久卷；而在其他系统中，它会在幕后工作。根据底层宿主虚拟机的文件系统类型，这也可以绑定到不同类型的文件系统，因为最终你写入的是那个文件系统。在代码清单 7-26 中，我们将定义并创建我们的 PersistentVolume。

*   ① 将此定义为 PersistentVolume。
*   ② 定义它允许存储的最大容量；为了开发目的，我们将保持这个值较低。
*   ③ 定义在文件系统上的位置；我使用 /tmp 存储是因为目前希望它是临时的。

```
apiVersion: v1
kind: PersistentVolume ①
metadata:
name: upload-iot-volume
namespace: iot
spec:
capacity:
storage: 1Gi ②
volumeMode: Filesystem
accessModes:
- ReadWriteOnce
storageClassName: manual
hostPath:
path: /tmp/iot/download ③
代码清单 7-26
创建 PersistentVolume，文件 pvc.yaml
```

你可以通过输入 `ki apply -f pvc.yaml` 来部署这个。如果成功，你应该会看到输出标记它已绑定，如代码清单 7-27 所示。

```
➜ ki get pvc
NAME                    STATUS    VOLUME            CAPACITY  ACCESS MODESSTORAGECLASS   AGE
upload-iot-volume-claim   Bound     upload-iot-volume  1Gi      RWO            manual         3s
代码清单 7-27
PersistentVolume 成功绑定
```

持久卷创建卷的同时，代码清单 7-28 中的持久卷声明声明了存储的需求。这并不一定意味着存在一个卷，而是声明需要被绑定，并且其状态必须是 "bound"。可以这样理解它：与像 promise 这样的异步过程相同。你有一个对底层文件系统的声明（claim），它最终会确保该项被绑定到一个持久卷文件系统。

*   ① 将此定义为 PersistentVolumeClaim。
*   ② 当我们在 `deployment` 中定义此声明时，我们将使用此名称作为引用。

```
apiVersion: v1
kind: PersistentVolumeClaim ①
metadata:
name: upload-iot-volume-claim ②
namespace: iot
spec:
accessModes:
- ReadWriteOnce
volumeMode: Filesystem
resources:
requests:
storage: 1Gi
storageClassName: manual
代码清单 7-28
创建 PersistentVolumeClaim
```

一旦声明被绑定，你将获得类似于代码清单 7-29 的输出。

```
➜ ki get pv
NAME               CAPACITY   ACCESS MODES  RECLAIM POLICY   STATUS    CLAIM                     STORAGECLASS   REASON    AGE
upload-iot-volume  1Gi        RWO            Retain          Bound     iot/upload-iot-volume-claim   manual                   8s
代码清单 7-29
PersistentVolumeClaim 成功绑定
```



让我们为部署使用持久卷。我们在`spec`的`containers`层级添加对刚刚创建的 PVC 的引用。在清单 7-30 中，我们将`upload-iot-volume-claim`添加到`pvc-data`。您需要删除部署并重新创建它，才能使卷生效并被附加。

有许多类似`replicas`的设置或其他您可以调整并重新部署；而其他更显著的设置则需要您删除部署并重新创建部署。Kubernetes 网站上的文档可以更详细地介绍这些我们未涵盖的内容。

```
volumes:
- name: pvc-data
persistentVolumeClaim:
claimName: upload-iot-volume-claim
清单 7-30
在部署中引用 PersistentVolumeClaim
```

应将此代码插入到我们之前创建的`deployment`末尾，与`- name: upload-service`处于同一层级。部署后，如果想查看卷是否已附加，我们可以使用另一个`kubectl`命令来更详细地查看 Pod。`describe`命令将显示有关容器的信息，包括部署的镜像、其 ID、IP、分配的端口以及附加的卷。在清单 7-31 中，我运行了该命令，但为了简洁起见，我只显示了卷部分，因为这是我们当前感兴趣的。

```
ki describe pod upload-dep-6d989454d9-2p77f
Name:               upload-dep-6d989454d9-2p77f
Namespace:          iot
...
Volumes:
pvc-data:
Type:       PersistentVolumeClaim (a reference to a PersistentVolumeClaim in the same namespace)
ClaimName:  upload-iot-volume-claim
ReadOnly:   false
default-token-qp2m5:
Type:        Secret (a volume populated by a Secret)
SecretName:  default-token-qp2m5
Optional:    false
...
清单 7-31
对部署创建的 Pod 运行 describe 命令
```

现在我们拥有了持久卷、声明（claim）以及附加到 Pod 的 PVC。字段有几种不同的排列组合方式，但我想最后再讲一点。那就是设置`accessMode`的地方；我们将其设置为`ReadWriteOnce`。此设置有三个默认支持的选项，我们需要正确设置它们以准确标识我们的意图。让我们在表 7-1 中看看这些选项及其含义。

就我们的情况而言，如果我们需要拥有多个 Pod，则需要`ReadWriteMany`，并且考虑到`upload_svc`的功能，它将需要多个 Pod。这可能会变得困难，因为许多云提供商的磁盘类型不支持`ReadWriteMany`，例如，Google 的`GCEPersistentDisk`就不支持。您可以在此处找到完整的列表：[`https://kubernetes.io/docs/concepts/storage/persistent-volumes/`](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)。我们真正需要做的是为为部署创建的每个 Pod 拥有一个`PersistentVolumeClaim`；不过，使用部署（Deployments）我们无法轻易编码实现这一点。然而，当我们使用`StatefulSet`时，我们将能够做到这一点。

### StatefulSet

`StatefulSet`是我们接下来要研究的类型；与通常应保持无状态的部署不同，`StatefulSet`用于我们需要维护状态或顺序的部署。状态是存储应用程序所需数据或由应用程序持久化的能力。这可以适用于我们的上传服务，或者如果您想部署一个需要将数据存储在可持久化并在 Pod 重启后仍然存在的区域的数据库。

Pod 创建的顺序以及该顺序的标识对于`StatefulSet`更为重要。以前我们创建部署时，Pod 名称后都包含随机数字；使用`StatefulSet`，情况将有所不同；它们将在部署后创建顺序编号。这意味着，如果您部署的是`mongo`，您将知道以`-0`结尾的是主节点，而任何不以`-0`结尾的则是辅助节点。然后，您可以根据 Pod 的名称设置容器变量。这一切对于完全顺序的系统都运行良好。

在清单 7-32 中，我们正在为`upload_svc`创建`StatefulSet`。您会注意到它看起来与我们之前创建的`Deployment`类型非常相似，并且在很大程度上，它们确实共享相当多的属性。

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
##  Cannot use _ has to be just a dash
name: upload-ss
namespace: iot
spec:
selector:
matchLabels:
app: upload-service-ss # has to match .spec.template.metadata.labels
serviceName: "upload-svc"
replicas: 2 # by default is 1
template:
metadata:
labels:
app: upload-service-ss # has to match .spec.selector.matchLabels
spec:
terminationGracePeriodSeconds: 10
containers:
- name: upload-service
image: local/upload_svc:latest
# Needed for the docker for desktop use
# https://github.com/kubernetes/kubernetes/issues/1293#issuecomment-357326426
imagePullPolicy: Never
ports:
- containerPort: 3001
name: web
清单 7-32
为 upload_svc 创建 StatefulSet
```

这将创建一个包含两个 Pod 的`StatefulSet`；就像我们的部署一样，让我们看看它是什么样子。在清单 7-33 中，我们将再次运行`get pods`。

```
➜ ki get pods
NAME                          READY     STATUS    RESTARTS   AGE
upload-ss-0                   1/1       Running   0          60s
upload-ss-1                   1/1       Running   0          56s
清单 7-33
为我们的 StatefulSet 运行 get pods
```

名称是顺序的，正如我所承诺的。现在，按照设计的`statefulset.yaml`，我们仍然面临和之前一样的问题，即没有为其配置卷。我们将添加一个`StatefulSet`特有的部分，即`volumeClaimTemplate`，这样就不必自己创建 PVC 然后附加到 Pod 中，它将为每个部署的 Pod 动态创建一个 pvc。在清单 7-34 中，我们在容器的 template 之后定义了`spec.volumeClaimTemplate`。让我们将其添加到我们的代码中并重新部署`StatefulSet`；您可以像之前部署那样简单地重新部署`ki apply -f statefulset.yaml`；它使用标签中的名称来标识 StatefulSet。

```
volumeMounts:
- name: upload
mountPath: /tmp/iot/download
# Creates a new PVC for each one
# Scaling them or deleting a SS wont delete the volumes by default thy are created
volumeClaimTemplates:
- metadata:
name: upload
spec:
accessModes: [ "ReadWriteOnce" ]
resources:
requests:
storage: 1Gi
清单 7-34
StatefulSet 的 volumeClaimTemplate，位于 statefulset.yaml 中
```

如果我们现在检查持久卷声明，将会看到另外两个条目。在清单 7-35 中，我们重新获取 pvc。

```
➜ ki get pvc
NAME              STATUS  VOLUME                               CAPACITY  ACCESS MODESSTORAGECLASS   AGE
upload-upload-ss-0  Bound   pvc-7f403104-d27a-11e9-aec3-025000000001  1Gi       RWO            hostpath       6m4s
upload-upload-ss-1  Bound   pvc-81a041c4-d27a-11e9-aec3-025000000001  1Gi       RWO            hostpath        6m
清单 7-35
为我们的 PersistentVolumeClaims 运行 get pvc
```

现在我们有了额外的 pvc 供每个额外的 Pod 使用。需要记住的一点是，如果您决定稍后删除`statefulset`，您将需要手动删除创建的`pvc`。

### 访问部署和有状态集



现在你可能会问，我们该如何访问这个容器组呢？就目前设置而言，没有直接的方式；容器组独自运行，在当前配置下，没有你可以控制的、通往该容器组的路由。但这并不妨碍我们对其进行测试，测试这个单独的容器组。我们可以使用 Kubernetes API 将本地的一个端口转发到特定容器组上的一个端口（无论是在本地 Kubernetes 集群还是在云端）。我们使用 `port-forward` 命令将流量从本地端口转发到容器组上的远程端口。在清单 7-36 中，我们转发到 Kubernetes 端口，然后使用 curl 访问该端口。（注意：这是在两个独立的终端窗口中完成的，因为 `port-forward` 命令是阻塞式的。）

*   ① 这里我们执行端口转发，你可以看到每次有连接进入。
*   ② 像在 localhost 上一样，向该端口发起调用。

```
ki port-forward upload-dep-basic-8bb5f7cdf-c9482 4000:3001 ①
Forwarding from 127.0.0.1:4000 -> 3001
Forwarding from [::1]:4000 -> 3001
Handling connection for 4000
➜ http http://localhost:4000/api/healthz ②
HTTP/1.1 200 OK
Content-Length: 2
Content-Type: text/plain
Date: Sun, 08 Sep 2019 17:41:52 GMT
OK
清单 7-36
使用端口转发访问容器组
```

这使我们能够测试已部署的容器组，确保它们正常工作、按预期运行。但显然，我们仍然无法从外部网络访问它们。事实上，当我们有多个容器组时，我们如何知道该访问哪一个呢？这种方法一次只能针对一个容器组，这对于调试或测试目的很有用。通常在测试本地应用程序时，如果实例需要与开发或测试环境中的服务交互，我会使用端口转发。

## 日志记录

我们还可以查看各个容器组上生成的日志。在前面的 `StatefulSet` 示例中，有一个容器组名为 `upload-upload-ss-1`；你可以运行 `ki logs upload-upload-ss-1`，或者如果你想让日志持续输出，可以运行 `ki logs -f upload-upload-ss-1`。我们经常使用此命令进行监控和故障排除。你也可以在生产系统上执行此操作，但在生产环境中，你通常会有像 Splunk 这样的日志聚合器。

## 服务

使用 `port-forward` 进行测试很好，但它并不是我们向外部世界暴露应用程序的方式。事实上，目前甚至没有一种方式可以让容器组本身相互通信，因为分配给它们的 IP 地址在容器组创建时可能会改变，并且只是内部 IP。我们需要能够从外部网络以及在容器组之间内部访问这些容器组。为此，我们使用 `Service` 这种资源类型。

当我们定义一个服务时，我们会定义选择器（selectors），这些选择器与我们通过部署（deployments）和 `StatefulSets` 创建的容器组的选择器相匹配。服务使用 `kube-proxy` 将流量路由到正确的容器组。每次创建服务时，Kubernetes 控制平面都会在本地节点上创建一个随机端口；这就是代理端口。任何连接到该端口的流量都可以被发送到服务后端。最终，这使我们能够通过服务定义开辟一条通往容器组的途径。

默认情况下，它们实现这一点所使用的机制是轮询调度（round robin），但实际上有各种模式和多种方式可以设置路由。对于本书，我们将采用最基本的方式（轮询调度）；如果你想了解更多关于网络可能性的信息，可以阅读 Kubernetes 文档 [`https://kubernetes.io/docs/concepts/services-networking/`](https://kubernetes.io/docs/concepts/services-networking/)。

现在，让我们简单介绍两种可以创建的服务类型：集群 IP（Cluster IP）和节点端口（NodePort）；这两个示例都将使用 `Service` 种类；它们只会在实现的类型和选项上有所不同。

### 集群 IP

我们要看的第一种类型是集群 IP。集群 IP 的主要目标是为微服务在内部暴露服务路由。如果你需要让你的容器组与另一个微服务通信，你可以使用集群 IP 在内部路由该流量，同时保持负载均衡且不将其暴露到外部。在清单 7-37 中，我们创建了一个集群 IP 来附加到我们的 `StatefulSet`。

*   ① 我们将流量转发到的端口。
*   ② 与我们在 `StatefulSet` 中定义的 `spec.selector.matchLabels` 相匹配的选择器。

```
apiVersion: v1
kind: Service
metadata:
name: upload-svc-service
namespace: iot
labels:
app: upload_service
spec:
ports:
# 需要与部署/SS 上运行的端口一致
- port: 3001 ①
name: web
# 创建一个没有实际 IP 地址的集群 IP
## 无头服务
#clusterIP: None
selector:
app: upload-service-ss ②
清单 7-37
使用端口转发访问容器组
```

关于选择器，在我们的示例中只使用了一个；如果你有多个选择器标签，你需要匹配所有这些标签。这在一个大型系统中当然允许我们更精确地定位。

一旦创建，就生成了具有动态 IP 地址的服务 `upload-svc-service`；你可以在清单 7-38 中看到这个结果。

```
➜ ki get svc
NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
upload-svc-service   ClusterIP   10.108.90.207           3001/TCP   3s
清单 7-38
部署了带有 ClusterIP 的服务
```

现在，对于服务访问另一个服务来说，IP 地址帮助不大；因为如果你删除了该服务，就会分配一个新的 IP 地址，而你可能不想因为 IP 地址的改变而重新部署其他应用程序。我们也可以在内部通过一个本地 DNS 名称访问这个服务。对于每个服务，`kube-dns` 会创建一个 DNS A 记录名称，格式为 `<服务名称>.<命名空间>.svc.cluster.local`。如果你想在内部使用更标准的域名，可以运行一个自定义的 DNS 服务器，但这通常不是必需的。在我们的示例中，要访问该服务，你会使用地址 `upload-svc-service.iot.svc.cluster.local:3001`。



这是供内部访问使用的；不过，我们仍然可以对此使用端口转发来测试我们的服务访问。端口转发将采用 `svc/<服务名称>` 的形式；在我们的示例中，您会调用 `ki port-forward svc/upload-svc-service 3001:3001`。在本地尝试一下，并使用我们之前使用的相同调用。

## 无头服务

我想提及的另一个概念是无头服务。无头服务是一种不暴露 IP 地址且不使用轮询机制的服务。其主要目的是让有状态服务能够直接访问 Pod。这样，您就可以使用序号来访问该服务。这对于那些在设置中需要指定主/从关系的服务（例如配置 MongoDB 有状态服务时）最有用。我们在这里不会使用它们，但要配置它们，您只需设置 `clusterIP: None`，这就会创建一个无头服务。

## NodePort

显然，进行端口转发并不理想；让我们来了解一种设置服务的方法，以便我们无需使用 `port-forward` 就能访问它。`NodePort` 会在节点上暴露一个静态 IP，绑定到我们定义的端口；然后我们就可以访问该服务。在清单 7-39 中，我们定义了我们的 NodePort 服务。

*   ① 定义类型为 `NodePort`。
*   ② 设置我们所连接的节点上的端口。
*   ③ 设置我们转发到的端口，该端口需与选择器匹配。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: upload-svc-np
  namespace: iot
  labels:
    app: upload_service
spec:
  # Create a cluster IP without an actual IP address for it
  #clusterIP: None
  selector:
    app: upload-service-ss
  type: NodePort ①
  ports:
  # needs to be the port running on the deployment/SS
  - port: 3001
    nodePort: 30001 ②
    targetPort: 3001 ③
```
**清单 7-39**
定义 NodePort

现在我们无需通过 `port-forward` 就能访问我们的端点；在清单 7-40 中，我们直接访问有状态集上的 `upload-svc` 端点。

```text
➜ http http://localhost:30001/api/healthz
HTTP/1.1 200 OK
Content-Length: 2
Content-Type: text/plain
Date: Mon, 09 Sep 2019 02:07:50 GMT

OK
```
**清单 7-40**
直接对节点端点执行请求

## Ingress

NodePort 非常适合调试和开发目的；然而，我们通常不会在生产环境中使用它们来暴露端点。我们希望将端点暴露为一条路由，允许一个网关进入系统，然后可以根据主机名或 URL 进行解析。对我们来说，最简单的方法是使用 Ingress 控制器；Ingress 控制器提供了一条进入路径，然后请求可以从那里被转发。

我们将在这里创建一个示例；我们现在不会部署这个，因为它更多地用于我们部署的环境，但我们在 Helm 部分会更多地利用它。在清单 7-41 中，有我们应用程序的 Ingress 控制器定义。

*   ① 定义外部 DNS 将指向我们 NodePort 的主机名，以便路由请求。
*   ② 所有 `/api/*` 路径都将路由到此后端。
*   ③ 定义后端的服务名称。
*   ④ 定义后端服务上的端口。
*   ⑤ 所有 `/graph` 路径都将路由到此后端。

```yaml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: ingress-for-rust-iot
  namespace: iot
spec:
  rules:
  # can have multiple hosts
  - host: www.rust.iot ①
    http:
      paths:
      - path: /api ②
        backend:
          serviceName: upload-svc-service ③
          servicePort: 3001 ④
      - path: /graph ⑤
        backend:
          serviceName: retrieval-svc-service
          servicePort: 3000
# Can contain multiples
# kb get pods -o wide --sort-by="{.spec.nodeName}"
```
**清单 7-41**
定义我们的 Ingress 控制器

从这里开始，我们将转向 Helm；这是对 Kubernetes 功能的一个非常快速的概述，特别是我们将要使用的那些功能。Kubernetes 网站有非常好的文档，但希望这为您提供了一个起点，以便在需要定制时进行更深入的研究。

## Helm Charts

在上一节中，我们展示了如何通过 Kubernetes 部署应用程序。这为我们提供了一种标准、可重复的方式，将应用程序部署到我们的集群（目前我们只使用 `docker-for-desktop` 集群）。然而，这是一个非常手动的过程，我们必须部署每个 k8s 文件。在这个过程中可能会产生一些问题：

*   如何管理向不同环境的部署？
*   如何动态更改配置中的值？
*   当进入微服务环境时会发生什么？
*   如何启动回滚？

这些都是需要问自己的重要问题。第一个问题很容易迅速变得繁琐。对于开发、预发布、生产或 QA，您通常需要为每个环境准备不同的配置。这通常通过创建多个目录来实现，每个目录包含相同的文件。

通常，像内存和镜像位置这样的配置项是您希望动态更新的，虽然您希望事件被记录，但您可能希望对微服务整体进行更改，而不是对每个单独的服务进行更改。

最后是微服务，这更多的是一个时间问题。想象一下，您有一个包含一二十个甚至数百个微服务的系统，并且想要部署/重新部署它们全部。这不仅手动操作变得繁琐，而且如果您忘记部署其中一个会怎样？那可能会破坏您自己的系统。另外，您真的想手动创建部署脚本来部署每一个服务，或者让您的运维负责人逐个运行吗？一键式部署之所以流行是有充分理由的，因为它们提高了您环境的安全性。

最后，最重要的领域之一是回滚；如果您部署到生产环境并导致故障，您可以轻松回滚镜像，但如果不仅仅是镜像发生了变化，环境配置也改变了，并且您也希望回滚这些更改，情况会怎样。

我们需要的是一个部署包管理器，幸运的是，我们有一个解决方案：Helm。Helm 是一个专门为 Kubernetes 设计的包管理器，用于将多个服务部署分组为一个可部署的序列。这将允许我们打包我们的部署以便于应用程序的部署。


### 功能说明

Helm 包含两个部分：一个客户端应用程序和一个运行在你的 Kubernetes 部署环境中的服务。该服务供客户端交互使用，用以了解已部署内容及其部署状态；而客户端则主要承担将 Helm 标记的 Kubernetes 文件转换为可部署制品并执行部署的繁重工作。Helm 使用 Golang 风格语法作为标记语言，通过约定俗成的配置方式为 Kubernetes 的 YAML 文件创建脚本并实现值替换。

除了能将多个服务组合到一个部署中之外，Helm 提供的最大特性之一是允许我们为 Kubernetes 配置动态替换值。动态值使我们能够为每个部署环境设置可更改的字段。以下是一些需要替换值的示例：

*   镜像标签 – 允许每个环境使用不同的 Docker 镜像版本。
*   内存/CPU 分配 – 根据不同环境调整内存和 CPU。本地和开发环境可能需要处理的 CPU/内存较少。而且，如果你在本地虚拟机中运行，可用的内存可能不多；如果是在已部署环境中，你也不希望为开发环境过度配置资源。
*   副本数 – 类似于 CPU/内存，生产环境与开发环境中部署的 Pod 数量通常差异很大。我需要说明的是，在开发环境中，我通常仍然会运行至少 2-3 个副本，以确保服务不是幂等的。这样，我们就能确保调用一个运行中的服务实例与调用多个服务实例之间没有差别。
*   整个 YAML 文件 – 由于 Helm 使用的是真正的 Golang 风格语法，我们可以在 Helm 脚本中编写实际的代码；这包括 `if` 语句。这使得我们可以在 Kubernetes 文件中放置一个大型 `if` 语句来声明何时进行部署。这对于可能仅在本地开发中使用的数据服务非常有用。

### 安装 Helm

首先，在开始运行任何 Helm 命令之前，我们需要先安装 Helm。与我们的许多其他工具一样，Helm 可以使用 `homebrew` 或多种选项进行安装；在表 7-2 中，我们列出了几种不同的选项。

表 7-2：Helm 安装方法

| 操作系统 | 安装说明 |
| --- | --- |
| OSX | `brew install helm` |
| 带 snap 的 Linux | `sudo snap install helm --classic` |
| 带 choco 的 Windows | `choco install kubernetes-helm` |
| 带 scoop 的 Windows | `scoop install helm` |
| 其他 Unix 系统 | `curl -LO https://git.io/get_helm.sh` `chmod 700 get_helm.sh` `./get_helm.sh` |

这将为我们安装客户端，使我们能够对 Kubernetes 实例发起 Helm 调用。如果你熟悉 3.0 版本之前的 Helm，可能还记得需要在部署的服务器上安装 Tiller。在 3.0 版本中，这（谢天谢地）已被更改。现在我们可以继续使用 Helm 了。

### 创建 Helm Chart

Helm 使用一种“约定优于配置”的机制来定义如何创建 Helm 文件和目录。Chart 被组织在项目的某个目录中；它可以在根目录或子目录下，但你希望给它一个有意义的名称。对于我们的应用程序，我们将创建一个名为 `deploy/iot` 的目录，这里将是我们定义 Chart、其值以及 Kubernetes 文件模板的地方。

在 Helm 目录 `deploy/iot` 内，会有一些必需和可选的文件/目录；表 7-3 展示了这个结构；任何是目录的条目都会以 `/` 结尾。

表 7-3：Chart 文件结构

| 名称 | 是否必需 | 描述 |
| --- | --- | --- |
| `Chart.yaml` | 是 | 包含 Chart 详细信息、名称和描述的 YAML 文件。 |
| `values.yaml` | 是 | 驱动我们在模板中使用的、可覆盖值的配置 YAML 文件。 |
| `templates/` | 是 | 包含我们将要部署到 Kubernetes 的 Kubernetes 模板。 |
| `LICENSE` | 否 | 包含 Chart 许可证的文件。 |
| `README.md` | 否 | 一个 Markdown 说明文件，对于在可视化仓库阅读器中展示详细信息很有用。 |
| `charts/` | 否 | 存放额外 Chart 的可选目录。 |
| `requirements.yaml` | 否 | 列出我们 Chart 所依赖的其他 Chart 的 YAML 文件（例如 postgres 等）。 |
| `templates/_helpers.tpl` | 否 | 用于存放可在模板间复用的模板助手。 |

让我们从第一个文件 `Chart.yaml` 开始；这是我们的起始文件，定义了 Helm Chart 的名称、描述和版本。你可以像我们在代码清单 7-42 中那样定义一个最简版本。

```
apiVersion: v1
appVersion: "1.0"
description: Helm charts for our collection of rust IOT microservices.
name: rust-iot
version: 0.1.0
```

代码清单 7-42：我们 IoT 应用程序的 `Chart.yaml`

其中包含的内容是我通常会放入的典型字段集合，混合了必需和可选字段；表 7-4 列出了 Chart 可能包含的所有字段。

表 7-4：Chart 文件结构

| 名称 | 是否必需 | 描述 |
| --- | --- | --- |
| `apiVersion` | 是 | Chart 的 API 版本；始终使用 “v1”，除非 Helm 有下一个主要版本。 |
| `name` | 是 | Chart 的唯一名称，将显示在你的 Kubernetes Helm 列表中。 |
| `version` | 是 | 此部署的 Helm Chart 版本；必须符合 SemVer 格式。 |
| `appVersion` | 否 | Chart 所包含的应用程序版本。 |
| `description` | 否 | 对此 Helm Chart 所封装项目的描述。 |
| `kubeVersion` | 否 | 此 Helm Chart 支持的 Kubernetes 版本；应是一个 SemVer 范围。 |
| `keywords` | 描述项目的一组关键词。 |
| `home` | 否 | 项目主页的 URL（如果有）。 |
| `sources` | 否 | 项目源代码的一组 URL。 |
| `maintainers` | 否 | 包含姓名/邮箱/网址三个字段，以便知道在出现问题时通知谁。 |
| `engine` | 否 | 模板引擎的名称；默认为 gotpl。 |
| `icon` | 否 | 项目图标的 URL。 |
| `deprecated` | 否 | 一个布尔值（true/false），表示此 Chart 是否已弃用；默认为 false。 |
| `tillerVersion` | 否 | 项目所需 Tiller 版本的 SemVer 范围。 |

在大多数情况下，我不会同时使用 `appVersion` 和 `version`，但如果你在更改已部署的 Kubernetes 文件而实际并未更改部署的应用程序时，它可能很有用。我们在 Chart 中使用了这些选项的一个子集；其中许多选项在创建用于公开发布的 Chart 时比用于内部消费的项目更有用，而本书更侧重于内部应用程序。这些值我们稍后可以在模板中使用。

#### 模板

我们的模板基本上就是我们之前创建的 Kubernetes 文件，不过……有所不同。它们将具有 Kubernetes 的结构，但内部能够包含动态值。我们将使用这些动态值，以便在本地、开发、测试和生产环境之间轻松更改构建，而无需更改任何核心功能。我们的模板不仅可以包含硬编码的值，还可以包含可以通过三种不同方式获取的对象：

1.  Release 元数据
2.  Chart 数据
3.  `values.yaml` 文件

##### Release 元数据

每次部署 Helm Charts 时，这都视为一次 Release。你可以使用 Release 的元数据来填充 Chart；这在创建名称时特别有用，因为名称在部署的环境中必须是唯一的，你可以将它们与 Release 关联起来。但不仅限于名称；还有许多其他属性。在表 7-5 中，列出了这些属性。

表 7-5 Release 属性

| 名称 | 描述 |
| --- | --- |
| `Release.Name` | Release 的名称；可以是硬编码的值，也可以是动态生成的。 |
| `Release.Time` | Release 时间。 |
| `Release.Namespace` | Release 要部署到的命名空间。 |
| `Release.Service` | 执行 Release 的服务名称；在所有情况下，这都是 `Tiller`。 |
| `Release.Revision` | Release 的修订号；每次 Release 都会递增。 |
| `Release.IsUpgrade` | 如果操作是升级或回滚，则设置为 true。 |
| `Release.IsInstall` | 如果是初始安装，则设置为 true。 |

像 `Release.Revision` 这样的项目是由系统自动设置的；其他的大部分会在你创建 Chart 的实际部署时配置。我们稍后会展示如何更改这些；现在，请意识到我们可以将这些用作 Chart 中的值来创建一组唯一的配置。

##### Chart 数据

我们之前在表 7-5 中为 Chart 设置的项目，同样也可以在模板中引用它们。

##### Values.yaml

最后，这才是真正重要的文件，`values.yaml`；我们在提到文件结构时简要讨论过。这将是我们配置的核心和灵魂。它不仅使我们能够创建配置，还能按环境动态创建变更。你会为每个环境做什么样的变更呢？让我们想几个例子：

*   镜像仓库 – 虽然仓库在 dev、qa 和 prod 之间通常保持不变，但本地与部署环境会使用不同的仓库。
*   镜像标签 – 这是一个会在环境之间变化的项目。通常 dev 环境会是 `latest`，而 staging 和 production 环境则应使用你知道已部署的编号标签。
*   资源配置 – 我们如何配置内存、CPU 等垂直扩展会根据需求和集群配置在环境之间变化。
*   副本集 – 我们如何配置水平扩展。我通常建议，无论需求如何，开发时至少使用 2-3 个 Pod，如果你计划扩展的话。这样，你可以了解应用程序在多个服务端点下是否正常工作，或者是否存在内存数据可能导致问题。

以及其他任何你需要配置的内容，这些只是一些明显的例子。

### 映射我们的部署

我们之前提到，除了核心应用程序，我们还需要部署许多应用程序到系统中；我们也将使用 Helm Charts 来部署它们。这些都将直接或间接地用于支持整个系统。我们将从部署内置系统开始，然后继续部署我们在前面章节开始处理的定制系统。我们将把应用程序作为一个 Helm Chart 进行部署，但在此之前，我们还需要部署一些其他内容；在表 7-6 中列出了它们。

表 7-6 额外的 Helm 部署项

| 应用 | 定制 Chart | 仅本地 | 描述 |
| --- | --- | --- | --- |
| Sealed Secrets | 否 | 否 | 用于提供一种机制来解密我们存储到 git 中的 Secrets。 |
| EMQTT | 否 | 否 | 用于我们带 Secrets 的 EMQTT 部署。 |

#### 依赖 Helm Charts

在 Helm 中，你可以在 Chart 内指定依赖关系，并让这些依赖的 Chart 被独立安装。这对于开发目的或发布供消费的框架（例如，你部署的微服务 Helm Chart 使用特定的数据库）来说是很好的。然而，对于我们自己的应用程序，我更喜欢保持它们分离。主要原因是我想让我的数据层在执行 `helm delete`/重新部署时保持更完整和可操作的状态。以我们的 MQTT 为例。它还与 Raspberry Pi 交互；我们希望它始终保持运行状态。我们不希望它的运行时间依赖于其他部署。实际上，在一个完整的生产系统中，你甚至可以将 MQTT 放在自己的集群中。但这也要取决于你系统的规模来权衡其必要性。

#### 部署额外的 Charts

我们将从部署依赖 Chart 开始。这些通常更容易一些，我们将在这里和服务器上手动部署它们。

##### EventStore

我们之前使用 eventstore 来保存我们动态创建的 CQRS 事件。它需要具有持久性，以便在 Pod 和主应用的 Helm 重新部署过程中正常工作。我们将使用在 [`https://github.com/grigorov/eventstore-helm`](https://github.com/grigorov/eventstore-helm) 创建的 Helm Chart。

许多功能我们不需要，因为我们特别不希望此服务从我们的网络外部访问。为了部署我们的 Helm Chart，我们将只覆盖少数几个值，特别是禁用 Ingress。在清单 7-43 中，列出了我们将用于此 Helm Chart 的部署值。

```
# This is only used internally
ingress:
enabled: false
# we don't need a host cause we will use the cluster route
persistence:
enabled: true
Listing 7-43
The values to override, located in eventstore_values.yaml
```

为了使用这个 Helm Chart，我们需要先将其添加到我们的 Helm 仓库，然后进行安装。在清单 7-44 中，我们将 Chart 添加到我们的主仓库。

```
➜ helm repo add eventstore https://eventstore.github.io/EventStore.Charts
"eventstore" has been added to your repositories
➜ helm repo update
Listing 7-44
Adding the eventstore home chart to our home repo
```

现在在清单 7-45 中，我们可以将 eventstore 安装到我们的 Kubernetes 实例中。

```
helm upgrade --install --namespace iot cqrs-es -f eventstore_values.yaml eventstore
Listing 7-45
Installing the eventstore
```

Eventstore 现已安装在我们的 Kubernetes 集群中。

##### EMQX

接下来在清单 7-46 中，我们将对 EMQT 做类似的操作，通过从 [`https://github.com/emqx/emqx-chart`](https://github.com/emqx/emqx-chart) 安装 EMQX Chart。让我们先过一遍要覆盖的变量。主要是打开 SSL Secrets 并设置 EMQTT 证书的位置。

```
namespace: iot
image: devrealm/emqtt
persistence:
enabled: true
emqxConfig:
EMQ_LISTENER__SSL__EXTERNAL__KEYFILE: "\/etc\/ssl\/certs\/EmqttIot.key"
EMQ_LISTENER__SSL__EXTERNAL__CERTFILE: "\/etc\/ssl\/certs\/EmqttIot.pem"
EMQ_LISTENER__SSL__EXTERNAL__CACERTFILE: "\/etc\/ssl\/certs\/RustIOTRootCA.pem"
EMQ_LISTENER__SSL__EXTERNAL__VERIFY: verify_peer
EMQ_LISTENER__SSL__EXTERNAL__FAIL_IF_NO_PEER_CERT: true
EMQ_LOG_LEVEL: debug
EMQ_ADMIN_PASSWORD: your_password
Listing 7-46
The values to override, located in emqtt_values.yaml
```

现在在清单 7-47 中，让我们添加 emqx 仓库，更新它，并使用 Chart 的值进行部署。

```
~ ➜ helm repo add emqx https://repos.emqx.io/charts
"emqx" has been added to your repositories
➜ helm repo update
➜ helm install --namespace iot --name my-emqx emqx/emqx
Listing 7-47
Installing EMQTT
```

### 密封秘密

我们将允许您在自己的时间内处理密封秘密。密封秘密的关键在于利用公钥和私钥创建一个基于秘密的系统；这样我们就可以提交一个包含加密文件的秘密文件。您也可以使用 `ejson` 来完成此操作。有关密封秘密及其使用方法的信息，请访问：`https://github.com/bitnami-labs/sealed-secrets`；其 Helm 图表位于：`https://github.com/bitnami-labs/sealed-secrets`。

## 部署我们的图表

一旦我们将图表配置妥当，部署就相当简单了。让我们设置目录结构来模仿之前的做法。由于我们要一起部署所有微服务，请在构建目录结构时考虑到这一点。在根目录下的 `deploy` 目录中，我们将创建一个 `iot` 目录，它将包含典型的 Helm 结构，如清单 7-48 所示。

```
/deploy
/iot
Chart.yaml
values.yaml
/templates
_helpers.tpl
清单 7-48
物联网部署的目录结构
```

这是一个典型的、可重复的结构，您将为您想创建的任何其他 Helm 图表复制此结构。目前 `values.yaml` 文件将是空的，直到我们开始向模板添加内容。对于 `Chart.yaml`，我的定义如清单 7-49 所示。

```
apiVersion: v1
appVersion: "1.0"
description: Helm charts for our collection of rust IOT microservices.
name: rust-iot
version: 0.1.0
清单 7-49
物联网项目的 Chart.yaml 文件
```

这是一个典型的结构，只填写了几个字段，但足以让我们开始。`templates` 目录目前是空的。让我们用一些模板来填充它，稍后我们将填写这些模板。需要以下空模板文件来对应我们想要部署的服务：

*   `ingress.yaml` – 用于我们入口控制器的 Kubernetes yaml，它将允许路由进入系统。
*   `mqtt_deployment.yaml` – MQTT 服务的 Kubernetes yaml。
*   `retrieval_deployment.yaml` – 检索服务的 Kubernetes yaml，该服务暴露用于 GraphQL 和 RESTful 端点的 HTTP 端口。
*   `retrieval_rpc_deployment.yaml` – 检索服务的 Kubernetes yaml，该服务暴露 MQTT 与之交互以保存到数据库的 RPC。
*   `upload_ss.yaml` – 我们的有状态集上传服务的 Kubernetes yaml。
*   `service.yaml` – 将在内部公开我们每个 Pod 的 Kubernetes 服务。
*   `secret.yaml` – 包含我们用于 MQTT 的证书以及我们数据库密码的数据库 URL 的秘密文件。

我们不会逐步讲解所有文件；我会将它们全部放在源文档中，但我们会讲解大部分内容。

### 辅助文件

辅助模板用于创建函数，供我们在其余模板中使用。默认情况下，任何以波浪线开头的文件都被视为模板，但默认是拥有 `_helpers.tpl`。我们现在将使用辅助程序来动态创建名称，将图表名称附加到其后，以及其他截断全名的操作。在清单 7-50 中，我们有一个创建 `mqtt.name` 函数的示例，该函数接收 `mqtt` 并将图表名称添加到其后。这有助于在同一个命名空间中部署多个 Helm 图表时保持我们的服务唯一。

```
{{- define "mqtt.name" -}}
{{- default .Chart.Name "mqtt" | trunc 63 | trimSuffix "-" -}}
{{- end -}}
清单 7-50
输出 mqtt 名称的 _helpers.tpl 部分
```

此外，我们可以在模板辅助程序中添加更复杂的功能。让我们看看几个可以在模板内部使用的调用：

*   `if` – 我们将使用 if 模板来指定 yaml 文件中哪些部分要显示，哪些部分不要显示。这对于激活功能非常有用。
*   `printf` – `printf` 输出动态或静态变量和文本。我们还可以用引号或二进制编码包装输出。

我们在清单 7-51 中使用这些调用创建了一个 `mqtt.fullname` 函数，该函数将输出带有图表和发布名称的 `mqtt`，以及任何被覆盖的名称。

```
{{- define "mqtt.fullname" -}}
{{- if .Values.fullnameOverride -}}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" -}}
{{- else -}}
{{- $name := default .Chart.Name "mqtt" .Values.nameOverride -}}
{{- if contains $name .Release.Name -}}
{{- .Release.Name | trunc 63 | trimSuffix "-" -}}
{{- else -}}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" -}}
{{- end -}}
{{- end -}}
{{- end -}}
清单 7-51
输出 mqtt 全名的 _helpers.tpl 部分
```

我们将在整个 Kubernetes 模板中使用这些模板。您可以使用调用 `{{ template <function_name> . }}` 在 yaml 中引用它们。我们将对微服务名称的其余部分使用相同的模式，并将在后续章节中使用它们。

### 秘密

让我们继续处理秘密服务，因为您需要将秘密放置到位，我们的其他服务才能工作。我们可以使用密封秘密来创建此文件，但出于开发目的，我们将自己创建秘密。我们需要在秘密中存储四个变量：

*   `client.crt` – 客户端的公共证书。
*   `client.key` – 客户端的私有证书。
*   `root.ca` – 公共根 CA。
*   `databaseUrl` – 数据库 URL，包含上传服务引用的数据库的 URL。

我们将为此创建一个用于测试的框架，我们只会在干运行测试中使用它。干运行测试指的是运行我们的 Helm 图表以显示翻译后的 Kubernetes 代码将是什么样子；这对于测试非常有用。

清单 7-52 是 `secret.yaml` 文件的输出。

*   ① 在我们的 `values.yaml` 文件中，我们最初将 `useSecret` 的定义设置为 `true`。
*   ② 将此 `kind` 定义为 Kubernetes `Secret`。
*   ③ 引用在 `_helpers.tpl` 中定义的 `iot.fullname` 函数。
*   ④ 以 base64 格式打印出 “DevStuff”，因为这是我们用于秘密的不透明类型。

```
{{- if .Values.useSecret -}} ①
apiVersion: v1
kind: Secret ②
metadata:
name: {{ template "iot.fullname" . }} ③
type: Opaque
data:
client.crt: {{ printf "DevStuff" | b64enc }} ④
client.key: {{ printf "DevStuff" | b64enc }}
root.ca: {{ printf "DevStuff" | b64enc }}
databaseUrl: {{ printf "DevStuff" | b64enc }}
{{- end -}}
清单 7-52
secret.yaml 文件
```

这将为测试和引用创建一个良好的起点。但是，您不希望在其中包含实际数据的情况下检入秘密文件，因为那样会将证书、URL 等永久暴露在您的 git 仓库或历史记录中。

目前，我们要做的是在 Helm 之外自己部署秘密。这让我们可以自己管理它们，而且这些信息不应该经常更改或通过另一个流程（例如使用密封秘密）更改。要部署它，有一个命令行工具允许我们直接将秘密部署到我们的 Kubernetes 系统。在清单 7-53 中，我们创建了一个包含所有所需秘密的秘密，其中三个来自文件，一个来自 URL。

```
ki create secret generic iot \
--from-literal=databaseUrl=postgres://user:password@localhost:5432/rust-iot-db \
--from-file=PiDevice.pem=client.crt
--from-file=PiDevice.key=client.key
--from-file=RustIOTRootCA.pem=root.ca
清单 7-53
创建秘密的命令行
```

您可以从包含证书的目录运行此命令，然后您就部署了秘密；您可以通过在 Kubernetes 中运行 `ki describe secret iot` 来检查它。


## 上传服务

在 Kubernetes 部分，我们使用了上传服务，最终决定采用并创建了一个 `statefulset`。我们将以此作为未来上传服务的基础。但需要添加几个项目，才能使其成为一个良好的模板并完全功能化：

1.  将几个名称转换为动态名称。
2.  向我们的元数据添加 Kubernetes 标签。
3.  添加存活和就绪探针。
4.  添加环境变量。

让我们将选择器转换为使用我们之前创建的模板名称。我们将使用之前创建的模板；此外，我们需要向匹配标签中添加内容。因为潜在地，你可能会发布其他带有上传功能的应用，或者你想在不同的 `release` 下发布同一 `helm` 图表的两个版本。在列表 7-54 中，我们展示了 `upload_ss.yaml` 文件中选择器部分的子集。

```
selector:
matchLabels:
app: {{ template "upload.fullname" . }}
release: {{ .Release.Name }}
列表 7-54
upload_ss.yaml 文件的选择器区域
```

接下来，让我们为标签添加额外的元数据。这些标签可用于监控，并在调试 `pod` 时提供更多信息以了解正在使用哪个 `pod`。此外，`app.kubernetes.io` 标签是 Kubernetes 推荐的标签。(¹⁰) 这些标签也被应用程序用来与 Kubernetes 交互。在列表 7-55 中，我们定义了这些标签。

```
kind: StatefulSet
metadata:
name: {{ template "upload.fullname" . }}
namespace: {{ .Release.Namespace }}
labels:
app.kubernetes.io/name: {{ include "upload.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.Version | replace "+" "_" }}
app.kubernetes.io/component: iot
app.kubernetes.io/part-of: {{ template "upload.name" . }}
app.kubernetes.io/managed-by: tiller
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version | replace "+" "_" }}
列表 7-55
包含元数据标签的 upload_ss.yaml 文件
```

这两个部分将在其余的模板 `yaml` 文件中使用；我们在书中不会明确指出，但它们会在代码中。

接下来让我们关注容器部分。在列表 7-56 中，我们将把镜像和策略名称转换为动态值，添加存活和就绪探针，并添加我们缺失的 `env` 变量。

*   ① 从 `Values.yaml` 设置镜像仓库和标签，因为这些值在本地与部署环境以及不同环境中会有所不同。
*   ② 使用动态容器端口，我们也可以在服务中使用相同的值，以便只需通过一个设置更改端口。
*   ③ 用于 `SERVER_ADDR` 和 `PORT` 的动态值。
*   ④ 使用将匹配检索服务的 `kube-dns` `dns` 条目。
*   ⑤ 添加连接到 `web` 容器端口的存活和就绪探针。
*   ⑥ 动态添加资源条目。

```
containers:
- name: upload-service
image: "{{ .Values.services.upload.image.repository }}:{{ .Values.services.upload.image.tag }}" ①
imagePullPolicy: {{ .Values.services.upload.image.pullPolicy }}
ports:
- containerPort: {{ .Values.services.upload.port }} ②
name: web
volumeMounts:
- name: upload
mountPath: /tmp/iot/download
env:
- name: SERVER_ADDR
value: "{{ .Values.services.upload.host }}" ③
- name: PORT
value: "{{ .Values.services.upload.host }}"
- name: RETRIEVAL_URL
value: "http://{{ template "retrieval.name" }}.{{ .Release.Namespace }}.svc.cluster.local:{{ .Values.services.retrieval.port }}" ④
livenessProbe: ⑤
tcpSocket:
port: web
initialDelaySeconds: 3
readinessProbe:
tcpSocket:
port: web
initialDelaySeconds: 3
resources: ⑥
{{- toYaml .Values.services.upload.resources | nindent 12 }}
列表 7-56
upload_ss.yaml 文件的容器部分
```

存活和就绪探针对于 `mutual TLS` 站点网格连接和监控至关重要，我们也将其作为另一个部分默认添加到所有部署中。在本节中，我引用了许多不同的 `Values.yaml` 引用。在列表 7-57 中，我列出了该部分使用的值。

```
services:
upload:
image:
repository: local/upload_svc
tag: latest
pullPolicy: Never
replicaCount: 2
type: ClusterIP
port: 3001
host: 0.0.0.0
resources: {}
列表 7-57
Values.yaml 中的 upload 服务部分
```

所有这些都引用了我们之前在 `upload_ss.yaml` 代码中使用的值。在继续之前，让我们再看一下那个 `resources`。在我们的 `upload_ss.yaml` 中，你注意到它只是一个占位符。资源包含内存、`cpu` 等；这将使用我们的默认设置。在 `yaml` 中，我们将其列为空的 `{}` 块；因此，我们没有向其添加任何内容。但是，如果我们确实想添加内容，可以模仿标准 Kubernetes 资源文档中的内容添加到该块中。我在列表 7-58 中定义了一个可能的示例。

```
resources:
limits:
cpu: 100m
memory: 100Mi
列表 7-58
定义了 cpu 和内存的 resources 部分
```

我们所做的大部分工作都可以重用，并且已在检索和 `MQTT` 服务中重用。对于接下来的部分，我们将只关注差异。



## 检索服务

检索服务在我们的部署中有些独特。对于检索服务，我们需要将应用部署两次，第一次是用于 HTTP 端点，第二次是用于 RPC 端点。这样做部分原因是为了易于扩展。为了定义两个不同的区域，我们将 HTTP 命令关联到一个端口，而将 RPC 关联到另一个端口。在清单 7-59 中，我们展示了 HTTP 端口的关联配置。

```yaml
command: ["./retrieval_svc"]
ports:
- name: http
  containerPort: {{ .Values.services.retrieval.port }}
  protocol: TCP
```
**清单 7-59** 检索服务 `retrieval_deployment.yaml` 中的 HTTP 关联配置

`Http` 是我们 HTTP 服务默认运行的服务；而 `rpc` 服务实际上是作为我们服务的一个子命令创建的。在清单 7-60 中，我们将 RPC 子命令关联到 RPC 服务。

```yaml
command: ["./retrieval_svc", "--", "rpc"]
ports:
- name: rpc
  containerPort: {{ .Values.services.retrieval.rpc }}
  protocol: TCP
```
**清单 7-60** `retrieval_rpc_deployment.yaml` 中检索服务的 RPC 关联配置

此外，这两者都需要访问数据库，并且需要我们之前在密钥中创建的那个 `DATABASE_URL`。在清单 7-61 中，我们使用 `secretKeyRef` 来引用该密钥，并将其注入到环境变量中。

```yaml
- name: DATABASE_URL
  valueFrom:
    secretKeyRef:
      name: {{ template "iot.fullname" . }}
      key: databaseUrl
```
**清单 7-61** `retrieval_rpc_deployment.yaml` 中的数据库环境变量引用

### 数据库迁移

数据库迁移可以通过两种方式进行；一种是手动直接对数据库运行。这通常是数据库管理员偏好的方式，但它也需要在部署之间进行协调，并且无法保证你部署的服务是针对你创建的数据库。

还有另一种方式，那就是使用我们之前创建的 `diesel` 迁移。如果你还记得我们之前运行 `diesel` 迁移时，我们使用了 `diesel` 命令行工具。这给我们带来了几个问题：

1.  我们创建的编译二进制文件不包含 `diesel` 命令行工具。
2.  编译二进制文件也不包含迁移文件本身。

我们可以通过添加这两样东西来解决这个问题，但那样我们就不再拥有一个从零开始的轻量级容器了。相反，我们将使用一个 `diesel_migrations` 插件，它会将迁移文件打包进我们的二进制文件，并允许我们使用子命令来运行迁移。在清单 7-62 中，展示了我们在 `Cargo.toml` 中定义的附加创建文件。

```toml
# 需要用于运行 diesel 迁移
diesel_migrations = "1.4.0"
```
**清单 7-62** 我们的 `Cargo.toml` 中的 `diesel_migrations`

现在，让我们在清单 7-63 的 `main.rs` 中添加将执行这些迁移的子命令。

*   ① 将迁移文件夹添加到要包含在我们的二进制文件中。
*   ② 运行 `db` 迁移并打印输出结果；还有一个不带输出的 `run(conn)` 可用。

```rust
#[macro_use] extern crate diesel_migrations;
embed_migrations!("./migrations"); ①

fn subcommand_migrate(database_url: &str) -> MyResult {
    use diesel::pg::PgConnection;
    use diesel::Connection;
    let conn = PgConnection::establish(&database_url)
        .expect(&format!("连接到 {} 时出错", database_url));
    info!("正在运行迁移");
    embedded_migrations::run_with_output(&conn, &mut std::io::stdout()) ②
        .chain_err(|| "运行迁移时出错")?;
    info!("迁移完成");
    Ok(())
}
```
**清单 7-63** `main.rs` 中的 diesel 迁移子命令

现在我们有了一个可以部署到服务器并能运行迁移的 `retrieval_svc`；在服务启动之前，我们把迁移文件放在哪里呢？我们将使用所谓的 `initContainers`。初始化容器是在主容器服务启动之前运行的容器。我们将在清单 7-64 中创建一个初始化容器，它在主应用启动前运行，执行数据库迁移。

*   ① 使用与检索服务相同的容器。
*   ② 运行我们用于迁移的子命令。

```yaml
initContainers:
- name: retrieval-migration
  image: "{{ .Values.services.retrieval.image.repository }}:{{ .Values.services.retrieval.image.tag }}" ①
  imagePullPolicy: {{ .Values.imagePullPolicy }}
  command: ②
  - "retrieval_svc"
  - "--"
  - "migration"
  env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef:
        name: {{ template "iot.fullname" . }}
        key: databaseUrl
```
**清单 7-64** `retrieval` 部署中用于运行迁移的初始化容器

虽然 `initContainers` 会为你的每个 Pod 运行，但数据库迁移的编写应确保即使运行两次也不会产生破坏性结果。你可能会遇到一个错误（例如，对已存在的列执行 `create`），但这没关系。但最可能发生的情况是，一个容器运行了迁移，下一个容器会注意到迁移已运行过而不再次运行。

现在我们拥有一个完整的检索服务，它引用了密钥 `DATABASE_URL`，执行迁移，并为 RPC 和 HTTP 服务运行。另请注意，我们只为 HTTP 服务运行迁移，而不是为 RPC 服务。你本可以复制一份到 RPC 部署中，但没有理由这样做，只放在一个地方也没问题，因为我们总是将这些服务一起部署，因为它们位于同一个 chart 中。

## MQTT 服务

MQTT 是我们需要配置的最后一个微服务。这个微服务在配置上大部分与检索服务类似；这次的不同之处在于证书——我们将证书存储在密钥中，需要为应用挂载一个可以引用这些密钥的驱动器。为了挂载密钥，我们将为其定义一个 `volume`，然后为这个卷定义一个 `secret`。请注意，由于这不是挂载到实际卷，而是挂载到已分配的密钥，因此我们不必创建 `PVC`，可以保持为一个部署。清单 7-65 包含了我们服务的 `container` 部分，以及密钥和引用的项目。

```yaml
containers:
- name: {{ .Chart.Name }}
  image: "{{ .Values.services.mqtt.image.repository }}:{{ .Values.services.mqtt.image.tag }}"
  imagePullPolicy: {{ .Values.services.mqtt.image.imagePullPolicy }}
  command: ["./mqtt_service"]
  ports:
  - name: http
    containerPort: {{ .Values.services.mqtt.port }}
    protocol: TCP
  livenessProbe:
    tcpSocket:
      port: http
    initialDelaySeconds: 3
  readinessProbe:
    tcpSocket:
      port: http
    initialDelaySeconds: 3
  env:
  - name: HTTP_SERVER_ADDR
    value: "{{ .Values.services.mqtt.host }}"
  - name: HTTP_PORT
    value: "{{ .Values.services.mqtt.port }}"
  - name: CLIENT_CRT
    value: "/etc/secrets/client.crt" ①
  - name: CLIENT_KEY
    value: "/etc/secrets/client.key"
  - name: ROOT_CA
    value: "/etc/secrets/root.ca"
  - name: SERVER_ADDR
    value: "{{ .Values.services.mqtt.host }}"
  - name: PORT
    value: "{{ .Values.services.mqtt.ssl }}"
  - name: RPC_SERVER
    value: "{{ template "retrieval_rpc.name" }}.{{ .Release.Namespace }}.svc.cluster.local:{{ .Values.services.retrieval.rpc }}"
  - name: RPC_PORT
    value: "{{ .Values.services.retrieval.rpc }}"
  volumeMounts:
  - mountPath: "/etc/secrets" ②
    name: certs
    readOnly: true
  resources:
{{- toYaml .Values.services.mqtt.resources | nindent 12 }}
volumes:
- name: certs ③
  secret:
    secretName: {{ template "iot.fullname" . }}
```
**清单 7-65** `mqtt_deployment.yaml` 中的容器部分

*   ① 设置 `CLIENT_CRT`，就像它是正常挂载的卷一样，使用密钥的名称作为文件名。
*   ② 将证书挂载到我们在环境变量中使用的路径。
*   ③ 实际将我们创建的密钥挂载到 `cert`，然后我们可以通过 `volumeMount` 引用它。



## 服务

我们已经配置好了所有可部署的 Pod；现在需要配置暴露每个 Pod 的服务。我们将有四个暴露的服务。由于服务的定义很小，我们可以将它们都放在同一个文件中，用 `---` 分隔每个定义，这将告诉部署器这是一个新的类型。所有的服务都有到达外部世界的端点，因此我们都需要让它们可访问。在列表 7-66 中，是 MQTT 服务的配置。

```
apiVersion: v1
kind: Service
metadata:
name: {{ template "mqtt.fullname" . }}
labels:
app.kubernetes.io/name: {{ include "mqtt.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.Version | replace "+" "_" }}
app.kubernetes.io/component: iot
app.kubernetes.io/part-of: {{ template "mqtt.name" . }}
app.kubernetes.io/managed-by: tiller
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version | replace "+" "_" }}
spec:
type: {{ .Values.services.mqtt.type }}
ports:
- port: {{ .Values.services.mqtt.port }}
targetPort: http
protocol: TCP
name: http
selector:
app: {{ template "mqtt.fullname" . }}
release: {{ .Release.Name }}
```

列表 7-66
`service.yaml` 中 MQTT 服务的 HTTP 端口配置

这里的自定义配置并不多；唯一可能想自定义的是，如果想在开发时使用 `NodePort` 而不是 `ClusterIP`，那么可以在那里添加 `if` 语句。

## 入站规则

最后，我们配置的最后一部分是 Ingress 控制器。对于我们的 Ingress，我们转发到三个端点：

*   检索服务的 GraphQL 端点
*   MQTT HTTP 端点
*   上传服务端点

请记住，RPC 端点仅在内部路由，因此我们不需要在 Ingress 中定义它。包含端点定义的 Ingress 控制器在列表 7-67 中。

*   ① 暴露的 MQTT 端点，以便我们的 IoT 设备可以访问 MQ。
*   ② 用于创建 API 调用（如上传文件）的 API 端点。
*   ③ 暴露的 GraphQL 端点，用于查询、更新评论和视频。

```
{{- if .Values.ingress.enabled -}}
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
name: {{ template "iot.name" . }}
namespace: {{ .Release.Namespace }}
labels:
app.kubernetes.io/name: {{ template "iot.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
app.kubernetes.io/version: {{ .Chart.Version | replace "+" "_" }}
app.kubernetes.io/component: iot
app.kubernetes.io/part-of: {{ template "iot.name" . }}
helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version | replace "+" "_" }}
app.kubernetes.io/managed-by: tiller
spec:
rules:
- host: {{ .Values.ingress.host }}
http:
paths:
- path: /apim ①
backend:
serviceName: {{ template "mqtt.fullname" . }}
servicePort: {{ .Values.services.mqtt.port }}
- path: /api ②
backend:
serviceName: {{ template "upload.fullname" . }}
servicePort: {{ .Values.services.upload.port }}
- path: /graph ③
backend:
serviceName: {{ template "retrieval.fullname" . }}
servicePort: {{ .Values.services.retrieval.port }}
{{- end -}}
```

列表 7-67
`service.yaml` 中 MQTT 服务的 HTTP 端口配置

在继续之前，关于使用 Kubernetes 和 Helm 的最后一些提示：当你不确定是否要加引号时——经验法则是，不要引用整数，但总是应该引用字符串。使用 Helm 时，你可以通过 `quote` 函数来添加引号（即 `{{ .Values.SomeName | quote }}`）。

### 部署 Helm Chart

现在，既然我们已经创建好了 Helm chart，就可以继续部署 chart 了。这些 chart 使用我们之前在服务器上创建的 `tiller` 应用程序来部署。使用 helm 部署 chart 允许我们一次部署多个服务，并且也允许我们回滚这些服务。

从 `deploy` 目录开始，我们来运行几个命令和选项。第一个是如何安装 chart；有两个选项——一个是作为全新安装，另一个是作为对现有安装的升级：

*   `helm -n iot install iot` – 告诉 helm 将 `iot` 应用程序安装到 Kubernetes 服务器
*   `helm -n iot upgrade --install iot` – 告诉 helm 升级 `iot` 应用程序，如果不存在则安装它

不过我们先别运行这些命令；让我们先添加一个选项来进行干运行。在没有首先查看 Kubernetes 文件将是什么样子之前，你不应该进行如此巨大的更改。为此，有 `--dry-run` 命令。应用后，此选项将告知我们 helm 模板在创建时的任何错误。（注意：这不会告诉我们 Kubernetes 文件是否正确，只会告诉我们 yaml 是否格式正确。）但是我们可以结合 `--debug` 来获取即将部署内容的完整情况。在列表 7-68 中，我们运行了 debug 和 dry run，并打印了部分结果输出；完整的输出会很长。

*   ① 在 helm charts 上运行 debug/dry run。
*   ② 当未提供 release 名称时，会创建一个动态的 release 名称。
*   ③ 输出来自 `Values.yaml` 的值。
*   ④ 正在被处理的 Kubernetes 模板文件。
*   ⑤ 其中一个计算出的值。

```
helm install iot --dry-run --debug ①
[debug] Created tunnel using local port: '52896'
[debug] SERVER: "127.0.0.1:52896"
[debug] Original chart version: ""
[debug] CHART PATH: /~joseph/work/rust-iot/code/full_example_app/deploy/iot
NAME:   tan-joey ②
REVISION: 1
RELEASED: Mon Sep 16 12:12:54 2019
CHART: rust-iot-0.1.0
USER-SUPPLIED VALUES:
{}
COMPUTED VALUES: ③
ingress:
enabled: true
host: www.rust.iot
services:
mqtt:
host: 0.0.0.0
...

# Source: rust_iot/templates/secret.yaml ④
apiVersion: v1
kind: Secret
metadata:
name: tan-joey-rust-iot ⑤
type: Opaque
```

列表 7-68
我们 IoT 应用程序的 dry run/debug run

创建的发布名称有些有趣和幽默；它是 `[形容词]-[动物]` 的组合；这里的 `joey` 指的是动物，而不是我的昵称。每次运行时，你都会得到一个新的唯一名称；例如，再次运行它，我得到了 `flailing-quetzal`。

在表 7-7 中，我们列出了 helm 运行的更多命令行选项。

表 7-7
Helm 运行选项

| 选项 | 描述 |
| --- | --- |
| --recreate-pods | 这将重新创建 Pod，而不是仅仅更新它们。在开发模式下，我通常更喜欢这样做。在生产环境中，你不会希望这样做，因为它会导致更长的停机时间。 |
| --set name=value | 如果你想覆盖我们在创建时在 `Values.yaml` 中定义的任何设置，可以在命令行选项中添加多个这样的设置器。 |
| --namespace [ns] | 这将设置部署我们的 chart 所在的命名空间。 |

现在我们可以部署应用程序了；当你部署它时，你还会看到为它创建的所有 Pod、服务等的名称。在列表 7-69 中，我们将应用程序部署到 `docker-for-desktop`。


```
➜ helm install iot
名称:   harping-mandrill
上次部署时间: 2019 年 9 月 16 日 星期一 12:50:15
命名空间: default
状态: 已部署
资源:
==> v1/Deployment
名称                             就绪  已更新  可用  已运行时间
harping-mandrill--retrieval      0/1    1       0    2s
harping-mandrill--retrieval-rpc  0/1    1       0    2s
harping-mandrill-mqtt            0/1    1       0    2s
==> v1/Pod(相关)
名称                                              就绪  状态          重启次数  已运行时间
harping-mandrill--retrieval-6bfff44846-f8qf8      0/1    初始化:0/1     0       2s
harping-mandrill--retrieval-rpc-64b9c65f68-dq8fx  0/1    创建容器中     0       2s
harping-mandrill--upload-0                        0/1    等待中         0       2s
harping-mandrill-mqtt-58c86c4c55-5zhhn            0/1    创建容器中     0       2s
==> v1/Secret
名称                       类型    数据  已运行时间
harping-mandrill-rust-iot  Opaque  4     2s
==> v1/Service
名称                             类型       集群 IP        外部 IP  端口(s)   已运行时间
harping-mandrill--retrieval      ClusterIP  10.101.89.29         3000/TCP  2s
harping-mandrill--retrieval-rpc  ClusterIP  10.104.175.80        5555/TCP  2s
harping-mandrill--upload         ClusterIP  10.101.136.241       3001/TCP  2s
harping-mandrill-mqtt            ClusterIP  10.106.211.64        3010/TCP  2s
==> v1/StatefulSet
名称                      就绪  已运行时间
harping-mandrill--upload  0/2    2s
==> v1beta1/Ingress
名称      主机         地址  端口  已运行时间
rust-iot  www.rust.iot  80     2s
清单 7-69
在 docker-for-desktop 上部署 helm chart
```

你会注意到发布名称又改变了。如果你想用你自己的发布名称部署应用程序，你需要在包含 charts 的目录前指定名称，例如 `helm install 自定义发布名称 iot`。

最后，你可以使用 `helm list` 检查 charts，它会显示版本和部署状态。请注意，这只告诉你部署是否成功，而不是所部署 Pod 本身的运行状态。在清单 7-70 中，我们列出了已安装的 charts。

```
➜ helm list
名称             版本  更新时间                    状态    Chart           应用版本  命名空间
harping-mandrill   1    2019 年 9 月 16 日 星期一 12:50:15  已部署  rust-iot-0.1.0  1.0        default
清单 7-70
列出所有已安装的 chart
```

现在，如果你想删除这个 chart，可以输入 `helm delete harping-mandrill --purge`；根据我的经验，`--purge` 标志几乎总是必需的，否则 chart 不会被完全删除。

至此，我们所有的 Kubernetes chart 都已制作完成；你可以在本地运行并测试它们。现在，我们需要将它们部署到托管的容器系统上，而不是在我们的本地计算机上。

## 站立起系统

我们已经准备好了所有脚本，并已部署到本地的 Kubernetes 资源上，但这只在针对 localhost 运行时有帮助。这为我们提供了一种很好的方式来测试 Kubernetes 脚本是否有效，但一旦验证通过，我们就希望使用 helm charts 通过 Kubernetes 外部部署到容器提供商。

对于大多数大公司甚至小公司来说，标准是使用 `AWS`、`Azure` 或 `GCP`。所有这些服务都提供 Kubernetes 托管服务，这意味着一旦你付费，你的 Kubernetes 实例就会启动并运行，几乎无需你做任何工作。如果你是为公司甚至小企业做这件事，这是显而易见的选择。价格从每月 50 美元起，当然，上不封顶。但它们确实允许轻松地跨区域和地区进行复制。

另一个选择仍然是使用三大云厂商之一，但在较小的实例上建立你自己的 Kubernetes 系统。这背后的原因纯粹是成本；在 `AWS` 上，一个微型实例每月只需大约 10 美元，因此与云托管系统相比，节省的成本非常可观。然而，这意味着你将不得不建立自己的控制平面、副本节点以及你自己的 `etcd` 和负载均衡器。`Kubeadm` 是用于此目的的最常用工具之一，你可以在 Kubernetes 网站上找到相关说明 ([`https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/`](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/))。你甚至可以用它在家里用树莓派或其他迷你服务器运行 Kubernetes，这对于学习 Kubernetes 如何工作而不把它当作一个黑盒子来说，是个不错的选择。然而，本书是关于 Kubernetes 的章节，而不是一本 Kubernetes 专著，所以我们不会那样做。

我们想要的是像大公司那样的托管 Kubernetes，但又不想支付大公司的费用。一个选择是注册 `GCP` 的试用账户；他们会给你不错的信用额度，但那不会持久。现在，我们将使用一个较小的提供商，它仍然提供 99.99% 的正常运行时间。有许多较小的公司以较低的成本提供托管 Kubernetes；我为本书选择的是 DigitalOcean ([`www.digitalocean.com`](http://www.digitalocean.com))。当然，你可以使用你选择的任何提供商，但关于如何设置和部署到的示例将通过 DigitalOcean 进行。

我们将在本书后面回到使用 `AWS` 进行 Alexa 服务的 Lambda 部署，但那是后话。在那种情况下，我本想坚持使用 `AWS`，但让我们在这里经济实惠一点。


### DigitalOcean

我们在示例中使用 DigitalOcean 的首要原因是价格。在撰写本文时，使用 DigitalOcean 的价格是：一个配备 2 GB 内存和 50 GB 磁盘的 CPU 需要 10 美元。最小配置是一个节点，但至少使用两个节点是更受青睐的。此外，如果我们想要一个托管的 Postgres 数据库，1 GB 内存、一个 CPU 和 10 GB 磁盘的价格是每月 15 美元。出于可靠性和可扩展性考虑，托管数据库总是更受青睐。出于开发目的，你完全可以跳过这部分，直接将 Postgres 实例部署到你的集群中。

在本节中，我们将使用我们早期创建的 Kubernetes 和 helm 脚本，在 DigitalOcean 中设置集群，并将其部署到 Kubernetes。

本文创建于 2019 年秋季，因此当你实际阅读本书时，页面可能会发生变化。但内容应该是相似的。

第一步很简单；前往 [`www.digitalocean.com`](http://www.digitalocean.com) 并登录。你可以使用 Google 账户或自己的账户登录，总之需要登录。登录后，你将看到一个如图 7-11 所示的屏幕。点击左侧的 `Kubernetes` 链接。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig11_HTML.jpg](img/481443_1_En_7_Fig11_HTML.jpg)
*图 7-11：DigitalOcean 初始设置页面*

进入此页面后，点击顶部的 `创建` 链接；这将开始我们的 Kubernetes 节点创建。完成此操作后，你将看到图 7-12。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig12_HTML.jpg](img/481443_1_En_7_Fig12_HTML.jpg)
*图 7-12：DigitalOcean 选择数据中心和节点池*

在这里，我们将选择最新的 Kubernetes 版本，然后选择你的区域。这个区域应该是你应用程序的目标区域，或者对我来说，我只是选择了离我居住地最近的旧金山。现在，你可以选择最便宜的方案，并选择 1 或 2 个节点。输入一个 `节点池名称`；这应该是我们应用程序特定的名称；我选择了 `rust-iot-cluster`，然后点击 `创建集群`。然后你将进入如图 7-13 所示的页面。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig13_HTML.jpg](img/481443_1_En_7_Fig13_HTML.jpg)
*图 7-13：设置集群名称*

你可以验证你的名称，然后点击 `继续`；这将需要一点时间，因为它需要启动虚拟机、创建 Kubernetes 控制平面、`kube-proxy` 等等，并启动集群。如图 7-14 所示，你需要持续点击 `继续`。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig14_HTML.jpg](img/481443_1_En_7_Fig14_HTML.jpg)
*图 7-14：集群初步创建完成*

最终，你将到达如图 7-15 所示的步骤 3。这是一个重要的页面，因为它将为我们提供我们需要下载并安装的 Kubernetes 配置文件，以便部署 Kubernetes 并在我们的 CI/CD 流水线中使用它。点击 `继续` 并获取文件。此配置一个月后过期，因此需要轮换。如果需要，你以后随时可以重新登录到你的应用程序来获取它。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig15_HTML.jpg](img/481443_1_En_7_Fig15_HTML.jpg)
*图 7-15：下载 Kubernetes 配置文件*

#### 注册你的域名

最后，我们需要将一个域绑定到我们的应用程序。你可以使用任何网站（包括 digitalocean）来注册你的域名；我倾向于将我所有的域名都放在 `dnsimple.com` 上；因此，我的说明将基于使用它。对于我们的应用程序，我正在注册 `rustfortheiot.xyz`；我选择 `.xyz` 是因为它相当便宜。

在 DigitalOcean 应用程序内部，你需要添加域名；如图 7-16 所示，点击 `域名` 选项卡，并将我们的新域名添加到现有项目中。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig16_HTML.jpg](img/481443_1_En_7_Fig16_HTML.jpg)
*图 7-16：将域名添加到系统中*

从那里，它会给你三个 DNS 条目来修改你的设置：

```
ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
```

回到 `dnsimple` 或你使用的任何其他网站，点击域名；你应该会看到一个如图 7-17 所示的页面。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig17_HTML.jpg](img/481443_1_En_7_Fig17_HTML.jpg)
*图 7-17：为你的服务器编辑 DNS 条目*

点击 `编辑名称服务器`，并将名称更新为 digital ocean 在图 7-18 中提供的 DNS 名称。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig18_HTML.jpg](img/481443_1_En_7_Fig18_HTML.jpg)
*图 7-18：将 DNS 条目设置为 digital ocean*

现在，这将允许我们的站点被路由到我们设置的 Kubernetes 应用程序。现在，你已经完成所有设置，并准备好开始部署到 DigitalOcean 服务器了。




### 连接到 DigitalOcean Kubernetes

在通过 Gitlab 设置和自动化流程之前，我们应该先在本地测试；此外，我们还需要在本地检查 Kubernetes 实例、读取日志文件以及响应由服务中断引起的错误。CI/CD 流水线能提供帮助，但并非万能。

首先，让我们取出早前下载的 `kubeconfig` 文件；我的文件名为 `rust-iot-cluster-kubeconfig.yaml`；以下数据将假设该文件位于您的主目录中，并且您也在该目录中。第一步是确保配置文件有效且您能建立连接；在列表 7-71 中，我们连接到集群以获取 Pod 列表。

*   ① 调用 `get pods` 命令，传入我们下载文件的 `kubeconfig`。

```
➜ k get pods --kubeconfig=rust-iot-cluster-kubeconfig.yaml ①
No resources found.
列表 7-71
检索我们 DigitalOcean 集群的 Pod
```

结果是 `No Resources found`，这是预期的，因为我们尚未向其部署任何内容。如果您收到类似 `Unable to connect to the server: x509: cannot validate certificate...` 的错误，这表明您无法连接到服务器或证书无效。如果发生这种情况，请确保您使用了正确的文件，或尝试重新下载。如果不传递命名空间参数，则默认使用 `default` 命名空间；请尝试使用 `k get pods -n kube-system` 再次执行该命令；您将收到如列表 7-72 所示的结果。

```
➜ k get pods --kubeconfig=rust-iot-cluster-kubeconfig.yaml -n kube-system
NAME                              READY   STATUS    RESTARTS   AGE
cilium-operator-b8c856758-8lv6m   1/1     Running   2          15d
cilium-zl6zk                      1/1     Running   0          15d
coredns-9d6bf9876-2lnzg           1/1     Running   0          15d
coredns-9d6bf9876-gn5ts           1/1     Running   0          15d
csi-do-node-k2mdn                 2/2     Running   0          15d
do-node-agent-rczpw               1/1     Running   0          15d
kube-proxy-ltmjz                  1/1     Running   0          15d
列表 7-72
检索 DigitalOcean 集群中 `kube-system` 命名空间下的 Pod
```

这些都是自动生成的 `kube-system` 相关文件。现在我们不希望每次调用应用时都添加 `kubeconfig` 参数，而是希望在需要时能够简单地切换上下文。让我们将其添加到现有的配置中。`kubectl` 默认会查看环境变量 `KUBECONFIG` 中指定的配置文件位置；如果该变量未设置，它将查看 `~/.kube/config`。我们需要做的是覆盖该配置。这其实相当简单。我们可以像配置 `PATH` 变量一样配置 `KUBECONFIG`，在其中放置多个文件路径。我们可以把当前的 `config` 文件和我们新的 `config` 文件都放进去。然后运行一个 `kubectl` 命令，该命令会查看这些文件，合并它们，并将结果扁平化输出到一个文件中。这就是将两个配置合并为一个的方法。在列表 7-73 中，我们完成所有这些操作并将结果存储到一个新文件中。

```
export KUBECONFIG=~/.kube/config:~/rust-iot-cluster-kubeconfig.yaml
kubectl config view --merge --flatten > ~/.kube/merged_kubeconfig
列表 7-73
合并我们的配置并将结果放入一个新文件
```

打开并查看 `merged_kubeconfig` 文件；它应该包含您来自 Digital Ocean 的新集群以及现有的 `docker-for-desktop` 集群。如果文件看起来正确，您可以用这个新文件替换旧的 `config` 文件，如列表 7-74 所示。

*   ① 备份现有配置总是好的。
*   ② 将合并后的配置文件移动为新的配置文件。

```
mv ~/.kube/config ~/.kube/config.bak ①
mv ~/.kube/merged_kubeconfig ~/.kube/config ②
列表 7-74
合并我们的配置并将结果放入一个新文件
```

打开一个新窗口，您就可以开始测试了。

ZSH 和其他 bash shell 可以修改提示符，以包含您的 git 分支、rust 版本，甚至您正在使用的 Kubernetes 集群。虽然 Rust 版本并非那么必要，但我始终认为显示 git 分支和集群是至关重要的。这在防止您在错误的集群上执行操作并误删不该删的东西时非常有用。

我们可以通过 `kubectl` 命令行列出各种上下文并在它们之间切换。在列表 7-75 中，我查看各种上下文并切换到我们新的 Digital Ocean 集群。

*   ① 检索 Kubernetes 集群的所有当前上下文。注意：当前上下文是我们的 docker-desktop。
*   ② 将当前上下文设置为我们的 DigitalOcean 集群。
*   ③ 现在，当前上下文已移至 Digital Ocean 集群。

```
➜ k config get-contexts ①
CURRENT NAME                      CLUSTER                   AUTHINFO NAMESPACE
do-sfo2-rust-iot-cluster  do-sfo2-rust-iot-cluster  do-sfo2-rust-iot-cluster-admin
*       docker-desktop            docker-desktop            docker-desktop
➜ k config use-context do-sfo2-rust-iot-cluster ②
Switched to context "do-sfo2-rust-iot-cluster".
➜ k config get-contexts ③
CURRENT NAME                      CLUSTER                    AUTHINFO NAMESPACE
*      do-sfo2-rust-iot-cluster  do-sfo2-rust-iot-cluster   o-sfo2-rust-iot-cluster-admin
docker-desktop            docker-desktop            docker-desktop
列表 7-75
查看各种上下文并切换到 Digital Ocean 上下文
```

现在，我们将能够针对我们的 DigitalOcean 集群进行工作。

**注意**
如果您之前安装过 Kubernetes，并且在运行或连接到服务器时遇到问题，可能是因为您的客户端和服务端 Kubernetes 版本不同。您可以使用 `kubectl version` 检查您的版本。确保主版本号和次版本号之间的差异在一到两个版本以内。

### 部署到 DigitalOcean

此时，我们有多种部署方式可选。第一种是通过本地命令行，就像我们为 `docker-for-desktop` 所做的那样；或者，您可以开始使用 Gitlab CI/CD 流水线。显然，我们的选择是先在本地使用 helm，然后再部署到 Gitlab CI/CD。

此外，我们不会将 Eventstore、mqtt 和 postgres 数据库附加到 Gitlab CI/CD 中。

### 设置 Gitlab CI/CD 流水线

最终，部署应用程序的方法有很多，有了 helm chart 和 docker 文件，大部分困难的工作我们已经完成了。这确实是比较简单的部分，也是最根据用户需求定制化的部分。我将通过一个例子来说明如何操作。这应该被更多地视为一个指南而非金科玉律，因为它将取决于您使用的具体工具。

部署我们的应用程序将涉及一个两步过程：

1.  为所有应用程序创建 docker 镜像。
2.  部署引用这些镜像的 helm chart。

理论上相当简单。要运行 Gitlab CI/CD 流水线，您首先需要在 Gitlab 项目的根目录下放置一个 `.gitlab-ci.yaml` 文件。在您的 CI/CD 中，您需要为流水线定义各个阶段。对于我们的应用程序，我们将有四个阶段：

*   构建 MQTT docker 镜像。
*   构建上传服务 docker 镜像。
*   构建检索服务 docker 镜像。
*   将 helm chart 部署到 Kubernetes。

让我们构建列表 7-76 中的 `.gitlab-ci.yaml` 骨架代码，我们将在此基础上添加内容。

```
stages:
- build-upload
- build-mqtt
- build-retrieval
- deploy
build-mqtt:
build-retrieval:
build-upload:
deploy:
列表 7-76
`.gitlab-ci.yml` 的骨架代码
```



## 构建 Docker 镜像

让我们从创建 Docker 镜像开始。构建 Docker 镜像需要 Docker，但 GitLab runner 本身运行在 Docker 中，并且 GitLab CI 也是 Docker 容器。幸运的是，有一个我们可以使用的镜像叫做 Docker in Docker。现在，我们的构建阶段将能够访问 Docker 来构建我们的镜像。为此，你需要添加 `docker:dind` 服务；在清单 7-77 中，我们添加了服务。

```yaml
# 应该是 docker:latest，但由于 GITLAB 的原因无法使用
image: docker:18-git
services:
- docker:18-dind
# - docker:dind
```
清单 7-77
将 Docker in Docker 添加到 `.gitlab-ci.yml`

这解决了运行 Docker 的问题，但下一个问题是标记镜像以及将其推送到哪里。你有两个选择。第一个是你的 GitLab 仓库本身有一个由 GitLab 提供的内置容器注册表。这可以作为一个中间存储库很有用。第二个是大多数托管的 Kubernetes 实例也有一个你可以访问的仓库。你可以将镜像推送到那里。关键在于，如果你将镜像推送到 GitLab，则不需要额外的安全设置，因为你默认就有权限，但之后你的 DigitalOcean 虚拟机需要能够访问该仓库；而如果你推送到 DigitalOcean 仓库，你则必须确保它有权限推送到那个仓库。在清单 7-78 中，我们将为 MQTT 构建并推送到 GitLab 仓库。

```yaml
build-mqtt:
stage: build-mqtt
before_script:
- cd code/full_example_app/mqtt_service
- docker login -u $CI_REGISTRY_USER -p $CI_JOB_TOKEN $CI_REGISTRY
script:
- docker build -t registry.gitlab.com/nusairat/rust-cookbook/mqtt_service .
- docker push registry.gitlab.com/nusairat/rust-cookbook/mqtt_service
tags:
- docker
```
清单 7-78
将 “build-mqtt” 添加到我们的 `.gitlab-ci.yml` 文件中

在这里，你看到构建服务，然后将镜像推送到仓库；你可以为其他两个服务重复此操作直到完成。如果你想查看镜像的位置，可以打开你的 GitLab 项目，在侧边导航栏中点击 包 ➤ 容器注册表。对于免费账户，仓库大小有 10 GB 的限制。但使用 scratch 镜像，即使你保存了相当多的版本，也完全没问题。

#### 部署 Helm 图表

最后，我们开始通过 Helm 图表部署我们的应用程序。就像从本地访问 Kubernetes 实例需要一个 `kube config` 文件一样，GitLab 也需要同样的东西。同时（为了防止黑客攻击），你也不想部署你下载的主配置文件。相反，我们将创建一个可以访问集群并拥有 `集群管理员` 权限的服务账户；同时，它还需要能够与 `tiller` 服务交互。（请注意，`tiller` 仅在 Helm 2.x 及以下版本需要，如果你使用最新的 Helm 3.x 及以上版本则不需要）在清单 7-79 中，我们将创建我们的服务账户。

*   ① 在 `kube-system` 命名空间中创建 `tiller` 账户。
*   ② 定义一个角色，允许 `tiller` 拥有所有必要的权限。
*   ③ 将 `tiller` 安装到该命名空间中。

```bash
➜ kubectl create serviceaccount --namespace kube-system tiller ①
serviceaccount/tiller created
➜ kubectl create clusterrolebinding tiller-cluster-rule \ ②
--clusterrole=cluster-admin --serviceaccount=kube-system:tiller
clusterrolebinding.rbac.authorization.k8s.io/tiller-cluster-rule created
➜ helm init --upgrade --service-account tiller ③
```
清单 7-79
在 Digital Ocean 的 Kubernetes 实例上添加服务账户

之后，你可以访问该服务账户并为其获取 `kubeconfig` 文件。你将获取该文件的内容并将其存储在我们的 GitLab 中。在你的菜单中，如果你进入 设置 ➤ CI/CD，然后展开 变量，你将看到一个如图 7-19 所示的选项设置。

![../images/481443_1_En_7_Chapter/481443_1_En_7_Fig19_HTML.jpg](img/481443_1_En_7_Fig19_HTML.jpg)
图 7-19
在哪里添加 `kube config`

在这里你可以添加 `kubeconfig` 文件；确保它不是存储在 `Opaque` 中，否则你将无法查看它。有了 `kube config`，我们将能够从我们的 GitLab 实例调用 `helm`，并像在本地一样部署应用程序。在清单 7-80 中，我们获取配置作为环境变量，将其保存到 `.kubeconfig` 文件，然后部署应用程序。

```yaml
deploy:
stage: deploy
before_script:
- apk add --update curl jq && rm -rf /var/cache/apk/*
- "echo $KUBE_CONFIG > .kubeconfig"
- alias helm="docker run -i --rm -v $(pwd):/apps -v $(pwd)/.kubeconfig:/root/.kube/config alpine/helm:2.12.3"
- helm init --client-only
script:
- >-
helm upgrade --install --recreate-pods
--set services.upload.image.repository=registry.gitlab.com/nusairat/rust-cookbook/upload_svc
--set services.upload.image.tag=$IMAGE_TAG
--set services.upload.image.pullPolicy=Always
--set services.mqtt.image.repository=registry.gitlab.com/nusairat/rust-cookbook/mqtt_svc
--set services.mqtt.image.tag=$IMAGE_TAG
--set services.mqtt.image.pullPolicy=Always
--set services.retrieval.image.repository=registry.gitlab.com/nusairat/rust-cookbook/retrieval_svc
--set services.retrieval.image.tag=$IMAGE_TAG
--set services.retrieval.image.pullPolicy=Always
--set ingress.host=dev.rustfortheiot.xyz
--set useSecret=false
--namespace iot
backend
deploy/iot
environment:
name: dev
```
清单 7-80
将 “deploy” 添加到我们的 `.gitlab-ci.yml` 文件

你会注意到我们为开发实例覆盖了许多变量。镜像注册表可能是最明显的，因为我们想从 Docker 构建推送到的地方拉取。此外，我们将拉取策略设置为 `Always`，因为我们总是希望强制拉取；这在开发模式下对我们很有用，因为我们的标签总是 `latest`，需要确保我们总是获取到最新的版本。你现在可以提交这些代码，GitLab 将会自动开始运行 CI/CD。

这样，我们功能齐全的后端系统就部署好了。在下一章中，我们将开始创建 Raspberry Pi 并与其交互，届时我们将使用这个系统。

### 总结

这一章内容非常长且全面。我们涵盖了相当多的话题，这些内容通常需要好几本书来讲解。然而，部署是任何应用程序的重要组成部分，我希望至少能给你打下基础，让你能够进一步理解你所阅读到的更多内容。Docker + Kubernetes + Helm 在业界被广泛用于部署应用程序，并且 Kubernetes 的支持在云提供商中只增不减。这也是我们最后一章重点放在后端内容。从下一章开始，我们将转向 Raspberry Pi 设备，它将与云端进行通信。关于本章的一点说明，大部分内容是为了帮助你为生产和其他目的部署到云端。在完成接下来的章节时，直接在你的笔记本电脑/台式机上运行这三个微服务，然后让树莓派与它们通信，可能更容易。这会使调试变得简单得多。


