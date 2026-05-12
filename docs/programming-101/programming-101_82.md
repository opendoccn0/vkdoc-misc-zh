# 代码分析与排版

## 代码片段

```
if ((z>zstart)&&(x>=xend)) {
    z--;
    rotateAndDraw(4);
} else {
    if (x>xstart) {
        x--;
        rotateAndDraw(5);
    } else {
        z++;
        rotateAndDraw(6);
        if (z>zend) {forward = true;}
    }
}
```

`void rotateAndDraw(int p)`函数处理不同段落的旋转逻辑：

```java
void rotateAndDraw(int p) {
    a = a + PI/10;
    translate(x, y, z);
    switch(p) {
        case 1:
            rotateX(a);
            break;
        case 2:
            rotateZ(a);
            break;
        case 3:
            rotateX(-a);
            break;
        case 4:
            rotateX(a);
            break;
        case 5:
            rotateZ(-a);
            break;
        case 6:
            rotateX(-a);
            break;
    }
    shape(ball);
}
```

`void keyPressed()`函数切换移动状态：

```java
void keyPressed() {
    moving = !moving;
}
```

---

## 第 10 章 3D

### 旋转立方体操作概述

示例，如图 10-2 所示，基于 Processing 文档中描述的纹理立方体。我再次强调，该草图需要实际运行才能充分理解。用户可以使用鼠标旋转立方体。请注意，将鼠标向右或向左拖动会导致立方体绕`y`轴旋转。将鼠标向上或向下拖动会导致立方体绕`x`轴旋转。如果对角线拖动鼠标，立方体会同时绕两个轴旋转。

我添加的功能是：在用户无操作一段时间后，立方体会自行旋转。这是一个不错（虽然可能有点诡异）的效果，它展示了一种处理无事件发生的技术。

### 实现旋转立方体

我将其作为特色示例之一，因为它包含我的改进，并且我认为它值得超出文档本身提供的额外关注。此示例展示的主要 Processing 功能是将图像形式的纹理应用到立方体的各个面上。

#### 规划

我决定使用三张图像作为纹理，每张图像对应立方体的一对相对面。

参照纹理立方体示例，将纹理（即图像）应用到 3D 形状的一部分时，可以使用单位测量值（而非精确像素尺寸）来关联一组 3D 坐标（三个数字）与一组 2D 坐标（两个数字）。立方体的每个面都与三张图像中的一张相关联。

设置两个全局变量来存储绕`x`轴的旋转量（`rotx`）和绕`y`轴的旋转量（`roty`）。这些值通过两种方式之一进行设置。

如果用户拖动鼠标，则会调用`mouseDragged`函数。通过计算，使用上一次鼠标`x`坐标（保存在`pmouseY`中）与当前`x`坐标（保存在`mouseY`中）的差值来设置`rotx`。`roty`的计算则是`mouseX`与`pmouseY`的差值。代码如下：

```java
void mouseDragged() {
    float rate = 0.01;
    last = millis();
    rotx += (pmouseY - mouseY) * rate;
    roty += (mouseX - pmouseX) * rate;
}
```



