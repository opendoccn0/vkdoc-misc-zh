# 基于随机因子旋转

`hexLayer(0,0,curSize);`  
执行一层

`pushMatrix();`  
保存坐标系

`rotate(PI/4);`  
旋转 PI/4

`curSize = curSize/sqrt(2);`  
缩小 curSize

`hexLayer(0,0,curSize);`  
执行一层

`rotate(PI/4);`  
再次旋转 PI/4

`curSize = curSize/sqrt(2);`  
缩小 curSize

`hexLayer(0,0,curSize);`  
执行一层

（*续*）

## 第 6 章 图像与图形

**表 6-4.** （*续*）

`rotate(PI/4);`  
再次旋转 PI/4

`curSize = curSize/sqrt(2);`  
缩小 curSize

`hexLayer(0,0,curSize);`  
执行一层

`popMatrix();`  
恢复坐标系

}  
关闭 hexCombo

`void hexLayer(float cx, float`  
hexLayer 函数头

`cy,float layerSize)` {  
`float pctrx, pctry;`  
在调用 hexShape 时使用

`float hexSize = layerSize;`  
使用参数进行设置

`fill(200,0,100);`  
设置填充色（非必需）

`for (int i=0;i<4;i++){`  
循环绘制四个六边形

`pushMatrix();`  
保存坐标系

`translate(cx,cy);`  
将坐标系水平移动 cx，垂直移动 cy

`rotate(HALF_PI*i);`  
旋转计算所得角度（0, PI/2, PI 和 3*PI/2）

`pctrx =.5*hexSize+fudge;`  
给 x 位置添加修正因子

`pctry = 0;`  
设置 y

`hexShape(pctrx,pctry,`  
绘制六边形

`.5*hexSize);`

`popMatrix();`  
恢复坐标系

}  
关闭 for 循环

}  
关闭 hexLayer

`void hexShape(float cx,`  
hexShape 函数头

`float cy, float hexSize)` {  
`beginShape();`  
开始绘制形状

`vertex(cx+hexSize,cy);`  
最右侧顶点

（*续*）

### 第 6 章 图像与图形

**表 6-4.** （*续*）

`vertex(cx+hexSize*.5,`  
逆时针绘制

`cy- hexSize*.5);`

`vertex(cx-hexSize*.5,`  
逆时针绘制

`cy- hexSize*.5);`

`vertex(cx-hexSize,cy);`  
最左侧顶点

`vertex(cx-`  
继续逆时针绘制

`hexSize*.5,cy+hexSize*.5);`

`vertex(cx+hexSize*.5,`  
继续逆时针绘制

`cy+hexSize*.5);`

`endShape(CLOSE);`  
闭合形状，连接第一个和最后一个顶点

}  
关闭 hexShape

`void keyPressed()` {  
keyPressed 函数头

`background(200,200,200);`  
清空窗口

`text("Click on screen,`  
显示说明

`press any key to clear the`  
`screen",20,20);`

}  
关闭 keyPressed

### 使用 HSB 颜色模式绘制六边形

此变体采用与之前相同的图层方法。但在 `hexLayer` 函数内部，用于设置饱和度的变量会按固定值递减。到某个点时，它会重置回 100。类似地，在 `keyPressed` 函数内部，用于设置色相的变量会按固定值递减，到某个点时，该变量会重置为 360。

图 6-10 显示了点击几次后的窗口。

![图 6-10](img/index-215_1.png)

### 第 6 章 图像与图形

**图 6-10.** 多次鼠标点击后的结果画面

![图 6-11](img/index-216_1.png)

### 第 6 章 图像与图形

图 6-11 显示了用户多次按键然后点击鼠标几次后的窗口。该草图展示了数次颜色变化。

**图 6-11.** 按键及鼠标点击后的结果画面

该草图的完整代码如 表 6-5 所示。它与原始版本相似。我添加了另一层，即最顶层、最小的那一层。我还使用 `println` 在控制台窗口中输出变化的饱和度值和色相值。

### 第 6 章 图像与图形

**表 6-5.** 使用 HSB 改变颜色的六边形草图

`float fudge = 3;`  
定义此变量以产生中心孔洞

`int hueValue = 360;`  
色相初始值。此为红色

`int satValue = 100;`  
饱和度初始值。此为最高值

`int brightValue = 100;`  
亮度初始值。此为最高值

`void setup()` {  
setup 方法头

`size(1000,900);`  
设置窗口尺寸

`fill(200,0,100);`  
此语句使用默认的 RGB 颜色模式

`textSize(18);`  
设置文本大小

`text("Click on screen, press any`  
在屏幕上显示文本

`key to clear the screen",20,20);`

`colorMode(HSB,360,100,100);`  
将颜色模式切换为 HSB，并设置最大值

}  
结束 setup

`void draw()` {  
draw 方法头

}  
结束 draw

`void mouseReleased()` {  
mouseReleased 方法头

`hexCombo(mouseX,mouseY,200);`  
绘制组合设计

}  
结束 mouseReleased

`void hexCombo(float cx, float cy,`  
hexCombo 方法头

`float startSize)` {  
`float curSize = startSize;`



`setCurrentSize`

`translate(cx, cy);`

平移至 `cx` 和 `cy`。这些值将是鼠标坐标。

`rotate(random(HALF_PI));`

按随机因子旋转。

`hexLayer(0, 0, curSize);`

绘制第一层。

`pushMatrix();`

保存坐标系。

（续）

## 第 6 章：图像与图形

**表 6-5.**（续）

`rotate(PI/4);`

旋转四分之一圈。

`curSize = curSize/sqrt(2);`

调整 `curSize`。

`hexLayer(0, 0, curSize);`

绘制第二层。

`rotate(PI/4);`

旋转四分之一圈。

`curSize = curSize/sqrt(2);`

调整 `curSize`。

`hexLayer(0, 0, curSize);`

绘制第三层。

`rotate(PI/4);`

旋转四分之一圈。

`curSize = curSize/sqrt(2);`

调整 `curSize`。

`hexLayer(0, 0, curSize);`

绘制第四层。

`rotate(PI/4);`

旋转四分之一圈。

`curSize = curSize/sqrt(2);`

调整 `curSize`。

`hexLayer(0, 0, curSize);`

绘制第五层——比第一个草图多一层。

`popMatrix();`

恢复原始坐标系。

}

`void hexLayer(float cx, float cy, float layerSize) {`

`hexLayer` 的函数头。

`float pctrx, pctry;`

用于计算。

`float hexSize = layerSize;`

设置 `hexSize`。

`fill(hueValue, satValue, brightValue);`

使用 HSB 颜色模型设置颜色。

`for (int i=0; i<4; i++) {`

用于显示组成该层的四个六边形的 for 循环。

    `pushMatrix();`

    保存坐标系。

    `translate(cx, cy);`

    平移。

    `rotate(HALF_PI*i);`

    根据 `i` 值旋转。

    `pctrx = .5*hexSize + fudge;`

    水平定位（在新坐标系中）。

    `pctry = 0;`

    垂直定位。

    （续）

    # 第 6 章：图像与图形

    **表 6-5.**（续）

    `hexShape(pctrx, pctry, .5*hexSize);`

    绘制六边形。

    `popMatrix();`

    恢复之前的坐标系。

}

关闭 for 循环。

`satValue = satValue - 15;`

通过减去 15 来修改饱和度。这里的 15 是任意值。

`if (satValue < 15) satValue = 100;`

检查饱和度是否低于 10；如果是，则将其设置为 100。

`println("satValue is ", satValue);`

在控制台窗口中显示新值。这是为了查看这些值的变化。

}

关闭 `hexLayer` 函数。

`void hexShape(float cx, float cy, float hexSize) {`

`hexShape` 的函数头。

    `beginShape();`

    开始定义形状。

    `vertex(cx + hexSize, cy);`

    最右侧顶点。

    `vertex(cx + hexSize*.5, cy - hexSize*.5);`

    按逆时针方向处理。

    `vertex(cx - hexSize*.5, cy - hexSize*.5);`

    按逆时针方向处理。

    `vertex(cx - hexSize, cy);`

    最左侧顶点。

    `vertex(cx - hexSize*.5, cy + hexSize*.5);`

    继续按逆时针方向处理。

    `vertex(cx + hexSize*.5, cy + hexSize*.5);`

    继续按逆时针方向处理。

    `endShape(CLOSE);`

    闭合形状，连接第一个和最后一个顶点。

}

关闭 `hexShape` 函数。

（续）

## 第 6 章：图像与图形

**表 6-5.**（续）

`void keyPressed() {`

`keyPressed` 的函数头。

    `colorMode(RGB, 255, 255, 255);`

    将颜色模式重置为 RGB。

    `background(200, 200, 200);`

    清空窗口。

    `fill(0);`

    将填充色设为黑色，用于显示文字。

    `text("Click on screen, press any key to clear the screen", 20, 20);`

    显示操作提示。

    `colorMode(HSB, 360, 100, 100);`

    将颜色模式设置为 HSB。

    `hueValue = hueValue - 40;`

    色相值递减（改变颜色）。

    `if (hueValue < 40) {`

    如果色相值过低，则重置为最大值。

        `hueValue = 360;`
    }

    `satValue = 100;`

    设置 `satValue`。

    `brightValue = 100;`

    设置 `brightValue`。

    `println("hueValue now ", hueValue);`

    在控制台窗口中显示当前值。

}

关闭 `keyPressed` 函数。

### 幕后原理

`PImages` 是什么？它们并非严格意义上的对象。这里没有使用 `new` 运算符。这让我意识到其中有些不同寻常的地方。以下方法未能得到我所谓的备份图像：

```
backup = original;
```

通过修改 `pixels` 数组来更改原始图像会导致两个 `PImages` 对象都发生变化。当我使用以下两个语句时，也发生了同样的情况：

```
original = loadImage(..)
backup = loadImage(...)
```

相反，有效的方法是使用 `createImage` 创建一个新的 `PImage`，然后使用 `PImage.copy`。

## 第 6 章：图像与图形

Java 不支持 `color` 数据类型。你可能在阅读错误信息时已经发现了这一点。数据类型为 `color` 的变量实际上被视为具有 `int` 数据类型。

如果你要将 Processing 代码移植到 Java 中，你确实需要 Processing 库，并且可以使用 `color` 函数。你可以将这样的语句：

```
color cl = color(200, 100, 100);
```

改为：

```
int cl = color(200, 100, 100);
```

### 参考资料


好的，作为一名高级文档工程师和翻译员，我将严格遵循您的注意事项和示例，将提供的英文文本翻译成中文。


