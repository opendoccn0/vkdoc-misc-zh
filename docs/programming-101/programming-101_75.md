# `float disXsq = disX * disX;`

继续计算

`float disY = cy - y;`

继续计算

`float disYsq = disY * disY;`

继续计算

`float v = (disXsq / bwsq) +`

完成计算

`(disYsq/bhsq);`

`if (v<1) {`

isover 为真……
`removed = true;`

将按钮标记为已移除

`fill(bgcolor);`

将填充色设为背景色

`stroke(bgcolor);`

关闭描边

`ellipse(cx,cy,bw+8,bh+8);`

绘制椭圆以擦除按钮

（*续*）

