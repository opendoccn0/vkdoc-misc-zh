# 章节 9：在 Ruby 中进行解析

这在维护性和可读性方面是一个巨大的胜利。但你可能还能做得更好一点！你可以使用 `Regexp.escape` 类方法来为你进行反斜杠转义。这实际上会转义所有常见的危险字符，甚至包括那些在字符类内部安全的字符。但由于这仍然是有效的，你可以像这样重写之前的代码：

`Special = Regexp.escape('+-*/=<>?!@#$%^&:~')`

`Symbol = regexp(/[\w#{Special}]*[A-Za-z#{Special}][\w#{Special}]*/)`  
`.map{|s| s.to_sym }`

注意，你不需要在减号或你添加的任何其他符号前加反斜杠。这是因为对 `Regexp.escape` 的调用为你完成了这项工作。你之前的所有测试都应该通过。你还应该添加一个测试，用于练习所有新添加的特殊字符。

## 解析值

你很快会再添加几个这样的字面量（到目前为止你有了数字和符号）。

但让我们首先使用 `alt` 组合子来收集你已经定义的这些字面量。测试应该确保 `Value` 同时接受数字和符号。

```ruby
def test_value
  assert_equal(:x, Value.parse('x'))
  assert_equal(7, Value.parse('7'))
end

def test_value_on_numbers
  assert_equal(:'4w4', Value.parse('4w4'))
end
```

911Xch09.qxd 10/31/07 3:11 PM Page 271  

**271**

以下是规则本身：

`Value = alt(Symbol, Number)`

`Symbol` 被列在前面，因为有效符号的子串可能看起来像数字。然而，由于 `Symbol` 必须包含至少一个字母字符的约束，如果找不到字母，`Number` 定义就会接管。

这是你的 s-表达式解析器的一个良好开端，但现在是时候考虑列表了。

## 解析列表并丢弃返回值

你可以先编写一个解析器来处理一系列 `Value` 匹配。它们将由普通的空白字符分隔，因为 s-表达式列表就是这样工作的。

这里有一个很棒的预构建的 `Parser` 方法可以帮助你。它叫做 `separated`，并接受一个参数来匹配重复类型之间的分隔符。这听起来可能有点奇怪，但即使在英语中，它也非常常见。当你在句子中列出一个列表时，你会用逗号和空格分隔每个项目。

你可以将其与内置的 `whitespaces` 解析器（它接受一个或多个空白字符）结合使用，来匹配你的序列。以下是测试代码：

```ruby
def test_values
  assert_equal([:x, 1], Values.parse('x 1'))
end
```

以下是实现：

`Values = Value.separated(whitespaces)`

就像 `map` 一样，`separated` 实际上返回一个新的解析器，该解析器被赋值给 `Values` 常量。

你几乎已经实现了列表！你只需要将 `Values` 类包裹在圆括号中。

```ruby
def test_list_empty
  assert_equal([], List.parse('()'))
end

def test_list_of_symbols
  assert_equal([:x, :y, :z], List.parse('(x y z)'))
end

def test_list_of_lists
  assert_equal([[:x], [:y, :z]], List.parse('((x) (y z))'))
end
```

911Xch09.qxd 10/31/07 3:15 PM Page 272  

**272**

你不仅要测试一个简单的符号列表，还要测试空列表和嵌套列表。为了让这些测试中的第一个开始通过，你需要定义一个 `List` 组合子。

`List = char('(') >> lazy{Values} << char(')')`

`char` 组合子只接受单个字符（`string` 组合子也同样有效）。但是 `>>` 和 `<<` 运算符是什么意思呢？

首先，你可以通过使用 `sequence` 组合子来避免使用移位和反移位运算符。`sequence` 解析器必须按顺序匹配每个组合子。默认情况下，`sequence` 返回最后一个匹配项作为结果。在这种情况下，那将是一个右括号。这不太有用。

然而，如果你通过一个代码块来调用 `sequence`，所有匹配项都会被传入作为参数，并且代码块的返回值会被用作解析器的返回值。所以要在之前的代码中使用 `sequence`，你需要这样写：

`List = sequence(char('('), lazy{Values}, char(')')){|lparen, values, rparen| values }`

换句话说，你会丢弃括号匹配的结果，只保留 `Values` 列表。

你使用 `>>` 和 `<<` 运算符做的正是同样的事情。这些运算符中的每一个都会产生一个新的解析器，该解析器必须按正确的顺序匹配组合起来的解析器。

然而，由 `<<` 产生的解析器返回第一个合并解析器的结果。由 `>>` 产生的解析器返回第二个合并解析器的结果。你可以把这些理解为“使用下一个的结果”或“使用我的结果”。

所以，你使用这两个运算符定义的列表会丢弃括号，只返回 `Values` 结果。这留下了一个最后的问题。`lazy` 方法是做什么的？为什么你把 `Values` 包裹在一个代码块里面？

## 使用惰性组合子

当你思考支持嵌套列表需要做什么时，`Values` 被包裹在 `lazy` 组合子和代码块中的原因就变得清晰了。让我们看看整体代码：

```ruby
module SExpressionParser
  extend Parsers

  Integer = integer.map{|x| x.to_i }
  Float = number.map{|x| x.to_f }
  Number = alt(Float, Integer)
  Special = Regexp.escape('+-*/_=<>?!@#$%^&:.~')
  Symbol = regexp(/[A-Za-z#{Special}][\w#{Special}]*/).map{|s| s.to_sym }
  List = char('(') >> lazy{Values} << char(')')
  Value = alt(List, Number, Symbol)
  Values = Value.separated(whitespaces)
end
```

你需要 `List` 成为一个 `Value`，但同时你也需要 `List` 由 `Values` 组成。然而，Ruby 不允许你在 `List` 定义中写入 `Values`，因为你还没有定义 `Values`！问题出现是因为定义是递归的，并且你正在使用 Ruby 常量。你可以通过惰性地伪造其中一个连接来解决这个问题。`lazy` 方法正是做到这一点，并确保 `Values` 常量在调用时才会被查找。

你可以通过将每个定义包装在一个方法中而不是将它们存储在常量中来实现类似的效果。方法体总是惰性的，所以这个问题不会出现。但是，那样的话，你也会为每次解析尝试浪费地创建新的解析器对象。你可能有一些理由想这样做；但是这个解析器的需求要简单得多，所以使用常量就可以了。

## 解析你的第一个 S-表达式到文件结束标记

你马上会再添加一些细节，但实际来说，你现在已经有了一个可以工作的 s-表达式解析器。恭喜！让我们给模块添加最后一行代码。

`Parser = Values << eof`

通过这一行，你创建了一个主 `Parser` 对象。所有实际的解析都应该通过这个对象进行。你甚至可以为了便利，将其包装在一个模块级别的 `parse` 方法中。

```ruby
def self.parse(text)
  Parser.parse(text)
end
```

`eof` 是一个组合子，它要求所有输入必须已被消耗完，这样特定的输入字符串才会被认为已有效解析。这是最终结果！

`SExpressionParser.parse("(+ 1 (- 5 3))")` ➤ `[:+, 1, [:-, 5, 3]]`

太棒了！让我们继续添加一些其他常见功能。

## Lisp 中的引用

几乎所有 Lisp 变体都允许你在值前面加上一个单引号，以防止它被求值。在底层，这有时会被转换为 `quote` 特殊形式的调用。

```ruby
def test_quoted
  assert_equal([:quote, :foo], Quoted.parse("'foo"))
end

def test_quoted_double
  assert_equal([:quote, [:quote, :foo]], Quoted.parse("''foo"))
end

def test_quoted_complicated
  assert_equal([:quote, [:foo, [:quote, :baz]]], Quoted.parse("'(foo 'baz)"))
end
```

测试从对一个引用符号的简单测试开始。然后测试一个被两次引用的符号。最后，它们尝试引用一个包含一个符号和一个引用符号的列表。在每种情况下，你期望引号被转换为对 `quote` 形式的调用。



以下是具体做法：你需要使用 `char` 匹配单引号字符，然后使用 `>>` 丢弃其返回值。由于 `Quoted` 将是一个 `Value`，但同时也会用到 `Value`，因此你需要再次使用 `lazy`。此外，匹配结果必须用特殊的引用形式括起来。（嗯，实际上，只有当结果被输入到 Lisp 解释器时，这才会成为一个调用；否则，它只是列表中的元素。）

`Quoted = char("'") >> lazy{Value}.map{|value| [:quote, value] }`

为了使其正确地成为一个 `Value`，你需要添加以下内容：

`Value = alt(Quoted, List, Number, Symbol)`

现在唯一缺少的就是对字符串字面量的正确处理。

## 解析字符串字面量

S 表达式字符串由双引号括起来，但其中也可以包含反斜杠转义字符。这些转义让你可以在不结束字符串的情况下写入另一个双引号，以及表示换行符、制表符等。

**注意** 你将使用 Ruby 特殊的 `%q{}` 引用运算符，以避免混淆：在由引号括起来的 Ruby 字符串内部编写用引号括起来的 S 表达式字符串。

```
def test_string
  assert_equal('foo bar', String.parse(%q{"foo bar"}))
end

def test_string_escape
  assert_equal('a', String.parse(%q{"\a"}))
end

def test_string_escape_quote
  assert_equal(%q{"}, String.parse(%q{"\""}))
end
```

如你所见，即使是引号标记本身也可能难以解读。在第一个测试中，你解析的是一个由 `%q{}` 引用的 Ruby 字符串，它包含一个由双引号构建的 S 表达式字符串。然后将其与一个用单引号代替 `%q{}` 的答案进行比较（因为当字符串实际上不包含引号时，常规引号更易读）。

在第二个测试中，你可以看到转义是有效的，尽管是针对一个没有特殊含义的字符。由于 `a` 没有特殊含义，你只需直接传递它，就像你在第三个测试中对转义双引号所做的那样。完成这部分功能后，你可以考虑添加对 `\n` 和 `\t` 的转换。

以下是实现字符串的首次尝试：

```
Escape = (string('\\') >> any)

Quote = string("'")

NotQuote = not_string("'")

String = (Quote >> (Escape|NotQuote).many << Quote).map do |charseq|
  charseq.map{|charnum| charnum.chr }.to_s
end
```

`Escape` 后面可以跟任何其他字符。它们作为一个整体被消耗，反斜杠被丢弃。当你添加制表符和换行符处理时，可以轻松地在这里通过一个 `map` 块来实现。

由于你会用到它两次，因此将为处理双引号的解析器定义一个 `Quote` 常量。你还需要定义一个处理除引号之外所有内容的解析器。

`String` 定义本身因此变得异常简单。一个 `Quote` 后面跟着一系列 `NotQuote` 或 `Escape` 组成的内容，最后以另一个 `Quote` 结尾。你再次使用 `>>` 和 `<<` 运算符来丢弃你不关心的匹配数据。并使用 `many` 方法定义重复，该方法默认接受解析器的 0 次或多次匹配。

现在剩下的工作就是将字符串重新组合起来。`many` 方法默认返回一个数组。匹配的文本以字符编号的形式返回，因此你需要将每个字符编号转换为包含该字符的字符串，然后使用 `to_s` 将它们拼接在一起。

现在所有测试都通过了，但我发现这段代码有些凌乱。

## 抽象字符串解析

如果将字符串解析重写为 `Parsers` 中的一个方法，该方法使用指定的引号和转义符号生成一个解析器，会怎样？此时也是添加我提到的转义转换的好时机。

考虑一下这个辅助方法：

```
module Parsers
  def stringer(opener, closer=nil, translate={})
    closer = opener if closer.nil?

    escape = (string('\\') >> any).map do |charnum|
      escaped = charnum.chr
      translate[escaped] || escaped
    end

    open = string(opener)
  end
```


`close = string(closer)`

`other = not_string(closer).map{|charnum| charnum.chr }`

`string = (open >> (escape|other).many << close).map {|strings| strings.to_s }`

`end`

`end`

`stringer` 方法的作用与上一个示例几乎完全相同。你所做的两个改动涉及开引号和闭引号的分离，以及转义转换机制。允许不同的开闭引号在几乎不增加成本的情况下提供了些许灵活性。这将让你能够支持类似 Ruby 风格的词列表。

**提示** Ruby 词列表的写法是 `%w{one two three}`，会被转换成 `["one", "two", "three"]`。

它们以 `%w{` 开头，以 `}` 结尾，结果会根据空白符进行分割。

`stringer` 方法还允许你省略闭引号，因为许多字符串系统使用同一个字符作为开闭引号。转换操作发生在对转义的 `map` 语句中。如果找到了转换项，则使用转换后的字符代替原字符；但如果未找到转换项，则直接返回原字符。由于转换是在实际字符串上进行的，因此将字符编号到字符的转换提前到流程中（即 `escape` 和 `other` 的定义中）是合理的。

你可以使用以下代码替换之前多部分的 `String` 定义：`String = stringer(%q{"})`。

或者如果你想添加一些转义转换，可以这样做：

`String = stringer(%q{"}, %q{"}, "n" => "\n", "t" => "\t")`

现在你只需将 `String` 设为正确的 `Value`。

`Value = alt(Quoted, List, String, Number, Symbol)`

你已经实现了一个完整的 s 表达式解析器！

## 投入运用

你一直在对解析器进行单元测试，所以应该对其实际运行效果相当有信心。现在我们再加一个系统测试，就此收工。

**注意** 单元测试旨在验证软件系统中的某一个组件，而系统测试则旨在整体性地测试软件。

通常你可能需要几个系统测试，但下面这一个就能很好地测试整个解析器系统。

```
def test_system
  assert_equal([[:*], [:quote, [:a3e, :b, :c]], :b, "a\nstring", [:add, 4, 5.5]],
    Parser.parse("(*) '(a3e b c) b \"a\\nstring\" (add 4 5.5)"))
end
```

至此，s 表达式部分就完成了。

## 解析列表推导式

在讨论列表推导式是什么之前，我想先说明一下，它们并不太适合 Ruby。我稍后会讨论原因，先来介绍列表推导式的基础知识。

*列表推导式*是一种特殊的语法结构，用于从列表中选择和转换值。列表推导式出现在 Python、Haskell、Erlang 以及新版 C# 等语言中。

我并非反对从数组中进行值的转换和选择本身。但是 Ruby 已经拥有非常简洁的匿名闭包语法，将列表推导式加入到 Ruby 核心语言中只会增加语法复杂性，而没有任何实际好处。

比较下面的 Python 和 Ruby 代码。这是 Python 版本：

```
results1 = [thing.transform() for thing in things]
results2 = [thing.transform() for thing in things if thing.valid()]
```

这是 Ruby 版本：

```
results1 = things.map{|thing| thing.transform }
results2 = things.select{|thing| thing.valid? }.map{|thing| thing.transform }
```

如你所见，在仅进行转换的情况下 Ruby 代码稍短，而在进行选择/转换的情况下则稍长。两者都非常易读，且功能相同。

Python 示例迫使我问自己一个令人不适的问题：为什么只有转换和选择拥有自己的特殊语法？Ruby 对简洁匿名闭包的更通用用法最终更具灵活性。

话虽如此，很多人确实很喜欢列表推导式，所以如果能在 Ruby 中支持它们，岂不是很好？更棒的是，如果能把它们作为一个简单的插件来支持呢？更不用说，列表推导式需要特殊语法，那意味着需要解析！这是下一个完美的项目，因为它需要更复杂的解析。

不过，要提醒一下：这会是一个稍微复杂的示例。我会忽略掉大量完整的 Ruby 语法来限制范围。我不会处理块、类或大多数控制结构。但即使有这些限制，你至少也需要允许方法调用以及数字和字符串等字面量。在这个过程中，你还会学到一些解析理论。准备好了吗？

### 制定计划

实际上你可以重用不少前面 s 表达式解析器的代码。`Integer` 和 `Float` 组合子保持不变。单引号和双引号字符串可以使用 `stringer` 辅助函数在一行内定义。

Ruby 中的符号略有不同——它们有一个前导冒号（`:`）——但你会希望保留一个类似于 Lisp 符号的概念。你将改用 `Word` 组合子来解析这些没有前缀的词。这些词将用于方法名和变量名。

**注意** Ruby 对变量名的规则比我这里将要使用的更严格一些。

棘手的部分在于如何把它们组合在一起（好吧，还有方法调用）。方法调用会出奇地复杂，但在这个过程中你会学到一些关于递归下降解析器的非常重要的经验。

你还将使用抽象语法树（AST）。AST 是一个相互连接的对象树，代表编程语言的结构。这个树可以以多种方式使用。它可以像 Ruby 自身的内部 AST 一样被解释执行，编译成原生代码，进行断言分析，或通过重组进行优化。你将解释执行 AST 来运行列表推导式。

### 创建抽象语法树节点

默认情况下，你的节点将不关联任何行为。它们只需要容纳其子节点的槽位。如果你愿意，以后可以使用 Ruby 的开放类机制为它们添加方法。

与其为每个节点创建新类，不如利用 Ruby 内置的 `Struct` 类。`Struct` 提供了一种直接的方式来声明带有槽位的类。下面是一个简单示例：

```
Struct.new("Example", :one, :two)
example = Struct::Example.new(1, 2)
example.one ➤ 1
example.two ➤ 2
```

但这还不是你想要的。首先，你可能不希望你的节点存在于 `Struct` 的命名空间中。其次，你可能希望有一个公共基类，以便在需要时为所有节点添加功能。事实证明，只需继承 `Struct` 即可获得这一切。

```
module ListComp
  class AST < Struct; end
  AST.new("Symbol", :value)
  AST.new("Integer", :value)
  AST.new("Float", :value)
  AST.new("String", :value)
  AST.new("Variable", :name)
  AST.new("Call", :target, :method_name, :args)
  AST.new("Comprehension", :transform, :name, :source, :conditional)
end
```

`AST` 应该能让你基本了解在解析器中需要处理什么。

### 重用上一个解析器的组合子

你应该将所有代码放在 `ListComp` 模块下，包括 AST 和解析器组合子。为了避免混乱，我们将解析器组合子放在一个单独的 `Parsers` 子模块中。不幸的是，如果不小心，这个名称会“遮蔽” RParsec 的 `Parsers` 模块，从而阻止你访问真正的模块来扩展它。你可以通过将 `Parsers` 的引用保存到一个名为 `ParsersAlias` 的常量中来解决这个问题。

```
require 'rubygems'
require 'rparsec'

module ListComp
  ParsersAlias = Parsers
  module Parsers
    extend ParsersAlias
    _ = whitespaces
    Special = Regexp.escape('+-*/_=<>?!@#$%^&:~')
  end
end
```



`Word = regexp(/[A-Za-z#{Special}][\w#{Special}]*/).map{|s| s.to_sym }`

`Symbol = string(":") >> Word.map{|x| AST::Symbol.new(x) }`

`Integer = integer.map{|x| AST::Integer.new(x.to_i) }`

`Float = number.map{|x| AST::Float.new(x.to_f) }`

`Number = longest(Integer, Float)`

`String = stringer('"').map{|x| AST::String.new(x) }`

`String1 = stringer("'").map{|x| AST::String.new(x) }`

`String2 = stringer('"', '"', "n" => "\n", "t" => "\t").map{|x| AST::String.new(x) }`

`Variable = Word.map{|x| AST::Variable.new(x) }`

`Literal = alt(Symbol, Number, String1, String2, Variable)`

`end`

`end`

你可以直接复用上一节的测试用例，因此这里不再赘述。不过请注意，我用下划线创建了一个超级简短的空白字符别名。正如你之后会看到的，这样做的可读性很棒。

## 解析列表推导式语法

为了添加对 `"for"` 和 `"in"` 的语法支持，你需要提供一些结构。

`Expr = Literal`

`For = string("for")`

`In = string("in")`

`If = string("if")`

`Conditional = If >> _ >> Expr`

`Iteration = sequence(Expr, _, For, _, Word, _, In, _, Expr) do`  
`|transform, w1, f, w2, name, w3, i, w4, source|`  
`AST::Comprehension.new(transform, name, source)`  
`end`

`CompBody = sequence(Iteration, (_ >> Conditional).optional) do |comp, cond|`  
`comp.conditional = cond`  
`comp`  
`end`

`Comp = char("[") >> CompBody << char("]") << eof`

目前，你将 `Literal` 赋值给了 `Expr`。稍后你需要添加方法调用并修改这个定义，但现在这样是可行的。`For`、`In` 和 `If` 都匹配与其同名的字符串。`Conditional` 的作用是解析推导式末尾可选的 `if` 语句。

看到下划线是如何让代码比在所有地方都写空白字符更具可读性的吗？

`Iteration` 部分代表了推导式中的主要循环部分。像这样将其分离出来，便于测试。正如你从代码块中看到的，你忽略了解析器的许多匹配项。这次你不能使用 `>>` 和 `<<` 运算符，因为你想要获取多个值，但你可以改用代码块来丢弃除转换结果、变量名和源表达式之外的所有匹配项。

然后，`CompBody` 负责将 `Iteration` 和可选的 `Conditional` 连接起来。如果没有找到 `Conditional`，则 `cond` 为 `nil`。无论哪种情况，你只需在 `AST::Comprehension` 对象上设置 `conditional` 属性并返回它。`Comprension` 节点上的任何方法都需要支持可能为 `nil` 的 `Conditional` 属性。

最后，也是很重要的一点，你将 `Comprehension` 放在方括号内，并要求其后紧跟字符串结尾。

如果你打算将该组件用作整个编程语言解析器的一部分，你应该去掉 `eof`。但由于你解析的每个字符串应该只包含一个列表推导式而别无他物，因此在这里加上它是正确的做法。

## 测试部分实现

以下是一些用于测试的代码：

```
def test_conditional
  assert_equal(AST::Integer.new(1), Conditional.parse("if 1"))
end

def test_iteration
  transform = AST::Variable.new(:thing)
  name = :thing
  source = AST::Variable.new(:things)
  answer = AST::Comprehension.new(transform, name, source)
  assert_equal(answer, Iteration.parse("thing for thing in things"))
end
```

你可以看到 `Conditional` 和 `Iteration` 解析器组合子都正常工作。下面的测试证明整个系统能够协同工作！

```
def test_comp_simple
  transform = AST::Variable.new(:thing)
  name = :thing
  source = AST::Variable.new(:things)
  cond = AST::Variable.new(:thing)
  answer = AST::Comprehension.new(transform, name, source, cond)
  assert_equal(answer, Comp.parse("[thing for thing in things if thing]"))
end
```

请注意，解析器期望的名称是原始符号，而不是 `AST` 类型。这是因为这些名称不属于语法树的一部分，它们只是关于将迭代变量注入到哪个槽位的信息。



