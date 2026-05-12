# 跳跃缓冲与蓄力跳跃机制

## 代码：跳跃缓冲的伪代码

```csharp
if ( key_jump_pressed && !onground )
{
    JumpBuffer = 0.3f;
}
```

其次，你需要一个每帧运行的 `Update` 方法。在 Unity 中，`Update()` 是一个非常特殊的方法，它会随游戏每一帧的变化而被调用。这正是处理输入代码的合适位置。同时，由于它在每帧变化后被调用，你必须考虑每帧之间的延迟——因为不同设备的渲染能力不同，每帧耗时也不一样。Unity 为此提供了帮助：一个名为 `Time.DeltaTime` 的属性存储了自上次 `Update` 调用以来的时间差，你可以用它来缩放调用。

因此，在你的场景中，你需要每帧检查跳跃缓冲是否归零。如果未归零，就从缓冲值中减去一个微小的量，然后在下一帧再次检查。根据你在伪代码中的编写情况，这段代码会运行四次/帧，之后缓冲值才会降至零以下。

## 代码：跳跃缓冲的伪代码

```csharp
void Update()
{
    if(JumpBuffer < 0) return;
    JumpBuffer -= 0.1f;
}
```

最后，在你的 `onground` 方法中，你只需要添加一个条件：当角色处于地面时，如果跳跃缓冲大于零，就执行跳跃。

## 代码：跳跃缓冲的伪代码

```csharp
if (onground || JumpBuffer > 0)
{
    //跳跃
}
```

这会让跳跃按键的手感变得流畅许多。玩家甚至可以通过长按按钮来获得一种弹性的感觉。

但这还不是跳跃机制的终点。还有更多内容。玩家有时会期望，如果更长时间地按住按钮，角色能跳得更高。用力按压按钮实际上不应产生额外效果，但你可以满足“按得越久跳得越高”的期望。

那么如何实现呢？我们来看看 Unity 的 C# 代码。你需要管理两个变量：一个充电器，用于存储按钮按下的时长；以及一个放电布尔值，一旦按钮被释放，该值就变为 true：

```csharp
private float charger = 0f;
private bool discharge = true;
public Rigidbody rb;

// Update 将接收输入数据
void Update ()
{
    // 如果正在按下空格键，则使用按下时间对 charger 变量进行充电
    if (Input.GetKey(KeyCode.Space))
    {
        charger += Time.deltaTime;
    }
    // 松开按键时，将布尔值 'discharge' 设为 true
    if (Input.GetKeyUp(KeyCode.Space))
    {
        discharge = true;
    }
}
```

*参考链接：* [`https://answers.unity.com/questions/1459064/long-press-for-charged-jump.html`](https://answers.unity.com/questions/1459064/long-press-for-charged-jump.html)

现在，你将根据这两个变量来控制角色跳跃或下落。

当玩家按住按钮时，你希望角色获得持续增加的跳跃力。因此，你需要持续向其刚体组件增加速度。（注意：这必须从检视面板或 `start` 方法中进行赋值。）持续增加速度可以确保角色随着玩家按住按钮的时间变长而跳得更高。

一旦玩家松开跳跃按钮，你就需要停止向角色施加力。

为此，你可以使用 `FixedUpdate` 方法，而不是 `Update` 方法。为什么？`FixedUpdate` 也是 Unity 提供的一个特殊方法。它与 `Update` 方法非常相似，但并非每帧调用，而是在实时中按固定间隔调用。因此，如果你希望以固定间隔更新某些内容，这就是你要使用的方法。此外，`FixedUpdate` 主要由物理引擎调用。所以，任何与物理相关的代码都应放在这里，因为所有物理更新都在调用此方法之前完成。你接下来要编写的代码需要访问一些与物理相关的功能，因此你需要使用 `FixedUpdate`。

```csharp
// 使用 FixedUpdate，因为我们正在处理 Unity 的物理系统
private void FixedUpdate()
{
    // 当（discharge == true）时
    if (discharge)
    {
        // 设置跳跃力并赋予新速度
        jumpForce = 10 * charger;
        rb.velocity = new Vector2(rb.velocity.x, jumpForce);
        // 重置 discharge 和 charger 的值
        discharge = false;
        charger = 0f;
    }
}
```

*参考链接：* [`https://answers.unity.com/questions/1459064/long-press-for-charged-jump.html`](https://answers.unity.com/questions/1459064/long-press-for-charged-jump.html)

不过，这段代码有一个小问题：只要玩家按住按钮，它就会持续增加速度，这显然是不合理的。你不希望速度无限制地增加，应该有一个能到达的最大速度。因此，你需要添加某种钳制代码。在 Unity 中，你可以这样做：

```csharp
float jumpForce = Mathf.Clamp(10 * charger, minforce, maxForce);
```

`Mathf.Clamp` 是 Unity 的一个库函数，它将给定的值钳制在最小值和最大值之间。这样一来，你就永远不会低于或超过某个阈值。

`Clamp` 是如何工作的？

它将给定值钳制在指定的最小浮点数和最大浮点数之间，如果给定值在最小值和最大值范围内，则返回该值：

```csharp
public static float Clamp(float value, float min, float max);
```

至此，你的“如何不搞砸跳跃机制”的故事就告一段落了。将这些解决方案整合到一个代码中，对你来说是一次很好的练习。我们强烈建议你带着这些跳跃特性，动手编写一个小型角色控制器。



