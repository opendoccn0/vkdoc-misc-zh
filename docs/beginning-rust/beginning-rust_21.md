# 19. 面向对象编程

在本章中，你将学到：

- 如何在不使用 trait 的情况下，通过固有实现将函数关联到类型
- Rust 的面向对象方式与 C++ 有何不同
- 哪些 trait 可以实现在哪些类型上，哪些不能
- 如何指定某个方法可以修改其所应用的对象
- 关于构造对象方法的一些约定
- 为什么 Rust 不使用数据继承
- 什么是静态分发和动态分发，它们如何实现，以及何时使用

## 固有实现

在上一章中，我们看到了如何解决以下问题。你有一个名为 `Stru` 的结构体，你想把它用于两个目的：作为包含函数 `f1` 的命名空间，通过表达式 `Stru::f1(500_000)` 调用；以及创建 `Stru` 的实例 `s`，并在其上调用方法 `f2`，例如表达式 `s.f2(456).x` 中。

一个可能的解决方案如下：

```rust
trait Tr {
    fn f1(a: u32) -> bool;
    fn f2(&self, b: u16) -> Self;
}

struct Stru {
    x: u16,
    y: u16,
}

impl Tr for Stru {
    fn f1(a: u32) -> bool {
        a == 0
    }
    fn f2(&self, b: u16) -> Self {
        if b == self.x || b == self.y {
            Stru {
                x: self.x + 1,
                y: self.y + 1,
            }
        } else {
            Stru {
                x: self.x - 1,
                y: self.y - 1,
            }
        }
    }
}

let s = Stru { x: 23, y: 456 };
print!("{} {}", Stru::f1(500_000), s.f2(456).x);
```

此程序将打印：`false 24`。

首先，声明 trait `Tr` 及其两个函数的签名 `f1` 和 `f2`，然后声明结构体 `Stru`；接着，通过声明两个函数及其函数体，为这个结构体实现 trait `Tr`；最后，实例化结构体并调用两个函数。

这种模式非常常见，因此有一种简写方式。你可以等效地编写：

```rust
struct Stru {
    x: u16,
    y: u16,
}

impl Stru {
    fn f1(a: u32) -> bool {
        a == 0
    }
    fn f2(&self, b: u16) -> Self {
        if b == self.x || b == self.y {
            Stru {
                x: self.x + 1,
                y: self.y + 1,
            }
        } else {
            Stru {
                x: self.x - 1,
                y: self.y - 1,
            }
        }
    }
}

let s = Stru { x: 23, y: 456 };
print!("{} {}", Stru::f1(500_000), s.f2(456).x);
```

在第二个程序中，trait 定义已被移除，因此也无需再发明 trait 名称；相应地，`impl` 语句中的 `Tr for` 子句也被移除。现在，`impl` 语句直接应用于某个类型，无需 trait。不再是为一个类型实现 trait，而是该类型拥有了所谓的“固有”实现。

对于熟悉面向对象编程范式的读者来说，这就是：我们有一个用户定义类型 `Stru`，包含一些数据成员 `x` 和 `y`，以及一些方法 `f1` 和 `f2`。

与前一个示例对应的 C++ 程序如下：

```cpp
#include <iostream>
int main() {
    struct Stru {
        unsigned short x;
        unsigned short y;
        static bool f1(unsigned long a) {
            return a == 0;
        }
        Stru f2(unsigned short b) const {
            return b == x || b == y ?
                Stru {
                    (unsigned short)(x + 1),
                    (unsigned short)(y + 1)
                }
            :
                Stru {
                    (unsigned short)(x - 1),
                    (unsigned short)(y - 1)
                }
            ;
        }
    };
    Stru s = { 23, 456 };
    std::cout << std::boolalpha << Stru::f1(500000)
              << " " << s.f2(456).x;
}
```

对应的特性如下。

面向对象编程语言中的类定义包含数据定义和函数定义。Rust 将它们分开。数据定义位于 `struct` 结构中，函数声明位于 `impl` 结构中。`struct` 和 `impl` 结构相结合，对应于 C++ 或 Java 等语言中的类定义。结构体的字段是类的数据成员，`impl` 语句中的方法是类的方法。

具体来说，参数列表以 `self` 伪参数开头的 Rust 方法是面向对象编程中所谓的“对象方法”，在 C++ 中称为“非静态成员函数”；而参数列表不以 `self` 伪参数开头的 Rust 方法是面向对象编程中所谓的“类方法”，在 C++ 中称为“静态成员函数”。

在对象方法内部，`self` 关键字引用当前对象，类似于面向对象语言中的 `self` 或 `this` 关键字。

要调用包含 `self` 参数的方法，使用点号表示法，例如 `s.f2(456)`；而要调用不含 `self` 参数的方法，语法如 `Stru::f1(500_000)` 所示，即需要类型名称后跟双冒号，再跟函数名称。

Rust 与 C++ 的一个区别是，当引用当前对象的字段（例如 `x`）时，在 Rust 中必须写成 `self.x`，而在 C++ 和其他语言中，对应的表达式是 `this->x`，但如果不存在歧义，你可以简单地写成 `x`，含义相同。

Rust 与大多数其他面向对象语言的另一个区别是，在这些语言中，对当前对象的引用（命名为 `self`、`this` 或 `Me`）总是指针或引用。在 Rust 中，如果你在方法签名中写 `&self`，你得到的是一个引用；而如果你只写 `self`，你得到的是当前对象的一个拷贝。



## Rust 面向对象编程的特殊之处

不过，Rust 的面向对象编程与其他面向对象语言还存在其他差异。

```
S::f2();
impl S { fn f1() { print!("1"); } }
impl S { }
S::f1();
impl S { fn f2() { print!("2"); } fn _f3() {} }
struct S {}
```

这段代码将输出：`"21"`。

这段代码包含了一些声明语句和可执行语句的混合。

可执行语句位于第一行和第四行。它们会按照出现的顺序执行。首先调用 `f2` 函数，然后调用 `f1` 函数。

`struct` 和 `impl` 构造可以放置在任意位置且顺序不限，只要它们位于同一作用域内。结构体和函数可以在被使用之后才定义。不过，通常习惯是在声明 traits、结构体和函数之后才使用它们。

在给定的作用域内，只能有一个 `struct S` 语句。你无法向已定义的结构体添加其他字段。但是，可以有多个 `impl S` 语句。你可以“重新打开”一个结构体并为其添加更多方法。在示例中，第一个 `impl` 块添加了 `f1` 方法，第二个块没有添加任何内容，第三个块添加了 `f2` 和 `_f3` 方法。

```
struct S1 {}
struct S2 {}
impl S1 {
fn f() {}
//非法：fn f(a: i32) {}
}
impl S2 {
fn f() {}
}
S1::f();
S2::f();
```

在 Rust 中，同一作用域内不能有多个同名的函数。一个类型会创建一个作用域。因此，对于同一个类型 `S1`，你不能有两个名为 `f` 的方法，即使这些方法的参数不同。然而，你可以为两个不同的类型声明同名的函数，比如 `S1::f` 和 `S2::f`。

```
enum Continent {
Africa,
America,
Asia,
Europe,
Oceania,
}
impl Continent {
fn name(&self) -> &str {
match *self {
Continent::Africa => "Africa",
Continent::America => "America",
Continent::Asia => "Asia",
Continent::Europe => "Europe",
Continent::Oceania => "Oceania",
}
}
}
print!("{}", Continent::Asia.name());
```

这段代码将输出：`"Asia"`。

在 Rust 中，你不仅可以为结构体添加方法，还可以为你代码中定义的任何类型（比如枚举和元组结构体）添加方法。

对于基本类型，你不能直接为它们添加方法。

```
impl i32 {}
```

对于这段尝试为 `i32` 基本类型添加内容（尽管方法列表为空）的代码，编译器会报出以下信息：`only a single inherent implementation marked with '#[lang = "i32"]' is allowed for the 'i32' primitive`。这意味着 `i32` 基本类型只允许存在一个其方法的实现，也就是语言本身和标准库所提供的那个实现。

你也不能直接为标准库或其他库中定义的非基本类型添加方法。

```
impl Vec {}
```

对于这段代码，编译器会报出以下信息：`cannot define inherent 'impl' for a type outside of the crate where the type is defined`。“crate”指的是一个程序或库。`Vec` 泛型类型是在标准库中定义的。因此，这条错误信息意味着，如果你所在的代码不在定义 `Vec` 的库（即标准库）之外，那么你就无法通过固有实现（即不实现 trait 的方式）来为 `Vec` 添加方法。

关于 traits，你不能为标准库或其他库中声明的 trait 实现于标准库或其他库中声明的类型上。

```
impl std::iter::Iterator for i32 {}
```

对于这段代码，编译器会报出以下信息：`only traits defined in the current crate can be implemented for arbitrary types`。这意味着因为 `"Iterator"` trait 不是在您的代码中声明的，并且 `"i32"` 类型也不是在您的代码中声明的，所以这个 trait 不能为该类型实现。

然而，您代码中定义的任何 trait 都可以为任何类型实现。

```
trait Tr {
fn f1();
fn f2(&self);
}
impl Tr for bool {
fn f1() { print!("Tr::f1 "); }
fn f2(&self) { print!("Tr::f2 "); }
}
bool::f1();
true.f2();
```

这段代码将输出：`"Tr::f1 Tr::f2"`。

并且，任何 trait 都可以为您代码中定义的任何类型实现。

```
struct Pair(u32, u32);
impl std::iter::Iterator for Pair {
type Item = u32;
fn next(&mut self) -> Option {
None
}
}
let mut a = Pair(23u32, 34u32);
print!("{:?}", a.next());
```

这段代码将输出：`"None"`。

首先定义了 `"Pair"` 类型。然后，为标准库中声明的 `"Iterator"` trait 实现了 `"Pair"` 类型。这个实现非常简单：其 `"next"` 方法总是返回 `"None"`。

然后，分配了一个 `"Pair"` 类型的对象。最后，在这个可以算作迭代器的对象上调用了 `"next"` 函数，尽管我们知道它在任何意义上都不会进行迭代。

总结一下，如果 `"Ty"` 是一个类型，那么 `"impl Ty"` 子句只有在 `"Ty"` 在当前 crate 中声明时才被允许；并且，如下表所示，如果 `"Tr"` 是一个 trait，那么 `"impl Tr for Ty"` 子句在 `"Tr"` 或 `"Ty"` 在当前 crate 中声明时被允许，只有当 `"Tr"` 和 `"Ty"` 都是语言本身、标准库或其他库的一部分时才不被允许。

| | `"Tr"` trait 在当前 crate 中声明 | `"Tr"` trait 在另一个 crate 中声明 |
| `"Ty"` 类型在当前 crate 中声明 | `"impl Tr for Ty"` 允许 | `"impl Tr for Ty"` 允许 |
| `"Ty"` 类型在另一个 crate 中声明 | `"impl Tr for Ty"` 允许 | `"impl Tr for Ty"` 非法 |

### 可变方法

在 Rust 中，任何不包含 `mut` 关键字的内容都是不可变的。这也适用于 `self` 伪参数。如果你想改变方法所作用的对象，你必须添加 `mut` 关键字。

```
struct S { x: u32 }
impl S {
fn get_x(&self) -> u32 { self.x }
fn set_x(&mut self, x: u32) { self.x = x; }
}
let mut s = S { x: 12 };
print!("{} ", s.get_x());
s.set_x(17);
print!("{} ", s.get_x());
```

这段代码将输出：`"12 17"`。

等价的 C++ 程序如下：

```
#include 
int main() {
struct S {
unsigned long x;
unsigned long get_x() const { return x; }
void set_x(unsigned long x) { this->x = x; }
};
S s = { 12 };
std::cout << s.get_x() << " ";
s.set_x(17);
std::cout << s.get_x() << " ";
}
```

注意，对于 `get_x` 方法，Rust 中 `self` 没有 `mut` 关键字，而 C++ 在签名末尾有一个 `const` 关键字；对于 `set_x` 方法，Rust 中 `self` 有 `mut` 关键字，而 C++ 没有 `const` 关键字。



## 构造函数

每次我们需要一个结构体对象时，都必须指定其所有字段的值。

这违反了数据抽象的原则，根据该原则，任何类型都应拥有一个与其实现无关的接口。

为了能够以独立于实现的方式处理对象，某些语言提供了名为“构造函数”的特性。相反，在 Rust 中，只需提供一个或多个不以 `"self"` 为参数、并以 `"Self"` 作为返回值类型的方法即可。因此，这类方法通常被称为构造函数。Rust 并没有为构造函数提供特定的语法，但存在一些约定俗成的做法。

```
struct Number {
x: f64,
}
impl Number {
fn new() -> Number { Number { x: 0\. } }
fn from(x: f64) -> Number { Number { x: x } }
fn value(&self) -> f64 { self.x }
}
let a = Number::new();
let b = Number::from(2.3);
print!("{} {}", a.value(), b.value());
```

这将打印：`"0 2.3"`。`"new"` 和 `"from"` 方法就是构造函数。按照惯例，无参数的构造函数被命名为 `"new"`，带一个参数的构造函数被命名为 `"from"`。然而，常常会有多个带一个参数的构造函数；在这种情况下，只有一个（或者一个都没有）会被命名为 `"from"`。

你可以在标准库中找到这种惯例的实例：

```
let a = String::new();
let b = String::from("abcd");
print!("({}) ({});", a, b);
let c = Vec::<i32>::new();
let d = Vec::<u8>::from("abcd");
print!(" {:?} {:?}", c, d);
```

这将打印：`"() (abcd); [] [97, 98, 99, 100]"`。变量 `a` 由一个动态空字符串初始化；变量 `b` 通过复制一个静态字符串创建的动态字符串初始化；变量 `c` 是一个空的整数向量；变量 `d` 是一个通过复制静态字符串内容创建的字节向量。

### 组合优于继承

在面向对象编程时代的初期，继承被视为一种万能药，一种可以应用于任何问题的技术。实际上，继承有三种类型：数据继承、方法实现继承和方法接口继承。随着时间的推移，人们意识到数据继承带来的问题比它解决的还要多，因此 Rust 不支持数据继承。Rust 使用组合来替代数据继承。

假设我们已经有一个表示要在图形屏幕上绘制的文本的类型，并且我们想要创建一个表示被矩形包围的文本的类型。为简单起见，我们不绘制文本，而是将其打印到控制台；同样，我们不绘制矩形，而是将文本用方括号括起来：

```
struct Text { characters: String }
impl Text {
fn from(text: &str) -> Text {
Text { characters: text.to_string() }
}
fn draw(&self) {
print!("{}", self.characters);
}
}
let greeting = Text::from("Hello");
greeting.draw();
struct BoxedText {
text: Text,
first: char,
last: char,
}
impl BoxedText {
fn with_text_and_borders(
text: &str, first: char, last: char)
-> BoxedText
{
BoxedText {
text: Text::from(text),
first: first,
last: last,
}
}
fn draw(&self) {
print!("{}", self.first);
self.text.draw();
print!("{}", self.last);
}
}
let boxed_greeting =
BoxedText::with_text_and_borders("Hi", '[', ']');
print!(", ");
boxed_greeting.draw();
```

这将打印：`"Hello [Hi]"`。

第一个语句定义了一个表示文本的结构体，其唯一特征就是包含其字符的字符串。

第二个语句为该结构体定义了两个方法：`"from"`，它是一个构造函数；以及 `"draw"`，它打印对象中包含的字符串。仅凭这些，我们就可以创建一个 `Text` 对象，并使用该方法绘制它。

现在假设你想利用这个结构体及其相关方法来创建一个被框起来的文本，由一个名为 `"BoxedText"` 的结构体表示。这通常就是继承被吹捧的用途。

在 Rust 中，你不使用继承，而是创建一个包含一个 `Text` 类型对象以及一些额外字段的 `"BoxedText"` 结构体。在这个例子中，有两个字段分别表示在基础文本前后打印的字符。

然后，你声明要封装在 `"BoxedText"` 类型中或要应用于 `"BoxedText"` 类型对象的方法的实现。它们是一个名为 `"with_text_and_borders"` 的构造函数；以及一个用于绘制当前对象的函数，名为 `"draw"`。

构造函数获取其所需的所有信息，并用这些信息初始化一个新对象。特别地，类型为 `Text` 的字段通过调用 `Text` 的 `"from"` 构造函数来初始化。

绘制当前对象的方法与关联到 `Text` 对象的同名方法具有相同的签名，但这仅仅是一种巧合，因为这两个方法执行类似的操作。它们可以有不同的名称、不同的参数类型或不同的返回值类型。然而，这个 `"draw"` 函数的主体包含了对 `Text` 的 `"draw"` 函数的调用。

最后，创建了一个类型为 `"BoxedText"` 的对象，并调用了它的 `"draw"` 方法，结果打印出了字符串 `"[Hi]"`。

在这个程序中，重用发生在以下地方：

*   `struct BoxedText` 的第一个字段是 `text: Text`。它重用了该数据结构。
*   `BoxedText` 的构造函数包含表达式 `Text::from(text)`。它重用了 `Text` 类型的构造函数。
*   `BoxedText` 类型的 `"draw"` 方法的主体包含语句 `self.text.draw();`。它重用了关联到 `Text` 类型的 `"draw"` 方法。

### 组合的内存使用

组合的内存使用与继承没有区别。两者都只使用所需的内存：

```
struct Base1 {
_x: f64
}
struct Base2 {}
struct Derived1 {
_b1: Base1,
_b2: Base2,
}
struct Derived2 {
_d1: Derived1,
_other: f64,
}
use std::mem::size_of;
print!("{} {} {} {}",
size_of::<Base1>(), size_of::<Base2>(),
size_of::<Derived1>(), size_of::<Derived2>());
```

这将打印：`"8 0 8 16"`。`"Base1"` 是一个只包含一个 8 字节数字的结构体，它占用 8 个字节；`"Base2"` 是一个不包含任何内容的结构体，它占用 0 个字节；`"Derived1"` 是一个包含两个结构体的结构体，一个大小为 8 字节，另一个大小为 0 字节，它占用 8 个字节；最后，`"Derived2"` 是一个包含一个大小为 8 字节的结构体和一个 8 字节数字的结构体，它占用 16 个字节。我们可以说内存的使用效率已经尽可能高了。



## 静态分发

两个小节前，我们看到了如何定义 `"Text"` 和 `"BoxedText"` 类型，使得后者能复用为前者编写的一些数据和代码。

现在假设你需要编写一个能绘制多种文本对象的函数。具体来说，如果它接收一个 `"Text"` 类型的对象作为参数，就应该调用与 `"Text"` 类型关联的 `"draw"` 方法；而如果它接收一个 `"BoxedText"` 类型的对象作为参数，则应该调用与 `"BoxedText"` 类型关联的 `"draw"` 方法。

如果 Rust 是一种动态类型语言，这个函数会是这样：

```
fn draw_text(txt) {
txt.draw();
}
```

当然，这在 Rust 中是不允许的，因为 `txt` 参数的类型必须显式指定。

Rust 为此问题提供了两种不等价的解决方案。第一种如下：

```
trait Draw {
fn draw(&self);
}
struct Text { characters: String }
impl Text {
fn from(text: &str) -> Text {
Text { characters: text.to_string() }
}
}
impl Draw for Text {
fn draw(&self) {
print!("{}", self.characters);
}
}
struct BoxedText {
text: Text,
first: char,
last: char,
}
impl BoxedText {
fn with_text_and_borders(
text: &str, first: char, last: char)
-> BoxedText
{
BoxedText {
text: Text::from(text),
first: first,
last: last,
}
}
}
impl Draw for BoxedText {
fn draw(&self) {
print!("{}", self.first);
self.text.draw();
print!("{}", self.last);
}
}
let greeting = Text::from("Hello");
let boxed_greeting =
BoxedText::with_text_and_borders("Hi", '[', ']');
// 方案 1 //
fn draw_text<T>(txt: T) where T: Draw {
txt.draw();
}
draw_text(greeting);
print!(", ");
draw_text(boxed_greeting);
```

这段代码将会输出：`"Hello, [Hi]"`。

最后三行是输出结果的部分。`draw_text(greeting)` 语句接收一个 `"Text"` 类型的对象并打印 `"Hello"`；而 `draw_text(boxed_greeting)` 语句接收一个 `"BoxedText"` 类型的对象并打印 `"[Hi]"`。这样一个泛型函数就在前面定义了。最后这六行代码是对该问题的第一种解决方案。程序前面的部分与第二种解决方案是共用的。

但让我们从头开始分析这个程序。

首先，声明了 `"Draw"` trait，表示对象具备可绘制的能力。

然后，声明了 `"Text"` 和 `"BoxedText"` 类型及其关联方法，这与“组合优于继承”一节的示例类似，但只保留了 `"Text::from"` 和 `"BoxedText::with_text_and_borders"` 这两个构造函数作为固有实现；而两个 `"draw"` 函数现在则成为了 `Draw` trait 的实现。

相对于之前的例子，我们曾提到两个 `"draw"` 方法签名相同只是巧合，它们也可以有不同的签名。而在最后一个例子中，这种相同并非巧合；这些函数现在用于实现 `Draw` trait，因此它们必须与该 trait 中包含的函数具有相同的签名。

在声明了结构体类型及其关联函数之后，创建并初始化了两个变量 `"greeting"` 和 `"boxed_greeting"`，分别对应这两个类型。

然后就是第一种解决方案。`"draw_text"` 泛型函数接收一个 `"T"` 类型的参数，其中 `"T"` 是任何实现了 `"Draw"` trait 的类型。因此，它允许在该参数上调用 `"draw"` 函数。

所以，每当编译器遇到对 `"draw_text"` 函数的调用时，它会确定参数的类型，并检查该类型是否实现了 `"Draw"` trait。如果未实现该 trait，就会产生编译错误。否则，会生成 `"draw_text"` 函数的具体化版本，其中 `"T"` 类型被替换为参数的类型，并且函数体中对 `"draw"` 泛型方法的调用被替换为对参数类型的 `"draw"` 实现的调用。

这种技术被称为“静态分发”。在计算机科学中，“分发”指的是在有多个同名函数时选择调用哪一个。在这个程序中，有两个名为 `"draw"` 的函数，因此需要进行分发来选择其中之一。在这个程序中，这种选择由编译器在编译时完成，因此这种分发是“静态”的。

## 动态分发

将前一个程序稍作修改，将最后七行替换为以下代码：

```
// 方案 1/bis //
fn draw_text<T>(txt: &T) where T: Draw {
txt.draw();
}
draw_text(&greeting);
print!(", ");
draw_text(&boxed_greeting);
```

这个版本的行为与前一版本基本相同。现在，`"draw_text"` 函数通过引用接收参数，因此在其签名中添加了一个 `"&"` 字符，在调用该函数的地方也添加了另外两个 `"&"` 字符。

这个解决方案仍然属于静态分发。因此，我们看到静态分发既适用于传值调用，也适用于传引用调用。

将前一个程序进一步修改，将最后七行替换为以下代码：

```
// 方案 2 //
fn draw_text(txt: &Draw) {
txt.draw();
}
draw_text(&greeting);
print!(", ");
draw_text(&boxed_greeting);
```

这个程序的外部行为也与之前相同，但它使用了另一种技术。只更改了 `"draw_text"` 的签名。删除了泛型参数 `"T"`，删除了 `"where"` 子句，参数类型从 `"&T"` 变成了 `"&Draw"`。因此，现在我们拥有的是一个具体函数，而非泛型函数，它接收一个 trait 的引用作为参数。

这有点新意。trait 本身不是一个类型。你不能声明一个变量或函数参数，其类型是一个 trait。但 trait 的引用是一个有效的类型。不过，它并不是普通的引用。

首先，如果它是一个普通引用，将 `"Text"` 的引用或 `"BoxedText"` 的引用作为参数传递给一个期望 `"Draw"` 引用的函数是不允许的；但实际上，这是允许的。考虑以下代码：

```
trait Tr {}
impl Tr for bool {}
let _a: &Tr = &true;
```

这里，`"bool"` 类型实现了 `"Tr"` trait，因此 `"&true"`（即一个值为 `"bool"` 类型的引用）可以用于初始化 `"_a"`（即一个指向 `"Tr"` 的引用）。

相反，以下代码是无效的：

```
trait Tr {}
let _a: &Tr = &true;
```

这里，`"bool"` 类型没有实现 `"Tr"` trait，因此 `"&true"`（即一个值为 `"bool"` 类型的引用）不能用于初始化指向 `"Tr"` 的引用。

通常，任何 `"T"` 类型的引用都可以用于初始化指向 `"T"` 所实现的 trait 的引用。向函数传递参数就是一种初始化行为，因此任何 `"T"` 类型的引用都可以作为函数参数传递，只要该函数参数期望的是 `"T"` 所实现的 trait 的引用。

其次，如果 `"&Draw"` 是一个普通指针，并且 `"txt"` 是这种类型，那么表达式 `"txt.draw()"` 将调用同一个函数，与 `"txt"` 名称所引用的对象无关。然而，我们需要的是分发，即当 `"draw_text"` 接收到一个 `"Text"` 时，调用与 `"Text"` 类型关联的 `"draw"` 方法；当 `"draw_text"` 接收到一个 `"BoxedText"` 时，调用与 `"BoxedText"` 类型关联的 `"draw"` 方法。而这正是实际发生的事情。

因此，`"&Draw"` 并不是一个普通指针，而是一个能够根据所引用对象的类型来选择正确方法调用的指针。这也是一种分发，但它发生在运行时，因此被称为“动态分发”。

在 C++ 中，动态分发通过 `"virtual"` 关键字来实现，尽管其机制略有不同。



### 静态分派 vs. 动态分派

你可以选择使用静态分派或动态分派。那么，应该选择哪一种呢？

与任何静态与动态的困境一样，这里的“静态”意味着“编译时”，“动态”意味着“运行时”。静态分派需要稍长的编译时间，但能生成更快的代码；然而，如果编译器没有足够的信息，动态方案便是唯一可行的选择。

假设在展示分派问题的解决方案之前给出的示例程序中，存在以下需求：要求用户输入一个字符串，如果该字符串是 `"b"`，则打印带框文本；对于其他任何输入，则打印不带框的文本。

使用静态分派时，程序的最后部分变成：

```
// 方案 1 //
fn draw_text(txt: T) where T: Draw {
txt.draw();
}
let mut input = String::new();
std::io::stdin().read_line(&mut input).unwrap();
if input.trim() == "b" {
draw_text(boxed_greeting);
} else {
draw_text(greeting);
}
```

而使用动态分派时，代码是这样的：

```
// 方案 2 //
fn draw_text(txt: &Draw) {
txt.draw();
}
let mut input = String::new();
std::io::stdin().read_line(&mut input).unwrap();
let dr: &Draw = if input.trim() == "b" {
&boxed_greeting
} else {
&greeting
};
draw_text(dr);
```

静态分派要求你编写多次函数调用，而动态分派允许你将用户选择的对象保存在变量 `"dr"` 中，然后只需编写一次函数调用即可。

此外，静态分派使用泛型函数，这种技术可能导致代码膨胀，因此最终可能反而更慢。

