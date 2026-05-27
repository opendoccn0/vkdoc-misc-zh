# 第 6 章：图像与图形

我的设计决策主要受展示编程技巧和 Processing 功能的愿望驱动。你应该尝试修改代码，或许能添加新的选项，或在累积效果上做出不同的决策。这样你就可以将学到的技巧和功能运用到完全不同的草图中。关于累积效果、默认值等问题的决策，将取决于你的目标和受众。

## 编写图像草图程序

### 规划

当我决定从使用网络图片改为使用数据文件夹中的图片时，我意识到需要提供更多选项。我利用 `filter` 方法实现了两种变化，之后又决定再提供两个选项，每个选项都使用了 `pixels`。由于存在这些不同的选项，我确实需要考虑累积效果。

该草图整体结构简单。大部分操作集中在 `keyPressed` 方法中。我使用了四个 `PImage` 变量。

函数之间的关系如表 6-1 所示。

**表 6-1.** 图像变换草图函数

| 函数名 | 被调用者 | 调用者 |
|---|---|---|
| `setup` | 底层 Java 程序 | |
| `draw` | 底层 Java 程序 | |
| `keyPressed` | 底层 Java 程序 | |

### 图像草图的程序说明

图像草图的程序说明见表 6-2。

**表 6-2.** 图像变换草图

| 变量/函数 | 描述 |
|---|---|
| `PImage original;` | 原始图像 |
| `PImage changed;` | 变换后的图像 |
| `PImage buffer;` | 用于倒置效果 |
| `int imgw;` | 图像的宽度 |
| `int imgh;` | 图像的高度 |
| `Boolean secondImageAdded = false;` | 用于区分首次显示（未经任何变换） |
| `color mc;` | 用于默认选项 |
| `float redc;` | 用于默认选项 |
| `float greenc;` | 用于默认选项 |
| `float bluec;` | 用于默认选项 |
| `color[] choices = new color[3];` | 用于默认选项的随机选择 |
| `int index;` | 用于默认选项的随机选择 |

```
void setup() {
    // setup 函数头
    size(800,800);
    // 设置窗口大小
    textSize(20);
    // 设置提示文字的大小
    fill(0);
    // 将后续文字颜色设为黑色
    original = loadImage("esther.jpg");
    // 从数据文件夹加载图像到 original 变量
    buffer = loadImage("esther.jpg");
    // 加载相同图像到 buffer 变量
    changed = loadImage("esther.jpg");
    // 加载相同图像到 changed 变量
    imgw = min(original.width,width);
    // 设置 imgw
    imgh = min(original.height,height);
    // 设置 imgh。注意这可能会改变宽高比
}
// 结束 setup
```

*（续）*

**表 6-2.**（续）

```
void draw() {
    // draw 函数头
    background(200);
    // 清空窗口
    image(original,10,10,imgw,imgh);
    // 绘制原始图像
    fill(0);
    // 设置文字颜色
    text("按 g 键变灰，b 键模糊，u 键倒置，r 键重置。\n 按其他任意键将产生混合颜色",10,imgh+30);
    if (secondImageAdded) {
        // 检查是否显示变换后的图像
        image(changed,10,imgh+100,imgw,imgh);
        // 显示变换后的图像
    }
    // 结束 if 子句
}
// 结束 draw

void keyPressed () {
    secondImageAdded = true;
    // 用于始终绘制第二张图像
    switch(key) {
        // switch 语句使用变量 key
        case 'g':
            // 灰度选项
            changed.filter(GRAY);
            // 对变换后的图像应用 GRAY 滤镜
            break;
            // 退出 switch 语句
        case 'b':
            // 模糊选项
            changed.filter(BLUR,5);
            // 变换图像
            break;
            // 退出 switch 语句
        case 'r':
            // 重置选项
            changed.copy(original, 0,0, imgw,imgh,0,0,imgw,imgh);
            // 将原始图像复制回 changed 变量
            break;
            // 退出 switch 语句
        case 'u':
            // 倒置选项
            changed.loadPixels();
            // 必须加载像素数据
            buffer.loadPixels();
            // buffer 将被完全修改。这是为像素处理做准备
            for (int i=0; i<changed.pixels.length;i++) {
                // 遍历整个图像（changed）
                buffer.pixels[changed.pixels.length-1-i] = changed.pixels[i];
                // 将像素存储到 buffer 中，从末尾开始
            }
            // 结束 for 循环
            buffer.updatePixels();
            // 更新 buffer 中的像素数据
            changed.copy(buffer,0,0,imgw,imgh,0,0,imgw,imgh);
            // 现在（并且只在此时）将 buffer 复制到 changed
            break;
            // 退出 switch 语句
        default:
            // 默认选项：用户按下了其他按键
            original.loadPixels();
            // 加载像素
            changed.loadPixels();
            // 加载像素
            for (int i=0;i<original.pixels.length;i++) {
                // 遍历 original 图像
                redc = red(original.pixels[i]);
                // 设置红色值
                greenc = green(original.pixels[i]);
                // …绿色值
                bluec = blue(original.pixels[i]);
                // …蓝色值
                choices[0] = color(redc,0,0);
                // 在 choices 数组中设置三个值，第 0 个
                choices[1] = color(0,greenc,0);
                // …第 1 个
                choices[2] = color(0,0,bluec);
                // …第 2 个
                index = int(random(3));
                // 随机选择值 0、1 或 2
                mc = choices[index];
                // 将该颜色设为当前颜色
                changed.pixels[i] = mc;
                // 将第 i 个元素设置为颜色 mc
            }
            // 关闭 for 循环
            changed.updatePixels();
            // 更新像素
    }
    // 关闭 switch
}
// 关闭 keyPressed
```

## 折纸花朵图形概览

# 第 6 章 图像与图形

第二个示例会在用户点击屏幕的任何位置绘制一个由六边形组成的图形。该图形的灵感来源于藤本修三的折纸绣球花。这个草图的操作很简单：玩家点击屏幕，图形图像便会以鼠标位置为中心出现，并随机旋转 0 到 `PI/2`（90 度）之间的角度。玩家可以按任意键清除窗口。本章前面的图 6-2 展示了点击五次后的窗口。不过，应技术评审员的建议，我利用 HSB 模式对该草图做了一个变体。这个变体虽然失去了与折纸模型的关联，但能生成更复杂的图形设计。

## 规划

花朵的设计看起来可能像是由复杂的线条集合而成。然而，如果将其视为一组图层，并且每个图层都绘制在之前的图层之上，那么这种设计是很容易（至少是更容易）实现的。

我决定在我的草图中，每个图层由四个六边形组成，排列成十字形。同一图层中的六边形大小相同。对于下一层，其尺寸会缩小。

在研究了折纸模型并测试了代码后，我计算出缩小因子为 2 的平方根。

请注意花朵中心的小孔。这确实与折纸模型相似，我是通过在草图中使用一个修正因子（我将其放在一个名为 `fudge` 的变量中）来实现的。这是对代码的后期修改。

在开始编码之前，我知道我的草图将包含一个用于绘制单个六边形的函数、一个用于绘制四个六边形组成的十字形配置（我称之为图层）的函数，以及一个用于绘制整体的函数。我还将编写 `mouseReleased` 和 `keyPressed` 函数。我会通过改变坐标系来获取位置和方向。

我的代码不检查点击时的鼠标位置是否会导致部分花朵遮住说明文字。同样，代码也不检查是否有线条绘制到了窗口之外。

## 实现折原花朵草图

假设理解了如何编程响应诸如 `mouseReleased` 这样的鼠标事件和按键事件，并且对坐标变换有基本概念，那么实现折纸草图的挑战就不在于编程本身。这是在你确定了花朵设计按图层组织的方式之后得出的结论。我这么说，并不是为了说明这很容易或很难，而是想指出，问题解决的过程发生在编码之前和编码期间。

有了总体计划后，我弄清楚了如何绘制单个六边形。我知道它需要是一个包含位置和大小参数的函数。在编程初期，我决定基础六边形的方向将基于一个随机表达式，但这一操作在绘制六边形之外完成。以下是基本六边形的函数，我将其命名为 `hexShape`。我添加了注释来提醒自己参数的含义。

```
void hexShape(float cx, float cy, float hexSize) {
//cx 和 cy 是外接圆的圆心坐标
//一个内接于圆但非正六边形的图形。
beginShape();
vertex(cx+hexSize,cy);
vertex(cx+hexSize*.5,cy-hexSize*.5);
vertex(cx-hexSize*.5,cy-hexSize*.5);
vertex(cx-hexSize,cy);
vertex(cx-hexSize*.5,cy+hexSize*.5);
vertex(cx+hexSize*.5,cy+hexSize*.5);
endShape(CLOSE);
}
```

请注意，`beginShape` 是一个函数调用。它并不表示子句的开始，也没有花括号。不过，我缩进了一个空格，因为这样对我而言更有意义。`endShape` 内置的 `CLOSE` 参数会从最后一个顶点绘制一条线到第一个顶点。使用 `beginShape` 和 `endShape` 意味着粉色会出现在六边形内部。我在写完 `hexShape` 后立即对其进行了测试。

下一步是规划一个名为 `hexLayer` 的函数，它会调用 `hexShape` 函数四次。这需要一个 `for` 循环。在循环体中，我会包含一个 `translate` 变换，然后是一个 `rotate` 变换。图 6-9 展示了平移操作的结果。

图 6-9. 平移操作的效果

旋转操作会改变坐标轴的方向。旋转变换始终在当前坐标系的原点进行，因此平移是至关重要的。`hexCombo` 函数基于 `random` 的计算执行旋转。请注意，六边形具有对称性，因此将其旋转 90 度会产生相同的图案。

我的代码在 `for` 循环体的开头使用了 `pushMatrix`，在循环体的末尾使用了 `popMatrix`。`fudge` 变量用于稍微改变六边形的位置。这种改变始终在同一个维度（`*x*`）和方向（正向）上进行，因为旋转会改变每个由 `hexShape` 绘制的六边形的对应属性。同样，我在写完 `hexLayer` 后立即对其进行了测试。请参阅代码表中被注释掉的代码。我强烈建议你在测试此草图以及你自己工作中的类似情况时也这样做。

最后，`hexCombo` 调用了 `hexLayer` 四次，传递给 `hexLayer` 的大小通过除以 `sqrt(2)` 的因子逐渐缩小。同样，我在写完代码后立即对其进行了测试。

表 6-3 展示了六边形草图中各函数之间的关系。

**表 6-3. 六边形函数关系表**

| 函数名           | 被谁调用             | 调用了谁                 |
| ---------------- | -------------------- | ------------------------ |
| `setup`          | 底层 Java 程序       |                          |
| `draw`           | 底层 Java 程序       |                          |
| `mouseReleased`  | 底层 Java 程序       |                          |
| `hexCombo`       | `keyPressed`         |                          |
|                  | 底层 Java 程序       |                          |
| `hexCombo`       | `mouseReleased`      | `hexLayer` (四次)        |
| `hexLayer`       | `hexCombo`           | `hexShape` (四次)        |
| `hexShape`       | `hexLayer`           |                          |

## 编程：折纸花

我没有复制草图中的所有注释，但在 `setup` 中包含了一些关于注释的说明。请务必回头看看[第 2 章](http://dx.doi.org/10.1007/978-1-4842-3697-0_2)的多边形草图，并注意其中的相似之处。代码如表 6-4 所示。

**表 6-4. 六边形草图**

```
float fudge = 3; // 定义用于产生中心孔洞
void setup() { // `setup`函数的头部
size(1000,900); // 设置窗口尺寸
fill(200,0,100); // 设置颜色
textSize(18); // 设置更大的字体
text("点击屏幕，按下任意键清空屏幕",20,20);
//hexShape(220,120,200); // 建议保留此行并移除`//`以查看生成效果，并在你自己的设计中做同样的事
//hexLayer(400,400,200); // 建议保留此行并移除`//`以查看生成效果
//hexCombo(800,500,200); // 建议保留此行并移除`//`以查看生成效果
} // 关闭 `setup`
void draw() { // `draw`函数的头部，该函数用于启用鼠标和键盘事件
} // 关闭 `draw`
void mouseReleased() { // `mouseReleased`函数的头部
hexCombo(mouseX,mouseY,200); // 在鼠标位置绘制组合图形
} // 关闭 `mouseReleased`
void hexCombo(float cx, float cy, float startSize) { // `hexCombo`函数的头部
float curSize = startSize; // `curSize` 初始值为 `startSize`
translate(cx,cy); // 平移至 `cx,cy`
rotate(random(HALF_PI));
```