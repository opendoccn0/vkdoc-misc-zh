# 9. 外部库

> *一条毛巾是对星际 hitchhiker 来说最有用的东西。它既有巨大的实用价值——当你穿越寒冷的外星卫星时，可以裹着它保暖；可以在璀璨如大理石的沙滩上躺着它吸入令人陶醉的海风；可以在赤色星光闪耀的沙漠星球上盖着它入睡；可以用它撑起小船航行在缓慢沉重的河面上；可以浸湿后用于近身格斗；可以缠在头上抵御有毒气体或躲避凶猛野兽的凝视（这种野兽愚蠢到认为如果你看不见它，它就看不见你）；可以在紧急情况下挥舞它作为求救信号，当然，如果它还足够干净的话，也可以用它擦干身体。*
>
> ——道格拉斯·亚当斯，《银河系漫游指南》

本章将展示如何从 Vala 程序中使用外部库提供的功能，即如何为 C API 编写绑定文件。

## 绑定

Vala 最显著的优势之一就是能够以直接的方式使用现有功能，只要这些功能通过 C API 暴露出来。这既适用于直接嵌入项目中的 C 源代码，也适用于（外部）库。这两种情况的过程相同；因此在本章剩余部分，我们只会讨论外部库。

与其他大多数编程语言不同，Vala 不需要任何运行时设施来集成 C 库：所有操作都在编译时完成。尽管如此，当我们从 Vala 引用外部库时，仍然使用常见的术语 *绑定*——但请记住，所需的粘合代码只是声明性的，并且非常轻量。

要为某个库生成绑定，你需要编写一个 `.vapi` 文件，该文件告知 Vala 通常在对应的 `.h` 头文件中找到的常量、全局变量、函数和结构体。虽然 Vala 不能直接使用 C 头文件，但创建 VAPI 声明非常简单。

不过，所选库是否基于 `glib` 对象系统会产生重要区别。对于基于 `GObject` 的库，存在自动创建 VAPI 的流程。对于所有其他库，你必须手动创建 VAPI。

我们将解释这两种情况。让我们从绑定一个非基于 `GObject` 的外部库开始。

> **警告**  
> 绑定 C 库是一项具有挑战性的任务。如果 VAPI 中有任何不完全正确的地方，你很有可能会遇到 C 编译错误和/或运行时崩溃。不要气馁，这对学习来说是一次绝佳的经历。

## 示例：绑定 libxmp

`libxmp` 是一个为 XMP（多媒体音频播放器）创建的小型库，旨在播放 *模块*。模块是一种音乐文件格式，于 1990 年代为 Commodore AMIGA 创建。

`libxmp` 的主要任务是解析模块格式并渲染音频缓冲区。`libxmp` 尚未附带 Vala 绑定。

> **注意**  
> 在手动编写 VAPI 时，最好具备一些使用 C 语言操作该库的经验。请务必始终查阅头文件和官方文档。

我们不会 *完全* 绑定 `libxmp`；这本身就能写成一本书。我们将专注于一些关键领域。

首先，创建一个新文件 `libxmp.vapi` 并将其保存在也将包含示例程序的目录中。请记住，VAPI 文件只是强调声明式语句的 Vala 文件。因此，它们必须包含有效的 Vala 语法。

良好的实践是将外部库的所有功能放在一个专门的命名空间中；因此我们从以下内容开始：

```
1   [CCode (cprefix="XMP_", lower_case_cprefix="xmp_", cheader_filename=" xmp.h")]
2   namespace Xmp
3   {
4   }
```

第一行包含了三个 `CCode` 属性：`cprefix`、`lower_case_cprefix` 和 `cheader_filename`：

1. `cprefix` 指定一个前缀，可以添加到 `namespace`、`struct` 和 **class** 声明中。它将应用于该作用域内所有没有专用 `cname` 的实体。

2. `lower_case_cprefix` 告诉 Vala 将该前缀添加到所有其他声明中。

3. `cheader_filename` 定义了当引用封闭作用域中的某个实体时要 `#include` 的 C 头文件。

### 第一步

作为第一步，我们想打印库的版本字符串和版本代码。在头文件 `xmp.h` 中，我们可以找到以下几行：

```
1   EXPORT extern const char *xmp_version;
2   EXPORT extern const unsigned int xmp_vercode;
```

我们可以安全地忽略 `EXPORT` 部分，它只是指一个宏，该宏抽象出导出库符号时与编译器相关的语法。有趣的部分是 **const char** `*xmp_version` 和 `unsigned` **int** `xmp_vercode`，我们分别将其映射为 **const** 字符串和 **const** uint。因此，我们在 `namespace` 声明中插入以下片段：

```
1   [CCode (cname = "xmp_version")]
2   public const string version;
3   [CCode (cname = "xmp_vercode")]
4   public const uint vercode;
```



#### 注意

不幸的是，每当 Vala 在 VAPI 中遇到 `const` 实体时，默认会派生出一个全大写的 C 语言名称，在本例中分别为 `XMP_version` 和 `XMP_vercode`。这对于 `libxmp` 来说并不适用，因为它们的实际名称不同。因此，我们必须使用专用的 `cname` 代码属性来覆盖这个默认行为。作为设计绑定的通用注意事项，始终要在原始 API 和 Vala 约定之间寻求一个合理的平衡。虽然通常更倾向于贴近 C API 中的名称——以免疏远那些已经使用过该 C 库的开发者——但遵循 Vala 的约定会使 API 使用起来更*自然*。在这个特定案例中，将常量重命名为 `VERSION` 和 `VERCODE`（遵循 Vala 中“常量使用全大写名称”的约定）可能会更合适。

让我们通过将以下代码写入名为 `xmptest.vala` 的文件来测试我们的 VAPI：

```vala
1   int main( string[] args )
2   {
3       print( "Using XMP version %s (%u)\n", Xmp.version, Xmp.vercode );
4       return 0;
5   }
```

编译时，我们需要告知 Vala 它应包含我们刚刚在 `libxmp.vapi` 中编写的声明：

```bash
1   $ valac -o xmptest --pkg=libxmp --vapidir=. xmptest.vala
```

我们之前已经使用过 `--pkg` 命令行参数来添加外部库。请注意，你可以使用 `--vapidir` 来添加 VAPI 搜索目录。这对于自定义 VAPI 文件是必需的（或者如果你想覆盖 Vala 编译器附带的任何 VAPI 文件）。在我的机器上运行 `xmptest` 会产生以下输出：

```
1   $ ./xmptest
2   Using XMP version 4.4.1 (263169)
```

### 步骤 2

在这一步，我们将绑定 `xmp_get_format_list()`，该函数返回 `libxmp` 所能识别的模块格式列表。它在 `xmp.h` 中的定义如下：

```c
1   EXPORT char **xmp_get_format_list(void);
```

一个指向 `char` 指针的指针，看起来我们可以将其映射为 Vala 中的 `string[]`。因此，我们在 VAPI 中添加以下内容：

```vala
1   public string[] get_format_list();
```

我们尝试在 `xmptest.vala` 的 `main()` 函数中按如下方式使用这个函数：

```vala
1   foreach ( var format in Xmp.get_format_list() )
2   {
3       print( "XMP recognizes format '%s'\n", format );
4   }
```

现在编译这个示例会导致生成的 C 代码中出现一个意外的错误：

```
1   xmptest.c:25:32: error: too many arguments to function call, expected 0, have 1
2           _tmp1_ = xmp_get_format_list (&_tmp0_);
3                    ~~~~~~~~~~~~~~~~~~~  ^~~~~~~
4   /usr/local/include/xmp.h:330:1: note: 'xmp_get_format_list' declared here
5   EXPORT char      **xmp_get_format_list (void);
6   ^
7   /usr/local/include/xmp.h:23:17: note: expanded from macro 'EXPORT'
8   #define EXPORT __attribute__ ((visibility ("default")))
9                   ^
10   1 error generated.
11   error: cc exited with status 256
12   Compilation failed: 1 error(s), 0 warning(s)
```

忽略 `EXPORT` 的干扰信息，看起来 Vala 将调用 `get_format_list()` 转换成了下面这一行：

```
1   _tmp1_ = xmp_get_format_list (&_tmp0_);
```

我们可以观察到一个额外的参数 (`&_tmp0_`)，这是出乎意料且错误的，因为 `xmp_get_format_list()` 不接受任何参数。这个参数之所以被添加，是因为 Vala 处理数组的方式：默认情况下，每当 Vala 数组作为参数使用时，它会被转换成传递两个参数的 C 代码：一个持有指向元素的指针，另一个用于数组中元素的数量。由于我们的函数本应返回一个 `string` 数组，Vala 便假定元素数量也会一并返回。

查阅相应的 `libxmp` 文档，我们可以找到关于 `xmp_get_format_list()` 返回值参数的以下说明：

> “一个以 NULL 结尾的字符串数组，包含所有支持的模块格式的名称。”

对于这样的情况，Vala 支持布尔类型的 `CCode` 属性 `array_null_terminated`。相应地修改 VAPI 可以使编译成功：

```vala
1   [CCode (array_null_terminated = true)]
2   public string[] get_format_list();
```

我们现在可以运行 `xmptest`，结果类似于以下（截断的）输出：

```
1   $ ./xmptest
2   Using XMP version 4.4.1 (263169)
3   XMP recognizes format 'Fast Tracker II'
4   XMP recognizes format 'Amiga Protracker/Compatible'
5   XMP recognizes format 'Startrekker'
6   XMP recognizes format 'Soundtracker'
7   [...]
8   XMP recognizes format 'Titanics Player'
9   xmptest(37464,0x7fff8f7ec340) malloc: *** error for object 0x107dc98a9: pointer being freed was not allocated
10   *** set a breakpoint in malloc_error_break to debug
11   [1]    37464 abort      ./xmptest
```

虽然大部分输出看起来正常，但在程序终止时我们仍然遇到了一个意外的运行时错误——一个本不该被释放的内存块被释放了。错误信息并未明确指出问题发生的确切位置，因此让我们在调试器中运行程序以获取回溯信息：

```
1   (lldb) bt
2   * thread #1, queue = 'com.apple.main-thread', stop reason = signal SIGABRT
3     * frame #0: 0x00007fff56c04e3e libsystem_kernel.dylib` pthread_kill + 10
4       frame #1: 0x00007fff56d43150 libsystem_pthread.dylib`pthread_kill + 333
5       frame #2: 0x00007fff56b61312 libsystem_c.dylib`abort + 127
6       frame #3: 0x00007fff56c5e866 libsystem_malloc.dylib`free + 521
7       frame #4: 0x0000000100000f11 xmptest`_vala_array_destroy + 97
8       frame #5: 0x0000000100000e63 xmptest`_vala_array_free + 35
9       frame #6: 0x0000000100000dd3 xmptest`_vala_main + 275
10       frame #7: 0x0000000100000ea2 xmptest`main + 34
11       frame #8: 0x00007fff56ab5115 libdyld.dylib`start + 1
12       frame #9: 0x00007fff56ab5115 libdyld.dylib`start + 1
```

问题部分位于第 4 帧，即 `_vala_array_destroy()`。这是 Vala 为指针数组创建的一个辅助函数。内存管理是绑定 C 库时的主要挑战之一。在这种情况下，看起来 `xmp_get_format_list()` 返回了一个指向内部内存部分的指针，我们不应对该指针调用 `free()`。

默认情况下，Vala 将返回值视为 `owned`（拥有），这意味着客户端代码会获取该值的所有权，因此也负责在使用后释放内存。为了改变这一点，我们可以使用 `unowned` 限定符：

```vala
1   [CCode (array_null_terminated = true)]
2   public unowned string[] get_format_list();
```

再次编译并运行 `xmptest`，该错误便会消失。



### 步骤 3

在这一步中，我们要绑定 `xmp_test_module()` 函数，该函数用于检查 `libxmp` 是否能识别给定文件的格式。`xmp.h` 中的相关部分如下：

```
1   EXPORT int xmp_test_module(char *, struct xmp_test_info *);
```

该函数接受两个参数：一个指向文件名的 `char*` 和一个指向包含模块测试信息的结构体的 `struct xmp_test_info *`。它返回一个 `int`eger 值。根据文档，第二个参数仅用于写入；因此我们应将其绑定为一个 `out` 参数。我们来看看这个结构体在 `xmp.h` 中是如何定义的：

```
1   struct xmp_test_info {
2      char name[XMP_NAME_SIZE];    /* 模块标题 */
3      char type[XMP_NAME_SIZE];    /* 模块格式 */
4   };
```

在该文件的更早部分，你还可以找到：

```
1   #define XMP_NAME_SIZE  64  /* 模块名称和类型的大小 */
```

这意味着该结构体包含两个固定长度的字符缓冲区，我们可以在 VAPI 中类似地声明它们。然而，由于模块标题和模块格式都是以 null 结尾的字符串，将它们直接映射为字符串可能更有意义。因此，我们在 `libxmp.vapi` 中添加以下几行：

```
1   [CCode (cname = "struct xmp_test_info", cheader_filename = "xmp.h", destroy_function = "", has_type_id = false)]
2   public struct TestInfo
3   {
4       public string name;
5       public string type;
6   }
```

该结构体被绑定为 Vala 的 `struct`。请注意两个新的 `CCode` 代码属性 `destroy_function` 和 `has_type_id`：

1. 某些 C 结构体带有专门的函数来释放结构体占用的资源。如果你有这样的结构体，可以在此处指定其 `destroy_function`。
2. `has_type_id` 适用于类、结构体和枚举，用于决定是否在 `glib` 类型系统中注册相应的 `GType`。

现在，我们可以将 `TestInfo` 指定为 `test_module()` 的 `out` 参数：

```
1   public static int test_module( string path, out TestInfo info );
```

在 `xmptest.vala` 中使用此函数的方式如下：

```
1   int main( string[] args )
2   {
3       if ( args.length \n", args[0] );
6           return -1;
7       }

9       Xmp.TestInfo info;
10       var valid = Xmp.test_module( args[1], out info );

12       if ( valid == 0 )
13       {
14          print( "Valid '%s' module: '%s'\n", info.type, info.name );
15       }
16       else
17       {
18          print( "Can't recognize module %s\n", args[1] );
19       }

21       return 0;
22   }
```

首先，我们检查是否接收到了两个参数。如果没有，则打印出用法字符串并返回 `-1`。否则，我们创建一个 `Xmp.TestInfo` 变量来保存返回参数，然后调用 `test_module()`，传入给定的模块 `path`。根据其返回值，我们要么显示识别到的模块 `type` 和 `name`，要么输出失败信息。

要在你的机器上运行此程序，你需要有一个有效的模块文件。可以从优秀的 [*AMIGA Music Preservation*](http://amp.dascene.net/) 网站或 [*Vanille.de: My AMIGA History*](https://www.vanille.de/mickey/my-amiga-history/) 网站上获取，该网站提供了许多由鄙人数年前创作的模块。

为了测试我们的绑定，让我们用一个有效的模块来运行 `xmptest`：

```
1   $ ./xmptest ~/privates/abgeschlossen/modules/themeofm.mod
2   Valid 'Amiga Protracker/Compatible' module: 'theme-of-magic'
```

现在用一个无效的文件来测试：

```
1   $ ./xmptest /tmp/foo
2   Can't recognize module '/tmp/foo'
```

### 步骤 4

现在让我们尝试加载模块。为此，`libxmp` 在 `xmp.h` 中提供了三个函数：

```
1   EXPORT int xmp_load_module(xmp_context, char *);
2   EXPORT int xmp_load_module_from_memory(xmp_context, void *, long);
3   EXPORT int xmp_load_module_from_file(xmp_context, FILE *, long);
```

所有这三个函数都将 `xmp_context` 作为第一个参数，并支持从文件路径（`char*`）、内存中的缓冲区（`void*`）或 POSIX 的 `FILE*` 加载。

如果你花点时间浏览一下 `xmp.h` 中定义的其他函数，你会注意到一个常见的 API 模式，这不仅适用于 `libxmp`：许多 C 函数都操作一个数据结构，并将该数据结构作为第一个参数。虽然我们可以将这些函数映射为独立函数（接受相应的 Vala `struct` 参数），但这不太面向对象。将函数和数据捆绑在一起，即声明一个类，会更有意义。

`xmp_context` 是表示模块*播放器*的核心数据结构。它通过函数 `xmp_create_context()` 创建，并通过 `xmp_free_context (xmp_context c)` 释放。在头文件 `xmp.h` 中，`xmp_context` 是通过 `char*` 引用的——而不是包含各个字段的结构体——因此是私有的。

我们按如下方式创建一个 `Player` 类：

```
1   [Compact]
2   [CCode (cname = "char", cheader_filename = "xmp.h", free_function = " xmp_free_context")]
3   public class Player
4   {
```

我们不使用任何 `GObject` 特性；因此我们可以将其设为 `[Compact]` 类。`CCode` 属性 `free_function` 适用于类，允许我们指定在类的“析构函数”被调用时执行的函数：

```
1      [CCode (cname = "xmp_create_context")]
2      public Player();
3   }
```

我们通过映射函数 `xmp_create_context` 来获得一个类“构造函数”。在任何 VAPI 中，默认情况下，“实例”参数会被作为第一个参数传递；因此我们不需要显式提及它：

```
1      [CCode (cname = "xmp_load_module")]
2      public int load_module( string path );
3      [CCode (cname = "xmp_load_module_from_memory")]
4      public int load_module_from_memory( uint8[] buffer );
5      [CCode (cname = "xmp_load_module_from_file")]
6      public int load_module_from_file( Posix.FILE file, long size );
7   }
```

加载模块的三个方法仅参数列表不同。注意，我们不需要指定 `xmp_context` 参数，因为如前所述，Vala 会将其隐式插入到参数列表中。

对于第三个函数，我们引用了 `Posix.FILE`。这是一个映射 `Posix.FileStream` 的数据结构，定义在 `posix.vapi` 中。我们现在使用的是另一个 VAPI 中定义的实体，因此我们必须创建一个名为 `libxmp.deps` 的 VAPI 依赖文件，其中每个依赖项占一行：

```
1   posix
```

为了在 `xmptest` 中使用这个类，我们编写如下的 `main()`：

```
1   int main( string[] args )
2   {
3       if ( args.length \n", args[0] );
6          return -1;
7       }

9       var player = new Xmp.Player();
10       var valid = player.load_module( args[1] );
11       if ( valid < 0 )
12       {
13          print( "Can't recognize module '%s'\n", args[1] );
14          return -1;
15       }

17       print( "Module %s successfully loaded\n", args[1] );

19       return 0;
20   }
```

我们创建一个 `Player` 对象并调用 `load_module()`。如果返回值为正，表示 `Player` 已成功加载我们的模块：

```
1   $ ./xmptest bo_traps.mod
2   Module bo_traps.mod successfully loaded
```



### 步骤 5

如前所述，`libxmp` 是模块播放器 `xmp` 背后的主力。虽然它可以解析和解释模块数据，但它仅将其输出渲染到数据缓冲区，即不包含任何音频驱动程序。

为了让我们的 `libxmp` 绑定完成一些真正有用的功能，我们需要再添加三个函数，即 `xmp_start_player()`、`xml_play_frame()` 和 `xml_get_frame_info()`：

```
1   EXPORT int  xmp_start_player   (xmp_context, int, int);
2   EXPORT int  xmp_play_frame     (xmp_context);
3   EXPORT void xmp_get_frame_info (xmp_context, struct xmp_frame_info *);
```

对于 `xmp_start_player()`，有两个 `int` 参数：第一个表示所需的采样率（即质量），第二个代表一组格式标志。在 `xmp.h` 中，这些格式标志定义如下：

```
1   #define XMP_FORMAT_8BIT      (1 << 0)
2   #define XMP_FORMAT_UNSIGNED  (1 << 1)
3   #define XMP_FORMAT_MONO      (1 << 2)
```

我们可以将它们映射为独立的 `int` 常量；但将它们映射为枚举类型则更为优雅。我们在 VAPI 中添加以下内容：

```
1   [CCode (cprefix = "XMP_FORMAT_", has_type_id=false)]
2   public enum FormatFlags
3   {
4       8BIT,
5       UNSIGNED,
6       MONO
7   }
```

这样，我们就有了一个合适的“类型”，并且可以引用，例如，使用 `Xmp.FormatFlags.8BIT | Xmp.FormatFlags.MONO` 来表示 `8BIT` 和 `MONO` 的组合。那么 `xmp_start_player()` 的绑定就变成：

```
1   [CCode (cname = "xmp_start_player)]
2   public int start( int rate = 44100, FormatFlags format = 0 );
```

注意，我们通过添加默认参数（C 语言缺乏此特性）改进了绑定。

在 VAPI 中绑定 `xmp_play_frame()` 很简单：

```
1   [CCode (cname = "xmp_play_frame")]
2   public int play_frame();
```

这里没什么意外。最后但同样重要的是，我们必须绑定 `xmp_get_frame_info()`。这个函数接受一个指向 `struct xmp_frame_info` 的指针作为输出参数，我们需要先绑定这个结构体。它是一个包含 18 个字段的结构体，但我们只需要其中几个。我们在 VAPI 中添加以下声明：

```
1   [CCode (cname = "struct xmp_frame_info", cheader_filename = "xmp.h", destroy_function = "", has_type_id = false)]
2   public struct FrameInfo
3   {
4       [CCode (array_length = false)]
5       uint8[] buffer;
6       int buffer_size;
7       int loop_count;
8   }
```

在 `xmp_play_frame()` 渲染了一个音频帧之后，`xmp_get_frame_info()` 会分配一个内部内存块，该内存块持有此结构体，其中 `buffer` 包含 `uint8` 音频数据，`buffer_size` 包含字节数。为了防止 Vala 期望数组元素数量的额外参数，我们在此将 `array_length` 代码属性设置为 `false`。`xmp_get_frame_info()` 随后声明如下：

```
1   [CCode (cname = "xmp_get_frame_info")]
2   public int get_frame_info( out FrameInfo info );
```

现在，我们已经准备好编写一个程序，该程序“播放”整个模块并将生成的音频数据写入 `stdout`。我们从步骤 4 的程序开始，并添加以下代码：

```
1   var ok = player.start();
2   if ( ok < 0 )
3   {
4      print( "无法开始播放\n" );
5      return -1;
6   }
```

`player_start()` 可能返回一个负值。在这种情况下，我们通过返回 `-1` 来退出 `main()` 函数，表示错误：

```
1   while ( player.play_frame() == 0 )
2   {
3       Xmp.FrameInfo info;
4       player.get_frame_info( out info );
5       if ( info.loop_count > 0 )
6       {
7          break;
8       }
9       Posix.write( stdout.fileno(), info.buffer, info.buffer_size );
10   }
```

在 `while` 循环中，我们调用 `play_frame()`，使用 `get_frame_info()` 获取帧信息，并检查 `loop_count` 是否已大于 `0`。如果是，说明我们已经到达模块末尾，播放器即将重新开始播放这首歌曲。否则，我们将生成的音频数据写入 `stdout`。注意 `stdout` 是一个 `FileStream`，而 `Posix.write` 需要一个文件描述符。

编译完成 `xmptest` 的这一步后，我们可以运行它：

```
1   $ ./xmpptest ~/privates/abgeschlossen/modules/bo_traps.mod >/tmp/mod.raw
2   $ ls -l /tmp/mod.raw
3   -rw-r--r--  1 mickey  wheel  29804629  1 Feb 16:21 /tmp/mod.raw
```

生成的原始文件随后可以被任何支持的命令行音频播放器播放，例如来自 `sox` 包的 `play`：

```
1   $ play --endian big -e signed-integer -c 2 -b 16 -r 44100 /tmp/mod.raw
```

请注意，`raw` 文件不包含描述流格式的元数据；因此，在调用 `play` 时，我们需要指定格式（2 声道，每样本 16 位，采样率 44100Hz）。

## 示例：绑定一个基于 `GObject` 的库

正如我们在前一章中看到的，绑定一个 C 库可能相当复杂。即使对于小型库，也有很多方式引入编译时和/或运行时错误。

绑定基于 `GObject` 的库要简单得多，因为它们具有统一的类型系统和内省能力：在构建过程中，可以*扫描* C 库并生成元数据文件。一些（脚本）语言在运行时读取这些元数据文件并动态创建绑定。

虽然这种无缝集成在 Vala 中无法实现，但我们仍然可以从 `GObject` 内省中受益，这要归功于一个高度自动化的绑定创建过程。需要三个步骤：

1.  获取一个 *gobject 内省文件 (GIR)*。这是一种源自 XML 的标记规范，包含库暴露的所有实体的描述，例如常量、枚举和类型。

2.  使用工具 `vapigen` 生成 VAPI。

3.  通过识别 `out`/`ref` 参数、添加代码属性和/或添加自定义代码来定制生成的绑定。

作为示例，我们现在将绑定 `libgusb`，这是一个基于 `GObject` 的 `libusb` 封装——`libusb` 是一个提供 USB 设备简单访问的跨平台库。

### 获取 GIR 文件

由于 GIR 文件通常是从源代码创建的，您需要下载所需库的源代码分发版。工具 `g-ir-scanner` 会读取源代码文件并创建生成的 `.gir` 文件。

对于 `libgusb`，一旦构建过程成功完成，您将在构建目录中找到 `GUsb-1.0.gir`。

### 生成 VAPI

给定一个 GIR 文件，工具 `vapigen` 就登场了。由于它是 Vala 发行版的一部分，它应该已经安装在您的机器上：

```
1   $ vapigen --pkg=gio-2.0 --library gusb ./GUsb-1.0.gir
```

您现在应该在同一目录中找到 `gusb.vapi` 文件。花点时间浏览一下这个文件（即使只是为了体会我们省去编写的大量代码行）。

### 定制 VAPI

`GObject` 内省并不完美：除了不可避免的少量错误，它并不支持 Vala 的所有语言特性。此外，对于某些构造，源文件中没有足够的语义信息。这可能导致缺失或错误的：

- 可空性规范
- 参数方向（即 `out` 和 `ref`）
- 所有权限定符
- 等等

有时也可能不一定会产生非常面向对象的 API。这就是为什么我们也有机会定制 `vapigen` 创建的 VAPI。

请注意，生成的 VAPI 的第一行类似于：

```
1   /* gusb.vapi 由 vapigen 生成，请勿修改。 */
```

为了定制生成的 VAPI，`vapigen` 允许将您的定制直接编织到输出中。您需要用专用的元数据格式来制定它们。详细的描述不幸地超出了本书的范围。

详情请参考 [Vala 维基](https://wiki.gnome.org/Projects/Vala/Bindings)。



### 示例：使用 libgusb

由于我们现在有了 `libgusb` 的绑定，下面通过一个示例来展示如何使用它。

`libgusb` 最基本的用途是获取连接到机器的 USB 设备列表：

```
1   int main()
2   {
3       var context = new GUsb.Context();
```

我们创建一个新的上下文实例，通过它我们可以访问 `libgusb` 提供的所有功能：

```
1   var devices = context.get_devices();
```

`get_devices()` 方法返回一个 `Device` 对象数组。由于这是一个 `GLib.GenericArray`，我们不能使用标准的 `foreach`/`ìn` 循环进行迭代：

```
1   devices.foreach( ( device ) => {
```

相反，我们必须使用 `foreach` 方法，它接受一个委托（或 lambda），然后对数组中的每个元素调用该委托：

```
1   var str = "%02x:%02x [%04x:%04x] ".printf(
2       device.get_bus(),
3       device.get_address(),
4       device.get_vid(),
5       device.get_pid()
6       );
```

我们构建一个 `string`，表示 USB 总线编号、地址、厂商 ID 和产品 ID：

```
1   device.open();
2   var vendor = device.get_string_descriptor( device.get_manufacturer_index() );
3   var product = device.get_string_descriptor( device.get_product_index() );
```

`open` 设备后，我们查询设备的制造商名称和产品名称：

```
1       str += "%s - %s\n".printf( vendor, product );
2       print( str );
3   } );

5   return 0;
6   }
```

在打印 `str` 之前，我们将这些名称追加到 `str` 中。编译此程序时，请记得告诉 `valac` 我们正在使用 `gusb` 包以及在哪里可以找到它的 `.vapi` 文件：

```
1   $ valac --vapidir=. --pkg=gio-2.0 --pkg=gusb ./gusbScan.vala
```

请注意，我们还必须指定 `--pkg=gio-2.0`，因为 `gusb` 引用了 `gio` 中定义的实体，但 `vapigen` 没有创建相应的 `.deps` 文件。

在我的机器（未连接任何外部 USB 设备的 Apple MacBook Pro）上运行 `gusbScan` 会产生以下输出：

```
1   $ ./gusbScan
2   14:06 [05ac:8289] Apple Inc. - Bluetooth USB Host Controller
3   14:04 [0a5c:4500] Apple Inc. - BRCM20702 Hub
4   14:02 [05ac:025a] Apple Inc. - Apple Internal Keyboard / Trackpad
```

## 总结

Vala 从设计之初就允许简单访问暴露出 C API 的外部库。要使用此类库的功能，你需要有一个 Vala API 描述（VAPI）。对于基于 `GObject` 的库，可以自动生成此类 VAPI。对于所有其他库，必须手动编写。我们已经展示了如何做到这两点，并以一个使用 `libgusb` 的示例结束了本章。

