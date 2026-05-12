# `mouseDragged` 底层 Java 程序

### 位置

`mouseReleased` 底层 Java 程序

## 程序

制作路径与图像移动草图的主要编程技术包括：使用一个类来定义 `Location` 对象，以及使用一个布尔变量 `pathmade` 来确定草图的阶段或状态。`Location` 类相当简单，因为它只有一个方法，即构造方法。

程序中使用了三个鼠标事件函数来定义路径。其中，`mousePressed` 函数通过将 `path` 数组重置为空数组，然后立即添加（追加）当前鼠标位置来启动整个过程。该函数还将索引变量 `pathI` 设置为 0，并将布尔变量 `pathmade` 设置为 `false`。只要鼠标按钮被按下，`mouseDragged` 函数就会被反复调用，用于向 `path` 数组追加更多位置。`mouseReleased` 函数通过将 `pathmade` 设置为 `true` 来完成路径创建阶段。在这些情况下，通常需要考虑列表（例如 `path` 数组）的第一个条目以及后续条目。代码见表 4-4。

**表 4-4.** *制作路径与移动图像代码*

```
Location[] path = {};
```

将存储路径上的位置；初始化为空数组，这不同于没有初始值

```
Boolean pathmade = false;
```

指示当前处于哪个阶段

```
int pathI = 0;
```

路径数组的索引

```
String instructions = "Press mouse button down, drag, and release to make a path";
```

在窗口中显示的说明文字

```
float imageW;
```

图像的宽度；此值由计算得出

```
float imageH;
```

图像的高度；此值由计算得出

```
float half_imageW;imageMode(CENTER);
```

从默认的 `CORNER` 模式更改而来。用于让图像中心沿路径移动；此值由计算得出

```
float half_imageH;
```

用于让图像中心沿路径移动；此值由计算得出

```
PImage biker;
```

将存储图像

```
void setup() {
```

`setup` 函数的头部

```
  size(900, 600);
```

窗口的尺寸

```
  background(255);
```

窗口背景色为白色

```
  biker = loadImage("bikerchickWGrant.jpg");
```

加载图像

```
  imageW = biker.width/3;
```

以更小的宽度显示

```
  imageH = biker.height/3;
```

以更小的高度显示

```
  half_imageW = imageW/2;
```

计算得出宽度的一半

*(续)*

**表 4-4.** *(续)*

```
  half_imageH = imageH/2;
```

计算得出高度的一半

```
  strokeWeight(3);
```

路径线条的粗细

```
  fill(0);
```

说明文字颜色为黑色

```
  textSize(24);
```

设置所有文字的大小

```
  text(instructions,10,20);
```

显示说明文字

```
  frameRate(30);
```

降低帧率

}
`setup` 函数结束

```
void draw() {
```

`draw` 函数的头部

```
  if (pathmade) {
```

如果路径已制作完成，则显示图像

```
    background(255);
```

擦除窗口内容

```
    text(instructions,10,20);
```

重新显示说明文字

```
    Location p = path[pathI];
```

获取路径上的当前位置

```
    pathI++;
```

索引变量自增，准备下一次使用

```
    image(biker,p.xp-half_imageW, p.yp-half_imageH,imageW,imageH);
```

显示图像，通过调整使图像中心位于路径上

```
    if (pathI >= path.length) {
```

到达路径末尾后，重置到起点

```
      pathI = 0;
```

从路径起点重新开始移动

```
    }
```

`if (pathmade)` 子句结束

```
  }
```

`draw` 函数结束；如果路径正在制作中，则 `draw` 函数不执行任何操作

```
void mousePressed() {
```

`mousePressed` 函数的头部

```
  path = new Location[0];
```

通过创建一个新的空数组，将 `path` 数组设置为空

```
  pathI = 0;
```

将 `pathI` 设置为 0，用于索引

```
  pathmade = false;
```

不绘制图像

```
  path = (Location[]) append(path, new Location(mouseX,mouseY));
```

这将是 `path` 数组中的第一个元素

*(续)*

**表 4-4.** *(续)*

```
}
```

`mousePressed` 函数结束

```
void mouseDragged() {
```

`mouseDragged` 函数的头部；仅当按钮被按下时才被调用

```
  path = (Location[]) append(path, new Location(mouseX,mouseY));
```

在当前鼠标位置创建新的位置对象，并将其添加到路径数组中

```
  line(pmouseX,pmouseY,mouseX,mouseY);
```

从上一个鼠标位置到当前鼠标位置绘制一条线

```
}
```

`mouseDragged` 函数结束

```
void mouseReleased() {
```

`mouseReleased` 函数的头部

```
  pathmade = true;
```

设置此状态后，将开始绘制图像

```
}
```

`mouseReleased` 函数结束



