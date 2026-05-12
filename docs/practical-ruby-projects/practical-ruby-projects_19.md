# 带点的解析方法调用

接下来会变得很有趣。让我们尽可能简化这个例子。暂时先不考虑列表推导式，而是设想一个名为 `Dot` 的虚构语言。这种语言仅有的特性是数字字面量和后缀、无参数的方法调用。示例如下：

`4.inc.recip`

你可以想象上述代码的求值结果为 `1/5`（即四自增一后的结果的倒数）。你可能会想这样解析这种语言：

```ruby
require 'rubygems'
require 'rparsec'

module Dot
  extend Parsers

  class AST < Struct; end

  AST.new("Integer", :value)
  AST.new("Call", :target, :name)

  Dot = string(".")
  Word = word
  Integer = integer.map{|x| AST::Integer.new(x) }
  Call = sequence(lazy{Expr}, Dot, Word){|expr, dot, name| AST::Call.new(expr, name) }
  Expr = alt(Call, Integer)
  Parser = Expr << eof
end
```

试试这段代码吧！

`Dot::Parser.parse("4.inc.recip")`

你几乎立刻就会看到这样的消息："stack level too deep (SystemStackError)"。这是怎么回事？

递归下降解析器从左到右解析输入。不幸的是，你创造了一个左递归循环。左递归会导致递归下降解析器无限循环。`Expr` 可以由 `Call` 开头，而 `Call` 又由 `Expr` 开头。在 `Expr` 的 `alt` 中重新排序元素也无济于事。将 `Integer` 放在前面只会导致它被消耗，然后抛出一个关于多余输入的错误（因为你要求 `eof`）。

## 消除左递归

幸运的是，有一条规则可以将左递归文法转换为非左递归文法。基本思路是从类似下面的文法开始（这本质上是之前代码中的文法，用更简单的 EBNF 风格表示）。

```
Call = Expr "." Word
Expr = Call | Integer
```

然后将其转换为类似这样的形式：

```
Call = "." Word CallChain
CallChain = Call | Empty
Expr = Integer CallChain
```

在上面的例子中，`Empty` 是一个特殊的解析器，它始终匹配且不消耗任何输入。之前的代码已经将文法的公共部分分解到了左侧。所以现在你寻找那些你已知能够启动这些调用链的实际值（在这个例子中，只有 `Integer`），然后允许任意数量的调用链接在该值之后。上面的例子使用了右递归，但你也可以使用 `repeat` 来编写（以隐藏底层细节）。

```
CallChain = "." Word
Expr = Integer CallChain*
```

这些在 Ruby 代码中是什么样的？这是递归版本：

```ruby
Empty = string("").map{|x| nil }
Call = sequence(Dot, Word, lazy{CallChain})
CallChain = alt(Call, Empty)
Expr = sequence(Integer, CallChain)
```

这是使用 `many` 的稍短版本：

```ruby
CallChain = sequence(Dot, Word).many
Expr = sequence(Integer, CallChain)
```

但你遇到了一个问题。你最初编写的递归版本使得构建 AST 变得非常容易。但新版本更加复杂。在 `Call` 匹配后组装任何一种节点都很棘手，因为 `Call` 无法访问调用该方法的调用目标。在递归情况下，你可以通过返回 `proc` 对象来解决这个问题，这些对象稍后在接收到缺失的目标时，会生成适当的节点类型。

```ruby
Empty = string("").map{|x| nil }
Call = sequence(Dot, Word, lazy{CallChain}) do |dot, method_name, chain|
  proc do |target|
    call = AST::Call.new(target, method_name)
    return call if chain.nil?
    chain[call]
  end
end
CallChain = alt(Call, Empty)
Expr = sequence(Integer, CallChain) do |expr, chain|
  return expr if chain.nil?
  chain[expr]
end
```

很酷，对吧？但这很复杂。最好还是使用 `repeat` 版本。

虽然仍然不如你第一次尝试编写的方式那么优雅，但这个版本有助于简化 AST 的构建。

```ruby
CallChain = sequence(Dot, Word).many
Expr = sequence(Integer, CallChain) do |expr, chain|
  chain.inject(expr){|chain, name| AST::Call.new(chain, name.to_sym) }
end
```

由于 `many` 返回一个列表，你可以直接使用 `inject` 进行左折叠！如果调用链为空，则直接返回 `expr`。这种技术的可行性取决于链中包含多少个重要的匹配。

## 列表推导式中的方法调用

基于对如何避免左递归的新理解，让我们将方法调用添加到列表推导式语法中。你可以稍后再处理参数列表。现在，先用上一节中的无参数列表方法。

这是单元测试：

```ruby
def test_method_call
  answer = AST::Call.new(AST::Call.new(AST::Integer.new(1), :baz), :grr) 
  result = Expr.parse("1.baz.grr")
  assert_equal(answer, result)
end
```

这是实现它的代码：

```ruby
Literal = alt(Symbol, Number, String1, String2, Variable)
Dot = string(".")
CallChain = sequence(Dot, Word).many
Expr = sequence(Literal, CallChain) do |expr, chain|
  chain.inject(expr){|target, name| AST::Call.new(target, name) }
end
```

好的，不过你还想添加参数列表。先编写一个测试用例来展示它们的样子。让我们替换掉旧的测试。

```ruby
def test_method_call
  args = [AST::Integer.new(2), AST::Integer.new(3)]
  answer = AST::Call.new(AST::Call.new(AST::Integer.new(1), :baz, []), :grr, args) 
  result = Expr.parse("1.baz().grr(2, 3)")
  assert_equal(answer, result)
end
```

然后就可以实现了。注意定义的数量增加了（不过文法仍然相当易于管理）。

```ruby
Literal = alt(Symbol, Number, String1, String2, Variable)
Dot = string(".")
Comma = string(",")
Delim = _.optional >> Comma << _.optional
LParen = string("(")
RParen = string(")")
ArgList = LParen >> lazy{Expr}.separated(Delim) << RParen 
Call = sequence(Dot, Word, ArgList){|dot, name, args| [name, args] }
CallChain = Call.many
Expr = sequence(Literal, CallChain) do |expr, chain|
  chain.inject(expr){|target, name| AST::Call.new(target, name[0], name[1]) }
end
```

你添加了几个更简单的解析器，比如 `Comma`、`LParen`、`RParen`，甚至 `Delim`（它只是一个由可选空格包围的逗号）。你用它们来构建一个用括号括起来、以逗号分隔的 `ArgList`。

你还将 `Call` 的定义从 `CallChain` 中分离出来。将 `ArgList` 添加到序列中意味着你需要一个翻译块来同时保留方法名和方法参数（将它们作为一对返回）。分离 `Call` 使这变得更容易。

最后，你修改了构建 `Call` 节点的代码，使其同时使用方法名和参数列表。至此，解析器就完成了！

## 运行推导式

剩下的就是使列表推导式能够运行的行为代码。由于你将通过 Ruby 的开放类来添加这些方法，你可以选择将此代码放在单独的文件中，这样就有可能实现多种行为实现。

在这种情况下，你可以引入 `asteval.rb` 用于简单的执行模型，或者引入 `bytecode.rb` 用于编译成字节码的版本（适用于下一代 Ruby 虚拟机）。

```ruby
require 'listcomp'
require 'listcomp/asteval'
```

不过，现在你暂时将它们放在同一个文件（`listcomp.rb`）中。



正如在 Lisp 解释器中那样，你需要为每个 AST 节点类型添加一个 `eval` 方法。并且跟你的 Lisp 解释器一样，你需要为每个节点传入一个环境（environment）。由于 `Struct` 子类在其父类中的存储方式比较特殊，你不得不将每个 AST 子类的定义嵌套在 `AST` 类内部。不过，你也会提供一个默认的 `eval` 方法，它仅调用并返回 `value` 方法（该方法只是一个用于访问 `value` 实例变量的存取器）。

```
class AST
  def eval(env)
    value
  end
end
```

在这个默认情况下，你完全忽略了传入的环境。但在对 `AST::Variable` 节点求值时，情况就不同了。

```
class AST
  class Variable
    def eval(env)
      env[name]
    end
  end
end
```

对 `Variable` 节点类型求值时，会从环境中获取其值并返回。

`Call`（调用）节点的求值看起来很像 Lisp 中的 `apply` 代码。

```
class Call
  def eval(env)
    target.eval(env).send(method_name, *args.map{|a| a.eval(env) })
  end
end
```

你先对目标对象（target）和参数（arguments）求值，然后使用 `send` 实际调用该方法。剩下的就只是 `Comprehension`（推导式）节点本身了（好吧，还有一点胶水代码，你马上就会看到）。

```
class Comprehension
  def eval(env)
    list = source.eval(env)
    unless conditional.nil?
      list = list.select do |value|
        env[name] = value
        conditional.eval(env)
      end
    end
    list.map do |value|
      env[name] = value
      transform.eval(env)
    end
  end
end
```

你将要迭代的源（source）首先会在环境中被求值。如果推导式有条件语句，`eval` 会使用一个 `select` 调用来过滤列表。你将每个列表项逐一绑定到给定的名称（name），然后对条件进行求值，以决定该元素是否应该保留。接着，`eval` 使用 `map` 来转换列表。同样，其每个组成部分都会按指定的名称绑定到环境中。然后，对每个绑定分别求值一次转换表达式，并返回结果。你现在就可以试试看！

`ListComp::Parsers::Comp.parse("[n.+(1) for n in s]").eval({:s => [1, 2, 3]})`

**[2, 3, 4]**

哇，这太繁琐了！让我们添加一点胶水代码，让整个过程更友好一些。

### 增加一些便利性

最有效的方式是将解析器和求值代码封装到一个 helper 方法中。

```
def list_comp(text, env)
  ListComp::Parsers::Comp.parse(text).eval(env)
end

list_comp("[n.+(1) for n in s]", {:s => [1, 2, 3]})
```

如你所见，这很有帮助，但传入环境仍然很麻烦。你可以借助 Ruby 的绑定（Bindings）来让它变得更容易一些。

### 滥用 Ruby 绑定

Ruby 自带一个名为 `Binding` 的类。它代表一个 Ruby 环境（其中包含变量和常量）。你可以随时使用 `binding` 内核方法来创建一个绑定对象。默认情况下，这些对象并不是特别有用，不过你可以在创建它们所处的上下文中对代码求值。这通常在你想显式限制 Ruby 原生 `eval` 方法运行时的环境代码时使用。

然而，Ruby Extensions 项目的成员已经巧妙地为你扩展了 `Binding` 类。如果你安装了 `extensions` gem，就可以使用他们提供的额外方法。下一节你会用到它们。

其中一位成员 Tom Sawyer 利用 `eval` 实现了一系列方法，让你能够轻松查看 `Binding` 对象内部。你可以利用这一点将 `Binding` 对象转换成你的 `eval` 方法能够理解的哈希表。来看看这个新的 `list_comp` 定义：

```
def list_comp(text, b)
  env = {}
  b.local_variables.each{|var| env[var.to_sym] = b[var] }
  ListComp::Parsers::Comp.parse(text).eval(env)
end
```

这个 `list_comp` 方法可以这样调用：

```
s = [1, 2, 3]
list_comp("[n.+(1) for n in s]", binding)
```

实际上，还有一种更有趣的 `Binding` 扩展，它允许你查看调用者环境（caller’s environment）中定义的值。这非常理想，因为它能让 `list_comp` 方法窥视自身作用域之外，并使用调用它的作用域中定义的值。

不幸的是，从 Ruby 1.8.5 开始，这个扩展不再有效。Ruby 社区可能会通过一些旨在从 Ruby 内部操纵 Ruby 内部机制的项目，最终恢复这项功能，但我不想深入探讨这些而让你分心。只需知道，如果你运行的是 Ruby 1.8.4 或更早版本，可以编写如下代码：

```
require 'extensions/binding'

def list_comp(text)
  ast = ListComp::Parsers::Comp.parse(text)
  Binding.of_caller do |rubyenv|
    env = {}
    rubyenv.local_variables.each{|var| env[var.to_sym] = rubyenv[var] }
    ast.eval(env)
  end
end
```

这段代码使用 `Binding.of_caller` 来捕获调用该方法的那个环境。由于其编写方式，`of_caller` 与一个代码块一起使用（你可以在 Ruby Extensions 网站上了解原因）。然后，你将捕获到的 Ruby 环境中的所有变量复制到一个哈希表中，作为你自己的环境使用。接着，你对 AST 进行 `eval` 求值！

这可以让你完全省略对绑定的调用。

`list_comp("[n.+(1) for n in s]")`

如果你经常使用这个功能，可能会考虑去掉推导式两边的方括号，因为它们并不是必需的。而对于一个完整的解决方案，你可能还需要添加数组和哈希字面量，或许还可以缓存之前解析尝试的结果。像 `+` 这样的中缀运算符可能也不错。但这些就留给你自己了！如果进展到那一步，你就已经为自己的完整 Ruby 解析器开了一个好头。

祝你好运！

### 总结

在本章中，你学习了使用 RParsec 解析器组合库进行解析的基础知识。你接触了文法（grammars），并了解了什么是自上而下解析器和递归下降解析器。然后你深入实践，实现了一个完整的 s 表达式解析器，它处理了所有基本的字面量类型，以及像引用（quoting）这样的额外功能。在这个过程中，你构建了一个相对通用的用于解析带引号字符串的组合子。接着，你转向解析列表推导式，并了解了解析 Ruby 方法调用所需的要素，以及如何避免使用左递归。你的解析器使用便捷的 Ruby `Struct` 类构建了一个可执行的抽象语法树。在整个过程中，你使用了测试驱动开发来帮助你编写可靠且准确的代码。

如果你正在寻找更多关于解析和 Ruby 的资料，以下网页（RParsec 和 Racc 的文档）可能对你有用：

[`docs.codehaus.org/display/JPARSEC/rparsec+overview`](http://docs.codehaus.org/display/JPARSEC/rparsec+overview)

[`i.loveruby.net/en/projects/racc/`](http://i.loveruby.net/en/projects/racc)

此外，大多数优秀的编译器书籍都会用一定篇幅来讲解解析技术。
由 Alfred V. Aho 和 Jeffrey D. Ullman 合著的 *《编译器设计原理》*（Addison-Wesley, 1977），被亲切地称为“龙书”，多年来一直是经典参考书，不过同一作者后来又出版了新版本 *《编译器：原理、技术与工具》*（Addison-Wesley, 2006, 第 2 版）。Andrew W. Appel 也出版了几本针对多种语言（虽然不包括 Ruby）的编译器书籍。

我希望本章已经为解析器的神秘魔法揭开了一角。归根结底，它们其实并没有那么难。你主要关注的是编程语言的解析（因为这很有趣！）。但请留意那些能让解析器使你工作更轻松的地方。解析器无处不在！



