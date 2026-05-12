# 底层 Java 程序

## MovieEvent

### 底层 Java 程序：电影的 `read` 方法

### 编程实现家庭拼贴画草图

表 8-2 列出了定义选项卡的代码和描述，即 `Item`、`ImageItem` 和 `MovieItem` 的类定义。表 8-3 列出了主程序的代码，该程序位于 `collage6` 选项卡中。请注意，`Item` 类既作为矩形的类定义，也作为 `ImageItem` 和 `MovieItem` 的父类。

我确实意识到这些代码可能看起来很长，但各个函数相当简短。

请记住，您不必要也不应该从头到尾地阅读，而应利用函数关系表（表 8-1）进行引导，在不同部分之间灵活切换。您也可以下载并使用在线源代码，当遇到问题时再回到这里查阅。

## 第 8 章：结合视频、图像和图形

### 表 8-2. 类定义代码

```java
class Item {

  // Item 的头部
  float xpos;       // 水平坐标，可变化
  float ypos;       // 垂直坐标，可变化
  float iwidth;     // 宽度
  float iheight;    // 高度
  int cred;         // 红色值
  int cgreen;       // 绿色值
  int cblue;        // 蓝色值

  // Item 构造函数的头部
  Item(float x, float y, float w, float h, int red, int green, int blue) {
    xpos = x;           // 设置初始水平坐标
    ypos = y;           // 设置初始垂直坐标
    iwidth = w;         // 设置宽度
    iheight = h;        // 设置高度
    cred = red;         // 设置红色值
    cgreen = green;     // 设置绿色值
    cblue = blue;       // 设置蓝色值
  }                     // 构造函数结束

  // isOver 方法的头部
  boolean isOver(float x, float y) {
    // 返回与四个边界的计算结果
    return ((x > xpos) && (y > ypos) && (x < (xpos + iwidth)) && (y < (ypos + iheight)));
  }                     // isOver 结束

  // removeIt 的头部
  void removeIt(int i) {
    removeFromItemsArray(i); // 从 Items 数组中移除
  }                          // removeIt 结束

  // display 的头部
  void display() {
    fill(cred, cgreen, cblue); // 设置颜色
    rect(xpos, ypos, iwidth, iheight); // 绘制矩形
  }                           // display 结束

  // move 的头部
  void move(float dx, float dy) {
    xpos += dx;  // 逐步调整 xpos
    ypos += dy;  // 逐步调整 ypos
  }              // move 结束

  // duplicate 的头部
  void duplicate() {
    Item copy;          // 用于存放副本
    copy = new Item(xpos + 10, ypos + 10, iwidth, iheight, cred, cgreen, cblue); // 创建新的 Item，位置偏移
    items = (Item[]) append(items, copy); // 添加到 Items 数组
  }                       // duplicate 结束

  // restart 的头部
  void restart() {
  }  // 空方法结束

  // pauseMovie 的头部
  void pauseMovie() {
  }  // 空方法结束
}  // Item 类定义结束
```

### 表 8-2（续）

```java
class MovieItem extends Item {

  // MovieItem 子类的头部，继承自 Item
  Movie imovie;               // 引用 Movie 对象
  String movieFileName;       // 保存电影文件名，用于 duplicate
  PApplet paref;              // 保存对 PApplet 的引用，用于 duplicate

  // 构造函数
  MovieItem(float x, float y, float w, float h, String mfn, PApplet par) {
    super(x, y, w, h, 255, 255, 255);  // 调用父类构造函数，设置基础变量

    // 设置白色矩形
    imovie = new Movie(par, mfn);  // 设置对 Movie 的引用
    movieFileName = mfn;           // 设置文件名
    paref = par;                   // 设置对 PApplet 的引用
    imovie.loop();                 // 开始播放电影
  }  // 构造函数结束

  // removeIt 的头部
  void removeIt(int i) {
    imovie.stop();      // 停止电影
    imovie = null;      // 额外预防措施，移除对电影的链接，以便垃圾回收
    super.removeIt(i);  // 调用父类方法
  }  // removeIt 结束

  // duplicate 的头部
  void duplicate() {
    Item copy;          // 将存放副本
    copy = new MovieItem(xpos + 10, ypos + 10, iwidth, iheight, movieFileName, paref); // 创建 MovieItem；这将启动新的 Movie，注意引用 paref
    items = (Item[]) append(items, copy); // 添加到 items
  }  // duplicate 结束

  // display 的头部
  void display() {
    image(imovie, xpos, ypos, iwidth, iheight);  // 在窗口中绘制当前帧
  }  // display 结束

  // restart 的头部
  void restart() {
    imovie.jump(0);  // 跳转到第一帧
    imovie.loop();   // 开始播放电影
  }  // restart 结束
}
```



