# Base64

编码可能对数据大小产生缩小和放大双重效应。例如，有一种流行的编码方案——Base64。它是一种字节级（最低层级）编码，不区分不同的输入数据表示和格式。编码器只是接收一个字节流，然后产生另一个字节流——或者更准确地说，是特定范围内的字节，这些字节由英文字母、数字以及另外三个字符（通常是`+`、`/`和`=`）组成。这种编码常用于 Web 数据传输，与 SMTP（MIME）、HTTP 及其他流行协议配合使用。

其背后的思路很简单：将数据流分割成六比特组（6 位部分——共有 64 种不同变体），然后根据固定字典将每个六比特组映射为一个 ASCII 字符。由于原始数据的最后一个字节可能无法与最后一个六比特组对齐，因此会使用额外的填充字符（`=`）来指示 2 位（`=`）或 4 位（`==`）的未对齐比特。由此可见，Base64 编码会使输入数据的大小增加约 1.33 倍。

## 实现 Base64 序列化例程

以下是实现 Base64 序列化例程的一种方式：

```
(defparameter *b64-dict*
  (coerce (append (loop :for ch :from (char-code #\A) :to (char-code #\Z)
                        :collect (code-char ch))
                  (loop :for ch :from (char-code #\a) :to (char-code #\z)
                        :collect (code-char ch))
                  (loop :for ch :from (char-code #\0) :to (char-code #\9)
                        :collect (code-char ch))
                  '(#\+ #\/ #\=))
          'simple-vector))

(defun b64-encode (in out)
  (let ((key 0)
        (limit 6))
    (flet ((fill-key (byte off beg limit)
             (setf (ldb (byte limit off) key)
                   (ldb (byte limit beg) byte))
             (setf off (- 6 beg)))
           (emit1 (k)
             (write-byte (char-code (svref *b64-dict* k)) out)))
      (loop :for byte := (read-byte in nil) :while byte :do
        (let ((beg (- 8 limit)))
          (fill-key byte 0 beg limit)
          (emit1 key)
          (fill-key byte (setf limit (- 6 beg)) 0 beg)
          (when (= 6 beg)
            (emit1 key)
            (setf limit 6))))
      (when (< limit 6)
        (setf (ldb (byte limit 0) key)
              (ldb (byte limit 0) 0))
        (emit1 key)
        (loop :repeat (ceiling limit 2) :do
          (emit1 64))))))
```

## 设计选择与考虑

这是本书中最低层次的 Lisp 代码之一。它本可以用更高层次的方式编写：利用通用的序列访问操作（例如对位向量进行操作），而不是对数字进行位操作。然而，由于需要不断地“重新打包”比特，将数据从整数转换为向量再转换回来，这种方式的运行速度会慢好几个数量级。我也希望在 Lisp 中展示一些位操作技巧。事实上，标准库定义了一套全面的位操作函数词汇表；程序员完全可以编写出在单个位级别上运行的高性能代码。

为 Base64 编码做出的一个重要选择是使用流作为输入和输出。基于以下考虑，这是处理此类问题的常见方法：

- 很容易封装代码，以便我们能够输入/提取字符串作为输入和输出。反过来做，将基于字符串的代码包装成流操作也是可能的，但这违背了流的全部目的，即……

- 流使我们能够高效处理任意大小的数据，并避免浪费内存和 CPU 来存储正在处理的字符串的中间副本。编码一个巨大的文件就是很好的例子来说明这一点为何重要。使用流，我们可以以显而易见的方式处理：`(with-open-file (in ...) (rtl:with-out-file (out) (base64-encode in out))`。而使用字符串，则意味着首先将文件内容读入内存——我们甚至可能没有足够的内存来这样做——然后，用编码数据填充另一大块内存，而之后我们可能还需要将其转储到文件或通过网络发送。

## 代码逻辑解析

那么上述代码中发生了什么？首先，从二进制输入流`in`中读取`byte`；然后将每个字节分割成两部分。高比特位被设置到当前的 base64 `key`中，该`key`通过`*b64-dict*`转换为适当的字节，并发送到二进制输出流`out`。低比特位被存入下一个`key`的高位，以便在处理下一个字节时使用这些剩余比特。但是，如果前一个字节的剩余比特是 4 位，那么在当前迭代中，我们将有 2 个可用的 base64 字节：第一个将使用传入`byte`中的 2 位，第二个将消耗剩余的 6 位。这在代码块`(when (= 6 beg) ...)`中得到了处理。该函数依赖于标准的 Lisp `ldb`操作，该操作提供对整数各个比特位的访问。它使用字节说明符`(byte limit offset)`来控制想要获取的比特位。

实现解码过程留给读者作为练习……

以维基百科文章中的例子为例，我们可以看到编码例程的实际运行情况（这里，我们还依赖 FLEXI-STREAMS 库来处理内存中的二进制流）：

```
CL-USER> (let ((in (flex:make-in-memory-input-stream
                     (map 'vector 'char-code "Man i")))
               (out (flex:make-in-memory-output-stream)))
           (b64-encode in out)
           (map 'string 'code-char (rtl:? out 'vector)))
"TWFuIGk="
```

这个函数虽然不大，但由于需要仔细跟踪和更新当前 base64 块（`key`）和正在处理的`byte`中的偏移量，所以调试起来相当困难。在这种情况下，真正有帮助的是拿一张纸，记录几次迭代过程中所有相关的状态变化。大致如下所示：

```
M (77)    |    a (97)     |    n (110)
0 1 0 0 1 1 0 1|0 1 1 0 0 0 0 1|0 1 1 0 1 1 1 0
0: 0 1 0 0 1 1    |               |                 19 = T
0 1|               |
1:             0 1|0 1 1 0        |                 22 = W
|        0 0 0 1|
2:                |        0 0 0 1|0 1               5 = F

迭代 0：
beg: 2
off: 0
limit: 6
beg: 0
off: (- 6 2) = 4
limit: 2

迭代 1：
beg: 4
off: 0
limit: 4
beg: 0
off: (- 6 4) = 2
limit: 4
```

## 测试的重要性

在编写这类程序时，另一个不可或缺的东西是预期结果的参考示例，比如维基百科中的示例。Lisp REPL 使得利用这些可用数据迭代解决方案并不断重新检查结果变得非常容易。然而，有时有必要放弃 REPL 中代码的临时性，将一些测试用例记录为单元测试。正如我的测试库`should-test`的口号所言，有时你甚至应该测试 Lisp 代码。:) 测试也有助于程序员记住并系统地处理各种边界情况。在这个例子中，一个特殊情况是结尾处的填充，这在代码块`(when (< limit 6) ...)`中得到了处理。由于有清晰的规范和参考示例，这个算法非常适合自动化测试。作为一般规则，所有代码路径都应由测试覆盖。如果由我来编写这些测试，我会从以下简单版本开始。它们涵盖了填充的三种变体以及空字符串的边界情况：

```
`b64-encode`测试：
```
(deftest b64-encode ()
  ;; B64STR 将是上面 REPL 代码的封装函数
  (should be rtl:blankp (b64str ""))
  (should be string= "TWFu" (b64str "Man"))
  (should be string= "TWFuIA==" (b64str "Man "))
  (should be string= "TWFuIGk=" (b64str "Man i")))
```

当然，对于生产级实现，还应添加更多测试：验证非 ASCII 字符的操作、处理大量数据等。