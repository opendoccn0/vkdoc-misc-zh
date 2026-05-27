# 10. 摄像头

在上一章中，我们添加了包含六种类型传感器的 `SenseHat`，并使用了其中的湿度、气压和摇杆传感器。这让我们拥有了一个更智能的树莓派。在本节中，我们将添加另一个外设：摄像头。当编写一个主要功能是视频和静态图像捕捉的应用程序时，摄像头可能是最重要的外设。

但我们想要捕捉什么仍然是个问题；在处理大多数市售解决方案时，它们往往侧重于几种捕捉视频内容类型的方法：

1.  捕捉所有视频。摄像头看到的一切都被捕捉为视频，然后存储在本地、云端或网络文件系统上。这使用户能够拥有最大量的视频集。通常，本地存储的视频会被轮转替换；此外，云服务提供商也会轮转替换视频内容。不过，如果你将视频存储到 `S3`，如今的存储成本不算太贵；然而，对于未压缩视频文件的数据传输，你将支付相当高的费用。有时这并不值得；这通常取决于你想要捕捉什么。通常，这个成本可能太高，而你只想捕捉静态图像。你的标准摄像头会以每秒 24-30 帧的速度捕捉。这能产生流畅的动作，但我们并不总是需要这样，每秒捕捉 1 帧也可以接受。这看起来不会很流畅；不是你想要作为直播视频发布的内容，但如果你的摄像头只是为了记录入侵者或监控出入，它会提供你所需的一切。这节省了处理时间以及上传和存储成本。
2.  在有动作时捕捉视频。另一种流行的解决方案是只捕捉动作。这种解决方案不仅用于最小化存储和传输成本，也用于最小化人们需要审查视频的时间。对于监控系统，使用这种解决方案，你将只需要在有动作发生时进行审查。此外，人们也可以以较慢的帧率捕捉静态图像以进一步节省空间。

这两种方法都可以与面部识别结合使用，以增强视频——知道何时有人出现在该位置，甚至可能知道该人是谁。这两种方法或它们的组合（例如，除非有活动，否则捕捉静态图像，然后开始捕捉全帧）可以为我们的应用程序中的视频创造相当动态的用途。此外，你可以组合多个带摄像头的树莓派，以获得某个区域更完整的画面。

## 目标

应用摄像头捕捉，特别是使用 `OpenCV` 的用例不胜枚举。如果我涵盖所有情况，代码和章节可能会没完没了，而我们仍有一些其他主题需要讨论。但我想确保读者在自行编写代码时拥有创建尽可能动态的应用程序所需的所有工具。为此，本章的目标是为我们的树莓派添加摄像头，以捕捉所有视频并对图片应用人脸检测。此外，如果在每 5 分钟一次的速率中检测到人脸，它将捕捉一张 `jpeg` 图像。具体来说，我们的目标是：

1.  安装树莓派摄像头
2.  开启摄像头并捕捉视频
3.  在视频上运行人脸检测
4.  定时将视频保存到新文件
5.  在检测到人脸时保存一个图像文件

## 人脸识别

人脸识别在日常生活中已变得极为普及，从解锁手机到通过 `Nest`/`Ring` 摄像头追踪谁到了你的门口。人脸检测甚至能帮助你追踪员工的行踪。此外，它还可以简单地被摄像头用来判断检测到的移动是汽车驶过还是行人走过。通常来说，后一种情况更有用。

现代的人脸检测通常通过两种不同的方式实现。第一种方式是通过机器学习。机器学习可以使用已训练或预训练的神经网络来检测用户面孔。这些网络利用神经网络来学习如何识别人脸，并需要向网络输入图像。`TensorFlow` 是用于网络训练和运行的最标准库，tensor 团队确实提供了 `Rust` 的 crate 以供使用。然而，这至少需要一整个章节（甚至更多）来专门介绍，因为神经网络是一个相当复杂的模型，难以在此充分阐述。

因此，我们将使用一个仍然需要一些训练的旧概念：`OpenCV`（开放计算机视觉库）。`OpenCV` 实际上也可以与深度学习结合使用，但它也被设计为能直接与摄像头交互，无需我们先使用其他 crate 来读取摄像头数据。我们可以全部在一个库内完成。因此，在本书中，我们将选择使用 `OpenCV` 来进行摄像头捕获、检测以及视频和图像的保存。

## 安装

适用于树莓派的摄像头种类繁多，从非常基础的到具备夜视功能的都有。当然，它们的价格也各不相同。我们在本书中使用并让你在第 1 章购买的是一个 500 万像素的非常基础的摄像头，价格应在 10 美元左右（[`https://amzn.com/B07QNSJ32M`](https://amzn.com/B07QNSJ32M)）。无论你购买哪种，只要它具有 15 针 MIPI 摄像头串行接口（`CSI`）连接器，你就能将其连接到开发板上。每块板子都有一个专用于摄像头的 15 针连接器。

首先，关闭树莓派电源，小心地拆下你的 `SenseHAT`。暂时将其放在一边，让我们找到摄像头的连接器。如果你观察最靠近以太网接口的板子部分，你会注意到一个线缆附件，如图 10-1 所示。

![../images/481443_1_En_10_Chapter/481443_1_En_10_Fig1_HTML.png](img/481443_1_En_10_Fig1_HTML.png)

图 10-1 显示连接器所在位置及完全连接的状态

你应该能够向上撬起连接器；这样会产生一个缝隙，你可以将排线穿过去。现在，你可以插入排线了，正确的一面朝向非常重要；它只有一种插入方式。没有凸起针脚的那一面应朝向以太网端口（在我的板子上是蓝色面）。你必须正确操作；否则，摄像头将完全无法工作。正确连接的排线应如图 10-2 所示。

![../images/481443_1_En_10_Chapter/481443_1_En_10_Fig2_HTML.png](img/481443_1_En_10_Fig2_HTML.png)

图 10-2 摄像头连接到开发板

带有连接器的一面应朝向 `USB-C` 端口，你可以在图 10-3 中看到这一点。

![../images/481443_1_En_10_Chapter/481443_1_En_10_Fig3_HTML.png](img/481443_1_En_10_Fig3_HTML.png)

图 10-3 摄像头连接到开发板

现在，你可以通过将 `SenseHat` 放回原位来完成安装，像图 10-4 那样将排线从顶部穿过。

![../images/481443_1_En_10_Chapter/481443_1_En_10_Fig4_HTML.png](img/481443_1_En_10_Fig4_HTML.png)

图 10-4 排线穿过连接，`SenseHat` 已安装

摄像头现已完全连接好，但为了让树莓派识别摄像头，我们还有最后一步：需要更新 `/boot/config.txt` 文件，告诉它启用摄像头。记住，这个文件在 `SD` 卡本身上，你必须将卡取出并插入你自己的电脑，才能更新卡上的 `/boot/config.txt`。你需要像清单 10-1 所示，将 `start_x=1` 这一行添加到你的 `/boot/config.txt` 文件中。你必须从树莓派中取出磁盘，才能在挂载到其他电脑上时访问该文件。

```
start_x=1
```

清单 10-1 在树莓派的 `/boot/config.txt` 中启用摄像头

如果你想快速测试以确保摄像头工作正常，可以登录你的树莓派并运行 `raspistill -o testshot.jpg`；这将拍摄一张图像并将其保存为 `testshot.jpg`，然后通过安全复制（`scp`）将其传回你的电脑，你就可以查看它了。既然我们已经将摄像头安装到了树莓派上，我们就可以开始针对它编写代码了。但在真正深入代码之前，我们需要准备好构建系统，以便能够为树莓派编译 `OpenCV` 库。为了实现这一点，我们将转换思路，使用 `cross` crate 来构建应用程序。

## Cross

在前面的章节中，我们一直在为树莓派执行交叉编译，创建一个支持 `MUSL` 的应用程序。这对于测试或构建底层系统不受你控制的应用程序往往效果很好。`MUSL` 为用户提供了更好的兼容性，并使用库的静态链接来构建和运行应用程序。但在交叉编译方面，我们还有另一个选择，那就是 `glibc`，它已经存在了几十年，对 `x86` 世界有着严格的控制。使用 `glibc` 需要对操作系统有更严格的控制；然而，由于我们将在几章后创建一个包含操作系统和应用程序的可安装 `ISO`，我们将拥有所需的那种严格控制。如果你现在正在使用 `Linux` 系统，使用 `gnu` 编译器可能也有意义。如果你想现在编译应用程序，可以通过更改你的目标来执行此操作（当然，目前可能会失败，因为尚未安装所有必要的库）。

库安装这个概念一直困扰着我们。在本章中，我们将添加 `OpenCV` 库，这意味着我们需要安装更多的库来编译应用程序，以及它们对应的 `musl`/`gnu` 版本来进行交叉编译——要是有个更简单的方法就好了。

幸运的是，确实有。我们将使用一个 `Docker` 容器，其中包含我们编译应用程序所需的所有必要库。`Docker` 是一个很好的解决方案，我们将在最后一章创建自定义 `ISO` 镜像时也会用到它。在前面的章节中，我们结合使用了安装和配置来让应用程序进行交叉编译。这种方法有效，但也意味着如果你是一个开发团队中的一员，你必须确保他们都遵循相同的指令；此外，如果他们在不同的电脑上工作，这会增加混乱。使用本地构建在早期效果很好，但使用 `Docker` 进行交叉编译将帮助我们创建更易于复现的构建，并允许我们以后在构建系统中正确地运行构建（本书不涵盖这部分，但它通常是流程的一部分）。

如果我们自己使用 Docker，会面临一点挑战。虽然我们不得不在复制和编译我们的代码的情况下构建镜像。一旦构建完成，我们就需要连接到该镜像的一个运行中的容器，以取出编译好的产物，然后停止正在运行的镜像。这非常麻烦；幸运的是，有一个 crate 将所有这些逻辑封装成一个简洁易用的 crate，那就是 `cross`。

### Rust 嵌入式 – 跨 Crate

`rust-embedded` 项目在 GitHub 上提供了大量用于嵌入式应用开发的优秀库和教程。`cross` crate 专门设计用于帮助我们为多个系统交叉编译应用程序（[`https://github.com/rust-embedded/cross`](https://github.com/rust-embedded/cross)）。Cross 允许我们在 Docker 镜像中进行交叉编译，并将目标文件输出到本地文件系统。虽然交叉编译器的首次运行可能较慢（因为需要拉取 Docker 镜像），但后续运行会非常快。Cross 的优势在于它提供了交叉编译和添加依赖库的所有好处，而无需苦恼于必须显式地将它们添加到本地系统，也无需被迫包含交叉编译器库。

运行 `cross` 很容易；你需要安装 Docker，不过我们在之前的章节中已经安装好了。然后，在代码清单 10-2 中，我们将安装用于交叉编译的 `cross` 二进制文件。

```
➜ cargo install cross
Updating crates.io index
Package `cross v0.1.6` installed,
```

代码清单 10-2：安装 `cross`

#### 使用 Cross

Cross 使用起来简单得几乎不可思议；它本质上使用与 Cargo CLI 相同的命令。在之前的示例中，我们使用 `cargo build --target armv7-unknown-linux-musleabihf` 进行构建；使用 `cross` 时，我们只需用 `cross build --target armv7-unknown-linux-musleabihf` 构建即可。唯一的例外是它首次启动时，你会看到 Docker 镜像正在下载。你在普通 `cargo` 构建中拥有的相同目标，在 `cross` 中也会拥有。此外，你会得到一个新的文件 `Cross.toml`，用于更多配置。`Cross.toml` 可用于指定要从系统传递到底层 Docker 镜像的环境变量。在代码清单 10-3 中，我们将 `RUST_BACKTRACE` 和一个自定义的 `POSTGRES_URL` 传递到镜像中。（注意：这是一个示例，我们的应用程序不需要这个。）

```
[build.env]
passthrough = [
"RUST_BACKTRACE",
"POSTGRES_URL",
]
```

代码清单 10-3：通过 `Cross.toml` 文件传递的环境变量

在底层，它为每个定义的目标都有一个 Docker 镜像，因此每个镜像都有一个对应的 `Dockerfile`。我们不会 review 这些文件的内容，但如果你想看，这里有两个位置可以查看：

[`https://hub.docker.com/r/rustembedded/cross/tags`](https://hub.docker.com/r/rustembedded/cross/tags) – 这是实际的 Docker Hub 位置，包含所有可用的镜像标签。

[`https://github.com/rust-embedded/cross/tree/master/docker`](https://github.com/rust-embedded/cross/tree/master/docker) – 这个目录包含那些 Docker 镜像的源文件。如果你深入查看其中几个，你会看到他们使用的基础镜像（通常是 Ubuntu）以及他们添加了哪些库。镜像之间通常有相当多的重叠，并且经常为不同的目标引入相同的库。

需要注意标签目录，因为那将是在目标构建时使用的镜像。

#### 自定义

然而，如果我们不能添加自己的库依赖，所有这些都不会很有帮助。我们可以为应用程序做到这一点。在我们之前定义的 `Cross.toml` 中，你可以覆盖 Docker 镜像，为目标应用程序使用自定义 Docker 镜像。你将在 TOML 文件中添加一个 `target.{TARGET_NAME}` 字段以及镜像。在代码清单 10-4 中，我们用一个我们将很快构建的、包含 OpenCV 库的自定义镜像覆盖了 `armv7-unknown-linux-gnueabihf` 的目标。

```
# Custom Library with Authenticator in it
[target.armv7-unknown-linux-gnueabihf]
image = "opencvs-auth:musl"
```

代码清单 10-4：在 `Cross.toml` 文件中覆盖 `armv7-unknown-linux-gnueabihf` 的目标

这创建了我们的自定义镜像。现在无需创建自己的包含 Rust 和 cargo 的 Docker 文件了。最简单的方法是选择一个我们想要使用的基础镜像。由于本章是关于摄像头和使用 OpenCV 的，这些是我们需要与应用程序一起编译的库文件。对我们来说，我们的基础镜像是 `rustembedded/armv7-unknown-linux-gnueabihf` 的一个变体。开箱即用的 Gnu 库使用 Ubuntu 作为基础镜像，但我想改用 Debian，所以我获取了基础镜像，稍作调整，并将其推送到 Docker Hub。这个镜像的 Docker Hub 位置在 [`https://hub.docker.com/repository/docker/nusairat/images/general`](https://hub.docker.com/repository/docker/nusairat/images/general)。

我们将以此作为基础镜像；请记住它只是 arm7 gnu 构建的一个分支。让我们开始为树莓派主应用构建镜像。我们的目标是让它能在 32 位 Arm7 操作系统上运行；为此，你会注意到我们拉取的是 arm 硬浮点 `armhf` 版本的库，而不是 `arm64`。我建议不要试图使用 64 位，因为树莓派上的 64 位支持并不完善或不够好。另外，我们创建的以下 Docker 代码大部分是基于 Paul 博客中的工作，可以在这里找到：[`https://solarianprogrammer.com/2018/12/18/cross-compile-opencv-raspberry-pi-raspbian/`](https://solarianprogrammer.com/2018/12/18/cross-compile-opencv-raspberry-pi-raspbian/)。他还有关于如何为 Pi Zero 交叉编译 OpenCV 的说明。我想确保给予适当的鸣谢；其中有一些细微差别（比如一些重命名）和一些额外的库安装，如果没有他的指导，我可能会花很长时间才能弄明白。

整个文件位于 `rasp-pi-app-master` 文件夹中，但让我们深入了解一下各个部分。在代码清单 10-5 中，我们有来自我之前提到的自定义 GNU Debian 镜像的 `FROM` 标签。这是我们开始每个 `Dockerfile` 的方式。

```
FROM nusairat/cross:arm7-gnu-debian
# FROM nusairat/cross:arm7-musl-debian
```

代码清单 10-5：在 Dockerfile 中，我们应用程序的 `FROM` 指令

在代码清单 10-6 中，我们安装了编译和使用 ArmHf 操作系统及设备所需的 ArmHf 架构。这将是必需的，因为我们引入的库需要编译为 ArmHf，因为那是我们的目标。

```
RUN dpkg --add-architecture armhf
RUN apt-get update && apt-get install -y qemu-user-static
```

代码清单 10-6：在 Dockerfile 中，安装用于编译 ArmHf 架构的二进制文件

然后我们在代码清单 10-7 中安装必要的 Python 库来编译应用程序。虽然我们不会直接使用 Python，但底层的 OpenCV crate 需要它来与 OpenCV 库交互。

```
RUN apt-get install -y python3 python3-pip python3-dev python3-numpy
```

代码清单 10-7：在 Dockerfile 中，安装 Python 和 Python 依赖项

### 为树莓派在 Docker 中编译 OpenCV

#### 安装编译依赖

首先，我们需要安装编译所需的基础 Python 库。

### 在 Dockerfile 中安装 Python 二进制文件

```docker
RUN apt-get install -y python3-dev
RUN apt-get install -y python3-numpy
RUN apt-get install -y python-dev
RUN apt-get install -y python-numpy
#We'll also need libpython for the armhf architecture:
RUN apt-get install -y libpython2-dev:armhf
RUN apt-get install -y libpython3-dev:armhf
```

此外，OpenCV 处理视频时调用的图像操作和编解码库也需要安装。接下来，我们将在 `Listing 10-8` 中安装它们。

### 在 Dockerfile 中安装必要的图像处理库和编解码器

```docker
RUN apt-get install -y libtiff-dev:armhf zlib1g-dev:armhf
RUN apt-get install -y libjpeg-dev:armhf libpng-dev:armhf
RUN apt-get install -y libavcodec-dev:armhf libavformat-dev:armhf libswscale-dev:armhf libv4l-dev:armhf
RUN apt-get install -y libxvidcore-dev:armhf libx264-dev:armhf
# install the default cross compilers from Debian which can be used to create armhf binaries for Raspberry Pi:
RUN apt-get install -y crossbuild-essential-armhf
RUN apt-get install -y gfortran-arm-linux-gnueabihf
# Install CMAKe etc
RUN apt-get install -y cmake git pkg-config wget
```

## 下载与编译 OpenCV

最后，我们开始下载 OpenCV 源码并准备编译。我们使用 `cmake` 来设置 OpenCV 的选项。我主要包含了默认选项以及必要的库。`OPENCV_GENERATE_PKGCONFIG` 对于使用 OpenCV crate 是必需的。这个过程有很多步骤，因此在 `Listing 10-9` 中，我分解了各个步骤。

*   ① 下载 OpenCV 4.1.0 存档并解压。
*   ② 为构建和目录创建必要的环境变量。
*   ③ 运行基于我们配置的 `cmake`，这些配置包括 Python 和必要的库。
*   ④ 编译 OpenCV 库（这将花费一些时间）。

### 在 Dockerfile 中进行下载和 OpenCV 安装

```docker
WORKDIR /root
①RUN mkdir opencv_all && cd opencv_all \
&& wget -O opencv.tar.gz https://github.com/opencv/opencv/archive/4.1.0.tar.gz \
&& tar xf opencv.tar.gz \
&& wget -O opencv_contrib.tar.gz https://github.com/opencv/opencv_contrib/archive/4.1.0.tar.gz \
&& tar xf opencv_contrib.tar.gz \
&& rm *.tar.gz
②# variables required to successfully build GTK+
ENV PKG_CONFIG_PATH /usr/lib/arm-linux-gnueabihf/pkgconfig:/usr/share/pkgconfig
ENV PKG_CONFIG_LIBDIR /usr/lib/arm-linux-gnueabihf/pkgconfig:/usr/share/pkgconfig
# At this point, we can use Cmake to generate the OpenCV build scripts:
RUN cd /root/opencv_all/opencv-4.1.0 \
&& mkdir build && cd build
③WORKDIR /root/opencv_all/opencv-4.1.0/build
RUN cmake -D CMAKE_BUILD_TYPE=RELEASE \
-D CMAKE_INSTALL_PREFIX=/opt/opencv-4.1.0 \
-D CMAKE_TOOLCHAIN_FILE=../platforms/linux/arm-gnueabi.toolchain.cmake \
-D OPENCV_EXTRA_MODULES_PATH=~/opencv_all/opencv_contrib-4.1.0/modules \
-D OPENCV_ENABLE_NONFREE=ON \
-D ENABLE_NEON=ON \
-D ENABLE_VFPV3=ON \
-D BUILD_TESTS=OFF \
-D BUILD_DOCS=OFF \
-D PYTHON3_INCLUDE_PATH=/usr/include/python3.7m \
-D PYTHON3_LIBRARIES=/usr/lib/arm-linux-gnueabihf/libpython3.7m.so \
-D PYTHON3_NUMPY_INCLUDE_DIRS=/usr/lib/python3/dist-packages/numpy/core/include \
-D BUILD_OPENCV_PYTHON2=OFF \
-D BUILD_OPENCV_PYTHON3=ON \
-D BUILD_EXAMPLES=OFF \
# Needed for the rust app
-D OPENCV_GENERATE_PKGCONFIG=ON ..
④#Make the application
RUN make -j16
RUN make install/strip
```

## 最后的文件处理

最后，在 `Listing 10-10` 中，我们将一些文件复制到正确的位置，并复制 OpenCV 包配置文件。这仅仅定义了应用程序的库目录和库启动标志。这是自定义创建的，部分基于我们之前安装的库。我这里没有包含它，只是因为其中一行有 814 个字符长，仅仅是列出了这些库。

*   ① 重命名，因为安装程序没有给它正确的名称。
*   ② 将编译好的 OpenCV 复制到 `/opt` 目录。
*   ③ 复制我们本地版本的包配置文件。
*   ④ 设置 Rust 构建所需的环境变量。

### 在 Dockerfile 中定义最终的文件复制操作

```docker
# Change the name since it was mislabeled by the installer
①RUN cd /opt/opencv-4.1.0/lib/python3.7/dist-packages/cv2/python-3.7/ \
&& cp cv2.cpython-37m-x86_64-linux-gnu.so cv2.so
②## Copy opencv-4.1.0-armhf.tar.bz2 and opencv.pc from your home folder to your Raspberry Pi.
RUN cd /opt \
&& tar -cjvf ~/opencv-4.1.0-armhf.tar.bz2 opencv-4.1.0
③## Creates a Pkg-config settings file
WORKDIR /root
# Copy in the OPENCV from our file system
COPY opencv.pc opencv.pc
# Move the opencv.pc we copied in
RUN mv ~/opencv.pc /usr/lib/arm-linux-gnueabihf/pkgconfig
④# This is where our gnuebihf config will be
ENV PKG_CONFIG_PATH /usr/lib/arm-linux-gnueabihf/pkgconfig/
ENV OPENCV_PACKAGE_NAME /usr/lib/arm-linux-gnueabihf/pkgconfig/opencv.pc
ENV LD_LIBRARY_PATH /opt/opencv-4.1.0/lib
ENV PKG_CONFIG_ALLOW_CROSS 1
```

## 构建 Docker 镜像

# 树莓派OpenCV开发指南

## 构建Docker镜像

这将完成我们的`Dockerfile`，包含了编译 OpenCV 所需的一切，并允许我们从 PC/Mac 交叉编译到 32 位树莓派系统。然而，在我们能用`cross`之前，我们需要先构建 docker 镜像。在`Listing 10-11`中，我们构建 docker 镜像，并将其标记为`opencvs-auth:musl`（与我们之前在`Cross.toml`中引用的标签相同）。

```docker
➜ docker build -t opencvs-auth:musl .
Sending build context to Docker daemon  1.741GB
Step 1/36 : FROM armv7-unknown-linux-musleabihf:debian
---> 33af951b181a
Step 2/36 : RUN dpkg --add-architecture armhf
---> Using cache
---> 661ffd2fde76
...
Step 36/36 : ENV PKG_CONFIG_ALLOW_CROSS 1
---> Running in f7b7742b4571
Removing intermediate container f7b7742b4571
---> 58e0118e604e
Successfully built 58e0118e604e
Successfully tagged opencvs-auth:musl
Listing 10-11
为我们用于创建应用程序构建环境的自定义镜像执行 Docker 构建
```

## 执行交叉编译

现在我们可以在交叉构建中使用这个镜像了。在`Listing 10-12`中，我们运行`cross`，目标为`armv7-unknown-linux-gnueabihf`，如果你做的一切都正确，它应该会成功交叉编译。

```bash
➜ cross build --target=armv7-unknown-linux-gnueabihf
Compiling libc v0.2.66
Compiling autocfg v1.0.0
Compiling proc-macro2 v1.0.8
...
Compiling rasp-app v0.1.0 (/project)
Finished dev [unoptimized + debuginfo] target(s) in 7m 19s
Listing 10-12
使用我们之前创建的镜像进行交叉编译构建
```

## 查看编译结果

交叉编译的结果会输出到本地目录结构，就像你使用标准的`cargo`构建一样。你可以在`Listing 10-13`中查看结果目录结构。

```bash
➜ ls -al target/armv7-unknown-linux-gnueabihf/debug
total 246576
drwxr-xr-x   10 jnusairat  334330370        320 Feb 11 21:50 .
drwxr-xr-x    3 jnusairat  334330370         96 Feb 11 21:42 ..
-rw-r--r--    1 jnusairat  334330370          0 Feb 11 21:42 .cargo-lock
drwxr-xr-x  161 jnusairat  334330370       5152 Feb 11 21:42 .fingerprint
drwxr-xr-x   27 jnusairat  334330370        864 Feb 11 21:42 build
drwxr-xr-x  403 jnusairat  334330370      12896 Feb 11 21:50 deps
drwxr-xr-x    2 jnusairat  334330370         64 Feb 11 21:42 examples
drwxr-xr-x    3 jnusairat  334330370         96 Feb 11 21:48 incremental
-rwxr-xr-x    1 jnusairat  334330370  113688176 Feb 11 21:50 rasp-app
-rw-r--r--    1 jnusairat  334330370        553 Feb 11 21:50 rasp-app.d
Listing 10-13
查看我们的构建输出
```

最终生成的文件大小为 113 MB（如果你的应用程序中配置了 OpenCV crate）。我们目前还没有完全配置好，但我希望我们先把应用程序编译准备好，这样当我们开始下一章节的构建时，你也可以开始进行测试。既然万事俱备，我们别浪费时间，马上开始构建应用程序吧。

## OpenCV 计算机视觉

在深入编码之前，让我们先详细讨论一下 OpenCV 是什么。OpenCV 最初由英特尔在 1990 年代设计，于 1999 年发布，旨在帮助实现实时计算机视觉。计算机视觉不仅仅是从计算机捕获帧并将其记录到文件或显示在另一个屏幕上。其目的是允许对摄像头记录的视频进行处理和分析。最初，这主要用于分析对象以及从视频中提取边缘、线条和进行 3D 建模。本质上，计算机将能够分析并向用户描述它“看到”的内容。计算机可以描述形状、颜色等。这种应用对于监控、辅助视障人士乃至国防都非常有用。几十年来，计算机视觉已发展到利用深度学习和其他先进算法来识别人脸和你周围的世界。摄像头已成为一个非常强大的工具，因为它们现在相对便宜，意味着你可以轻松拥有多个摄像头，并对周围环境有相当多的了解。例如，特斯拉仅使用车身周围的摄像头来运行其自动驾驶系统。

虽然我们不会创建像那样先进的东西，但只要有足够的编码、处理和存储能力，在你的树莓派上运行 OpenCV 系统的潜在应用是无限的。这为我们打开了一扇门，让我们能用不到 100 美元的硬件创建一个强大的应用程序。

### 安装 OpenCV

我们之前为 Docker 构建安装了 OpenCV，但没有为本地环境安装。虽然我们编译树莓派应用程序时不需要这个，但它对于测试目的很有用，而且由于 OpenCV 不是平台相关的，我们可以在本地和树莓派上使用这段代码。在本地运行时，它会使用你计算机的内置摄像头（假设你有一个）。在 OSX 上最简单的安装方法是使用 brew；你可以通过 `brew install opencv` 来执行该安装。在其他平台上安装 OpenCV 有相当多的不同说明；你可以在 [`https://docs.opencv.org/`](https://docs.opencv.org/) 站点上搜索，找到适用于你所用平台的安装说明。

现在让我们将 OpenCV 添加到我们应用程序的 `Cargo.toml` 中。这个 Rust crate 可用于任何高于 3.2 版本的 OpenCV；我们将以最新的 OpenCV 4.x 为目标；因此，在清单 10-14 中，我们将该功能包含在我们的构建中。

```
# For writing out EXIF data
#rexiv2 = "0.9.0"
[dependencies.opencv]
version = "0.29"
default-features = false
features = [
"opencv-4",
"buildtime-bindgen",
]
```

清单 10-14 在 `Cargo.toml` 中添加了附加功能的 OpenCV crate

除了 OpenCV 4 crate，我们还包含了 `buildtime-bindgen` 功能。此模块仅在 Windows 或 OSX 上构建时用于开发；一旦你准备好部署到树莓派，就可以将其移除或至少注释掉（尽管保留它也不会有任何问题）。

### 运行应用程序

让我们回顾一下我们计划用 OpenCV 系统构建什么；我们的应用程序不会太高级，但也不是最基础的那种。这个应用程序将做以下事情：
*   从连接的摄像头捕获视频。
*   显示到本地屏幕（用于开发）。
*   在屏幕上运行人脸识别。
*   分块录制视频。
*   在检测到人脸时，以给定时间间隔保存一张图像。
*   在录制的视频上显示当前日期和时间。

所有这些都将提供关于如何创建你自己的单摄像头捕获应用程序的丰富信息。代码将主要集中在一个函数中，但我们会将讨论分解成可用的部分；你随时可以参考源代码查看完整的代码清单。

我们将要编写的大部分代码将位于一个文件中，即 `src/camera/video.rs` 文件。在清单 10-15 中，我们进行了导入，主要是从 `opencv` crate 导入。

```
use std::{thread, time::Duration};
use opencv::{
    core,
    highgui,
    imgproc,
    objdetect,
    prelude::*,
    types,
    videoio,
};
use opencv::videoio::{VideoCapture, VideoWriter};
use opencv::objdetect::CascadeClassifier;
use opencv::calib3d::UndistortTypes;
```

清单 10-15

用于视频捕获的导入，位于 `src/camera/video.rs`

## 函数框架与捕获前准备

应用程序的大部分功能将在 `run_face_detect` 函数中，我们将传入一个布尔值，用于决定是否打开一个窗口来查看我们正在录制的内容。这对于在本地调试很有用，但我们不希望它在树莓派上运行，因为我们没有连接用于查看的设备。在清单 10-16 中，我们给出了这个大纲。

```
const MINUTES_BETWEEN_IMAGES: i64 = 1;
const MINUTES_BETWEEN_NEW_VIDEO: f64 = 0.5;
const FPS_FACTOR: f64 = 0.5;
// can run a Haar Cascade on the image
pub fn run_face_detect(show_window: bool) -> opencv::Result {
    info!("Start face detection ...");
    loop { }
}
```

清单 10-16

我们函数的框架大纲，位于 `src/camera/video.rs`

循环将是我们持续运行视频捕获和处理的地方；在此之前，我们需要进行一些循环之前发生的设置。我们必须初始化几样东西：

*   用于显示输出的窗口
*   要从中捕获的摄像头
*   初始化我们的写入器以将视频捕获到文件
*   初始化我们的人脸检测

我们将在以下章节中逐一处理这些内容，因此部分代码将位于循环之前，其他部分位于循环之内；我会在需要时指出代码的位置。

## 捕获视频

让我们从捕获摄像头内容开始；这需要我们让 OpenCV 连接到摄像头并从中读取内容。在清单 10-17 中，我们从捕获设备的索引捕获内容。默认是 0，由于我们只从一个摄像头捕获，我们可以将其设置在那里。下一个参数是读取器实现；可以是 `DSHOW`、`MSFMF` 或 `V4L`，但我们再次使用默认的 `ANY`。

```
let mut cam = videoio::VideoCapture::new_with_backend(0, videoio::CAP_ANY)?;
// 0 is the default camera
// Open the camera
let opened = cam.is_opened()?;
if !opened {
    panic!("Unable to open default camera!");
}
```

清单 10-17

摄像头初始化，位于 `src/camera/video.rs`

然后在循环内部，我们将逐帧捕获视频。捕获每一帧后，你可以将其写回文件，或者对其进行后处理；此时真的取决于用户（我们稍后会两者都做）。在清单 10-18 中，我们逐帧从摄像头捕获。

```
let mut frame = Mat::default()?;
cam.read(&mut frame)?;
// Sleeps in case there is no screen coming
if frame.empty().unwrap() {
    debug!("frame empty? camera not initialized?");
    thread::sleep(Duration::from_secs(50));
    continue;
}
```

清单 10-18

将视频内容捕获到帧中，位于 `src/camera/video.rs`

你会注意到我们检查该帧是否有宽度；如果没有，我们等待 50 秒然后重试。原因是如果没有宽度，那可能是因为摄像头还没有启动，或者某个 I/O 操作暂时阻塞了它，给予延迟可以给系统时间让摄像头准备就绪。我们稍后将操作这个帧。

## 显示到摄像头

接下来，让我们加入摄像头监视器。除非我们想在调试时观看视频录制的输出，否则这不是必需的；因此，为什么我们要将所有这些调用包装在一个 `if` 标志中？理想情况下，您应该通过命令行参数打开此功能，默认值为 `false`。显示完全由 `opencv::highgui` 库驱动。在代码清单 10-19 中，我们初始化了对该库的调用。

```
let window = "video capture";
if show_window {
    highgui::named_window(window, 1)?;
}
// 代码清单 10-19
// 初始化调用以打开窗口捕获视频，位于 src/camera/video.rs
```

然后在循环内部，我们将帧传递给在代码清单 10-20 中创建的窗口。

```
if show_window {
    highgui::imshow(window, &frame)?;
    // 可用于短暂延迟
    if highgui::wait_key(10)? > 0 {
        break;
    }
}
// 代码清单 10-20
// 显示捕获的视频窗口，位于 src/camera/video.rs
```

至此，我们已经让摄像头捕获视频并将其返回到监视器；然而，我们仍未对视频进行任何处理。

## 捕获面部识别

现在让我们改变这一点，并对我们收到的视频帧应用一些处理，以便能够检测到人脸。我们将使用 OpenCV 和 Haar 级联，不仅要检测屏幕上显示的是否是人脸，还要确定这些人脸的位置并在其周围绘制矩形。这通常也通过深度学习来完成；使用深度学习，您还必须执行训练部分，这实际上需要相当多的工作，不仅在于确定您要查找的内容，还在于模式差异的容差。本书中我们没有时间涵盖训练内容，但我们有时间介绍如何使用预训练的级联算法。为此，我们将使用预训练的人脸检测算法应用于我们的帧以检测人脸。

虽然人脸检测的科学相对较新，但其背后的数学已有超过一个世纪的历史。神经网络最初由亚历山大·贝恩和威廉·詹姆斯分别于 1873 年和 1890 年提出。他们提出了神经元如何协同激发的理论基础，这也是当今神经网络的大部分基础。神经网络有多种类型，从时序神经网络到卷积网络。卷积神经网络使用数学运算来产生神经网络的输出。对于我们的人脸检测，我们将使用类似的东西；我们将使用所谓的 Haar 特征来执行人脸检测。Haar 特征就像卷积神经网络中的内核，只是 Haar 特征是手动训练和计算的。

Haar 序列最初由匈牙利数学家阿尔弗雷德·哈尔于 1909 年提出理论。他为方波函数之间的空间创建了一个正交系统。随后，保罗·维奥拉和迈克尔·琼斯在他们 2001 年的论文《Rapid Object Detection Using a Boosted Cascade of Simple Features》中将这些概念结合在一起。Haar 特征的基础是使用水平线和垂直线之间的黑白（或灰度）差异来计算模式。

如果您思考一下自己的脸部及其阴影，我们的脸上有天然的水平和垂直线条。您基本上有三种不同类型的特征。边缘特征是指一边暗另一边亮的地方；您可以将眉毛或鼻子视为一个例子。您还有线特征，即一边亮、中间暗、另一边亮；闭合的嘴唇就是一个例子。所有这些特征都可以垂直或水平工作。您甚至可以拥有四个矩形特征。这种简化的作用是将我们所有的计算减少为最多查看四个像素（边缘有 2 个，线有 3 个，矩形有 4 个）。以图 10-5 中我们美丽的模特（也就是我的妻子）为例。这是她的灰度图像。

![../images/481443_1_En_10_Chapter/481443_1_En_10_Fig5_HTML.jpg](img/481443_1_En_10_Fig5_HTML.jpg)

图 10-5

显示原始图片

现在让我们基于边缘和线特征，为相当多的像素绘制一些线条；在图 10-6 中，白色将代表较亮的区域，黑色将代表较暗的区域。

![../images/481443_1_En_10_Chapter/481443_1_En_10_Fig6_HTML.jpg](img/481443_1_En_10_Fig6_HTML.jpg)

图 10-6

显示带有边缘/线特征的原始图片
```

# 人脸识别与视频处理

在纯黑白图像中，这些将只是零或一。然而，人脸通常并非清晰可辨的黑白，因此我们使用灰度。在一个 24x24 像素的窗口中，我们可以接收到超过 160,000 个特征；这处理起来相当多，无法实时使用。但借助维奥拉-琼斯算法，我们可以将其分解为 6000 个特征；您甚至可以使用 200 个特征达到 95%的准确率。这是因为大多数视频中，人脸并不是主要出现的成分；大部分是可以消除的外部噪音。他们进行优化的方式是通过 6000 多个特征运行 38 个阶段。在每个阶段，如果没有检测到任何东西，那么分类器就转向图像的另一部分。因此，要在前面的图像中找到一张脸，您可能会看到它经过帧的不同部分而没有找到脸。有趣的是，前五个阶段会检查 111 个特征，分别在每个阶段分配为 1-10-25-25-50 个特征。其理念是在大部分是空白区域的地方快速失败。正是这种优化使得分类器非常快，能够实时运行。这是我们接下来将要编写的用于创建人脸检测的代码的基础。¹⁴

## 使用训练好的级联

使用这个逻辑，您不仅可以创建人脸识别，甚至可以创建情绪识别，或者判断某人是否在微笑。所有这些都基于模式计算。正如我们之前所说，这些都是手动训练的算法，并且许多此类算法已公开发表供公众使用。OpenCV 发布了一份我们可以用于应用程序的 Haar 级联列表；它们发布在 `https://github.com/opencv/opencv/tree/master/data/haarcascades`。对于我们的应用程序，我们将使用 `haarcascade_frontalface_alt.xml`；您应该将其下载到我们的本地文件系统中。在代码清单 10-21 中，我们加载这个分类器以便将其应用于我们的人脸。

```rust
if !std::path::Path::new(&haar_cascade_file).exists() { panic!("Haar Cascade is needed!"); }
let mut face = objdetect::CascadeClassifier::new(&haar_cascade_file)?;
// 代码清单 10-21
// 将 Haar 级联加载到我们的应用程序中，位于 src/camera/video.rs
```

## 运行级联分类器

现在我们已经得到了级联分类器，接下来只需将其应用到我们的分类器上。请记住，即使是我们安装的这款廉价相机也是彩色的，正如我们刚才提到的，分类器在进行变量计算时使用的是灰度图像。因此，在对视频帧运行分类器之前，我们需要先将帧转换为灰度图像。此外，高分辨率相机拥有更多像素，虽然这可能会提高准确性，但也会让人脸检测器处理每张图像的时间更长。因此，除了将图像转换为灰度外，我们还要减小所处理视频帧的尺寸。在清单 10-22 中，我们将其转换为灰度，然后调整图像尺寸，传入灰度颜色值。

*   ① 将视频帧转换为灰度图像。
*   ② 将灰度帧缩小到更易于处理的较小尺寸。
*   ③ 使用的缩放因子；这里我们传入 `.25`，因此图像缩小到原来的 1/4。

```rust
let mut gray_frame = Mat::default()?; ①
imgproc::cvt_color(
    &frame,
    &mut gray_frame,
    imgproc::COLOR_BGR2GRAY,
)?;
// 调整图像大小。
// resize 函数将图像 src 缩小或放大到指定大小。
let mut reduced = Mat::default()?; ②
imgproc::resize(
    &gray_frame,
    &mut reduced,
    core::Size {
        width: 0,
        height: 0
    },
    0.25f64, ③
    0.25f64,
    imgproc::INTER_LINEAR
)?;
```

清单 10-22：将视频帧转换为灰度并调整尺寸，位于 `src/camera/video.rs`

`reduced` 变量现在包含了我们缩小后的灰度图像。我们现在可以使用基于 Haar 级联分类器创建的 `face` 对象，在其上运行人脸检测匹配器。如果找到匹配项，它将为视频帧中匹配到的每个人脸返回一组矩形框。这个集合不仅能告诉我们视频帧中是否有人脸，还能告诉我们人脸的位置。这将使我们能够动态地创建一个在应用程序中可见的矩形边界框。在清单 10-23 中，我们使用找到的坐标将边界框应用到原始全尺寸的彩色视频帧上。

```rust
let mut faces = types::VectorOfRect::new();
face.detect_multi_scale( ①
    &reduced,
    &mut faces,
    1.1,
    2,
    objdetect::CASCADE_SCALE_IMAGE,
    core::Size {
        width: 30,
        height: 30
    },
    core::Size {
        width: 0,
        height: 0
    }
)?;
```

清单 10-23：将人脸的边界框应用于视频帧，位于 `src/camera/video.rs`

*   在视频帧上运行人脸检测，检测不同大小的人脸，并为其返回一个矩形列表。
*   由于之前我们将图像缩小了 1/4，因此需要将坐标乘以因子 4 来计算平方坐标。
*   在原始视频帧上绘制一个矩形。

现在我们有了一个可以工作的人脸检测器。事实上，如果你在启用 `show_window` 的情况下运行它，你会看到人脸边界框动态出现，并会跟随你的脸在摄像头前移动。你可以移动脸部来看看 Haar 级联分类器的局限（它不太擅长检测侧脸）。

## 保存视频内容

现在我们已经有了摄像头捕获图像并运行人脸识别软件的功能，但除此之外，它对视频没做太多处理，只是让我们能够实时观看。此外，我们创建了整个后端，其主要目的就是捕获视频。那么，让我们给后端视频一些东西来捕获吧。在本节中，我们将保存视频。这部分要正确捕获可能有点棘手。你需要确保捕获的视频帧与写入的输出速率一致。由于你不仅仅是获取捕获的视频并立即将其转储到新文件中，所以还会有延迟。我们将尽力使其流畅，尽管我也注意到使用时存在一些延迟。不过，OpenCV 自带创建新视频所需的所有库，因此我们无需依赖其他任何东西来保存捕获的视频。为此，我们需要了解一些关于我们要创建的视频的信息：

*   高度
*   宽度
*   帧率
*   编解码器

前三项相对简单；由于我们没有对视频帧进行永久性的尺寸调整，我们将直接使用接收到的视频的高度和宽度。帧率我们也从正在读取的视频中获取，但会对其应用一个因子以使时间看起来更平滑。你可能需要自己设置这个因子。在清单 10-24 中，我们使用这三个因子来创建 `size` 和 `fps` 变量。

```rust
let width = cam.get(videoio::CAP_PROP_FRAME_WIDTH).unwrap();
let height = cam.get(videoio::CAP_PROP_FRAME_HEIGHT).unwrap();
let fps = cam.get(videoio::CAP_PROP_FPS).unwrap() * FPS_FACTOR;
info!("摄像头设置 : {:?} x {:?}，帧率 {:?} fps", width, height, fps);
// 输出尺寸
let size = core::Size {
    width: width as i32,
    height: height as i32
};
```

清单 10-24：计算视频的尺寸和 FPS，位于 `src/camera/video.rs`

对于编解码器，我们可以使用多种编解码器；但是，我们必须选择最适合你工作系统的编解码器；对于我们的系统，我使用 H264 编解码器，因为该编解码器受到网络浏览器的广泛支持，将来你可能希望从 Web 上查看视频。你可以使用的编解码器种类繁多；完整列表在 `fourcc` 页面 `www.fourcc.org/codecs.php` 上。我在清单 10-25 中创建了一个辅助方法来生成我们应用程序所需的 `four-CC` 代码。

```rust
fn fourcc() -> i32 {
    videoio::VideoWriter::fourcc('m' as i8, 'p' as i8,'4' as i8,'v' as i8).unwrap()
}
```

清单 10-25：`fourcc` 代码，位于 `src/camera/video.rs`

此外，对于文件名，我们将在清单 10-26 中使用基于日期/时间的动态名称。我们本可以使用 UUID，但在这种情况下，我更喜欢在调试时使用更具可读性的名称。

```rust
fn create_file_name() -> String {
    let now: DateTime = Utc::now();
    let date = now.format("%d.%m.%Y_%H.%M.%S");
    format!("{}/video-{}.mp4", media_dir, date)
}
```

清单 10-26：动态创建视频文件名，位于`src/camera/video.rs`

在开始循环之前，初始化写入器。写入器将启动一个文件，该文件将根据我们提供的尺寸、帧率和编解码器进行编码。另外，我们不想向服务器发送巨大的文件，因此我们将文件按设置为常量变量的动态增量进行分块。我建议分成 15-30 分钟的块；这完全取决于你，尽管对于测试来说，30 秒到一分钟更容易。在清单 10-27 中，我们设置了视频写入器的初始化起始部分；这些字段随后被传递给`handle_video`函数。

### 初始化视频写入器

```rust
let mut writer = videoio::VideoWriter::new(create_file_name().as_str(), fourcc(), fps, size, true)?;
// 帧率（每秒帧数），乘以一分钟时长，再乘以新建视频间隔的分钟数
let frames_per_file = fps * ONE_MIN_IN_SECONDS * MINUTES_BETWEEN_NEW_VIDEO;
info!("每个文件将创建 {:?} 帧", frames_per_file);
```

清单 10-27：初始化视频写入器，代码位于`src/camera/video.rs`

在`handle_video`函数（清单 10-28）中，我们使用变量`i`来计数已检测到的帧数，以便知道何时保存视频并开始录制新的视频。

```rust
let mut i : f64 = 0f64;
let mut start_time: DateTime = Utc::now();
let mut file_name = "none".to_string();
loop {
```

清单 10-28：启动视频捕获循环，代码位于`src/camera/video.rs`

最后，当我们设定的`frames_per_file`变量等于已处理的帧数（`i`）时，我们将关闭视频文件写入器（通过`release`），这将触发所有内容保存到该文件名，然后启动一个新的写入器（清单 10-29）。

*   ① 将帧写入视频写入器。

*   ② 释放视频锁，将内容刷新到文件系统。

*   ③ 使用一个新的、应该是唯一的文件名创建一个新的视频写入器。

*   ④ 每处理一帧，计数器递增。

```rust
writer.write(&mut frame)?;
fn record(writer: &mut VideoWriter, frames_per_file: f64, size: core::Size, fps: f64,
i: &mut f64, start_time: &mut DateTime,
mut frame: &mut Mat, file_name: &mut String) -> opencv::Result {
// 将帧写入本地文件
writer.write(frame)?; ①
if *i == frames_per_file {
info!("创建文件：从 {:?} 到 {:?}", start_time, Utc::now());
writer.release()?; ②
*file_name = create_file_name();
*writer = videoio::VideoWriter::new(&file_name.as_str(), fourcc(), fps, size, true)?; ③
*start_time = Utc::now();
*i = 1f64;
}
else {
*i = 1f64 + *i; ④
}
Ok(())
}
```

清单 10-29：将视频保存到文件并开始新文件，代码位于`src/camera/video.rs`

这段代码位于我们创建的循环末尾，但现在我们保存到文件系统的视频中，人物面部周围会带有矩形框。

### 在视频上添加文本

稍后观看视频时，如果能知道录制的日期/时间可能会很方便。除了边界框，我们还将在屏幕上显示日期/时间（如果你想更进一步，甚至可以添加温度）。我们使用清单 10-30 中的`put_text`命令将文本应用到屏幕上。你可以传递很多选项，包括字体、位置和文本颜色。在清单 10-30 中，我们将主要使用默认值。

*   ① 日期时间格式。

*   ② 屏幕上显示的位置；这是开始显示的 x/y 坐标。

*   ③ 要选择的字体；我们选择标准的普通 QT 字体。

*   ④ 要选择的 RGB 颜色，但该字段以反向字节顺序设置，即 BGR。这里将是红色。

*   ⑤ 是否翻转图像。

```rust
let now: DateTime = Utc::now();
let date = format!("TS: {}", now.format("%d/%m/%Y %H:%M.%S")); ①
// Scalar 表示颜色 / true 表示原点在左下角
let point = core::Point::new(10, 20); ②
imgproc::put_text(&mut frame,
date.as_str(),
point,
highgui::QT_FONT_NORMAL, ③
0.8,
// BGR 顺序，与 RGB 相反
core::Scalar::new(0., 0., 255., 0.), ④
2,
imgproc::LINE_8,
false)?; ⑤
```

清单 10-30：在帧上绘制日期/时间，代码位于`src/camera/video.rs`

在图 10-7 中，你可以大致了解当屏幕上检测到人脸时将要录制的画面，其中也会出现日期和时间戳。

![显示带有人脸边界框和日期时间戳的图片](../images/481443_1_En_10_Chapter/481443_1_En_10_Fig7_HTML.jpg)

**图 10-7**：显示带有人脸边界框和日期时间戳的图片

### 保存图像内容

最后，让我们看一个仅将一帧保存为图像的示例。大部分工作只是为了给我们一个保存图像的示例。我不希望每秒甚至每小时都保存一张图像；我们将在每次检测到人脸时保存图像。这里的代码对于何时保存有一定的主观判断。清单 10-31 中保存图像的规则是：如果在一帧中检测到人脸，并且我们在预设的`MINUTES_BETWEEN_IMAGES`变量定义的时间内没有看到人脸，我们将保存图像，然后重置`last_face_detect_time`。

*   ① 检查帧中是否找到人脸。

*   ② 获取下一张图像的时间；这是根据上次检测到的时间加上我们的持续时间计算的。

*   ③ 通过检查下一张图像的时间是否已过，来判断是否应该保存。

*   ④ 创建一个动态文件名，就像我们为视频所做的那样，并保存它。

*   ⑤ `else`分支用于树莓派首次启动/重启时保存图像的用例。

```rust
if !faces.is_empty() { ①
// 发送已检测到人脸的信号
send(&mut face_tx, true);
// 这是否是我们一分钟内的第一个人脸？如果是，则同时保存一张图像。
// 这部分仅在启动时需要
debug!("图像：每隔 {:?} 分钟检查一次人脸", MINUTES_BETWEEN_IMAGES);
match last_face_detect_time {
Some(last_face_time) => {
let next_image_time = last_face_time + chrono::Duration::minutes(MINUTES_BETWEEN_IMAGES); ②
info!("图像：上次时间：{:?} / 下次检测时间：{:?}", last_face_time, next_image_time);
if Utc::now() > next_image_time { ③
info!("图像：保存图像");
if save_image(&frame).is_err() { ④
warn!("将图像保存到文件系统时出错");
}
// 重置时间
last_face_detect_time = Some(Utc::now());
}
},
None => { ⑤
// 首次检测到，保存它
info!("图像：保存第一张图像");
if save_image(&frame).is_err() {
warn!("将图像保存到文件系统时出错");
}
last_face_detect_time = Some(Utc::now());
}
};
}
```

清单 10-31：保存图像并重新启动图像写入器，代码位于`src/camera/video.rs`

虽然 OpenCV 会成功为我们创建 JPEG 图像，但它不会在创建时添加任何 EXIF 数据；为了做到这一点，我们需要使用 `rexiv2` 库。`rexiv2` 库封装了两个外部库 `gexiv2` 和 `exiv2`；这些库需要在交叉编译器上以及你的树莓派本身上安装。我们这里不涵盖这些内容，但我想回顾一下使其工作的代码。通过这个，你可以为图像设置多个标签，然后库会将这些信息写入图像。在清单 10-32 中，我们只写了“Make”，但你可以提供尽可能多的信息。

*   ① 为图像创建一个唯一的名称；这是基于时间戳的。
*   ② 设置图像创建的参数。
*   ③ OpenCV 将帧写入图像文件。
*   ④ 设置 Exif 元数据的 Make 部分。
*   ⑤ 保存文件。

```rust
use crate::errors::MyResult;
fn save_image(frame: &Mat) -> MyResult {
    use rexiv2::Metadata;
    info!("图像：保存图像");
    let image_name = create_image_name(); ①
    let mut params = opencv::types::VectorOfint::new();
    params.push(opencv::imgcodecs::IMWRITE_JPEG_OPTIMIZE); ②
    // 需要电脑上安装了 gexiv2 才能工作
    opencv::imgcodecs::imwrite(image_name.as_str(), &frame, &params).unwrap(); ③
    match opencv::imgcodecs::imwrite(image_name.as_str(), &frame, &params) {
        Ok(_) => {
            // 现在保存元数据
            if let Ok(meta) = Metadata::new_from_path(image_name.as_str()) {
                // 在 main.rs 中定义
                meta.set_tag_string("Exif.Image.Make", crate::APP_NAME); ④
                meta.save_to_file(image_name).unwrap(); ⑤
            }
        },
        Err(e) => {
            error!("写出文件时出错 :: {:?}", e);
            return Ok(false);
        }
    };
    Ok(true)
}
```

**清单 10-32**

调用我们一直编写的 `run_face_detect`，代码位于 `src/camera/video.rs`

#### 调用视频处理

最后一步是从主应用程序中调用这个功能；我们将再次使用 `tokio` 来生成进程；我们将在 `camera` 库的 `mod.rs` 内部创建一个调用，以调用我们刚刚处理的函数。这样，你就可以将实际调用作为单行代码放在 `main::run` 函数中。在清单 10-33 中，我们将生成一个异步进程来运行人脸检测器。

```rust
use crate::manager::{FaceTx};
const VIDEO_DIR: &str = ".";
pub fn run_video_capture(mut face_tx: FaceTx) {
    use tokio::task;
    debug!("Start spawn process ..");
    task::spawn_blocking(move || {
        // I want to see me
        debug!("Spawning ...");
        match video::run_face_detect(face_tx, false) {
            Err(err) => {
                error!("Error processing the face :: {:?}", err);
            },
            Ok(_) => {}
        }
    });
}
```

清单 10-33
调用我们一直在编写的 `run_face_detect`，位于 `src/camera/video.rs`

你会注意到我在这里做了错误捕获；这在一定程度上是重要的，因为可能出现各种原因的 `OpenCV` 错误。大多数原因与能够打开摄像头或监视器窗口有关。你可以在其中添加一些重试逻辑，但这将留给你自己实现。

## 部署到树莓派

完成摄像头功能的编码后，我们会想要部署并运行它。如果你现在就尝试这样做，你会感到失望；它会失败并出现如清单 10-34 所示的错误。

```
./rasp-app: error while loading shared libraries: libopencv_calib3d.so.4.1: cannot open shared object file: No such file or directory
```

清单 10-34
在树莓派上运行应用程序

这个错误是因为树莓派上没有安装 `OpenCV 4`，这是我们还需要安装的另一个库。这个库的安装过程将比我们其他的安装更耗时（总共需要一个多小时）。为了使其工作，我们将安装几个支持 `OpenCV` 的库，然后从源代码安装和配置 `OpenCV`。

首先，让我们增加交换空间的大小；通常设置为 100，但为了构建 `OpenCV`，将其增加到 2048 会让我们的工作更轻松。在清单 10-35 中，我们将执行 `sudo vi /etc/dphys-swapfile` 并将其大小增加到 2048。

*   ① 这是要搜索以调整大小的行。

```
pi@raspberrypi:~ $ sudo vi /etc/dphys-swapfile
...
# set size to absolute value, leaving empty (default) then uses computed value
#   you most likely don't want this, unless you have a special disk situation
CONF_SWAPSIZE=2048 ①
...
```

清单 10-35
增加交换空间的大小

接下来，我们必须添加一些库来使 `OpenCV` 为我们工作；这些库大多帮助我们创建视频、图像等。还有一些有助于显示的额外文件我们不会安装，因为我们没有将显示器连接到树莓派。在清单 10-36 中，我们安装了所需的额外库。

*   ① 用于构建和打包已编译应用程序的标准库。
*   ② 用于使用和保存 `JPEG` 文件的库。
*   ③ 视频 `IO` 包和视频流所需的库。
*   ④ `OpenCV` 中操作（主要是矩阵操作）所需的库。

```
pi@raspberrypi:~ $ sudo apt-get install -y build-essential cmake pkg-config ①
pi@raspberrypi:~ $ sudo apt-get install -y libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev ②
pi@raspberrypi:~ $ sudo apt-get install -y libavcodec-dev libavformat-dev libswscale-dev libv4l-dev ③
pi@raspberrypi:~ $ sudo apt-get install -y libxvidcore-dev libx264-dev
pi@raspberrypi:~ $ sudo apt-get install -y libatlas-base-dev gfortran ④
```

清单 10-36
安装必要的库；这将需要大约 5 分钟

现在，在清单 10-37 中，让我们安装稍后在构建中将引用的 `python` 库。

```
pi@raspberrypi:~ $ sudo apt-get install -y python3-dev
pi@raspberrypi:~ $ sudo apt-get install -y python3-numpy
```

清单 10-37
安装 `python` 库；这将需要大约 2 分钟

我们还可以在那里设置更多内容，但这将留给你去实现。此外，你会注意到 `GPS` 遗憾地缺失了。我们可以采取多种选项来使其工作。有一些服务器会根据 `IP` 地址给你你的位置；有些收费，有些有速率限制。还有一种能力是使用你周围的 `Wi-Fi` 位置来获取你的 `GPS` 坐标，但我从未能让其工作，所以我没有包含代码。最后也是最好的选择是，你可以为你的树莓派购买一个 `GPS HAT`。

## OpenCV 安装

### 第10章 安装OpenCV

现在我们已准备好一切，可以实际下载并安装 OpenCV 了。我们安装的版本需要与之前通过`交叉构建工具`创建 Docker 镜像时使用的版本相同。在本书中，我们使用的是 4.1.0。为了构建 OpenCV，我们需要下载并安装`opencv`和`opencv_contrib`；我们将下载它们并将内容解包到清单 10-38 中。

```
pi@raspberrypi:~ $ mkdir opencv_all && cd opencv_all \
&& wget -O opencv.tar.gz https://github.com/opencv/opencv/archive/4.1.0.tar.gz \
&& tar xf opencv.tar.gz \
&& wget -O opencv_contrib.tar.gz https://github.com/opencv/opencv_contrib/archive/4.1.0.tar.gz \
&& tar xf opencv_contrib.tar.gz \
&& rm *.tar.gz
清单 10-38
下载 OpenCV 和 OpenCV Contrib 并解包内容；这将需要大约 2 分钟
```

要安装该应用程序，我们将创建一个构建目录，配置它，然后编译并安装应用程序。为此，在清单 10-39 中，我们将首先创建一个构建目录并切换到该目录。

```
pi@raspberrypi:~ $ cd opencv-4.1.0 && mkdir build && cd build
清单 10-39
创建目录并切换到该目录
```

现在我们将使用之前安装的`cmake`来创建我们的 makefile 和配置。环境参数将模仿我们之前在`cross`中所做的；主要区别在于我们将把它安装到`/usr/local`。在清单 10-40 中，我包含了此配置。

```
pi@raspberrypi:~ $ cmake   -D CMAKE_BUILD_TYPE=RELEASE \
-D CMAKE_INSTALL_PREFIX=/usr/local \
-D OPENCV_EXTRA_MODULES_PATH=~/opencv_all/opencv_contrib-4.1.0/modules \
-D OPENCV_ENABLE_NONFREE=ON \
-D ENABLE_NEON=ON \
-D ENABLE_VFPV3=ON \
-D BUILD_TESTS=OFF \
-D BUILD_DOCS=OFF \
-D INSTALL_PYTHON_EXAMPLES=OFF \
-D BUILD_EXAMPLES=OFF \
-D PYTHON3_INCLUDE_PATH=/usr/include/python3.7m \
-D PYTHON3_LIBRARIES=/usr/lib/arm-linux-gnueabihf/libpython3.7m.so \
-D PYTHON3_NUMPY_INCLUDE_DIRS=/usr/lib/python3/dist-packages/numpy/core/include \
-D BUILD_OPENCV_PYTHON2=OFF \
-D BUILD_OPENCV_PYTHON3=ON \
-D OPENCV_GENERATE_PKGCONFIG=ON ..
清单 10-40
此配置用于构建 OpenCV 的 makefile；这将需要大约 3 分钟
```

如果您尝试在 Raspberry Pi Zero 而不是 Pi 4 上构建，将会花费更长时间；此外，您必须禁用 NEON 和 VFPV3，因为 Pi 软件不支持它们。另外，我估计的大多数时间在 Zero 或 Pi 3 上都会长得多。

现在最耗时的部分是生成二进制文件。这大约需要一个小时，所以在开始之前去拿点食物、茶等等。我们将传入`-j4`以使用 Pi 上的四个核心创建四个线程。在清单 10-41 中，我们将生成二进制文件并安装它。

```
pi@raspberrypi:~ $ make -j4
pi@raspberrypi:~ $ sudo make install && sudo ldconfig
清单 10-41
生成二进制文件并安装到 Pi 上；这将需要大约 60 分钟
```

现在 OpenCV 已经安装好了，您将能够在 Raspberry Pi 上运行该应用程序。

### 本章小结

本章涵盖了我们与摄像头的所有交互。这不是一章特别长的内容，但对于本书的目的非常重要。我们介绍了如何使用 OpenCV 来让我们更轻松地开发与摄像头交互的应用程序。这为我们节省了大量的定制开发工作，并使得代码在本地开发环境和 Pi 之间更容易移植。最终结果是将视频和图像保存到我们的本地目录，包含时间戳和视频中的人脸检测。然而，我们没有涵盖保存这些图像后该如何处理。目前，我们只是将它们本地保存。在下一章中，我们将介绍这些图像的处理，为此我们将切回到 MQTT 模块，该模块将文件推送到云端。