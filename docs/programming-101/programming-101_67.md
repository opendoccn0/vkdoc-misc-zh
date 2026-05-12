# 第 8 章：结合视频、图像与图形

## 表 8-2（续）

```
void pauseMovie() {
    // pauseMovie 函数头
    imovie.pause();
    // 暂停（使用 Movie 对象的方法）
}
// 关闭 pauseMovie 函数
}
// 关闭 MovieItem 类定义

class ImageItem extends Item {
    // ImageItem 类头
    PImage myImage;
    // 引用 PImage 对象
    String filename;
    // 文件名，用于复制操作

    ImageItem(float x, float y, float w, float h, String imagefilename) {
        // 构造函数头
        super(x, y, w, h, 255, 255, 255);
        // 调用父类构造函数设置基本变量
        // 初始化白色矩形
        filename = imagefilename;
        // 保存文件名
        myImage = loadImage(imagefilename);
        // 设置 PImage 对象
    }
    // 关闭构造函数

    void duplicate() {
        // duplicate 函数头
        Item copy;
        // 用于保存副本
        copy = new ImageItem(xpos + 10, ypos + 10, iwidth, iheight, filename);
        // 创建新的 ImageItem，位置偏移
        items = (Item[]) append(items, copy);
        // 添加到 items 数组
    }
    // 关闭 duplicate 函数

    void display() {
        // display 函数头
        image(myImage, xpos, ypos, iwidth, iheight);
        // 绘制图像
    }
    // 关闭 display 函数
}
// 关闭类定义
```

如前所述，表 8-3 展示了主选项卡（标记为`collage6`）的代码。我保留了这个名称，以便让您知道我的程序经历了多次修订。

## 表 8-3：`collage6`的代码

```
import processing.video.*;
// 导入视频库

MovieItem myMovieItem;
// 由 setup 函数使用

Item[] items = {};
// 将容纳所有项目，初始为空数组

Item curItem = null;
// 将保存当前拖拽的项目

void setup() {
    // setup 函数头
    size(1000, 1000);
    // 设置窗口尺寸

    Item myItem1 = new Item(10, 30, 100, 200, 250, 0, 200);
    // 创建矩形项目
    items = (Item[]) append(items, myItem1);
    // 添加到 items 数组

    Item myItem2 = new Item(500, 800, 200, 100, 0, 100, 100);
    // 第二个矩形
    items = (Item[]) append(items, myItem2);
    // 添加到 items 数组

    myMovieItem = new MovieItem(250, 200, 300, 200, "snowman.mov", this);
    // 创建 MovieItem，包括创建 Movie 并启动 Movie。this 指向 PApplet
    items = (Item[]) append(items, myMovieItem);
    // 添加到 items 数组

    ImageItem myImage = new ImageItem(10, 500, 205, 154, "pigtails1.JPG");
    // 创建第一个 ImageItem
    items = (Item[]) append(items, myImage);
    // 添加到 items 数组

    myImage = new ImageItem(600, 300, 300, 400, "climbing.jpg");
    // 创建第二个 ImageItem
    items = (Item[]) append(items, myImage);
    // 添加到 items 数组
}
// 关闭 setup 函数
```

## 表 8-3（续）

```
void draw() {
    // draw 函数头
    background(255);
    // 清除窗口
    text("c 复制，d 删除，t 移至顶层，p 暂停视频，r 重新播放。", 5, 20);
    // 输出操作说明

    for (int i = 0; i < items.length; i++) {
        // 遍历 items 数组
        items[i].display();
        // 显示每个项目
        // 调用相应的方法
    }
    // 关闭 for 循环
}
// 关闭 draw 函数

int overWhich() {
    // overWhich 函数头。此函数确定鼠标悬停的第一个项目
    for (int i = 0; i < items.length; i++) {
        // 遍历 items 数组
        if (items[i].isOver(mouseX, mouseY)) {
            // 是否悬停在该项目上
            return i;
            // 返回索引（退出函数）
        }
        // 关闭 if 条件语句
    }
    // 关闭 for 循环
    return -1;
    // 未在 for 循环中退出函数，返回-1
}
// 关闭 overWhich 函数

void keyPressed() {
    // keyPressed 函数头
    int i;
    // 将保存 overWhich 的返回值
    i = overWhich();
    // 调用 overWhich 函数

    if (i < 0) {
        // 若为负数，表示未悬停在任何项目上
        return;
        // 返回；无操作
    }
    // 关闭 if 条件语句
```

## 表 8-3（续）

```
    else {
        // 否则
        switch(key) {
            // 根据按下的字母键进行分支处理
            case 'c':
                items[i].duplicate();
                // 复制第 i 个位置的元素并添加到 items 数组
                break;
                // 退出 switch
            case 'd':
                items[i].removeIt(i);
                // 从 items 数组中删除第 i 个元素
                break;
                // 退出 switch
            case 't':
                swapThem(i, items.length - 1);
                // 将该元素与最后一个元素交换，即移至顶层
                break;
                // 退出 switch
            case 'r':
                items[i].restart();
                // 重新开始该项目
                break;
                // 退出 switch
            case 'p':
                items[i].pauseMovie();
                // 暂停该项目
                break;
                // 退出 switch
            default:
                println("无效按键");
                // 在控制台显示
                break;
                // 退出 switch（由于是最后一项，非严格必需）
        }
        // 关闭 switch 语句
    }
    // 关闭 else 子句
}
// 关闭 keyPressed 函数
```

```
void swapThem(int j, int k) {
```


好的，作为一名高级文档工程师和翻译员，我将遵循您给出的注意事项和示例，将提供的英文文本翻译成中文。

译文：


```c
// `swapThem` 的头部；通用的函数，尽管
// 仅用于与最顶层的项交换
// ( *续*)

## 第 8 章 合并视频、图像和图形

***表 8-3.** * ( *续*)

`Itemtemp;`
// 需要一个占位符

`temp = items[j];`
// 设置位置 j 的项

`items[j] = items[k];`
// 交换位置 k 的项

`items[k] = temp;`
// 设置位置 k 的项
// 关闭 `swapThem`

`void removeFromItemsArray(int i) {`
// `removeFromItemsArray` 的头部

`Item[] tempitems = new Item[items.`
// 创建一个新数组，大小比当前 Items 数组小 1

`length-1];`

`for (int k = 0; k<i;k++) {`
// 循环直到要移除的项

`tempitems[k] = items[k];`
// 复制第 k 个项
// 关闭循环

`for (int k=i+1;k<items.length;k++)` // 从要移除的项之后开始循环
`{`

`tempitems[k-1] = items[k];`
// 复制第 k 个项
// 关闭循环

`items =tempitems;`
// 将 `items` 设置为刚刚创建并填充的数组
// 关闭 `removeFromItemsArray`

`void mousePressed() {`
// `mousePressed` 的头部

`int i;`
// 将保存项的索引

`i = overWhich();`
// 检查是否在任何项上

`if (i>=0) {`
// 如果这是一个有效的项

`curItem = items[i];`
// 设置 `curItem`
// 关闭 if 真子句
// 关闭 `mousePressed`

`void mouseDragged() {`
// `mouseDragged` 的头部

`float dx;`
// 将保存 x 的增量

`floatdy;`
// 将保存 y 的增量

`if (curItem!=null) {`
// 仅在 `curItem` 已设置时执行

`dx = mouseX- pmouseX;`
// 计算水平变化

`dy = mouseY- pmouseY;`
// 计算垂直变化

`curItem.move(dx,dy);`
// 设置 `curItem` 按这些量移动
// 关闭 if 子句
// 关闭 `mouseDragged`

`void mouseReleased(){`
// `mouseReleased` 的头部

`curItem = null;`
// 将 `curItem` 设置为 null，表示不再拖动
// 关闭 `mouseReleased`

`void movieEvent(Movie m) {`
// `movieEvent` 的头部

`m.read();`
// 为指定的 Movie 读取下一帧
// 关闭 `movieEvent`

**要查阅的内容**

您应该阅读关于视频使用的文档。这包括文件中的视频和从摄像头捕获的视频。如果您的计算机上有网络摄像头，您可以研究如何将其包含在草图中。

**如何使其成为你自己的**

添加其他类型的项目，包括绘图，也许您为第 1 章制作的绘图。

受到最后两章的启发和指导，合并拼贴画制作者访问其自己计算机或网站上的图像文件和视频文件的方法。

这里给出的拼贴示例通过允许一个视频的多个副本，结果使得 Annika 与自己一起唱轮唱。如果您决定允许多个影片，要么通过将视频文件上传到数据文件夹，要么提供拼贴画制作者动态添加视频的能力，您可能需要解决声音太多的问题。我在使用 JavaScript 的一个程序中采用的一种方法是为每个视频指定一个音量级别。然而，现在网络上关于视频自动播放的政策使得我选择在我的拼贴程序中静音音频。

您可以加入视频控件。也许您希望重新启动操作从视频暂停的位置继续播放。

这是我额外的一个示例。我在代码部分包含了一个草稿，展示了折叠折纸模型——接吻鱼的步骤说明。这源于我在用另一种语言（JavaScript）工作时，新增了合并线绘和视频的功能。我意识到折纸说明由一系列步骤组成，每个不同的步骤可能有最适合的格式。在我的示例中，大多数步骤都是线绘，每个都是动态构建的，风格类似于标准折纸图。例如，见图 8-3，它使用虚线和一个箭头表示下一步折叠。细实线表示过去折叠留下的折痕。

***图 8-3.** 制作接吻鱼的步骤*

```



