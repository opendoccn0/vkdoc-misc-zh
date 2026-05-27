# 编程入门指南

[编程入门指南](README.md)

## 第 1 章 基础
[编程入门](programming-101_01.md)

[目录](programming-101_02.md)

[目录](programming-101_03.md)

[目录](programming-101_04.md)

[目录](programming-101_05.md)

[Processing 基础](programming-101_06.md)

`图 1-1. 胖瘦 Daddy 标志` ([programming-101_07.md](programming-101_07.md))

当程序员需要引用任何 Processing 内置函数或变量时，必须准确使用名称，包括大小写。然而，在创建自己的名称时，只要保持一致性，完全由我们自己决定。我本可以决定用变量 `skinniW` 来存储瘦脸的宽度，但如果之后我将其引用为 `skinnyW`，Processing 就会报错。因此，只要你能保持一致性，名称拼写错误也没关系。同时，要愿意使用更长的名称，或许可以采用驼峰命名法，因为这有助于你理解程序并保持一致性。 ([programming-101_09.md](programming-101_09.md))

[排版后的文本](programming-101_10.md)

大多数编程语言都提供了使用图像文件的功能，但这是 Processing 所擅长的领域。需要牢记的是，图像文件是庞大且复杂的对象。此外，图像有不同的编码类型，由文件扩展名标识，例如 `.gif`、`.jpg`、`.tiff` 和 `.png`。 ([programming-101_11.md](programming-101_11.md))

## 第 2 章 交互
[交互](programming-101_12.md)

[交互](programming-101_13.md)

[交互](programming-101_14.md)

[交互](programming-101_15.md)

[交互](programming-101_16.md)

[交互](programming-101_17.md)

[章节概述](programming-101_18.md)

## 第 3 章 使用数组与并行结构的动画
[使用数组与并行结构的动画](programming-101_19.md)

[使用数组与并行结构的动画](programming-101_20.md)

[排版后的文本](programming-101_21.md)

处理中的类、操作阶段与容差 ([programming-101_22.md](programming-101_22.md))

[排版后的内容](programming-101_23.md)

[Bouncing Things 示例](programming-101_24.md)

[`sets object variable from parameter`（从参数设置对象变量）](programming-101_25.md)

[`Closes Thing`（关闭 Thing）](programming-101_26.md)

[`class Ball extends Thing`](programming-101_27.md)

[`class Box extends Thing`](programming-101_28.md)

[`class Picture extends Thing`](programming-101_29.md)

`生成路径与沿路径移动概览` ([programming-101_30.md](programming-101_30.md))

需要牢记的是，这个示例可视为两个待完善的功能模块，或说两个部分程序。一个模块是创建路径，包括在屏幕上绘制路径并记录坐标点；另一个模块是沿路径移动物体——本例中为图片——沿着一系列坐标点移动。因此，该草图分为两个阶段：创建路径，以及让图片沿路径移动。不过第一阶段又包含两个步骤：启动路径创建流程和向路径添加点。 ([programming-101_31.md](programming-101_31.md))

[`mouseDragged` 底层 Java 程序](programming-101_32.md)

[`class Location`](programming-101_33.md)

[`Button.isOver`、`mixUpPieces`；使用 `Piece`](programming-101_34.md)

## 第 4 章 类
[类](programming-101_35.md)

[类](programming-101_36.md)

[类](programming-101_37.md)

[类](programming-101_38.md)

## 第 5 章 更多交互
[更多交互](programming-101_39.md)

[排版后内容](programming-101_40.md)

[更多交互](programming-101_41.md)

[更多交互](programming-101_42.md)

[更多交互](programming-101_43.md)

[更多交互](programming-101_44.md)

[底层原理](programming-101_45.md)

[更多交互](programming-101_46.md)

[更多交互](programming-101_47.md)

[弹弓草图](programming-101_48.md)

[更多交互](programming-101_49.md)

[`use last value`](programming-101_50.md)

[底层 Java 程序](programming-101_51.md)

[关闭 `mouseClicked`](programming-101_52.md)

## 第 6 章 图像与图形
[图像与图形](programming-101_53.md)

[在 `switch` 中使用字符和整数值](programming-101_54.md)

我的设计决策主要受展示编程技巧和 Processing 功能的愿望驱动。你应该尝试修改代码，或许能添加新的选项，或在累积效果上做出不同的决策。这样你就可以将学到的技巧和功能运用到完全不同的草图中。关于累积效果、默认值等问题的决策，将取决于你的目标和受众。 ([programming-101_55.md](programming-101_55.md))

[基于随机因子旋转](programming-101_56.md)

本章的示例是 RGB 和 HSB。`colorMode` 函数可以更改 RGB 范围的指定方式，或者从 RGB 更改为色调、饱和度、亮度（HSB）系统。如果你在使用其他工具准备图像时用到 HSB，那么你需要了解这一点。HSB 示例演示了色调和饱和度的系统性变化，你可以看到如何对亮度进行类似的操作。请查阅并比较这两种表达颜色的方式。 ([programming-101_57.md](programming-101_57.md))

[文档排版与格式化](programming-101_58.md)

实现过程相当直接，只需用到 `PFont.list()` 函数。但这恰好给了我一机会介绍之前未提及的概念：*类方法*。这类方法作用于整个 `PFont` 类，而非单个 `PFont` 对象。它被称为方法而非函数，`list` 方法正如前文所述：生成一个 `String` 对象数组，每个元素对应本地计算机上一种可用字体的名称。`println` 函数将整个数组输出到控制台，需占用数行。 ([programming-101_59.md](programming-101_59.md))

[排版后的内容](programming-101_60.md)

[表 7-3. (*续*)](programming-101_61.md)

[表 7-3. (*续*)](programming-101_62.md)

## 第 8 章
[结合视频、图像和图形](programming-101_64.md)

[第 8 章 视频、图像与图形的组合](programming-101_65.md)

[底层 Java 程序](programming-101_66.md)

[第 8 章：结合视频、图像与图形](programming-101_67.md)

[第 8 章 组合视频、图像与图形](programming-101_68.md)

## 第 9 章 单词猜谜游戏
[猜词游戏](programming-101_70.md)

[第 9 章 猜词游戏](programming-101_71.md)

*   [Java 程序](programming-101_72.md)

*   [从单词列表中随机选取单词](programming-101_73.md)

*   [修改后的文档](programming-101_74.md)

*   [`float disXsq = disX * disX;`](programming-101_75.md)

*   [第 9 章 单词猜谜游戏](programming-101_76.md)

*   [第 9 章 单词猜谜游戏](programming-101_77.md)

*   [第 9 章 单词猜谜游戏](programming-101_78.md)

*   [第 10 章 3D](programming-101_79.md)

*   [第 10 章 3D](programming-101_80.md)

*   [第 10 章 3D](programming-101_81.md)

*   [代码分析与排版](programming-101_82.md)

*   [旋转立方体](programming-101_83.md)

*   [设置文本尺寸](programming-101_84.md)

*   [无描边](programming-101_85.md)

*   [将原点移至中心并向观察者方向后退](programming-101_86.md)

*   [第 10 章 3D](programming-101_87.md)

*   [第 10 章 3D](programming-101_88.md)

*   [第 10 章 3D](programming-101_89.md)

*   [文档大纲](programming-101_90.md)

*   [目录](programming-101_91.md)

*   [弹弓草图编程](programming-101_92.md)

*   [第 7 章：利用文件制作节日贺卡](programming-101_93.md)

*   [第 8 章：视频、图像与图形的结合](programming-101_94.md)