# 面向对象编程详解

面向对象开发者以前就听到过这种抱怨，并立即行动起来。“试试处理大量随机形状吧，”他说。

老板并非完全了解现代开发趋势，但当她发现只需复制粘贴现有类并进行一些微调，就能轻松生成许多新型形状时，她开始被说服了。她还意识到，如果一个形状可以存储为单个变量引用的对象，并且每个形状类都接受相同的方法，那么所呈现的形状类型就无关紧要了（这种特性通常被称为`多态性`）。她可以放心地在*任何*形状上调用`perimeter`或`area`方法。而过程式代码则只是一堆不同例程的混合体，开发者必须跟踪不同的形状类型才能知道运行哪些过程。`Shape`类还提供了一种方法，以便在未来需要时，为所有不同类型的形状赋予通用功能。老板知道该选哪种代码了！

“面向对象代码需要多一点设置，但在扩展代码以适应现实需求方面，它无可匹敌，”她说。

> **注意**
> 值得一提的是，在后一个三角形的例子中，提供的数据是错误的（一条边长 7.81 个单位，而底边却长 6 个单位？）。然而，面向对象编程的美妙之处在于，由于三角形是一个单一对象，因此很容易添加一个“验证”例程来检查定义对象的参数，并拒绝或重新计算不正确的参数。使用过程式代码，开发者每次想要处理基于新数据构建的三角形时，都必须手动执行各种“检查”。

面向对象编程的基本优势在于，即使设置代码时涉及更多结构，非专业人士也容易理解类和对象之间的关系，并且更容易维护和更新代码以处理现实情况。

## 面向对象基础

让我们回顾一下你在过去几章中获得的关于类和对象的基础知识。

`类`是对象的蓝图。你只有一个名为`Shape`的类，但你可以用它创建多个形状的`实例`（`Shape`对象），所有这些实例都具有由`Shape`类定义的方法和属性。

`对象`是类的`实例`。如果`Shape`是一个类，那么`x = Shape.new`会创建一个新的`Shape`实例，并使`x`引用该对象。那么你就可以说`x`是一个`Shape`对象，或者是类`Shape`的一个对象。

### 局部变量、全局变量、对象变量和类变量

在第 [2] 章中，你创建了一些类并为它们添加了方法。回顾一下，这里是一个包含两个方法的类的简单演示及其使用方法。首先，这是类本身：

```ruby
class Square
  def initialize(side_length)
    @side_length = side_length
  end
  def area
    @side_length * @side_length
  end
end
```

接下来，让我们创建一些正方形对象并使用它们的`area`方法：

```ruby
a = Square.new(10)
b = Square.new(5)
puts a.area
puts b.area
```

`Square`类中的第一个方法——我所说的“第一个”是指我们例子中的第一个方法；代码中方法的实际顺序无关紧要——是`initialize`。`initialize`是一个特殊方法，当基于该类创建新对象时会被调用。当你调用`Square.new(10)`时，`Square`类会创建自身的一个新对象实例，然后在该对象上调用`initialize`。

在本例中，`initialize`接收一个由`Square.new(10)`传入的`side_length`参数，并将数字`10`（现在由`side_length`引用）赋值给一个名为`@side_length`的变量。在这种情况下，变量名前的`@`符号非常重要。但为什么呢？要理解为什么某些变量带有特定符号前缀，需要了解变量有多种类型，例如局部变量、全局变量、对象变量和类变量。

#### 局部变量

在之前的例子中，你已经简单地创建过变量，如下所示：

```ruby
x = 10
puts x
```

在 Ruby 中，这种基本变量被称为`局部变量`。它只能在其定义的同一位置使用。如果你跳转到使用对象的方法或你自己的单独方法，变量`x`不会跟随你。它被认为在`作用域`上是局部的。也就是说，它只存在于代码的局部区域内。下面是一个演示此概念的示例：

```ruby
def basic_method
  puts x
end
x = 10
basic_method
```

这个示例定义了`x`等于`10`，然后跳转到一个名为`basic_method`的局部方法。如果你通过 irb 运行这段代码，你会得到如下错误：

```
NameError (undefined local variable or method `x' for main:Object)
```

发生的情况是，当你跳转到`basic_method`时，你不再与你创建的变量`x`处于同一个*作用域*中。因为`x`是一个局部变量，它只存在于它被定义的地方。为了避免这个问题，务必记住只在局部变量被直接使用的地方使用它们。

下面是一个例子，其中有两个同名的局部变量，但处于不同的作用域中：

```ruby
def basic_method
  x = 50
  puts x
end
x = 10
basic_method
puts x
```

这表明局部变量完全存在于它们最初的作用域内。你在主代码中将`x`设置为`10`，在方法内部又将`x`设置为`50`，但当你返回到最初的作用域时，`x`仍然是`10`。`basic_method`内部的`x`变量与该方法外部的`x`变量不是同一个变量。它们是不同的变量，各自在其作用域内互不相同。

#### 全局变量

与局部变量相反，Ruby 也可以使用`全局变量`。顾名思义，全局变量在应用程序内的任何地方都可用，包括在类或对象内部。

全局变量可能有用，但在 Ruby 中并不常用。它们与面向对象编程的理念不太契合，因为一旦你在整个应用程序中开始使用全局变量，你的代码就可能变得依赖它们。由于能够将逻辑块彼此分离是面向对象编程的一个有用特性，因此全局变量并不受欢迎。

定义全局变量时，需要在变量名前加上美元符号（`$`），如下所示：

```ruby
def basic_method
  puts $x
end
$x = 10
basic_method
```

`$x`被定义为一个全局变量，你可以在应用程序中的任何地方使用它。

> **注意**
> 用来表示全局变量和对象变量（如下一节所示）的`$`和`@`字符，技术上称为`符记`。然而，许多开发者并不知道这一点。这本书可不会吝啬给与那些能让你在鸡尾酒会上更受欢迎的知识！

#### 实例变量（或称对象变量）

局部变量作用域仅限于局部，全局变量则具有全局作用域，而`实例`变量（也称为`对象`变量）之所以得名，是因为它们的作用域在当前对象内部，并且与其关联。本节开头通过`Square`类演示了这一概念：

```ruby
class Square
  def initialize(side_length)
    @side_length = side_length
  end
  def area
    @side_length * @side_length
  end
end
```

实例变量以`@`符号为前缀。在`Square`类中，你将传递给类的`side_length`赋值给`@side_length`。作为实例变量，`@side_length`随后可被该对象内的任何其他方法访问。这正是`area`方法能够使用`@side_length`来计算该对象所代表正方形的面积的原因：

```ruby
a = Square.new(10)
b = Square.new(5)
puts a.area
puts b.area
```

尽管两种情况下计算面积的代码都是`@side_length * @side_length`，但结果却不同。这是因为`@side_length`是一个仅与当前对象或实例关联的实例变量。

> **提示**
> 如果你尚未完全理解本章开头关于`Shape`/`Square`/`Triangle`的示例，现在正是一个回顾的好时机，因为该示例使用了多个对象变量来实现其功能。

#### 类变量

最后一种主要变量类型是`类`变量。类变量的作用域位于类本身内部，而不是该类的特定对象内部。类变量以两个`@`符号（`@@`）开头，而实例变量则以单个`@`符号开头。

类变量可用于存储与某个类的所有对象相关的信息。例如，你可以使用类变量来存储迄今为止在该类中创建的对象数量，如下所示：

```ruby
class Square
  def initialize
    if defined?(@@number_of_squares)
      @@number_of_squares += 1
    else
      @@number_of_squares = 1
    end
  end
  def self.count
    @@number_of_squares
  end
end
a = Square.new
b = Square.new
puts Square.count
```

由于`@@number_of_squares`是一个类变量，每次创建新对象时它都已经被定义了（除了第一次，但这就是为什么你需要检查它是否已定义，如果未定义，则为其赋予初始值`1`）。

> **注意**
> 近年来，类变量在专业 Ruby 开发者中已逐渐失宠。Ruby 世界的潮流来来去去，但最终目的是让开发者能更顺畅地协作。由于所有类本身在 Ruby 中也是对象，为了保持简单，在类方法的上下文中直接使用对象变量已变得更加流行。

### 类方法与实例方法

在你的`Square`类中，你定义了两个方法：`initialize`和`area`。两者都是实例方法，因为它们与对象的实例相关并直接对其进行操作。代码再次如下：

```ruby
class Square
  def initialize(side_length)
    @side_length = side_length
  end
  def area
    @side_length * @side_length
  end
end
```

一旦你通过`s = Square.new(10)`创建了一个正方形，就可以使用`s.area`来获取`s`所代表正方形的面积。`area`方法在`Square`类的所有对象中都可使用，因此它被认为是一个`实例`方法。

然而，方法并不局限于只能在对象实例上使用。拥有直接作用于类本身的方法也是很有用的。在上一节中，你使用类变量来记录已创建的正方形对象数量，并且通过除`Square`对象之外的其他方式来访问`@@number_of_squares`类变量会很有用。

以下是一个类方法的简单演示：

```ruby
class Square
  def self.test_method
    puts "Hello from the Square class!"
  end
  def test_method
    puts "Hello from an instance of class Square!"
  end
end
Square.test_method
Square.new.test_method
Hello from the Square class!
Hello from an instance of class Square!
```

这个类有两个方法。第一个是类方法，第二个是实例方法，尽管它们都叫`test_method`。区别在于，类方法用`self.`表示，其中`self`代表当前类，因此`def self.test_method`将该方法定义为特定于该类的方法。然而，没有前缀的方法会自动成为实例方法。

类方法为你提供了实现前面提到的“对象计数器”的机制：

```ruby
class Square
  def initialize
    if defined?(@@number_of_squares)
      @@number_of_squares += 1
    else
      @@number_of_squares = 1
    end
  end
  def self.count
    @@number_of_squares
  end
end
```

让我们来试一下：

```ruby
a = Square.new
puts Square.count
b = Square.new
puts Square.count
c = Square.new
puts Square.count
```

请注意，获取计数时你完全不需要引用`a`、`b`或`c`。你直接使用了`Square.count`这个类方法。可以将其理解为你在要求类执行与整个类相关的事情，而不是向对象提出请求。

### 继承

面向对象编程中一个有趣的概念是`继承`，它允许你生成类和对象的层级体系。如果你将所有生物体都视为一个名为`LivingThing`的类（见图 6-1），那么在该类下，你可以有（咱们就简化一下，生物学家们！）`Plant`和`Animal`类。在`Animal`之下，可以有`Mammal`、`Fish`、`Amphibian`等等。深入到`Mammal`，你还可以继续划分出`Primate`和`Human`。一个`Human`是生物体，是`Animal`，是`Mammal`，等等，但每一层都比上一层更具体、更具针对性。这就是类继承的实际应用！同样的体系也适用于`Shape`示例，其中`Triangle`和`Square`直接继承自`Shape`。

![../images/340896_4_En_6_Chapter/340896_4_En_6_Fig1_HTML.jpg](img/340896_4_En_6_Fig1_HTML.jpg)

图 6-1

一个“生物体”层级体系的示例

继承的好处在于，层级较低的类会获得较高层级类的特性，同时还能添加自己特定的功能。基本的“所有生物体”类非常通用，你只能为它提供一个基本的“生存或死亡”方法。然而，在动物层级，你可以添加`eat`、`excrete`或`breathe`等方法。在人类层级，你将继承所有这些功能，但能够添加人类特有的方法和品质，例如`sing`、`dance`和`love`。

Ruby 的继承特性同样简单。任何类都可以继承另一个类的特性和功能，但一个类只能继承自*单个*其他类。其他一些语言支持*多重继承*，这种特性允许类从多个类继承特性，但 Ruby 不支持此功能。多重继承可能导致一些混乱的情况——例如，类之间可能形成无限循环的继承关系——而且多重继承的效果也存在争议。

让我们看看继承在代码形式中是如何工作的：

```ruby
class ParentClass
  def method1
    puts "Hello from method1 in the parent class"
  end
  def method2
    puts "Hello from method2 in the parent class"
  end
end

class ChildClass < ParentClass
  def method2
    puts "Hello from method2 in the child class"
  end
end

my_object = ChildClass.new
my_object.method1
Hello from method1 in the parent class
my_object.method2
Hello from method2 in the child class
```

首先，你创建了包含两个方法`method1`和`method2`的`ParentClass`。然后创建`ChildClass`，并使用`ChildClass < ParentClass`表示法让它继承`ParentClass`。最后，你创建了`ChildClass`的一个对象实例，并调用其`method1`和`method2`方法。

第一个结果完美地展示了继承。`ChildClass`自身没有`method1`，但由于它继承自`ParentClass`，而`ParentClass`拥有`method1`，因此它使用了该方法。

然而，在第二种情况下，`ChildClass`已经拥有`method2`方法，因此父类提供的`method2`方法被忽略。在很多情况下，这是理想的行为，因为它允许你更具体的类覆盖更通用类提供的行为。但在某些情况下，你可能希望子方法调用一个继承的方法，并对结果进行处理。

考虑一些代表不同类型人群的基本类：

```ruby
class Person
  def initialize(name)
    @name = name
  end
  def name
    @name
  end
end

class Doctor < Person
  def name
    "Dr. " + super
  end
end
```

在这个例子中，你有一个`Person`类，它实现了存储和返回人名的基本功能。`Doctor`类继承自`Person`并覆盖了`name`方法。在医生的`name`方法中，它返回一个以`Dr.`开头的字符串，后跟通常的名字。这是通过使用`super`实现的，它会沿着继承链向上查找，并调用上一级类中同名的方法。在这个例子中，你只有两层，因此`Doctor`中的`name`方法使用`super`时，会调用`Person`中的`name`方法。

以这种方式使用继承的好处是，你可以在通用类中实现通用功能，然后只在更具体的子类中实现它们所需的特定功能。这节省了大量的重复劳动，并且意味着如果你对父类进行了修改，子类也会继承这些修改。一个很好的例子是，如果你将`Person`改为接受两个参数`firstname`和`lastname`。`Doctor`类完全不需要更改就能支持这一修改。对于一个子类来说，这似乎不太重要，但当你的应用中拥有数百个不同的类时，减少重复就非常有益了！

> **注意**
> 在 Ruby 世界中，减少重复的概念通常被称为`DRY`，即“Don't Repeat Yourself”（不要重复自己）。如果你能一次性编写代码并从多个地方复用，这通常就是践行“DRY”原则的最佳方式。

## 覆盖现有方法

由于Ruby是一种动态语言，你能做的一个巧妙的事情就是覆盖现有的类和方法。例如，考虑Ruby的`String`类。如第3章所述，如果你创建一个字符串，你最终会得到一个`String`类的对象，例如：

```ruby
x = "This is a test"
puts x.class
String
```

你可以对存储在`x`中的`String`对象调用许多不同的方法：

```ruby
puts x.length
puts x.upcase

THIS IS A TEST
```

让我们通过覆盖`String`类的`length`方法来搅动一下局面：

```ruby
class String
def length

end
end
```

许多Ruby新手，甚至是有经验的开发者，起初都不相信这能行得通，但结果正如代码所示：

```ruby
puts "This is a test".length
puts "a".length
puts "A really long line of text".length

```

Ruby的一些库和扩展（插件）会覆盖核心类提供的方法，以整体扩展Ruby的功能。然而，这个演示说明了为什么始终需要谨慎行事，并清楚应用中正在发生什么。如果你依赖能够测量字符串的长度，而`length`方法被覆盖了，那么你会遇到麻烦！

你还应该注意，你可以覆盖自己的方法。实际上，通过跟随`irb`中的这些示例，你可能已经经常这样做了：

```ruby
class Dog
def talk
puts "Woof!"
end
end
my_dog = Dog.new
my_dog.talk
Woof!
class Dog
def talk
puts "Howl!"
end
end
my_dog.talk
Howl!
```

在这个例子中，你创建了一个带有简单方法的基本类，然后重新打开了该类，并动态重新定义了一个方法。重新定义的结果立即生效，`my_dog`因此开始嚎叫。

这种重新打开类并添加、重新定义方法的能力在面向对象语言中相对独特。虽然它允许你执行许多有趣的技巧（其中一些你稍后会看到实际应用），但这也可能导致相同的代码段根据你所依赖的某些类在应用中是否被更改而表现出不同的行为，正如你之前对`String`的`length`方法的重新定义所演示的那样。

注意

你可能已经在我们之前的一些示例中注意到了这种类重新打开技术的实际应用，在这些示例中，你在一个示例中创建了方法，然后在后续示例中又添加了新方法。如果是在`irb`下或同一程序中运行，重新打开一个类可以让你添加新方法或更改旧方法，而不会丢失任何内容。

## 反射与发现对象的方法

*反射* 是指计算机程序在运行和使用过程中，能够检查、分析并修改自身的过程。Ruby将反射发挥到了极致，允许你在运行自己代码的同时，改变语言本身大量功能。

在Ruby中，几乎可以查询任何对象内部定义的方法。这也是反射的一部分：

```ruby
a = "This is a test"
puts a.methods.join(' ')
unicode_normalize unicode_normalize! ascii_only? to_r unpack encode encode! unpack1 % include? * + count partition +@ -@  = > < dup itself yield_self then taint tainted? untaint untrust untrusted? trust frozen? methods singleton_methods protected_methods private_methods public_methods instance_variables instance_variable_get instance_variable_set instance_variable_defined? remove_instance_variable instance_of? kind_of? is_a? tap display class singleton_class clone public_send method public_method singleton_method define_singleton_method extend to_enum enum_for !~ nil? respond_to? object_id send __send__ ! != __id__ equal? instance_eval instance_exec
```

任何对象上的`methods`方法（当然，除非它被重写了！）都会返回该对象可用的方法数组。由于Ruby高度面向对象的结构，这通常比你自行定义的方法数量要多得多！

**注意：** 上述方法列表可能会因你所处的环境和使用的Ruby解释器而有所不同。只要你的列表*相似*，就没问题。

这些结果也揭示了一些其他的反射方法。例如，`protected_methods`、`private_methods` 和 `public_methods` 都以不同的方式揭示了封装的方法（下一节将详细介绍）。

另一个有趣的方法是 `instance_variables`。它会返回与某个实例关联的所有对象变量（与类变量相对）的名称：

```ruby
class Person
attr_accessor :name, :age
end
p = Person.new
p.name = "Fred"
p.age = 20
puts p.instance_variables
@age
@name
```

**注意：** 如果你在运行上一个示例时遇到错误，请尝试重启 *irb* 并再次运行。由于我们在之前的示例中使用了 `Person` 类，*irb* 可能仍在内存中加载着该类的定义。

现阶段，你可能还看不到这些反射方法的价值，但随着你更加熟练地掌握Ruby和面向对象编程，它们会变得更加重要。本书不会深入探讨元编程和高级反射技术，因为它们超出了入门书籍的范畴。

## 封装

封装描述了将数据和方法捆绑到作为单一单元运行的对象中的方式。封装将功能隐藏在类内部，并允许你控制外部世界如何操作对象的数据（从而维护数据与代码紧密结合的“单一单元”）。你可以扩展和更改类，而不必担心应用程序的其他元素会崩溃。

下面是一个表示人的类示例：

```ruby
class Person
def initialize(name)
set_name(name)
end
def name
@first_name + ' ' + @last_name
end
def set_name(name)
first_name, last_name = name.split(/\s+/)
set_first_name(first_name)
set_last_name(last_name)
end
def set_first_name(name)
@first_name = name
end
def set_last_name(name)
@last_name = name
end
end
```

在之前的例子中，你会用一个 `attr_accessor :name` 来编写，然后简单地将名字赋值给一个对象变量。我们的示例只是为了突出封装的概念。在实际代码中，你应该使用 `attr_accessor` 来实现相同的功能。

在这个例子中，名和姓分别存储在 `@first_name` 和 `@last_name` 这两个对象变量中。当创建一个 `Person` 对象时，名字会被拆分成两部分，并分别通过 `set_first_name` 和 `set_last_name` 赋值给正确的对象变量。这样构造的一个可能原因是，虽然你希望在应用程序中使用完整的名字，但数据库设计可能要求你将名和姓放在单独的列中。因此，你需要像前面的代码那样，通过在类代码中处理来隐藏这种差异。

**注意：** 这种方法的一个附带好处是，你可以在将数据赋值给对象变量之前对其进行检查。例如，在 `set_first_name` 和 `set_last_name` 方法中，你可以检查名字是否包含足够的字符以被视为有效名称。如果没有，你可以引发一个错误。

这段代码似乎工作正常：

```ruby
p = Person.new("Fred Bloggs")
puts p.name
Fred Bloggs
```

然而，你似乎仍然遇到一些问题：

```ruby
p = Person.new("Fred Bloggs")
p.set_last_name("Smith")
puts p.name
Fred Smith
```

哎呀！你本意是想抽象出名和姓的需求，只允许设置或获取全名。但 `set_first_name` 和 `set_last_name` 仍然是公开的，你可以从任何拥有 `Person` 对象的代码中直接使用它们。幸运的是，封装可以让你解决这个问题：

```ruby
class Person
def initialize(name)
set_name(name)
end
def name
@first_name + ' ' + @last_name
end
private
def set_name(name)
first_name, last_name = name.split(/\s+/)
set_first_name(first_name)
set_last_name(last_name)
end
def set_first_name(name)
@first_name = name
end
def set_last_name(name)
@last_name = name
end
end
```

与第一个示例相比，`Person` 类唯一的区别就是添加了关键字 `private`。`private` 告诉Ruby，从这个关键字开始，在这个类中声明的任何方法都应该是私有的。这意味着只有对象内部的代码才能访问这些私有方法，而类外部的代码则不能。例如，下面的代码将不再起作用：

```ruby
p = Person.new("Fred Bloggs")
p.set_last_name("Smith")
NoMethodError (undefined method `set_last_name' for #)
```

与 `private` 关键字相对的是 `public`。你可以在一个方法前放置 `private`，然后使用 `public` 恢复为公开方法，如下所示：

```ruby
class Person
def anyone_can_access_this
...
end
private
def this_is_private
...
end
public
def another_public_method
...
end
end
```

你也可以通过传递代表要保持私有方法的符号，将 `private` 用作命令，如下所示：

```ruby
class Person
def anyone_can_access_this; ...; end
def this_is_private; ...; end
def this_is_also_private; ...; end
def another_public_method ; ...; end
private :this_is_private, :this_is_also_private
end
```

**注意**

Ruby允许使用分号（`;`）结束代码行，并将多行代码合并到一行中（例如 `x = 10`; `x += 1`; `putsx`）。在本例中，这样做是为了节省代码行数，但在生产级Ruby代码中并不视为良好风格。

`private` 命令告诉Ruby，`this_is_private` 和 `this_is_also_private` 应当被设为 `private` 方法。你可以选择将 `private` 作为方法前的指令，或直接作为指定方法名的命令，这在技术上无关紧要，属于Ruby程序员的众多风格选择之一。但需要注意的是，在上例中，`private` 声明必须出现在方法定义之后。

Ruby支持除 `public` 和 `private` 之外的第三种封装形式，称为 `protected`。它使方法变为私有，但作用域是类级别而非单个对象级别。例如，你无法在对象及其方法的作用域之外直接调用私有方法。然而，你可以在同一类的任何对象的方法作用域中调用 `protected` 方法：

```ruby
class Person
def initialize(age)
@age = age
end
def age
@age
end
def age_difference_with(other_person)
(self.age - other_person.age).abs
end
protected :age
end
fred = Person.new(34)
chris = Person.new(25)
puts chris.age_difference_with(fred)
puts chris.age

MethodError (protected method `age' called for #)
```

上例使用了 `protected` 方法，使得 `age` 方法不能被直接使用，除非在 `Person` 类对象所拥有的方法中。然而，如果 `age` 被设为 `private`，上例会失败，因为 `other_person.age` 将无效。这是因为 `private` 使方法仅能被特定对象的方法访问。

请注意，在最后一行直接使用 `age` 时，Ruby会抛出异常。

## 多态

多态是编写能同时处理多种类型和类对象的代码的概念。例如，`+` 方法可用于数字相加、字符串拼接和数组合并。`+` 的功能完全取决于你相加的对象的 *类型*。

以下是多态常见演示的Ruby实现：

```ruby
class Animal
attr_accessor :name
def initialize(name)
@name = name
end
end
class Cat < Animal
def talk
"Meaow!"
end
end
class Dog < Animal
def talk
"Woof!"
end
end
animals = [Cat.new("Flossie"), Dog.new("Clive"), Cat.new("Max")]
animals.each do |animal|
puts animal.talk
end
Meaow!
Woof!
Meaow!
```

本例中，你定义了三个类：一个 `Animal` 类，以及继承自 `Animal` 的 `Dog` 和 `Cat` 类。在底部代码中，你创建了一个包含多种动物对象的数组：两个 `Cat` 对象和一个 `Dog` 对象（它们的名字均由 `Animal` 类中的通用 `initialize` 方法处理）。

接着，你遍历每个动物，在每次循环中将动物对象放入本地变量 `animal`。最后，你依次对每个动物执行 `puts animal.talk`。由于 `talk` 方法在 `Cat` 和 `Dog` 类中均有定义但输出不同，你会得到正确的输出：两个“Meaow!”和两个“Woof!”。

此演示表明，你可以循环处理不同类的对象，但只要每个类实现了相同的方法，就能在每个情况下获得预期结果。

如果你通过继承在 `Cat` 或 `Dog` 类下创建新类（例如 `class Labrador < Dog`），那么 `Labrador.new.talk` 仍会返回“`Woof`!”，这得益于继承。

Ruby的一些内置标准类（例如 `Array`、`Hash`、`String` 等）具有各自的多态方法。例如，你可以在许多内置类上调用 `to_s` 方法，将对象内容作为字符串返回：

```ruby
puts 1000.to_s
puts [1,2,3].to_s
puts ({ name: 'Fred', age:10 }).to_s

[1,2,3]
{:name => 'Fred', :age => 10}
```

此处的输出虽无特别用途，但能够依赖大多数对象通过 `to_s` 返回字符串，在许多场景下都很有用，例如将对象表示插入字符串时。

## 嵌套类

在Ruby中，可以在其他类 *内部* 定义类。这些类称为 *嵌套* 类。当某个类依赖于其他类，但这些类在其他地方并非必要时，嵌套类非常有用。此外，当你希望将类分为多个类组而非保持所有类独立时，它们也很有用。示例如下：

```ruby
class Drawing
class Line
end
class Circle
end
end
```

嵌套类的定义方式与普通类相同，但使用方式不同。

在 `Drawing` 内部，你可以直接访问 `Line` 和 `Circle` 类，但在 `Drawing` 类外部，只能通过 `Drawing::Line` 和 `Drawing::Circle` 访问，例如：

```ruby
class Drawing
def self.give_me_a_circle
Circle.new
end
class Line
end
class Circle
def what_am_i
"This is a circle"
end
end
end
a = Drawing.give_me_a_circle
puts a.what_am_i
b = Drawing::Circle.new
puts b.what_am_i
c = Circle.new
puts c.what_am_i
This is a circle
NameError (uninitialized constant Circle)
This is a circle
```

`a = Drawing.give_me_a_circle` 调用了 `give_me_a_circle` 类方法，返回 `Drawing::Circle` 的新实例。接着，`a = Drawing::Circle.new` 直接获取 `Drawing::Circle` 的新实例，同样有效。第三次尝试 `a = Circle.new` 却失败了，因为 `Circle` 不存在。这是因为作为 `Drawing` 下的嵌套类，它被称为 `Drawing::Circle`。

在本章末尾的项目中，你将使用嵌套类，届时会看到它们在整个程序作用域中的工作方式。

### 常量的作用域

在第三章中，你学习了常量：其值在应用程序中保持不变的特殊变量，例如`Pi = 3.141592`。示例如下：

```ruby
def circumference_of_circle(radius)
2 * Pi * radius
end
Pi = 3.141592
puts circumference_of_circle(10)
62.83184
```

从这个角度看，常量似乎像全局变量一样工作，但实际上并非如此。常量在当前类的作用域内定义，并可供所有子类使用，除非被覆盖。例如：

```ruby
Pi = 3.141592
class OtherPlanet
Pi = 4.5
def self.circumference_of_circle(radius)
radius * 2 * Pi
end
end
puts OtherPlanet.circumference_of_circle(10)
90.0
puts OtherPlanet::Pi
4.5
puts Pi
3.141592
```

本例表明常量在类上下文中具有作用域。`OtherPlanet`类有自己的`Pi`定义。然而，如果你没有在那里重新定义它，原始的`Pi`将对`OtherPlanet`可用，因为`OtherPlanet`类是在全局作用域中定义的。

上述示例的第二部分还表明，你可以直接查询其他类中的常量。`OtherPlanet::Pi`直接引用`OtherPlanet`中的`Pi`常量。

## 模块、命名空间和混入

模块提供了一种结构，将 Ruby 类、方法和常量收集到独立命名和定义的单元中。这有助于避免与现有类、方法和常量冲突，同时还能将模块的功能添加到你的类中（混入）。首先，我们将探讨如何使用模块创建*命名空间*以避免名称冲突。

### 命名空间

Ruby 中一个常见的特性是能够将其他文件中的代码包含到当前程序中（这一点将在下一章深入讨论）。在包含其他文件时，你可能会很快遇到冲突，特别是当你所包含的文件或库自身又包含了多个文件时。你无法保证所包含的任何一个文件（或通过一长串`include`链包含进来的文件）不会与你已编写或处理过的代码发生冲突。

以下面这个例子为例：

```
def random
  rand(1000000)
end
puts random
```

`random`方法返回一个介于 0 到 999,999 之间的随机数。这个方法可能位于一个远程文件中，很容易被遗忘。如果你使用`require`包含了另一个同样实现了`random`方法的文件，就会引发问题：

```
def random
  (rand(26) + 65).chr
end
```

这个`random`方法返回一个随机的大写字母。

注意

`(rand(26) + 65).chr`生成一个 0 到 25 之间的随机数，然后加上 65，得到一个 65 到 90 之间的数字。`chr`方法随后根据 ASCII 标准将这个数字转换为字符，其中 65 代表 A，一直到 90 代表 Z。你可以在`https://en.wikipedia.org/wiki/ASCII`了解更多关于 ASCII 字符集的信息，或者参考第 3 章，那里对此主题有更详细的讨论。

现在就有了两个名为`random`的方法。如果第一个`random`方法在名为`number_stuff.rb`的文件中，而第二个`random`方法在名为`letter_stuff.rb`的文件中，那么你就会遇到问题：

```
require './number_stuff'
require './letter_stuff'
puts random
```

这里究竟调用的是哪个版本的`random`方法？

注意

`require`是一个 Ruby 语句，用于加载另一个文件中包含的代码。这将在下一章中详细讨论。

由于最后加载的文件是后者，最终调用的是后一个版本的`random`，因此屏幕上应该会显示一个随机字母。但不幸的是，这意味着你的另一个`random`方法“丢失了”。

这种情况被称为*命名冲突*，并且它可能发生在比前面代码中这个简单例子更复杂的情况下。例如，类名也可能发生类似的冲突，你最终可能无意中将两个类混合成一个。如果一个名为`Song`的类在一个外部文件中定义，然后在第二个外部文件中又被定义，那么你的程序中可用的`Song`类将是两个类的一个混乱混合体。有时这可能是预期的行为，但在其他情况下，这可能会引发重大问题。

模块通过提供*命名空间*来帮助解决这些冲突，命名空间可以包含任意数量的类、方法和常量，并允许你直接引用它们。例如：

```
module NumberStuff
  def self.random
    rand(1000000)
  end
end

module LetterStuff
  def self.random
    (rand(26) + 65).chr
  end
end

puts NumberStuff.random
puts LetterStuff.random
```

注意

由于使用了`rand`引入了随机性，每次运行程序的结果都会不同！

在这个演示中，最后两行清楚地表明了你想使用哪个版本的`random`。前面代码中定义的`modules`看起来有点像类，只不过它们是使用`module`关键字而不是`class`来定义的。然而，实际上你不能创建模块的实例，因为它们不是真正的类，也不能继承任何东西。模块只是提供了将方法、类和常量组织到不同命名空间中的方法。

一个更复杂的例子可能涉及演示两个同名的类，但位于不同的模块中：

```
module ToolBox
  class Ruler
    attr_accessor :length
  end
end

module Country
  class Ruler
    attr_accessor :name
  end
end

a = ToolBox::Ruler.new
a.length = 50

b = Country::Ruler.new
b.name = "Genghis Khan from Moskau"
```

与其让这两个`Ruler`类相互争夺主导地位，或者最终得到一个同时拥有`name`和`length`属性的变异`Ruler`类（有多少测量用的尺子会有名字呢？），不如将这两个`Ruler`类分别保留在`ToolBox`和`Country`命名空间中。

稍后你将看到命名空间比这更有用的原因，但首先你需要了解模块如此有用的第二个原因。

## 混入（Mix-Ins）

之前你学习了继承：面向对象的一种特性，它允许类（及其实例对象）从其他类继承方法。你发现 Ruby 不支持*多重继承*，即同时从多个类继承的能力。相反，Ruby 的继承功能只允许你创建简单的类层次结构，避免了多重继承系统固有的混淆。

然而，在某些情况下，在不同类之间共享功能可能非常有用。从这个意义上说，模块就像一束方法、类和常量的集合，它们可以被*包含*到其他类中，从而用模块提供的方法来扩展那个类。例如：

```
module UsefulFeatures
  def class_name
    self.class.to_s
  end
end

class Person
  include UsefulFeatures
end

x = Person.new
puts x.class_name
```

在这段代码中，`UsefulFeatures`看起来很像一个类，嗯，它几乎就是。但是，模块是组织工具，而不是类本身。`class_name`方法存在于模块内部，然后被*包含*到`Person`类中。这是另一个例子：

```
module AnotherModule
  def do_stuff
    puts "This is a test"
  end
end

include AnotherModule
do_stuff
```

如你所见，你可以在当前作用域中包含模块方法，即使你不在类内部。不过，有点类似于类，你可以直接使用这些方法：

```
AnotherModule.do_stuff
```

因此，`include`接受一个模块并将其内容包含到当前作用域中。

Ruby 默认提供了一些标准模块供你使用。例如，`Kernel`模块包含了你在 Ruby 中使用的所有“标准”命令（如`load`、`require`、`exit`、`puts`和`eval`），而无需涉及对象或类。这些方法并非直接发生在对象的作用域内（就像你自己的程序中的方法那样），而是特殊的、通过`Kernel`模块默认被包含到所有类（包括`main`作用域）中的方法。

不过，我们更感兴趣的是 Ruby 提供的那些你可以包含到自己的类中、以立即获得更多功能的模块。其中两个这样的模块是`Enumerable`和`Comparable`。

#### 可枚举模块

在前面的章节中，你已经执行过*迭代*的过程，就像这样：

```
[1,2,3,4,5].each { |number| puts number }
```

在这个例子中，你创建了一个包含数字 1 到 5 的临时数组，并使用`each`迭代器将每个值传入代码块，将每个值赋给`number`，然后用`puts`将其打印到屏幕上。

`each`迭代器功能强大，它允许你遍历数组或哈希的所有元素，并利用检索到的数据来完成各种任务，例如计算数字数组的平均值，或找出数组中最长字符串的长度，如下所示：

```
my_array = %w{this is a test of the longest word check}
longest_word = ''
my_array.each do |word|
  longest_word = word if longest_word.length < word.length
end
puts longest_word
```

在这个例子中，你遍历`my_array`，如果当前存储的最长单词长度小于`word`的长度，你就将其赋给`longest_word`。循环结束后，`longest_word`中保存的就是最长的单词。

同样的代码稍作调整，就能找出一组数字中最大（或最小）的数：

```
my_array = %w{10 56 92 3 49 588 18}
highest_number = 0
my_array.each do |number|
  number = number.to_i
  highest_number = number if number > highest_number
end
puts highest_number
```

然而，`Array`类（仅举一例）已经预先包含了`Enumerable`模块提供的方法。该模块提供了大约 20 个有用的计数和迭代相关方法，包括`collect`、`detect`、`find`、`find_all`、`include?`、`max`、`min`、`select`、`sort`和`to_a`。所有这些方法都使用`Array`的`each`方法来完成任务。如果你的类可以实现一个`each`方法，那么你只需`include Enumerable`，就能在你的类中免费获得所有这些方法！

首先，来看一些`Enumerable`提供的方法示例：

```
[1,2,3,4].collect { |i| i.to_s + "x" }
=> ["1x", "2x", "3x", "4x"]
[1,2,3,4].detect { |i| i.between?(2,3) }
=> 2
[1,2,3,4].select { |i| i.between?(2,3) }
=> [2,3]
[4,1,3,2].sort
=> [1,2,3,4]
[1,2,3,4].max
=> 4
[1,2,3,4].min
=> 1
```

你可以创建自己的类，实现一个`each`方法，然后“免费”获得这些方法：

```
class AllVowels
  VOWELS = %w{a e i o u}
  def each
    VOWELS.each { |v| yield v }
  end
end
```

实际上，这个类并不需要提供多个对象，因为它只提供一个元音字母的枚举。不过，为了简化演示，这个例子非常理想。它的工作方式如下：

```
x = AllVowels.new
x.each { |v| puts v }
a
e
i
o
u
```

你的`AllVowels`类包含一个保存元音字母的数组常量，实例级别的`each`方法遍历这个数组常量`VOWELS`，并通过`yield v`将每个元音字母传递给提供给`each`的代码块。现在，让我们引入`Enumerable`模块：

```
class AllVowels
  include Enumerable
  VOWELS = %w{a e i o u}
  def each
    VOWELS.each { |v| yield v }
  end
end
```

注意：`yield`及其与代码块的关系在第 3 章末尾讨论过；如果需要复习，请参考那一节。

现在，让我们再次尝试使用`Enumerable`提供的那些方法。首先，获取一个`AllVowels`对象：

```
x = AllVowels.new
```

现在，你可以在`x`上调用这些方法了：

```
x.collect { |i| i + "x" }
=> ["ax", "ex", "ix", "ox", "ux"]
x.detect { |i| i > "j" }
=> "o"
x.select { |i| i > "j" }
=> ["o", "u"]
x.sort
=> ["a", "e", "i", "o", "u"]
x.max
=> "u"
x.min
=> "a"
```

#### 可比较模块

`Comparable`模块提供了一些方法，这些方法能为其他类赋予比较运算符，例如`<`（小于）、`<=`（小于等于）、`==`（等于）、`>=`（大于等于）和`>`（大于），以及`between?`方法，如果值（包含两端）在提供的两个参数之间，则返回`true`（例如，`4.between?(3,10) == true`）。

为了提供这些方法，`Comparable`模块在其包含的类上使用了`<=>`比较运算符。`<=>`在提供的参数高于对象值时返回`-1`，相等时返回`0`，对象值高于参数时返回`1`，例如：

```
1 <=> 2
=> -1
1 <=> 1
=> 0
2 <=> 1
=> 1
```

有了这个简单的方法，`Comparable`模块就能提供其他基本的比较运算符和`between?`方法。创建你自己的类来试试看：

```
class Song
  include Comparable
  attr_accessor :length
  def <=>(other)
    @length <=> other.length
  end
  def initialize(song_name, length)
    @song_name = song_name
    @length = length
  end
end
a = Song.new('Rock around the clock', 143)
b = Song.new('Bohemian Rhapsody', 544)
c = Song.new('Minute Waltz', 60)
```

以下是引入`Comparable`模块后的结果：

```
a < b
=> true
b >= c
=> true
c > a
=> false
a.between?(c,b)
=> true
```

你可以像比较数字一样比较这些歌曲。从技术上讲，你确实是在比较数字。通过在`Song`类上实现`<=>`方法，各个歌曲对象可以直接进行比较，而你使用的是它们的长度来进行比较。如果你愿意，你也可以实现`<=>`方法来比较歌名的长度，或任何其他属性。

模块赋予了你同样的能力，可以实现类似的通用功能集，然后将其应用于任意类。例如，你可以创建一个模块，实现`longest`和`shortest`方法，将其引入`Array`、`Hash`或其他类，并返回列表中最长或最短的字符串。

#### 在命名空间和类中使用 Mix-In

在之前的示例中，我演示了如何使用模块通过以下代码定义命名空间：

```ruby
module ToolBox
class Ruler
attr_accessor :length
end
end
module Country
class Ruler
attr_accessor :name
end
end
a = ToolBox::Ruler.new
a.length = 50
b = Country::Ruler.new
b.name = "Genghis Khan of Moskau"
```

在这种情况下，`Ruler`类是通过其各自模块直接寻址访问的（如`ToolBox::Ruler`和`Country::Ruler`）。

然而，如果你希望暂时假设`Ruler`（不带模块名称前缀）指代的是`Country::Ruler`，并且如果要访问其他`Ruler`类，则直接引用它，该怎么办？`include`使之成为可能。

在前面的章节中，你使用`include`将模块的方法包含到当前类和作用域中，但它也会包含模块中的类（如果有的话），并使它们可以在本地访问。假设在上面的代码之后，你执行了以下操作：

```ruby
include Country
c = Ruler.new
c.name = "King Henry VIII"
```

成功了！`Country`模块的内容（在本例中就是`Ruler`类）被引入当前作用域，你可以像使用本地类一样使用`Ruler`。如果你想使用`ToolBox`下的`Ruler`类，仍然可以直接引用为`ToolBox::Ruler`。

## 静态类型

读到本书此处，你应该已经知道 Ruby 是一种动态类型语言。这意味着变量的类型在运行时确定。例如，如果你将值 3 赋给一个名为 `count` 的变量，Ruby 会解释该行，并将 `count` 设置为 `Integer` 类型：

```ruby
count = 3
puts count.class
=> Integer
```

动态类型提供了灵活性，这反过来使 Ruby 非常适合快速开发和创建表现力丰富的代码。这些优势是有代价的。管理用 Ruby 编写的大型项目可能是一项艰巨的任务。像 C# 这样的静态类型语言通过在编译时执行多项检查来消除这些问题，这些检查能捕获 Ruby 中只有在运行时才会出现的问题。

从 Ruby 3 开始，可以通过一个名为 RBS 的可选系统使用静态类型。使用 RBS 有很多好处：

- **发现更多错误**：由于 `RBS` 提供了一种精确定义类、方法或属性所需类型的方式，我们可以在运行时之前执行类似于静态类型语言的检查。这将发现诸如未定义方法和类型不匹配等问题。随着代码库的成熟和经历多次重构，这类问题很常见。在运行时之前捕获这些问题将为你省去很多麻烦。
- **空值安全**：`RBS` 使得可以指定某个方法是否能够接受 `nil` 值。
- **引导式鸭子类型**：在 Ruby 中，如果它叫起来像鸭子，走起来像鸭子，那它一定就是鸭子。这个概念是鸭子类型的基础。`RBS` 消除了猜测，并提供了接口类型来确保一个对象是鸭子。接口类型指定了对象需要实现的确切方法签名才能传递给某个方法。
- **IDE 集成**：`RBS` 让 IDE 能够更好地理解我们的源代码。这意味着能与你喜爱的 IDE 更好地集成。虽然这一切听起来很棒，但它需要开发人员付出一些努力来实现。

要使用 `RBS`，需要创建一个单独的 `.rbs` 文件，其名称与您要启用静态类型的 `.rb` 文件相同。使用单独的文件意味着我们不需要在所有类上都使用静态类型。我们可以逐个类地逐步采用 `RBS`。

看看这个例子：

```ruby
# sig/employee.rbs
class Employee
  attr_reader name: String
  attr_reader security_level: Integer
  attr_reader email_addresses: Array[String]
  def initialize: (name: String, security_level:Integer) -> void
  def access_granted?: (level:Integer) -> bool
end
```

这里我们为 `Employee` 类定义了一个 `rbs` 文件。你会注意到，除了额外的一些语法之外，这看起来像一个标准的 Ruby 类。在 `attr_reader` 定义的末尾，有一个类型声明。这个类型声明表明该属性只能接受指定类型的值。在示例中，`name` 接受 `String` 值，而 `security_level` 接受 `Integer` 值。也可以指定更复杂的类型。属性 `email_addresses` 只允许 `String` 类型的数组。

接下来，注意方法签名。使用 `RBS`，我们可以指定参数类型以及返回值的类型。`initialize` 方法不返回任何值，所以它的返回类型是 `void`，表示空。`access_granted?` 方法返回一个 `bool` 或布尔值。

我们只是浅尝了一下 `RBS` 的表面。更多信息请访问 GitHub 页面：[`https://github.com/ruby/rbs`](https://github.com/ruby/rbs)。

## 使用对象构建地牢文字冒险游戏

到目前为止，在本章中，你已经深入探讨了面向对象的概念，主要是在技术层面。至此，将这些知识应用于真实场景来扩展理解将会非常有用。

在本节中，你将实现一个迷你文字冒险游戏/虚拟地牢。文字冒险游戏在 20 世纪 80 年代很流行，但已不再受追求图形刺激的现代游戏玩家青睐。不过，它们是试验类和对象的完美场所，因为以虚拟形式复制现实世界需要完整理解如何将现实世界的概念映射到类中。

### 地牢概念

在开发你的类之前，你必须弄清楚你要建模的是什么。你的地牢不会很复杂，但你会把它设计成至少能处理以下概念：

- **地牢（Dungeon）**：你需要一个通用的类来封装地牢游戏的全部概念。
- **玩家（Player）**：玩家提供了地牢和你之间的链接。所有地牢的体验都通过玩家获得。玩家可以在地牢的房间之间移动。
- **房间（Rooms）**：地牢的房间是玩家可以在其间导航的位置。这些房间会以多种方式相互连接（例如，通向北方、西方、东方和南方的门），并且有描述。

一个完整的冒险游戏还会有代表物品、敌人、其他角色、路径点、法术以及各种谜题和结果触发器的概念。如果你愿意，之后你可以轻松地将你将要开发的内容扩展成一个更完整的游戏。

### 创建初始类

我们首先要开发的概念是地牢和游戏本身。在这个框架内，还包括其他概念，例如玩家和房间。

使用嵌套类，您可以像这样编写初始代码：

```ruby
class Dungeon
  attr_accessor :player

  def initialize(player)
    @player = player
    @rooms = {}
  end
end

class Player
  attr_accessor :name, :location

  def initialize(player_name)
    @name = player_name
  end
end

class Room
  attr_accessor :reference, :name, :description, :connections

  def initialize (reference, name, description, connections)
    @reference = reference
    @name = name
    @description = description
    @connections = connections
  end
end
```

这段代码为你的地牢搭建了框架。

你当前的地牢拥有实例变量，用于存储玩家（因为玩家可能会以某种方式改变地牢的状态）和房间列表（`@rooms = {}` 创建了一个空的 `Hash`；它等价于 `@rooms = Hash.new`）。

`Player` 类允许 `player` 对象追踪他或她的名字和当前位置。`Room` 类允许房间对象存储其名称、描述（例如，“拷问室”和“这是一个黑暗、不祥的房间。”），以及与其他房间的连接，还有一个引用（供其他房间用于它们的连接）。

当你使用 `Dungeon.new` 创建地牢时，它期望接收玩家的名字，然后创建该玩家并将其分配给地牢的对象变量 `@player`。这是因为玩家和地牢需要被关联起来，所以将 `player` 对象存储在 `dungeon` 对象内部是合理的。你可以轻松访问 `player`，因为 player 变量已经通过 `attr_accessor` 被制成了一个访问器，例如：

```ruby
me = Player.new("Fred Bloggs")
my_dungeon = Dungeon.new(me)
puts my_dungeon.player.name
#=> Fred Bloggs
```

你可以通过地牢对象直接访问玩家功能。因为 `@player` 包含了 `player` 对象，并且 `@player` 已经通过 `attr_accessor :player` 被公开访问，所以你获得了完全的访问权限。

### 结构体：快速简便的数据类

到目前为止，主代码清单中的一件事应该很突出。它很重复。`Room` 和 `Player` 类仅仅充当数据的基本占位符，而不是具有逻辑和功能的真正类。在 Ruby 中，有一种更简单的方法来创建这种特殊的数据持有类，只需一行代码，这种类称为*结构体*。

结构体是一种特殊的类，其唯一的工作就是拥有属性和保存数据。这是一个演示：

```ruby
Person = Struct.new(:name, :gender, :age)
fred = Person.new("Fred", "male", 50)
chris = Person.new("Chris", "male", 25)
puts fred.age + chris.age
```

简单来说，`Struct` 类构建用于存储数据的类。在第一行，你创建了一个名为 `Person` 的新类，它具有内置的 `name`、`gender` 和 `age` 属性。在第二行，你创建了一个新的 `Person` 对象实例，并即时设置了这些属性。第一行等价于这种详细写法：

```ruby
class Person
  attr_accessor :name, :gender, :age

  def initialize(name, gender, age)
    @name = name
    @gender = gender
    @age = age
  end
end
```

> **注意**
> 实际上，这段代码并*不完全*等同于 `struct` 代码（尽管实用上已经足够接近），因为初始化 `Struct` 类时参数是可选的，而前面的 `Person` 类代码要求三个参数（`name`、`gender` 和 `age`）必须存在。

这段代码以“繁复的方式”创建了一个 `Person` 类。如果你只想存储一些数据，那么 `struct` 技术键入更快，且更易于阅读，尽管如果你最终想向类添加更多功能，那么以繁复的方式创建类也是值得的。不过，好处是你可以从一个 `struct` 开始，待准备好后再将其重写为一个完整的类。这就是你将对你的地牢要做的事情。让我们从头重写它：

```ruby
class Dungeon
  attr_accessor :player

  def initialize(player)
    @player = player
    @rooms = {}
  end
end

Player = Struct.new(:name, :location)
Room = Struct.new(:reference, :name, :description, :connections)
```

它确实更短了，并且因为创建 `Struct` 类的实例时参数是可选的，所以你仍然可以使用 `Player.new(player_name)`，并且 `location` 属性仅被设置为 `nil`。如果你需要向 `Player` 或 `Room` 添加方法，你可以将它们重写为类，并使用 `attr_accessor` 添加回属性。

#### `attr_accessor`

在本章以及第 2 章的代码中，你已经在类中使用了 `attr_accessor` 来为你的对象提供属性。回顾一下，`attr_accessor` 允许你这样做：

```ruby
class Person
  attr_accessor :name, :age
end

x = Person.new
x.name = "Fred"
x.age = 10
puts x.name, x.age
```

然而，实际上 `attr_accessor` 并没有什么神奇之处。它只是为你*编写*了一些代码。这段代码等价于前面 `Person` 类中的单行 `attr_accessor :name, :age`：

```ruby
class Person
  def name
    @name
  end

  def name=(name)
    @name = name
  end

  def age
    @age
  end

  def age=(age)
    @age = age
  end
end
```

这段代码定义了 `name` 和 `age` 方法，它们返回这些属性的当前对象变量，以便 `x.name` 和 `x.age`（如之前的代码所示）可以工作。它还定义了两个“设置器”方法，用于将值赋给 `@name` 和 `@age` 对象变量。

如果你注意设置器方法的名称，你会发现它们与返回值的方法名称相同，只是后缀加了一个等号（`=`）。这意味着它们是用于诸如 `x.name = "Fred"` 和 `x.age = 10` 这类代码而被运行的方法。在 Ruby 中，赋值操作只是对常规方法的调用！实际上，`x.name = "Fred"` 只是 `x.name=("Fred")` 的简写形式。

### 创建房间

你的地牢现在有了基本的类，但仍然没有办法创建房间，所以让我们向 `Dungeon` 类添加一个方法：

```ruby
class Dungeon
  def add_room(reference, name, description, connections)
    @rooms[reference] = Room.new(reference, name, description, connections)
  end
end
```

你想要向地牢添加房间，所以向地牢对象添加方法是最合理的。现在你可以像这样创建房间了（当然，前提是 `my_dungeon` 仍然被定义）：

```ruby
my_dungeon.add_room(:largecave, "Large Cave", "a large cavernous cave", { west: :smallcave })
my_dungeon.add_room(:smallcave, "Small Cave", "a small, claustrophobic cave", { east: :largecave })
```

`add_room` 接收 `reference`、`name`、`description` 和 `connections` 参数，并使用它们创建一个新的 `Room` 对象，然后将该对象添加到 `@rooms` 哈希中。

`reference`、`name` 和 `description` 参数的意义应该很明确，但 `connections` 参数被设计为接收一个哈希，该哈希表示特定房间与其他房间的连接。例如，`{ west: :smallcave }` 将两个符号（`:west` 和 `:smallcave`）联系在一起。你的地牢逻辑使用这个链接来连接房间。像 `{ west: :smallcave, south: :another_room }` 这样的连接哈希会创建两个连接（一个向西通向“小洞穴”，另一个向南通向“另一个房间”）。

### 让地牢运转起来

你的基础地牢已经载入了所有房间（随时可以通过`add_room`方法添加更多房间），但目前还无法在地牢中自由移动。

第一步是在`Dungeon`类中创建一个方法，将玩家放入地牢并显示初始位置的描述：

```ruby
class Dungeon
  def start(location)
    @player.location = location
    show_current_description
  end

  def show_current_description
    puts find_room_in_dungeon(@player.location).full_description
  end

  def find_room_in_dungeon(reference)
    @rooms[reference]
  end
end

class Room
  def full_description
    @name + "\n\nYou are in " + @description
  end
end
```

在地牢中定义了一个`start`方法，用于设置玩家的`location`属性。该方法随后调用地牢的`show_current_description`方法，根据玩家位置找到对应房间，并向屏幕打印该位置的完整描述。`full_description`负责将位置名称和描述整合成完整有用的描述信息。而`find_room_in_dungeon`则返回与当前位置参考值匹配的房间。

但上述代码的问题在于，`Room`是一个`struct`而非完整的类，因此需要将其重新改为完整类（正如前文所暗示的）。这一改动需要几个关键调整，为简化起见，以下是目前为止的完整代码，包含`Room`改为常规类以及一些辅助地牢导航的额外方法：

```ruby
class Dungeon
  attr_accessor :player

  def initialize(player)
    @player = player
    @rooms = {}
  end

  def add_room(reference, name, description, connections)
    @rooms[reference] = Room.new(reference, name, description, connections)
  end

  def start(location)
    @player.location = location
    show_current_description
  end

  def show_current_description
    puts find_room_in_dungeon(@player.location).full_description
  end

  def find_room_in_dungeon(reference)
    @rooms[reference]
  end

  def find_room_in_direction(direction)
    find_room_in_dungeon(@player.location).connections[direction]
  end

  def go(direction)
    puts "You go " + direction.to_s
    @player.location = find_room_in_direction(direction)
    show_current_description
  end
end

class Player
  attr_accessor :name, :location

  def initialize(name)
    @name = name
  end
end

class Room
  attr_accessor :reference, :name, :description, :connections

  def initialize(reference, name, description, connections)
    @reference = reference
    @name = name
    @description = description
    @connections = connections
  end

  def full_description
    @name + "\n\nYou are in " + @description
  end
end

player = Player.new("Fred Bloggs")
my_dungeon = Dungeon.new(player)
# 为地牢添加房间
my_dungeon.add_room(:largecave,
                    "Large Cave",
                    "a large cavernous cave",
                    { west: :smallcave })
my_dungeon.add_room(:smallcave,
                    "Small Cave",
                    "a small, claustrophobic cave",
                    { east: :largecave })
# 将玩家放置在大洞穴中，启动地牢
my_dungeon.start(:largecave)
# 输出：
# Large Cave
#
# You are in a large cavernous cave
```

这是一段较长的源代码，但现在大部分内容应该都能理解。我们再次将`Room`和`Player`改回真正的类，并实现了地牢的基本功能。

`Dungeon`类中添加了两个特别有趣的方法：

```ruby
def find_room_in_direction(direction)
  find_room_in_dungeon(@player.location).connections[direction]
end

def go(direction)
  puts "You go " + direction.to_s
  @player.location = find_room_in_direction(direction)
  show_current_description
end
```

`go`方法使得在地牢中导航成为可能。它接受一个参数——要移动的方向——并利用该参数将玩家位置更改为该方向的房间。它通过调用`find_room_in_direction`方法实现：该方法获取当前房间对应方向连接所引用的参考值，并返回目标房间的参考值。请记住，我们是这样定义房间的：

```ruby
my_dungeon.add_room(:largecave,
                    "Large Cave",
                    "a large cavernous cave",
                    { west: :smallcave })
```

如果`:largecave`是当前房间，那么`find_room_in_direction(:west)`会利用该房间的连接返回`:smallcave`，然后将其赋给`@player.location`，定义为新的当前位置。

要测试地牢的导航功能，如果你使用的是`irb`，可以直接输入`go`命令；如果你在使用编辑器中的源文件，则需要在源代码末尾添加`go`命令并重新运行。效果如下：

```ruby
my_dungeon.show_current_description
# 输出：
# Large Cave
#
# You are in a large cavernous cave

my_dungeon.go(:west)
# 输出：
# You go west
# Small Cave
#
# You are in a small, claustrophobic cave

my_dungeon.go(:east)
# 输出：
# You go east
# Large Cave
#
# You are in a large cavernous cave
```

这段代码没有错误检查（试试用`my_dungeon.go(:south)`前往一个不存在的房间），也缺少物品、背包和其他基本的文字冒险功能，但你现在已经拥有了一组可操作的对象，它们代表一个地牢，并且可以以基本的方式进行导航。

这段代码具有极大的扩展和操作空间。通过增加另一个类和更多方法，你可以轻松地支持游戏中的物品系统，比如在不同的位置放置物品、拾取物品，以及在其他位置丢弃物品。

如果你想进行练习，可以尝试将上述地牢代码改造成一个真正的交互式程序：创建一个循环，使用`gets`方法从玩家处获取指令，然后按照玩家的决定执行"go"操作。你可以使用`chomp`去除输入文本中的换行符，并使用`to_sym`将字符串转换为`go`方法所需的符号。目前看来这可能是一项艰巨的任务，但如果你完成了它，我保证你会学到很多东西，并且能够自信地进入下一章。

在第 9 章中，你将学习如何与文件交互以及从键盘读取数据。届时，你可以扩展地牢游戏，使其具备真正的交互性：接受用户输入，验证其是否为有效方向，如果是则调用`go`方法。通过添加这些功能以及更多房间，你就基本完成了一个可玩的文字冒险游戏！

## 总结

在本章中，我们涵盖了面向对象编程的核心概念，以及 Ruby 为实现面向对象代码而提供的特性。你学习了大多数面向对象语言中通用的概念，例如继承、封装、类方法、实例方法以及可使用的变量类型。最后，你开发了一组基础类来构建一个简单的地牢。

让我们回顾一下本章涉及的一些概念：

-   *类*：类是一组方法和数据的集合，它作为蓝图，用于创建与该类相关的多个对象。
-   *对象*：对象是类的一个实例。`Person` 类的一个对象就是一个具体的个人。`Dog` 类的一个对象就是一条具体的狗。如果你把对象看作是现实生活中的事物，那么类就是分类，而对象则是实际的事物或“东西”本身。
-   *局部变量*：只能在当前作用域内被访问和使用的变量。
-   *实例/对象变量*：可以在单个对象的作用域内被访问和使用的变量。一个对象的方法都可以访问该对象的对象变量。
-   *全局变量*：可以在当前程序中的任何位置被访问和使用的变量。
-   *类变量*：可以在类及其所有子对象的作用域内被访问和使用的变量。
-   *封装*：一种概念，指对象既包含数据也包含操作这些数据的方法，并且允许这些方法在其类或关联对象之外具有不同程度的可见性。
-   *多态*：一种概念，指方法能够处理不同类别的数据，并提供更通用的实现（例如你的 `Square` 和 `Triangle` 类所提供的 `area` 和 `perimeter` 方法）。
-   *模块*：一种组织元素，它将任意数量的类、方法和常量收集到一个单一的命名空间中。
-   *命名空间*：一种有名称的组织元素，用于避免类、方法和常量之间的命名冲突。
-   *混入*：一种模块，它可以将自身的方法混入到类中，以扩展该类的功能。
-   *Enumerable*：一个作为 Ruby 标准提供的混入模块，它为其他类（如 `collect`、`map`、`min` 和 `max`）实现迭代器和与列表相关的方法。Ruby 在 `Array` 和 `Hash` 类中默认使用此模块。
-   *Comparable*：一个作为 Ruby 标准提供的混入模块，它为那些实现了通用比较运算符 `<=>` 的类实现比较运算符（例如 `<`、`>` 和 `==`）。

在接下来的几章中，我将假设你已经了解类和对象如何工作，以及不同变量作用域（包括局部、全局、实例和类变量）的工作原理。