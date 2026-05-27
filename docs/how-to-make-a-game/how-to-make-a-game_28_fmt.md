# 什么是 CI/CD？

既然你正在使用跨平台游戏引擎 Unity，你很可能希望你的游戏能为多个平台构建。更具体地说，是所有你能支持的平台。Unity 在为你承担繁重工作方面做得非常出色。尽管如此，将你的代码构建成二进制文件仍然需要一段时间，并且每次切换平台（进行构建）时，资产重新导入都会浪费大量时间。此外，在构建游戏期间，你几乎无法在 Unity 上做任何事情。有时在构建游戏期间，你什么也做不了，这可能需要花费数小时。我们来试着解决这个问题。

如果你拥有一台专门用于游戏构建的电脑会怎样？

但是只为游戏构建而购置另一台电脑听起来有点小题大做，对吧？而且也很昂贵。对于一个独立开发者来说，这可能是一笔不小的开支。不过别担心，因为云计算来拯救你了！你可以租用一台云端计算机并在上面进行构建。Azure、AWS、App Engine 和其他云服务都提供这些服务。它们不是免费的，但也不是那么贵。

不想为此付费？没问题，GitHub 已经为你考虑周全了。GitHub 提供免费的、无图形界面的云服务，你可以在上面运行任何 `Docker` 镜像，让你的工作流运转起来。这是一个非常高级的功能，所以我们不会解释其工作原理，但你可以通过这个链接了解更多关于 `Docker` 的信息：`www.docker.com/why-docker`。

相反，我们要做一些更好的事情。我们将告诉你这个过程会发生什么，以及你能从中获得什么。

简而言之，当你将代码推送到 GitHub 并准备好一个构建工作流时，GitHub 会为你构建代码，并将生成的二进制文件（如 APK、IPA、EXE、Deb、DMG 等）作为构建产物提供给你。而你无需在自己的机器上构建任何东西。更重要的是，所有这些任务将在 GitHub 服务器上的多个实例中并行运行。因此，你将获得更快的构建时间。此外，如果你设置好，还可以直接从 GitHub 将构建产物推送到应用商店。听起来很有趣，对吧？去谷歌搜索一下。这里有一些关键词可以帮助你搜索：自动化、工作流、CI/CD、云构建。

下面是一个 GitHub Actions (`https://github.com/features/actions`) 工作流的示例。请注意，这是一个非常高级的功能，所以我们不会解释每一步。添加此部分是为了给那些对自动化感兴趣的人提供一个指引。

为此，你需要在仓库的根目录下编写一个 `.yml` 文件，告诉服务器要做什么。

步骤 1：检出仓库：

```
# 检出
- name: 检出仓库
uses: actions/checkout@v2
with:
  lfs: true
```

在此步骤中，你告诉服务器使用 LFS 下载仓库。几乎所有的 Unity 项目都依赖大文件。

步骤 2：缓存 `library` 目录以备将来使用。

```
# 缓存
- name: 缓存
uses: actions/cache@v2
with:
  path: Library
  key: Library
```

在此步骤中，你告诉服务器应该缓存 `library` 文件夹以备将来使用。生成 `library` 文件夹需要一些时间。这一步将在将来的构建中为你节省时间。

步骤 3：在 Unity 中构建项目。

```
# 构建
- name: 构建项目
uses: game-ci/unity-builder@v2
with:
  unityVersion: 2019.4.9f1
  targetPlatform: Android
  buildName: myapp
  androidKeystoreName: myapp.keystore
  androidKeystoreBase64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
  androidKeystorePass: ${{ secrets.ANDROID_KEYSTORE_PASS }}
  androidKeyaliasName: ${{ secrets.ANDROID_KEYALIAS_NAME }}
  androidKeyaliasPass: ${{ secrets.ANDROID_KEYALIAS_PASS }}
  androidAppBundle: true
```

在此步骤中，你告诉服务器构建 Unity 项目。这个构建是如何完成的？这完全是另一本书的话题了。但现在，有一个名为 Unity Builder (`https://github.com/game-ci/unity-builder`) 的开源项目可以为你处理繁重的工作。你让你的服务器知道它，并发送构建应用所需的参数，例如构建名称、要使用的 Unity 版本和目标平台。如果你设置了 GitHub Secrets，还可以用这个来签署应用。GitHub Secrets？这是你在学习 GitHub Actions 时会详细发现的另一件事。

步骤 4：上传到 Google Play 商店。

```
- name: 上传构建产物到内部共享
uses: r0adkll/upload-google-play@v1
id: gplayUpload
with:
  serviceAccountJson: ./ServiceAccount.json
  packageName: com.myapp.mycompany
  releaseFiles: ./build/Android/myapp.aab
  track: internal
  whatsNewDirectory: ./whatsNew
```

在此步骤中，你告诉服务器将文件上传到 Google Play 商店。这里你将使用另一个开源 Actions 项目 (`https://github.com/r0adkll/upload-google-play`) 来上传从上一步得到的 `.abb` 文件。然后就这样完成了。

你可以在图 7-1 的 Actions 控制台中看到输出。

![../images/499184_1_En_7_Chapter/499184_1_En_7_Fig1_HTML.jpg](img/499184_1_En_7_Fig1_HTML.jpg)

**图 7-1**

GitHub Actions 针对 Android 的 CI 构建

当服务器运行时，它会设置任务。然后按顺序运行它们。首先，它检出仓库，然后缓存它，接着构建应用程序，最后将构建产物上传到 Google Play 商店。在结束之前，它还会运行一些后置任务。

如前所述，这一步其实非常高级，所以如果你第一次没有做对，请不要灰心。你最终会成功的。

让我们总结一下本章的关键信息：

- 从项目一开始就使用版本控制。

- 将你的代码推送到远程服务，如 GitHub、BitBucket 或 GitLab。

- 自动化你的构建流水线。

- 自动化你的商店发布流程。

只需将代码推送到服务器，然后让服务器为你完成剩下的工作。