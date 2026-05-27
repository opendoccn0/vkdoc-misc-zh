# `class Picture extends Thing`

`Picture`类的头部

```
PImage pic;
```

额外变量

```
PImage picR;
```

额外变量

## `Picture (float x, float y, float vx, float vy, int w, int h, String imagefilename, String imagefilenameR)`

`Picture`类构造函数的头部

```
super(x,y,vx,vy,w,h);
```

调用`Thing`构造函数

（*接上*）

第 4 章 类

***表 4-2.***（*接上*）

```
pic = loadImage(imagefilename);
```

加载图像并设置变量

```
picR = loadImage(imagefilenameR);
```

加载图像并设置变量

```
}
```

关闭`Picture`构造函数

### `void show()`

show 方法的头部

```
if (dx>0) {
```

通过检查`dx`的符号决定显示哪张图片

```
image(pic,bx,by,wdiam,hdiam);}
```

显示一张图片，关闭 if-true 子句

```
else {
```

否则

```
image(picR,bx,by,wdiam,hdiam);
```

显示另一张图片

```
}
```

关闭 else 子句

```
}
```

关闭 show 方法

```
}
```

关闭`Picture`类