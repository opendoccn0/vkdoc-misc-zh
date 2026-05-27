# 17. 输入/输出与错误处理

在本章中，你将学习：

-   如何从用于启动程序的命令行获取参数
-   如何在退出程序时向操作系统返回一个状态码
-   如何获取和设置进程的环境变量
-   处理运行时错误的技术和最佳实践
-   如何从控制台键盘读取以及如何向控制台屏幕写入
-   如何将基本类型转换为字符串
-   如何读取或写入二进制文件
-   如何逐行读取文本文件

## 命令行参数

程序最基本的输入形式是通过命令行。

```rust
let command_line: std::env::Args = std::env::args();
for argument in command_line {
    println!("[{}]", argument);
}
```

如果将此程序编译成一个名为 `main` 的文件，并且通过输入命令行 `./main   first    second` 来启动该文件，它将输出：

```
[./main]
[first]
[second]
```

标准库函数 `args()` 返回一个遍历命令行参数的迭代器。该迭代器的类型是 `Args`，它生成 `String` 类型的值。生成的第一个值是程序名称，包含访问它所使用的路径。其余值则是程序参数。

通常，任何空白字符都会被移除；要保留空白字符，你需要将参数用引号括起来，引号随后会被移除。如果你启动 `./main " first argument" "second argument  "`，它将输出：

```
[./main]
[ first argument]
[second argument  ]
```

这个程序可以简化为：

```rust
for a in std::env::args() {
    println!("[{}]", a);
}
```

## 进程返回码

程序最基本的输出形式是其返回码。

```rust
std::process::exit(107);
```

该程序在调用 `exit()` 函数时会立即终止，并向启动它的进程返回数字 `107`。

如果这个程序在 Unix、Linux 或 MacOS 的控制台中启动，之后你输入 `echo $?` 命令，很可能会在控制台上看到输出 `107`。相应的 Windows 命令是 `echo %errorlevel%`。

## 环境变量

另一种输入/输出形式是通过环境变量。

```rust
for var in std::env::vars() {
    println!("[{}]=[{}]", var.0, var.1);
}
```

这个程序会为每个环境变量打印一行。然而，若要读取或写入特定的环境变量，以下代码更为合适：

```rust
print!("[{:?}]", std::env::var("abcd"));
std::env::set_var("abcd", "This is the value");
print!(" [{:?}]", std::env::var("abcd"));
```

很可能，这将输出：`[Err(NotPresent)] [Ok("This is the value")]`。首先，`abcd` 环境变量可能尚未定义，因此调用 `var()` 函数会返回 `Result` 值的 `Err` 变体。特定的错误类型是枚举 `NotPresent`。然后，通过调用 `set_var()` 函数，为当前进程设置了该环境变量。因此，在下次尝试获取它时，就能找到它，并且其字符串值会在 `Ok` 变体中返回。

类似的程序如下所示：

```rust
print!("{}",
    if std::env::var("abcd").is_ok() {
        "Already defined"
    } else {
        "Undefined"
    }
);
std::env::set_var("abcd", "This is the value");
print!(", {}.",
    match std::env::var("abcd") {
        Ok(value) => value,
        Err(err) => format!("Still undefined: {}", err),
    }
);
```

它将输出：`Undefined, This is the value.`

## 从控制台读取输入

对于面向命令行的程序而言，获取输入的典型方式是从键盘读取一行内容，直到用户按下回车键。这类输入也可能被重定向，改为从文件或其他进程的输出中读取。

```rust
let mut line = String::new();
println!("{:?}", std::io::stdin().read_line(&mut line));
println!("[{}]", line);
```

当此程序启动时，它会等待你从键盘输入，直到你按下某些键并回车。例如，如果你输入"`Hello`"，然后按下回车键，程序将输出：

```
Ok(6)
[Hello
]
```

`stdin`函数会返回一个句柄，指向当前进程的标准输入流。可以在这个句柄上调用`read_line`函数。该函数会等待标准输入流中出现行结束符或文件结束符，然后尝试读取输入缓冲区中的所有字符。这次读取可能会失败，因为可能有另一个线程正在同时读取。

如果读取成功，读取到的字符会被放入一个字符串对象中，并赋值给`line`变量——该变量作为可变对象的引用参数传入。`read_line`函数会返回一个`Ok`结果对象，其数据为读取到的字节数。注意这里的字节数是`6`，因为除了字符串`Hello`的五个字节外，还有一个行结束控制字符。事实上，当打印`line`变量时，结束的方括号会打印在单独的一行，因为行结束字符也被一并打印了。

如果`read_line`函数无法从标准输入流中读取字符，它会返回一个`Err`结果对象，并且不会改变`line`变量的值。

接下来看看从标准输入流中读取多行时会发生什么。

```rust
let mut text = format!("First: ");
let inp = std::io::stdin();
inp.read_line(&mut text).unwrap();
text.push_str("Second: ");
inp.read_line(&mut text).unwrap();
println!("{}: {} bytes", text, text.len());
```

如果你运行此程序时，输入“eè€”，然后按回车，再输入“Hello”，再次按回车，程序将输出：

```
First: eè€
Second: Hello
: 28 bytes
```

如果你的键盘无法输入这些字符，可以尝试输入任意非 ASCII 字符。

首先，请注意最后一行打印的字符串跨了三行，因为它包含两个行结束字符。此外，它还包含 7 字节的 ASCII 字符串`First:`以及 8 字节的 ASCII 字符串`Second: `。`Hello`也是一个 ASCII 字符串，长度为 5 字节。正如我们在另一章中看到的，`eè€`字符串包含 6 字节，因此总计 7 + 6 + 1 + 8 + 5 + 1 = 28 字节。

其次，让我们看看`text`变量的内容是如何构建的。注意`read_line`函数会将输入的行追加到其参数指定的对象中，而不是覆盖它。`text`变量初始化为包含`First:`。然后，在第三行代码中，第一行输入被追加到这些内容之后。接着，在第四行，字符串字面量`Second:`被追加到其后。最后，在第五行，第二行输入被追加。

第三，请注意当`read_line`函数读取输入缓冲区后，会清空它，因为再次调用该函数时，原始缓冲区中的内容不会被再次读取。

第四，注意每次调用`read_line`之后，都跟了一个`unwrap`调用，但其返回值被忽略了。这个调用其实可以省略。

```rust
let mut text = format!("First: ");
let inp = std::io::stdin();
inp.read_line(&mut text);
text.push_str("Second: ");
inp.read_line(&mut text);
println!("{}: {} bytes", text, text.len());
```

然而，在编译此程序时，编译器会对两次`read_line`调用发出警告`unused \`std::result::Result\` which must be used`。这意味着`read_line`返回了一个`Result`类型的值，而这个值被忽略或未使用。Rust 认为忽略`Result`类型的返回值是危险的，因为这种类型可能代表运行时错误，而程序逻辑并未考虑这类错误。这在生产代码中是危险的，在调试代码中同样不合适，因为它会隐藏你正在寻找的错误。

因此，在调试代码中，始终至少写一个`.unwrap()`子句是合适的。但在生产代码中，问题就没那么简单了。

### 合理的运行时错误处理

在实际的软件中，经常需要多次调用返回`Result`类型值的函数。我们将这类函数称为“易错”函数。一个易错函数通常返回`Ok`，但在异常情况下会返回`Err`。

在 C++、Java 和其他面向对象语言中，标准错误处理技术基于所谓的“异常”以及“throw”、“try”和“catch”关键字。在 Rust 中，没有这些概念；所有错误处理都基于`Result`类型、其相关函数以及`match`语句。

假设你正在编写一个典型的函数`f`，为了完成任务，它需要调用几个易错函数：`f1`、`f2`、`f3`和`f4`。每个函数在失败时返回错误消息，成功时返回结果。如果某个函数失败，`f`函数应立即将该错误消息作为自己的错误消息返回。如果某个函数成功，其结果应作为参数传递给下一个函数。最后一个函数的结果作为`f`函数的结果返回。

一种可能的写法如下：

```rust
fn f1(x: i32) -> Result {
    if x == 1 {
        Err(format!("Err. 1"))
    } else {
        Ok(x)
    }
}
fn f2(x: i32) -> Result {
    if x == 2 {
        Err(format!("Err. 2"))
    } else {
        Ok(x)
    }
}
fn f3(x: i32) -> Result {
    if x == 3 {
        Err(format!("Err. 3"))
    } else {
        Ok(x)
    }
}
fn f4(x: i32) -> Result {
    if x == 4 {
        Err(format!("Err. 4"))
    } else {
        Ok(x)
    }
}
fn f(x: i32) -> Result {
    match f1(x) {
        Ok(result) => {
            match f2(result) {
                Ok(result) => {
                    match f3(result) {
                        Ok(result) => f4(result),
                        Err(err_msg) => Err(err_msg),
                    }
                }
                Err(err_msg) => Err(err_msg),
            }
        }
        Err(err_msg) => Err(err_msg),
    }
}
match f(2) {
    Ok(y) => println!("{}", y),
    Err(e) => println!("Error: {}", e),
}
match f(4) {
    Ok(y) => println!("{}", y),
    Err(e) => println!("Error: {}", e),
}
match f(5) {
    Ok(y) => println!("{}", y),
    Err(e) => println!("Error: {}", e),
}
```

这将输出：

```
Error: Err. 2
Error: Err. 4

```

很明显，随着调用次数的增加，这种模式变得难以处理，因为每增加一次调用，缩进级别就会增加两层。

以下代码可以通过替换`f`函数来使其线性化：

```rust
fn f(x: i32) -> Result {
    let result1 = f1(x);
    if result1.is_err() { return result1; }
    let result2 = f2(result1.unwrap());
    if result2.is_err() { return result2; }
    let result3 = f3(result2.unwrap());
    if result3.is_err() { return result3; }
    f4(result3.unwrap())
}
```

每个中间结果都存储在一个临时变量中，然后使用`is_err`函数检查该变量。如果失败，则返回该结果；如果成功，则使用`unwrap`函数提取实际结果。

这种模式非常典型，以至于语言中引入了该语言特性。以下是`f`函数的等效版本：

```rust
fn f(x: i32) -> Result {
    f4(f3(f2(f1(x)?)?)?)
}
```

问号是一个特殊的宏，当应用于类似`e?`的表达式时，如果`e`是泛型类型`Result<T,E>`，则会被展开为表达式`match e { Some(v) => v, _ => return e }`；相反，如果`e`是泛型类型`Option<T>`，则会被展开为表达式`match e { Ok(v) => v, _ => return e }`。换句话说，该宏会检查其参数是否为`Some`或`Ok`，如果是则解包，否则将其作为包含该表达式的函数的返回值返回。

## Rust 错误处理与输入/输出

### 使用问号运算符进行错误处理

它只能应用于类型为`Result<T,E>`或`Option<T>`的表达式，并且当然，它只能用于具有适当返回值类型的函数内部。如果封闭函数的返回值类型是`Result<T1,E>`，则问号宏只能应用于类型为`Result<T2,E>`的表达式，其中`T2`可能与`T1`不同，但`E`必须相同；相反，如果封闭函数的返回值类型是`Option<T1>`，则问号宏只能应用于类型为`Option<T2>`的表达式。

因此，构建稳健错误处理的正确模式如下。每个包含对可能失败函数调用的函数都应该是可能失败的函数，或者应该在`match`语句（或类似的处理方式）中处理`Result`值。在第一种情况下，每次调用可能失败的函数后都应跟一个问号以传播错误条件。`main`函数（或辅助线程的起始函数）不能是可能失败的函数，因此，在调用链的某个点上，应该有一个针对`Result`值的`match`语句。

### 写入控制台

在我们编写的几乎所有程序片段中，我们都已经向控制台写入过内容，但我们总是使用`print`或`println`宏，这些宏是通过标准库函数实现的。然而，你也可以直接使用库函数向控制台打印一些文本。

```
use std::io::Write;
//非法：std::io::stdout().write("Hi").unwrap();
//非法：std::io::stdout().write(String::from("Hi")).unwrap();
std::io::stdout().write("Hello ".as_bytes()).unwrap();
std::io::stdout().write(String::from("world").as_bytes()).unwrap();
```

这将打印：`Hello world`。

`stdout`标准库函数返回当前进程标准输出流的句柄。在该句柄上，可以应用`write`函数。

不过，`write`函数不能直接打印静态字符串或动态字符串，当然也不能直接打印数字或一般的复合对象。

`write`函数接收一个`&[u8]`类型的参数，这是一个字节切片的引用。这些字节将作为UTF-8字符串打印到控制台。因此，如果你想打印一个不是UTF-8格式字节切片的对象，首先必须将其转换为这种形式。

要将静态字符串和动态字符串都转换为字节切片的引用，可以使用`as_bytes`函数。此函数仅返回字符串第一个字节的地址以及字符串对象使用的字节数。这些值已经包含在字符串对象的头部，因此该函数效率极高。

最后，请注意`write`函数返回一个`Result`类型的值，也就是说，它是一个可能失败的函数。如果你非常确定它不会失败，最好在其返回值上调用`unwrap`函数。

### 将值转换为字符串

如果你想打印其他类型值的文本表示形式，可以尝试使用为所有基本类型定义的`to_string`函数。

```
let int_str: String = 45.to_string();
let float_str: String = 4.5.to_string();
let bool_str: String = true.to_string();
print!("{} {} {}", int_str, float_str, bool_str);
```

这将打印：`45 4.5 true`。

`to_string`函数会分配一个`String`对象，其头部在栈上，内容在堆上。因此，它效率不是特别高。

### 文件输入/输出

除了读写控制台，在Rust中读写二进制文件和文本顺序文件也相当容易。

```
use std::io::Write;
let mut file = std::fs::File::create("data.txt").unwrap();
file.write_all("eè€".as_bytes()).unwrap();
```

第二行调用`create`函数在文件系统的当前文件夹中创建一个名为`data.txt`的文件。这个函数是可能失败的，如果成功创建了文件，它会返回一个指向刚创建文件的文件句柄。

最后一行调用`write_all`函数向新创建的文件中写入一些字节。保存的字节是代表字符串`eè€`的六个字节。

假设在当前目录下存在你通过运行上一个程序刚刚创建的名为`data.txt`的文本文件，你可以通过运行以下程序来读取该文件。

```
use std::io::Read;
let mut file = std::fs::File::open("data.txt").unwrap();
let mut contents = String::new();
file.read_to_string(&mut contents).unwrap();
print!("{}", contents);
```

该程序将打印：`eè€`。

第二行调用`open`函数打开当前文件夹中一个名为`data.txt`的现有文件。如果文件不存在，或者由于任何原因无法访问，此函数会失败。如果成功，该文件的文件句柄将赋给`file`变量。

第四行在`file`句柄上调用`read_to_string`函数，将该文件的所有内容读取到一个字符串变量中，该变量通过引用传递给一个可变对象。

最后一行将刚刚从文件中读取的内容打印到控制台。

现在你可以将一个文件复制到另一个文件中。但如果文件很大，在写入之前将其全部加载到字符串中是不可能的。需要一次读取和写入一部分。然而，读取和写入很小的部分效率低下。

这是一个效率相当高的文件复制程序。

```
use std::io::Read;
use std::io::Write;
let mut command_line: std::env::Args = std::env::args();
command_line.next().unwrap();
let source = command_line.next().unwrap();
let destination = command_line.next().unwrap();
let mut file_in = std::fs::File::open(source).unwrap();
let mut file_out = std::fs::File::create(destination).unwrap();
let mut buffer = [0u8; 4096];
loop {
let nbytes = file_in.read(&mut buffer).unwrap();
file_out.write(&buffer[..nbytes]).unwrap();
if nbytes < buffer.len() { break; }
}
```

该程序必须通过传递两个命令行参数来启动。第一个是源文件的路径，第二个是目标文件的路径。

从第三行到第六行，将第一个参数的内容赋给`source`变量，将第二个参数的内容赋给`destination`变量。

接下来的两行打开这两个文件。首先打开源文件，并将新的句柄赋给`file_in`变量。然后创建目标文件（如果已存在则截断），并将新的句柄赋给`file_out`变量。

然后，在栈上分配一个4096字节的缓冲区。

最后，一个循环反复从源文件读取一个4096字节的数据块，并将其写入输出文件。读取的字节数自动等于缓冲区的长度。但如果文件的剩余部分不够长，则读取的字节数会少于4096，甚至为零。

因此，读取的字节数被放入`nbytes`变量中。

对于大于4096字节的文件，第一次迭代读取的字节数将是4096，因此还需要一些其他迭代。对于较小的文件，一次迭代就足够了。

无论如何，缓冲区会被写入文件，写入字节数等于读取的字节数。因此，会从缓冲区开头截取到读取字节数的切片。

然后，如果读取的字节数小于缓冲区的长度，则循环终止，因为已到达输入文件的末尾。否则，循环继续其他迭代。

请注意，无需显式关闭文件。一旦文件句柄超出其作用域，文件就会自动关闭，保存并释放所有内部临时缓冲区。

## 处理文本文件

我们已了解如何按顺序读取或写入任意数据的文件。

但当文件包含原始文本（如程序源文件）时，逐行处理会更加方便。

例如，若想计算文本文件的总行数，以及其中空行或仅含空白字符的行数，可以编写如下程序：

```
let mut command_line = std::env::args();
command_line.next();
let pathname = command_line.next().unwrap();
let counts = count_lines(&pathname).unwrap();
println!("file: {}", pathname);
println!("n. of lines: {}", counts.0);
println!("n. of empty lines: {}", counts.1);
fn count_lines(pathname: &str)
-> Result {
use std::io::BufRead;
let f = std::fs::File::open(pathname)?;
let f = std::io::BufReader::new(f);
let mut n_lines = 0;
let mut n_empty_lines = 0;
for line in f.lines() {
n_lines += 1;
if line?.trim().len() == 0 {
n_empty_lines += 1;
}
}
Ok((n_lines, n_empty_lines))
}
```

若将此程序（包含在常规的`main`函数中）保存为名为`countlines.rs`的文件，编译后以`countlines.rs`为参数运行，将输出：

```
file: countlines.rs
n. of lines: 26
n. of empty lines: 2
```

第一行中，调用`args`获取命令行迭代器，并将其存储在`command_line`变量中。

第二行中，丢弃了第零个命令行参数。

第三行中，消耗第一个命令行参数并将其赋值给`pathname`变量。若不存在该参数，程序将崩溃。

第四行中，调用稍后定义的`count_lines`函数，并传入待读取文件路径的引用。这是一个可能出错的操作。若成功，该函数返回一个包含两个值的元组：读取文件中的总行数，以及空行或仅含空白字符的行数。这对值被赋值给`counts`变量。

第五、六、七行是打印语句。

从第九行开始，是`count_lines`函数的声明。它接收一个字符串切片作为参数，并返回一个`Result`类型。若成功，返回一对`u32`数值；若失败，则返回标准I/O错误。

调用`open`函数以获取由参数指定路径文件的句柄。其后的问号表示：若`open`函数失败，`count_lines`函数会立即返回与`open`函数相同的错误代码。

默认情况下，对文件的操作是不带缓冲的。这在你不需要缓冲，或希望自行实现缓冲时是最优选择。但若你更倾向于使用带缓冲的流，可以从"原始"文件句柄创建`BufReader`对象。由于文本行通常远小于最佳I/O缓冲区大小，因此读取文本文件时使用带缓冲的输入流效率更高。创建`BufReader`对象后，无需再显式使用`File`对象，可将新创建的对象赋值给另一个名为`f`的变量，从而覆盖原有的变量。

接着，声明并初始化了`n_lines`和`n_empty_lines`两个计数器。

然后，是对文件内容进行循环处理。`BufReader`类型提供了`lines`函数，该函数返回一个迭代器，用于遍历文件中的每一行。注意，Rust的迭代器是惰性的：即不会在内存中一次性存储所有行，而是每次请求一行时，迭代器才会向文件缓冲读取器请求一行，并提供所获取的行。因此，每次迭代时，`for`循环会将下一行放入`line`变量，并执行循环体。

但任何文件读取都可能失败，因此`line`并非简单的字符串；其类型为`Result<String, std::io::Error>`。因此，在使用`line`时，其后需要跟一个问号，以获取其字符串值或返回I/O错误。

在循环体中，每遇到一行，`n_lines`计数器就增加1；而仅当某行通过调用`trim`移除首尾空白后长度为零时，`n_empty_lines`才增加1。

最后一条语句返回成功值`Ok`，其中包含两个计数器的数据。