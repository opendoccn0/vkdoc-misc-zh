# 6. 类、对象与模块

在第二章中，我们直接深入探讨了面向对象的原则，即使用*类*和*对象*在 Ruby 中表示概念的方法。此后，我们研究了 Ruby 的标准类，例如 `String` 和 `Array`，使用它们，然后分支出去学习了 Ruby 的逻辑和其他核心特性。

在本章中，重点回到了面向对象，但我们将不再远观其概念，而是深入细节。我们将研究为什么类与对象会表现出那样的行为，为什么面向对象是一种可行的开发工具，如何实现符合你自己需求的类，以及如何*覆写*和*扩展* Ruby 默认提供的类。最后，你将实现一个基础的地牢文字冒险游戏，以演示多个现实世界概念如何组合成一组易于维护的相互关联的类。

## 为什么要使用面向对象？

面向对象并不是开发软件的唯一方法。*过程式*编程风格更早出现，并且仍在 C 等语言中使用。面向对象要求你将概念和过程定义为类，然后从类创建对象；而过程式编程则意味着你专注于完成任务所需的步骤，而不特别关注数据的管理方式。

想象一下，一家软件开发公司里的两名开发者，他们都想成为公司里知识最渊博的程序员。他们的老板利用了这种竞争关系，给他们分配了相同的任务，并在每个案例中采用最优的代码。两名程序员之间只有一个区别。一位遵循面向对象开发原则，而另一位是过程式程序员，编码时不使用类和对象。

对于即将到来的一个项目，老板需要一些能计算各种形状周长和面积的代码。她说需要的形状是正方形和三角形。

过程式程序员匆匆离去，迅速想出了四个显而易见的例程：

```
def perimeter_of_square(side_length)
  side_length * 4
end

def area_of_square(side_length)
  side_length * side_length
end

def perimeter_of_triangle(side1, side2, side3)
  side1 + side2 + side3
end

def area_of_triangle(base_width, height)
  base_width * height / 2
end
```

注意

记住，在 Ruby 中从方法返回值时，不一定要使用 `return`。方法中的最后一个表达式默认会被用作返回值。但如果你觉得这样更合适或者更清晰，当然可以放心使用 `return`！

最先完成的过程式程序员确信他的代码会被选中。

面向对象程序员花了更长时间。他认识到未来的需求可能会发生变化，因此定义一个 `Shape` 类，然后创建继承自 `Shape` 的类会很有用。这意味着如果将来需要为所有形状添加额外功能，代码已经做好了准备。他提交了他的初步解决方案：

```
class Shape
end

class Square < Shape
  def initialize(side_length)
    @side_length = side_length
  end

  def area
    @side_length * @side_length
  end

  def perimeter
    @side_length * 4
  end
end

class Triangle < Shape
  def initialize(base_width, height, side1, side2, side3)
    @base_width = base_width
    @height = height
    @side1 = side1
    @side2 = side2
    @side3 = side3
  end

  def area
    @base_width * @height / 2
  end

  def perimeter
    @side1 + @side2 + @side3
  end
end
```

注意

这段代码现在看起来可能很复杂且陌生，但我们将在本章后面介绍这里使用的技术。现在，只需识别出定义类和方法的结构，就像第二章中所述的那样。

过程式程序员对面向对象的解决方案嗤之以鼻。“为什么要有这些无意义的数据赋值？那个面向对象的代码 90% 是结构，只有 10% 是逻辑！”

老板对过程式代码的简洁印象深刻，但她决定亲自试用两个版本。她很快发现了一个巨大的区别：

```
puts area_of_triangle(6,6)
puts perimeter_of_square(5)

my_square = Square.new(5)
my_triangle = Triangle.new(6, 6, 7.81, 7.81, 7.81)
puts my_square.area
puts my_square.perimeter
puts my_triangle.area
puts my_triangle.perimeter

23.43
```

老板注意到，使用面向对象的代码，她可以按逻辑方式创建任意数量的形状，而过程式代码则要求她心里记着要操作的形状。不过，她也有自己的顾虑。

“代码行数越多意味着所需时间越多，”她说，“如果意味着更多的代码行数、更多的时间和更多麻烦，采用面向对象的方式值得吗？”



