# Plugins

什么是插件？它更像是你正在使用的工具的扩展。在你的场景中，它是 Unity 编辑器的扩展。Unity 编辑器自带一组基础工具，但你总会有更多需求。大多数情况下，这些插件是 `.dll` 或 `.jar` 文件。例如，如果你需要用 Unity 显示 Android WebView，可以使用一个 Android 插件来为你调用原生 Android 方法。

这些文件需要特殊处理，因此如果你使用了任何插件，Unity 会自动生成此文件夹。不要重命名此文件夹，否则插件将无法工作。当你导入任何新插件时，此文件夹会自动整理自身。此文件夹的内部结构与第三方资源文件夹相同：

1.  `Plugins`
    1.  `Plugin1`
    2.  `Plugin2`
    3.  `Plugin3`

以下是一些你未来可能会用到的常见插件：

- `UniWebView`（跨平台 WebView）
- `Cross-Platform Native Plugins`（Android 和 iOS 原生调用）
- `SteamVR Plugin`（虚拟现实集成）

