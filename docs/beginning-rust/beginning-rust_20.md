# 使用特征

在本章中，你将学习：

- 特征如何避免调用泛型函数时出现难以理解的编译器错误信息
- 泛型参数的约束可以是单一的，也可以拆分为多个特征
- 特征如何为其包含的函数创建作用域
- 如何使用 `self` 关键字创建可通过"点号标记法"调用的函数（语法更简洁）
- 如何使用标准库特征（如 `Display` 特征）
- 迭代如何仅仅是一种特征
- 如何定义类型别名
- 如何定义泛型迭代器
- 如何使用关联类型简化泛型迭代器的使用
- 如何定义自己的迭代器



## 特质的需求

假设我们需要一个计算数学四次根的函数，即"四次方根"。利用标准库中的 `sqrt` 函数（该函数可计算其应用对象的平方根），我们可以这样编写：

```
fn quartic_root(x: f64) -> f64 { x.sqrt().sqrt() }
let qr = quartic_root(100f64);
print!("{} {}", qr * qr * qr * qr, qr);
```

这会输出："`100.00000000000003 3.1622776601683795`"。

但我们可能还需要一个函数来计算 32 位浮点数的四次方根，且无需将其转换为 `f64` 类型。利用 `f32` 也拥有 `sqrt` 函数这一事实，我们可以这样编写：

```
fn quartic_root_f64(x: f64) -> f64 { x.sqrt().sqrt() }
fn quartic_root_f32(x: f32) -> f32 { x.sqrt().sqrt() }
print!("{} {}",
quartic_root_f64(100f64),
quartic_root_f32(100f32));
```

这会输出："`3.1622776601683795 3.1622777`"。

但是，与其编写多个仅在参数和变量类型上有所区别的相似函数，不如尝试编写一个泛型函数，例如：

```
fn quartic_root(x: Number) -> Number {
x.sqrt().sqrt()
}
print!("{} {}",
quartic_root(100f64),
quartic_root(100f32));
```

但这段代码是非法的，会产生编译错误："`在当前作用域中，未找到类型 Number 的名为 sqrt 的方法`"。这意味着在表达式 `x.sqrt()` 中，表达式 `x` 属于泛型 `Number`，而该类型没有可应用的 `sqrt` 函数。实际上，`Number` 类型刚刚被定义，因此它几乎没有任何可应用的函数。

在这方面，Rust 与 C++ 有所不同。在 C++ 中，我们可以编写如下代码，其中的函数模板对应于我们的泛型函数：

```
#include 
#include 
template 
Number quartic_root(Number x) {
return sqrt(sqrt(x));
}
int main() {
std::cout << quartic_root((float)100)
<< " " << quartic_root((double)100);
}
```

即使在 C++ 代码中，当编译器首次遇到 `sqrt` 的调用时，`Number` 泛型类型也没有可应用的函数，因此编译器无法知道该语句是否合法。但当遇到 `quartic_root` 函数的两次调用时，编译器会生成两个具体函数 `quartic_root<float>` 和 `quartic_root<double>`。这被称为"泛型函数实例化"或"函数单态化"。这种实例化会检查，对于 `float` 和 `double` 这样的具体类型，`sqrt` 函数是否可应用。

C++ 解决方案的缺点会在出现编程错误时显现，例如：

```
#include 
#include 
template 
Number quartic_root(Number x) {
return sqrt(sqrt(x));
}
int main() {
std::cout << quartic_root("Hello");
}
```

当 C++ 编译器试图为 `const char*` 类型（即表达式 `"Hello"` 的类型）实例化 `quartic_root` 函数时，它需要生成对签名原型为 `sqrt(const char*)` 的函数的调用。但由于不存在这样的函数声明，编译器会报错，提示缺少该函数。

其缺点在于，通常情况下，`quartic_root` 函数的声明由一位开发者（或开发组织）编写，而该函数的调用则来自另一位开发者（或开发组织）。调用时传递了字符串而非数字的开发者，希望看到类似"在第 10 行调用 `quartic_root` 时，不能传递字符串"的错误信息。然而在 C++ 中，你必然会得到诸如"在第 6 行，当此函数从第 10 行调用时，无法对 `Number`（其中 `Number` 是一个字符串类型）应用 `sqrt`"的错误信息。

如果你不了解 `quartic_root` 的实现细节，C++ 的错误信息会显得相当晦涩难懂。而这仅仅是一个非常简单的例子。在实际的 C++ 代码中，泛型函数调用中类型错误导致的错误信息往往极其晦涩，因为它们涉及的是库实现中的变量、函数和类型，而非库的接口。要理解这些信息，仅了解 API 是不够的，还需要通晓整个库的实现。



## Trait 来救场

对于像这样简单的场景，Rust 避免此缺陷的技术比 C++ 的技术更复杂，但对于更复杂的场景（例如现实世界软件中的场景），它能生成清晰得多的错误信息。

```
trait HasSquareRoot {
fn sq_root(self) -> Self;
}
impl HasSquareRoot for f32 {
fn sq_root(self) -> Self { f32::sqrt(self) }
}
impl HasSquareRoot for f64 {
fn sq_root(self) -> Self { f64::sqrt(self) }
}
fn quartic_root(x: Number) -> Number
where Number: HasSquareRoot {
x.sq_root().sq_root()
}
print!("{} {}",
quartic_root(100f64),
quartic_root(100f32));
```

这将输出：“`3.1622776601683795 3.1622777`”。

第一个语句是一个名为“`HasSquareRoot`”的“trait”的声明，包含一个名为“`sq_root`”的函数签名。Rust 的 trait 是函数签名的容器；在本例中，它只包含一个签名。trait 的含义是使用某些函数的能力。“`HasSquareRoot`” trait 的含义是，对于每个具有“`HasSquareRoot`”能力的类型，都可以调用“`sq_root`”函数，或者，像通常所说的那样，每个满足“`HasSquareRoot`” trait 的类型。

但哪些类型满足“`HasSquareRoot`” trait 呢？嗯，没有类型满足，因为我们刚刚定义了这个 trait，并且任何 trait 都不会被任何类型满足，除非已声明该类型满足它。

因此，上面示例中的接下来两个语句使“`f32`”和“`f64`”类型满足该 trait。换句话说，通过这些“`impl`”语句，调用“`sq_root`”函数的能力被赋予给了“`f32`”和“`f64`”类型。为此，这里引入另一种语句，其中“`impl`”关键字是“implementation”（实现）的缩写。

这些“`impl`”语句意味着“`HasSquareRoot`”这个 trait（它只是一个编程接口，即 API）由指定的代码为指定的类型实现了。当然，“`impl`”语句中包含的函数签名与之前的“`trait`”语句中包含的签名相同；但它们也有函数体，因为它们是该签名的实现。用 C++ 的术语来说，它们是之前函数声明的定义。

Rust 的 trait 类似于 Java 或 C# 的接口，或者没有数据成员的抽象类。

由于前三个语句，我们有了一个新的 trait，以及两个实现了该 trait 的现有类型。

第四个语句是“`quartic_root`”泛型函数的声明，它由“`Number`”泛型类型参数化。然而，这样的声明有一个新部分：在签名末尾，有一个子句“`where Number: HasSquareRoot`”。这样的子句被称为“trait bound”，它是函数签名的一部分。它的字面意思是“`Number`”泛型类型必须实现“`HasSquareRoot`” trait。

函数签名是一种契约，介于调用函数的代码和函数体内部的代码之间，因此它们的“`where`”子句是该契约的一部分。

对于调用函数的代码，这样的“`where`”子句意味着“调用此函数时，你必须确保你为 `Number` 类型参数传入的类型实现了 `HasSquareRoot` trait”。例如，“`100f32`”和“`100f64`”表达式分别是“`f32`”和“`f64`”类型，并且这两种类型都实现了“`HasSquareRoot`” trait，因此它们是有效的实参。但是，如果你将程序的最后一行替换为“`quartic_root("Hello"));`”，那么表达式 `"Hello"` 的类型（即“`&str`”）并没有实现“`HasSquareRoot`” trait，因此你就违反了契约。实际上，你会得到编译错误：“`the trait bound `&str: main::HasSquareRoot` is not satisfied`”。

尝试计算字符串的四次方根是没有意义的，但即使你将程序的最后一行替换为“`quartic_root(81i32));`”，你也会得到一个编译错误。其消息是：“`the trait bound `i32: main::HasSquareRoot` is not satisfied`”。这是因为“`HasSquareRoot`” trait 没有为 `i32` 类型实现，无论这种操作是否合理。如果你认为这样的 trait 对其他类型也有价值，你可以为它们实现它。

相反，如果契约被函数体内部的代码看到，那个“`where`”子句意味着“当此函数被调用时，为 `Number` 类型参数传入的类型保证实现了 `HasSquareRoot` trait，因此你可以使用属于该 trait 的所有函数，但不能使用其他函数”。例如，在函数体内，“`x.sq_root()`”表达式是有效的，因为“`x`”表达式是“`Number`”泛型类型，并且该类型被声明为实现“`HasSquareRoot`” trait，而该 trait 包含了“`sq_root`”函数，因此“`x`”变量可以使用该函数。但是，如果你将该函数体替换为“`x.abs()`”（如果“`x`”是“`f64`”或“`f32`”类型，这将是一个有效的语句），你会得到编译错误：“`no method named `abs` found for type `Number` in the current scope`”。这意味着“`x`”表达式，作为“`Number`”泛型类型，无法调用“`abs`”函数。事实上，在函数体内部，并不知道“`x`”会是“`f64`”还是“`f32`”；它仅仅是一个“`Number`”，而一个“`Number`”所能做的一切，就是包含在“`HasSquareRoot`” trait 中的内容，也就是“`sq_root`”函数。

### 没有 Trait Bound 的泛型函数

在泛型函数的声明中，如果没有“`where`”子句，或者某个类型参数在“`where`”子句中未被提及，则没有 trait 与该类型关联，因此你对该泛型类型的对象所能做的非常有限。你只能做以下这些：

```
fn _f1(a: T) -> T { a }
fn _f2(a: T) -> T {
let b: T = a;
let mut c = b;
c = _f1(c);
c
}
fn _f3(a: &T) -> &T { a }
```

对于一个无界类型参数“`T`”的值，你只能：

-   将其作为函数参数传递（按值或按引用）；
-   将其从函数返回（按值或按引用）；
-   声明、初始化或赋值一个局部变量。

相反，即使是下面这样简单的代码也会导致编译错误：

```
fn g(a: i32) { }
fn f(a: T) -> bool {
g(a);
a == a
}
```

第三行是非法的，因为“`g`”需要一个具有“`i32`”类型的值，而“`a`”可能具有任何类型。第四行是非法的，因为“`T`”类型可能无法进行相等比较。

因此，几乎总是会使用泛型函数类型参数上的 trait bound。

以下程序中使用了一个极少数需要 trait bound 的重要泛型标准库函数的例子：

```
let mut a = 'A';
let mut b = 'B';
print!("{}, {}; ", a, b);
std::mem::swap(&mut a, &mut b);
print!("{}, {}", a, b);
```

它将输出：“`A, B; B, A`”。

“`swap`”泛型函数可以交换任何两个相同类型对象的值。它的签名是：“`fn swap<T>(x: &mut T, y: &mut T)`”。



## Trait 的作用域

我们之前的 trait 中包含了一个名为 `sq_root` 的函数，以此表明它与标准库中的 `sqrt` 函数并非同一事物。`sq_root` 函数的两个实现都使用了标准库中的 `sqrt` 函数，但它们是不同的函数。然而，我们也可以将这个函数命名为 `sqrt`，从而得到如下等效且合法的程序：

```
fn sqrt() {}
trait HasSquareRoot {
fn sqrt(self) -> Self;
}
impl HasSquareRoot for f32 {
fn sqrt(self) -> Self { f32::sqrt(self) }
}
impl HasSquareRoot for f64 {
fn sqrt(self) -> Self { f64::sqrt(self) }
}
fn quartic_root(x: Number) -> Number
where Number: HasSquareRoot {
x.sqrt().sqrt()
}
sqrt();
print!("{} {}",
quartic_root(100f64),
quartic_root(100f32));
```

请注意，现在我们有了四个不同的名为 `sqrt` 的使用场景：

*   `f32::sqrt`，在第六行使用，指的是标准库中声明的一个函数，该函数与 `f32` 类型相关联。它计算 `f32` 类型值的平方根，并返回一个 `f32` 类型的值。
*   `f64::sqrt`，在第九行使用，指的是标准库中声明的一个函数，该函数与 `f64` 类型相关联。它计算 `f64` 类型值的平方根，并返回一个 `f64` 类型的值。
*   `fn sqrt(self) -> Self` 是 `HasSquareRoot` trait 的一个方法，所有实现该 trait 的类型都必须有一个具有相同签名的方法。其签名在第三行声明，并在第六行和第九行实现。
*   `fn sqrt()` 是在 `HasSquareRoot` trait 外部定义的一个本地函数，与 trait 本身毫无关系。它在第一行声明，并在第十五行被调用。顺便提一句，它什么都不做。

你知道 Rust 不允许在同一作用域内有两个同名函数。然而上述代码是合法的；这意味着这四个同名函数属于四个不同的作用域。

## 包含多个函数的 Trait

如果在之前的例子中，我们将表达式 `100f64` 和 `100f32` 替换为 `-100f64` 和 `-100f32`，程序将输出 `NaN NaN`。`NaN` 文本表示“非数值”（Not a Number），这是尝试计算负浮点数平方根的标准结果。

假设我们需要一个函数来计算浮点数绝对值的四次方根。我们可以选择使用标准库的 `abs` 函数来计算绝对值，或者检查参数是否为负数，如果是负数则取其相反数。

在第一种情况下，我们的 `Number` 泛型类型也需要 `abs` 函数。因此我们可以编写如下程序：

```
trait HasSqrtAndAbs {
fn sqrt(self) -> Self;
fn abs(self) -> Self;
}
impl HasSqrtAndAbs for f32 {
fn sqrt(self) -> Self { f32::sqrt(self) }
fn abs(self) -> Self { f32::abs(self) }
}
impl HasSqrtAndAbs for f64 {
fn sqrt(self) -> Self { f64::sqrt(self) }
fn abs(self) -> Self { f64::abs(self) }
}
fn abs_quartic_root(x: Number) -> Number
where Number: HasSqrtAndAbs {
x.abs().sqrt().sqrt()
}
print!("{} {}",
abs_quartic_root(-100f64),
abs_quartic_root(-100f32));
```

这将输出：`3.1622776601683795 3.1622777`。

与之前程序相比，变化如下。

首先，移除了无用的独立 `sqrt` 函数。

然后，在 trait 声明中，添加了一个 `abs` 函数的签名。

接着，为 `f32` 和 `f64` 类型实现了该 `abs` 函数。这些实现调用了 `f32` 和 `f64` 类型的 `abs` 函数。

之后，trait 名称出现了四次，都改为了 `HasSqrtAndAbs`，以明确其新用途。

然后，在泛型函数中，在两次调用 `sqrt` 之前，先对参数 `x` 应用了 `abs` 函数。

随后，泛型函数名出现了三次，都改为了 `abs_quartic_root`，以明确其新用途。

最后，两次调用 `abs_quartic_root` 的参数变成了负数。

这种解决方案允许你轻松地将函数调用添加到泛型函数定义中，但它有一个缺点。

如果你遗漏了 `f64` 的 `abs` 实现，会出现编译错误 `not all trait items implemented, missing: abs`。另一方面，如果你添加了一个名为 `exp` 的函数的实现，则会出现编译错误 `method exp is not a member of trait HasSqrtAndAbs`。因此，每个 `impl` 块必须具有与其所实现 trait 完全一致的签名：不能多一个，不能少一个，也不能不同。

有时，少数几个函数是紧密耦合的，因此，每当需要其中一个时，就必须全部实现它们。但是，如果在某些泛型函数中，你想使用一个具有 `sqrt` 函数但不具有 `abs` 函数（或相反情况）的类型，该怎么办呢？你会被迫实现那些你并不需要的函数。

为了避免这种情况，你可以声明一个新的 trait，从而得到如下等效的程序：

```
trait HasSquareRoot {
fn sqrt(self) -> Self;
}
impl HasSquareRoot for f32 {
fn sqrt(self) -> Self { f32::sqrt(self) }
}
impl HasSquareRoot for f64 {
fn sqrt(self) -> Self { f64::sqrt(self) }
}
trait HasAbsoluteValue {
fn abs(self) -> Self;
}
impl HasAbsoluteValue for f32 {
fn abs(self) -> Self { f32::abs(self) }
}
impl HasAbsoluteValue for f64 {
fn abs(self) -> Self { f64::abs(self) }
}
fn abs_quartic_root(x: Number) -> Number
where Number: HasSquareRoot + HasAbsoluteValue {
x.abs().sqrt().sqrt()
}
print!("{} {}",
abs_quartic_root(-100f64),
abs_quartic_root(-100f32));
```

在这里，`HasSquareRoot` trait 是原来的那个，但新的 `HasAbsoluteValue` trait 已被声明并针对 `f32` 和 `f64` 实现了。

此外，`abs_quartic_root` 函数声明的 `where` 子句中，为 `Number` 类型参数增加了一个 trait 约束：除了 `HasSquareRoot` trait 外，还添加了 `HasAbsoluteValue`。两个 trait 之间用加号分隔。

这个 trait 约束为 `Number` 类型赋予了同时满足两个 trait 的能力。通过这种方式，你可以为你的泛型类型挑选你需要的 trait。



### 方法

我们已经看到有两种可能的语法来调用函数：`"f(x, y)"` 和 `"x.f(y)"`。第一种是“函数式”语法，第二种是“面向对象”语法。之前，我们使用函数式语法调用了标准库中的一些函数，例如 `String::new()` 或 `String::from("")`；也使用“面向对象”语法调用了其他函数，例如 `"abcd".to_string()`、`"abcd".len()`、`vec![0u8; 0].push(7u8)`。“面向对象”语法通常被称为“点表示法”，它与访问元组、元组结构体和结构体的字段的语法类似。

然而，任何可以使用点表示法调用的函数，也都可以使用函数式表示法来调用。

```
print!("{},", "abcd".to_string());
print!("{},", [1, 2, 3].len());
let mut v1 = vec![0u8; 0];
v1.push(7u8);
print!("{:?}; ", v1);
print!("{},", std::string::ToString::to_string("abcd"));
print!("{:?},", ::len(&[1, 2, 3]));
let mut v2 = vec![0u8; 0];
Vec::push(&mut v2, 7u8);
print!("{:?}", v2);
```

这将输出：`"abcd,3,[7]; abcd,3,[7]"`。首先，使用点表示法调用了三个函数：`to_string`、`len` 和 `push`。然后，使用函数式表示法调用了相同的函数。

请注意，当将点表示法转换为函数式表示法时，应用该函数的对象会变成额外的第一个参数。这个第一个参数必须根据需要用解引用符号（`&`）或可变关键字（`mut`）或两者来修饰，而这些在点表示法中是隐含的。

此外，还有一个作用域的问题。在标准库中，有几个名为 `to_string`、`len` 或 `push` 的函数。使用点表示法时，会自动选择合适的函数。相反，使用函数式表示法时，必须显式写出函数的作用域。在示例中，`to_string` 函数位于 `std::string::ToString` 作用域中，`len` 函数位于 `<[i32]>` 作用域中，而 `push` 函数位于 `Vec` 作用域中。

点表示法在简化代码方面看起来非常好，你可能会希望将它用于自己声明的函数。如果你想声明一个返回给定数字两倍的函数，你可以这样写：

```
fn double(x: i32) -> i32 {
    x * 2
}
print!("{}", double(7i32));
```

这将输出：`"14"`。

因此，你可能会希望这样写：

```
fn double(x: i32) -> i32 {
    x * 2
}
print!("{}", 7i32.double());
```

但这段代码会产生编译错误：`"no method named double found for type i32 in the current scope"`。

这是因为我们在本章之前声明的函数只能使用函数式语法来调用。点表示法只能用于调用那些声明为 trait 实现的函数。按照“面向对象”的术语，这样的函数被称为“方法”。

为了支持点表示法，你可以这样写：

```
trait CanBeDoubled {
    fn double(self) -> Self;
}
impl CanBeDoubled for i32 {
    fn double(self) -> Self {
        self * 2
    }
}
print!("{}", 7i32.double());
```

这将输出：`"14"`。

trait 的名称（`CanBeDoubled`）是任意的。通常，如果一个 trait 只包含一个函数，trait 的名字就是该函数名的大写驼峰形式。按照这个惯例，它应该被命名为 `Double`。

这段代码的含义如下。

声明了一种可以赋予某些类型的新能力。这种能力是计算该类对象的两倍值，因此它被命名为 `CanBeDoubled`。对于一个类型来说，拥有这种能力意味着存在一个名为 `double` 的函数，它可以接受该类型的一个值（`self`），并返回相同类型的一个值（`Self`）。但并不能保证这个返回值在某种意义上就是参数的“两倍”。

在引入了这个 trait 之后，还没有任何类型真正拥有这种能力。

然后，我们声明了 `i32` 类型拥有这种能力，即它拥有一个 `double` 函数，并为该函数提供了函数体。

现在，虽然表达式 `7u32.double()` 和 `7i64.double()` 仍然是无效的，但表达式 `7i32.double()` 是表达式 `i32::double(7i32)` 的简写。当编译这个表达式时，编译器会在 `i32` 类型支持的操作中查找 `double` 操作，并找到具有适当签名的该操作。



#### `self` 与 `Self` 关键字

在上一节中，我们发现了两个新关键字：`self` 和 `Self`（记住 Rust 是区分大小写的）。

在语句 `trait CanBeDoubled { fn double(self) -> Self; }` 中，`self` 表示将应用 `double` 方法的值（无论它是什么），而 `Self` 表示 `self` 的类型。

因此，`self` 这个词是方法的一个伪参数，而 `Self` 这个词代表该参数的类型。所以，`self` 和 `Self` 只能在 `trait` 或 `impl` 块内部使用。并且，如果出现了 `self`，它必须是方法的第一个参数。

在 `impl CanBeDoubled for i32` 块内部，以下六行代码是等价的：

```rust
fn double(self) -> Self {
fn double(self: Self) -> Self {
fn double(self: i32) -> Self {
fn double(self) -> i32 {
fn double(self: Self) -> i32 {
fn double(self: i32) -> i32 {
```

前三行返回一个 `Self` 类型的值；但我们是针对 `i32` 类型实现 trait，因此 `Self` 就是 `i32`，所以我们在后三行中可以将 `Self` 替换为 `i32`，含义相同。

第一行和第四行获取了一个带有隐式类型的参数 `self`；但根据定义，`self` 的类型是 `Self`，因此我们可以在第二行和第五行将其显式写出；但在这个 `impl` 块中，`Self` 就是 `i32`，因此我们可以在第三行和第六行中将 `Self` 替换为 `i32`，含义相同。

在这六个版本中，最常用的是第一个版本，因为它最简洁且最通用。

在 `double` 函数的函数体内，`self` 和 `Self` 关键字都是允许使用的。这里不需要使用 `Self`，但使用了 `self` 来获取待乘以二的值。

让我们再看一个例子。

我们希望可以编写表达式 `"foobarbaz".letters_count('a')`，该表达式用于统计字符串中某个字符的数量，因此返回 `2`。我们可以通过以下方式实现：

```rust
trait LettersCount {
    fn letters_count(&self, ch: char) -> usize;
}
impl LettersCount for str {
    fn letters_count(&self, ch: char) -> usize {
        let mut count = 0;
        for c in self.chars() {
            if c == ch {
                count += 1;
            }
        }
        count
    }
}
print!("{} ", "".letters_count('a'));
print!("{} ", "ddd".letters_count('a'));
print!("{} ", "ddd".letters_count('d'));
print!("{} ", "foobarbaz".letters_count('a'));
```

这将打印：`0 0 3 2`。

因为我们想要使用点号表示法，所以首先声明一个 trait，其名称派生自函数名。我们的函数需要两个参数：待搜索的字符串切片，以及待查找的字符。但我们不想将字符串切片的副本作为参数传递；我们只想传递一个字符串切片引用，因此我们将参数声明为 `&self`，这样 `self` 是一个字符串切片，长度任意，而 `&self` 是一个字符串切片引用，其大小相当于一对指针。

返回值是 `usize`，代表一个非负、大但高效的**无符号整数**。

然后我们针对我们的类型 `str`（即字符串切片类型）实现该 trait。这里我们不需要使用 `Self` 关键字。函数体使用了命令式风格。它遍历由 `chars` 函数返回的迭代器所提供的所有字符，每当遇到一个与待查找字符相等的字符时，计数器就递增。计数器的最终值就是所需结果。

请注意，如果我们选择使用函数式风格，程序会简短得多。实际上，整个函数体等同于可以用下面这一行代码替换：

```rust
self.chars().filter(|c| *c == ch).count()
```

## 标准库中的 trait

从本书的前几章我们可以知道，在使用 `print`、`println` 和 `format` 宏时，只能对支持它的类型使用 `{}` 占位符，而对于其他类型，则应使用 `{:?}` 占位符（主要用于调试目的）。

但是，为什么某些类型支持 `{}` 占位符而另一些却不支持呢？你如何才能让自己的类型支持该占位符呢？

实际上，在内部，这些宏使用的是由标准库 trait `std::fmt::Display` 指定的 `fmt` 函数。所有基本类型都实现了该 trait，如果你为自己的类型实现了它，你也能获得同样的效果。

```rust
struct Complex {
    re: f64,
    im: f64,
}
impl std::fmt::Display for Complex {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(
            f,
            "{} {} {}i",
            self.re,
            if self.im >= 0. { '+' } else { '-' },
            self.im.abs()
        )
    }
}
let c1 = Complex { re: -2.3, im: 0. };
let c2 = Complex { re: -2.1, im: -5.2 };
let c3 = Complex { re: -2.2, im: 5.2 };
print!("{}, {}, {}", c1, c2, c3);
```

这将打印：`-2.3 + 0i, -2.1 - 5.2i, -2.2 + 5.2i`。

在标准库中，有很多 trait，以及为基本类型提供的许多实现。



### `Iterator` 特质

标准库中一个特别有趣的特性是 `Iterator`。让我们看看它解决了哪些问题。

你可以编写一个函数，给定一个范围，如果该范围至少包含三个元素，则返回其第三个元素；如果元素不足，则返回空。

```
fn get_third(r: std::ops::Range) -> Option {
    if r.len() >= 3 {
        Some(r.start + 2)
    } else {
        None
    }
}
print!("{:?} {:?}", get_third(10..12), get_third(20..23));
```

这会输出：`None Some(22)`。

你也可以编写一个函数，给定一个切片，如果该切片至少包含三个元素，则返回其第三个元素；如果元素不足，则返回空。

```
fn get_third(s: &[f64]) -> Option {
    if s.len() >= 3 {
        Some(s[2])
    } else {
        None
    }
}
print!("{:?} {:?}",
    get_third(&[1.0, 2.0]),
    get_third(&[1.1, 2.1, 3.1]));
```

这会输出：`None Some(3.1)`。

这两个程序非常相似。但使用迭代器，应该可以编写一个通用函数：给定一个迭代器，如果它能产生至少三个元素，则返回其产生的第三个元素；如果无法产生足够的元素，则返回空。然后，你可以用这个函数替换前面两个程序，因为范围本身就是一个迭代器，而切片也可以被迭代。

然而，如果你尝试编译以下程序：

```
fn get_third(mut iterator: Iter) -> Option {
    iterator.next();
    iterator.next();
    iterator.next()
}
print!("{:?} {:?}",
    get_third(0..9),
    get_third([11, 22, 33, 44].iter()));
```

你会得到几个编译错误。

这个想法看起来不错。我们希望编写一个函数，它同时以迭代器类型 `Iter` 和该迭代器产生的元素类型 `Item` 作为参数化类型。参数是一个迭代器，返回值是一个可选的已产生元素。

函数体调用了三次迭代器的 `next` 函数来产生三个元素；它丢弃前两个元素，并返回第三次调用产生的值。

然后，`get_third` 函数被调用了两次：一次传入一个范围，另一次传入一个数组迭代器。

这段代码的编译错误分为两类：

- `iterator` 变量是未约束的，因此它没有 `next` 函数。当我们看到 `get_third` 函数的调用时，它的参数是迭代器，因此它们有 `next` 函数。然而，Rust 需要仅通过检查函数声明（而不是函数调用）来知道可以对泛型参数的对象调用哪些函数。
- 查看 `get_third` 的调用时，无法推断泛型参数 `Item` 的类型，因为没有该类型的表达式作为参数传入。

关于第一类错误，需要注意的是，“迭代器”这个概念并非由 Rust 语言本身定义。这个概念是由 Rust 标准库通过一个标准特质 `Iterator` 来定义的。在之前关于迭代器的章节中，我们说迭代器是任何拥有 `next` 函数的东西，其含义是：迭代器是所有实现了标准库 `Iterator` 特质的类型。这个特质包含了 `next` 函数，因此每个迭代器都必须拥有这个函数。

此外，你不必为自己的迭代器手动实现这个特质，因为每个迭代器（根据定义）都实现了 `Iterator` 特质。只需将函数参数类型约束为 `Iterator` 特质即可。

因此，第一行代码变为：

```
fn get_third(mut iterator: Iter) -> Option
    where Iter: std::iter::Iterator {
```

但仍然存在第二类错误：如何确定 `Item` 类型参数的具体类型。为了解决这个问题，必须引入 Rust 的 `type` 关键字。

#### `type` 关键字

假设你想编写一段代码，当前使用 `f32` 类型，但未来可能改用 `f64` 类型或其他类型。如果代码中到处散布着 `f32` 关键字，当你想切换到 `f64` 类型时，就需要搜索并替换所有出现的地方，这既繁琐又容易出错。

你可以将代码封装到一个泛型函数中，但如果这段代码只是某个函数的一部分，或者跨多个函数，那么这种解决方案就不太方便了。

这种情况类似于字面量的使用。众所周知，与其在代码中编写“魔法”字面量，不如定义命名常量，并在代码中使用这些常量。这样代码的目的更清晰，当你想修改常量值时，只需修改一行。

同样地，与其编写：

```
fn f1(x: f32) -> f32 { x }
fn f2(x: f32) -> f32 { x }
let a: f32 = 2.3;
let b: f32 = 3.4;
print!("{} {}", f1(a), f2(b));
```

不如编写：

```
type Number = f32;
fn f1(x: Number) -> Number { x }
fn f2(x: Number) -> Number { x }
let a: Number = 2.3;
let b: Number = 3.4;
print!("{} {}", f1(a), f2(b));
```

两个源程序生成的可执行程序相同，都会输出：`2.3 3.4`。但第二个程序以一条额外的语句开头。`type` 关键字引入了一个类型别名。它只是意味着，每当单词 `Number` 被用作类型时，它都表示 `f32` 类型。事实上，在程序的其余部分，六个出现 `f32` 单词的地方都被替换成了 `Number` 单词，其含义完全相同。

C 语言中对应的结构是使用 `typedef` 关键字。

这种结构不会引入一种独特的类型；它只是为同一个类型引入了一个新名称。这意味着以下代码是有效的：

```
type Number = f32;
let a: Number = 2.3;
let _b: f32 = a;
```

变量 `_b` 是 `f32` 类型，并用变量 `a` 的值初始化，因此它们必须是同一类型。但 `a` 被声明为 `Number` 类型，所以 `Number` 和 `f32` 必须是同一类型。

使用 `type` 结构至少有两个优点：

- 如果你使用一个有意义的名称而非原始类型，类型的用途可能会更加清晰。
- 如果在之前的程序中，你后来决定将 `f32` 类型替换为 `f64` 类型，那么你只需要修改一处，而不是六处。

但 `type` 关键字还有另一个重要用途。



## 泛型 trait

在前面的章节中，我们了解了泛型函数和泛型结构体。实际上，如果 trait 的某些函数需要泛型参数，那么 trait 本身也可以由一个或多个类型进行参数化。并且，trait 的类型参数化有两种不等价的方式。

假设，如下面的伪代码所示，我们想要编写一个名为 `is_present` 的泛型函数，它接受一个泛型集合和一个数值搜索键作为参数，并返回该键是否在集合中被找到。为了实现这个函数，我们需要在集合上调用一个名为 `contains` 的泛型方法。该方法被声明为 `Searchable` trait 的一部分，因此泛型 `Collection` 类型必须绑定到该 trait。但该 trait 允许我们使用不同类型的键进行搜索，因此该 trait 本身也是泛型的，将搜索键的类型作为其泛型参数。在 `is_present` 函数中，trait 约束将 `u32` 类型指定为 trait 类型参数的值，因为该类型将用于搜索该集合。

```
trait Searchable<Key> {
    fn contains(&self, key: Key) -> bool;
}

fn is_present<Collection>(coll: &Collection, id: u32) -> bool
where
    Collection: Searchable<u32>,
{
    coll.contains(id)
}
```

下面是一个使用该算法的完整有效程序：

```
trait Searchable<Key> {
    fn contains(&self, key: Key) -> bool;
}

struct RecordWithId {
    id: u32,
    _descr: String,
}

struct NameSetWithId {
    data: Vec<RecordWithId>,
}

impl Searchable<u32> for NameSetWithId {
    fn contains(&self, key: u32) -> bool {
        for record in self.data.iter() {
            if record.id == key {
                return true;
            }
        }
        false
    }
}

fn is_present<Collection>(coll: &Collection, id: u32) -> bool
where
    Collection: Searchable<u32>,
{
    coll.contains(id)
}

let names = NameSetWithId {
    data: vec![
        RecordWithId {
            id: 34,
            _descr: "John".to_string(),
        },
        RecordWithId {
            id: 49,
            _descr: "Jane".to_string(),
        },
    ],
};

print!("{} {}", is_present(&names, 48), is_present(&names, 49));
```

程序将输出：`false true`。

在声明了泛型 trait `Searchable` 之后，又声明了两个结构体：`RecordWithId`，代表一个由唯一数字标识的数据项；以及 `NameSetWithId`，代表一个包含多个 `RecordWithId` 类型项的集合。

然后，为该集合类型实现了这个 trait。实现泛型 trait 有两种可能的方式：保持其泛型性，通过编写类似 `impl<T> Searchable<T> for NameSetWithId {` 的代码；或者将其具体化，通过编写类似 `impl Searchable<u32> for NameSetWithId {` 的代码。这里选择了第二种方式，因为后续的 `contains` 实现不仅需要针对 `NameSetWithId` 集合类型，还必须针对 `u32` 搜索键类型。

在声明了 `is_present` 函数之后，构建了集合对象，最后调用 `is_present` 函数两次；键 `48` 在 `names` 集合中未被找到，但键 `49` 被找到了。

这个方案是可行的，但也存在一些缺点。

其中之一是：`Searchable` trait 所需的实现必须针对搜索键类型 `u32` 进行特化，因此必须将其指定为类型参数值；然而在 `is_present` 函数声明的 `where` 子句中，又再次将该类型指定为类型参数值。这似乎是一种无用的重复，未来如果需要更改类型，则需要修改两处。

但现在考虑一个更复杂的情况。

```
trait Searchable<Key, Count> {
    fn contains(&self, key: Key) -> bool;
    fn count(&self, key: Key) -> Count;
}

struct RecordWithId {
    id: u32,
    _descr: String,
}

struct NameSetWithId {
    data: Vec<RecordWithId>,
}

impl Searchable<u32, usize> for NameSetWithId {
    fn contains(&self, key: u32) -> bool {
        for record in self.data.iter() {
            if record.id == key {
                return true;
            }
        }
        false
    }

    fn count(&self, key: u32) -> usize {
        let mut c = 0;
        for record in self.data.iter() {
            if record.id == key {
                c += 1;
            }
        }
        c
    }
}

fn is_present<Collection>(coll: &Collection, id: u32) -> bool
where
    Collection: Searchable<u32, usize>,
{
    coll.contains(id)
}

let names = NameSetWithId {
    data: vec![
        RecordWithId {
            id: 34,
            _descr: "John".to_string(),
        },
        RecordWithId {
            id: 49,
            _descr: "Jane".to_string(),
        },
    ],
};

print!(
    "{}, {}; {} {}",
    names.count(48),
    names.count(49),
    is_present(&names, 48),
    is_present(&names, 49)
);
```

这段代码将输出：`0, 1; false true`。

在这里，`Searchable` 泛型 trait 新增了一个函数签名，以及该函数所需的一个新类型参数。当然，为 `NameSetWithId` 类型实现该 trait 时，也必须要实现这个新函数。

不太明显的一点是，泛型函数 `is_present` 的签名也必须为这个新的 trait 参数指定一个类型。然而，该函数根本没有使用这个类型，因此这个信息在这里是多余的，但却又是必需的。



## 使用关联类型简化泛型 trait 的使用

实际上，通常我们会编写一个泛型 trait，然后只为它实现少数几个实现，这些实现会绑定该 trait 的部分或全部泛型参数，然后编写许多泛型函数，这些函数的泛型参数会被绑定到该 trait。采用上述语法时，所有这些函数都被迫依赖它们不关心的所有泛型参数类型。

对于这种情况，更好的解决方案如下面的程序所示，该程序与之前的程序等效：

```
trait Searchable { //1
    type Key; //2
    type Count; //3
    fn contains(&self, key: Self::Key) -> bool; //4
    fn count(&self, key: Self::Key) -> Self::Count; //5
}

struct RecordWithId {
    id: u32,
    _descr: String,
}

struct NameSetWithId {
    data: Vec<RecordWithId>,
}

impl Searchable for NameSetWithId { //6
    type Key = u32; //7
    type Count = usize; //8
    fn contains(&self, key: Self::Key) -> bool { //9
        for record in self.data.iter() {
            if record.id == key {
                return true;
            }
        }
        false
    }
    fn count(&self, key: Self::Key) -> usize { //10
        let mut c = 0;
        for record in self.data.iter() {
            if record.id == key {
                c += 1;
            }
        }
        c
    }
}

fn is_present<Collection>(
    coll: &Collection,
    id: <Collection as Searchable>::Key, //11
) -> bool
Where
    Collection: Searchable, //12
{
    coll.contains(id)
}

let names = NameSetWithId {
    data: vec![
        RecordWithId {
            id: 34,
            _descr: "John".to_string(),
        },
        RecordWithId {
            id: 49,
            _descr: "Jane".to_string(),
        },
    ],
};

print!(
    "{}, {}; {} {}",
    names.count(48),
    names.count(49),
    is_present(&names, 48),
    is_present(&names, 49)
);
```

与之前版本相比发生变化的行已用"`//`"标记标出。

首先（在标记 1、2 和 3 处），"`Searchable`" trait 不再通用。它的两个泛型参数变成了关联类型，使用了"`type`"关键字，但没有为这些类型提供值。

因此，在 trait 声明内部（在标记 4 和 5 处）每次使用"`Key`"和"`Count`"类型参数时，都必须以"`Self::`"为前缀。

当然，实现也必须更改。它不再是通用的（在标记 6 处），并且必须为关联类型指定值（在标记 7 和 8 处）。然后，可以选择性地将具体类型"`u32`"变得更通用，将其替换为关联类型（在标记 9 和 10 处）。

所有这些变化的优势体现在"`is_present`"函数的签名中。首先（在标记 11 处），指定了对关联类型"`Key`"的引用，而不是具体类型；然后（在标记 12 处），不再需要为"`Searchable`" trait 指定类型参数，因为它不再是通用的。

让我们更深入地分析标记 11 处的类型规范。在这里，我们想引用在标记 2 处声明、在标记 7 处指定的类型名称"`Key`"。该类型名称定义位于 trait 块和实现块内部，因此需要作用域规范。我们希望在标记 12 处指定用于约束"`Collection`"类型时访问"`Searchable`" trait。要指定这样的作用域，语法是"`<type1 as type2>`"，在这种情况下不应理解为"type1 转换为 type2"，而是"type1 被限制为 type2"。

如果你考虑到数据类型本质上是可以应用于该数据的一组操作，就能更好地理解这一切。约束（或限制）类型意味着只考虑该类型可用的部分操作。因此，表达式"`Collection as Searchable`"的意思是"获取`Collection`类型的所有特性，只考虑那些来自`Searchable` trait 的特性"。实际上，"`Collection`"类型可能被约束到多个 trait，其中几个可能都有一个名为"`Key`"的类型。类型表达式"`<Collection as Searchable>::Key`"的意思是"在实现`Searchable` trait 时为`Collection`类型定义的`Key`类型"。

在这种情况下，所有这些机制似乎并没有带来巨大的优势，但软件规模越大，优势就越明显。

### 标准库的"`Iterator`" trait 声明

关于标准库的"`Iterator`" trait，我们之前说过它只包含一个条目：`next`函数的签名。这并不完全正确。想想看：有些迭代器生成数字，有些生成字符，还有一些生成其他类型。当然，"`Iterator`" trait 必须在它生成的项的类型上是通用的。

但它并非泛型 trait，而是有一个`type`条目签名。你可以将标准库的"`Iterator`" trait 视为这样定义的：

```
trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
}
```

这个定义强制任何具体的迭代器为`Item`定义一个类型，该类型表示生成的项的类型，并为`next`定义一个函数体，如果可能，该函数返回下一项，如果没有更多项可返回，则返回`None`。

以下是对数字范围进行迭代的一种可能实现：

```
trait MyIterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
}

struct MyRangeIterator<T> {
    current: T,
    limit: T,
}

impl MyIterator for MyRangeIterator<u32> {
    type Item = u32;
    fn next(&mut self) -> Option<u32> {
        if self.current == self.limit {
            None
        } else {
            self.current += 1;
            Some(self.current - 1)
        }
    }
}

let mut range_it = MyRangeIterator {
    current: 10,
    limit: 13,
};

print!("{:?}, ", range_it.next());
print!("{:?}, ", range_it.next());
print!("{:?}, ", range_it.next());
print!("{:?}, ", range_it.next());
print!("{:?}, ", range_it.next());
```

这将打印："`Some(10), Some(11), Some(12), None, None,`"。

使用"`My`"前缀是为了明确表示这里没有使用标准库。

首先，定义了一个类似于标准库"`Iterator`" trait 的 trait。

然后，定义了实现数字范围迭代器所需的数据结构。

迭代器应有一个当前位置，该位置将初始化为指向序列的第一项，并在每次调用`next`时递增。这个当前位置存储在`current`字段中。

此外，迭代器应能检测是否还有另一项要生成，或者是否没有更多项了。为此，迭代器应能查询底层序列数据结构，或在其内部保留一个限制。我们的`MyRangeIterator`迭代器没有底层序列，因此它保留了一个`limit`字段来检查是否已到达序列的末尾。

然后，为`MyRangeIterator<u32>`类型实现了`MyIterator` trait。这是一个具体类型，因此实现也是具体的，而非泛型的。按要求，指定了`type`条目，并且`next`方法有一个有效的函数体。该函数体做了合理的事情：如果当前项已达到限制，则返回`None`；否则递增当前数字，并返回递增前的值。

然后，声明了`range_it`变量。它是一个迭代器，并且像任何迭代器一样，它是可变的。拥有一个不可变的迭代器是没有意义的，因为我们不希望每次调用`next`都返回相同的值或随机值。每次`next`返回非`None`值时，迭代器的状态都必须改变，因此迭代器必须是可变的。

最后，在我们的迭代器上调用了五次`next`。前三次，`next`可以生成一个值，然后，因为迭代器已达到其限制，总是生成`None`。

实际上，无需定义`MyIterator` trait，因为我们可以使用标准库的`Iterator` trait。使用这个标准库 trait 的一大优势是能够使用 Rust 标准库提供的所有迭代器适配器和迭代器消费者。



```rust
struct MyRangeIterator {
    current: T,
    limit: T,
}

impl Iterator for MyRangeIterator {
    type Item = u32;
    fn next(&mut self) -> Option<u32> {
        if self.current == self.limit {
            None
        } else {
            self.current += 1;
            Some(self.current - 1)
        }
    }
}

print!(
    "{:?}; ",
    MyRangeIterator {
        current: 10,
        limit: 13,
    }
    .collect::<Vec<_>>()
);

for i in (MyRangeIterator {
    current: 20,
    limit: 24,
}) {
    print!("{} ", i);
}
```

这将打印：`[10, 11, 12]; 20 21 22 23`。

因为我们的 `MyRangeIterator` 对象所属的类型实现了 `Iterator` trait，所以它们可以与 `collect` 迭代器消费者一起使用，也可以在 `for` 语句中使用。

### 使用泛型迭代器

现在，我们可以回到本章“标准 traits”部分提出的问题。我们希望编写一个名为 `get_third` 的泛型函数，它接收任意迭代器并返回该迭代器产生的第三个元素（如果存在），否则返回 `None`。

这个问题可以通过以下代码解决：

```rust
fn get_third(mut iterator: Iter) -> Option<Iter::Item>
where
    Iter: std::iter::Iterator,
{
    iterator.next();
    iterator.next();
    iterator.next()
}

print!(
    "{:?} {:?} {:?} {:?}",
    get_third(10..12),
    get_third(20..29),
    get_third([31, 32].iter()),
    get_third([41, 42, 43, 44].iter())
);
```

这将打印：`None Some(22) None Some(43)`。

`get_third` 函数接收任意可变迭代器作为参数，因此它是一个参数化于迭代器类型的泛型函数。通过获取迭代器类型，它可以访问其关联类型 `Item` 及其 `next` 方法。因此，我们可以声明该函数返回的值与迭代器返回的值具有相同的类型，即 `Option<Iter::Item>`，在迭代器的内部实现中，这是 `Option<Self::Item>`。

这个例子有助于演示如何编写一个接收迭代器作为参数的函数。然而，实际上并不需要这个特定的函数，因为标准库已经包含了一个比它更通用的函数：`nth` 迭代器消费者。以下程序与上一个程序等效：

```rust
print!(
    "{:?} {:?} {:?} {:?}",
    (10..12).nth(2),
    (20..29).nth(2),
    ([31, 32].iter()).nth(2),
    ([41, 42, 43, 44].iter()).nth(2)
);
```

