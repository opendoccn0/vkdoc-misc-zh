# 3D 坐标，*而非* SVG 坐标

`@x`, `@y`, `@z = x, y, z`

`svgx = (x * 20) + (y * -20)`

`svgy = (x * 10) + (y * 10) - (z * 20)`

`self[:transform] = "translate(#{svgx}, #{svgy})"`

`self[:fill] = "#FEFEFE"`

`self[:stroke] = "#000000"`

`self[:'stroke-width'] = 1`

`add(SVGObject.new(:polygon, :points => "0,10 20,20 40,10 20,0")) add(SVGObject.new(:polygon, :points => "0,10 0,35 20,45 20,20")) add(SVGObject.new(:polygon, :points => "20,20 20,45 40,35 40,10")) end`

`end`

在立方体内部，你描述了三个多边形，分别对应三个可见面（见图 3-3）。通过在 `<g>` 标签中设置 `fill`、`stroke` 和 `stroke-width` 等属性，这些属性也会对立方体的各个面生效。最重要的是，你将使用 `translate` 变换来将立方体定位到合适的几何位置，据此将立方体向左、向右、向上或向下移动。

**图 3-3.** *一个简单的（近乎）等轴测立方体*

911Xch03.qxd 10/22/07 12:21 PM 第 67 页

第 3 章 ■ 让 Ruby 动起来

**67**

**绘制多个立方体**

在接下来的几个小节中，你将主要专注于为简单的几何形状制作动画。让我们制作一个能与朋友分享的、专业的 Ruby 动画。甚至，你还可以为它配上音乐。如果你在前一章中创作了一些内容，这就可以成为伴随它的音乐视频。

让视频与音乐同步并不成问题。例如，如果音乐有 120 BPM，相当于每秒两拍。如果歌曲每小节有四拍，那么每两秒就会有一个新的强拍，而每个新的拍子每半秒触发一次。你只需要确保最终的视频帧率是该时间间隔的一个比例，以便在每一拍上都产生帧变化，并且如果需要，你可以根据需要向上或向下缩放帧数。

**领域特定语言**

如果你在 Ruby 社区中待得足够久，你很可能已经听够了有关领域特定语言（DSL）的内容。DSL 是一个很棒的工具，自从它们惊人地流行起来后，就获得了大量关注。

马丁·福勒将 DSL 分为两类：内部 DSL 和外部 DSL。

*内部 DSL* 无非就是你的编程语言，加上你为最简便地描述问题领域而添加的任何定义和扩展。大多数 Ruby DSL 都属于这种类型（尽管它们热衷于尽情拉伸可怜的 Ruby 语法）。Lisp DSL 也最好被描述为内部 DSL，尽管正如你在第 2 章中所见，宏和 S 表达式赋予了你非凡的能力来改变语言求值的方式，这引发了一些疑问。

*外部 DSL* 同样是为特定问题领域设计的，但它们并非以宿主编程语言的语法编写，而是宿主语言知道如何求值的迷你语言。

令人沮丧的是，你有时会在 Ruby 代码中看到 DSL 被用在不该用的地方。它们常常被用来避免编写解析器，劫持 Ruby 自身的语法。不幸的是，这种技术在压力下往往会崩溃。下面是一个你可能会在第 5 章中尝试使用的 DSL 示例，用于配置回合制策略游戏中的怪物：

```
monster "Dragon" do
  hp 10
  attack 7
  defense 0.5
end
```

我很喜欢上面这段代码的可读性。新手也能看懂它。它看起来几乎就像是由新手编写的。但真的是这样吗？这是个好问题。复制粘贴或许可行，但一旦你要求新手开始记住这种格式，他们就会开始产生疑问。例如，怪物名字后面的 `do` 这个词是什么意思？为什么名字要用引号括起来，而其他内容却不用？为什么十进制数必须以零开头？所有这些问题的答案当然是因为你使用了 Ruby 语法（即使你假装没有）。

或者在一个更糟的场景中，假设一个天真的用户决定给龙添加一个新属性：




monster "Dragon" do

hp 10

attack 7

defense 0.5

breathes "FIRE!"

end

假设用户成功将"FIRE!"放入引号中，他们会因为`breathes`而收到一个未定义方法错误。另一方面，如果用户意外调用了一个已存在的方法，结果可能会更加有趣：

monster "Dragon" do

hp 10

attack 7

defense 0.5

chomp knights

end

虽然这还不是他能生成的最奇怪的错误，但请看这个：monster "Demon" do

require binding

end

在提出这些警告之后，你准备好犯同样的错了吗？我通过告诉自己这段代码仅供专家使用来合理化这种行为（但请尽量感到一丝愧疚）。

以下是你希望能够使用的内部 DSL 示例，它写在`GridDrawer.new`块中：

anim = Animation.new(800, 800)

cubes = SVGSorted.new

anim.add(cubes)

griddrawer = GridDrawer.new(cubes) do

north(2)

east(2)

south(2)

west(2)

up(2)

end

anim.step{ griddrawer.step }

anim.run(20)

## 实现`GridDrawer`

`GridDrawer`执行的功能与`Etch A Sketch`相同，其核心实现很简单。它接收一个容器，并根据用户的命令向其中添加立方体。

你可以这样创建一个带容器、初始坐标集和命令列表的`GridDrawer`：

griddrawer = GridDrawer.new(cubes, 4, 4, 0) do

north

north

east

east

up

end

`GridDrawer`会将每个执行的命令填充到你的`cubes`容器中。

提供给构造函数的代码块就是命令列表。该块在`GridDrawer`对象上通过`instance_eval`执行，因此块中的`north`等方法调用会在对象本身上调用，这是通过如下方式实现的：

```
self.instance_eval(&@block)
```

以下是导航方法`north`的初始实现。这段代码假设存在一个`draw`方法，用于在`cube drawer`的`x`、`y`和`z`坐标所描述的位置放置一个立方体。

def north

@y -= 1

draw

end

> **注意**：SVG 定义 (0, 0) 为视图的左上角。这些立方体使用相同的方向（尽管比例不同）。在上述代码中，`north`被定义为显示器的右上角。

你需要为每个方向重复此方法存根：`north`、`south`、`east`、`west`、`up`和`down`。随着这些方法共享的代码扩展，这种做法的可扩展性很差。例如，如果你希望能够指定在某个特定方向上连续绘制多个步骤，那么能够编写如下代码会很方便：

griddrawer = GridDrawer.new(cubes, 4, 4, 0) do

north(2)

east(2)

up

end

这个改动很简单：

def north(n=1)

n.times do

@y -= 1

draw

end

end

但将所有其他方向方法都传播这种代码开始显得有些繁琐。你应该立即考虑重构这些方向方法。如果你愿意将循环和坐标运算移到`draw`中，代码可以简化为：

def north(n=1)

draw(n, 0, -1, 0)

end

你还会用到像`northwest`这样的指令，用于在向北一个单位的同时向西一个单位绘制一个立方体。`northwest`的定义如下：

def northwest(n=1)

draw(n, -1, -1, 0)

end

当然，支持`n`代表`north`，`nw`代表`northwest`，`u`代表`up`等等也是不错的选择。你可以逐个添加这些定义，但这会导致重复，并且随着添加更多方法而变得令人沮丧。幸运的是，Ruby 允许你向上移动一层抽象层次（超越某些其他语言的能力），并编写方法来生成其他方法。

## 元编程

为了追求 DRY（不要重复自己），你将编写一个类方法来帮助你定义每个方向方法。理想情况下，完成时你将能够编写类似如下的代码。

class GridDrawer

def_draw :north, :n, :y => -1

def_draw :south, :s, :y => +1

def_draw :west, :w, :x => -1




```ruby
def_draw :east, :e, :x => +1
def_draw :down, :d, :z => -1
def_draw :up, :u, :z => +1
def_draw :northwest, :nw, :y => -1, :x => -1
def_draw :northeast, :ne, :y => -1, :x => +1
def_draw :southwest, :sw, :y => +1, :x => -1
def_draw :southeast, :se, :y => +1, :x => +1
end
```

不过首先，你需要在 `GridDrawer` 上定义 `def_draw` 类方法。这个方法需要出现在源代码中比它被调用的位置更靠前的地方。因为它是一个类方法，我们不妨直接将其放在类定义的顶部。

```ruby
class GridDrawer
  protected

  def self.def_draw(*names)
    delta = {}
    delta = names.pop if names.last.kind_of?(Hash)
    delta.default = 0
    x, y, z = delta.values_at(:x, :y, :z)
    names.each do |name|
      self.class_eval("def #{name}(n=1); draw(n, #{x}, #{y}, #{z}); end")
    end
  end

  public
end
```

**72** 第 3 章 ■ 动画化 Ruby

这里发生了什么？首先，请注意 `def` 并非在定义实例方法。通过在方法名前面加上 `self`，你将这个方法变成了一个类方法。换句话说，该方法存在于类对象 `GridDrawer` 本身之上，而不是存在于通过调用 `GridDrawer.new` 创建的对象之上。如果你想在 `GridDrawer` 外部调用这个类方法，你需要编写以下代码：

`GridDrawer.def_draw(:north, :n, :y => -1)`

但由于此方法用于内部使用，并非导出 API 的真正组成部分，你将其设为 `protected` 方法，这样就不会有人在至少不理解你并未规划此类行为的情况下添加新的绘图方法。

`def_draw` 方法接受一个可变参数列表，这些参数被称为 `names`。但实际上，列表中的最后一个项可能不是一个名称。如果它是一个散列，那么你会假定它是一组用于定义各方向（`x`、`y` 和 `z`）移动增量的关键字参数。这是 Ruby 的一个特性。

Ruby 没有可变关键字参数，但 Matz 允许在用作参数列表的一部分时，使用未用花括号括起来的散列字面量来形成散列。这在参数列表之外是行不通的。

`:x => -1` ➤ `SyntaxError: compile error`

然而，它确实让你得以在方法调用中模拟可变关键字参数。通过以这种方式编写方法，你接受可变数量的名称，以及一组像关键字参数一样指定的、可选的且数量可变的坐标增量。如果没有指定增量，`delta` 变量将包含一个空散列。无论哪种情况，你都会指示该散列在找不到键时提供默认值 0，然后从散列表中解包这些增量以便后续使用。

但最终，类方法需要动态地将这些方法添加到它自身的类中。你可以使用 `define_method` 方法，但在这种情况下，通过 `eval` 一个包含方法定义的字符串可能更快。你可以在这里使用 `class_eval` 来确保你添加的定义被添加到类本身。生成的代码创建的方法，如果不用分号在一行内定义，看起来会像下面这样：

```ruby
def north(n=1)
  draw(n, 0, -1, 0)
end
```

通过创建一个生成这些其他方法的方法，你缩短了应用程序的整体长度，并使后续修改更加快捷（因为你不必更改每个方法）。现在你可以使用你的 DSL 编写代码了，但在它能工作之前，你还需要实现 `draw` 方法。

**73** 第 3 章 ■ 动画化 Ruby

## Draw 方法

你知道 `draw` 方法需要接受一个重复次数参数，以及移动笔尖所需的 `x`、`y` 和 `z` 增量。你需要移动当前坐标，并在每次重复时放置一个立方体。这些坐标需要存储在实例变量中，那么我们从为 `GridDrawer` 编写一个初始化器开始吧。

```ruby
class GridDrawer
  def initialize(object_class, container, x=0, y=0, z=0, &block)
    @object_class = object_class
    @container = container
    @pen = true
    @x = x
    @y = y
    @z = z
    @block = block
  end
end
```



```markdown
一个新的`GridDrawer`被初始化时，需要两个关键对象。第一个是你将用于绘制的对象类（这里即`Cube`类）。第二个是一个容器对象的实例，该容器将保存所有对象类的实例。你本可以将这些代码直接整合到`GridDrawer`中，但像这样分离可以保留一些灵活性。你还可以为“画笔”指定可选的起始坐标。最后一个参数是一个块，它最终会被调用来让你的 DSL 生效。这对启动绘制功能来说已经足够了，让我们来看看具体实现。

```
class GridDrawer

def draw(rep=1, xd=0, yd=0, zd=0)

rep.times do

@x += xd

@y += yd

@z += zd

@container.add(@object_class.new(@x, @y, @z)) if @pen

wait

end

end

end
```

通过为`draw`方法的参数设置默认值，使用者可以在不传参的情况下调用`draw`，从而在当前位置添加一个方块。

---

**注意** 我编写代码时，让每个方块在光标移动后才被放置。我也尝试过在光标移动前放置方块。两种方式最终都让我感到困惑，但先移动似乎更符合直觉。

## 延迟执行

为了实现动画绘制效果，每一帧都需要出现一个新的方块。如果没有某种延迟执行的方法，当你第一次从 DSL 运行代码时，整个动画中所有的方块就会一次性添加完毕，第一帧就会包含你将要添加的所有方块。幸运的是，延迟执行是可以实现的。注意到`draw`方法内部调用了未定义的`wait`方法了吗？

你将使用暂停的线程来中断执行，不过也可以使用续延（continuations，Ruby 提供的一个强大但有时令人困惑的语言特性）。

大多数程序员会觉得基于线程的方法更容易理解。让我们先实现一个类似于 Ruby`Generator`类的类。如果你没用过`Generator`类，这里有个例子：

```
require 'generator'

generator = Generator.new do |g|
  9.times{|n| g.yield(n) }
end

generator.next ➤ 0
generator.next ➤ 1
. . .
generator.next ➤ 8
generator.next ➤ EOFError: no more elements available
```

**注意** 不要将`g.yield`与 Ruby 关键字`yield`混淆。Ruby 的`yield`会调用方法中一个未命名的块参数。而生成器的`yield`则延迟其执行，并返回传递给它的任何参数。

`Generator`类是通过续延实现的，如果你有兴趣深入探究，其源码非常值得一读。延迟执行的例子看起来会有些相似，只不过在执行暂停时，你不会费心去返回值。你还会使用`instance_eval`来执行初始化代码块，这样方法调用就会在对象本身上被调用。以下是使用示例：

```
sleeper = Sleeper.new do
  puts 1
  sleep
  puts 2
  sleep
  puts 3
end

sleeper.next ➤ 1
sleeper.next ➤ 2
sleeper.next ➤ 3
sleeper.next ➤ nil
sleeper.next ➤ nil
```

看到`sleep`方法是如何引用`sleeper`对象的吗？你将如何实现这一点？

其实很简单。首先，你的初始化方法需要接收一个块参数，并将其保存在实例变量中，如下所示：

```
class Sleeper
  def initialize(&block)
    @block = block
  end
end
```

现在，为了暂停执行，你将在一个新线程中运行这个块。默认情况下，`sleeper`对象开始时处于休眠状态，所以直到第一次调用`next`时才会唤醒它。如果是后续调用，且线程尚未执行完所有工作，你可以重新唤醒该线程。对于线程工作已完成后的调用，则不执行任何操作。

在这里抛出异常也是合理的做法，但在你的动画中，将使用此代码的一个变体，其中正确的响应是保持静默。

```
class Sleeper
  def next
    if ! @thread
      @thread = Thread.new { self.instance_eval(&@block) }
    end
  end
end
```



Thread.pass until @thread.stop?

911Xch03.qxd 10/22/07 12:21 PM 第 76 页

**76**

# 第 3 章 ■ 动画化 Ruby

elsif @thread.alive?

@thread.run

Thread.pass until @thread.stop?

end

`return nil`

end

end

创建了一个新线程，并在该线程中对代码块执行了 `instance_eval`。然后 `next` 方法进入自旋循环，直到该线程停止执行。它通过反复调用 `Thread.pass` 进行自旋。`Thread.pass` 是一个类方法，它告诉当前执行线程暂时让其他线程运行。这种循环确保只要子线程仍有工作要做，你就不会浪费时间运行。

连续调用之间的区别仅在于线程已经存在，因此只需验证它是否尚未结束。只要它仍然活跃，就可以直接运行它，然后等待它停止。这引出了最后一段代码，即 `sleep` 方法：

```
class Sleeper
  def sleep
    Thread.stop
    return nil
  end
end
```

`Thread.stop` 会挂起当前线程，这将导致 `next` 方法中自旋循环的下一个周期发现子线程已停止。通过使用 `instance_eval`，你可以从代码块内部调用 `sleep` 方法，而无需将 sleeper 对象本身传入闭包。当然，这会改变代码块内所有方法调用的作用域，因此了解这一变化非常重要。

另一个值得注意的特性是 `next` 和 `sleep` 方法末尾的 `return` 语句。这些语句确保方法的最后一次求值不会作为方法的结果返回，并且返回值保持为 `nil`。

## 为 `GridDrawer` 添加延迟执行功能

让我们将 `Sleeper` 类的功能添加到 `GridDrawer` 类中。你将把执行休眠的方法命名为 `wait`，把恢复执行的方法命名为 `step`，除此之外，代码应该基本相同。

911Xch03.qxd 10/22/07 12:21 PM 第 77 页

**77**

```
class GridDrawer
  def step
    if ! @thread
      @thread = Thread.new { self.instance_eval(&@block) }
      Thread.pass until @thread.stop?
    elsif @thread.alive?
      @thread.run
      Thread.pass until @thread.stop?
    end
    return nil
  end

  def wait
    Thread.stop
    return nil
  end
end
```

这不仅提供了缺失的 `wait` 方法，还使用 `instance_eval` 来求值代码块，以便代码块可以调用诸如 `north`、`draw` 和 `wait` 之类的方法，而无需显式引用对象实例。

## 更多辅助方法

在完成 `GridDrawer` 之前，让我们再添加几个方法。特别是，能够在不留下轨迹的情况下移动绘图光标会非常方便。根据具体情况，这里提供了一些不同的辅助方法：

```
class GridDrawer
  def pendown
    @pen = true
  end

  def penup
    @pen = false
  end

  def j(x, y, z); jump(x, y, z); end
  def jump(x, y, z)
    @x, @y, @z = x, y, z
  end
```

911Xch03.qxd 10/22/07 12:21 PM 第 78 页

**78**

```
  def m(xd, yd, zd); move(xd, yd, zd); end
  def move(xd, yd, zd)
    @x += xd
    @y += yd
    @z += zd
  end
end
```

你还为 `jump` 和 `move` 提供了单字母的简写形式。本可以使用 Ruby 强大的 `alias` 关键字（实际上是克隆方法！）来做到这一点，但通过方法调用驱动的同义词意味着如果有人想使用子类或开放类来重新定义主要定义，这些同义词也会自动更改。

## 你的第一个动画

让我们对 `GridDrawer` 进行一次测试驱动，并编写一条非常特殊的 Ruby 消息。以下是你的代码框架：

```
anim = Animation.new(800, 800)
bg = Rect.new(0, 0, "100%", "100%", :fill => "#CCCCCC")
anim.add(bg)
cubes = SortedSVG.new
anim.add(cubes)
griddrawer = GridDrawer.new(cubes, Cube) do
```



# 在这里做些事情！

`anim.step{ griddrawer.step }`

`anim.step{ puts anim.frame }`

`anim.last("animation", 20)`

你创建了一个 800×800 的动画，使用矩形类为其添加了中性灰色背景，并创建了一个新的 `SortedSVG` 容器，用它来保持立方体的有序排列，使得靠“前”的立方体不会被绘制到更靠后的立方体后面（不这样做可能会导致形状看起来非常奇怪）。

`SortedSVG` 对象是一个简单的 SVG `<g>` 容器，它继承自 `SVGObject`，并重写了其 `add` 方法，以保持内容在三维空间中的有序排列。

```
class SortedSVG < SVGObject
  def initialize
    super(:g)
  end

  def add(obj)
    @contents.push(obj)
    @contents.sort!
    return self
  end
end
```

由于 `SortedSVG` 继承自 `SVGObject`，它的 `render` 方法会正确输出 `@contents`。你还需要确保立方体对象有一个比较方法（有时戏称为“宇宙飞船运算符”），以便按三维顺序对它们进行排序。这可以确保位于其他立方体“后面”的立方体不会被意外地绘制在前面。

```
class Cube
  attr_reader :x, :y, :z

  def <=>(other)
    return (x + y + z) <=> (other.x + other.y + other.z)
  end
end
```

现在，对于每一帧，让 `GridDrawer` 前进一步，并渲染当前帧。动画长度为 20 帧，但为了节省时间，请使用特殊的 `last` 便捷方法。`last` 方法会像 `run` 一样执行所有动画步骤，但不会渲染每一帧，而是只渲染最后一帧。对于像这样的累积性动画来说，这是一个很好的工具，可以节省大量渲染时间。

```
class Animation
  def last(dir, frames)
    Dir.mkdir(dir) rescue nil
    frames.times do |n|
      @frame = n
      run_callbacks
    end
    render("#{dir}/last")
  end
end
```

但是动画应该是什么呢？我们来写一条简短的信息。

```
griddrawer = GridDrawer.new(cubes, Cube) do
  move(5, 4, 0)
  draw
  north(6)
  east(2)
  se
  south(2)
  west(2)
  south
  se(2)
end

anim.step{ griddrawer.step }
anim.last("animation", 20)
```

太棒了！它就像 Etch A Sketch 一样。每帧添加一个立方体，形成字母 R。但这个字母 R（如图 3-4 所示）似乎是非常适合进行抽象的候选对象。因此，我们将 `GridDrawer` 子类化为 `LetterDrawer`。这样，如果你以后想在其他项目中使用 `GridDrawer`，就不需要剥离绘制字母的代码了。

```
class LetterDrawer < GridDrawer
  def r
    move(0, 6, 0)
    draw
    north(6)
    east(2)
    se
    south(2)
    west(2)
    south
    se(2)
    move(3, -6, 0)
  end
```

这里要小心。你正在使用单字母方法名，而且其中一些（n, s, e, w）已经为方向导航定义了。幸运的是，同时还提供了完整单词的方法名，如 `north` 和 `south`，因此如果你覆盖了单字符版本，你仍然可以使用这些完整名称。只需确保如果你采用这种方法，你的任何代码都不依赖于用 `n` 表示向北移动。

**图 3-4.** *字母 R*

其余的字母并不是很有趣，但它们可以在完整的源代码中找到。让我们看看如何初始化 `LetterDrawer`。它将像 `GridDrawer` 一样接受一个代码块（因为它是一个子类）。

```
letterdrawer = LetterDrawer.new(Cube, cubes) do
  jump(5, -2, 0)
  r
  u
  b
  y
  jump(17, 8, 0)
  r
  u
  l
  e
  s
end
```

如果你加入运行此逻辑的代码，你就能看到你的图像了（如图 3-5 所示）。

```
anim.step{ letterdrawer.step }
anim.step{ puts anim.frame }
anim.last("animation", 132)
```

**图 3-5.** *最后一帧明显是亲 Ruby 的。*

非常棒。好了，让我们制作一个影片，然后你将看到如何让事情变得更有趣。

## 组合动画

你的操作系统将决定如何将图像拼接成影片。有多种工具可以完成这项工作，但有些工具比其他工具更好。

### ImageMagick

你将使用的大部分工具只支持 JPG 输入。然而，你已经用来将 SVG 转换为 JPG 的 ImageMagick 显然可以完美地理解 SVG。以下示例展示了如何直接从 SVG 生成 MPEG1、MPEG2 和 AVI 视频文件。

```
convert –delay 25 *.svg ruby.mpg
convert –delay 25 *.svg ruby.m2v
convert –delay 25 *.svg ruby.avi
```

`–delay` 选项告诉 ImageMagick 每帧显示多长时间。通过每幅图像显示 25 毫秒（百分之一秒），你可以获得每秒四帧的帧率。在使用这些视频格式时，ImageMagick 会使用填充帧来达到适当的帧率。使用更面向动画的格式，如多图像网络图形 (MNG)，ImageMagick 可以创建更小的输出文件，因为每帧只被表示一次。当然，网络浏览器对 MNG 的支持并不好。但动画 GIF 可以！

```
convert –delay 25 *.svg ruby.mng
convert –delay 25 *.svg ruby.gif
```

只要确保始终使用最新版本的 ImageMagick 即可。ImageMagick 对 SVG 的支持并不完整，bug 有时会导致令人惊讶的视觉效果。

但最后要提醒一点：使用 ImageMagick 组合视频非常慢。如果以下某种技巧适合你，你可能应该选择那种。

### iMovie

Mac 用户有一个很好的组合视频的选项。取消脚本中删除中间 SVG 文件的那行代码的注释。这将使你能够轻松地只选择 JPG 文件。

```
File.unlink("#{filename}.svg")
```

运行你的程序，然后将 Finder 中的 JPG 文件拖入 iPhoto 的源列表，并为它们创建一个命名的相册，如图 3-6 所示。导入完成后，将相册重新命名为 **Ruby Animation**。

**图 3-6.** *iPhoto 中的 Ruby Animation 相册*

在 iMovie 中，选择“媒体”标签页和“照片”选项。然后从下拉框中选择你刚刚创建的相册。接下来，高亮显示所有图像。显示照片设置，并关闭 Ken Burns 效果。不要忘记将速度滑块（带有兔子和乌龟图标）设置为你想要的帧长度（将其设置为 0:15 表示半秒），如图 3-7 所示。最后，点击“应用”并等待视频渲染完成。

现在，如果你愿意，可以通过选择“音频”然后将歌曲拖放到某个未使用的音轨中来添加音轨。

**图 3-7.** *在 iMovie 中组合帧*

### JPGVideo

在 Windows 上，我发现了一个名为 JPGVideo 的工具可以完成这项工作。不幸的是，它对输入图像格式很挑剔。它要求 32 位颜色深度和非索引色彩空间模式。你可以从以下网站下载 JPGVideo：[www.ndrw.co.uk/free/jpgvideo/](http://www.ndrw.co.uk/free/jpgvideo/)

我发现，在 `render` 方法中使用以下 ImageMagick `convert` 命令就足以让 JPGVideo 正常工作。

```
system("convert #{filename}.svg -colorspace HSL #{filename}.jpg")
```

确保删除中间的 SVG 文件。

```
File.unlink("#{filename}.svg")
```

点击“配置”选择你的动画输出目录，然后命名你的视频。点击“确定”进行最终渲染。图 3-8 显示了一个示例配置。

**图 3-8.** *JPGVideo 配置*

### 不要放弃

如果这些选项都不适合你，请不要放弃。还有很多其他软件程序可以组合这类动画。你几乎肯定能够找到一个适合你的。

## 增添趣味

从现在开始，一切皆有可能。这取决于你的创意。例如，如果你想让你的立方体书写具有深度，只需进行以下更改即可（如图 3-9 所示）：

```
letterdrawer = LetterDrawer.new(cubes) do
  3.times do |z|
    jump(5, -2, z)
    r
    u
    b
    y
    jump(17, 8, z)
    r
    u
    l
    e
    s
  end
end
```

**图 3-9.** *三倍高度的字母*

或者，如果你想让绘制机制与游戏《蜈蚣》一样，在动画过程中，任何给定时间只绘制一定数量的立方体，那该怎么办？`SortedSVG` 结构似乎是一个很好的起点。让我们创建一个新的 `FixedSizeSortedSVG` 子类。你仍然需要确保以正确的三维顺序打印立方体，但你还需要保留它们被添加到结构中的顺序，以便在正确的时间移除对象。代码如下：

```
class FixedSizeSortedSVG < SVGObject
  def initialize(size)
    super(:g)
    @size = size
    @fifo = []
  end

  def add(obj)
    @fifo.push(obj)
    @fifo.shift while @fifo.size > @size
    @contents = @fifo.sort
  end
end
```

用大小初始化 `FixedSizeSortedSVG` 对象，并保留一个 FIFO（先进先出）队列。每次添加一个会导致超出大小的对象时，你都会从列表中移除最旧的对象。但是，当然，如果你想让 `@contents` 渲染正常工作，你需要确保 `@contents` 始终按三维顺序存储；因此，使用 `sort` 方法，它对 FIFO 中的对象进行排序，并生成一个你将存储在 `@contents` 中的新列表副本。

```
cubes = FixedSizeSortedSVG.new(20)
```

结果快照如图 3-10 至图 3-12 所示。

**图 3-10.** *动画开始附近*

**图 3-11.** *稍后*

**图 3-12.** *再稍后*

好了，非常酷，但让我们把它与第 1 章的音乐同步起来。我喜欢这个《蜈蚣》版本，但由于这里需要与节拍匹配，让我们也每四拍使所有立方体可见。再一次，只需要对立方体存储类进行微调。

```
class BeatSortedSVG < SVGObject
  def initialize(beats, size)
    super(:g)
    @size = size
    @beats = beats
    @count = 0
    @all = []
  end

  def add(obj)
    @all.push(obj)
    setup_contents
  end

  def step
    @count = (@count + 1) % @beats
    setup_contents
  end

  private

  def setup_contents
    if @count == 0 || @all.size < @size
      @contents = @all.sort
    else
      @contents = @all[-@size..-1].sort
    end
  end
end
```

果然，现在你所绘制的一切在脉冲节拍上都是可见的，但其余时间看起来就像《蜈蚣》版本。

```
cubes = BeatSortedSVG.new(4, 20)
anim.step{ cubes.step }
```

### 总结

SVG 图像确实非常强大。仅仅通过简单的字符串操作，你就构建了一个 Ruby 动画框架。借助领域特定语言和延迟执行等技巧，你创造了一些非常易于使用和编写脚本的东西。

当然，这个项目总有更多的改进空间。一旦你为动画配上了音乐，你可能想尝试一下颜色！记住，如果方法得当，你可以随时间改变颜色。例如，尝试让《蜈蚣》风格立方体链条末端的立方体逐渐淡出，而不是突然消失。

在运动方面也有很多可以探索的。如果文字在弱拍上脉动并跳入空中会怎样？或者文字在最后爆炸开来？

当然，如果你觉得这类事情很有趣，下一步显然是尝试动画角色。使用 SVG `<image>` 标签是添加移动精灵和丰富背景的好方法。或者你可以想象编写一个 Ruby 对象，它使用 ERB 模板让你控制 SVG 绘制角色嘴巴的宽度。

从专业数据可视化到 Why The Lucky Stiff 的《最不惊讶》风格的卡通，可能性真的是无限的。

---

# Pocket Change: Simulating Coin Systems with Ruby

如今，很多软件是为了帮助我们*执行*任务而编写的。但存在一个通常不为人知的分支，专门致力于更好地*理解*我们所生活的世界这一简单任务。

计算机模拟是构建现实过程软件模型以了解更多相关知识的一门艺术。它是提出和回答问题的一个强大工具，被全球的科学家和工程师使用。

科学计算模拟通常用 C 或 Fortran 等快速执行语言编写。模拟粒子的物理学家可能需要榨干机器的每一分计算能力。但并非所有问题都需要这种性能水平。在许多情况下，较慢的执行性能与更快的开发速度之间的权衡，可以使 Ruby 等高级语言成为非常有吸引力的模拟工具。

事实上，面向对象编程语言（如 Ruby）与模拟有着悠久的历史。Simula-67，一种专门为模拟设计的语言，是第一个将对象概念引入计算机编程的语言。因此，在本章中，我将提出一个特定问题，并尝试用 Ruby 编写的模拟来回答它。

问题是：鉴于美国的物价，我们目前的硬币面额设置是否最大程度地减少了普通人口袋里携带的零钱数量？如果不是，我们可以使用哪些更好的硬币面额？

在这个过程中，你将学习到模拟，但我也会涉及到找零算法、如何使用动态规划加速计算、哈希表的陷阱、最优硬币配置、使用搜索探索解空间、一篇虚构小说以及硬币替换共识。

## 去购物

为了运行找零模拟，你需要模拟大量的购买行为。在每次购买中，一个模拟的消费者将使用他携带的零钱（外加无限量的美元纸币）支付给收银员。然后收银员使用最少数量的硬币来制作找零。我们将追踪顾客口袋里硬币数量的平均值随时间的变化，以评估各种硬币系统的优劣。

如果你想要好的结果，你需要实际购买的价格。幸运的是，我保存了过去一年左右的所有收据。我煞费苦心地将其中 253 笔购买输入到了电脑中。

你可以在 `prices.txt` 中找到完整列表。我只包含了每个价格中低于一美元的部分。我完全不会考虑美元纸币，因为我假设自动取款机可以无限量供应。

我还省略了整美元（没有美分）的购买，因为它们不会影响我们的找零操作。最后，我从列表中省略了购买百吉饼的记录。每天早上花 1.35 美元买一个百吉饼和奶油奶酪，极有可能使你的结果产生偏差。当然，如果这是一个真正的科学实验，你会希望保留百吉饼并增加抽样消费者的数量。但这个价格列表对于本次调查来说应该足够了。

随机化购买数据有助于避免解决方案过于贴合收据输入的特定顺序。（然而，这也意味着我们必须模拟更多的购买才能找到稳定的解决方案。）让我们开始构建模拟，首先构造一个允许我们从列表中随机选择价格的对象。本章中的所有代码都将位于一个文件中。将其命名为 `change.rb`。

```
class Prices
  def initialize(*data)
    @data = data
  end

  def get
    @data[rand(@data.size)]
  end
end
```

这个紧凑的数据结构在创建时接收一个价格列表，并允许你随机请求其中一个。以下是一个使用示例：

```
prices = Prices.new(1, 2, 3)
prices.get ➤ 2
prices.get ➤ 1
prices.get ➤ 2
```

让 `Prices` 能够将多个随机价格送入一个代码块也会很有用。

```
class Prices
  def each(count)
    count.times{ yield get }
  end
end
```

`each` 方法可以这样使用：

```
price_list = []
prices.each(4) {|price| price_list.push price }
price_list ➤ [1, 1, 3, 2]
```

现在让我们读取价格文件并将价格放入随机价格对象中。

```
price_list = IO.readlines("prices.txt").map{|price| price.to_i }
prices = Prices.new(*price_list)
```

这个价格生成器（当然基于真实金额）提供了模拟购买所需的第一部分。你还需要模拟为所有这些购买付款的顾客，以及当顾客无法精确支付时能够制作找零的人。

## 如何制作找零

制作找零乍看起来似乎是一个简单的问题。在美国，我们流通中有四种常见硬币：1 美分硬币（称为 *penny*）、5 美分硬币（称为 *nickel*）、10 美分硬币（称为 *dime*）和 25 美分硬币（称为 *quarter*）。对于国际读者，值得注意的是 1 美元（美国的基本货币单位）等于 100 美分，并且我们本章中将使用的代码假设一个基于百分之一美元单位的硬币系统。

### 贪心算法

为了在美国（以及很多其他国家）制作找零，你需要做的就是先从最大面额的硬币开始，在不超出你需要制作的找零金额的情况下尽可能多地取用，然后转到下一个最小的硬币并重复。因为我们有 1 美分硬币（也是美国价格中使用的最小单位），我们总能制作出正确的找零。我们所有的模拟都将共享这一约束，即硬币系统必须包含 1 美分硬币。

以下是一个示例。如果价格是 61 美分，顾客支付 1 美元（等于 100 美分），店员需要给顾客 39 美分找零。店员从 25 美分硬币开始。他取一枚，得到所需的 39 美分中的 25 美分，但不能再取另一枚 25 美分，否则会超过 39 美分。所以他拿着这枚 25 美分硬币，接着处理 10 美分硬币。他可以加一枚 10 美分硬币，得到 35 美分，没有超过 39 美分，于是取走这唯一的 10 美分硬币，然后处理 5 美分硬币。他不能再取任何 5 美分硬币，否则会超出，所以最后他看 1 美分硬币。他需要取四枚才能凑齐正确的找零，于是他抓起这些硬币，将一把零钱递给顾客，里面包含一枚 25 美分硬币、一枚 10 美分硬币、没有 5 美分硬币和四枚 1 美分硬币。

计算机科学家称这个过程为*贪心算法*，但这并非因为它与金钱有关。事实上，这个算法对于解决各种问题都很有用。简单来说，该算法只是说：“对于每个决策，做出最接近你目标状态的选择。”通过始终选择在不超出的情况下可以取用的最大硬币，贪心算法让你能在美国制作出完美的找零。

### 贪心算法的问题

不幸的是，贪心算法并不是一个很好的通用解决方案。有一大类问题它无法解决，原因很简单，有时总是试图尽可能接近目标状态会适得其反，使你得到一个次优的最终状态。

让我用一个硬币的例子来说明。虽然贪心算法适用于美国硬币系统，但它通常不适用于一般的硬币系统。假设你需要在一个硬币面额为 1、7 和 10 美分的国家制作 14 美分的找零。贪心算法会让你先取一枚 10 美分硬币，然后忽略 7 美分硬币，因为取一枚会超出所需金额。最后，你会取四枚 1 美分硬币。这将总共得到五枚硬币的找零，而你本应给顾客两枚 7 美分硬币。

### 暴力破解

像美国这样的硬币系统的明显优势在于店员可以非常容易地制作找零。本章中探索的许多硬币系统不一定具有这种特性。幸运的是，你仍然可以通过遍历所有可能加起来等于正确金额的硬币集合，然后选择最好的那个，来始终找到最优找零。这通常被称为*暴力破解算法*。它不会很快，但总能完成任务。因此，虽然人类可能会觉得其中一些系统令人困惑，但模拟在制作完美找零方面永远不会有问题。

美国会为了理论上让人们携带更少的零钱，而改用一种让制作找零如此困难的系统吗？绝对不会。但实际上，这并不像听起来那么疯狂。毕竟，现在大多数找零都是使用计算机化的收银机完成的。让收银机指示店员找给顾客哪些硬币并不困难。事实上，许多商店现在使用自动找零机，完全将收银员排除在过程之外。

尽管如此，这永远不会发生。

但让我们暂时忽略这一点。由于你不能依赖贪心算法，你将实现一个依赖于计算暴力破解的解决方案。

### 添加 `min_by` 方法

你想找到使用硬币数量最少的解决方案，所以首先在 `Enumerable` 模块中添加一个名为 `min_by` 的方法。

`Enumerable` 模块是一个特殊的模块，它被混入（这意味着“将其方法添加到”）大多数常见的集合类中。这使得它们可以共享通用代码，并为你提供了一个方便的位置来添加你希望所有 Ruby 集合都支持的代码！尽管你可能只会在数组上调用 `min_by`，但通过将其添加到 `Enumerable`，它可以在你需要的任何地方使用。

`Enumerable` 已经提供了一个 `min` 方法。`min` 方法找到可枚举实例中的最小元素。`min_by` 是一个相关但不同的操作。你想要找到在对其应用代码块后结果最小的元素，而不仅仅是数值最小的元素。这是 Ruby 中的一个常见模式。以 `sort` 和 `sort_by` 为例：

```
[5, -8, 3, 9].sort ➤ [-8, 3, 5, 9]
[5, -8, 3, 9].sort_by{|num| num.abs } ➤ [3, 5, -8, 9]
```

`min` 和 `min_by` 之间的关系类似：

```
[5, -8, 3, 9].min ➤ -8
[5, -8, 3, 9].min_by{|num| num.abs } ➤ 3
```

以下是实现此方法的一种方式：

```
module Enumerable
  def min_by
    pairs = map{|x| [yield(x), x] }
    min_pair = pairs.min{|a, b| a.first <=> b.first }
    return min_pair.last
  end
end
```

用户必须提供一个代码块，用于根据对对象调用代码块的结果对对象进行排序。在这个实现中，你构建了一个包含原始值和调用代码块结果的列表。然后找到具有最小结果值的元素对，并返回其原始值。

这是*装饰-排序-去装饰*模式的一个变体，与 Perl 中著名的 Schwartzian 变换（它执行排序而不是最小化）密切相关。

但更重要的是，它将帮助你制作出最优找零。

## 整合所有内容

`ChangeMaker` 类需要传入一个在制作找零时要使用的面额列表。你假设它每种硬币都有无限供应。虽然现实世界中收银员偶尔会用完某些硬币，但这些虚拟商店将确保它们手头总是有足够的硬币。

```
class ChangeMaker
  def initialize(*coins)
    raise "ChangeMaker must have a coin of denomination 1" unless coins.include?(1)
    @coins = coins.sort
  end
end
```

`ChangeMaker` 构造函数接收一个硬币列表，并将它们（排序后）存储在一个实例变量中。你应该在这里强制执行所有硬币系统必须包含 1 美分硬币的规则。实际的找零制作操作将由递归方法 `change` 执行。

```
class ChangeMaker
  def change(amount)
    return [] if amount == 0
    possible = @coins.find_all{|coin| coin <= amount }
    best = possible.min_by{|coin| change(amount - coin).size }
    return [best, *change(amount - best)].sort
  end
end
```

方法 `change` 被调用时，传入收银员需要找给顾客的金额。由于你正在使用递归（此方法会调用自身），你有两种情况。

在所谓的“基本情况”中，你需要找零的金额等于 0。当这种情况发生时，你将返回一个空列表，表示没有硬币。另一方面，大多数时候你实际上需要制作找零。这就是“递归情况”。

首先，你排除任何大于所需金额的硬币。尝试使用它们会导致你找回太多的钱。然后，在你可以使用的候选硬币中，你找出哪一个需要最少数量的硬币来完成剩余任务（返回所需找零金额减去我们可能选择的硬币面值）。

整个过程一遍又一遍地重复，每次都用逐渐减小的金额调用 `change`，直到你达到需要找零 0 美分的情况，此时达到基本情况，你不再返回硬币。最佳支付硬币的集合从每次连续的调用中构建起来，直到最初的调用返回可能的最佳找零。以下是一个示例：

```
cm = ChangeMaker.new(1, 5, 10, 25)
cm.change(17) ➤ [1, 1, 5, 10]

cm2 = ChangeMaker.new(1, 7, 10)
cm2.change(14) ➤ [7, 7]
```

太棒了！它甚至能处理贪心算法失效的硬币系统。

那么问题出在哪里呢？好吧，在我的机器上，尝试为 25 美分制作找零花费了超过一分钟。随着金额稍微增加一点，时间会变得更糟。这是怎么回事呢？

按照这种编写方式，你可能需要一遍又一遍地计算任何给定金额的最佳找零方式。当找零 25 美分时，有很多种方式支付 15 美分，在比较它们时，每一种都需要找出最佳方式来为剩下的 10 美分制作找零。这些值在递归调用树中被反复重新计算。幸运的是，对于这类问题，有一种简单的解决方案，称为动态规划。

### 动态规划

*动态规划*是一种用于提高重复解决相同子问题的算法性能的技术。答案在首次计算时被保存起来，后续调用立即返回结果，从而避免昂贵的重新计算。这个过程称为*记忆化*。

你将使用自顶向下的动态规划，其中子问题在需要解决原始问题时才被解决，而不是提前解决。为此，你需要在你的 `change` 方法中使用记忆化。

> **提示：** 记忆化是那些你可能只听到程序员使用的词语之一。它是根据产生结果的参数缓存函数结果的合适名称。

```
class ChangeMaker
  def initialize(*coins)
    raise "ChangeMaker must have a coin of denomination 1" unless coins.include?(1)
    @coins = coins.sort
    @cache = {}
  end

  def change(amount)
    return @cache[amount] if @cache[amount]
    return [] if amount == 0
    possible = @coins.find_all{|coin| coin <= amount }
    best = possible.min_by{|coin| change(amount - coin).size }
    return @cache[amount] = [best, *change(amount - best)].sort
  end
end
```

我添加了两行代码并修改了一行。存储在实例变量 `@cache` 中的哈希表将存储之前所有已找零金额的最佳找零方式。在你的 `change` 方法开始时，添加一个短路返回，如果缓存中存在答案则直接检索。在方法结束时，在返回任何解决方案之前，确保将其保存在缓存中。通过这种修改，你的方法几乎可以立即制作找零。

```
cm = ChangeMaker.new(1, 5, 10, 25)
cm.change(99) ➤ [1, 1, 1, 1, 10, 10, 25, 25, 25]
```

> **警告：** 在对于给定金额存在多个最优硬币集的硬币系统中，`ChangeMaker` 每次都会返回一个特定的集合。这意味着你不能仅仅通过将给定的硬币集与返回的解决方案进行比较，来使用 `ChangeMaker` 检查该硬币集是否最优；相反，你必须将返回的解决方案的大小与你拥有的集合的大小进行比较。

## 顾客

现在你有了随机选择的购买价格，以及一个总是能做出最优找零、充当收银员的对象。但你仍然需要编写一个顾客，他能够根据自己口袋里的零钱向收银员支付最优的款项。

如果目标是尽量减少顾客携带的零钱数量，那么顾客应该始终按照以下方式支付：付给收银员的硬币组合，能使交易结束后他口袋里剩余的硬币数量尽可能少（包括他收到的任何找零）。

在现实生活中，人们并不总是这样做。有时我们太匆忙，有时我们不够聪明，无法准确计算出应该付给收银员什么。幸运的是，你的模拟顾客从未有过这些问题。以下是 `Customer` 类的开始部分：

```
class Customer
  attr_reader :denoms, :coins

  def initialize(denoms, *coins)
    @coins = coins.sort
    @denoms = denoms.sort
    @cm = ChangeMaker.new(*@denoms)
  end
end
```

顾客接收一个硬币面额列表，以及一个起始硬币集（放在可变参数位置上）。从现在开始，你将像这样创建一个新顾客：

```
customer = Customer.new([1, 5, 10, 25], 1, 1, 1, 5, 25)
```

这位顾客使用美国硬币系统，开始时有三枚 1 美分硬币、一枚 5 美分硬币和一枚 25 美分硬币。

顾客有三个实例变量。前两个保存传递给构造函数的硬币面额和硬币。你在存储它们之前对它们进行排序，以便更美观地打印。你还为这些变量提供了访问器。在最后一个实例变量中，Customer 保存了一个使用适当面额初始化的 `ChangeMaker` 对象。

不幸的是，前面代码中的构造函数在错误检查方面做得不多。一个稍微更可靠的版本如下所示：

```
class Customer
  def initialize(denoms, *coins)
    @coins = coins.sort
    @denoms = denoms.sort
    coins.each{|denom| check_denom(denom) }
    @cm = ChangeMaker.new(*@denoms)
    check_optimal_start
  end
end
```

为什么这很重要？嗯，显然第一个检查很重要，因为它可以防止你意外地在错误状态下启动。不过，更有趣的是第二个检查。没有这段代码，就有可能以非最优配置初始化你的顾客——例如，用五枚 1 美分硬币，而不是一枚 5 美分硬币（鉴于顾客支付能力很强，这种情况本不应该发生）。

以下代码实现了这两个检查：

```
class Customer
  def check_denom(denom)
    raise "Bad denomination #{denom}" unless denoms.include?(denom)
  end

  def check_optimal_start
    optimal = @cm.change(amount)
    if coins.size != optimal.size
      raise "Bad starting state #{coins.inspect} should be #{optimal.inspect}"
    end
  end
end
```

为了使上述代码工作，你需要 `amount` 辅助方法。以下是它的实现，以及 `number` 方法。前者计算硬币总额，后者计算硬币数量。

```
class Customer
  def amount
    coins.sum
  end

  def number
    coins.size
  end
end
```

当然，`amount` 又需要在 `Enumerable` 上定义 `sum` 方法。

```
module Enumerable
  def sum
    inject(0) {|a, b| a + b } rescue nil
  end
end
```

`sum` 假设 `Enumerable` 包含数字并将它们相加。如果出现任何问题，它使用 `rescue` 修饰符返回 `nil`。

为了方便起见，我还将在 `Customer` 上提供一个类方法，用于创建一个使用美国硬币面额的顾客。

```
class Customer
  def self.us(*coins)
    self.new([1, 5, 10, 25], *coins)
  end
end
```

这个方法并非用于实际模拟，但对于测试你的工作很有用。

虽然本章我没有讨论测试或编写测试，但所有这些代码都经过了单元测试。边写代码边写测试总是一个好主意。否则你如何知道你写得是否正确呢？

使用前面的类方法，你现在可以像这样创建一个新的美国顾客：

```
customer = Customer.us(1, 1, 1, 5, 25)
```

为了进行适当的测试，你还需要为你的顾客对象提供一些基本的 Ruby 方法。你至少需要一个 `==` 方法和一个 `to_s` 方法。如果没有比较对象或打印它们的能力，测试和调试可能会很困难。以下两个小方法将使生活更轻松：

```
class Customer
  def ==(other)
    return false unless other.kind_of?(Customer)
    return false unless coins == other.coins
    return false unless denoms == other.denoms
    return true
  end

  def to_s
    dollars = sprintf("$%.2f", amount.to_f/100)
    return "#{dollars} (#{coins.join(', ')})"
  end
end
```

`==` 方法仅当另一个对象也是 `Customer` 并且具有相同的硬币列表和面额列表时，才认为该顾客与该对象相等。因此，你需要始终保持硬币和面额列表的有序性。以下是两种方法的使用示例：

```
customer1 = Customer.us(1, 5)
customer2 = Customer.us(1, 10)
customer3 = Customer.new([1, 5, 10, 25], 1, 5)
customer4 = Customer.new([1, 3, 5, 7], 1, 5)

customer1 == customer1 ➤ true
customer1 == customer2 ➤ false
customer1 == customer3 ➤ true
customer1 == customer4 ➤ false

customer1.to_s ➤ "$0.06 (1, 5)"
customer2.to_s ➤ "$0.11 (1, 10)"
```

这把我们带到了最后一个也是最重要的方法。`pay!` 方法负责让顾客支付一定金额给店员。超智能的顾客总是会支付给店员这样一个金额，使得交易完成后他口袋里留下的硬币尽可能少。这个方法结合了



# 注意不要调用 `delete()`，因为它会删除一个对象的所有实例，而我们支持每种硬币有多个。请使用 `delete_at`



# 取而代之。

`raise "Don't have #{coin} coin to give" unless coins.include?(coin)`  
`coins.delete_at(coins.index(coin))`  
`return self`  

```ruby
end

end
```

这些方法相当直接（不过请注意，硬币是按顺序保存的）。现在让我们最终回到 `pay!` 方法。它使用 `permutations` 方法遍历顾客可以给收银员的所有硬币组合，并通过 `min_by` 方法选出最佳组合。这样顾客就知道哪些硬币最适合给收银员了。它会尝试所有可能性！

```ruby
class Customer

  def pay!(bill)
    give = coins.permutations.min_by do |perm|
      amount = (perm.sum - bill) % 100
      change = @cm.change(amount)
      number - perm.size + change.size
    end

    amount = (give.sum - bill) % 100
    get = @cm.change(amount)
    give.each {|d| give!(d) }
    get.each {|d| take!(d) }
    return self
  end

end
```

使用 `rest` 和 `permutations` 方法会递归计算去除第一个元素后的排列。但显然，你实际上也需要第一个元素。幸运的是，如果你有一组配置，要找出添加一枚新硬币后的新配置也很直接：答案就是所有旧组合，加上每个旧组合添加新硬币后的新组合。因此完成后排列总数会翻倍。所以你将它们连接起来，最后调用 `uniq` 来避免因集合包含重复项而产生的重复排列。不幸的是，这段代码非常慢。

## 记忆化

使用这个实现，求解两枚硬币（其中一枚必须是 1 分硬币！）的最优组合花了我 52 秒。但复用旧的记忆化技巧将时间缩短到了 15 秒。当你将硬币数量增加到三枚（仍然需要一枚 1 分硬币）时，非记忆化版本需要 18 分钟，而在我这台特定机器上记忆化版本大约在 8 分钟内完成。你可以像这样对代码进行记忆化。

```ruby
module Enumerable
  @@permutations_cache = {}

  def permutations
    return @@permutations_cache[self].dup if @@permutations_cache[self]
    return [[]] if empty?
    others = rest.permutations
    return (@@permutations_cache[self] = ➥
           (others.map{|o| [first] + o} + others).uniq).dup
  end
end
```

你使用 `@@permutations_cache` 类变量（这里这个名称有些令人困惑，因为类变量被添加到了模块而非类中）来存储结果。这次你使用类变量而不是实例变量，因为方法的输入是 `Enumerable` 对象本身。类变量提供了一个不特定于任何实例的中央存储位置，用于存放所有预先计算好的答案。

现在代码会先检查缓存中是否有结果，如果有则立即返回。不过，实际上返回的是一个复制的副本。直接从缓存中返回值的风险在于，有人可能会修改它并破坏未来的结果。一个绕过这个问题的好方法是在缓存存储的值上调用 `freeze`。另一种方法是在缓存存储的值上调用 `dup` 来返回一个副本。这两种方式都能确保你的缓存答案保持有效。我进行的一些快速测试表明，使用 `dup` 的策略（出人意料地）更快，所以我采用了这种技术。不幸的是，这段代码中有一个 bug。猜猜看是什么？

## 哈希表问题

由于我急于提升性能，在加入记忆化的同时给代码引入了一个隐蔽的 bug。哈希表之所以极其快速，是因为它们会为每个键对象计算一个特殊的哈希索引，然后将这个索引作为封装引用存入内存表。在 Ruby 中，这些哈希码由一个名为 `hash` 的方法生成。所有对象都从 `Object` 类继承了一个简单的 `hash` 方法，而所有内置类都为其实例提供了特定于类的实现。因此，当需要将一个对象用作哈希键时，会计算该对象的哈希码，然后对哈希码取模，使其介于 0 到哈希表槽位数之间，最后将对象放入该槽位。

如果该槽位已经有其他东西了怎么办？解决方法有几种，但都涉及一个关于将对象放在何处的统一规则。有些实现可能会给哈希码加上一个常数，然后尝试那个新槽位。另一些实现则在表的每个槽位设置一个链表，用于挂载额外的对象。但多个对象拥有相同哈希码的事实会导致查找时出现问题。仅凭键的哈希码进行存储或查找已经不够了。相反，你还必须将查找键与你存储值时使用的键进行相等性检查。这意味着你需要在哈希表中的某处保留那个键对象。

但这只是背景知识。下面是两个哈希值相同的数组示例（值为 111）：

```ruby
[8, 8, 8].hash ➤ 111
[1, 8, 8, 8, 8].hash ➤ 111
```

不过幸运的是，由于哈希查找时会进行相等性检查，这两个数组在用作键时不会相互干扰。

```ruby
h = {}
h[[8, 8, 8]] = 1
h[[8, 8, 8]] ➤ 1
h[[1, 8, 8, 8, 8]] ➤ nil
h[[1, 8, 8, 8, 8]] = 2
h[[1, 8, 8, 8, 8]] ➤ 2
h[[8, 8, 8]] ➤ 1
```

但为什么下面这种情况会发生呢？

```ruby
h = {}
a = [8, 8, 8]
h[a] = 1
a.push 8
a.unshift 1
a ➤ [1, 8, 8, 8]
h[a] ➤ 1
```

好吧，我犯了哈希表的一个基本错误：我用一个键存储了内容，然后又修改了这个键。根据哈希表实现的不同，这会产生各种有趣的效果。

以下是 Ruby 中发生的情况。当你将一个对象用作 Ruby 中的键时，原始键的引用会保留在哈希表中，用于消除表中的冲突。它既不会被克隆也不会被冻结。如果你不小心将键修改为另一种状态，使用与该修改后状态相等的键进行哈希查找时，会检索到最初存储的值，但前提是修改后的键的哈希码与其原始状态的哈希码相同。实际上，如果你深入 Ruby 的 C 代码内部，你会看到如果传递的是同一个对象的两个引用，Ruby 甚至不会费心去调用比较方法：

```c
#define EQUAL(table,x,y) ((x)==(y) || (*table->type->compare)((x),(y)) == 0)
```

这里得到的教训是：不要改变你在哈希表中用作存储值的键。不幸的是，如果你犯了这种错误，问题机制会导致症状时隐时现，难以调试。

那么前面记忆化代码中的 bug 在哪里呢？`permutations` 是在硬币列表上调用的，因此你将硬币列表用作记忆化哈希的键。不幸的是，硬币列表在执行过程中会发生变化，从而导致了前面讨论过的奇怪行为。你可以通过在将键用于在哈希中存储对象之前复制键来避免这个问题。这样你就不会意外地改变它们。以下是修正后的方案：

```ruby
class Enumerable
  def permutations
    return @@permutations_cache[self].dup if @@permutations_cache[self]
    return [[]] if empty?
    others = rest.permutations
    return (@@permutations_cache[self**.dup**] = ➥
           (others.map{|o| [first] + o} + others).uniq).dup
  end
end
```

> **注意** 我复制了用于在哈希中存储答案的键以及答案本身。前者是为了避免刚才讨论的键修改问题。后者是为了确保没有人意外地改变任何答案。问题相似，但又不完全相同。

## 支付

因此，当 `permutations` 方法运行良好、速度飞快且现在正确无误时，`pay!` 方法也应该可以工作了。让我们重新审视一下代码：

```ruby
class Customer
  def pay!(bill)
    give = coins.permutations.min_by do |perm|
      amount = (perm.sum - bill) % 100
      change = @cm.change(amount)
      number - perm.size + change.size
    end

    amount = (give.sum - bill) % 100
    get = @cm.change(amount)
    give.each {|d| give!(d) }
    get.each {|d| take!(d) }
    return self
  end
end
```

`min_by` 调用将返回顾客应该给收银员的硬币集合，以最小化他口袋里的零钱。一旦你得到这个值，就计算收银员会找给他多少零钱，然后让他交出支付的硬币并收下新硬币。这样就大功告成了。以下是如何使用 `pay!` 方法的示例：

```ruby
customer = Customer.us(1, 1, 5, 10, 25)
customer.pay!(15)
customer.coins ➤ [1, 1, 25]
customer.pay!(98)
customer.coins ➤ [1, 1, 1, 1, 25]
```

一切似乎都正常，那么让我们把所有部分整合在一起并做一些模拟。

## 零钱模拟器

模拟器本身非常小。我将大部分智能放在 `Customer` 类和 `Enumerable` 的新 `permutations` 方法中。我将用一个价格列表和一个硬币面额列表来初始化 `ChangeSimulator`，如下所示：

```ruby
class ChangeSimulator
  def initialize(prices, *denoms)
    @prices = prices
    @customer = Customer.new(denoms)
  end
end
```

然后我会告诉它运行多少次购买，它将返回每次购买之间顾客口袋中零钱平均数量。

```ruby
class ChangeSimulator
  def run(length)
    sum = 0
    @prices.each(length) do |bill|
      @customer.pay!(bill)
      sum += @customer.number
    end
    return sum.to_f/length
  end
end
```

现在模拟器就可以使用了。

## 你的口袋有多重？

让我们通过运行一个模拟来开始，看看如果我们所有人每次都使用美国硬币系统进行完美找零，平均会随身携带多少零钱。首先你需要你的价格列表。

```ruby
price_list = IO.readlines("prices.txt").map{|price| price.to_i }
prices = Prices.new(*price_list)
```

你需要决定模拟运行多久。你的购买列表中只有 253 次购买，但由于它们是随机选择的，并且购买顺序会影响结果，你需要运行比这更多的购买次数。运行的购买次数越多，模拟之间的差异就越小。当然，这并不能保证现实世界的准确性，因为你无法确定数据集或模拟是否准确地反映了现实世界。

我的电脑能够在短时间内愉快地运行 10,000 次购买，所以让我们首先用美国硬币系统模拟 10,000 次购买。

```ruby
sim = ChangeSimulator.new(prices, 1, 5, 10, 25)
puts sim.run(10000)
```

我运行了这个模拟几次，顾客口袋里的平均硬币数量徘徊在 4.7 枚。就我个人而言，我口袋里现在恰好有六枚硬币，尽管这仅供参考。这个模拟的一个有趣的后续是跟踪你自己一个月的平均硬币负载。你的平均值与 4.7 之间的差异可以让你了解你在收银台做出最优找零决策的程度。

## 替换一枚硬币

好的，让我们使下一个模拟稍微复杂一些。现在你将尝试找出，如果你有机会换掉一枚当前美国硬币，你能选择的最佳替代硬币是什么。首先你需要生成所有可能的替换方式。你需要保留 1 分硬币，但你可以放弃 5 分、10 分或 25 分硬币，并换成 2 到 99 分之间的任何硬币（甚至包括你移除的那枚硬币本身）。如果你发现最好的做法是用自己替换你当前的一枚硬币，那就意味着你当前的系统是最优的。

```ruby
possibilities = []
us_denoms = [5, 10, 25]
us_denoms.size.times do |i|
  (2..99).each do |replacement|
    denoms = us_denoms.dup
    denoms[i] = replacement
    possibilities << [1, *denoms]
  end
end
```

一旦你计算了所有可能的配置，就搜索能最小化口袋重量的那一个。当然，由于你现在要运行近 300 个不同的模拟，而不是一个，你无法进行那么多购买。我将购买次数降低到 1000 次，这使得情况可控（运行时间几分钟）：

```ruby
winner = possibilities.min_by do |denoms|
  sim = ChangeSimulator.new(prices, *denoms)
  sim.run(1000)
end

puts "最佳方案是：#{winner.sort.inspect}"
```

我运行这个实验很多次，似乎总是得到两个答案之一。最常见的结果是用 18 分硬币替换 10 分硬币。不那么常见的结果是用 32 分硬币替换 25 分硬币。当然，如果美国人被迫用 18 分或 32 分硬币找零，我讨厌看到他们脸上的表情。

## 添加一枚硬币

然而，如果不是替换一枚硬币，而是想添加一枚呢？代码不需要做太多改变。主要区别在于你将使用五种硬币进行模拟。这会减慢速度，因为每次购买时需要计算的找零方式集合更大。

```ruby
winner = (2..99).min_by do |extra|
  sim = ChangeSimulator.new(prices, 1, 5, 10, 25, extra)
  sim.run(1000)
end

puts "最佳方案是：#{winner}"
```

几种此类变体的模拟表明，添加一枚 22 分硬币将是减少零钱的好方法。其他答案也有可能。

## 最优硬币系统

如果添加或替换一枚硬币看起来不太可能，那么下一个假设简直令人难以置信。但假设美国政府委托你完全重新设计美国硬币系统，不考虑易用性，而是以尽可能减少口袋零钱为目标。新系统应该是什么样子？

你需要问的第一个问题是你可以使用多少枚硬币。毕竟，如果你有 99 枚，你可以将某人需要携带的硬币数量减少到一枚。另一方面，尝试在收银机中放入 99 个硬币托盘可能效果不佳。更不用说让自动售货机识别所有 99 枚硬币了。幸运的是，由于可模拟的排列数量有限，你只能使用相当少量的硬币。

记住，你总是需要包含一枚 1 分硬币。还要注意，你已经将模拟参数化为允许使用的硬币数量和模拟的购买次数。为了使其可行，你需要一个名为 `permutations_of_size` 的 `permutations` 变体。你可以通过后置过滤排列来移除错误大小的排列来实现此方法。但这仍然需要生成所有组合（这是一个越来越困难的任务）！

相反，让我们像这样实现它。首先，这个版本使用迭代而不是递归。它还会忽略任何包含超过指定限制元素的组合。它会勤奋地去除重复项，并且在最后一步之前，它会移除任何元素数量不足的排列（在此之前保留它们很重要，因为它们会被用来形成正确大小的组合）。

```ruby
module Enumerable
  def permutations_of_size(n)
    perms = [[]]
    each do |item|
      add = []
      perms.each do |prev|
        newone = prev + [item]
        add.push newone if newone.size <= n
      end
      perms.push(*add)
    end
    # ... （剩余实现）
  end
end
```




# 在此处添加 `perms.uniq!` 可让我们处理大额硬币面值




# 它们全都相同，没有组合爆炸。

`perms.uniq!`

`end`

`return perms.find_all{|p| p.size == n }`

`end`

`end`

`911Xch04.qxd 10/22/07 12:24 PM Page 114`

**114**

第 4 章 ■ 口袋零钱：用 Ruby 模拟硬币系统

然后，你可以用它来编写一个通用的硬币系统求解器。以下代码用于寻找最佳的两硬币系统。

`number = 2`

`purchases = 400`

`choices = (2..99).to_a.permutations_of_size(number - 1).map{|p| p.push(1) }`

`winner = choices.min_by do |denoms|`

`sim = ChangeSimulator.new(prices, *denoms)`

`sim.run(purchases)`

`end`

`puts "胜者是: #{winner.sort.inspect}"`

顺便提一句，如果你之前觉得组合爆炸很糟糕，那现在你真有麻烦了。正在执行的模拟数量随着用 2 到 99 之间的硬币为 *n* 枚硬币生成的排列数而增长。

## 两枚硬币

如果你将系统限制为包含一美分硬币，那么只有 98 种两硬币系统。这意味着你可以承受相对较多的模拟购买次数（尽管与早期的模拟相比仍相当少）。对于这个数量的模拟，我能够在保持模拟相对较快的同时，每次运行 400 次购买。你很快就会发现，如果你只有两枚硬币，你很可能想要一个 11 美分的硬币和一美分硬币搭配使用。

## 三枚硬币

那么三硬币系统呢？即使这个模拟花费的时间比两硬币系统长得多，我依然将购买次数保持在 400 次。一次模拟表明，最优系统将由 1 美分、7 美分和 24 美分硬币组成。另一次模拟则建议是 1 美分、13 美分和 18 美分硬币。这个模拟如果能以更大的购买次数进行多次重新运行，效果会更好。

## 四枚硬币

对于四种硬币面额，每次模拟 400 次购买，模拟花费了整整一个周末，模拟时间略微超过 50 小时。但我确实得到了一个答案。如果你要用一个新的四硬币系统替换现有的系统，你至少应该看看 [1, 3, 13, 31] 这个组合。当然，我没有耐心再次运行模拟来确认这个结果。

这是唯一一次 `permutations_by_size` 花费了显著时间。

如果你一直模拟具有如此大搜索空间的问题，那么最好也将 `permutations_by_size` 的结果缓存起来。

## 超越

不幸的是，五硬币和六硬币系统超出了我的模拟能力。这令人沮丧，但这是模拟中的常见问题。一个解决方案是等待更快的机器。这有所帮助，但效果远不如你所愿，因为问题的规模常常呈指数级增长。

当然，另一个解决方案是找一个计算机集群。没有什么比几千台计算机更能加速你的模拟了。这种技术对于像这样拥有庞大独立搜索空间的模拟尤其有用。每台机器可以尝试运行一个不同的硬币系统，并在所有机器完成后比较它们的最佳结果。

但如果你没有计算机集群呢？嗯，你可以问问你的朋友，看看他们是否有。但如果这行不通，你可能不得不从不同的角度来解决问题。

如果你能避免检查每一种可能的配置呢？这本质上是一个搜索问题。到目前为止，代码一直采用暴力策略，尝试每一种配置。这意味着你总能找到最优解。但这也会让你的大型模拟花费无尽的时间。如果你受限于处理能力并且需要一个答案，那么避免检查每一种可能的解就非常有意义了。

缩小搜索空间的一种方法是提前排除一些可能性。

从你目前看到的结果来看，你可能会倾向于排除所有包含大于 50 美分硬币的小型硬币系统。到目前为止，没有哪个最优系统包含那么大面额的硬币。当然，不能保证这种启发式方法是好方法。

毕竟，一个包含 50 枚硬币的硬币系统*必须*有一枚价值 50 美分或以上的硬币。事实上，面额大于 50 美分的硬币可能早在你达到 50 硬币系统之前就出现了。

由于提前剔除搜索空间需要对问题有比我们现有更深的理解，我们很幸运有可用的算法来动态决定接下来要探索哪些可能性。这些算法旨在最大化价值，但它们不能保证你得到最优解，除非你有办法廉价地测试给定解的最优性（我们没有）。但它们通常仍能找到一个可接受的解。使用像*最佳优先搜索*、*爬山法*和*模拟退火*这样名字奇特的算法，可能正是你在限定时间内运行模拟所需要的。我将在后面的第 7 章中使用遗传算法来讨论这个问题。

`911Xch04.qxd 10/22/07 12:24 PM Page 116`

**116**

第 4 章 ■ 口袋零钱：用 Ruby 模拟硬币系统

## 巫师货币

好吧，但如果你要编造不太可能的货币体系，为什么要局限于美国货币这个平凡的世界呢？在 J.K. 罗琳的获奖小说《哈利·波特》系列中，巫师使用一种基于*加隆*的货币系统。每个加隆值 493 个*纳特*。巫师还使用第二种名为*西可*的硬币，值 17 个纳特，这也意味着一加隆值 29 个西可。我一直在使用的分类在这里有点不适用了。

到目前为止，我一直将美元纸币排除在计算之外。由于它们是纸币，我接受了你可以携带几乎无限数量的纸币（并且在需要时获得更多），而不会压垮你的口袋。

尽管据我所知，罗琳从未提及过这个问题，所以我不得不假设巫师有某种神奇的方式来携带大量加隆（否则，他们就得一直带着一袋袋金币走来走去）。这意味着一个巫师只需要担心携带他的纳特和西可。

基于这个假设，你有一个价值分别为 1 和 17 "分"（实际上是纳特）的两硬币系统。通过快速调整，你可以修改你的模拟器来回答关于罗琳奇幻世界的问题。第一步是将代码中所有出现 `100` 的地方替换为 `493`。像一个好的软件工程师一样，我将这些值重构到一个名为 `Unit` 的常量中：

`Unit = 100`

`. . .`

```
def pay!(bill)
  give = coins.permutations.min_by do |perm|
    amount = (perm.sum - bill) % **Unit**
    change = @cm.change(amount)
    number - perm.size + change.size
  end
  amount = (give.sum - bill) % **Unit**
. . .
```

然后我将 `Unit` 重新定义为 493。

`Unit = 493`

由于罗琳没有为我们提供非常详细的巫师物价清单，我将不得不使用 1 到 492 之间的随机价格。根据以下代码，巫师们随身携带的纳特和西可平均约为 22 个。

`911Xch04.qxd 10/22/07 12:24 PM Page 117`

C H A P T E R 4 ■ P O C K E T C H A N G E : S I M U L AT I N G C O I N S YS T E M S W I T H R U B Y

**117**

```
prices = Prices.new(***1..(Unit - 1)**)
sim = ChangeSimulator.new(prices, **1, 17**)
puts sim.run(10000)
```

这比普通美国人随身携带的要多得多。所以我会问关于巫师系统同样的问题，就像我对美国硬币所做的那样。首先，是否有比西可更好的硬币供巫师使用（忽略整个 493 纳特兑一加隆可能一开始就是一个任意数字的事实，不像 100 那样很好地适应十进制系统——除非，当然，巫师是以 493 为基底进行数学运算的）？

```
winner = (2..492).min_by do |denom|
  sim = ChangeSimulator.new(prices, 1, denom)
  sim.run(300)
end
puts winner
```

答案是什么？模拟建议使用 10 纳特硬币。但如果你可以添加一枚硬币来让巫师的生活稍微好过一点呢？代码看起来几乎相同。

```
winner = (2..492).min_by do |denom|
  sim = ChangeSimulator.new(prices, 1, **17**, denom)
  sim.run(300)
end
puts winner
```

显然，他们需要的是 7 纳特硬币。既然巫师似乎对整数不太在意，并且显然能够进行复杂的心算，也许你从他们那里获得成功的可能性比从美国政府那里更大。也许有人该给罗琳女士写封信？

## 文献记载

我在本章开头没有提到，但其他研究者之前也研究过这个问题。数学家杰弗里·沙利特显然使用了"丢番图方程"（别问我，我也不知道那是什么）来回答同样的问题。他研究中的一个关键区别是，沙利特假设了所有价格在 0 到 99 美分之间均匀分布。快速查看 `prices.txt` 文件会发现，超过三分之一的价格高于 80 美分，其中足足有 15% 等于 99 美分。

尽管如此，惊人之处在于沙利特推荐了与本模拟完全相同的硬币替换方案。这两个结果都建议移除 10 美分硬币，并添加一枚新的 18 美分硬币。

`911Xch04.qxd 10/22/07 12:24 PM Page 118`

**118**

第 4 章 ■ 口袋零钱：用 Ruby 模拟硬币系统

添加一枚硬币呢？嗯，结果有所不同。我的模拟建议添加一枚 22 美分硬币，而沙利特建议使用 32 美分硬币。不过，能够比较结果还是很好的。毕竟，模拟的全部意义在于了解我们周围的世界，而科学依赖于确凿的证据。Ruby 可以作为这种探索的工具，这实在太酷了。更多信息，请参阅以下网站：

[www.discover.com/issues/oct-03/departments/featscienceof/](http://www.discover.com/issues/oct-03/departments/featscienceof)

[www.sciencenews.org/articles/20030510/mathtrek.asp](http://www.sciencenews.org/articles/20030510/mathtrek.asp)

### 总结

你已经拼凑出了一个用于模拟口袋零钱的优秀框架，并为现实世界（以及不那么现实世界）的问题找到了初步答案。你研究了找零算法，以及通过记忆化实现的动态规划。你甚至还探索了 Ruby 语言中一些比较古怪的边缘情况。

然而，你距离穷尽硬币模拟的各种可能性还差得远！例如，看看将硬币的物理重量考虑在内会如何改变结果，这将会很有趣。如果每一枚硬币的重量必须是其前面面额硬币重量的一半，那会怎么样？那么多少枚硬币是最优的？它们的面值会是什么？而这仅仅是硬币。整个世界充满了等待被模拟的事物，而 Ruby 正是模拟它们的理想语言。

`911Xch05.qxd 11/6/07 3:05 PM Page 119`

C H A P T E R 5

第 5 章
在 Ruby 中实现回合制策略游戏

*他透过茂密的树叶眯眼望去，手里握着枪，他的手下在他身后。他不想待在这里。要是刘易斯和克拉克没有从他们该死的远征中返回就好了。*

*那样的话，总统就不会派他，美国陆军的上尉纳撒尼尔·亚当斯，去寻找他们了。*

*他现在本该在家，抽着烟斗，看着夜幕降临，而不是执行这个被上帝遗弃的任务，深入未开发的美国腹地，枪已上膛，等待着下一次恐龙袭击。*

*恐龙？！*

*不知怎的，总统在任务简报中忘了提到这个。*

*刘易斯和克拉克很可能已经成为这里和太平洋之间某个地方的迅猛龙的食物了。如果亚当斯不能活着回去，华盛顿将永远无人知晓真相。*

*树木折断，大地震动，打断了他的沉思。如此沉重的脚步声只意味着一件事。*

*霸王龙！*

**在**本章中，你将构建一个回合制策略游戏。就我个人而言，我一直很喜欢这种类型，但事实上，你无需华丽的图形就能做出像样的作品，这使其非常适合爱好者。实际上，你将在完全没有图形的情况下构建游戏的核心引擎。可以这么说，它将是一个基于文本的回合制策略游戏。

但别担心，这个项目的设计使你可以轻松地在上面添加一个图形界面。事实上，你将在下一章中为其构建一个图形用户界面。

这个游戏的故事将跟随一群向西探索的探险家（以刘易斯和克拉克远征队为原型），在年轻的合众国中，他们发现国家中部地区居住着恐龙。

## 策略

回合制策略游戏深深植根于桌游的世界。但从那时起，这类游戏已经发生了巨大的演变。游戏最基本的形式是，玩家轮流行动。**119**

`911Xch05.qxd 11/6/07 3:05 PM Page 120`

**120**

第 5 章 ■ 在 Ruby 中实现回合制策略游戏

在他们的回合中，玩家在地图上操纵他们的角色或随从（通常称为*单位*），使其与对手的单位发生冲突。他们也可能在地图上宣称资源或开发基础设施。我将保持这个游戏简单（几乎更偏向战术而非战略），但到最后，你将拥有一个可运行的多回合制策略游戏后端，支持多种图形前端。

但是，如何才能如此彻底地将游戏引擎与前端解耦呢？

关键在于仔细定义图形用户界面需要支持的操作类型，然后遵循 Ruby 的方式，构建一个松散耦合、灵活的系统。有了这种基础，你应该能够通过采用现有基础设施之上的新约定来添加新功能。

玩家与回合制策略游戏的交互方式有哪些？首先，玩家观察游戏。这通常是通过查看地图以视觉方式完成的。然而，同时包含文字描述也很常见。其次，玩家必须做出各种选择，通常是关于玩家控制的单位的移动和行动。

从这份列表中，我提炼出了三种交互：消息、地图描述和选择。前两种很直接。文本消息可以显示在某种通知中，或添加到消息日志中。同时，地图可以使用关于其布局的简单信息来绘制。只要所有需要绘制的东西都有名称，用户界面就可以使用这些名称来选择视觉表示（也许根据名称查找图像），或者在简单的基于文本的示例中显示词语本身。

这就是我所说的*松散耦合*的一个例子。游戏引擎本身并不要求覆盖着森林的地图部分必须以任何特定方式绘制。当然，你最终需要告诉用户界面如何绘制一棵树。但这种方式保持了游戏引擎代码尽可能简单。

最后的交互——做出选择的能力，是最复杂的。你需要一种方式来描述每个选项并将其呈现给用户。简单的基于文本的前端将仅仅列出每个选项的简短描述，并让用户选择一个。但你应该进行架构设计，以便用户界面拥有所需的信息，以独特、恰当且直观的方式呈现每种类型的决策。例如，在移动一个单位时，你可能希望潜在的新位置在地图上发光。通过点击其中一个可能的方格，玩家就选择了单位的移动目的地。另一方面，在选择攻击武器时，一个简单的选项列表可能更合适。

如果你在这里接受同样的松散耦合概念，游戏引擎无需知道这些选择将如何呈现。但它需要足够的信息，让界面能够以最佳方式呈现该选择。

`911Xch05.qxd 11/6/07 3:05 PM Page 121`

第 5 章 ■ 在 Ruby 中实现回合制策略游戏

**121**

## 实现

当然，这一切听起来不错。但是，如果没有一个定义良好的通信层，引擎将如何与用户界面通信呢？这里有一个你可以使用的通用"表示"系统。游戏对象将触发玩家对象上的这三种交互（消息、绘制和选择）。玩家对象将负责与用户界面的交互。

对于计算机玩家类来说，除了做出选择的能力之外，并不真正需要什么界面。对于你的游戏支持的每种界面类型（只需要一种，但你将在本章构建一个基于文本的界面，然后在下一章构建一个仅适用于 Mac 的图形界面），你将拥有一个不同的玩家类来处理该界面的细节。

玩家类将用 Ruby 编写，但这并不意味着它们交互的界面也必须是 Ruby！你可以使用 C++ 和 OpenGL、Javascript 配合 DHTML 和 AJAX、或者 Python 配合 PyGame 框架来构建前端。

怎么做？你需要将消息和描述的需求降到最低，并且只使用四种简单的数据结构（所有这些编程语言都支持）。消息可以由列表、字符串、数字和 nil 组成。列表在 Ruby 中当然被称为*数组*，但概念是相同的。当在代码之外谈论这些表示时，我将使用 Ruby 语法，但请记住这些数据结构几乎是通用的且易于序列化。

作为一个简单的例子，发送给界面的文本消息使用字符串表示。地图和选择的表示则更为复杂。你将在本章后面的"表示地图"和"做出选择"部分中详细看到它们。

现在，你已经有了划分游戏引擎和游戏界面之间工作的策略，让我们列出游戏引擎需要的内容。对我而言，最简单的游戏所需列表包括地形类、地图类、单位类、动作类、游戏类、一个计算机玩家类和一个人类玩家类。

所有这些类可以放在一个文件中，也许命名为 `tbs.rb`（尽管如果你开始构建自己的游戏，可能之后希望将通用的基础设施分离出来放入一个可重用的文件）。我将从地形和地图类开始。

## 构建我们周围的世界

大多数策略游戏的玩法都与地图紧密相关。地图不仅描述了玩家周围的世界是什么样子（在地形和距离方面）；它还跟踪任何单位（角色）。作为程序员，我们还必须能够将地图转换成人类玩家可以理解的形式（尽管你首先要将地图转换成特殊的中间表示结构）。

本章中的地图将使用二维网格来表示。每个方格将有一个位置给地形类型，还有一个给单位。所有方格都应该有一个地形类型，但许多方格在特定时间可能没有被单位占据。地形对象告诉游戏一个方格是覆盖着森林、山脉，还是可能是河流的一部分。

`911Xch05.qxd 11/6/07 3:05 PM Page 122`

**122**

第 5 章 ■ 在 Ruby 中实现回合制策略游戏

### 从地形开始

让我们先考虑地形类。在最简单的层面上，不同的地形类型需要在界面中清晰地呈现出来。对于这个目的，一个名称应该就足够了。有些游戏使用复杂的地形加成和惩罚，但我会避免这些。

```
class Terrain
  attr_reader :name

  def initialize(name)
    @name = name
  end

  def rep
    [@name]
  end
end

forest = Terrain.new("Forest")
grass = Terrain.new("Grass")
mountains = Terrain.new("Mountains")
plains = Terrain.new("Plains")
water = Terrain.new("Water")
```

如你所见，地形实际上只通过其名称来区分。但这是表示的第一个例子。注意 `rep` 方法如何返回一个包含地形名称的列表。我只使用了允许的类型。

你将使用这些地形类型来描述你的地图，并且你还需要跟踪任何一个给定方格上的地形以及谁（如果有人）站在上面。为了简化生活，我将只允许一个单位在给定时间占据一个方格。即便限制了地图必须是矩形的，你将如何存储这些二维对象网格呢？

### 使用矩阵实现地图

在地图类中，你需要在一个以 x 和 y 坐标为索引的数据结构中存储对象。你想要编写如下所示的代码：

`map[x, y]`

`911Xch05.qxd 11/6/07 3:05 PM Page 123`

第 5 章 ■ 在 Ruby 中实现回合制策略游戏

**123**

然而，如果你使用一个常规数组，前面的表达式会返回索引 x 处的元素以及索引 y 处的元素。相反，你想要从一个二维结构中返回位于第 x 列和第 y 行交叉处的对象。所以你需要构建它。我们称它为矩阵。它内部将使用一个包含更多数组实例的数组类的实例来构建。

```
class Matrix
  def initialize(cols, rows)
    @rows = rows
    @cols = cols
    @data = []
    rows.times do |y|
      @data[y] = Array.new(cols)
    end
  end

  def [](x, y)
    @data[y][x]
  end

  def []=(x, y, value)
    @data[y][x] = value
  end
end
```

`initialize` 方法接受二维数组的高度和宽度，存储这些值，然后创建一个适合该维度的数组的数组实例。查找方法和设置方法随后索引到这个结构中。你也可以直接在代码中使用原始的数组的数组实例，但像这样封装它们允许你抽象出创建它们的代码，并为你提供一个可以附加方法的类。什么样的方法？嗯，一个返回矩阵中所有位置的方法怎么样？

```
class Matrix
  def all_positions
    (0...@rows).collect do |y|
      (0...@cols).collect do |x|
        [x, y]
      end
    end.inject([]) {|a, b| a.concat b}
  end
end
```

`911Xch05.qxd 11/6/07 3:05 PM Page 124`

**124**

第 5 章 ■ 在 Ruby 中实现回合制策略游戏

**提示** 你习惯于使用 `map` 方法通过代码块来转换可枚举集合。`map` 这个名称源自 Lisp 编程语言的传统。Smalltalk 编程语言支持完全相同的操作。然而，在 Smalltalk 中，它被命名为 `collect`。出于善意，Matz（Ruby 的设计者）在 Ruby 中为我们提供了同一个方法的两个名称！一般来说，我在本书中都称它为 `map`，但因为你在本章中要处理实际的地图（map），我有意识地决定将可枚举的 `map` 方法拼写为 `collect`。

这个方法返回一个存在于矩阵内的坐标对列表（每个坐标对也在一个列表中）。

`matrix = Matrix.new(2, 2)`

`matrix.all_positions => [[0, 0], [1, 0], [0, 1], [1, 1]]`

### 制图学入门

地图类将在实例变量中包含两个矩阵。一个将保存地形实例。一个将保存单位实例。两者都需要访问器。

```
class Map
  attr_reader :terrain, :units
end
```

两个矩阵大小相同。`@units` 矩阵开始时为空，单位将使用 `place` 方法添加。

```
class Map
  def place(x, y, unit)
    @units[x, y] = unit
    unit.x = x
    unit.y = y
  end

  def move(old_x, old_y, new_x, new_y)
    raise LocationOccuppiedError.new(new_x, new_y) if @units[new_x, new_y]
    @units[new_x, new_y] = @units[old_x, old_y]
    @units[old_x, old_y] = nil
  end
end

class LocationOccupiedError < Exception
end
```

`911Xch05.qxd 11/6/07 3:05 PM Page 125`

第 5 章 ■ 在 Ruby 中实现回合制策略游戏

**125**

我还没有谈到单位，但现在请相信它们有 `x` 和 `y` 访问器。`place` 方法将它们存储在 `@units` 矩阵中，然后设置单位的 `x` 和 `y` 字段。

在单位初始放置之后，将改用 `move` 方法。这与前面单位调用的 `move` 方法相同。它同时接受新旧 x 和 y 位置。它将对象设置到新位置，然后将其从旧位置移除。

`LocationOccupiedError` 异常绝不应该被抛出（因为你应该只向玩家展示未占据位置的移动选择）。但安全总比遗憾好。

所以你已经看到 `@units` 矩阵开始时是空的。但 `@terrain` 矩阵呢？它需要被填充。

### 地形从何而来？

在一个更大的游戏中，游戏设计师或艺术家会创建地图。通常会构建一个地图编辑器程序，设计师使用它来布置地图。完成后，地图通常被保存为游戏设计的特殊文件格式，然后这些文件会被加载到游戏引擎使用的结构中。

但作为爱好者，我们没有人力那样做。另一方面，你真的想编写如下代码吗？（这还不能工作——你还没有编写 `initialize` 方法。）

```
map = Map.new(20, 20)
map.terrain[0,0] = forest
map.terrain[1,0] = forest
map.terrain[2,0] = plains
```

当然不想！是时候使用一个老派游戏黑客技巧来避免这种情况了。考虑以下内容：

```
gggggggggg
gggggggwww
ggggggwwff
gggppppppp
ggppggwfpf
ggpgggwwff
```

那到底是什么？一旦你有了密钥，一切就都清楚了。

```
terrain_key = {
  "f" => forest,
  "g" => grass,
  "m" => mountains,
  "p" => plains,
  "w" => water,
}
```

`911Xch05.qxd 11/6/07 3:05 PM Page 126`

**126**

第 5 章 ■ 在 Ruby 中实现回合制策略游戏

字符串中的每个字母代表一个简单的 ASCII 编码地图中的地形类型。这给你留下了一个有趣的问题：如何将包含布局的字符串或文件转换为地图。`initialize` 方法将承担重任！

```
class Map
  def initialize(key, layout)
    rows = layout.split("\n")
    rows.collect! {|row| row.gsub(/\s+/, '').split(//) }
    y = rows.size
    x = rows[0].size
    @terrain = Matrix.new(x, y)
    @units = Matrix.new(x, y)
    rows.each_with_index do |row, y|
      row.each_with_index do |glyph, x|
        @terrain[x, y] = key[glyph]
      end
    end
  end
end
```

你从一个地形键和一个布局字符串开始。然后你将文本分割成行来获取行。忽略任何空白字符。这很好，因为这意味着如果你的地图嵌入在源代码中，并且你想要用制表符缩进到周围代码的级别，你可以在行首有空格。当然，保留空格也有其优势。这样你就可以用它们来表示一种地形类型，也许是地图的"正常"地形类型，以便布局更简洁。如果你想采用这种方法，你需要去掉删除空格的 `gsub` 调用。

无论如何，你现在有了字符数据的二维数组。剩下的就是创建矩阵实例，并根据字符插入适当的地形类型。对 `each_with_index` 的调用让你能够轻松地遍历数组，同时检索存储其中的数据以及它们存储的位置。这让你可以轻松地将其复制到 `@terrain` 矩阵，并在过程中通过地形键进行转换。

来看看一个使用的例子如何？

```
terrain_key = {
  "f" => forest,
  "g" => grass,
  "m" => mountains,
```

`911Xch05.qxd 11/6/07 3:05 PM Page 127`

第 5 章 ■ 在 Ruby 中实现回合制策略游戏

**127**

```
  "p" => plains,
  "w" => water,
}

map = Map.new terrain_key, <<-END
gggggggggg
gggggggwww
ggggggwwff
gggppppppp
ggppggwfpf
ggpgggwwff
END

map.terrain[0,0].name ➤ "Grass"
```

你几乎要完成地图类了，但让我们先添加一些辅助方法。

```
class Map
  def all_positions
    @terrain.all_positions
  end

  def within?(distance, x1, y1, x2, y2)
    (x1 - x2).abs + (y1 - y2).abs <= distance
  end

  def near_positions(distance, x, y)
    all_positions.find_all{|x2, y2| within?(distance, x, y, x2, y2) }
  end
end
```

`all_positions` 方法只是将责任传递给矩阵类（你已经看过它的 `all_positions` 方法了）。

`within?` 方法更有趣一点。它计算两点之间的*曼哈顿距离*是否小于某个数值。尽管我显然将它包含在前面的代码中，但我实际上并不认为它属于地图类！它没有使用该类的任何实例变量或方法，只对其参数进行操作。这总是一个线索，表明一个方法实际上属于另一个类！然而，在这种情况下，因为你使用的是未封装的 x 和 y 坐标，所以没有类可以附加这个方法。由于地图类是相关的，将方法附加在这里是一个令人满意的替代方案。最后，`near_positions` 使用其他两个方法返回附近位置的列表。

`911Xch05.qxd 11/6/07 3:05 PM Page 128`

**128**

第 5 章 ■ 在 Ruby 中实现回合制策略游戏

**注** 曼哈顿距离这个术语很有趣。它暗指曼哈顿的街区都是基于直角的。例如，如果你需要斜向移动，你将需要以一系列彼此成 90 度角的移动来完成旅程，而不是简单地沿着 45 度角的最短路径（直线距离）前进。

### 表示地图

太棒了！你剩下要做的就是为地图找到一个好的表示。这将通过玩家的 `draw` 方法传递给玩家界面。像其他表示一样，它可以由列表、字符串、数字和 nil 组成。就地图而言，它需要提供足够的信息来区分单位实例和地形实例，并找出它们所在的位置。

我们将使用一个非常简单的表示。它并非一成不变，所以如果你觉得不同的表示可能更适合你的游戏，你需要做的只是更改这个方法以及玩家类中的 `draw` 方法，以及任何与显示相关的接口（我将在稍后的"玩家"小节中讨论这些）。

由于地图由关于地形和单位实例的信息组成，你将依次返回一个包含每个的列表。

```
class Map
  def rep
    [return [@terrain.rep, @units.rep]](mailto:%5B@terrain.rep)
  end
end
```

但要做到这一点，你还需要矩阵类的一个 `rep` 方法。你将使用一个列表的列表，并且在每个对象可能存在的位子上，包含它的表示。

```
class Matrix
  def rep
    @data.collect do |row|
      row.collect do |item|
        item.rep
      end
    end
  end
end
```

`911Xch05.qxd 11/6/07 3:05 PM Page 129`

第 5 章 ■ 在 Ruby 中实现回合制策略游戏

**129**

然而，虽然你应该始终有一个完全填充的 `@terrain` 矩阵，但你肯定会在 `@units` 矩阵中有空位。这些空位包含 `nil` 对象，因此 `nil` 必须有表示。幸运的是，一直以来 `nil` 都被当作一种可接受的表示类型。使用开放类，你可以继续实现这一点。

```
class NilClass
  def rep
    nil
  end
end
```

这应该可以解决问题。地图类完成后，让我们思考一下单位类及其众多子类。

## 遇见你的英雄

你需要一些类来代表玩家的角色以及敌人恐龙。尽管它们有明显的差异，两者都将



# `Default Action` 生成器预设的行动是针对你身边敌人的操作。这一行为将在许多子类中被重写。

```
def self.generate(unit, game)
  map = game.map
  near = map.near_positions(range(unit), unit.x, unit.y)
  targets = near.find_all{|x, y| target?(unit, map.units[x, y]) }
  return targets.collect{|x, y| self.new(unit, game, x, y) }
end
```

注意到 `generate` 方法是如何接收当前 `unit`（单位）和主 `Game`（游戏）对象的吗？这些参数可用于精确判断该行动可能以哪些方式执行。

接下来我们看看 `Action` 的实例方法。以下这些方法将从 `generate` 类方法返回的结果中被调用。

```
class Action
  attr_reader :unit, :game

  def initialize(unit, game, x, y)
    @unit = unit
    @game = game
    @x = x
    @y = y
  end

  def call
    raise NotImplementedError
  end

  def target
    game.map.units[@x, @y]
  end

  def rep
    [self.class.shortname, @x, @y]
  end
end
```

传入 `generate` 类方法的参数也会被传递给它所创建的实例对象，这样它们就能执行实际动作所需的任何操作。此外，还会传入一个 `x` 和 `y` 坐标来表示可能执行行动的位置。保留这些信息很重要，因为你可以将其传递给界面，以便提供空间选择机制。表示形式将包含行动名称及其发生的位置。没有位置信息的行动类型，则应该使用行动单位的当前位置。

由于通用的 `Action` 超类永远不应该直接调用其 `call` 方法，因此应该将其设为桩代码并抛出 `NotImplementedError` 异常。

为了让概念更具体，我们来实现一些 `Action` 的子类。例如，考虑我们将赋予恐龙的 `Bite`（撕咬）行动，以及赋予人类的 `Shoot`（射击）和 `FirstAid`（急救）行动。

```
class Attack < Action
  def damage_caused(unit); raise NotImplementedError; end
  def past_tense; raise NotImplementedError; end

  def call
    amount = damage_caused()
    game.message_all("#{unit.name} #{past_tense} #{target.name} for #{amount} damage.")
    target.hurt(amount)
  end
end

class Bite < Attack
  def damage_caused; @unit.teeth; end
  def past_tense; "bit"; end
end

class Shoot < Attack
  def self.range(unit); unit.range; end
  def damage_caused; @unit.caliber; end
  def past_tense; "shot"; end
end

class FirstAid < Action
  def self.target?(unit, other); unit.friend?(other); end

  def call
    target.hurt(-unit.heal)
    game.message_all("#{unit.name} healed #{target.name} for #{unit.heal} health.")
  end
end
```

一个 `Bite` 实例的表示形式如下所示。

```
["Bite", 0, 1]
```

将这些行动连接到我们的 `Unit` 类中非常简单。

```
class Human < Unit
  attr_reader :caliber, :range

  def initialize(*args)
    super(*args)
    @actions << Shoot
    @caliber = 4
    @range = 3
  end
end

class Doctor < Human
  attr_reader :heal

  def initialize(*args)
    super(*args)
    @actions << FirstAid
    @heal = 2
  end
end

class Dinosaur < Unit
  attr_reader :teeth

  def initialize(*args)
    super(*args)
    @actions << Bite
    @teeth = 2
  end
end

class TRex < Unit
  def initialize(*args)
    @teeth = 5
  end
end
```

如果你希望建立武器系统，让每种武器造成不同伤害，甚至可能是随机伤害，你可以像这样重写 `call` 方法：

```
def call
  enemy = game.map.units[x, y]
  damage = unit.weapon.damage
  enemy.hurt(damage)
  game.message_all("#{unit.name} attacked #{enemy.name} for #{damage} damage.")
end
```

理解了这些之后，我们来看看你需要做哪些事情才能让游戏运行起来！

## 玩家（The Players）



# 排版后的内容

我将对游戏中的玩家采用一种灵活的处理方式。首先创建一个基础的玩家类，提供必要的底层结构，然后每种不同类型的玩家都可以通过继承这个基类并填充各自有趣的部分来实现。这些 `BasePlayer` 的子类将取代 `FakePlayer` 类。我会为人类玩家编写一个类，为电脑玩家编写另一个类。在下一章中，我会为人类玩家编写一个完整的图形用户界面，但目前界面将严格采用命令行形式。

```
class BasePlayer

  attr_reader :name

  attr_accessor :game

  def initialize(name)
    @name = name
    @units = []
  end

  def message(string); raise NotImplementedError; end

  def draw(map); raise NotImplementedError; end

  def do_choose; raise NotImplementedError; end

end
```

每个玩家至少需要一个名字以及对主 `Game` 对象的引用。你还需要跟踪玩家的单位列表。`game` 实例变量并未在构造函数中设置，因为它是在通过 `add_player` 将玩家添加到游戏时，通过上述代码中定义的访问器来赋值的。

不过，你还希望子类能够提供 `message`、`draw` 和 `do_choose` 这三个方法（我在基类中通过抛出 `NotImplementedError` 异常来占位实现）。只要子类确保提供了这三个方法，`BasePlayer` 中的其余方法大部分都能正常工作。

那么，你要为他们提供什么样的功能呢？首先，你希望能够为单位分配玩家。该类应该有一个简单的 `add_unit` 方法来实现这一点，并提供一个方法来检查玩家是否还有存活单位（这样游戏就能判断玩家是否已被击败）。`clear_units` 方法将清空单位列表，`new_turn` 方法重置单位本身的状态，而 `unit_choices` 方法则返回所有未标记为完成的单位。

```
class BasePlayer

  def add_unit(unit); @units.push unit; end

  def clear_units; @units = []; end

  def units_left?; @units.any?{|unit| unit.alive? }; end

  def new_turn; @units.each{|unit| unit.new_turn }; end

  def done; @game.message_all("Level finished"); end

  def unit_choices
    not_done = @units.find_all{|unit| unit.alive? && ! unit.done? }
    return not_done.map do |unit|
      Choice.new("Unit", unit.x, unit.y) { unit }
    end
  end

end
```

实现各种选择方法将构成代码的大部分内容。由于所有这些方法都在 `BasePlayer` 中，它们仍然不涉及任何特定的前端。不过，你可以使用 `do_choose` 方法——该方法将在子类中实现——来从用户那里获取选择。`choose` 方法主要是对 `do_choose` 的一个轻量封装。

```
class BasePlayer

  def choose(choices, &block)
    do_choose(choices, &block) if choices?(choices)
  end

  def choices?(choices)
    ! (choices.empty? || (choices.size == 1 && choices[0] == DONE) )
  end

end
```

注意，只有当 `choices?` 返回 `true` 时，才会调用 `do_choose`。`choices?` 方法专门检查确保你不会将 `DONE` 作为唯一选项呈现给用户。如果出现那种情况，你就不应该打扰用户。然而，这并不等同于只有一个选择。如果用户有一个非 `DONE` 的选项，你仍然应该让用户选择它，以便用户了解当前发生的情况。

在 `choose` 和 `choices?` 方法的基础上，你可以构建 `choose_all` 方法、`choose_all_or_done` 方法和 `choose_or_done` 方法。

```
class BasePlayer

  def choose_all(choices, &block)
    while choices?(choices)
      choose(choices) do |choice|
        block.call(choice)
        choices.delete(choice)
      end
    end
  end

  def choose_all_or_done(choices, &block)
    choices_or_done = choices.dup
    choices_or_done.push DONE
    choose_all(choices_or_done, &block)
  end

  def choose_or_done(choices, &block)
    choices_or_done = choices.dup
    choices_or_done.push DONE
    choose(choices_or_done, &block)
  end

end
```



# 第 5 章 ■ 基于 Ruby 的回合制策略游戏

`choose_all` 方法应当持续循环，直到没有有意义的选项可供选择（要么没有任何选项，要么只剩下一个 `DONE` 选项）。对于每个选中的选项，该方法会将其从列表中移除，然后重新开始循环。若触发到所调用块中的 `break` 语句，则循环终止。这便是实现提前退出 `DONE` 选项的方式。

此外，你可能还需要一些便捷方法，能像我们之前使用的那样，自动将 `DONE` 添加到选项中。列表会先被复制一份，以防后续需要重复使用。这样你就不会修改原始列表了。其他所有操作都在 `BasePlayer` 的子类中完成。

**人工智能看起来并不那么智能**

你能编写出的最简单的电脑玩家是怎样的？恐怕没有比这更简单的了：

```ruby
class DumbComputer < BasePlayer

  def message(string)
  end

  def draw(map)
  end

  def do_choose(choices)
    yield choices[0]
  end

end
```

没错！`message` 和 `draw` 方法甚至什么也不做。空的 `message` 方法对于电脑玩家来说很可能是标准配置，因为它们无法理解人类语言，并且对游戏发出的礼貌性消息基本不感兴趣。

它们当然不需要接收剧情片段，也不需要在角色死亡时被提醒（毕竟，它们可以直接查看数据结构——无需通过文字告知）。`draw` 方法也是如此。理论上，电脑玩家可以利用绘图数据来定位地图上的单位，但实际上，人工智能有更好的方式来探查世界。

由于电脑玩家类继承自 `BasePlayer` 类，它可以通过 `map` 实例方法直接访问 `Map` 类。它能以此更简单地“查看”地图。电脑玩家理论上可以利用这种访问权限作弊（例如，将对手从棋盘上移除），但由于你将亲自编写电脑玩家的代码，这并非大问题。

那么 `DumbComputer` 类的 `do_choose` 方法做了什么呢？是什么高级的 AI 算法？机器学习？都不是。它只是始终选择呈现选项中的第一个。你不可能将其真正用于游戏发布，但用来开始测试已经足够了。如果你后续要编写自己的游戏，设计一个合理的 AI 将是你面临的挑战之一。另一方面，一个能朝敌人移动并攻击范围内所有目标的 AI 已经能帮你解决大部分问题了。

**编写命令行玩家**

好吧，`DumbComputer` 玩家几乎不算数——写得太快了。命令行玩家类将提供一个更好的示例，展示如何正确实现玩家类。由于此客户端放弃了华丽的图形界面，仅提供简单的命令行界面，因此实现 `message` 方法只需打印文本即可。

```ruby
require 'pp'

class CLIPlayer < BasePlayer

  def message(string)
    puts string
  end

  def draw(map)
    puts "Terrain:"
    pp map.terrain.rep
    puts "Units:"
    pp map.units.rep
  end

end
```

绘制地图则稍有趣味。理论上你可以绘制一个 ASCII 表示图，每个方块用一个字母代表地形类型或站立的单位。但为了简单起见，我只需使用标准的“pretty print”模块来转储地形和单位信息。这对于人类来说已相当易读。`do_choose` 方法是三个方法中最有趣的。

```ruby
class CLIPlayer

  def do_choose(choices)
    mapping = rep_mapping(choices)
    choice = nil
    until choice
      puts "Choose: "
      puts mapping.keys
      print "Input: "
      choice_key = STDIN.gets
      choice = mapping[choice_key]
      puts "Bad choice" unless choice
    end
    yield choice
  end

  def rep_mapping(data)
    mapping = {}
    data.each do |datum|
      mapping[datum.rep.inspect] = datum
    end
    return mapping
  end

end
```


```markdown
`do_choose`首先调用一个辅助方法，该方法在文本描述与选择项本身之间建立映射。这个辅助方法名为`rep_mapping`，它会根据选择项描述的字符串版本构建一个哈希表。

接着，`do_choose`方法会打印映射中的所有描述信息，并等待命令行输入。然后将该输入作为索引去`rep_mapping`中查找用户选择的选择项。如果输入无效，则重复此过程。最后，当选中一个选择项时，`do_choose`会调用其对应的代码块，这便引出了`Game`类。

## `Game`类

`Game`类将控制你的回合制策略游戏。针对每个特定的游戏，你需要继承这个基类。大部分基础功能保留在基类中，但每个具体的子类游戏需要负责为自己命名，并定义回合的推进方式（这在不同的游戏中差异很大）。

`Game`基类会维护地图列表、玩家列表，以及指向当前地图和当前回合玩家的索引。

`Game`类替代了之前定义的`FakeGame`类。

```ruby
class Game
  attr_reader :players

  def initialize
    @maps = []
    @on_start = []
    @players = []
    @map_index = 0
    @player_index = 0
    @done = false
  end

  def map; @maps[@map_index]; end
  def player; @players[@player_index]; end
  def next_map; @map_index += 1; end
  def next_player; @player_index = (@player_index + 1) % @players.size; end
  def start_map; @on_start[@map_index].call(map) if @on_start[@map_index]; end
end
```

方法`map`和`player`返回当前对象，而`next_map`和`next_player`用于递增索引。当你循环切换玩家时，需要回到起点，因此要确保将索引与玩家总数取模。对于地图则无需担心这一点，因为当所有地图都玩过后，你希望游戏结束。

由于 Ruby 数组在索引超出最后一个元素时返回`nil`，因此让地图索引持续增加也没有问题，因为无论索引多大，调用`map`方法都会返回`nil`（尽管在注意到游戏结束前，你最多可能只会调用它一次）。

可以通过`add_map`和`add_player`方法向游戏实例添加地图和玩家。游戏的`add_player`方法还会将游戏实例存储到玩家的`game`属性中。`add_map`方法还可以接受一个可选的回调块，该回调块将使用上面代码中的`start_map`方法触发。游戏的`turn`方法将能够通过`start`方法为当前地图调用这个回调。这对于动态创建地图中的敌人和布置单位非常有用。

```ruby
class Game
  def add_map(map, &on_start)
    @maps.push map
    @on_start.push on_start
  end

  def add_player(player)
    @players.push player
    player.game = self
  end
end
```

你还需要一个`done`方法来通知每个玩家关卡结束，以及一个`done?`方法来检查`@done`变量是否已被设置。

```ruby
class Game
  def done
    players.each{|player| player.done }
    @done = true
  end

  def done?; @done; end
end
```

在实现`run`方法之前，还有两个重要方法需要实现。特别是，你需要强制所有玩家重绘其显示界面或显示消息的方法。

```ruby
class Game
  def draw_all
    @players.each {|player| player.draw(map) }
  end

  def message_all(text)
    @players.each {|player| player.message(text) }
  end
end
```

这些方法只是将消息传递给玩家，而你一直期待的`run`方法也并不复杂。

```ruby
class Game
  def run
    message_all("Welcome to #{name}!")
    while true
      break unless map
      start_map
      until done?
        turn(player())
        next_player()
      end
      next_map
    end
    message_all("Thanks for playing.")
  end
end
```

啊哈！这是因为所有困难的工作都在`turn`方法中完成（这是我们子类必须提供的方法）。`name`方法也将在子类中实现。

```ruby
class Game
  def turn
    raise NotImplementedError
  end

  def name
    raise NotImplementedError
  end
end
```

但是，如果没有定义`turn`方法，这一切都是无用的，所以是时候继承`Game`类并编写一个方法了！

```ruby
class DinoWars < Game
  def name
    return "DinoWars: Westward Ho!"
  end

  def turn(player)
    player.new_turn
    draw_all()
    player.choose_all_or_done(player.unit_choices) do |choice|
      break if choice == DONE
      unit = choice.call
      draw_all()
      player.choose(unit.move_choices) do |move|
        move.call
      end
      draw_all()
      player.choose_or_done(unit.action_choices) do |choice|
        break if choice == DONE
        action = choice.call
        player.choose(action.generate(unit, self)) do |action_instance|
          action_instance.call
        end
      end
      unit.done
      draw_all()
    end
    done() unless players().find_all{|player| player.units_left?}.size > 1
  end
end
```

哇哦。这是一个很大的方法。让我们仔细看看，了解一下我为游戏定义了哪些规则。看起来第一件事是通知当前玩家对象轮到它了。这给了玩家类一个机会，依次通知它的单位并执行任何适当的动作（例如，生命恢复或毒药伤害）。

> **注意** 虽然化石记录中没有证据表明存在会喷毒液的恐龙，但电子游戏是虚构作品。如果你愿意，这些恐龙完全可以喷毒。请谨慎对待。

回合的第一部分是从尚未行动的单位列表中选择一个单位。我们使用名为`choose_all_or_done`的方法来进行这个选择。`choose_all`不同寻常，因为与其他选择不同，这里的选项不是互斥的。你可以期望玩家一次只给每个单位下达一条指令。当然，玩家不需要给每个单位都下达命令，这就是使用`or_done`版本的原因，它会在列表中添加`DONE`选择项，允许你提前停止。这个方法会持续循环，直到你选定了每个单位并让它执行了一个动作，或者选择了`DONE`。

在下面的代码中，你可以看到如果选择的是`DONE`，则跳出选择循环。否则，我们可以调用`Choice`来获取它所代表的数据（即`Unit`）的引用。

`break if choice == DONE`
`unit = choice.call`

接下来，玩家必须移动单位。你首先使用`draw_all`方法重绘所有玩家。然后，你向玩家展示该单位可用的移动选择列表。这次你调用常规的`choose`方法，因为单位只能移动到有效移动格中的一个。这次不需要包含`DONE`选择项，因为你会确保其中一个移动选择是单位当前所在的格子。当选中一个移动选择后，你使用该选择的`call`方法执行移动。

现在，玩家需要为该单位选择一种要执行的动作类型。你将使用`choose_or_done`方法向玩家展示该单位拥有的动作列表。这个方法只允许选择一个，但会自动添加`DONE`选择项。

```ruby
player.choose_or_done(unit.action_choices) do |action|
  break if action == DONE
  player.choose(action.generate(unit, game)) do |action_instance|
    action_instance.call
  end
end
```
```


如果玩家选择不采取任何行动，你就跳出选择；否则，你需要生成该行动可能执行的方式列表。将 `Unit` 实例和 `Game` 实例都传入生成过程。然后玩家必须从这些执行方式中选择（此处 `DONE` 不是可选选项）。`call` 方法会调用最终被选中的行动。最后，该单位被标记为已完成并最终重绘一次。

`unit.done`

`draw_all()`

唯一另一个重要的注意事项是 `turn` 方法底部的游戏结束条件。由于终止条件因游戏而异，依赖 `turn` 方法来判断地图何时完成，是一种将控制权交给游戏设计师（也就是你！）的好方法。这个 `DinoWars` 类，连同一些地图、单位，当然还有玩家类，共同组成了游戏。

## 整合所有内容

现在让我们将所有内容整合成一个真正的游戏。使用我们已经定义好的 `DinoWars` 游戏类、`Map` 实例和 `Unit` 子类。首先构建你的 `Game` 实例和玩家。

```
game = DinoWars.new
human = CLIPlayer.new("Human")
computer = DumbComputer.new("Computer")
game.add_player(human)
game.add_player(computer)
```

然后我们添加人类玩家的单位（这些单位将跨 `Map` 实例保持）。

```
nathan = Soldier.new(human, "Nathan")
vik = Soldier.new(human, "Vik")
winston = Doctor.new(human, "Winston")
human.add_unit(nathan)
human.add_unit(vik)
human.add_unit(winston)
```

假设你之前定义的地图被命名为 `map1`，你可以在 `add_map` 方法回调中编写放置“好家伙”和创建“坏家伙”的脚本。

```
game.add_map(map1) do |map|
  map.place(3, 0, nathan)
  map.place(4, 0, vik)
  map.place(5, 0, winston)
  vr1 = VRaptor.new(computer, 'Velociraptor 1')
  vr2 = VRaptor.new(computer, 'Velociraptor 2')
  vr3 = VRaptor.new(computer, 'Velociraptor 3')
  computer.clear_units
  computer.add_unit(vr1)
  computer.add_unit(vr2)
  computer.add_unit(vr3)
  map.place(0, 5, vr1)
  map.place(1, 5, vr2)
  map.place(2, 5, vr3)
end
```

最后，你需要做的就是运行游戏。

```
game.run
```

以下是一段游戏中的交互示例。

```
Choose: ["Unit", 5, 0] ["Unit", 3, 0] ["Unit", 4, 0] ["DONE"]
Input: ["Unit", 4, 0]
Choose: ["Move", 4, 1] ["Move", 2, 0] ["Move", 5, 1] ["Move", 6, 0] ["Move", 4, 2] ["Move", 3, 1]
Input: ["Move", 4, 2]
Choose: ["Unit", 5, 0] ["Unit", 3, 0] ["DONE"]
Input: ["DONE"]
Choose: ["Unit", 5, 0] ["Unit", 4, 2] ["Unit", 3, 0] ["DONE"]
Input: ["Unit", 4, 2]
Choose: ["Move", 4, 1] ["Move", 2, 2] ["Move", 4, 0] ["Move", 5, 3] ["Move", 5, 2] ["Move", 5, 1] ["Move", 4, 4] ["Move", 3, 3] ["Move", 4, 3] ["Move", 3, 2] ["Move", 3, 1]
Input: ["Move", 2, 2]
Choose: ["DONE"] ["Action", "Shoot"]
Input: ["Action", "Shoot"]
Choose: ["Shoot", 2, 3] ["Shoot", 0, 3] ["Shoot", 1, 3]
Input: ["Shoot", 2, 3]
Vik shot Velociraptor 3 for 3 damage.
Choose: ["Unit", 5, 0] ["Unit", 3, 0] ["DONE"]
```

以上就是基础内容。

### 总结

在本章中，你构建了一个功能完备且可扩展的回合制策略游戏引擎。它支持策略游戏的所有基本惯例，包括地图、单位、特殊能力、战斗系统，甚至还有电脑对手。在此过程中，你尝试了一个松散耦合的系统（使用表示格式）。你还构建了几个复杂的子类层级结构，以准确模拟单位和行动之间的差异。希望你也想到了一些自己未来想尝试的游戏创意！

我将在下一章讨论如何为游戏添加一个吸引人的图形用户界面（GUI）。



尽管引擎和游戏玩法仍有大量改进空间，但部分玩法调整几乎不需要新增引擎支持——例如设计新地图、添加新单位类型或动作，均可立即实现。

另一些玩法改进则需要引擎新增支持代码。例如武器和物品系统，需创建`Item`类、为单位增加背包功能、设计物品获取方式，并对战斗系统进行重大修改。再比如经验值或等级系统，则需彻底重构`Unit`类。

此外，引擎本身的一些简单改进也能显著提升游戏刺激程度。例如，只需添加一个类似`message_all`方法的`play_sound_all`方法，即可轻松集成音效。丰富的界面可利用传入的信息选择音效，而 AI 和命令行等简易界面则可忽略这些信息。

当然，最能提升游戏体验的当属改进 AI 系统。好消息是，这种简单的解耦系统为你提供了极大的实验灵活性。例如，可尝试修改`DumbComputer`玩家，使其检查动作选择列表中的“移动”选项。随后，计算机可利用这些选项中的坐标和地图数据，找到能使其最接近敌方单位的移动方案。

突然间，恐龙就具备了追击玩家单位的能力！就这么简单。说到底，构建复杂游戏或许复杂，但构建简单游戏？在 Ruby 的加持下，简直易如反掌。

*硝烟散去，亚当斯上尉审视着战场。他苦涩地想：至少今晚能吃上恐龙牛排了。但为此消耗的弹药和绷带又价值几何？*

*“医护兵！”维克在深草丛中虚弱地喊道。温斯顿冲过去救援时，内森漫不经心地思索：他们能否活着抵达西海岸？还是终将在令人眩晕的丛林中迷失余生，为生存而战，发动这场恐龙战争！*

## 第六章：RubyCocoa

**R**uby 在任何环境下都能良好运行。从 Windows 到 Mac 再到 Linux，你几乎总能找到实现目标（或需求）的方法。而且大多数时候，你能以跨平台方式完成。跨平台固然美妙，但有一个重大例外：用户界面必须原生。

市面上不乏优秀的跨平台控件库，但即便是最优秀的方案，用户仍能察觉差异。虽然用户看不到你新颖的算法或优雅的类层次结构，但他们每时每刻都在使用你的界面。良好的设计能最大限度降低为每个平台开发独立原生界面的成本。应用程序核心保持跨平台，而原生界面层则负责封装它。

Ruby 的任何主流界面工具包都值得学习。但本章我将聚焦 RubyCocoa——Ruby 与苹果 Mac OS X 首屈一指的应用程序和 GUI 框架 Cocoa 的绑定。

不过，RubyCocoa 不仅是 Cocoa 应用工具包的绑定。它还为 Ruby 和 Objective-C 运行时（Cocoa 的编程语言）之间提供了完整的接口层，这相当酷。有趣的是，Ruby 和 Objective-C 都深受 Smalltalk 影响。随着学习深入，你将发现它们的相似之处。

现在就来运用 RubyCocoa，为上一章的回合制策略游戏构建 RubyCocoa 界面吧！

### 基础知识

据我所知，Mac OS X 10.5 很可能预装 RubyCocoa（本书付印时正值 Leopard 发布前夕）。否则，你可从[`rubycocoa.sourceforge.net/`](http://rubycocoa.sourceforge.net)获取 RubyCocoa，或使用优秀的 DarwinPorts 工具安装（`sudo port –d selfupdate; sudo port install rb-cocoa`）。要确认安装正确且能正常运行，可在`irb`中尝试：



```ruby
require 'osx/cocoa'
```

**153**

911Xch06.qxd 10/31/07 2:59 PM 第 154 页

**154**

# 第 6 章 ■ RUBY COCOA

根据你的安装环境，Ruby 可能无法找到 RubyCocoa 的安装位置。当我在使用 MacPorts 的 PPC Mac 上遇到此问题时，我通过定位已安装的文件，并将其手动添加到 Ruby 库搜索路径中（在 Ruby 代码顶部添加以下内容）解决了问题。你可能不需要添加任何类似的行。

```ruby
$: << '/opt/local/lib/ruby/vendor_ruby/1.8'
$: << '/opt/local/lib/ruby/vendor_ruby/1.8/powerpc-darwin8.2.0'
```

只要你能在开发环境中正常使用，就不用太担心。稍后我会介绍如何将 Ruby 应用程序打包成完整的 OS X 应用程序。你会在应用程序内打包 RubyCocoa，因此你的用户永远不必担心搜索路径之类的问题。

## 打开窗口

没有什么比“Hello World”更经典的示例了，那么我们就从打开一个窗口开始（见图 6-1）。

你可以相应地设置窗口标题。

**提示** 你将在命令行中运行本章中的许多代码。要停止程序，只需在命令行中按 `Ctrl+C` 即可。你可能需要按两次。

```ruby
require 'osx/cocoa'

app = OSX::NSApplication.sharedApplication

window = OSX::NSWindow.alloc.initWithContentRect_styleMask_backing_defer([0, 0, 
500, 500], OSX::NSTitledWindowMask + OSX::NSClosableWindowMask, 
OSX::NSBackingStoreBuffered, true)

window.setTitleWithRepresentedFilename('Hello')
window.makeKeyAndOrderFront(nil)

OSX.NSApp.run
```

这个简单的示例实际上包含了很多复杂性，因此我会逐行解释，从顶部的 `require` 开始。你会看到 `require 'osx/cocoa'` 出现在每个 RubyCocoa 项目的顶部。它将你连接到 Objective-C 运行时，并动态生成 Cocoa 类到 Ruby 的接口。这些类以及所有其他公开的功能，都可以通过 `OSX` 模块访问。

![](img/index-177_1.jpg)

911Xch06.qxd 10/31/07 2:59 PM 第 155 页

**155**

**图 6-1.** *Hello World，RubyCocoa 风格*

但你现在还不能立即使用 Cocoa。你首先需要获取应用程序对象。调用 `NSApplication` 的类方法 `sharedApplication` 会返回代表当前应用程序的单例对象。它还会连接到 OS X 的窗口环境。

到目前为止还不错，对吧？但第 3 行是怎么回事？它看起来像标准 Ruby，使用了 `OSX` 模块中的 `NSWindow` 类。但 `alloc` 方法是什么？为什么 `initWithContentRect_styleMask_backing_defer` 的名字这么奇怪？

## 学习 Objective-C 基础

现在快速概述一下 Objective-C 和 Cocoa。与 Ruby 不同，2.0 之前的 Objective-C 版本不支持垃圾回收。这意味着内存需要手动管理。换句话说，每次创建对象时，你必须在之后的某个时间点显式地删除它。这很难跟踪，因此如今大多数语言都使用垃圾回收。垃圾回收器为你处理这些工作。话虽如此，如果你只在 C 语言中手动管理过内存（使用 `malloc` 和 `free`），那么你将会感到惊喜。使用 Objective-C 无疑是一种进步。

内存分配通过一个名为 `alloc` 的类方法（面向对象——对于基于 C 的语言来说，这如何？）执行。可以使用 `dealloc` 显式释放内存。但 Objective-C 对象也支持手动引用计数。当你不再使用一个对象时，可以调用 `release` 方法来减少其引用计数。如果你想保留一个对象（例如，在集合类的 `add` 方法中），可以调用 `retain`，它会增加引用计数。

如果引用计数变为 0，对象就会被释放。以下是一些示例（用真正的 Objective-C 编写，以便你了解其语法——事实证明这很重要）。

```objectivec
NSString *string = [[NSString alloc] initWithCString: "Hello World"];
[string retain];
[string release];
[string release];
```

阅读这段代码，你应该理解两点。首先，消息（阅读：方法调用）是在方括号内“发送”的。同样重要的是，它们采用 Smalltalk 风格编写。方法名与对象之间用空格分隔。参数总是以关键字风格传递。并且与 Smalltalk 一样，关键字是方法名的一部分。考虑以下方法调用：

```objectivec
[mutable_array insertObject: an_object atIndex: 7]
```

它的名称是 `insertObject:atIndex:`。这与 Ruby 非常不同，尽管两种方法各有优点。而这种差异会在两种语言交互时引起一些麻烦。

现在，请留意 `alloc` 和 `init` 的模式。你会在 Cocoa 代码中反复看到它。在 Ruby 中，类方法 `new` 会自动为你调用 `initialize`。在 Cocoa 中，这是一个两步过程。这样做的一个好处是，一个类可以提供多个初始化器。

## 从 Ruby 调用 Objective-C

之前的字符串示例使用了一个初始化器，它接受一个 C 风格字符串并用它来初始化新分配的 `NSString`。它只有一个关键字参数。你如何在 Ruby 中编写上述代码？

```ruby
NSString.alloc.initWithString("foo")
```

虽然不完全相同（因为你手头没有 C 风格字符串），但你可以看到相似之处。而无参数方法也很直接，正如你从之前对 `alloc` 的调用中所看到的那样。

复杂的是多参数方法。幸运的是，RubyCocoa 提供了几种不同的方式来调用这些方法。这些方法中的某一种一定会与你的风格产生共鸣。

以 `insertObject:atIndex:` 为例，考虑以下 Ruby 代码。

```ruby
mutable_array.insertObject_atIndex_(an_object, 7)
mutable_array.insertObject_atIndex(an_object, 7)
mutable_array.insertObject(an_object, :atIndex, 7)
```

这三种方法都做同样的事情。第一种约定将冒号（`:`）替换为下划线（`_`）。这条规则简单且一致。但是，这太丑了！

**注意** PyObjC，即 Python 到 Objective-C 的桥梁，只提供这种格式的方法名。他们认为名称的怪异值得换取一致性。很难说我们 Ruby 开发者是否应该效仿他们的做法。

第二个示例将是本章首选的方法。它只是省略了任何结尾的下划线。这有助于提高可读性，虽然它可能潜在地妨碍方法分派（考虑同一名称的无参数方法和单参数方法），但这些情况极其罕见，并且可以通过检查参数来解决。

最后一个示例在风格上最接近 Objective-C。它使用 Ruby 符号来模仿 Objective-C 语法。这种语法可读性很好，但将在 RubyCocoa 1.0 中弃用，因此应该避免使用。

在你自己的对象中，对于继承自 Ruby 对象的对象上的方法，你将使用 Ruby 风格的命名；但对于继承自 Objective-C 对象的对象上的方法，你将使用 Objective-C 方法名（但使用前面提到的约定进行转换）。

## 应用程序和窗口

说完这些，让我们回到 Hello World 示例。

```ruby
require 'osx/cocoa'

app = OSX::NSApplication.sharedApplication

window = OSX::NSWindow.alloc.initWithContentRect_styleMask_backing_defer([0, 0, 
500, 500], OSX::NSTitledWindowMask + OSX::NSClosableWindowMask, 
OSX::NSBackingStoreBuffered, true)

window.setTitleWithRepresentedFilename('Hello')
window.makeKeyAndOrderFront(nil)

OSX.NSApp.run
```

911Xch06.qxd 10/31/07 2:59 PM 第 158 页

**158**



现在，对 `OSX::NSWindow` 的调用应该更易理解了。首先分配一个新窗口，然后通过复杂的 `initWithContentRect:styleMask:backing:defer:` 方法对其进行初始化。暂且将这个方法的细节搁置，我们继续向下看。接下来的方法调用设置了窗口标题（将“Hello”放入 “Hello World” 中）。其后的方法调用确保了该窗口作为应用程序的关键窗口出现。最后一行值得一提。这一行启动了应用程序的 Cocoa 部分（该部分负责处理事件循环等）。

请注意，这里的 `NSApp` 并非一个常量，而实际上是一个方法调用。`NSApp` 返回当前的应用程序。你也可以运行以下代码，并复用之前对应用程序对象的引用。

`app.run`

这样做同样有效，但 `OSX.NSApp.run` 的妙处在于它可以从任何位置调用。

好了，回到窗口初始化器。`styleMask` 并不复杂，它是一组简单的常量，用于标识窗口可以具有的不同特性。将你需要的常量相加后传入即可。`backing` 是另一个参数，定义了窗口的缓冲方式；而将 `defer` 参数设置为 `true` 仅决定窗口首次绘制的时间，可以忽略。

但别忘了第一个参数 `ContentRect`。Cocoa 包含一个名为 `NSRect` 的 C 结构体，它定义了 x 和 y 坐标以及宽度和高度。RubyCocoa 允许你使用 `NSRect` 类，或者简单地使用一个包含四个元素的数组。以下是使用 `NSRect` 类版本的方法：

`window_rect = OSX::NSRect.new(0, 0, 500, 500)`

好了，示例就到此为止。让我们深入探讨回合制策略游戏的前端。

## 构建回合制策略游戏

你将重用在上一章构建的引擎，因此无需担心游戏逻辑。你只需要实现最后一章讨论的用户界面方法。你需要提供一个 `draw` 方法、一个 `message` 方法，以及做出选择的能力。但不再需要丑陋的文本客户端。这是你实现美观界面的机会。

## 使用 Cocoa 构建玩家

让我们从将“Hello World”示例重构为一个能打开窗口的 `CocoaPlayer` 类开始。你需要加载上一章的 `tbs.rb` 文件。我提供了一个稍作修改的版本，其中所有设置代码都在一个名为 `run_dino` 的方法内。此方法执行所有相同的设置，包括创建新游戏，只不过它不使用人类玩家，而是使用作为参数传入的玩家。在最后，它返回新创建的游戏对象。

这个方法使得加载和配置游戏变得容易，同时避免了立即开始游戏。你应该能够自己完成这个重构，或者直接从本章的源代码包中获取修改后的版本。`CocoaPlayer` 类将是该项目 `BasePlayer` 类的子类。

```
require 'tbs'
require 'osx/cocoa'

class CocoaPlayer < BasePlayer
  DEFAULT_WIDTH = 500
  DEFAULT_HEIGHT = 500

  def initialize(name)
    super(name)
    app = OSX::NSApplication.sharedApplication
    app.setMainMenu(OSX::NSMenu.alloc.init)
    @window = OSX::NSWindow.alloc.initWithContentRect_styleMask_backing_defer([0, 0, 500, 500], OSX::NSTitledWindowMask + OSX::NSClosableWindowMask, OSX::NSBackingStoreBuffered, true)
    @window.setTitleWithRepresentedFilename('Turn Based Strategy')
    @window.makeKeyAndOrderFront(nil)
    return self
  end
end
```

在 `init` 方法的末尾返回 `self` 非常重要，因为变量通常是从初始化方法的返回结果中赋值的。你还创建了一个 `NSMenu`，尽管在很长一段时间内你都不会用到它。

为了证明你已经拥有一个玩家（即使它还不完整），你可以添加以下方法：

```
class CocoaPlayer
  def message(text)
    puts text
  end

  def draw(map)
    puts map.inspect
  end

  def do_choose(choices)
    handle_events while true
  end
end
```

这些是你需要添加到玩家类的基本方法。但我需要花点时间讨论一下 `handle_events` 方法。`do_choose` 方法应该等待人类玩家做出选择，因此考虑到代码尚未准备好处理这种情况，一直循环是一种合理的回应。但是，如果该方法只是循环，Cocoa 界面将会冻结（因为 Ruby 完全控制了主线程）。

如果能使用 Ruby 的绿色线程来解决这个问题就太好了。然后你可以将游戏引擎运行在一个单独的线程中。不幸的是，将 Ruby 线程与 RubyCocoa 结合使用可能会导致奇怪的行为，甚至偶尔崩溃。

相反，你可以采取一种有点“另类”的方式：自己分发排队中的 Cocoa 事件。这虽然是一种不好的形式，但在这种情况下非常有效。以下是 `handle_events` 的实现：

```
class CocoaPlayer
  def next_event(app)
    return app.nextEventMatchingMask_untilDate_inMode_dequeue(
      OSX::NSAnyEventMask,
      nil,
      OSX.NSDefaultRunLoopMode,
      true)
  end

  def handle_events
    app = OSX::NSApplication.sharedApplication
    while event = next_event(app)
      app.sendEvent(event)
    end
  end
end
```

有了这些代码，你应该能够将你的玩家传入游戏实例，并看到如下所示的初始欢迎消息：

```
class ApplicationGameDelegate < OSX::NSObject
  def initWithGame(game)
    init
    @game = game
    self
  end

  def applicationDidFinishLaunching(sender)
    @game.run
  end
end

human = CocoaPlayer.new("Human")
game = run_dino(human)
delegate = ApplicationGameDelegate.alloc.initWithGame(game)
OSX::NSApplication.sharedApplication.setDelegate(delegate)
OSX.NSApp.run
```

`NSApplication` 被设计成无需子类化。相反，你可以创建一个委托来为应用程序处理特定的消息。`ApplicationGameDelegate` 非常简单。当应用程序启动完成后，它就会启动游戏。你只需要运行该应用程序，一切就会开始。

当然，到目前为止，你尚未真正实现 `BasePlayer` 抽象类所期望的任何方法。

## 一种不同寻常的做法

在继续深入之前，你应该意识到，这是一种不常见的编写 Cocoa 应用程序的方式（甚至超出了自己分发事件的范畴）。首先，为了最大程度地减少本章的篇幅并专注于 Ruby，我忽略了出色的 Interface Builder 工具，而是通过编程方式构建 GUI。

同样不同寻常的是我让你运行代码的方式。Cocoa 应用程序几乎总是以应用程序包的形式分发。该包不仅包含二进制代码，还包含所需的任何库、资源和元数据。这样做的结果之一是你可以通过双击这些包来启动应用程序。它会有一个 Dock 图标，并且只允许运行一个实例。

到目前为止，你还没有做到这些（尽管在完成之前你会做到）。结果有点奇怪。正如你所见，你没有应用程序菜单或 Dock 图标。如果你在终端中按 Control-C，应用程序便会终止。总而言之，这对于 Cocoa 应用程序来说非常不自然。然而，这种方法很简单，并且使调试更容易，因为修改后无需重新构建应用程序。

好了，如何在窗口内放置内容呢？你需要使用一个称为*视图*的东西。让我们来谈谈视图、控件和单元。

## 理解视图、控件和单元

Cocoa 有时会让人困惑，而理解 `NSViews`、`NSControls` 和 `NSCells` 之间的区别并不容易。



`NSView`是一个抽象类，支持绘图和接收输入的能力。与其他 GUI 画布类类似，它允许程序员以编程方式在其表面进行绘制。窗口有一个`setContentView`方法，该方法接受一个视图并将其与窗口关联。这就是窗口内容被绘制的方式。

**提示**：抽象类是指不打算被直接实例化和使用的类，而是为了代码复用目的而被继承。因此当你继承`NSView`时，你可以免费获得其所有图形管理代码，但你仍需要告诉它绘制什么。

视图对象非常有用，但你未必想用它们来实现用户界面库的每个部分。由于它们非常复杂，因此是昂贵的对象（在内存和 CPU 使用方面）。因此，Cocoa 在设计时引入了*控件*和*单元*的概念。`NSControl`是`NSView`的子类（尽管它也是抽象的，不经过进一步子类化就无法直接使用）。它的主要新增功能是与单元交互所需的逻辑。单元不是视图。它们不像视图那样管理画布，但它们知道如何在视图上绘制自己。

因此，`NSButtonControl`是`NSControl`的子类，而`NSButtonCell`是`NSCell`的子类。每当你创建一个`NSButton`时，你也会获得一个`NSButtonCell`（参见图 6-2）。

这就引出了一个问题：如果对于界面中的每个元素，你同时拥有一个`NSControl`（它是`NSView`的子类，包含其所有开销）和一个`NSCell`，这有什么帮助呢？

一如既往，节省出现在批量使用时。想象一下一排按钮。它们真的都需要自己的画布吗？或者它们可以共享一个视图？再或者，设想一下像 Finder 中那样的文件列表。如果你能共享同一个视图，那里会有很多潜在的节省空间。有几个专门用于此目的的控件类。最常见的大概是`NSMatrix`，稍后当我使用它和一些`NSButtonCell`子类来构建一个用于选择的按钮栏时，我会进一步讨论。

但首先，让我们让消息显示在窗口中，而不是打印在命令行上。

![](img/index-185_1.jpg)

*图 6-2. 控件和单元*

**添加视图**

可以使用以下代码创建一个新的`CocoaPlayer`：

```ruby
human = CocoaPlayer.new("Human")

OSX.NSApp.run
```

注意，你没有在`CocoaPlayer`内部启动`NSApplication`，而是等到它创建之后才启动。这是一种更灵活的方法，因为你可以先初始化多个 Cocoa 对象，然后再启动应用程序。

让我们也将`NSWindow`的创建移到一个单独的方法中，以使`initialize`方法更易读。

```ruby
class CocoaPlayer < BasePlayer

  DEFAULT_WIDTH = 500
  DEFAULT_HEIGHT = 500

  def initialize(name)
    super(name)
    app = OSX::NSApplication.sharedApplication
    app.setMainMenu(OSX::NSMenu.alloc.init)
    @window = create_window
    return self
  end

  def create_window(view=nil)
    window = OSX::NSWindow.alloc.initWithContentRect_styleMask_backing_defer(
      [0, 0, DEFAULT_WIDTH, DEFAULT_HEIGHT],
      OSX::NSTitledWindowMask + OSX::NSClosableWindowMask,
      OSX::NSBackingStoreBuffered,
      true)
    window.setTitleWithRepresentedFilename('Turn Based Strategy')
    window.makeKeyAndOrderFront(nil)
    window.setContentView(view)
    return window
  end

end
```

你添加了一个默认为`nil`的`view`参数，然后将窗口的内容视图设置为该参数。从目前来看，这段代码应该产生与之前相同的结果。

但现在让我们添加一个视图。我们称之为`TBSView`。

```ruby
class TBSView < OSX::NSView

  def drawRect(rect)
    color = OSX::NSColor.colorWithDeviceRed_green_blue_alpha(0.0, 1.0, 0.0, 1.0)
    color.set
    OSX::NSBezierPath.fillRect(rect)
  end

end
```



## 显示消息

你不会显式地调用 `drawRect`，但每当窗口系统需要重绘时，它会自动为你调用 `drawRect`。如果你希望视图重绘，可以调用 `setNeedsDisplay(true)`，系统会在最早方便的时机进行重绘。

在 `drawRect` 方法内部，你需要创建一个 `NSColor` 的实例。你需要传入介于 0 和 1 之间的数值，分别对应红色、绿色、蓝色以及透明度级别。但当你将绿色设为 1，同时将红色和蓝色设为 0 时，最终你会得到一个全绿色的视图（见图 6-3）。

此外，将 alpha 值设为 1.0 后，这个示例将完全不透明。

那么，让我们稍微修改一下 `CocoaPlayer` 的 `initialize` 方法。

![](img/index-187_1.jpg)

**图 6-3.** *一个简单的绿色视图*

我们暂且假设图 6-3 中显示的是球场的草地，然后继续优化一些玩家方法。

## 显示消息

你将使用简单的 `NSTextView`，它是一种视图类型。下面是一个 `create_messages` 方法，用于构建消息框：

```ruby
class CocoaPlayer
  def create_messages(y, width)
    position = OSX::NSRect.new(0, y, width, MESSAGE_HEIGHT)
    messages = OSX::NSTextView.alloc.initWithFrame(position)
    return messages
  end
end
```

它被定位在窗口的顶部。你不需要把它设得太高，因为它只需要容纳几行文本。然后，你将把它作为子视图添加到 `TBSView` 中。

`initialize` 方法现在看起来应该是这样的：

```ruby
class CocoaPlayer
  MESSAGE_HEIGHT = 30

  def initialize(name)
    super(name)
    app = OSX::NSApplication.sharedApplication
    app.setMainMenu(OSX::NSMenu.alloc.init)
    @view = TBSView.alloc.init
    @window = create_window(@view)
    messages_y = @view.frame.height - MESSAGE_HEIGHT
    @messages = create_messages(messages_y, @view.frame.width)
    @view.addSubview(@messages)
    return self
  end
end
```

不过，消息框的整个目的是发送消息，所以让我们更新 `message` 方法。你可以在图 6-4 中看到结果。

```ruby
class CocoaPlayer
  def message(text)
    @messages.setString(text)
  end
end
```

![](img/index-189_1.jpg)

**图 6-4.** *新添加的消息框*

## 创建一行 `NSButtonCells`

第一步是创建一个 `create_button_bar` 方法，就像 `create_window` 方法一样。现在，你将创建一个标签和一个按钮，并将它们放入 2 × 1 的矩阵中。

```ruby
class CocoaPlayer
  def create_button_bar(x, y, width)
    label = OSX::NSTextFieldCell.alloc.init
    label.setStringValue("Actions:")
    button = OSX::NSButtonCell.alloc.init
    button.setTitle("Test")
    button.setBezelStyle(OSX::NSRoundedBezelStyle)
    height = button.cellSize.height
    matrix = OSX::NSMatrix.alloc.initWithFrame([x, y, width, height])
    matrix.renewRows_columns(1, 2)
    matrix.putCell_atRow_column(label, 0, 0)
    matrix.putCell_atRow_column(button, 0, 1)
    matrix.setCellSize(button.cellSize)
    return matrix
  end
end
```

标签和按钮无需解释，只需指出 `OSX::NSRoundedBezelStyle` 是 Cocoa 按钮的默认样式。如果不设置边框样式，你会得到一个平淡的灰色按钮，类似于微软 Windows 的风格。

矩阵则很有意思。你传入了 `x` 和 `y` 坐标以及一个 `width`。（毕竟，按钮栏不应该超出窗口！）然而，你等到 `create_button_bar` 方法内部才计算高度。你将基于按钮的高度来确定高度，以确保它能够适配。



# 同样需要注意的是，`NSMatrix` 采用行主序排列，这意味着第一个索引代表垂直位置，第二个索引代表水平位置。最后，将矩阵设置为使用按钮的尺寸作为其单元格大小。稍后你需要做一些工作来找出工具栏中尺寸最大的按钮，但目前这样就足够了。

对 `initialize` 方法稍作修改后，按钮工具栏就能正常运行了。

```ruby
class CocoaPlayer

  def initialize

  . . .

  @view = TBSView.alloc.init

  @window = create_window(@view)

  messages_y = @view.frame.height - MESSAGE_HEIGHT

  @messages = create_messages(messages_y, @view.frame.width)

  @view.addSubview(@messages)

  @bar = create_button_bar(0, 0, DEFAULT_WIDTH)

  @view.addSubview(@bar)

  return self

  end

end
```

将其作为子视图添加到主视图中，会使它绘制在主视图内部。将其放置在左下角（见图 6-5）。尝试点击该按钮。看看它是如何工作的，尽管它目前什么也不做？好了，是时候让事情变得更面向对象一些了。

![图 6-5](img/index-191_1.jpg)

---

## 选择栏

由于按钮工具栏的行为与标准 `NSMatrix` 会有很大不同，因此创建一个子类来精确实现你想要的功能是合理的。既然你要向用户呈现选择项，为什么不叫它 `ChoiceBar` 呢？`ChoiceBar` 将支持以下操作：`clear`、`add` 和 `setup`。清除 `ChoiceBar` 会移除所有按钮（在用户做出选择后使用）。`add` 方法会向 `ChoiceBar` 追加一个带有标签和回调函数的按钮。而 `setup` 则是告知 `ChoiceBar` 你已经添加完按钮，需要它进行适当的尺寸调整。

以下是 `ChoiceBar` 类的骨架。（通过限制最大选择数量，你可以在设置时使用 `renewRows_columns` 方法告知它有多少个选项，并避免在运行时进行修改的复杂性。）

```ruby
class ChoiceBar < OSX::NSMatrix

  MAX = 5

  def initAt(point)
    initWithFrame(OSX::NSRect.new(point.x, point.y, 1, 1))
    renewRows_columns(1, MAX)
    clear
    self
  end

  def clear
    @buttons = []
    setup
  end

  def add(label, &callback)
    button = OSX::NSButtonCell.alloc.init
    button.setTitle(label)
    button.setBezelStyle(OSX::NSRoundedBezelStyle)
    button.setRepresentedObject(callback)
    button.setTarget(self)
    button.setAction(:clicked)
    @buttons.push(button)
  end

  def clicked(me)
    callback = selectedCell.representedObject
    callback.call unless callback.nil?
  end

end
```

`initAt` 方法使用指定的坐标和 1x1 的尺寸调用父类的初始化器。然后你可以调用 `clear`，它总是将按钮列表重置为空，这是一个完美的初始状态。接着它会调用 `setup` 来适当地调整大小。稍后我会详细讨论这一点。

`add` 方法也并不复杂。它创建按钮，将回调函数保存在 `NSButtonCell` 专用的 `representedObject` 槽中，并指示该单元格向 `ChoiceBar` 发送消息。

你不需要像 `clear` 那样在 `add` 中自动调用 `setup`。这是因为你通常会一次性向 `ChoiceBar` 添加多个按钮，如果每次添加都调整大小会造成浪费。相反，只需在完成按钮添加后调用一次 `setup` 即可。

`clicked` 方法将处理按钮上的任何鼠标点击。由于传递给 `clicked` 的参数是 `ChoiceBar` 本身（而不是 `NSButtonCell`），你需要使用 `selectedCell` 方法来确定点击的是哪个单元格。

那么 `setup` 是什么样子的呢？它有点复杂。

```ruby
class ChoiceBar

  def setup
    MAX.times do |i|
      putCell_atRow_column(nil, 0, i)
    end
  end

end
```



`@buttons.each_with_index do |button, i|`

`putCell_atRow_column(button, 0, i)`

`end`

`if @buttons.size == 0`

`setFrameSize(OSX::NSSize.new(1, 1))`

`else`

`size = @buttons.sort_by{|b| b.cellSize.width }.last.cellSize`

`setFrameSize(OSX::NSSize.new(size.width * @buttons.size, size.height))`

`setCellSize(size)`

`end`

`setNeedsDisplay(true)`

`sv = superview`

`sv.setNeedsDisplay(true) unless sv.nil?`

`end`

`end`

第一行代码仅将 `NSMatrix` 子类的尺寸设置为一列多行的高度，宽度根据需要而定。接着，你将每个 `ButtonCell` 放置在 `NSMatrix` 子类的相应位置。

最后一段代码用于为 `NSMatrix` 子类设置合适的单元格和框架尺寸。如果没有按钮，可以恢复为原来的 1×1 尺寸，无需关注单元格大小。但如果有按钮，代码首先需要找出最大按钮的尺寸。然后，它将以此作为单元格尺寸，并计算框架的总大小。

要开始使用 `ChoiceBar`，你只需在 `CocoaTBS#initialize` 方法中将下面一行代码

`@bar = create_button_bar(0, 0, DEFAULT_WIDTH)`

替换为：

`@bar = ChoiceBar.alloc.initAt(OSX::NSPoint.new(0, 0))`

你也可以删除 `create_button_bar` 方法。

现在，将 `ChoiceBar` 暂时放在一边，是时候转向绘制地图的工作了。但当你准备好开始实现 `do_choose` 时，`ChoiceBar` 随时待命。

**绘制地图**

现在终于可以实现 `draw` 方法了。这将替换 `TBSView` 对象中长期存在的绿色背景。

地图是一个二维网格。由于各个位置共享通用的瓦片图像，你需要将特定位置的视觉表现与其通用类型分离。

每个位置必须有一个地形类型，可能有一个单位位于其上，也可能被高亮显示。以下是对此的一种实现尝试：

```
class Location

attr_accessor :col, :row, :terrain, :unit, :highlight, :on_click def initialize(col, row, drawer)

@col, @row, @drawer = col, row, drawer

end

def draw

@drawer.terrain(col, row, terrain) unless terrain.nil?

@drawer.unit(col, row, unit) unless unit.nil?

@drawer.highlight(col, row, highlight) unless highlight.nil?

end

def clear

@on_click = nil

@highlight = nil

end

end
```

每个 `Location` 在初始化时，会传入其列、行坐标以及一个 `Drawer` 对象。`Drawer` 对象知道如何实际绘制每个瓦片，前提是你要提供瓦片的位置以及所请求瓦片的标识符。你可以使用字符串作为标识符。

`Drawer` 是什么样的？它只负责获取正确的瓦片对象，然后在其上调用 `draw` 方法。

```
class Drawer

def initialize(terrain, units, highlights)

@terrain, @units, @highlights = terrain, units, highlights

end

def terrain(col, row, type); draw(col, row, @terrain[type]); end def unit(col, row, type); draw(col, row, @units[type]); end

def highlight(col, row, type); draw(col, row, @highlights[type]); end

def draw(col, row, tile)

tile.draw(col, row) unless tile.nil?

end

end
```

我们先使用 `NSColor` 来绘制瓦片。下面是一个极为简单的 `ColorTile`：

```
class ColorTile

attr_reader :width, :height

def initialize(width, height, r, g, b, a=1.0)

@width, @height = width, height

@color = OSX::NSColor.colorWithDeviceRed_green_blue_alpha(r, g, b, a) end

def draw(col, row)

x = col * @width

y = row * @height

area = OSX::NSRect.new(x, y, @width, @height)

@color.set

OSX::NSBezierPath.fillRect(area)

end

end
```



这段代码已经接近完工，但你触碰到了一个让 `CocoaPlayer` 失去其正交性的瓶颈。所实际使用的图像和颜色完全取决于当前运行的具体游戏。虽然你可以在创建播放器时传入瓦片列表，但随着开发的深入，自定义项的数量只会不断增加。

因此，让我们为 `CocoaPlayer` 创建一个名为 `DinoCocoaPlayer` 的子类。所有与游戏相关的代码或数据都可以放入 `DinoCocoaPlayer` 中。其中大部分数据可以轻松地存储在类常量中。但不幸的是，即便子类继承了代码，`CocoaPlayer` 中的代码也无法访问子类的常量。这固然令人头疼，不过你可以通过下面这个巧妙的小技巧来解决。请添加以下方法：

```ruby
class CocoaPlayer
  def cols; self.class.const_get(:COLS); end
  def rows; self.class.const_get(:ROWS); end
  def terrain_tiles; self.class.const_get(:TERRAIN); end
  def unit_tiles; self.class.const_get(:UNITS); end
  def highlight_tiles; self.class.const_get(:HIGHLIGHTS); end
end
```

这些方法会获取实际的播放器类，并从中请求常量。诚然，你也可以让子类实现方法来替代使用类常量，但我认为这种策略能让子类代码看起来更加清晰。经过重构并添加了瓦片地图后，`DinoCocoaPlayer` 现在看起来是这样的：

```ruby
class DinoCocoaPlayer < CocoaPlayer
  COLS = 10
  ROWS = 6
  W = 50
  H = 50

  TERRAIN = {
    'Blank' => ColorTile.new(W, H, 0.5, 0.5, 0.5),
    'Grass' => ColorTile.new(W, H, 0.0, 1.0, 0.0),
    'Water' => ColorTile.new(W, H, 0.0, 0.0, 1.0),
    'Forest' => ColorTile.new(W, H, 0.0, 0.8, 0.3),
    'Plains' => ColorTile.new(W, H, 0.8, 0.8, 0.8),
  }

  BLACK_BLOB = ColorTile.new(W, H, 0, 0, 0)

  UNITS = {
    'Captain' => BLACK_BLOB,
    'Doctor' => BLACK_BLOB,
    'Soldier' => BLACK_BLOB,
    'VRaptor' => BLACK_BLOB,
  }

  HIGHLIGHTS = {
    'Unit' => ColorTile.new(W, H, 0.8, 0.4, 0.0, 0.5),
    'Shoot' => ColorTile.new(W, H, 1.0, 0.0, 0.0, 0.5),
    'Move' => ColorTile.new(W, H, 0.1, 0.1, 1.0, 0.5),
  }
end
```

目前，界面只是用黑色块来代表各个单位。然而，为了实际存储地形和单位的位置，你需要构建一个位置网格。你可以使用上一章中的 `Matrix` 类，并将这段代码插入到 `initialize` 方法的顶部、在 Cocoa 设置之前。

看到 `Drawer` 是如何使用那些获取常量的方法了吗？随后，每个 `Location` 都会被传入这个 `Drawer`。

```ruby
class CocoaPlayer
  def initialize(name)
    super(name)
    @drawer = Drawer.new(terrain_tiles, unit_tiles, highlight_tiles)
    @grid = Matrix.new(cols, rows)
    @grid.each_position do |col, row|
      @grid[col, row] = Location.new(col, row, @drawer)
    end

    some_tile = terrain_tiles.values.first
    window_width = cols * some_tile.width
    window_height = rows * some_tile.height

    app = OSX::NSApplication.sharedApplication
    app.setMainMenu(OSX::NSMenu.alloc.init)
    @view = TBSView.alloc.initGrid(@grid)
    @window = create_window(window_width, window_height, @view)
    . . .
  end
end
```

这段代码还获取了一个随机的地形瓦片，并利用它，加上新添加的 `cols` 和 `rows` 参数，来计算窗口合适的宽度和高度。`create_window` 方法会使用这些值来设定窗口尺寸，如下所示：

```ruby
class CocoaPlayer
  def create_window(width, height, view=nil)
    position = OSX::NSRect.new(0, 0, width, height)
    window = OSX::NSWindow.alloc.initWithContentRect_styleMask_backing_defer(
      position,
      OSX::NSTitledWindowMask + OSX::NSClosableWindowMask,
      OSX::NSBackingStoreBuffered,
      true)
    . . .
  end
end
```

但你还需要编写 `drawRect`。

```ruby
class TBSView
  def initWithGrid(grid)
    init
    @grid = grid
    self
  end

  def drawRect(rect)
    @grid.all_positions.reverse.each do |x, y|
      @grid[x, y].draw
    end
  end
end
```



实现 `drawRect` 固然很好，但遗憾的是网格中的 `Location` 对象仍然为空。`CocoaPlayer` 的 `draw` 方法需要将它们填充。

```
class CocoaPlayer

def draw(map)

map.terrain.all_positions.each do |x, y|

terrain = map.terrain[x, y]

terrain_type = terrain.rep.first

@grid[x, y].terrain = terrain_type

end

map.units.all_positions.each do |x, y|

unit = map.units[x, y]

unit_type = unit.nil? ? nil : unit.rep.first

@grid[x, y].unit = unit_type

end

@view.setNeedsDisplay(true)

end

end
```

你使用每种地形类型 `rep` 的第一个元素来标记相应的绘制类型。最后，通过 `setNeedsDisplay` 通知视图尽快重新绘制。准备好测试你全新的 `CocoaPlayer` 了吗？看看图 6-6 吧！

**图 6-6.** *初次预览地图*

## 做出选择

此时用户界面可能看似卡住了，但实际上幕后发生的事情是游戏正在等待你做出行动。但到目前为止还没有办法告知玩家！是时候看看选择逻辑的代码了。

所有从 `BasePlayer` 继承的与选择相关的方法都依赖于 `do_choose` 的实现。该方法会接收一个选择对象列表以及一个代码块作为参数。必须从这些选择中选出一个，然后作为参数传入被调用的代码块中。你可能还记得，每个 `Choice` 对象都有一个 `rep` 方法，该方法以独立于平台的列表、字符串和数字形式提供有关该选择的相关信息。

需要指出的是，玩家对象无法真正与游戏设计解耦。理论上，你可以为每个操作都呈现一排按钮。这对于决定攻击还是防御来说效果很好，但点击标有“单位 3 4”的按钮来选中位于坐标 (3, 4) 的单位，这是一个糟糕的界面设计。你希望用户能够直接点击那个单位！

因此，有必要通过其他方式来呈现选择。此外，在某个决策中，你甚至不能依赖所有选择实例都使用相同的呈现方式。在回合制策略游戏中，经常会出现让玩家选择某个单位或什么都不做的情况。单位选择应该通过地图进行，但结束回合则应该通过一个“完成”按钮来实现。

每个 `Choice` 对象唯一的区别特征就是它的 `rep`。因此，你将使用 `rep` 中的第一个元素来判断如何呈现每个选择。默认情况下可以回退到按钮栏，但你应该让每种类型的选择都有自己的呈现方式。

```
class CocoaPlayer

def do_choose(choices)

choices.each do |choice|

choice_rep = choice.rep

choice_type = choice_rep.first

ideal = "present_#{choice_type.downcase}_choice"

if respond_to?(ideal)

send(ideal, choice_rep, *choice_rep.rest)

else

present_choice(choice_rep)

end

end

start_choice

. . . # 稍后继续补充的代码

end
```

如你所见，`do_choose` 会遍历所有选择，将它们转换为各自的 `rep` 方法。然后，它会检查是否存在名为 `present_TYPE_choice` 的理想呈现方法。如果找到，则调用该方法；否则，回退到默认的 `present_choice` 方法。请注意，`Choice` 对象的完整 `rep` 以及解包后的参数都会被传入 `present_TYPE_choice` 方法中。这是为了方便起见。

调用 `make choice` 最终需要完整的 `rep`，因此保留该信息会很方便。但是，将 `rep` 的其余部分（不含类型）作为展开的参数传入，可以让你对它们进行命名并在呈现方法中轻松使用，稍后你就会看到。

别忘了前面章节中 `rest` 方法的定义：

```
module Enumerable

def rest

self[1..-1]

end

end
```

现在是时候完成 `do_choose` 方法了。之前用于分发事件的无限循环现在应修改为等待 `@choosen_rep` 被设置。



```ruby
class CocoaPlayer
```

```ruby
start_choice

  [while @choosen_rep.nil?]

    handle_events

  end

  choosen_rep = @choosen_rep

  @choosen_rep = nil

end_choice

  choices.each do |choice|

    choice_rep = choice.rep

    return yield choice if choice_rep == choosen_rep

  end

  raise "Somehow a bad choice was selected"

end

end
```

调用 `start_choice` 会触发在做出选择前需要运行的任何代码（你将用它来设置和调整按钮栏的尺寸）。`end_choice` 代码则执行任何需要完成的清理工作（你将用它来清除按钮栏、高亮方块以及已注册的选择回调）。夹在这两个方法调用之间的，就是核心逻辑。

一旦设置了 `@choosen_rep`，它会将该选择从实例变量复制到一个临时变量中，然后重置实例变量。这为方法再次被调用做好了准备。

接下来，该方法需要使用这个 rep（表示符）来找出它来自哪个 `Choice` 对象，然后最终用选中的 `Choice` 对象来调用所提供的块。如果 somehow（由于某种原因）在该组选项中找不到这个 rep，你将抛出一个字符串异常（因为这将是一个非常反常的情况，而且没有理由去捕获这个异常）。

以下是相关的方法：

```ruby
class CocoaPlayer

  def make_choice(choosen_rep)
    @choosen_rep = choosen_rep
  end

  def start_choice
    @bar.setup
  end

  def end_choice
    @bar.clear
    @grid.all_positions.each do |col, row|
      @grid[col, row].clear
    end
  end

  def present_choice(rep)
    @bar.add(rep.join(" ")) { make_choice(rep) }
  end

end
```

`make_choice` 方法只是设置 `@choosen_rep` 的一个更友好的界面。`start_choice` 和 `end_choice` 方法分别负责初始化和清理。通用的 `present_choice` 方法则简单地使用按钮栏结合 `make_choice`。尽管如此，有了这段代码，你现在实际上应该能够运行这个游戏了！你可以在图 6-7 中看到呈现出的选项。

![图 6-7](img/index-202_1.jpg)

## 从地图上选择单位

有了一个可运行的游戏，你就处于一个良好的起点，可以开始识别潜在的改进了。例如，能够通过点击来直接选择单位，岂不是很好？

### 高亮地图位置

你已经拥有了实现可视化单位选择所需的大部分代码。让我们先从 `CocoaPlayer` 类中定义一个便捷方法开始，该方法可用于设置 `Location` 实例的高亮属性。

```ruby
class CocoaPlayer

  def highlight(x, y, type)
    @grid[x, y].highlight = type
  end

end
```

我们再创建三个 `present_TYPE_choice` 方法。它们会调用 `highlight`，但暂时的实际操作选择仍会使用 `present_choice`。

```ruby
class DinoCocoaPlayer

  def present_unit_choice(rep, x, y)
    highlight(x, y, 'unit')
    present_choice(rep)
  end

  def present_move_choice(rep, x, y)
    highlight(x, y, 'Move')
    present_choice(rep)
  end

  def present_shoot_choice(rep, x, y)
    highlight(x, y, 'Shoot')
    present_choice(rep)
  end

  def present_firstaid_choice(rep, x, y)
    present_shoot_choice(rep, x, y)
  end

end
```

你可以在图 6-8 中看到高亮效果对变亮的黑色单位方块的影响。

**图 6-8.** *底部的三个黑色单位块因高亮而变亮。*
*不过，决策仍然是通过操作按钮来进行的。*

### 处理点击事件

然而，仅仅高亮方块是不够的。你需要捕捉鼠标在方块上的点击，并触发相应的回调。幸运的是，你已经将 `Location` 对象设置为支持 `on_click` 属性。通过添加一个简单的 `on_click` 方法，你就可以开始在该属性中存储有用的回调了。

```ruby
class CocoaPlayer

  def on_click(x, y, &callback)

  end
end
```



# `@grid[x, y].on_click = callback`

`end`

`end`

那么，如何接收鼠标点击通知呢？你需要在 `TBSView` 上实现 `mouseDown(event)` 方法，以接收其点击事件。但由于你希望将点击事件交回给 `CocoaPlayer`（它能够访问网格并触发正确的 `on_click` 回调），因此 `TBSView` 需要持有对 `CocoaPlayer` 的引用。修改初始化方法，传入 `CocoaPlayer` 实例。

```
class TBSView < OSX::NSView
  def initWithGrid_mouseResponder(grid, responder)
    init
    @grid = grid
    @responder = responder
    self
  end

  def mouseDown(event)
    @responder.mouseDown(event)
  end
end
```

这意味着 `CocoaPlayer` 现在像这样初始化 `TBSView`：

`@view = TBSView.alloc.initWithGrid_mouseResponder(@grid, self)`

你还需要为 `CocoaPlayer` 添加一个 `mouseDown` 方法。为了将窗口坐标转换为地图网格位置，构造函数需要修改，以保存瓦片的宽度和高度。

```
class CocoaPlayer
  def initialize(name)
    . . .
    some_tile = terrain_tiles.values.first
    @tile_width = some_tile.width
    @tile_height = some_tile.height
    . . .
  end

  def xy_to_colrow(x, y)
    col = (x / @tile_width).to_i
    row = (y / @tile_height).to_i
    return col, row
  end

  def mouseDown(event)
    click = event.locationInWindow
    col, row = xy_to_colrow(click.x, click.y)
    if col < cols && row < rows
      callback = @grid[col, row].on_click
      callback.call unless callback.nil?
    end
  end
end
```

为了计算被点击的列和行，你不仅需要将点击位置的 `x` 和 `y` 分别除以宽度和高度，还需要将结果值转换为整数，以便用作索引。由于视图从窗口底部开始（选择栏悬浮在其上方），只要确保点击位置不超过最大列和行（例如，用户点击消息框中的某个位置），计算就能完美运作。

你的 `present_TYPE_choice` 方法现在应类似于以下代码。结果如图 6-9 所示。

```
class DinoCocoaPlayer
  def present_unit_choice(rep, x, y)
    highlight(x, y, 'Unit')
    on_click(x, y) { make_choice(rep) }
  end

  def present_move_choice(rep, x, y)
    highlight(x, y, 'Move')
    on_click(x, y) { make_choice(rep) }
  end

  def present_shoot_choice(rep, x, y)
    highlight(x, y, 'Shoot')
    on_click(x, y) { make_choice(rep) }
  end
end
```

![](img/index-206_1.jpg)

**图 6-9.** *现在你可以直接点击单位，因此除了“完成”按钮外，无需任何按钮选项。*

## 使用图像瓦片

你已经拥有一个可玩的策略游戏了。只有一个问题：它太丑了！如果你是一个真正的游戏制作团队的成员，美术师们会源源不断地输出顶级瓦片集。

但由于你没有这个条件，你需要四处搜集资源，即使这意味着瓦片集与游戏风格并不完全匹配。

### PlanetCute 来救场

你将使用 Danc 免费提供的 PlanetCute 瓦片集。Danc 发布这个瓦片集是为了帮助开发者更轻松地制作游戏原型。本游戏原本打算走“恐龙西部”风格，而这是更偏向“Q 版太空”的外观——但乞丐哪能挑三拣四。

> **注意** PlanetCute 瓦片集可在 [www.lostgarden.com/2007/05/dancs-miraculously-flexible-game.html](http://www.lostgarden.com/2007/05/dancs-miraculously-flexible-game.html) 下载。

该瓦片集由使用 Alpha 透明度的 PNG 图像组成。幸运的是，Cocoa 的 `NSImage` 可以毫无问题地处理它们。这些瓦片的一个奇特之处（实际上是一个优点）在于，它们描绘的是三维立体块。这使得它们非常适合原型制作。



# 因为你可以构建复杂的多层环境。虽然你不会那样使用它们，但无论怎样，这些瓦片看起来都令人惊叹。不过遗憾的是，这意味着每个瓦片实际上比它填充的方格要大。

没错。一个单位所站立的瓦片部分大约要到 26 像素左右才开始。这有两个重要的影响。首先，鼠标点击到网格坐标的转换代码需要调整。我稍后会在“修复怪异之处”部分讨论这一点。另外，瓦片的绘制顺序突然变得重要起来。由于瓦片会向下延伸，如果先绘制“前方”的瓦片，后方瓦片的悬垂部分会部分绘制在它们之上。因此，你也需要以相反的顺序进行绘制。

## 从颜色切换到图像

你最终会解决新瓦片尺寸带来的挑战，但让我们先开始编写一个 `ImageTile` 类来替代 `ColorTile`。

```ruby
class ImageTile
  attr_reader :image, :height, :width

  def initialize(filename)
    @filename = filename
    @image = OSX::NSImage.alloc.initByReferencingFile(filename)
    @width = @image.size.width
    @height = @image.size.height
  end

  def source
    OSX::NSRect.new(0, 0, @width, @height)
  end

  def destination(col, row)
    OSX::NSRect.new(col * @width, row * @height, @width, @height)
  end

  def draw(col, row)
    image.drawInRect_fromRect_operation_fraction(destination(col, row), source,
      OSX::NSCompositeSourceAtop, 1.0)
  end
end
```

你可以使用 `NSImage` 来加载实际图像。`height` 和 `width` 由图像本身的高度和宽度派生而来。你需要负责确保所有图像具有相同的尺寸。`source` 和 `destination` 方法只是用于计算绘制方法参数的便捷方法。`source` 是整个图像，而 `destination` 是 `TBSView` 中的相应坐标。

## 向 DinoCocoaPlayer 添加基于图像的瓦片集

以下是使用惊艳的 PlanetCute 艺术资源调整后的 `DinoCocoaPlayer` 类。

```ruby
class DinoCocoaPlayer
  TERRAIN = {
    'Grass'  => ImageTile.new('PlanetCute/Grass Block.png'),
    'Water'  => ImageTile.new('PlanetCute/Water Block.png'),
    'Forest' => ImageTile.new('PlanetCute/???.png'),
    'Plains' => ImageTile.new('PlanetCute/Stone Block.png'),
  }

  UNITS = {
    'Captain' => ImageTile.new('PlanetCute/Character Boy.png'),
    'Doctor'  => ImageTile.new('PlanetCute/Character Pink Girl.png'),
    'Soldier' => ImageTile.new('PlanetCute/Character Horn Girl.png'),
    'VRaptor' => ImageTile.new('PlanetCute/Enemy Bug.png'),
  }

  W = TERRAIN.values.first.width
  H = TERRAIN.values.first.height

  HIGHLIGHTS = {
    'Unit'  => ColorTile.new(W, H, 0.8, 0.4, 0.0, 0.5),
    'Shoot' => ColorTile.new(W, H, 1.0, 0.0, 0.0, 0.5),
    'Move'  => ColorTile.new(W, H, 0.1, 0.1, 1.0, 0.5),
  }
end
```

加载的大部分图像运行良好，但对于森林瓦片没有明显的图像。输入如 `???.png` 这样的无效文件名会给你一个空白图像，所以目前这样处理没问题。当然，这些角色看起来不太像牛仔，而那个虫子也不太像真实的迅猛龙（见图 6-10）。我认为这大概就是我们业余游戏开发者与专业人士的区别所在。

![图 6-10](img/index-209_1.jpg)

**图 6-10。** *使用 PlanetCute 瓦片集的 DinoWars*

## 修复怪异之处

好吧，我发现了两个问题。首先，你缺少一个森林瓦片。如果你浏览瓦片集，会发现有一个树瓦片，但它缺少背景。你可以通过一个新的瓦片类来解决这个问题。

```ruby
class MergedTile
  def initialize(*tiles)
    @tiles = tiles
  end

  def draw(col, row)
    @tiles.each{|tile| tile.draw(col, row) }
  end

  def height; @tiles.first.height; end
  def width;  @tiles.first.width;  end
end
```



# 排版后的文档

使用这个合并的瓦片类，你可以像这样实现森林瓦片：

```ruby
class DinoCocoaPlayer
  TERRAIN = {
    'Grass' => ImageTile.new('PlanetCute/Grass Block.png'),
    'Water' => ImageTile.new('PlanetCute/Water Block.png'),
    'Forest' => MergedTile.new(ImageTile.new('PlanetCute/Grass Block.png'),
                                ImageTile.new('PlanetCute/Tree Ugly.png')),
    'Plains' => ImageTile.new('PlanetCute/Stone Block.png'),
  }
end
```

森林瓦片看起来不错，如图 6-11 所示。但下一个问题更严重一些：明显存在一些间距问题。

正如我之前提到的，瓦片的图像不仅向下延伸到单位站立区域的下方，还超出了该区域（不过幸运的是，它们的背景是透明的）。你可以先从调整`ImageTile`以消除内边距开始。你需要将用于计算绘制边界的图像高度和宽度，与用于放置图像的高度和宽度解耦。你可以通过一个子类来实现这一点：

```ruby
CUTE_TERRAIN_SHORTEN_Y = 66

class CuteTile < ImageTile
  def height; @height - CUTE_TERRAIN_SHORTEN_Y; end

  def destination(col, row)
    OSX::NSRect.new(col * @width, row * height, @width, @height)
  end
end
```

然后，你需要将所有`ImageTile.new`的地形实例替换为`CuteTile.new`。

你可以在图 6-12 中看到结果。

![](img/index-211_1.jpg)
![](img/index-211_2.jpg)

**图 6-11.** *森林瓦片替换了之前空白的方格。*

**图 6-12.** *解决了地形间距问题后，地图开始看起来很棒了。*

这是向前迈出的一大步，但现在偏移问题的另一部分显现出来了。单位和高亮显示的位置过低，并且最上面一行瓦片的顶部（以及站在那里的敌人精灵）被截断了。你可以通过更多的瓦片类修改来解决这个问题（不过请注意：鼠标点击仍然期望在旧位置，这一点现在不会很明显）。

```ruby
CUTE_TILE_OFFSET_Y = 28

class CuteUnitTile < CuteTile
  def destination(col, row)
    OSX::NSRect.new(col * @width, row * height + CUTE_TILE_OFFSET_Y,
                    @width, @height)
  end
end

class CuteColorTile < ColorTile
  def draw(col, row)
    x = col * @width
    y = row * @height
    area = OSX::NSRect.new(x, y + CUTE_TILE_OFFSET_Y, @width, @height)
    @color.set
    OSX::NSBezierPath.fillRect(area)
  end
end
```

不要忘记将`ImageTile`的单位实例改为`CuteUnitTile`。同时，将你的`ColorTile`实例改为`CuteColorTile`实例。

现在是时候改变单位和半透明高亮之间的绘制顺序了（见图 6-13）。虽然之前使用不透明块时，将半透明高亮放在最顶层是有意义的，但现在使用图像后，效果不如以前好了。

改变`Location`的`draw`方法可以使画面看起来更好，如图 6-13 所示。

```ruby
class Location
  def draw
    @drawer.terrain(col, row, terrain) unless terrain.nil?
    @drawer.highlight(col, row, highlight) unless highlight.nil?
    @drawer.unit(col, row, unit) unless unit.nil?
  end
end
```

![](img/index-213_1.jpg)

**图 6-13.** *高亮现在绘制在地形之上，但在单位之下。*

剩下的就是给总窗口大小添加所需的内边距，并修复鼠标点击处理。鼠标处理很简单。请看下面的代码：

```ruby
class DinoCocoaPlayer
  def xy_to_colrow(x, y)
    col = (x / @tile_width).to_i
    row = ((y - CUTE_TILE_OFFSET_Y) / @tile_height).to_i
    return col, row
  end
end
```

添加一些额外的内边距？小菜一碟。

```ruby
class DinoCocoaPlayer
  def create_window(width, height, view=nil)
    super(width, height + CUTE_TILE_OFFSET_Y + 10, view)
  end
end
```

## 打包

既然你已经构建了一个完全从命令行运行的完整 Cocoa 应用，让我们把它打包成一个真正的 Cocoa 应用包。你将使用一个基于 Masatoshi SEKI 编写的`Hakoiri-Musume` RubyCocoa 示例的 `Makefile`。安装程序应该已经将这个项目放在了`/Developer/Examples/RubyCocoa/Hakoiri-Musume`目录下。实际上，你将使用 `Makefile`、`main.m` Objective-C 文件和 `Info.plist.tmpl` 属性列表的变体。`main.m` 必须修改以运行你的 Ruby 代码。

```objc
#import <RubyCocoa/RBRuntime.h>

int main(int argc, const char* argv[])
{
    return RBApplicationMain("cocoa.rb", argc, argv);
}
```

这个文件提供了加载 RubyCocoa 环境并运行你的代码所必需的二进制存根。它将被 `Makefile` 编译，`Makefile` 如下所示：


  
# -*-makefile-*-

`APPNAME` = `DinoWars`

`BUNDLEID` = `rubyapp.$(APPNAME)`

`RUBYSRCS` = `cocoa.rb tbs.rb`

`OBJS` = `main.o`

`LIBS` = `-lobjc -framework RubyCocoa`

`TARGET` = `$(APPNAME).app`

`CFLAGS` = `-Wall`

`SED_CMD_0` = `-e "s/%%%APPNAME%%%/$(APPNAME)/"`

`SED_CMD_1` = `-e "s/%%%BUNDLEID%%%/$(BUNDLEID)/"`

`$(TARGET)`: `$(OBJS)` `$(RUBYSRCS)`

`$(CC)` `$(OBJS)` `$(LIBS)`

`-/bin/rm -rf $(APPNAME).app`

`mkdir $(APPNAME).app`

`mkdir $(APPNAME).app/Contents`

`mkdir $(APPNAME).app/Contents/MacOS`

`mkdir $(APPNAME).app/Contents/Resources`

`mv a.out $(APPNAME).app/Contents/MacOS/$(APPNAME)`

`sed $(SED_CMD_0) $(SED_CMD_1) Info.plist.tmpl > $(APPNAME).app/Contents/Info.plist`

`echo -n "APPL????" > $(APPNAME).app/Contents/PkgInfo cp -p $(RUBYSRCS) $(APPNAME).app/Contents/Resources/`

`cp -r PlanetCute $(APPNAME).app/Contents/Resources/`

`clean:`

`-/bin/rm -rf $(APPNAME).app *.o a.out *~ core`

如你所见，`APPNAME` 被设置为 `DinoWars`，`RUBYSRCS` 包含了你的两个 Ruby 文件，此外，`PlanetCute` 瓦片被复制到了 `Resources` 目录中。除此之外，`Info.plist.tmpl` 会被填入 `APPNAME`。在模板替换之前，它看起来是这样的：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist SYSTEM "file://localhost/System/Library/DTDs/PropertyList.dtd">
<plist version="0.9">
<dict>
    <key>CFBundleExecutable</key>
    <string>%%%APPNAME%%%</string>
    <key>CFBundleIdentifier</key>
    <string>%%%BUNDLEID%%%</string>
    <key>CFBundlePackageType</key>
    <string>APPL</string>
    <key>CFBundleSignature</key>
    <string>????</string>
</dict>
</plist>
```

`Info.plist` 向 Mac OS X 描述了应用程序。

现在你已经准备好运行 Make 了！`Make` 会构建一个 `DinoWar.app` 包，你可以双击它（或者在同一目录下用 `open Dinowar.app` 启动）。但是，哦，等等！什么反应都没有！

不幸的是，你无法再使用当前工作目录来查找你的瓦片集了。这意味着你窗口的计算尺寸会变成负数。你需要对 `ImageTile` 类做一个快速的修改来解决这个问题。新的初始化方法如下代码所示，它使用了一个特殊的 Cocoa 函数来访问包内的 `Resources` 目录。这样编写可以让你在需要时继续从命令行运行，同时也能以包的形式工作。

```ruby
class ImageTile
  def initialize(filename)
    if ! File.exist?(filename)
      path = OSX::NSBundle.mainBundle.resourcePath.fileSystemRepresentation
      filename = File.join(path, filename)
    end
    @filename = filename
    @image = OSX::NSImage.alloc.initByReferencingFile(filename)
    @width = @image.size.width
    @height = @image.size.height
  end
end
```

你可能还想给应用程序添加一个菜单项，让用户可以退出！将 `CocoaPlayer` 初始化方法中读取 `app.setMainMenu(OSX::NSMenu.alloc.init)` 的那一行替换为对 `create_menu` 的调用。新的方法看起来像这样：

```ruby
class CocoaPlayer
  def create_menu
    app = OSX::NSApplication.sharedApplication
    main_menu = OSX::NSMenu.alloc.initWithTitle("MainMenu")
    app_item = main_menu.addItemWithTitle_action_keyEquivalent("Apple", nil, "")
    app_menu = OSX::NSMenu.alloc.initWithTitle("Apple")
    app_item.setSubmenu(app_menu)
    quit_item = app_menu.addItemWithTitle_action_keyEquivalent("Quit DinoWars", :terminate_, "q")
    quit_item.setTarget(app)
    app.setAppleMenu(app_menu)
    app.setMainMenu(main_menu)
  end
end
```

当你的用户能够退出时，你就创建了你的第一个 Cocoa 应用程序！

### 总结

无论是游戏还是商业应用，原生用户界面总能帮助你吸引用户。而在 Mac 上，RubyCocoa 使得原生界面对于 Ruby 来说变得简单。现在你应该已经掌握了足够的知识，可以继续开发游戏引擎或构建你自己的用户界面了。

一个很好的下一步是探索网上许多关于 RubyCocoa 的优秀资源，例如 [`rubycocoa.sourceforge.net/doc/`](http://rubycocoa.sourceforge.net/doc/) 或 [www.rubycocoa.com/](http://www.rubycocoa.com)。

这是对 RubyCocoa 一次相对非传统的审视。我避免使用一些优秀的 Cocoa 开发工具，比如 Xcode 和 Interface Builder。所以如果你有兴趣的话，还有更多东西需要学习。（你可以在 [www.cocoadev.com](http://www.cocoadev.com) 阅读更多关于 Cocoa 的一般信息。）

下次当你考虑编写一个 Ruby 应用程序时，不妨考虑为其赋予一个原生用户界面。效果可能会令人惊叹。

---

# Ruby 中的遗传算法

在第二章中，你模拟了在不同硬币系统下口袋零钱的平均重量。为了找到最佳硬币面额（针对特定的价格样本），代码对您关心的所有可能配置进行了暴力搜索。但显而易见，随着硬币集的增大，每增加一种可能的硬币，所需的时间就会呈指数级增长。

在优化问题中，这种情况屡见不鲜。尝试所有可能性仅对搜索空间极小的情况才是可行的策略。幸运的是，有多种算法和策略可用于探索庞大的解空间。许多这些算法利用了这样一个事实：好的解决方案往往与最佳解决方案相似。搜索与最佳解决方案相似的方案，可能会发现更好的方案。当然，这些策略可能会陷入局部最优解，从而错过更优的解。

这是一个微妙的平衡，但许多这些算法都会采取措施来防止这种短视行为。其中一些策略有着引人注目的名称，如*爬山法*、*模拟退火*和*蚁群优化*。

但我们将重点介绍一种自诞生以来就广受大众关注的特定策略。*遗传算法*基于观察到的生物进化过程。解决方案被随机生成，然后相互竞争。最有希望的解决方案会被保留到下一轮，它们将在那里“繁殖”以产生新的解决方案，然后这些新方案进入下一轮竞争。捕捉这种生物过程的本质使得遗传算法对初学者和专家来说都是一个引人入胜的话题。看着进化就在眼前上演，很容易让人感到敬畏。

在本章中，你将构建一个用于遗传算法的灵活系统。然后，你将回到硬币模拟，并使用遗传算法来探索该问题的一些更大变体（例如最优的 4 硬币和 5 硬币变体）。运气好的话，你会在这个过程中获得一些关于进化的有趣见解。

## 模拟进化

那么，遗传算法到底长什么样呢？首先，你需要一个初始种群。你可以将其视为有四个阶段：*初始化*、*选择*、*重组*和*终止*（尽管选择和重组阶段会执行多次）。然而，要开始，你需要能够生成一个初始种群。

你可以把种群看作是我们生态系统中的生命形式（虽然，准确地说，种群实际上是这些生命形式的遗传物质）。这引出了一个有趣的问题：这组遗传物质（基因组）在计算机内部看起来会是怎样的？



在许多生物系统中，遗传信息由脱氧核糖核酸（DNA）存储。DNA 由四种核苷酸构建，分别命名为腺嘌呤（A）、胞嘧啶（C）、鸟嘌呤（G）和胸腺嘧啶（T）。从某种角度来看，DNA 看起来很像一个四进制数。那么，为什么不用数字来表示遗传信息呢？大多数计算机以二进制（基数为二）存储数字，但二进制和四进制系统之间并无根本差异（仅存在简单的实际差异）。

基于此，遗传算法包含四个主要阶段。在**初始化**阶段，基因组群体通常随机生成，但也有可能智能地选择初始群体。不过请注意，如果你试图这样预设系统，可能会因为将初始群体集中于错误特征而排除最优解。由于你将使用数字表示遗传信息，Ruby 的内置随机数生成功能足以构建初始群体。

接下来是**选择**阶段。从某些方面看，此步骤模拟了现实生态系统中的自然选择过程。适应度的定义并非简单地为存活的基因组贴上标签，而是以寻找最优解为目标进行调整。选择随后基于该度量标准发生。在繁殖发生之前，劣质解将从群体中移除。这可以全局进行，但更好的做法是让随机性发挥一定作用。修剪所有不成功的解可能会妨碍后续发现最优解。

接着，在**重组**阶段，从选择后的幸存者中产生新群体。就像生物的有性生殖一样，遗传算法的重组阶段通过结合两个亲本的遗传物质来产生子代。这种合并双方基因组部分区域的过程称为**交叉**，它至关重要。交叉是一种机制，允许两个亲本产生一个兼具两者优势的子代。当然，并非所有交叉都能产生更优解。

幸运的是，下一轮选择将以概率方式淘汰这些不太成功的后代。在重组过程中，通常也会模拟**突变**（遗传物质的随机改变）。突变引入了变异元素（正如生物系统一样），有助于产生全新的解。

```
911Xch07.qxd 10/29/07 3:26 PM Page 199

C H A P T E R 7 ■ G E N E T I C A L G O R I T H M S I N R U B Y

**199**
```

这一系列步骤可以无限重复，因此你需要施加一个**终止**条件。在许多情况下，你会在达到所需迭代次数后停止算法。但如果你了解问题空间，可以持续运行，直到找到你认为可接受的解。在硬币示例中，你可以运行一小时并保留最佳结果，或者持续搜索，直到代码找到优于先前最佳努力的解（或完成对搜索空间的探索且未能找到）。

### 实现算法

首先，你将从实现算法本身开始，将其封装在`GeneticAlgorithm`类中。将`GeneticAlgorithm`类视为一个生态系统可能会有所帮助，它也描述了遗传物质的存在规则。

该算法最重要的两个参数（除了基因组本身的细节外）可能是群体大小（每轮竞争的基因组数量）和选择大小（每轮存活的基因组数量）。

`initialize`方法代表了算法的初始化阶段。

```ruby
class GeneticAlgorithm

  attr_reader :population

  def initialize(population_size, selection_size)
    @population = (0...population_size).map{|i| yield i }
    @selection_size = selection_size
  end

end
```

注意每个基因组是如何通过提供给`initialize`方法的块来创建的。

选择大小将供后续使用。你需要一些辅助方法来实现算法的迭代，那么我们先定义它们。

```ruby
class GeneticAlgorithm

  def fittest(n=@selection_size)
    @population.sort_by{|member| member.fitness }[-n..-1]
  end

end

module Enumerable

  def random
    self[rand(size)]
  end

end
```

```
911Xch07.qxd 10/29/07 3:26 PM Page 200

**200**

C H A P T E R 7 ■ G E N E T I C A L G O R I T H M S I N R U B Y
```

名为`fittest`的方法使用每个基因组上的`fitness`方法以及之前指定的选择大小，选择群体中适应度最高的`n`个成员。如果未指定数字`n`，则默认使用`@selection_size`。

第二个辅助方法名为`random`。通过在`Enumerable`模块中定义它，所有混入了`Enumerable`的集合将自动获得`random`方法。`random`方法使用来自`Kernel`方法（函数）集的`rand`方法，生成一个介于 0 和集合元素数量之间的随机索引，然后返回该位置的元素。示例如下：

```ruby
[1, 2, 3].random ➤ 3
[1, 2, 3].random ➤ 2
```

但是，实际的算法迭代是如何工作的呢？

### 运行迭代

在选择阶段的每一步中，算法使用你的辅助方法选择一组包含群体中最适应成员的个体。然后，在重组阶段，它通过重复随机选择幸存者并要求它们使用某种形式的交叉进行繁殖，将群体重建至原始大小。繁殖的具体细节由幸存者决定，但它会传入所有幸存者的列表（包括它自身！），以便你可以实现任何你选择的遗传产物。这实际上意味着繁殖可以涉及两个以上的基因组，尽管在本章中你将坚持使用最简单的交叉模型。

将`GeneticAlgorithm`类对基因组繁殖细节的了解限制起来，意味着如果你改变基因组的底层表示（你将在下一节探讨的主题），则无需修改该类的代码。

我将把这个方法称为`step`，因为它通过运行选择和重组阶段，使算法向前推进一轮。

```ruby
class GeneticAlgorithm

  def step
    survivors = fittest
    @population = (0...@population.size).map do |i|
      parent = survivors.random
      parent.reproduce(survivors)
    end
  end

end
```

就是这样。为了方便，你将添加一个`run`方法，它接受要运行的迭代次数，然后返回最终群体中适应度最高的成员。像这样运行固定次数的迭代是终止阶段最简单的条件形式，但也可以使用基于群体质量的更复杂启发式方法。

```ruby
class GeneticAlgorithm

  def run(steps)
    steps.times { step }
    return fittest(1).first
  end

end
```

剩下的就是需要一个简单的基因组来运行算法，然后你就可以测试它了。之后，你将弄清楚运行一个真实示例需要什么，最后让你的硬币问题运行起来。

### 作为基因组需要什么？

回顾之前的代码，对基因组的要求非常少。每个基因组必须有一个`fitness`方法，该方法返回一个可比较的值，以便对它们进行排序。它们还需要一个`reproduce`方法，该方法接受一个群体成员列表并返回一个新成员。

在深入设计编码和繁殖算法的全部复杂性之前，让我们尝试设计一个最简单的基因组来测试算法。这个类仅用于测试`GeneticAlgorithm`类。



# 遗传算法在 Ruby 中的实现

`fitness`方法应该根据基因组的遗传物质来计算其值。在硬币问题中，您需要运行模拟，`fitness`将是您的客户需要携带的平均硬币数量（实际上是硬币数量的倒数，因为您选择较大的数值，但希望最小化硬币数量）。

不过，为了在这里测试算法，基因组将直接返回您用于编码遗传信息的数值。这会导致遗传算法选择编码为最大二进制数的基因组（即在最高有效位中具有`1`而不是`0`的基因组）。

```ruby
class DummyGenome
  attr_reader :fitness

  def initialize(information)
    @fitness = information
  end

  def reproduce(mates)
    return self
  end
end
```

`reproduce`方法也被简化了。它返回调用它的实例的引用。这让您可以在不实现组合父基因组机制（交叉）的情况下测试算法。这些简化让您可以测试`GeneticAlgorithm`类。

```ruby
ga = GeneticAlgorithm.new(10, 4) { DummyGenome.new(rand(8)) }
ga.run(10) # => 6
```

您创建了一个包含十个`DummyGenome`实例的种群，每次迭代将选择其中四个。您将在初始种群上运行十次迭代，该初始种群由分配了`0`到`7`之间任意`fitness`值的`DummyGenome`实例组成。

最终结果？`6`。为什么不是`7`？请记住，您的基因组`fitness`值是任意分配的。在这种情况下，似乎初始种群中没有`7`。这让我们回到了遗传算法的问题上。为了在测试对象以外的任何东西上运行`GeneticAlgorithm`类，您需要实现一个合适的基因组。

但在您将其称为完成之前，让我们对`GeneticAlgorithm`类做一个小改进。

## 记住获胜方案

考虑初始种群具有极其适应基因组的场景。当前，连续迭代可能会丢失或破坏这个基因组。您可以通过始终记住算法迄今为止见过的最佳基因组来避免这种情况。

```ruby
class GeneticAlgorithm
  def remember_best
    current = fittest(1).first
    @best = current if @best.nil? || current.fitness > @best.fitness
  end
end
```

然后，您将此代码集成到`initialize`和`step`方法中，并确保从`run`方法返回`@best`。

```ruby
class GeneticAlgorithm
  def initialize(population_size, selection_size)
    @population = (0...population_size).map{|i| yield i }
    @selection_size = selection_size
    remember_best
  end

  def step
    survivors = fittest
    @population = (0...@population.size).map do |i|
      parent = survivors.random
      parent.reproduce(survivors)
    end
    remember_best
    return @best
  end
end

def run(steps)
  steps.times { step }
  return @best
end
```

现在，即使算法朝不好的方向运行，它也永远不会意外地使情况比初始状态更糟。当然，您当然期望您的算法产生比初始状态更好的解决方案。但这为您在选择过程中提供了一些自由度（您可以承担更大的风险，而不必担心保留好的解决方案）。这也意味着您不必过多担心交叉和变异消除您的解决方案的能力。

好了，回到思考位字段以及您可能编码问题域的方式。

## 思考编码

您可以通过几种方式实现位字符串。概念上最简单的方式可能是布尔值列表。但您将把它们编码为整数。这两种方法的工作方式类似，但将基因组编码为整数更常见。这也让您有机会探索 Ruby 整数的一些特性。

### 使用整数作为位字符串

`Integer`类已经为您提供了一些很好的特性。Ruby 整数的其中一个优点是它们已经使用标准的`[]`访问方法支持按位索引。

```ruby
5[0] # => 1
5[1] # => 0
5[2] # => 1
5[3] # => 0
```

数字`5`由以下位表示（从最高有效位到最低有效位）：`101`。在第零个索引（最右边的数字）处，您看到第一位是`1`。第二位是`0`，第三位是`1`，所有超出此范围的索引（`3`等）都是`0`。这为您提供了部分所需的功能，但您仍然需要一种方法来组合两个整数。

### 尝试交叉

是时候开始思考交叉了。请记住，交叉是两个基因组产生新基因组的过程。幸运的是，虽然交叉策略需要针对每个底层基因组表示具体实现，但它们具有通用性。因此，只要给定的问题（比如测试代码或硬币问题）可以针对基因组实现进行编码，您实现的交叉方法就能无缝工作。

由于您正在组合位，您可能会天真地尝试使用 Ruby 的按位运算。例如，按位“与”（在 Ruby 中表示为`&`）生成一个新数字，该数字仅在两个输入位均为`1`的位上具有`1`。按位“或”（在 Ruby 中表示为`|`）生成一个新数字，该数字在一个或两个输入位为`1`的位上具有`1`。当两个输入位均为`0`时，结果位为`0`。按位“异或”（在 Ruby 中表示为`^`）生成一个新数字，该数字在两个源位相同的位上为`0`，在源位不同的位上为`1`。

```ruby
0b0100 & 0b1100 == 0b0100 # => true
4 & 12 == 4 # => true
0b0101 & 0b1100 == 0b1101 # => true
5 & 12 == 13 # => true
0b0100 ^ 0b1100 == 0b1000 # => true
4 ^ 12 == 8 # => true
```

不幸的是，这些方法都有缺陷。根据它们的定义，按位“与”倾向于产生`1`更少的数字，而按位“或”倾向于产生`1`更多的数字。由于这些基因组代表了您问题域中的真实解决方案，这种偏差将是灾难性的。想象一下，如果硬币求解器遗传算法的繁殖步骤因为这种偏差而反复产生某些低适应度的基因组！

“异或”更好，因为它至少倾向于保持位比率（尽管一个数字与其自身进行按位“异或”会产生`0`，因此有可能意外收敛到全`0`的种群）。真正的问题是这些解决方案过于确定。让我们不要参考标准的按位运算，而是回到生物学中寻找灵感。例如，在有性繁殖中，一种称为*染色体交叉*的过程用于从给定父母的染色体集合中合成新的遗传组合。后代从每个父母那里获得一个这样的新基因组。

在生物学情况下，交叉是实质性的。一个基因组的某些部分实质上替换了其他基因组的相应部分，反之亦然（尽管未对齐的交叉是可能的，并且可能导致严重问题）。当然，我们的基因组不是二倍体（它们没有两套遗传物质），但这并不意味着您不能使用染色体交叉的概念来组合基因组。这个策略如此合适（并且几乎总是被使用）的原因是，算法中遗传物质被组合的阶段通常简称为交叉。

### 模拟交叉



既然你使用整数来模拟数字，很可能希望将交叉方法附加到它们身上。由于只需生成一组新的遗传物质，你其实可以将问题视作从双亲基因组中交替选择比特串，而非“交换”比特串。

首先从 `uniform_crossover` 方法开始。使用均匀交叉时，每个比特来自任意一方的概率相同。为了实现这一点，你需要知道表示给定数字需要多少比特，并且还需要一种将比特列表转换回数字的方法。

```ruby
module Enumerable

def bits_to_int

(0...size).inject(0){|total, i| total + (self[i] * 2**i) }

end

end

class Integer

def bit_size

raise "bit_size only valid for positive integers" if self < 0

to_s(2).size

end

end
```

`bits_to_int` 使用了本人最喜欢的 Ruby 技巧之一。你创建一个介于 0 和元素数量之间的 `Range` 对象，利用 `Range` 类支持 `Enumerable` 方法这一特性，将其用作索引列表。接着调用 `inject` 将这些索引转换为每个索引所对应的二进制值（假设该比特是二进制编码数字的一部分）。虽然 `inject_with_index` 方法本可以避免这种操作，但为 `Enumerable` 中的每个方法都实现一个提供索引的版本很快就会变得枯燥，而前面的例子无需任何额外操作就能正常工作。哦，不言而喻，如果对一个包含 0 或 1 之外值的列表调用 `bits_to_int`，结果是未定义的。

至于 `bit_size`，这里你在偷懒！为了找出编码一个数字需要多少比特，你使用了 `Integer#to_s` 的特性——它允许指定输出进制。然后只需统计字符数量即可。当然，这是一种缓慢且复杂的方式（例如，正如抛出的异常所示，它只适用于正整数）。

正确的做法是使用以 2 为底的对数方法。不幸的是，尽管 Matz 批准了为 Ruby 添加 `log2` 方法，但该方法尚未进入 Ruby 的发布版本（有关更多信息，请参见 [`blade.nagaokaut.ac.jp/cgi-bin/scat.rb/`](http://blade.nagaokaut.ac.jp/cgi-bin/scat.rb) ruby/ruby-talk/191465）。

你也可以用 `log` 或 `log10` 来实现，但使用 `to_s` 已经足够。请注意，我允许自己在此处使用字符串异常，因为该方法的 log2 计算方式足够复杂，不会广泛流传。

## 均匀交叉

有了这些辅助方法，以下是 `uniform_crossover` 方法。

```ruby
class Integer

def uniform_crossover(other)

max_bit_size = [self.bit_size, other.bit_size].max

decision = rand(2**max_bit_size)

crossover_when(other) {|i| decision[i] == 0 }

end

end
```

首先确定哪个整数的比特位数最大。然后生成一个随机数，其比特位数足以容纳两个整数中最大的那个。

实际交叉操作由 `crossover_when` 方法执行。

思路是：传入一个块，该块会接收当前比特的索引。如果块返回真值，你就切换当前读取比特的来源。你将继续从该来源读取比特，直到块下次返回真值为止。

```ruby
class Integer

def crossover_when(other)

max_bit_size = [self.bit_size, other.bit_size].max

one, two = self, other

result = (0...max_bit_size).inject(0) do |total, i|

one, two = two, one if yield(i)

total + (2**i * one.to_i[i])

end

return result

end

end
```

你可以利用“切换”的概念，因为每次切换的概率始终是 50%，所以最终结果与为每个比特随机选择来源并无区别。但真正以这种方式实现的原因是，这样更容易实现另一种交叉。

到目前为止，你一直在使用均匀交叉，其中每个比特都可以从任意一方随机选取。但如果是一次性从一方或另一方获取整块比特呢？

## 点交叉

点交叉在交叉过程中只切换几次来源。这使得来自先前基因组的较大块能够在后代中继续存在。这种交叉方式降低了“优良”结构在交叉过程中被彻底摧毁的可能性。

```ruby
class Integer

def point_crossover(other, n)

possible_points = (0...bit_size).to_a

points = []

n.times { points.push(possible_points.delete_at(rand(possible_points.size))) }

crossover_when(other){|i| points.include?(i) }

end

def one_point_crossover(other)

point_crossover(other, 1)

end

def two_point_crossover(other)

point_crossover(other, 2)

end

end
```

通过生成所有可能的交叉点列表来实现点交叉。然后根据需要选择相应数量的点。你以这样一种方式实现选择：确保没有点被选中超过一次（因为在选择后你会将其从列表中移除）。接着调用 `crossover_when` 方法，传入一个块——仅当给定索引是所选点之一时，该块返回真值，从而触发交叉。

由于单点和双点交叉相对常见，不妨为它们提供便捷方法。然而，尽管适当的交叉能确保优良基因组被结合以（希望）产生新基因组，但交叉无法引入所有期望的变异。考虑一个群体，其中所有基因组的第一个比特都是 0。仅靠交叉，这个比特永远无法变为 1。在成功运行真实模拟之前，你需要解决这个问题。

## 使用突变

为了促进多样性，你需要突变。*突变*（在真实生物学中随时发生）是对遗传值的随机改变。你希望继续在 `Integer` 类上嫁接方法来完成所有繁重工作。

```ruby
class Integer

def mutate(prob)

decision = rand(2**bit_size)

mutated = (0...bit_size).map{|i| decision[i] == 0 ? self[i] : self[i] ^ 1}

mutated.bits_to_int

end

end
```

考虑以下示例，它似乎能正常工作：

```ruby
5.mutate(0.25) ➤ 5

5.mutate(0.25) ➤ 1

5.mutate(0.25) ➤ 5

5.mutate(0.25) ➤ 7
```

遗憾的是，存在一个问题。`bit_size` 返回的是编码该数字所需的比特数。但这实际上并不等于你概念中的比特空间大小。例如，如果你决定基因组值使用 3 比特（因此最多可以编码到 7），你希望 `bit_size` 返回 3。但如果对像 1 这样的数字调用它，你得到的比特大小只有 1。毕竟，用 1 比特编码数字 1 毫无问题。

但如果代码认为大小只有 1，那么最高的两个比特就永远不会突变！因此，你需要开始显式地标记比特字段的长度，以便 `bit_size` 能返回预期的值。在实例级别设置这一信息会很麻烦，所以我们来看看如何创建一个带有预定义比特数的 `Integer` 子类。你实际上并不会强制限制大小；你只是用这个数字从 `bit_size` 返回正确的比特数。在这个过程中，你将遇到一些关于 `Integer` 类的诡异情况。

## 子类化 Integer

不幸的是，虽然你可以子类化 `Integer`，但结果可能并非你所预期。因为 `Integer` 是建立在“值类”`Fixnum` 之上的，所以无法构造一个新的



# 第 7 章：Ruby 中的遗传算法

`instance` 实例。对某个整数的所有引用实际上都指向同一个底层实例。在这种情况下，初始化一个“新的”Integer 是没有意义的。

```ruby
class MyInt < Integer
end

MyInt.new
```
`➤ NoMethodError: undefined method 'new' for MyInt:Class`

```ruby
MyInt.allocate
```
`➤ NoMethodError: undefined method 'allocate' for MyInt:Class`

相反，你需要使用委托模式。*委托* 是指一个对象包裹另一个对象，并将方法调用传递给被包裹的对象。这允许委托者实现自己的方法，同时也能将某些方法调用直接转发给被代理的对象。Ruby 甚至提供了一些工具来使这个过程自动化。使用 `delegate` 库及其 `DelegateClass` 可以使这个过程几乎透明（看起来几乎就像子类化一样！）。

```ruby
require 'delegate'

class BitInt < DelegateClass(Integer)
  def bit_size
    self.class::BIT_SIZE
  end
end

bi = BitInt.new(5)
bi + 4
```
`➤ 8`

```ruby
bi.bit_size
```
`➤ NameError: uninitialized constant BitInt::BIT_SIZE`

嗯，但 `bit_size` 仍然无法工作，而你需要带有大小标记的整数才能使变异操作生效！你让 `bit_size` 方法从一个类常量中读取数值，而这个常量你还没有定义。

## 子类化 `BitInt`

为了设置 `BIT_SIZE`，你需要子类化 `BitInt`。虽然继承层次较深，但这样做意味着你可以拥有多个具有不同比特大小的 `BitInt` 子类。

```ruby
class BitInt8 < BitInt
  BIT_SIZE = 8
end
```

当然，为什么不能更简单一点呢？看看这个类方法：

```ruby
class BitInt
  def self.sized(bits)
    subclass = Class.new(self)
    subclass.const_set(:BIT_SIZE, bits)
    return subclass
  end
end
```

`sized` 是一个类方法。它使用 `Class.new` 的可选参数来创建调用该方法的类的子类。然后它使用 `const_set` 方法来声明 `BIT_SIZE` 并返回该子类。现在你只需要这样写：

```ruby
BitInt8 = BitInt.sized(8)
```

与此同时，你可能还想给 `BitInt` 的初始化方法添加一些检查。

```ruby
class BitIntAbuseError; end

class BitInt
  def initialize(value)
    raise BitIntAbuseError.new("请先子类化 BitInt！") if self.class == BitInt
    raise BitIntAbuseError.new("BitInt 值必须为正数") if value < 0
    super(value)
  end
end
```

如果值为负数，或者有人试图在没有先创建子类的情况下直接实例化 `BitInt`，构造函数就会抛出异常。这个技巧让你能够封装创建新子类的过程，并保持代码的可读性。如果你为某个基因组确定了固定大小的编码，只需使用 `sized` 类方法声明一个新的子类即可。并且由于此功能是通过方法暴露的，你还可以编写代码轻松动态创建子类来表示不同大小的数据。

## 包装 `BitInt` 返回值

现在只剩下一个问题了。由于它是一个委托者，委托给 `Integer` 的方法会返回 `Integer` 值。你需要显式地将希望返回的任何结果包装在 `BitInt` 子类的实例中。这对于在繁殖过程中用于生成新基因组的任何方法（如交叉方法和新定义的 `mutate`）最为重要。

理想情况下，你只需包装 `crossover_when` 方法，因为它生成了新的实例。但如果不小心的话，这里正是委托可能给你带来麻烦的地方。因为 `crossover_when` 是在 `Integer` 类内部调用的，所以在委托者中重新定义它不会影响从 `Integer` 内部发起的调用。所以你需要包装每个单独的交叉方法以及 `mutate`。

```ruby
class BitInt
  def uniform_crossover(other); self.class.new(super(other)); end
end
```


```ruby
def one_point_crossover(other); self.class.new(super(other)); end
def two_point_crossover(other); self.class.new(super(other)); end
def point_crossover(other, n); self.class.new(super(other, n)); end
def mutate(prob); self.class.new(super(prob)); end
```

有了一个用于运行遗传算法的通用框架和一个支持基因组表示中交叉和变异的`Integer`委托，你就准备好回到第 4 章的问题了。

## 再次找零！

既然你已经有了一个有趣的问题和模拟器，让我们回到第 4 章的找零模拟。再次给出这个问题（以防你跳过了某些章节，当然，我们鼓励你这样做！）：假设价格是给定的，并且收银员给出最优找零，如果一个人聪明地支付，他最终会携带的平均硬币数量是多少？你探索了可以添加或替换现有硬币以减少该数量的可能性。

我在本章的源代码包中包含了第 4 章源代码的副本。记得模拟器是这样调用的：

```ruby
purchases = 400
coins = [1, 5, 10, 25]
price_list = IO.readlines("prices.txt").map{|price| price.to_i }
prices = Prices.new(*price_list)
sim = ChangeSimulator.new(prices, *coins)
sim.run(purchases)
```

你需要在基因组中对硬币列表进行编码，但同时还需要传递大部分参数。这种情况实际上很像`BigInt`。

你希望对`ChangeGenome`的子类进行参数化。既然你已经继承了`BitInt`，让我们将参数化封装到另一个方法中，该方法为你完成子类化。

```ruby
class ChangeGenome < BitInt
  def self.given(prices, purchases, number_of_coins, bits_per_coin)
    bits = (number_of_coins - 1) * bits_per_coin
    subclass = self.sized(bits)
    subclass.const_set(:PRICES, prices)
    subclass.const_set(:PURCHASES, purchases)
    subclass.const_set(:NUMBER_OF_COINS, number_of_coins - 1)
    subclass.const_set(:BITS_PER_COIN, bits_per_coin)
    return subclass
  end
end
```

注意它如何自动计算所需的位数：硬币数量（减去必选的 1 分硬币）乘以每枚硬币编码所需的位数。

## 选择编码方式

选择一个`bits_per_coin`的值会有些棘手。你确实想编码一个从 2 到 99 的范围，但不幸的是这不可行。使用 6 位可以得到 64 个不同的值。使用 7 位可以得到 128 个。目前，坚持使用 6 位，因为这将覆盖从 2 到 65 的硬币，这应该不会妨碍你（含有非常大的硬币的优秀系统很少见）。

你可以重用旧的`reproduce`方法。

```ruby
class ChangeGenome
  def reproduce(mates)
    mate = mates.random
    return uniform_crossover(mate).mutate(0.25)
  end

  def fitness
    sim = ChangeSimulator.new(self.class::PRICES, *denoms)
    return 1.0/sim.run(self.class::PURCHASES)
  end
end
```

但这是你的第一个真正的适应度方法。为了使用模拟器，你需要将位串转换为硬币面额列表。

> **提示** 注意你是如何用`1.0`除以模拟结果的。记住，模拟器返回的是模拟人任意时刻口袋里平均的硬币数量。如果你不取这个数字的倒数，你实际上是在求解导致口袋最重的硬币系统。

它调用了`denoms`方法，该方法从你的基因组中解包面额，并返回一个简单的有序硬币列表（包括必选的 1 分硬币）。我还定义了一些辅助方法来从相应的类中检索常量。

```ruby
class ChangeGenome
  def num
    self.class::NUMBER_OF_COINS
  end

  def bpc
    self.class::BITS_PER_COIN
  end

  def denoms
    coins = [1] + (0...num).map do |i|
      starting = i * bpc
      ending = (i + 1) * bpc
      value = unpack(starting, ending) + 2
    end
    coins.sort
  end
end
```


您计算每个硬币表示开始的索引，然后使用名为`unpack`的方法从相应比特中提取数字（标准化后从 2 开始）。`unpack`方法与您之前执行的其他比特到数字转换非常相似。

```ruby
class ChangeGenome

  def unpack(starting, ending)
    num = ending - starting
    (0...num).inject(0) do |total, i|
      total + (self[starting + i] * (2**i))
    end
  end

end
```

为方便起见，我们添加一个类方法来创建带有适当比特的随机`ChangeGenome`。

```ruby
class ChangeGenome

  def self.new_random
    bits = self::NUMBER_OF_COINS * self::BITS_PER_COIN
    return new(rand(2**bits))
  end

end
```

该方法首先计算比特数，然后创建一个新基因组。这足以运行第一次模拟，开始吧？

## 运行模拟

以下是基本代码：

```ruby
require 'change'

number = 3
purchases = 400
bpc = 6
price_list = IO.readlines("prices.txt").map{|price| price.to_i }
prices = Prices.new(*price_list)

ChangeGenomeNumber = ChangeGenome.given(prices, purchases, number, bpc)
ga = GeneticAlgorithm.new(10, 7) { ChangeGenomeNumber.new_random }

puts ga.run(20).denoms.inspect
