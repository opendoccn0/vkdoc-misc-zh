# Windows 代码实现

```ruby
if RUBY_PLATFORM.include?('win32')
  class LiveMIDI
    # Windows 代码在此
  end
elsif RUBY_PLATFORM.include?('darwin')
  class LiveMIDI
    # Mac 代码在此
  end
elsif RUBY_PLATFORM.include?('linux')
  class LiveMIDI
    # Linux 代码在此
  end
else
  raise "Couldn't find a LiveMIDI implementation for your platform"
end
```

若代码未能找到合适的匹配项，则会抛出异常。

## 与 Windows 多媒体交互

首先从 Windows 开始介绍。代码以这段不寻常的 Ruby 代码开头：

```ruby
class LiveMIDI
  module C
    extend DL::Importable
    dlload 'winmm'
  end
end
```

以下是具体操作：你利用 Ruby 的开放类重新打开了 `LiveMIDI` 类，随后又在类内部定义了一个名为 `C` 的模块！通常我们看到的用法是相反的（模块内包含类），但在 Ruby 中这是合法的。事实上，类不仅可以包含模块，还可以包含其他类。这不仅在特定情况下非常实用，而且从逻辑上也说得通，因为 `Class` 是 `Module` 的子类。打开这个内部模块后，你扩展了 `DL::Importable`。

现在正是讨论 Ruby 中两个特殊关键字的好时机：`extend` 和 `include`。两者都会将一个模块（或类）的内容注入到另一个模块（或类）中。`extend` 会将模块的类方法注入目标，而 `include` 则会将模块的实例方法注入目标。在此例中，你需要方便地访问 `DL::Importable` 的类方法，因此使用 `extend` 将它们放入你的命名空间。

以下是一个调用 `extern` 方法的示例，该方法是通过扩展 `DL::Importable` 获得的。

```ruby
class LiveMIDI
  module C
    extend DL::Importable
    dlload 'winmm'

    extern "int midiOutOpen(HMIDIOUT*, int, int, int, int)"
    extern "int midiOutClose(int)"
    extern "int midiOutShortMsg(int, int)"
  end
end
```

每次调用 `extern` 方法时，都会传入一个包含 C 函数签名的字符串。如果你以前编写过 C 代码，这些应该看起来很熟悉。如果不熟悉，以下是解读的关键：第二个单词是函数名，因此第一个 `extern` 调用声明了 C 函数 `midiOutOpen`。第一个单词是函数的返回类型，如你所见，`midiOutOpen` 返回一个整数。函数参数的类型写在括号内。

上述类型并非 API 中使用的确切类型，实际定义使用了多种自定义的 C 类型。但由于你将忽略大部分参数，因此将它们全部视为 `int` 类型并无大碍。你还可以忽略参数技术上属于 `unsigned int` 类型的事实，因为它们永远无需转换回 Ruby 类型。当然，处理返回值时请务必小心。

对于了解指针的资深 C 程序员，我需要说明：Ruby DL 并不关心你声明的是哪种类型的指针，只关心它是否是指针。我在此定义中使用了自定义类型 `HMIDIOUT`，但在本章其余代码中，为简化起见，我直接使用了 `void*`。如果这点让你困惑，无需担心！要让代码正常运行，你并不需要理解 C 指针。

于是现在你有了一个类，其中包含一个模块，并且在模块内部反复调用了 `extern` 类方法。结果每次调用都在 `C` 模块中定义了方法。这让你可以编写如下代码：

```ruby
class LiveMIDI
  def open
    @device = DL.malloc(DL.sizeof('I'))
    C.midiOutOpen(@device, -1, 0, 0, 0)
  end
end
```

以这种方式使用模块的巧妙之处在于：C 函数不仅被整齐地封装在类内部的 `C` 模块中，而且调用起来非常方便，并且能清晰地看出它们是对 C 函数的调用。

经验丰富的 C 程序员还会识别出上述代码中熟悉的 `malloc` 调用。内存分配函数（`malloc`）会返回一个指向指定大小内存块的地址，程序员随后可以根据需要自由使用这块内存。

请注意你是如何使用 `DL.sizeof` 方法来获取整数的大小，并将其用于向 `malloc` 请求内存的。由于 `malloc` 返回一个指针，而 `midiOutOpen` 也接受一个指针（本质上指向一个整数），你可以直接将 `@device` 传递给 `midiOutOpen`。参数 `-1` 指示系统选择默认的 MIDI 设备。

其余参数可以安全地忽略，并传入 `0` 值。为了严谨起见，你需要检查 `C.midiOutOpen` 的返回码，以确认函数是否成功。但为了保持代码简洁，我认为这里不妨马虎一点。

你还需要定义一个 `close` 方法，用于结束类与 MIDI 子系统的连接。如果你的代码即将退出，则无需调用 `close` 方法，因为操作系统会自行处理这种情况。但保留 `close` 方法意味着你可以随时关闭并重新打开你的 MIDI 连接。

```ruby
class LiveMIDI
  def close
    C.midiOutClose(@device.ptr.to_i)
  end
end
```

此时，C 语言程序员可能会疑惑：你是否会在请求的内存上调用 `free` 函数将其归还给操作系统？好消息是，你无需这么做！当代表已分配内存的 Ruby 对象被垃圾回收时，该内存将自动释放。（如果你希望阻止这种情况发生，可以使用 `free=` 访问器将那次分配的内存清理函数设置为 `nil`。）

剩下的就是 `message` 方法了。你将使用的 API 方法接受一个 MIDI 消息，其形式为无符号四字节整数。你将使用默认参数来接受最多三个值，然后将它们全部塞入这个整数中，Windows 会负责正确地将它们发送到合成器。

```ruby
class LiveMIDI
  def message(one, two=0, three=0)
    message = one + (two << 8) + (three << 16)
    C.midiOutShortMsg(@device.ptr.to_i, message)
  end
end
```

你使用了移位运算符 `<<` 将第二和第三个字节移动到 32 位数字内的相应位置，然后将三者相加（你也可以使用按位或运算）。各位 Windows 开发者们，想试试看吗？

```ruby
midi = LiveMIDI.new
midi.note_on(0, 60, 100)
sleep(1)
midi.note_off(0, 60)
sleep(1)
midi.program_change(1, 40)
midi.note_on(1, 60, 100)
sleep(1)
midi.note_off(1, 60)
```

你应该能听到钢琴弹奏出一个好听的中音 C。然后，在代码执行音色改变将第二个通道的乐器设置好之后，你应该能听到小提琴演奏出的另一个中音 C。

**注意** 乐器编号与具体乐器之间并没有硬性规定。不过，有一个名为“通用 MIDI”（General MIDI）的标准。当合成器采用通用 MIDI 乐器布局时，你可以信赖钢琴是乐器 `0`，小提琴是乐器 `40`，以及其他许多固定的乐器编号。

那么，在 Mac 上如何实现同样的功能呢？

## 与 CoreMIDI 对接

苹果的 CoreMIDI 子系统与 Windows 多媒体 API 略有不同。一方面，多媒体 API 函数主要用于播放音乐，而 CoreMIDI 主要用作 MIDI 路由系统。你的代码会尝试自动连接到某个 MIDI 输出，但除非你打开了一个能接收并播放 MIDI 流的程序，否则无论你发送什么 MIDI 消息，都听不到声音。

这并不是说不能像在 Windows 中那样使用苹果内置的音频库来做事。实例化一个 DLS（可下载音色）合成器并直接向其发送 MIDI 消息是可能的。不过，为了保持代码简单，你将依赖第三方应用程序来将你的 MIDI 消息转换成声音。

Pete Yandell 的优秀作品 `SimpleSynth` 是一款基于 DLS 合成器的免费应用程序。你可以从他的网站 [`pete.yandell.com/software/`](http://pete.yandell.com/software/) 下载它。现在运行 `SimpleSynth`。你的 Ruby 代码将自动连接并使用它进行播放。

你最终需要导入的函数会比在 Windows 示例中更多。这是因为你需要额外做一些工作来自动连接到可用的 MIDI 目的地（在此例中，由 `SimpleSynth` 提供）。

别忘了，虽然这段代码也被注入到 `LiveMIDI` 类中，但由于使用了 `if` 语句，最终只会加载并使用一个操作系统的实现代码。

# 在Ruby中使用CoreMIDI

```ruby
class LiveMIDI

  module C

    extend DL::Importable

    dlload '/System/Library/Frameworks/CoreMIDI.framework/Versions/Current/CoreMIDI'

    extern "int MIDIClientCreate(void *, void *, void *, void *)"
    extern "int MIDIClientDispose(void *)"
    extern "int MIDIGetNumberOfDestinations()"
    extern "void * MIDIGetDestination(int)"
    extern "int MIDIOutputPortCreate(void *, void *, void *)"
    extern "void * MIDIPacketListInit(void *)"
    extern "void * MIDIPacketListAdd(void *, int, void *, int, int, int, void *)"
    extern "int MIDISend(void *, void *, void *)"

  end

end
```

与之前的代码类似，你拥有连接和断开 MIDI 子系统的方法。你还有选择目的地端口、创建输出端口、构建 MIDI 数据包结构以及发送 MIDI 消息的方法。

然而，这还不够！`MIDIClientCreate` 函数接受一个名称参数，但不幸的是，它并不是一个普通的 C 字符串。相反，它接受一个特殊的 CoreFoundation 字符串。

## CoreFoundation 集成

注意，Apple 的 CoreFoundation 为 C 语言提供了一套数据结构和函数。它们被许多 Apple 的底层系统所使用。

因此，你将在你的 `LiveMIDI` 类中添加第二个模块，用于包含所需的 CoreFoundation 函数。出于显而易见的原因，你将把它命名为 `CF`！

```ruby
class LiveMIDI

  module CF

    extend DL::Importable

    dlload '/System/Library/Frameworks/CoreFoundation.framework/Versions/Current/CoreFoundation'

    extern "void * CFStringCreateWithCString (void *, char *, int)"

  end

end
```

这个函数将 CoreFoundation 分配器作为其第一个参数（幸运的是，如果你传入 `nil`，它将自动使用默认分配器）。接下来是 C 字符串。最后，你需要传入一个整数来描述字符串的编码（这里只需使用 `0`）。

## `initialize` 方法

解决这个问题后，你就可以编写 `initialize` 方法了：

```ruby
class NoMIDIDestinations < Exception; end

class LiveMIDI

  def open
    client_name = CF.cFStringCreateWithCString(nil, "RubyMIDI", 0)
    @client = DL::PtrData.new(nil)
    C.mIDIClientCreate(client_name, nil, nil, @client.ref)
    port_name = CF.cFStringCreateWithCString(nil, "Output", 0)
    @outport = DL::PtrData.new(nil)
    C.mIDIOutputPortCreate(@client, port_name, @outport.ref)
    num = C.mIDIGetNumberOfDestinations()
    raise NoMIDIDestinations if num < 1
    @destination = C.mIDIGetDestination(0)
  end

end
```

这些函数名看起来相当滑稽。原来 Ruby DL 会将每个函数的首字母小写，以使其成为合适的 Ruby 方法。所以 `MIDIClientCreate` 变成了 `mIDIClientCreate`。虽然看起来奇怪，但这无害。

该方法为 MIDI 客户端命名，然后创建它。它还为输出端口命名，然后创建它。最后，它查找一个输出目的地。如果找不到，则会抛出一个 `NoMIDIDestinations` 异常。

然而，在这个过程中，它创建了几个 `PtrData` 类的实例。这些 Ruby 对象代表指针。使用 `ref` 方法，你可以将这些指针的指针传递给 CoreMIDI 函数，CoreMIDI 会将它们设置为指向相应的结构。

## `close` 方法

由于当客户端关闭时，CoreMIDI 会自动关闭端口，因此 `close` 方法只需一行代码即可实现。

```ruby
class LiveMIDI

  def close
    C.mIDIClientDispose(@client)
  end

end
```

## `message` 方法

接下来是 `message` 方法。不幸的是，`MIDISend` 函数比你在 Windows 上使用的函数要复杂得多。它接受一个*数据包列表*结构，你需要用 `malloc` 来分配它。你将分配完整的 256 字节（虽然这个值不必要地大，但对于你单个消息的数据包列表来说，绝不会溢出）。然后可以通过调用 `C.mIDIPacketListInit` 来初始化该数据包。

初始化后，你可以使用 `C.mIDIPacketListAdd` 向列表中添加数据包。该函数接受数据包列表和大小，以及一个用于知道将下一个数据包放在哪里的指针。它还接受一个可选的时间值（如果你希望稍后传递消息的话）。

传入 `0` 是可以的，表示立即发送，但时间值表示为 64 位数据类型。只要你是在 32 位平台上，你可以使用两个整数值来解决这个问题。然后，你传入要添加的 MIDI 字节数，以及一个指向这些字节本身的指针。

```ruby
class LiveMIDI

  def message(*args)
    format = "C" * args.size
    bytes = args.pack(format).to_ptr
    packet_list = DL.malloc(256)
    packet_ptr = C.mIDIPacketListInit(packet_list)
  end

end
```