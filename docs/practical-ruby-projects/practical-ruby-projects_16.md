# 排版后的文本

`newenv.define(sym, value)`

`end`

`@code.map{|c| c.lispeval(newenv, newforms) }.last`

`end`

`end`

让我们在修改后的解释器中重新运行之前的示例。

```
(define a (lambda () (defmacro myquote (lambda (thing) (list (quote quote) thing))) (myquote b)))
```

```
(myquote b) ➤ 错误：符号 myquote 没有值
```

```
(a) ➤ b
```

```
(myquote b) ➤ 错误：符号 myquote 没有值
```

这次，`myquote` 宏仅在其被定义的函数内部可用。不幸的是，这种技术存在与闭包相同的作用域问题。在以下代码中定义的 `defmacro` 是一个闭包，但在同一作用域内会影响该闭包。

**第 8 章 ■ 用 Ruby 实现 Lisp**

```
(define example (lambda () (define closure (lambda () (myquote b))) (defmacro myquote (lambda (thing) (list (quote ➤
quote) thing)))
closure))
```

```
((example)) ➤ b
```

尽管 `myquote` 宏是在闭包之后定义的，但闭包仍然受到了它的影响。我早些时候提到的技术，比如在连续表达式之后创建新的链式环境，如果将其扩展为对形式和环境执行相同的操作，就能解决这个问题。但如前所述，这会给解释器增加一些复杂性。相反，你可以借鉴其他 Lisp 语言中的一个结构，名为 `letmacro`。正如 `let1` 允许你定义局部绑定一样，`letmacro` 允许你定义局部宏。不幸的是，你不能直接使用将 `let1` 转换为 `lambda` 表达式的老技巧。值得庆幸的是，在 Ruby 中直接实现 `letmacro` 并不太难。

```
:letmacro => lambda{|env, forms, binding, body|
  name = binding.car
  func = binding.cdr.car.lispeval(env, forms)
  newforms = Env.new(forms)
  newforms.define(name, lambda{|env2, forms2, *rest| func.call(*rest).lispeval(env, ➤
forms)})
  body.lispeval(env, newforms)
},
```

宏的名称是绑定对的第一部分，而实现该宏的函数则在你评估绑定对的第二部分时可用。你创建了一个新的形式环境，并向转换过程注册了一个 `lambda` 表达式，然后使用新的形式环境评估主体。这就得到了 `letmacro`：

```
(letmacro (myquote (lambda (thing) (list (quote quote) thing))) (myquote b))
```

```
(myquote b) ➤ 错误：符号 myquote 没有值
```

这就是词法宏的全部内容。

## 与 Ruby 互操作

好吧，你提供了一些基本函数来操作数字，但没有为用户提供任何操作字符串的函数。而且，你也没有简单的方法来向解释器添加对象，比如文件或网络套接字。

你可以为每个字符串操作添加基本函数，并创建像 `substring` 或 `newfile` 这样的名字来创建对象。但这会很繁琐。让我们把目标定得更高一些。

### 打开通往 Ruby 的窗口

由于所有 Ruby 对象在解释器中已经是有效的值，让我们提供一个通往 Ruby 世界的窗口。你将把它定义为一个特殊形式，这样 Ruby 对象的名称就不需要被引用了。

```
:ruby => lambda {|env, forms, name|
  Kernel.const_get(name)
},
```

你可以用这个来从 Ruby 基础命名空间中检索常量（比如类）。

```
(ruby Integer) ➤ Integer
```

如果不能向这些对象发送消息，它们就不是很有用。

### 发送消息

你需要一个发送消息的好约定。你可以将函数命名为类似 `send`，但如果你要反复输入它，一个单字符符号可能是更好的名字。让我们把方法命名为 `!`。

```
(! object message param1 param2)
```

你可以极其简单地实现消息发送原语。你还会把它做成一个特殊形式，这样消息名称就不需要被引用了。

```
:"!" => lambda {|env, forms, object, message, *params|
  object.lispeval(env, forms).send(message, *params.map{|p| p.lispeval(env, forms)})
},
```



首先，它会对对象和所有参数进行求值，然后调用 Ruby 的 `send` 方法来触发对象上的对应方法。这使你能够编写如下代码：

```
(define f (! (ruby File) open "lisp.rb"))

(define lines (! f readlines))

(! f close)
```

遗憾的是，当你尝试与 `lines` 交互时，会遇到一个问题。

```
(car lines) ➤ ERROR: undefined method `car' for #<Array:0x50a5a0>
```

不出所料，Ruby 方法返回了一个数组。大多数类型在 Ruby 和你的 Lisp 解释器之间是共享的，但在 Lisp 侧，最好与 cons 单元而不是数组进行交互。你可以修改你的 `!` 特殊形式来使用之前定义的 `consify` 方法。

```
:"!" => lambda {|env, forms, object, message, *params|
  object.lispeval(env, forms).send(message, *params.map{|p| ➥
    p.lispeval(env, forms)}).consify
},
```

不过，你可能也需要反向操作。Ruby 不知道如何处理 cons 列表，因此它接收的应该来自 Lisp 代码的数组。这里你将使用 `arrayify`：

```
:"!" => lambda {|env, forms, object, message, *params|
  object.lispeval(env, forms).send(message, *params.map{|p| ➥
    p.lispeval(env, forms).arrayify }).consify
},
```

现在，Lisp 解释器可以在需要时与 Ruby 进行交互。添加新的原始函数和值变得很容易。事实上，在这一点上，如果你愿意，可以使用 `!` 方法将许多原始函数用纯 Lisp 重写。

## 让 Lisp Lambda 在 Ruby 中工作

如果你想将 Lisp lambda 传递给 Ruby 代码，该怎么办？这将是一个非常酷的功能，但添加它会有点复杂。为什么？与大多数其他支持闭包的语言不同，Ruby 不会在标准参数槽中传递块。Ruby 有一个用于传递单个块的特殊槽。更糟糕的是，无法判断某个方法是否期望接收一个块。这使得将 Lisp lambda 强制转换为块的决定变得困难。

尽管如此，以下启发式方法可能已经足够好了：如果方法调用的最后一个参数是 lambda，则尝试将其传递到块槽中。不过，为了实现这一点，你需要为 `Lambda` 类添加一个 `to_proc` 方法。

```
class Lambda
  def to_proc
    return lambda{|*args| self.call(*args) }
  end
end
```

`to_proc` 方法只是构建了一个 `Proc` 包装器。即使你的 `Lambda` 支持 `call` 方法，Ruby 也只会在块槽中接受一个合适的 `Proc` 对象。即使 Ruby 更灵活，如果其他代码依赖于 `call` 之外的方法，创建真正的 `Proc` 对象可能仍是更好的选择。

定义了 `to_proc` 之后，你可以开始着手修改你的 `!` 函数：

```
:"!" => lambda {|env, forms, object, message, *params|
  evaled_params = params.map{|p| p.lispeval(env, forms).arrayify }
  proc = nil
  proc = evaled_params.pop if evaled_params.last.kind_of?(Lambda)
  object.lispeval(env, forms).send(message, *evaled_params, &proc).consify
},
```

前面的代码依赖于 Ruby 的两个特性。首先，任何作为方法调用最后一个参数传递并带有 `&` 前缀的内容，都会在对象上调用 `to_proc`，然后将其插入到块槽中。显然，你可以自己调用 `to_proc`，但 Ruby 会自动为你完成这个操作，这很方便。

你依赖的另一个特性是，Ruby 允许在块槽中放入一个非 `Proc` 的值。该槽中的 `nil` 值表示没有块。结合这两点，你拥有一个无论方法是否期望接收块都能正常工作的系统。

另一个选择是使用不同的调用函数，例如双感叹号 (`!!`)，用于传递块。我猜想更聪明的第一种方法更易于使用。你可以在下面的代码中看到结果。

```
(define f (! (ruby File) open "datafile"))

(! f each (lambda (line) (print line)))

(! f close)
```

它运行得非常出色。

### 总结



## Lisp 基础知识

在本章中，你实现了基本的 Lisp 数据类型，实现了 `eval/apply` 循环，了解了原生函数（primitive functions）和特殊形式（special forms），甚至还初步接触了 Lisp 与 Ruby 的集成。至此，你已经掌握了通往这个“王国”的钥匙。

是否曾想过为 Lisp 添加新特性？是否曾想过构建自己的编程语言？你确实可以做到任何事情。特别是当你无需执着于用 C 语言编写所有代码时。如果你使用像 Ruby 这样的高级语言，你不仅能更快地完成目标，而且在这个过程中会获得更多乐趣。现在，你的机会来了，去做一些前无古人的事情吧。

## Lisp 基础知识

如果你不熟悉 Lisp，建议在阅读本章其他内容之前先阅读本部分。如果你有兴趣学习 Lisp，我强烈推荐阅读《计算机程序的构造与解释》（*Structure and Interpretation of Computer Programs*）。由 Daniel P. Friedman 和 Matthias Felleisen 合著的《The Little Schemer, Fourth Edition》（MIT 出版社，1995 年）也是一本引人入胜的书，绝对值得去图书馆借阅。

Lisp 起初可能看起来很奇怪，但它遵循着一些基本规则。最基础层面，Lisp 语法由列表（lists）和符号（symbols）构成。大多数 Lisp 实现还支持其他字面量值，包括数字和字符串（见表 8-1）。

**表 8-1.** *符号表达式示例*

| 表达式    | 示例     |
|-----------|---------|
| 符号      | `foo`   |
| 符号      | `nil`   |
| 符号      | `t`     |
| 空列表    | `()`    |
| 空列表    | `nil`   |
| 列表      | `(foo t)` |
| 数字      | `1`     |
| 字符串    | `"a string"` |

这种由符号和列表组成的语法被称为符号表达式（symbolic expressions），或简称 S-表达式。这些 S-表达式不仅是 Lisp 代码，同时也是 Lisp 的数据结构。当你向 Lisp 实现输入一个 S-表达式时，它会被转换为数据，然后该数据被当作代码进行求值。求值一个像 `foo` 这样的符号，会在当前环境中查找它。因此，你可以像在其他语言中使用变量一样，将值（包括函数）赋予符号名称。

求值一个像 `(foo 1)` 这样的列表，意味着调用名为 `foo` 的函数，并以值 `1` 作为参数。如果 `foo` 不是一个函数呢？那么，你的 Lisp 实现很可能会报错。下面这个例子希望能让事情更清晰：

```
(+ 1 2) ➤ 3.0
```

当对 `+` 符号求值时，会在当前环境中查找它。结果发现它对应一个将数字相加的函数，所以对 `(+ 1 2)` 求值的结果是 `3`。

但重要的是要意识到，在调用名为 `+` 的函数之前，其参数也会被求值。像数字或字符串这样的字面量，对自身求值。符号 `t` 和 `nil` 也对自身求值。`t` 用于表示真值，而 `nil` 则用于多种用途。

标准的求值规则同样适用于参数，所以如果符号 `a` 与值 `4` 相关联，以下表达式是有效的：

```
(+ a 3) ➤ 7.0
```

并且以下复合表达式的求值也如你所想：

```
(+ 4 (- 5 2)) ➤ 7.0
```

那么，如果你想要使用一个符号或列表的 *值*，而不是让 Lisp 实现对其求值，该怎么办？有一个名为 `quote` 的特殊 Lisp 函数，它可以阻止其参数被求值。

```
(quote foo) ➤ foo
```

```
(quote (these (symbols will not) be evaluated)) ➤ (these (symbols will not) be evaluated)
```

```
(quote (+ 1 2)) ➤ (+ 1 2)
```

`quote` 以及其他不遵循标准求值规则的表达式被称为**特殊形式**。

以上就是 Lisp 基础语法的全部内容。

> **注意：** 大多数 Lisp 为 `quote` 提供了一种简写形式，写作 `'`。你将使用更简单的完整命名版本。

在开始之前，你可能还想了解 cons 单元（cons cells）和列表结构。概念上，一个 cons 单元仅仅是一对值。创建一个新的 cons 单元（常简称为 cons）使用的函数与它同名。

```
(cons "a" "b") ➤ (cons "a" "b")
```

```
(cons "a" (cons "b" "c")) ➤ (cons "a" (cons "b" "c"))
```

Cons 单元可以独立使用，而且通常也确实如此。但它们也构成了 Lisp 列表数据结构的骨干。一个列表是由符号 `nil` 终止的一系列 cons 单元组成的。

```
(cons "a" (cons "b" (cons "c" nil))) ➤ ("a" "b" "c")
```

请注意，与前几个例子不同，这里的结果并没有表示为一个 cons 链。它本可以被打印为 `(cons "a" (cons "b" (cons "c" nil)))`，但前面代码中的简写形式通常被使用，因为它更简洁。你在 Lisp 实现中输入代码时使用的正是这种简写形式。所以，你之前对 `1` 和 `2` 的加法实际上是这样表示的：

```
(cons + (cons 1 (cons 2 nil)))
```

如果你想取回存放在 cons 单元中的值，该怎么办？有两个函数可以做到这一点，分别对应单元内的两个值。cons 单元中的第一个项称为 `car`，第二个项称为 `cdr`。这些名称也有其历史渊源，在本章主要部分的"构建 Cons 单元"一节中会简要讨论它们的起源。

```
(car (cons 1 2)) ➤ 1.0
```

```
(cdr (cons 1 2)) ➤ 2.0
```

```
(car (cdr (cons 1 (cons 2 3)))) ➤ 2.0
```

因此，当你想要生成列表而又不使用 cons 单元时，`quote` 表达式就能派上用场，前提是你不想对参数求值。不过，如果你确实需要对参数求值，`list` 函数会很有用。

```
(list 1 2 3) ➤ (1.0 2.0 3.0)
```

```
(list (+ 0 1) 2 3) ➤ (1.0 2.0 3.0)
```

```
(car (list 1 2 3)) ➤ 1.0
```

```
(car (cdr (cdr (list 1 2 3)))) ➤ 3.0
```

这就是 cons 单元的奥秘。在深入之前，你唯一需要了解的另一件事是 lambda 表达式。在 Lisp 约定中，“lambda”这个词表示函数。这个词具有历史渊源，反映了 Lisp 与丘奇（Church）的 Lambda 演算之间的紧密联系。Lambda 表达式使用 `lambda` 特殊形式书写如下：

```
(lambda (parameter1 parameter2) (body))
```

一个更具体的例子是这样的：

```
(lambda (a) (+ 1 a))
```

这定义了一个函数，该函数接受一个名为 `a` 的参数，并将 `1` 与 `a` 的值相加。你可以像这样调用这个函数：

```
((lambda (a) (+ 1 a)) 2) ➤ 3.0
```

`lambda` 是一个特殊形式，类似于 `quote`，因此在创建函数时，参数列表和函数体不会被求值。如果你想给这个函数命名并保留下来供以后使用，可以使用 `define` 表达式。`define` 表达式可用于在当前环境中将值与符号关联起来。

```
(define a 1)
a ➤ 1.0
```

```
(define addone (lambda (a) (+ a 1)))
(addone 2) ➤ 3.0
```

```
(addone a) ➤ 2.0
```

`define` 也是一个特殊形式。被赋予值的符号名称无需被引号引用，也不会被求值。在继续本章内容之前，你需要了解的最后一点是作用域（scoping）。

Lambda 表达式除了可以引用其参数和自身内部定义的临时变量之外，还可以引用其他变量。它们可以引用哪些变量的规则被称为**作用域**。虽然并不要求 lambda 表达式能够访问其自身主体之外的变量，但实践中几乎所有 Lisp 都提供了这一能力。同样重要的是，除了 Emacs Lisp 之外，几乎所有 Lisp 都确认采用了一种称为**词法作用域**的作用域形式。词法作用域是什么意思呢？它意味着 lambda 可以引用其代码所在作用域内存在的绑定（在 Ruby 中你应该对此很熟悉）。请看这个例子：

```
(define a 1)
(define adda (lambda (x) (+ x a)))
(adda 3) ➤ 4.0
(set! a 2)
(adda 4) ➤ 6.0
```

`adda` lambda 内部使用的 `a` 表达式，引用的是与 `adda` 函数本身处于同一作用域下定义的 `a`。并且，当你更改 `a` 的值时，lambda 所能“看到”的值也随之改变。



**第九章**

**Ruby 中的解析**

这使得 lambda 表达式成为一种闭包。它“封闭”了在定义时所能看到的数值。在本章剩余部分，我会再稍微讨论一下作用域，所以如果这一点你还没完全理解，不用担心。

是时候深入并编写你自己的 Lisp 实现了。准备好了吗？那就来一场“选择你的冒险”之旅，翻回本章开头吧。

计算机科学中有几个领域通常被认为是“专家专属”。从大多数本科计算机科学课程的结构来看，操作系统和编程语言实现（尤其是编译器）很可能是最受敬畏的两个领域。

我不会试图假装操作系统很简单。任何涉及硬件的东西，都容易变成真正的棘手问题。但是，虽然高级编译器和编程语言工作有时可能同样令人生畏，正如你在上一章所见，涉足编程语言的世界其实并不难。事实上，最大的入门障碍仅仅是完整实现所需知识的广度。但好消息是，许多所需的专业知识是可以逐步学习的。同样重要的是，这些知识中有很多本身就非常有用！

本章将专门讨论解析。解析是编程语言实现的核心部分，但对于各种类型的项目来说，它也是一项非常有用的技能。那么什么是*解析*呢？《牛津英语词典》将其在计算机领域的含义定义为“分析（字符串）为句法组成部分，尤指测试是否符合语法规则”。换句话说，就是识别文本何时满足特定的结构规则。然而在实践中，解析的大多数用法还会将结构化文本转换为数据结构。编译器肯定会这样做，但几乎所有读取数据文件的代码也是如此。从“解析 XML”到打开 Word 文档，都会用到某种解析。

不过，通常当你听到人们谈论解析时，他们指的是使用形式语法。

在本章中，你将使用语法以及一种称为*递归下降解析*的技术，通过“解析器组合子”库来构建解析器。如果这听起来很复杂，请稍安勿躁。其实并不复杂！我将主要从编程语言的角度来讨论解析，但所有内容也直接与解析数据文件相关。

到本章结束时，无论你是在编写编译器、游戏，甚至是业务逻辑，你都会发现各种场景中，一个好的解析器能让你的代码变得更好。作为额外收获，你还会了解测试驱动开发的过程，这是一种可以显著增强你对代码正确性信心的技术。

## 使用 Ruby 进行解析

我认为解析之所以名声有点“玄”，原因之一是涉及一些理论。但你只需要知道一点点，就能开启许多有趣的应用。让我们先来谈谈语法。

### 理解语法

语法以形式化的方式编码了语言的规则。语法是某种抽象的概念，有很多种表达方式。一种常见的记法是扩展巴科斯-瑙尔范式（EBNF）。你可以将 EBNF 看作一系列描述“接下来是什么”的规则。考虑这个例子：

```
Food = Soup | Sandwich
Soup = Meat " " SoupType
Meat = "Chicken" | "Turkey"
SoupType = "Noodle" | "Chili"
Sandwich = Meat " on " Bread {" with " Cheese}
Bread = "Wheat" | "Rye"
Cheese = ("Cheddar" | "Swiss") "Cheese"
```

假设 `Food` 是起始规则，那么任何满足此语法的特定语句或字符串都会遵循 `Soup` 或 `Sandwich` 规则。所以等号表示“由……组成”，而竖线表示“这个或那个”。



