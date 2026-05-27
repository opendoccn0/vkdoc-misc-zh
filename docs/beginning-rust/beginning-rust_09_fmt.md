# 枚举情况

在本章中，你将学习：

* `enum` 如何帮助定义只能从有限的情况集合中取值的变量
* 如何使用枚举来实现可区分的联合类型
* 如何使用 `match` 模式匹配结构来处理枚举
* 如何使用 `match` 结构来处理其他数据类型，比如整数、字符串和单个字符
* 如何使用布尔守卫来泛化 `match` 结构的模式匹配

## 枚举

与其编写以下代码：

```
const EUROPE: u8 = 0;
const ASIA: u8 = 1;
const AFRICA: u8 = 2;
const AMERICA: u8 = 3;
const OCEANIA: u8 = 4;
let continent = ASIA;
if continent == EUROPE { print!("E"); }
else if continent == ASIA { print!("As"); }
else if continent == AFRICA { print!("Af"); }
else if continent == AMERICA { print!("Am"); }
else if continent == OCEANIA { print!("O"); }
```

不如编写以下等效代码：

```
enum Continent {
    Europe,
    Asia,
    Africa,
    America,
    Oceania,
}
let contin = Continent::Asia;
match contin {
    Continent::Europe => print!("E"),
    Continent::Asia => print!("As"),
    Continent::Africa => print!("Af"),
    Continent::America => print!("Am"),
    Continent::Oceania => print!("O"),
}
```

`enum` 关键字引入了紧随其后的新的 `Continent` 类型。这种类型被称为“枚举类型”，因为它列出了一组项，并在内部为每个项关联一个唯一的数字。在示例中，类型 `Continent` 的允许值是 `Europe`、`Asia`、`Africa`、`America` 和 `Oceania`，它们在内部分别由值 `0u8`、`1u8`、`2u8`、`3u8` 和 `4u8` 表示。

在最简单的情况下，比如上面展示的，这种类型类似于 C 语言中的同名构造。

定义枚举类型后，就可以创建该类型的对象，简称为“枚举”。在示例中，定义了一个 `Continent` 类型的枚举变量 `contin`。

枚举只能以其类型定义中列出的项作为值。这些项被称为“变体”。

请注意，变体的使用必须由其类型名称限定，例如 `Continent::Asia`。

以下代码

```
enum T {A, B, C, D};
let n: i32 = T::D;
let e: T = 1;
```

会在第二行和第三行分别产生一个编译错误，都属于 `mismatched types` 类型。第一个错误描述为 `expected i32, found enum \`main::T\``；而第二个错误描述为 `expected enum \`main::T\`, found integral variable`。因此，枚举不能隐式地转换为数字，数字也不能隐式地转换为枚举。

### `match` 构造

在第一个示例的最后部分，新创建的枚举被一种新的构造使用，该构造以 `match` 关键字开头。

`match` 语句是 Rust 中使用枚举的基本工具，类似于 C 语言中的 `switch` 语句，尽管它们在许多方面有所不同。

首先，请注意 `match` 关键字后面的表达式不必用括号括起来。

其次，各种情况（也称为“分支”）由一个模式组成，后跟符号 `=>`，再跟一个表达式。这些分支用逗号分隔。

无论是在枚举类型的声明中，还是在 `match` 语句中，最后一个项之后都可以选择再加一个逗号。通常，如果你将每个项放在不同的行中，会写这个逗号，这样每行包含项的内容都以逗号结尾；相反，在右花括号之前会省略逗号，例如：

```
enum CardinalPoint { North, South, West, East };
```

我们的 `match` 语句的行为如下所示。

首先，对 `match` 后面的语句进行求值，从而得到一个值，在我们的例子中是 `Continent::Asia`。然后，将该值与（五个）模式中的每一个按它们出现的顺序进行比较，一旦某个模式匹配，就会对该分支的右侧进行求值，并且该语句结束。

请注意，每个分支的右侧必须是一个单独的表达式。到目前为止，我们一直把 `print!` 当作一条语句来使用，但实际上它是一个表达式。

事实上，任何表达式在其后添加一个分号后，都会成为一条有效的语句：

```
let a = 7.2;
12;
true;
4 > 7;
5.7 + 5. * a;
```

这段代码是有效的，尽管它当然什么也不做。

既然调用 `print!` 宏是一个有效的表达式，那么当我们添加分号时，就可以将其用作一条语句。

但是，请注意，有些语句不是有效的表达式。例如，`let a = 3;` 和 `fn empty() {}` 即使没有分号也是不是有效表达式的语句。如果我们这样写：

```
match contin {
    Continent::Europe => let a = 7;,
    Continent::Asia => let a = 7,
    Continent::Africa => fn aaa() {},
    Continent::America => print!("Am"),
    Continent::Oceania => print!("O"),
}
```

前三种情况都会报错，因为在 `=>` 符号右侧没有有效的表达式。

如果你希望在一个分支的右侧求值多个表达式呢？或者求值一个不是表达式的语句呢？在这种情况下，你可以使用一个块：

```
enum Continent {
    Europe,
    Asia,
    Africa,
    America,
    Oceania,
}
let mut contin = Continent::Asia;
match contin {
    Continent::Europe => {
        contin = Continent::Asia;
        print!("E");
    },
    Continent::Asia => { let a = 7; },
    Continent::Africa => print!("Af"),
    Continent::America => print!("Am"),
    Continent::Oceania => print!("O"),
}
```

这里 `contin` 被声明为可变的，然后，如果它的值是 `Europe`，它将被改为 `Asia`，并且会打印字母 `E`。相反，如果它的值是 `Asia`，则会声明另一个变量，初始化后立即销毁。

这两个分支的右侧是一个块，并且因为任何块都是一个表达式，所以这种语法是有效的。

### 关系运算符与枚举

枚举不能使用 `==` 运算符进行比较。实际上，以下程序是非法的：

```
enum CardinalPoint { North, South, West, East };
let direction = CardinalPoint::South;
if direction == CardinalPoint::North { }
```

编译器针对最后一个语句会生成消息 `"binary operation \`==\` cannot be applied to type \`main::CardinalPoint\`"`。因此，要检查枚举的值，你需要使用 `match` 语句。

枚举之所以重要，是因为它们在标准库的许多地方以及其他 Rust 库中都被使用。而 `match` 构造也很重要，因为它是使用枚举所必需的，尽管它常常被封装在其他构造中。

对于枚举，不仅 `==` 运算符被禁止，其他关系运算符也同样被禁止。因此，以下代码也会产生编译错误：

```
enum CardinalPoint { North, South, West, East };
if CardinalPoint::South < CardinalPoint::North { }
```

### 处理所有情况

如果你尝试编译以下程序

```
enum CardinalPoint { North, South, West, East };
let direction = CardinalPoint::South;
match direction {
    CardinalPoint::North => print!("NORTH"),
    CardinalPoint::South => print!("SOUTH"),
}
```

你会得到错误 `"non-exhaustive patterns: \`West\` and \`East\` not covered"`。编译器抱怨在表达式 `direction` 允许的取值中，只考虑了其中两个，而没有考虑表达式值为 `West` 或 `East` 的情况。这是因为 Rust 要求 `match` 语句显式地处理每一种可能的情况。

而以下程序是有效的，因为它考虑了 `match` 参数的所有可能取值：

```
enum CardinalPoint { North, South, West, East };
let direction = CardinalPoint::South;
match direction {
    CardinalPoint::North => print!("NORTH"),
    CardinalPoint::South => print!("SOUTH"),
    CardinalPoint::East => {},
    CardinalPoint::West => {},
}
```

但是，这里最后两个变体（`East` 和 `West`）什么也不做，列出它们仍然很烦人。为了避免列出所有什么都不做的变体，可以使用下划线符号，如下所示：

```
enum CardinalPoint { North, South, West, East };
let direction = CardinalPoint::South;
match direction {
    CardinalPoint::North => print!("NORTH"),
    CardinalPoint::South => print!("SOUTH"),
    _ => {},
}
```

下划线符号始终匹配任何值，因此它可以避免编译错误，因为这样所有情况都已处理。当然，这种“兜底”情况必须是最后一个，以避免捕获到本应不同处理的情况：

```
enum CardinalPoint { North, South, West, East };
let direction = CardinalPoint::South;
match direction {
    CardinalPoint::North => print!("NORTH"),
    _ => {},
    CardinalPoint::South => print!("SOUTH"),
}
```

这个程序不会打印任何内容，因为匹配 `CardinalPoint::South` 的情况永远不会被到达。

`_` 模式对应于 C 语言中的 `default` 情况。

### 对数字使用 `match`

`match` 构造除了在枚举中是必需的之外，也可以用于其他数据类型并且很有用：

```
match "value" {
    "val" => print!("value "),
    _ => print!("other "),
}
match 3 {
    3 => print!("three "),
    4 => print!("four "),
    5 => print!("five "),
    _ => print!("other "),
}
match '.' {
    ':' => print!("colon "),
    '.' => print!("point "),
    _ => print!("other "),
}
```

这将打印：`other three point`。

第一个 `match` 语句的参数是一个字符串，因此它期望分支的左侧是字符串。特别地，没有分支完全匹配，因此采用了默认情况。

第二个 `match` 语句的参数是一个整数，因此它期望分支的左侧是整数。特别地，第一个分支的模式匹配，因此采用了它。

第三个 `match` 语句的参数是一个字符，因此它期望分支的左侧是单个字符。特别地，第二个分支的模式匹配，因此采用了它。

对于参数不是枚举的 `match` 语句，也要求所有可能的情况都被处理。然而，除了枚举和布尔值之外，列出所有单一情况是不可行的；因此，需要使用下划线“兜底”情况。

## 带数据的枚举

Rust 枚举并不总是像上面展示的那样简单：

```rust
enum Result {
    Success(f64),
    Failure(u16, char),
    Uncertainty,
}
// let outcome = Result::Success(23.67);
let outcome = Result::Failure(1200, 'X');
match outcome {
    Result::Success(value) =>
        print!("Result: {}", value),
    Result::Failure(error_code, module) =>
        print!("Error n. {} in module {}",
            error_code, module),
    Result::Uncertainty => {},
}
```

这将打印：`"Error n. 1200 in module X"`。

相反，如果更改注释以重新激活被注释掉的行，并注释掉下一行，程序将打印：`"Result: 23.67"`。

在这段代码中，`Result` 枚举类型的定义中，第一个变体带有一个括号括起来的数据类型（`f64`），第二个变体带有两个类型（`u16` 和 `char`），第三个变体不带任何类型（也没有括号）。

这种声明的作用是，每个具有该 `Result` 类型的对象（例如示例中的变量 `outcome`）都可以具有以下值：它的值可以是 `Result::Success`，并且额外包含一个 `f64` 类型的对象；或者它的值是 `Result::Failure`，并且额外包含一个 `u16` 类型和一个 `char` 类型的对象；或者它的值是 `Result::Uncertainty`，并且不包含任何额外的数据。没有其他可能性。

因此，与 C 语言相比，Rust 的枚举类型将 `enum` 特性与 `union` 特性结合了起来。

与此示例对应的 C 语言程序是：

```c
#include <stdio.h>
int main() {
    enum eResult {
        Success,
        Failure,
        Uncertainty
    };
    struct sResult {
        enum eResult r;
        union {
            double value;
            struct {
                unsigned short error_code;
                char module;
            } s;
        } u;
    } outcome;
    /*
    outcome.r = Success;
    outcome.u.value = 23.67;
    */
    outcome.r = Failure;
    outcome.u.s.error_code = 1200;
    outcome.u.s.module = 'X';
    switch (outcome.r) {
        case Success:
            printf("Result: %g", outcome.u.value);
            break;
        case Failure:
            printf("Error n. %d in module %c",
                outcome.u.s.error_code,
                outcome.u.s.module);
            break;
        case Uncertainty:
            break;
    }
    return 0;
}
```

回到上面的 Rust 代码，你可以看到，要为 `outcome` 变量赋值，需要指定变体的名称（`Result::Success` 或 `Result::Failure`），然后跟上一些用逗号分隔、括号括起来的值，就像函数调用一样（第一种情况是 `(23.67)`，第二种情况是 `(1200, 'X')`）。

当你为此类枚举赋值时，必须在括号内指定与枚举类型所要求类型相匹配的参数。在示例中，对于 `Success` 情况，传入一个浮点数；对于 `Failure` 情况，传入一个整数和一个字符；对于 `Uncertainty` 情况，不传入任何参数。如果你传入其他类型或不同数量的参数，将会出现编译错误。

在 `"match"` 语句中，第一个分支的模式是 `Result::Success(value)`；第二个分支的模式是 `Result::Failure(error_code, module)`。因此，每个模式中的参数数量与其各自声明中定义的数量一致。这里也一样，如果不同则会导致错误。

在这些模式中，声明中的类型位置被替换为了一个名称，该名称不一定要事先声明。例如，在 `f64` 的位置，放置了 `value`。这些名称实际上是变量的声明，这些变量的作用域仅限于声明它们的分支。

当执行到特定分支时，例如 `Success` 分支，该分支括号内的变量（如果存在）会使用变体包含的值进行初始化。在示例中，`value` 变量使用值 `23.67` 进行初始化。当该变量在分支右侧被使用时，它将拥有初始化时的值。

如果你不需要在 `"match"` 语句的模式中使用某个变量的值，为了避免编译器警告，你可以这样做：

```rust
enum Result {
    Success(f64),
    Failure(u16, char),
    Uncertainty,
}
let outcome = Result::Success(23.67);
match outcome {
    Result::Success(_) => print!("OK"),
    Result::Failure(error_code, module) =>
        print!("Error n. {} in module {}",
            error_code, module),
    Result::Uncertainty => {},
}
```

这将打印：`"OK"`。`"Result::Success"` 分支需要一个参数，不提供是非法的，但我们不需要该参数的值，也不想为不需要的东西编造变量名。在这种情况下，下划线符号告诉编译器：“我知道这里你想传给我一个参数，但我用不到它，所以直接丢弃吧”。

## match 表达式

### `match` 表达式

与 `"if"` 表达式类似，也存在 `"match"` 表达式：

```rust
enum CardinalPoint { North, South, West, East };
let direction = CardinalPoint::South;
print!("{}", match direction {
    CardinalPoint::North => 'N',
    CardinalPoint::South => 'S',
    _ => '*',
});
```

这将打印：`"S."`

我们已经看到，如果使用 `"if"` 关键字创建 `if` 表达式，它也必须有一个 `else` 块，并且其返回类型必须与 `else` 关键字之前的块类型相同。

同样适用于 `match` 表达式：`match` 表达式的所有分支的右侧必须具有相同的类型。在示例中，三个分支的值分别是 `'N'`、`'S'` 和 `'*'`，因此它们都是 `char` 类型。

如果第三个分支被替换为 `"_ => {},"`，你将得到编译错误 `"match arms have incompatible types"`。确实，因为两个分支是 `char` 类型，而一个是 `()` 类型，所以无法确定整个 `match` 表达式的类型。

### 在 `match` 结构中使用守卫

假设我们想将整数按以下类别分类：所有负数、零、一，以及其他所有正数：

```rust
for n in -2..5 {
    println!("{} is {}.", n, match n {
        0 => "zero",
        1 => "one",
        _ if n < 0 => "negative",
        _ => "plural",
    });
}
```

此程序将打印：

```
-2 is negative.
-1 is negative.
0 is zero.
1 is one.
2 is plural.
3 is plural.
4 is plural.
```

`"for"` 语句迭代从 `"-2"`（包含）到 `"5"`（不包含）的整数。

对于每个处理的数字，打印该数字及其分类。这种分类由 `"match"` 结构执行，此处它被用作一个表达式，其值为一个字符串。确实，它的每个分支都有一个字符串字面量作为其值。

第三个分支与其他分支不同。它的模式是下划线，因此该分支本应始终匹配，但该模式后面跟着一个由 `"if"` 关键字和一个布尔条件组成的子句。这个子句使得该模式仅在布尔条件为 `true` 时才匹配。