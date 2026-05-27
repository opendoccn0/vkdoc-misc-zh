# Ruby 中的解析

因此，一个 `Soup` 由一个 `Meat` 后跟一个空格，再跟一个 `SoupType` 组成，如下所示：`Food ➤ Soup`
`Soup ➤ Meat " " SoupType`
`Meat " " SoupType ➤ "Turkey" " " SoupType`
`"Turkey" " " SoupType ➤ "Turkey" " " "Noodle"`

这是一个如何使用语法来生成有效字符串的示例。但是，如何检查一个字符串是否符合某个语法呢？这基本上就是反向操作！
`"Turkey Noodle" ➤ Meat " " SoupType`
`Meat " " SoupType ➤ Soup`
`Soup ➤ Food`

许多解析系统都被设计成能够接受与此非常相似的符号表示法中的语法。最著名的系统可能是 `YACC`。`YACC` 是 `Yet Another Compiler Compiler`（另一种编译器编译器）的缩写，它将与此类似的语法转换为用于解析器的 C 代码。

Ruby 有自己的基于类似原理的库。它名为 `Racc`，也非常酷。你不会在本章中使用 `Racc`（因为它独立的语法语法和对原生代码核心的依赖使其略显复杂）。相反，你将使用优秀的 `RParsec` 库。

## 递归下降解析

是什么让一个解析器成为递归下降解析器？首先，它必须由递归组件构成。并且，它还必须是一种称为*自顶向下*（因此得名*下降*）的解析器。你对“递归”一词很熟悉，但自顶向下是什么意思？

自顶向下的解析器利用其对语法可接受状态的了解，来跟踪哪些可能的规则可能已被应用以产生输入。当然，如果你进入了一个不可能由该语法产生的状态，你会立即知道该输入不是该语法的产物。

递归下降解析器可以根据它们是否总能判断输入的特定部分属于哪个产生式规则，还是有时需要猜测然后再更改决定，来进一步细分。更改决定被称为*回溯*。回溯功能强大，但它会带来性能和复杂性上的代价。编写递归下降解析器的方法有很多种。只要你拥有函数和基本数据类型，你总是可以手动构建一个递归下降解析器。

但是解析器组合子让生活变得更加简单！解析器组合子可以轻松地组合起来形成更大的组件。解析器组合子库是一个工具包，提供了有用的基本组件，你可以在此基础上构建你自己的解析器组件（并最终构建一个完整的解析器）。所有常见的匹配类型，如“序列”、“选择”、“可选”和“重复”，都包含在内。最重要的是什么？因为解析器组合子框架通常将组合子作为语言中的一等值直接编写，所以不需要特殊的语法文件。这也使得动态生成和操作它们以实现非常强大的效果变得容易。

最著名的解析器组合子库可能是 `Parsec`。它用 Haskell 实现，吸引了许多极客和学术界的关注。`Parsec` 催生了许多移植版本，包括 `JParsec` 以及你将要用到的工具——`RParsec`！

## RParsec

那么，在 Ruby 中使用解析器组合子库的代码看起来是什么样子呢？它看起来是这样的：

```ruby
require 'rubygems'
require 'rparsec'
include Parsers

Space = string(" ")
With = string("with")
On = string("on")
Swiss = string("Swiss")
Cheddar = string("Cheddar")
Rye = string("Rye")
Wheat = string("Wheat")
Chili = string("Chili")
Noodle = string("Noodle")
Chicken = string("Chicken")
Turkey = string("Turkey")

Cheese = alt(Cheddar, Swiss)
Bread = alt(Wheat, Rye)
SoupType = alt(Noodle, Chili)
Meat = alt(Chicken, Turkey)

RepeatCheese = sequence(Space, With, Space, Cheese).many
Sandwich = sequence(Meat, Space, On, Space, Bread, RepeatCheese)
Soup = sequence(Meat, Space, SoupType)
Food = alt(Soup, Sandwich) << eof
```

这有点让人不知所措，但我已尝试将其分成几个部分以便于阅读。

前几个组合子是使用 `string` 方法创建的。此方法返回一个解析器，该解析器匹配传入的确切字符串。实际上，这个组合子本身是 `AreParser` 类的一个实例，这是一个仅当输入的开头与其存储的值之一相同时才匹配的解析器。`string` 方法只是一个便利方法，你可以将其混入当前的命名空间（通过那个 `include` 行），它将创建一个你可以使用的实例。

你可以像这样亲自尝试：

```ruby
Food.parse("Chicken Noodle")
Food.parse("Turkey Chili")
Food.parse("Turkey on Rye")
Food.parse("Chicken on Wheat with Cheddar")
Food.parse("Chicken on Wheat with Cheddar with Swiss")
Food.parse("This will fail!")
```

## 解析 S-表达式

在上一章中，你使用了 `sexp` RubyGem 来将 Lisp 代码转换为 s-表达式。想看看它是如何工作的吗？实际上，`sexp` gem 就是使用解析器组合子实现的！

### 重温 S-表达式

这里快速回顾一下 s-表达式是什么样子的。数字和字符串字面量的解析方式与 Ruby 解析它们的方式大致相同。裸词被解释为符号，列表由括号内以空格分隔的这些值中的任何一个组成。它们看起来是这样的：

```lisp
(define ignore (lambda (x) 4.0))
```

### 解析整数

你可以创建一个名为 `SExpressionParser` 的模块来包含你所有的组合子对象。从最简单的规则开始，即把字符串转换为 `Integer` 的规则。

```ruby
require 'rubygems'
require 'rparsec'

module SExpressionParser
  extend Parsers

  Integer = integer.map{|x| x.to_i }
end
```

如你所见，你需要 require `rparsec` gem，然后 extend `Parsers` 模块。这使得 `Parsers` 中的所有便利方法都可用。这些方法将帮助你实例化构建解析器所需的所有预构建的解析器组件。该模块包含从匹配确切文本的简单解析器到像 `integer` 这样知道解析数字规则的智能解析器的一切。

前面的 `integer` 方法实际上正在使用以下正则表达式 `/\d+(?!\w)/` 创建一个 `RegexpParser` 实例，如果你了解正则表达式，它匹配一系列后面不紧跟任何标准单词字符的数字。

但是末尾的 `map` 调用是做什么的呢？它将解析器匹配到的文本转换为新的内容。嗯，某种程度上是这样。你在这里看到的内容要稍微复杂一些。代码实际上并不是在调用 `map` 时进行转换。相反，它返回一个新的解析器对象。这个解析器就像调用 `map` 的解析器一样，只是它知道在最终调用解析器时如何进行转换。

需要记住的是，你正在编写的解析器代码都不是命令式的。它是声明式的，因此你可以在解析器组合子上调用的大多数方法实际上都会返回一个新的 `Parser` 实例。

> **注意** 对于这样一个优秀的库来说，`RParsec` 在命名空间方面非常随意。它的解析器类直接安装在根命名空间中。作为库的作者，尽量不要这样做。

### 对一切进行单元测试

完整的解析器是出了名的复杂代码。如果没有一套严肃的测试套件来将最终产品与之对比，编写解析器简直就是疯了。不幸的是，一些解析技术使得单元测试变得困难，因为它们正确行为依赖于一整套规则。一个错误可能导致错误在多个位置出现。解析器组合子的一个伟大特性是，每个规则总是可以被孤立地考虑，因此测试很容易！

```ruby
require 'test/unit'
require 'sexp'

class SExpressionParserTest < Test::Unit::TestCase
  include SExpressionParser

  def test_int
    assert_equal(45, Integer.parse('45'))
  end

  def test_int_fail
    assert_raises(ParserException) { Integer.parse('not an integer') }
  end
end
```

那么，别再找借口了，是时候看看它是否真的能运行了。一如既往，最好的验证方法就是编写测试！你将使用 `Test::Unit`，并将单元测试保存在独立的文件中（如果你将第一个文件命名为 `sexp.rb`，那么或许可以将此文件命名为 `test_sexp.rb`）。简单来说，一个 `Test::Unit` 测试套件至少包含一个 `Test::Unit::TestCase` 的子类。

在该对象上声明的任何方法都会在文件运行时被执行。如你在以下代码中所见，`TestCase` 提供了许多易于使用的断言方法。

对于复杂的测试套件，每个测试可以拥有自己的类，并利用方法来初始化特殊的数据结构等。但就目前而言，每个测试对应一个方法就足够了。

通过在 `SExpressionParserTest` 模块中引入 `SExpressionParser`，你可以直接访问该模块内部定义的值。这能让你少打很多字！当你在 `test_int` 方法中引用 `Integer` 时，你实际上引用的是 `SExpressionParser::Integer` 类，而不是 Ruby 核心的 `Integer` 类（如果你输入 `7.class` 得到的就是后者）。运行此文件应该会告诉你两个测试都通过了。注意，你为成功和失败两种情况都编写了测试。对于复杂的规则，拥有更多测试用例的情况并不少见。

从现在开始，我将交错编写测试代码和解析代码。要判断某段代码属于哪个文件（解析器还是测试套件）应该不难，因为测试方法都会以 `test_` 开头。我也不会使用完全限定的模块和类语法（即每个方法都清晰地放在开放的模块或类内部），因为这会显著增加代码长度，却几乎没有实际价值。

> **注意：** 在 `SExpressionParser` 的剩余部分，你将采用一种称为测试驱动开发的编程风格。你甚至会在开始编写代码之前，就为每个代码单元编写测试。这个过程能够产生极其可靠的软件，因为你在编写代码之前就已经定义了代码的行为（通过测试）。这种方法并非在所有地方都适用。如果你正在探索一个新的问题领域并不断重写代码，测试驱动开发可能会让你抓狂（并让你的速度慢如蜗牛）。但对于像解析这样定义明确的问题领域，它非常有效。

## 解析浮点数

遵循使用测试驱动开发的决策，这里为你尚未编写的 `Float` 解析器提供一些测试。

```ruby
def test_float
  assert_equal(4.5, Float.parse('4.5'))
end

def test_float_fail
  assert_raises(ParserException) { Float.parse('not a float') }
end
```

以下是实际进行解析的代码。

```ruby
Float = number.map{|x| x.to_f }
```

不出所料，它看起来很像整数示例。该规则是由一个预构建的解析器类型构造而成的。

## 在不同数字类型之间进行选择

你希望下一个规则（`Number`）能够根据是否存在小数点来接受 `Integer` 或 `Float`。

```ruby
def test_number
  assert_equal(4.5.class, Number.parse('4.5').class)
  assert_equal(45.class, Number.parse('45').class)
end
```

看到没？你可以将任意一种数字类型传入 `Number`，并得到正确的类型返回。

这实际上有点棘手。既然你已经见过 `alt` 解析器的使用，不妨从这里开始。

```ruby
Number = alt(Integer, Float)
```

你希望它能匹配 `Integer` 或 `Float`，但这里有个小问题。

让我们运行测试。

失败了！为什么？你的 `Float` 被解析成了 `Integer`。除非你强制解析器要求字符串结束，否则它总可以留下它不想要的输入不进行消费。因此，你的 `Integer` 组合子匹配了 `4.5` 前面的 `4`，并将 `.5` 留给下一个解析器去接受或拒绝。

不幸的是，调换顺序也无济于事！因为你用 `number` 定义了 `float`，所以它也能匹配整数（而不仅仅是浮点数）。一种解决方案是只使用 `number`，并根据是否存在小数点返回不同的值类型（整数或浮点数）。不过，我喜欢使用两个不同的组合子，而且你可以让这种方法奏效。

```ruby
Number = longest(Integer, Float)
```

`longest` 解析器总是选择消费输入最多的那个解析器。因此，它会选择 `Integer`，除非它也能匹配为 `Float` 并消费更多字符。

这解决了问题。

那么，对于 S 表达式，你还需要解析其他什么东西呢？符号怎么样？

## 使用正则表达式解析符号

回忆一下，Lisp 符号就是纯粹的单词。

```ruby
def test_symbol_simple
  assert_equal(:foo, Symbol.parse('foo'))
end

def test_symbol_tricky
  assert_equal(:+, Symbol.parse('+'))
end

def test_number_letter_number
  assert_equal(:'4w4', Symbol.parse('4w4'))
end

def test_symbol_no_leading_numbers
  assert_raises(ParserException) { Symbol.parse('4word') }
end

def test_symbol_fail
  assert_raises(ParserException) { Symbol.parse('4') }
end
```

你可以从 `Parsers` 模块的 `word` 方法开始。开箱即用，它处理一串字母。

```ruby
Symbol = word.map {|x| x.to_sym }
```

但这只能让你通过部分测试。如果你打算将这个解析器用于 Lisp 代码，你将需要能够处理像 `+` 和 `make-array` 这样的符号。你不能只匹配字母。没有现成的预构建组合子能实现这一点，所以你必须自己组装一个。你可以使用 `string` 方法为每个你想要的额外字符定义一个精确匹配，然后组合一个 `alt` 解析器，使其既能接受普通字母，也能接受你的任何符号。然后你可以使用 `repeat` 来收集一系列这样的字符。但是，哇，这听起来太痛苦了。

相反，直接使用正则表达式解析器。这是第一次尝试：

```ruby
Symbol = regexp(/\w+/).map{|x| x.to_sym }
```

不幸的是，`\w` 表示一个单词字符，它可以是字母或数字！符号中包含数字不是问题，但你希望它们至少包含一个字母字符或一个符号（否则，它们会被解析成数字）。你可以像这样重写：

```ruby
Symbol = regexp(/[\w]*[A-Za-z][\w]*/).map{|s| s.to_sym }
```

但如果你想要特殊字符，你需要手动添加它们。并且值得注意的是，在正则表达式中使用非字母数字字符时要小心。其中许多字符在那里有特殊含义。

不过，有趣的是，许多这些特殊含义在字符组（描述可接受匹配的方括号）内部会被忽略。

因此，虽然 `+` 和 `*` 通常需要转义，但在字符组内部你只需要担心 `-` 和 `/`。

```ruby
Symbol = regexp(/[\w+\-*\/]*[A-Za-z+\-*\/][\w+\-*\/]*/).map{|s| s.to_sym }
```

当然，你希望添加更多特殊字符，而不仅仅是基本的数学运算符。在两组字符组中维护三个独立的列表很快会变得痛苦不堪。所以，利用 Ruby 的字符串插值功能，避免重复自己。

```ruby
Special = '+\-*/'

Symbol = regexp(/[\w#{Special}]*[A-Za-z#{Special}][\w#{Special}]*/).map{|s| s.to_sym }
```