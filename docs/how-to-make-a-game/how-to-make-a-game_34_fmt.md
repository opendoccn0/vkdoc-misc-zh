# 使用 TextMeshPro 而非 Text

Unity 有两个文本组件：`Text` 和 `TextMeshPro`。`TextMeshPro` ([`https://docs.unity3d.com/Manual/com.unity.textmeshpro.html`](https://docs.unity3d.com/Manual/com.unity.textmeshpro.html)) 相对较新，但在新项目中你应该始终使用它。为什么？请看图 8-6。

![../images/499184_1_En_8_Chapter/499184_1_En_8_Fig6_HTML.jpg](img/499184_1_En_8_Fig6_HTML.jpg)

**图 8-6 Text vs. TextMeshPro**

在图 8-6 中，我们使用了字体大小 12 并将其放大到 3 倍。缩放效果在普通文本中清晰可见。

你希望文本无论在任何平台或屏幕上都能看起来清晰锐利。`Text` 组件的能力有限。你会很难让它在多种屏幕尺寸上保持清晰。它所提供的功能甚至不及 `TextMeshPro` 的一半。

## Text 组件

使用 `Text` 组件能做的事情非常基础（图 8-7）。你可以设置基本的对齐方式，启用富文本（如 `<b>粗体</b>` 或 `<i>斜体</i>`），并设置字体大小。是的，仅此而已。

![../images/499184_1_En_8_Chapter/499184_1_En_8_Fig7_HTML.jpg](img/499184_1_En_8_Fig7_HTML.jpg)

**图 8-7 Text 组件配置**

## TextMeshPro 组件

`TextMeshPro` 允许你做更多的事情（图 8-8）。只需轻按一下开关，你就可以启用/禁用从右到左/从左到右。与 `Text` 组件不同，你可以使用渐变颜色。更棒的是，你实际上可以为其添加材质以实现更多动态效果。除了基本的粗体、斜体、下划线字体样式之外，`TextMeshPro` 还提供了强制大写/小写的功能。你甚至可以改变单词之间的间距。在 `TextMeshPro` 中添加额外的边距或内边距也是可行的。

![../images/499184_1_En_8_Chapter/499184_1_En_8_Fig8_HTML.jpg](img/499184_1_En_8_Fig8_HTML.jpg)

**图 8-8 TextMeshPro 组件配置**

## 总结与建议

如果你不确定该使用哪个组件，95% 的情况下你应该使用 `TextMeshPro`。只有当你在制作一个非常在意构建大小的游戏时，才应该使用 `Text` 而非 `TextMeshPro`。话虽如此，在小型游戏中，文本组件的体积差异几乎可以忽略不计。