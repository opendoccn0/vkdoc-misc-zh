# 12. 最后的思考

本书中我们探讨了许多主题，涵盖了如何使用 Rust 创建一个完整周期的物联网应用。该应用使用了多个 crate，这些 crate 处于我无法控制的不同开发阶段，并且可能与 Rust 的未来版本不兼容。我写这本书的主要目标是帮助梳理出创建物联网应用的路径，并向您展示如何让所有必需的 crate 协同工作，因为我发现，创建一个较大规模应用时，最大的挑战往往就是让所有部分良好协作。即使是像我们这个仅涉及视频和 `SenseHat` 的小应用，在前期和后期也需要相当多的工作才能使其运行。在本书结尾，我想再探讨最后一个话题。我们在第 7 章介绍了应用的部署；我想以讨论如何部署可执行文件作为结束。

如果您是在为自己的个人项目和 `Raspberry Pi` 设备进行开发，您可以直接像我们之前那样部署应用。在大多数情况下，我们使用的是基础软件；并不依赖任何必须安装和配置的自定义 UI 界面。当然，系统中安装了一些额外的库和以下软件：

*   `SenseHat` 库支持
*   `OpenCV` 库
*   `SQLite` 数据库
*   `OpenSSL` 支持

此外，虽然我们可以复用证书，但我们确实需要为每个 `Raspberry Pi` 手动创建和安装证书。不过，所有这些考虑在处理更大规模构建物联网设备时才会真正变得重要，在结束之前，让我们来讨论一下这个话题，以及一些用于在设备上大规模安装软件的工具和技巧。

## 自定义 Buildroot

首先是将操作系统和必要的组件安装到设备上，这超越了基础的开箱即用镜像。`Buildroot` 使用一套自定义的 makefile 文件和配置来为嵌入式系统创建 Linux 系统。我们可以使用 `buildroot` 来为我们定制 `Raspberry Pi` 镜像，包含我们所需的任何定制项。这使我们能够从一个更小尺寸的 Linux 操作系统开始，只添加我们想要的库，排除不需要的。通过这种方式，我们可以创建包含我们所需镜像的最终 `sdcard.img` 文件。该镜像可以包含我们之前提到的所有必要的依赖项及其指定版本。如果您是为自己个人使用而编写，您甚至可以在镜像中嵌入您的 Wi-Fi SSID 和密码，这样在初始化新 `Raspberry Pi` 时就不必手动添加了。

要使用 `buildroot` 系统，您需要下载压缩的软件包。该软件包包含构建和定制所需的所有必要脚本。适用于 `Raspberry Pi` 的 `buildroot` 可以在此处找到：`https://buildroot.org/downloads/`；代码经常更新，您可以锁定使用一个旧版本或使用较新的版本。但这为您提供了一个 `buildroot` 的基线；它会为您的应用构建所有必要的二进制文件。

使用 `buildroot` 的一个技巧在于构建位置；如果您使用的是 Linux 电脑，可以在本地运行所有命令并从中创建镜像；然而，在 Mac 或 Windows 上，我们将不得不使用 `Dockerfile` 在容器中构建，但请注意，这可能是一个非常大的容器，并且可能需要一些时间。不过，从 `buildroot` 创建镜像的过程是相当直接的。

1.  下载并解压您选择的 `buildroot` 版本。
2.  （可选）添加任何自定义接口或设置。
3.  （可选）设置您希望在默认选项之外使用的任何 `makeconfig` 标志。
4.  （可选）更新 `post build` 脚本，以包含任何需要在镜像准备好后执行的命令。
5.  将应用程序编译成一个准备好部署到 `Raspberry Pi` 的镜像。

我们将一起创建一个适用于运行本地 `Raspberry Pi` 的 `buildroot`。对于我们的 `buildroot`，我进行了一些定制，我将提及这些定制，尽管我没有添加所有需要的库支持。之前的库支持必须在构建后添加。我主要编写这个镜像，是为了手头能随时有一个 `Raspberry Pi` 镜像，只需插入并重启即可使用，无需连接到计算机手动运行。

在清单 12-1 中，是完整的 Docker 文件，它将创建一个带有一些定制项的镜像，作为一个良好的基础镜像，支持 SSH 和 Wi-Fi 访问。

*   ① 安装我们编译和构建镜像所需的 `Debian` 库。
*   ② 设置我们计划使用的 `buildroot` 版本。
*   ③ 下载并解压 `buildroot` 镜像。
*   ④ 复制针对 `Raspberry Pi` 板的自定义接口文件。
*   ⑤ 使用 `wpa_passphrase` 生成 `wpa_supplicant` 文件，该文件用于在板子上默认设置 Wi-Fi SSID 和密码。
*   ⑥ 复制我们自定义的 `buildroot`，它针对我们需要的 `Raspberry Pi` 接口和软件包。
*   ⑦ 为 `Raspberry Pi 4` 配置并构建镜像。

```dockerfile
# 设置为允许我们以 root 身份运行配置
ENV FORCE_UNSAFE_CONFIGURE 1
# 获取 WGET 和 WPASupplicant，我们需要两者来设置文件
## wget 用于下载，wpasupplicant 用于创建根文件系统
## 其余的是为了配合 makefile 构建所需
①RUN apt-get update; \
apt-get install -y --no-install-recommends \
wget wpasupplicant \
patch \
cpio \
python \
ca-certificates \
unzip rsync bc bzip2 ncurses-dev git make g++ file
# 工作目录
②ARG buildroot=buildroot-2019.05.3
#ARG buildroot=buildroot-2019.08.3
# 最新版大多数情况无法工作
#ARG buildroot=buildroot-2019.11.1
③# 下载二进制文件
RUN wget http://buildroot.org/downloads/$buildroot.tar.gz
# 解压缩
RUN tar xvzf $buildroot.tar.gz
# 部分方法参考 https://malware.news/t/enabling-wifi-and-converting-the-raspberry-pi-into-a-wifi-ap/20667
## 以及无线局域网文件
## 到 interfaces 目录。
RUN ls -al
RUN ls -al ./$buildroot/
RUN ls -a ./$buildroot/board/
RUN ls -a ./$buildroot/board/raspberrypi
④COPY interfaces ./$buildroot/board/raspberrypi/interfaces
# WPA Supplicant 配置
## https://askubuntu.com/questions/138472/how-do-i-connect-to-a-wpa-wifi-network-using-the-command-line
## 安装 wpa_passphrase 并用它来创建文件
## 添加密码短语
## 需要确保我们的 Debian 系统上有这个应用
## （所有其他 raspberrypi* 都是到此文件夹的符号链接）
⑤RUN wpa_passphrase "Nusairat Wireless" "password" >> ./$buildroot/board/raspberrypi/wpa_supplicant.conf
RUN more ./$buildroot/board/raspberrypi/wpa_supplicant.conf
## 添加项目到后构建脚本以启用接口
⑥COPY buildroot_add.txt .
RUN cat buildroot_add.txt >> ./$buildroot/board/raspberrypi/post-build.sh
RUN more ./$buildroot/board/raspberrypi/post-build.sh
# 需要为 WPA Supplicant 启用某些可用选项
COPY added_options.txt .
RUN cat added_options.txt >> ./$buildroot/configs/raspberrypi4_defconfig
RUN echo "RasPi Config :: " && more ./$buildroot/configs/raspberrypi4_defconfig
⑦# 根据使用 Pi 3 或 4 进行调整
RUN cd $buildroot && \
make raspberrypi4_defconfig
# 这是最耗时的运行步骤
RUN cd $buildroot && \
make
代码清单 12-1
使用 Buildroot 构建树莓派 4 镜像，文件为 Dockerfile.buildroot
```

请注意，最后一步会花费相当长的时间；根据你的电脑速度和 Docker 资源配置，甚至可能超过一个小时。你会注意到，我们在这个`Dockerfile`中引入了外部文件，并做了三处定制。让我们逐一检查这些文件和定制内容。

## 代码清单 12-2 接口配置

首先是代码清单 12-2 中的`interfaces`文件；这将添加我们在 Docker 文件中创建的`wpa-supplicant`，并允许我们拥有无线连接功能。默认情况下，`buildroot`仅支持以太网连接。

```bash
# RustIOT :: 添加的接口配置
auto lo
iface lo inet loopback
auto eth0
iface eth0 inet dhcp
pre-up /etc/network/nfs_check
wait-delay 15
auto wlan0
iface wlan0 inet dhcp
pre-up wpa_supplicant -B -Dnl80211 -iwlan0 -c/etc/wpa_supplicant.conf
post-down killall -q wpa_supplicant
wait-delay 15
iface default inet dhcp
```

用于 buildroot 的无线接口配置

## 代码清单 12-3 Buildroot 修改

接下来是代码清单 12-3 中的`buildroot`修改；这些修改将把配置和其他文件从我们的本地环境复制到最终的镜像中。默认情况下，你不一定需要这样做，并且有一个默认配置。但我们也需要添加我们的`wpa supplicant`和接口配置。

```bash
# RustIOT :: Buildroot 增加的附加内容
cp package/busybox/S10mdev ${TARGET_DIR}/etc/init.d/S10mdev
chmod 755 ${TARGET_DIR}/etc/init.d/S10mdev
cp package/busybox/mdev.conf ${TARGET_DIR}/etc/mdev.conf
cp board/raspberrypi4/interfaces ${TARGET_DIR}/etc/network/interfaces
cp board/raspberrypi4/wpa_supplicant.conf ${TARGET_DIR}/etc/wpa_supplicant.conf
#
```

用于 buildroot 的包复制脚本

## 代码清单 12-4 Makefile 配置

最后，我们为`makefile`配置添加额外的配置。代码清单 12-4 中的添加内容用于增加无线支持、启用`SSH` root 登录访问并设置密码。默认情况下，root`SSH`访问是不可用的，这意味着我们只能通过连接的键盘和显示器登录。

```bash
BR2_ROOTFS_DEVICE_CREATION_DYNAMIC_MDEV=y
BR2_PACKAGE_RPI_WIFI_FIRMWARE=y
BR2_PACKAGE_WPA_SUPPLICANT=y
BR2_PACKAGE_WPA_SUPPLICANT=y
BR2_PACKAGE_WPA_SUPPLICANT_NL80211=y
BR2_PACKAGE_WPA_SUPPLICANT_PASSPHRASE=y
# DHCP 客户端所需
#BR2_PACKAGE_DHCP_CLIENT=y
# 添加 SSH
BR2_PACKAGE_OPENSSH=y
BR2_TARGET_ENABLE_ROOT_LOGIN=y
BR2_TARGET_GENERIC_ROOT_PASSWD="1234"
# 设置根文件系统大小
BR2_TARGET_ROOTFS_EXT2_SIZE="132G"
```

用于 buildroot 的 Makefile 构建选项

## 代码清单 12-5 获取镜像文件

构建完成后，你将在`docker`镜像中，在`Dockerfile`所在目录下得到一个可用的`SD`卡镜像。为了提取`Dockerfile`创建的镜像，你需要连接一个正在运行的容器并将文件复制到本地。在代码清单 12-5 中，我们展示了从运行中的容器复制文件到本地文件系统的命令行步骤。

```bash
docker build -t br_test -f Dockerfile.buildroot  .
docker create -ti --name dummy br_test bash
7e8846c0a1a4437c1b467d4ebec1c31746c344bc94ad3597dd43f9c9a81b7354
docker cp 7e8846c0a1a4437c1b467d4ebec1c31746c344bc94ad3597dd43f9c9a81b7354:/buildroot-2019.05.3/output/images/sdcard.img ~/buildroot/sdcard.img
docker rm -f dummy
```

从 docker 容器中获取 sdcard.img

关键在于，当你创建镜像时，它会输出一个长`id`；你使用该`id`作为引用来从我们在`dockerfile`上创建的镜像目录结构中提取文件。完成后，删除正在运行的容器。理想情况下，这种自动化过程可以放入`CI`构建系统中，显然在此之后，你必须像第 7 章所做的那样，将镜像写入`SD`卡。

## 配置应用程序

最后，我们需要将应用程序连同证书和设备`id`放到板子上。这时，操作就变得更具可变性了。你肯定不希望将自定义证书打包进镜像中；那样成本太高。理想情况下，证书应提前创建好，甚至批量准备，以便你总是有大量证书可供选择。然后，当你准备好配置板子时，可以直接将它们推送到卡本身或已配置好的板子上。通常，你会启动应用程序并运行一些脚本来确保一切正常。这个老化测试流程旨在测试板子，确保证书有效，并确保所有应用程序按设计工作。在这里，你可以通过自动化脚本或调用后端服务器来分配设备`id`，以识别这块板子是激活且合法的。这个老化测试流程还有助于检测硬件的任何缺陷，并让你在板子出售给消费者或自己使用之前将其剔除。

## 结语

写书是倾注热爱的劳动，需要牺牲无数与朋友和家人共度的时光。这本书的创作历时一年多，期间我根据可用的技术和准备情况进行了多次重大调整。我相信，凭借良好的内存管理、安全性以及代码的优雅之美，`Rust`能够创造出令人惊叹的`IoT`项目。祝你好运。