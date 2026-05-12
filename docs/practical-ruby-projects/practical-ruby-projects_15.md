# 实现 Lisp in Ruby

`eval` 将 Lisp 代码作为数据进行接收，然后计算结果。事实上，有个故事说 Lisp 的第一个实现来自于 Steve Russell 意识到 `eval` 函数可以用一种更低级语言来实现，从而创建了一个 Lisp 解释器。这基本上就是你所做的事情，尽管将 Ruby 描述为低级语言可能不太准确。

无论如何，`eval` 从一开始就是 Lisp 的一部分。从技术上讲，你不需要提供 `eval` 函数，因为完全可以在你的解释器中构建一个。不过，既然你已经完成了这项工作，不妨让你解释器中运行的代码也能使用它。这很容易实现。

我希望能将 `eval` 设为原始函数（`primitive function`）而非特殊形式（`special form`）。不幸的是，虽然你不需要对其任何参数进行未求值处理（传递给 `eval` 的 Lisp 代码是作为数据），但你需要访问环境（`environment`）和特殊形式映射（`special forms map`）。如果你愿意始终使用默认绑定，你可以使用标准值创建新的环境和特殊形式。但当 `eval` 能访问你普通代码所能访问的所有定义时，它才会更有趣。你可以将 `eval` 定义为一个具有如下行为的特殊形式：

```ruby
:eval => lambda {|env, forms, *code|
  code.map{|c| c.lispeval(env, forms)}.map{|c| c.lispeval(env, forms) }.last
},
```

我有意将上述定义写成可以处理多个表达式。代码数组中的这些表达式分别使用定义时的环境和特殊形式字典进行求值。这次求值将它们带到如果 `eval` 被定义为常规原始函数（而非参数未求值的特殊形式）时它们所处的状态。

然后你再次对它们进行求值。第二次求值完成实际操作，并允许从解释器内部执行任意 s 表达式：

```
(eval (quote (+ 1 2))) → 3.0
```

同样重要的是，因为你使用了当前环境，以下操作也是可行的：

```
(let1 (a 1) (eval (quote (+ a 2))))
```

现在它真的感觉像 Lisp 了。

## 增加词法宏

到目前为止，你可能注意到一点：在任何位置定义的宏都会影响其后运行的所有代码。你从未创建一个新的形式环境（`forms environment`）。

```lisp
(define a (lambda () (defmacro myquote (lambda (thing) (list (quote quote) thing))) 
  (myquote b)))
(myquote b) → ERROR: No value for symbol myquote
(a) → b
(myquote b) → b
```

当 `a` 被运行时，`myquote` 宏突然变得处处可用。它还会覆盖任何已存在并在别处定义的名为 `myquote` 的宏。

你可以通过一种名为*词法宏*（*lexical macros*）的设置来避免这种情况。词法宏的工作方式就像词法闭包一样。你为新的作用域创建一个新的形式环境对象。在这个作用域内，宏存在，但在其他地方不会干扰任何内容。真正酷的是，你只需两行代码就可以将你的宏改为以这种方式工作（请看下面定义中的粗体代码）。`Lambda` 类原来的 `call` 方法如下：

```ruby
class Lambda
  def call(*args)
    raise "Expected #{@params.size} arguments" unless args.size == @params.size
    newenv = Env.new(@env)
    @params.zip(args).each do |sym, value|
      newenv.define(sym, value)
    end
    @code.map{|c| c.lispeval(newenv, @forms) }.last
  end
end
```

为了实现词法宏，你需要添加一行代码来创建一个新的形式环境，然后使用这个新的形式环境对函数体进行求值。

```ruby
class Lambda
  def call(*args)
    raise "Expected #{@params.size} arguments" unless args.size == @params.size
    newenv = Env.new(@env)
    **newforms = Env.new(@forms)**
    @params.zip(args).each do |sym, value|
      newenv.define(sym, value)
    end
    @code.map{|c| c.lispeval(newenv, newforms) }.last
  end
end
```



