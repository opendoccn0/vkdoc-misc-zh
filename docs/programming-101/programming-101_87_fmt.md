# 第 10 章 3D

***表 10-4.***（*接上页*）

`rotateX(rotx);` // 绕 x 轴旋转，旋转量为 `rotx`

`rotateY(roty);` // 绕 y 轴旋转，旋转量为 `roty`

`scale(200);` // 放大（因为定义的立方体很小）

`TexturedCube(frog, flowers, makeup);` // 调用 `TexturedCube`，用图像绘制立方体

```
// 关闭 draw

void setRotation() {
  // setRotation 的函数头
  rotx += PI/400;
  // 递增 rotx
  roty += PI/400;
  // 递增 roty
}
// 关闭 setRotation

void TexturedCube(PImage tex1, PImage tex2, PImage tex3) {
  // TexturedCube 的函数头；参数是立方体相对两侧的三个图像；立方体大小为 2 像素 x 2 像素 x 2 像素
  beginShape(QUADS);
  // 开始一个形状，使用 QUADS 参数指示图像的贴图方式
  texture(tex1);
  // 使用第一个图像；它将贴到立方体 z 等于 1 和 -1 的面；这些是前面和后面
  vertex(-1, -1, 1, 0, 0);
  // 将面的角点连接到图像的角点；面的左上角连接到图像的左上角
  vertex(1, -1, 1, 1, 0);
  // 面的右上角连接到图像的右上角
  vertex(1, 1, 1, 1, 1);
  // 面的右下角连接到图像的右下角
  vertex(-1, 1, 1, 0, 1);
  // 面的左下角连接到图像的左下角
```

（*接上页*）