# 传入两个 32 位 0 值以组成 64 位时间

`packet_ptr = C.mIDIPacketListAdd(packet_list, 256, packet_ptr, 0, 0, args.size, bytes)`

`C.mIDISend(@outport, @destination, packet_list)`

这里最棘手的步骤是`pack`的使用。`pack`方法是 Ruby 数组的标准方法。该方法包含一个值列表，这些值将根据作为参数提供的格式编码为字节字符串。在这种情况下，对于传入的每个参数，格式将包含字母`C`。

> **提示** 在 Ruby 中，如果你将一个字符串乘以一个正整数，你将得到一个新的字符串，其中包含原字符串的多次重复。类似的技巧同样适用于数组！

由于字母`C`告诉`pack`将数据编码为 8 位字符，你的每个参数都将被编码为一个 8 位值。当然，此处额外的便利在于，Ruby DL 提供了一个`to_ptr`方法，该方法返回一个指向包含字节字符串的已分配内存的 DL 指针。然后你可以按需使用它。在本例中，将其作为原始字节缓冲区传递给`MIDIPacketListAdd`。

太棒了！打开 SimpleSynth 后，让我们试一试，Mac 用户们。

```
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

剩下的就只有 Linux 了！

## 与 ALSA 交互

ALSA 提供了几种编排 MIDI 事件的方法。它提供了一个更高级的 API（*sequencer* API），类似于 CoreMIDI。它还提供了一个更低级的 API（*raw* API），类似于 Windows 多媒体系统 API。

遗憾的是，由于其使用了复杂的 C 结构体和宏函数（这些作为运行时函数并不存在，因此 Ruby DL 无法与之交互），因此更高级的 API 并不适合 Ruby DL。不过，你可以利用原始 API 的一个特殊功能，在 MIDI 路由图的世界中成为完整的公民。

就像其他实现一样，你将从名为`C`的模块开始。

```
class LiveMIDI
  module C
    extend DL::Importable
    dlload 'libasound.so'
    extern "int snd_rawmidi_open(void*, void*, char*, int)"
    extern "int snd_rawmidi_close(void*)"
    extern "int snd_rawmidi_write(void*, void*, int)"
    extern "int snd_rawmidi_drain(void*)"
  end
end
```

这里有一个棘手的地方：你的 Linux 发行版可能没有将`libasound.so`这个名称符号链接到你所运行的实际版本（两者通常都位于`/usr/lib`目录下）。在这种情况下，你应该修改`dlload`行，指定一个确切的版本，甚至是动态库的完整路径。

编写`initialize`和`close`方法现在应该已经驾轻就熟了：

```
class LiveMIDI
  def open
    @output = DL::PtrData.new(nil)
    C.snd_rawmidi_open(nil, @output.ref, "virtual", 0)
  end

  def close
    C.snd_rawmidi_close(@output)
  end
end
```

注意，你已经将字符串`"virtual"`传递给了构造函数。这告诉 ALSA 创建一个音序器端点，即使你正在使用原始 API。

添加了`message`方法之后，就大功告成了！

```
class LiveMIDI
  def message(*args)
    format = "C" * args.size
    bytes = args.pack(format).to_ptr
    C.snd_rawmidi_write(@output, bytes, args.size)
    C.snd_rawmidi_drain(@output)
  end
end
```

同样，你可以使用`pack`技巧来获取你想要写入的字节。但一定要调用`snd_rawmidi_drain`来刷新你的消息。

现在，为了尝试这个功能，你需要一些辅助工具。首先，就像你在 OS X 下使用 SimpleSynth 一样，你将在 Linux 下使用一个名为 TiMidity 的程序。首先，从你的发行版包管理器安装 TiMidity。然后使用以下选项运行它：

`timidity -iA -B2,8 -Os`

`-i`参数告诉 TiMidity 从 ALSA 音序器读取输入。`-B`参数调整缓冲区以防止卡顿，而`-Os`参数告诉它通过 ALSA 输出生成的音频。

接下来，由于你还没有编写任何连接代码，你需要手动将你的 Ruby LiveMIDI 对象的输出端口连接到 TiMidity 的输入端口。有很多工具可以实现这一点，但我推荐使用`qjackctl`。启动它，点击 Connect 按钮打开连接窗口，并选择 MIDI 选项卡。在右侧列表中选择 TiMidity。一旦你启动你的脚本（你会在开头放置一个对`sleep`方法的调用），左侧应该会出现一个以"Client"开头的条目。选中它并点击 Connect 按钮。两者之间应该会画出一条线，并且它们现在应该已连接（参见图 2-2）。

**图 2-2.** *将你的 ALSA 客户端连接到 TiMidity*

当然，如果你愿意，你也可以使用 ALSA 自带的`aconnect`命令行工具。以下是测试代码：

```
midi = LiveMIDI.new
```



