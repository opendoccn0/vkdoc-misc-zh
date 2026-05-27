# 第 9 章 单词猜谜游戏

***表 9-4*** （*续*）

```java
`return (true);`
```

返回真

```java
}
```

结束 `isover` 判断

```java
`else {`
```

否则

```java
`return (false);`
```

返回假

```java
}
```

结束 else 子句

```java
}
```

结束 `isover` 方法

```java
`void display() {`
```

`display` 方法的头部

//display 仅在回合开始时调用

无需检查 `removed` 变量

```java
`fill(col);`
```

设置填充色

```java
`ellipse(cx,cy,bw,bh);`
```

绘制椭圆

```java
`fill(0);`
```

将填充色设为黑色

```java
`textAlign(CENTER,CENTER);`
```

设置对齐方式

```java
`text (label,cx,cy-2);`
```

在椭圆内部绘制文字

```java
`textAlign(LEFT);`
```

重置对齐方式

```java
`}`
```

结束 `display` 方法

```java
`}`
```

结束 `Button` 类

### 需要查阅的内容

查阅 `String` 方法。

查阅由逗号分隔值构成的表格的处理方式，并思考如何将它们用于其他应用程序。

研究文字的构成方式，包括使用透明像素来生成字母的平滑边框。

学习操作颜色的方法，例如使用 `TINT` 或 `GRAY` 进行过滤。