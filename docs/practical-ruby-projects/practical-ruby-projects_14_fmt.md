# 在 Ruby 中实现 LISP

`let` 和 `let1` 的巧妙之处在于，它们可以用 `lambda` 来实现。

下面是一个 `let1` 表达式：

```
(let1 (a 4) (+ a 1))
```

将其转换为 `lambda` 后，上述表达式看起来像这样：

```
((lambda (a) (+ a 1)) 4)
```

你可以通过创建并调用一个 `lambda` 对象，非常轻松地在 `FORMS` 哈希中实现它：

```
:let1 => lambda {|env, forms, binding, body|
  Lambda.new(env, forms, [binding.car], body).call(binding.cdr.car.lispeval(env, forms))
},
```

你也可以在 Ruby 中构建 Lisp 代码，然后再求值：

```
:let1 => lambda {|env, forms, binding, body|
  params = Cons.new(binding.car, :nil)
  func = Cons.new(:lambda, Cons.new(params, Cons.new(body, nil)))
  exp = Cons.new(func, Cons.new(binding.cdr.car, nil))
  exp.lispeval(env, forms)
},
```

但是，如果你有一种方法可以直接从 Lisp 代码中定义特殊形式，岂不是更好？这正是宏（macro）能让你做到的。如今，大多数 Lisp 实现在定义宏时都允许你使用一些花哨的语法。它们通常也提供模板功能。例如，在 Common Lisp 中，你可以使用如下语法和模板来编写：

```
(defmacro let1 (binding body) `((lambda (,(car binding)) ,body) ,(car (cdr binding))))
```

这意味着定义一个名为 `let1` 的宏，它带有 `binding` 和 `body` 两个参数。`` ` `` 表示反引用（quasiquote），负责模板化工作。反引用的作用类似于普通引用（普通引用在许多 Lisp 中也写作 `'`，但迄今为止我们忽略了这一惯例——详见第 9 章）。然而，反引用会对任何以 `,` 为前缀的表达式进行求值，并将结果包含在反引用中。不过，你也可以不使用花哨的反引用模板，而是通过大量的 `list` 和 `quote` 表达式来实现。

```
(defmacro let1 (binding body) (list (list (quote lambda) (list (car binding)) body) (car (cdr binding))))
```

你的 `defmacro` 也不会有什么特殊语法，所以你必须将其编写为一个名称与 `lambda` 之间的特殊绑定关系。（这看起来很像你在 Lisp 中定义函数的方式，只不过它定义的是一个特殊形式。）

```
(defmacro let1 (lambda (binding body) (list (list (quote lambda) (list (car binding)) body) (car (cdr binding)))))
```

这将宏（以 `lambda` 表达式形式表示）绑定到特殊形式 `let1` 上。当遇到 `let1` 形式时，你的解释器会调用这个 `lambda` 函数，并传入两个未求值的参数。它会构建一个包含 `lambda` 和变量值的列表，这样当整个表达式被求值时，`lambda` 内部的代码就会拥有一个参数，其名称是变量名，值是给定的值。

好了，但你要如何实现 `defmacro` 呢？嗯，它需要是一种特殊形式，而不是一个基本函数。这是因为它需要使用宏的名称而不对其求值，同时它还需要访问 `forms` 对象，以便为宏插入一个新的特殊形式。

```
:defmacro => lambda {|env, forms, name, exp|
  func = exp.lispeval(env, forms)
  forms.define(name, lambda{|env2, forms2, *rest|
    func.call(*rest).lispeval(env, forms)
  })
  name
},
```

`defmacro` 特殊形式做的第一件事就是对其第二个参数进行求值，以获取一个 `lambda` 表达式，该表达式将用于执行实际的转换。然后你向 `forms` 对象中添加一个 Ruby `Proc` 对象。这个 `Proc` 对象会使用在宏被添加时定义的环境和形式来调用该 `lambda` 表达式。

现在你可以在解释器内用纯 Lisp 定义你的 `let1` 宏形式了。你还可以添加其他宏，比如下面这个 `unless` 宏：

```
(defmacro unless (lambda (cond then else) (list (quote if) cond else then)))
```

一切都能正常工作。

## 没有 `eval` 就不算 Lisp

Lisp 最酷的特性之一是其程序员可访问的 `eval` 函数。Ruby 和大多数其他动态语言如今都提供了 `eval` 函数，但 Lisp 是先行者。