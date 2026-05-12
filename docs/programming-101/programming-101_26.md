# `Closes Thing`（关闭 Thing）

## `void move()`

move 方法的头部

`bx = bx + dx;`

增加 x 坐标

`by = by + dy;`

增加 y 坐标

```
if ((bx>=width) || (bx<=0)) {dx =
```

检查是否到达或超出左右窗口边界

```
-dx;}
```

“墙壁”；如果达到，则改变`dx`的符号

```
if ((by>=height) || (by<=0)) {dy =
```

检查是否到达或超出上下窗口边界

```
-dy;}
```

“墙壁”；如果达到，则改变`dy`的符号

```
}
```

关闭 move 方法

## `void show()`

show 方法的头部

无代码；该方法由子类中的`show`重写

```
}
```

关闭 show 方法

```
}
```

关闭 Thing 类

