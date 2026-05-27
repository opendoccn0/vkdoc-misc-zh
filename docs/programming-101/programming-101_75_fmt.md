# 计算与按钮移除逻辑

## 计算距离平方
```python
float disXsq = disX * disX;
```
继续计算
```python
float disY = cy - y;
```
继续计算
```python
float disYsq = disY * disY;
```
继续计算
```python
float v = (disXsq / bwsq) +
```
完成计算
```python
(disYsq/bhsq);
```

## 按钮移除判断
```python
if (v<1) {
```
`isover` 为真……
```python
removed = true;
```
将按钮标记为已移除
```python
fill(bgcolor);
```
将填充色设为背景色
```python
stroke(bgcolor);
```
关闭描边
```python
ellipse(cx,cy,bw+8,bh+8);
```
绘制椭圆以擦除按钮

（续）