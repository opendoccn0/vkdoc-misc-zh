# 取消下一行的注释以删除中间SVG文件

`# File.unlink("#{filename}.svg")`

`end`

`end`

`ImageMagick` 的 `convert` 工具负责执行转换工作。`convert` 几乎能将任意图像格式转换为其他任意格式。还有大量其他转换器支持不同的 SVG 功能子集。`ImageMagick`、`Apache Batik`、`rsvg` 以及 `Cairo` 渲染库都提供了执行此转换的程序。请根据你的操作系统选择最方便易用的工具。

除非你在使用系统上的 `ImageMagick` 时遇到问题（或需要更好的 SVG 支持），我目前建议你使用它。它适用于大多数平台，可在 [www.imagemagick.org](http://www.imagemagick.org) 获取，或通过 Linux（使用发行版的包管理系统）或 Mac（尝试 `MacPorts`）的包管理器安装。

如果你希望删除中间的 SVG 文件，调用 `File.unlink` 非常简单。但传入 `Template` 的这个 `objbinding` 是什么呢？

## 绑定对象

`ERB` 的 `RDoc`（标准 Ruby 文档格式）页面指出，`ERB` 实例的 `result` 方法接受一个 `Binding` 对象。什么是 `Binding` 对象？如果你深入探索一下，会发现 `Binding` 类在 Ruby 核心 API 文档中有记载。但文档内容很简略。`Binding` 除了 `Object` 提供的方法外，不支持任何额外方法。那么 `Binding` 对象是做什么用的呢？

`Binding` 对象表示来自某个位置的可见作用域。它们没有方法，因为其设计意图就是保持不透明。你可以随时使用 `binding` 内核方法捕获当前绑定。

```ruby
mybinding = binding()
```

然后，这个 `Binding` 可以传递给少数其他方法，其中之一就是 `eval`。

考虑以下示例。

```ruby
def binding_with_foo
  foo = 7
  return binding
end

bf = binding_with_foo
eval("foo")  # => NameError: undefined local variable or method 'foo' for main:Object.
eval("foo", bf)  # => 7
```

因此，`Binding` 对象会记住在其创建时你所能看到的所有变量。通过接受一个 `Binding` 对象，`ERB` 允许你准确确定嵌入式 Ruby 表达式被求值的上下文环境。

> **提示：** Ruby 扩展项目（为多种核心 Ruby 类提供额外实用方法）为 `Binding` 类新增了几个纯 Ruby 方法，使其不那么不透明。其中包括用于访问内部变量的 `[]` 和 `[]=` 方法，以及 `defined?`、`eval`、`local_variables`，还有非常强大的 `of_caller`，它能让你获取调用方方法的绑定。这些方法中的许多都是通过 `eval` 和包含 Ruby 表达式的字符串实现的。

你需要注意从何处获取 `Binding` 对象。如果在对模板调用 `results` 时简单地调用内核 `binding` 方法，那么 `filename` 和 `file` 变量可能已经在该方法中定义。在这种情况下，由于你在模板内没有使用这两个名称，不会造成什么损害。然而，在 Web 应用模板中，这可能会导致错误。你可以通过以下技巧获得一个近乎干净的环境：

```ruby
class Animation
  def objbinding
    return binding
  end
end
```

此方法没有参数和变量，因此它提供了尽可能干净的环境。然后你将这个环境捕获为绑定，并将其传递给 `ERB`。

现在你只需要注意不要意外调用对象的实例方法。不幸的是，这很容易发生，因为 Ruby 会刻意让内部方法调用看起来与临时变量访问一模一样。牢记这一点有助于避免此类错误。

既然你已经有了访问动画高度、宽度、当前帧和内容的方法，你就拥有了填充模板所需的一切。

## 用对象封装SVG

你可以轻松创建一个轻量级封装类来表示 `SVGObject`。

```ruby
class SVGObject
  def initialize(name, attrs={})
    @name = name
    @attrs = attrs
    @contents = []
  end
end
```

`name` 参数是 XML 节点名，`attrs` 是其属性。因此 `SVGObject.new(:rect, :x => 0, :y => 0, :width => 100, :height => 100)` 会变成 `<rect x="0" y="0" width="100" height="100">`。

可以使用 `[]` 和 `[]=` 方法读取或设置属性，并使用 `add` 方法添加嵌套对象。

```ruby
class SVGObject
  def [](key)
    @attrs[key]
  end

  def []=(key, value)
    @attrs[key] = value
  end

  def add(obj)
    @contents.push(obj)
    return self
  end
end
```

在渲染时，`render` 方法会将对象直接转换为 SVG。

```ruby
class SVGObject
  def render(frame)
    attrs = @attrs.map{|k, v| %Q{#{k}="#{v}"} }.join(' ')
    body = @contents.map{|obj| obj.render(frame) }.join("\n")
    return %Q{<#{@name} #{attrs}>#{body}</#{@name}>}
  end
end
```

虽然并非绝对必要，但 `move_to` 和 `move_by` 方法是操作 x 和 y 坐标的便捷方式。

```ruby
class SVGObject
  def move_by(xd, yd)
    raise "Has no coordinates" unless @attrs[:x] && @attrs[:y]
    @attrs[:x] = @attrs[:x] + xd
    @attrs[:y] = @attrs[:y] + yd
    return self
  end

  def move_to(x, y)
    @attrs[:x] = x
    @attrs[:y] = y
    return self
  end
end
```

你可以在任何需要简单访问 SVG 图形的地方使用这些 `SVGObject` 子类的实例。例如，考虑这个绘制矩形的子类：

```ruby
class Rect < SVGObject
  def initialize(x=0, y=0, width=100, height=100, attrs={})
    attrs[:x] = x
    attrs[:y] = y
    attrs[:width] = width
    attrs[:height] = height
    super(:rect, attrs)
  end
end
```

当然，`SVGObject` 子类也可以复杂得多。

## 绘制一个立方体

让我们使用 SVG 封装类来绘制一个立方体，利用特殊的 SVG `<g>` 标签将多边形组合在一起。我们将采用立方体的等轴测视图。等轴测透视非常有趣，因为它可以创建可识别的 3D 环境而无需使用透视缩短（代价是精度略有损失——存在一些微妙的扭曲）。这种效果之所以有效，是因为立方体的每条边都绘制成相同的长度。它在较老的视频游戏中尤为流行，因为它极大地简化了渲染引擎。实际上，我们不会使用精确的等轴测尺寸，但数值应足够接近以保持视觉效果（立方体边长将是 25 × 25 × 22.4）。你可以通过以下多边形描述进行验证。

相应地，由于这种透视关系，需要一些额外的数学运算来将简单的网格索引 `x` 和 `y` 值转换为真实的 SVG 坐标 `x` 和 `y` 值。

```ruby
class Cube < SVGObject
  def initialize(x, y, z)
    super(:g)
```