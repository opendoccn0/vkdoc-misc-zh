# 37. 矩阵转置

让我们完成最后一个有用的矩阵运算：转置。我们编写了两个版本，一个使用*解包*，另一个使用*混洗*。

## 示例：矩阵转置代码

代码如清单 37-1 所示。

```assembly
; transpose4x4.asm
extern printf
section .data
fmt0   db      "4x4 DOUBLE PRECISION FLOATING POINT MATRIX TRANSPOSE",10,0
fmt1   db      10,"This is the matrix:",10,0
fmt2   db      10,"This is the transpose (unpack):",10,0
fmt3   db      10,"This is the transpose (shuffle):",10,0
align  32
matrix dq       1.,     2.,     3.,     4.
dq       5.,     6.,     7.,     8.
dq       9.,    10.,    11.,    12.
dq      13.,    14.,    15.,    16.
section .bss
alignb       32
transpose    resd   16
section .text
global main
main:
push  rbp
mov   rbp,rsp
; print title
mov    rdi, fmt1
call   printf
; print matrix
mov    rdi,fmt1
call   printf
mov    rsi,matrix
call   printm4x4
; compute transpose unpack
mov    rdi, matrix
mov    rsi, transpose
call   transpose_unpack_4x4
;print the result
mov    rdi, fmt2
xor    rax,rax
call   printf
mov    rsi, transpose
call   printm4x4
; compute transpose shuffle
mov    rdi, matrix
mov    rsi, transpose
call   transpose_shuffle_4x4
;print the result
mov    rdi, fmt3
xor    rax,rax
call   printf
mov    rsi, transpose
call   printm4x4
leave
ret
;--------------------------------------------------------
transpose_unpack_4x4:
push  rbp
mov   rbp,rsp
;load matrix into the registers
vmovapd       ymm0,[rdi]    ;  1   2   3   4
vmovapd       ymm1,[rdi+32] ;  5   6   7   8
vmovapd       ymm2,[rdi+64] ;  9  10  11  12
vmovapd       ymm3,[rdi+96] ; 13  14  15  16
;unpack
vunpcklpd ymm12,ymm0,ymm1         ;  1   5   3   7
vunpckhpd ymm13,ymm0,ymm1         ;  2   6   4   8
vunpcklpd ymm14,ymm2,ymm3         ;  9  13  11  15
vunpckhpd ymm15,ymm2,ymm3         ; 10  14  12  16
;permutate
vperm2f128 ymm0,ymm12,ymm14, 00100000b    ; 1   5   9  13
vperm2f128 ymm1,ymm13,ymm15, 00100000b    ; 2   6  10  14
vperm2f128 ymm2,ymm12,ymm14, 00110001b    ; 3   7  11  15
vperm2f128 ymm3,ymm13,ymm15, 00110001b    ; 4   8  12  16
;write to memory
vmovapd       [rsi],   ymm0
vmovapd       [rsi+32],ymm1
vmovapd       [rsi+64],ymm2
vmovapd       [rsi+96],ymm3
leave
ret
;--------------------------------------------------------
transpose_shuffle_4x4:
push  rbp
mov   rbp,rsp
;load matrix into the registers
vmovapd       ymm0,[rdi]    ;  1   2   3   4
vmovapd       ymm1,[rdi+32] ;  5   6   7   8
vmovapd       ymm2,[rdi+64] ;  9  10  11  12
vmovapd       ymm3,[rdi+96] ; 13  14  15  16
;shuffle
vshufpd       ymm12,ymm0,ymm1, 0000b    ;  1   5   3   7
vshufpd       ymm13,ymm0,ymm1, 1111b    ;  2   6   4   8
vshufpd       ymm14,ymm2,ymm3, 0000b    ;  9  13  11  15
vshufpd       ymm15,ymm2,ymm3, 1111b    ; 10  14  12  16
;permutate
vperm2f128 ymm0,ymm12,ymm14, 00100000b    ; 1   5   9  13
vperm2f128 ymm1,ymm13,ymm15, 00100000b    ; 2   6  10  14
vperm2f128 ymm2,ymm12,ymm14, 00110001b    ; 3   7  11  15
vperm2f128 ymm3,ymm13,ymm15, 00110001b    ; 4   8  12  16
;write to memory
vmovapd       [rsi],   ymm0
vmovapd       [rsi+32],ymm1
vmovapd       [rsi+64],ymm2
vmovapd       [rsi+96],ymm3
leave
ret
;--------------------------------------------------------
printm4x4:
section .data
.fmt   db     "%.f",9,"%.f",9, "%.f",9,"%.f",10,0
section .text
push  rbp
mov   rbp,rsp
push  rbx                 ;callee saved
push  r15                 ;callee saved
mov    rdi,.fmt
mov    rcx,4
xor    rbx,rbx      ;row counter
.loop:
movsd  xmm0, [rsi+rbx]
movsd  xmm1, [rsi+rbx+8]
movsd  xmm2, [rsi+rbx+16]
movsd  xmm3, [rsi+rbx+24]
mov          rax,4  ;four floats
push rcx          ;caller saved
push rsi          ;caller saved
push rdi          ;caller saved
;align stack if needed
xor  r15,r15
test rsp,0fh      ;last byte is 8 (not aligned)?
setnz       r15b         ;set if not aligned
shl  r15,3        ;multiply by 8
sub  rsp,r15      ;substract 0 or 8
call   printf
add  rsp,r15      ;add 0 or 8
pop  rdi
pop  rsi
pop  rcx
add  rbx,32       ;next row
loop .loop
pop r15
pop rbx
leave
ret
```

`清单 37-1 transpose4x4.asm`

图 37-1 显示了输出。

![../images/483996_1_En_37_Chapter/483996_1_En_37_Fig1_HTML.jpg](img/483996_1_En_37_Fig1_HTML.jpg)

`图 37-1 transpose4x4.asm`

好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

### 解包版本

首先，关于小端序和压缩的 `ymm` 值，需要说明一点。在例子中，如果我们有行 1、2、3、4，那么小端序的格式将是 4、3、2、1。然而，因为 `ymm` 在我们的例子中存储的是压缩值，所以 `ymm` 在 SASM 中看起来会是这样的：2、1、4、3。你可以通过调试器验证这一点。这在调试程序时可能会造成困惑。接下来，我们将使用小端序的格式 4、3、2、1，而不会使用 2、1、4、3 这种格式。

记住以上的说明，当矩阵被加载到 `ymm` 寄存器中时，这些寄存器的布局如下（括号内为示例值）：

| `ymm0` | 高 qword2 (4) | 低 qword2 (3) | 高 qword1 (2) | 低 qword1 (1) |
|--------|----------------|----------------|-----------------|----------------|
| `ymm1` | 高 qword4 (8) | 低 qword4 (7) | 高 qword3 (6) | 低 qword3 (5) |
| `...`  |                |                |                |                |

下面的 `vunpcklpd` 指令：

```
vunpcklpd ymm12,ymm0,ymm1
```

会从操作数 2 和 3 中取出第一个低位四字并存储到操作数 1 中，然后以类似方式取出第二个低位四字，从而产生以下结果：

| `ymm12` | 低 qword4 (7) | 低 qword2 (3) | 低 qword3 (5) | 低 qword1 (1) |
|---------|----------------|----------------|----------------|----------------|

类似地，`vunpckhpd` 指令会从操作数 2 和 3 中取出高位四字，并以类似方式存入操作数 1。

```
vunpckhpd ymm13,ymm0,ymm1
```

| `ymm13` | 高 qword4 (8) | 高 qword2 (4) | 高 qword3 (6) | 高 qword1 (2) |
|---------|----------------|----------------|----------------|----------------|

这种解包方法的目的是将列对转换成行对。例如，![$$ \left[\begin{array}{c}1\\ {}5\end{array}\right] $$](images/483996_1_En_37_Chapter/483996_1_En_37_Chapter_TeX_IEq1.png) 变成了 `[1 5]`。

解包之后，以小端序格式来看，`ymm` 寄存器看起来是这样的：

| `ymm12` | 7  | 3  | 5  | 1  |
|---------|----|----|----|----|
| `ymm13` | 8  | 4  | 6  | 2  |
| `ymm14` | 15 | 11 | 13 | 9  |
| `ymm15` | 16 | 12 | 14 | 10 |

采用人类可读的格式（而非小端序），我们得到以下内容：

| 1  | 5  | 3  | 7  |
|----|----|----|----|
| 2  | 6  | 4  | 8  |
| 9  | 13 | 11 | 15 |
| 10 | 14 | 12 | 16 |

现在我们需要在行与行之间排列数值，以获得正确的顺序。以小端序格式，我们需要得到以下结果：

| 13 | 9  | 5  | 1  |
|----|----|----|----|
| 14 | 10 | 6  | 2  |
| 15 | 11 | 7  | 3  |
| 16 | 12 | 8  | 4  |

你可能注意到 `ymm12` 和 `ymm13` 中的两个较低的值已经位于正确的位置。类似地，`ymm14` 和 `ymm15` 中的两个较高的值也位于正确的位置。

我们需要将 `ymm14` 的两个较低值移动到 `ymm12` 的较高位置，并将 `ymm15` 的两个较低值移动到 `ymm13` 的较高位置。

来自 `ymm12` 的两个较高值需要移动到 `ymm14` 的较低位置，而我们希望 `ymm13` 的两个较高值移动到 `ymm15` 的较低位置。

执行此操作被称为*排列*。使用 `vperm2f128`，我们可以排列两个值的对（128 位）。我们使用一个掩码来控制排列：例如，掩码 `00110001` 表示从低位开始。请记住，在下面的解释中，索引从 0 开始。

- **01**：从源 1 中取出 128 字节的高位字段，并将其放入目标的位置 0。
- **00**：这有特殊含义；请参见后面的解释。
- **11**：从源 2 中取出 128 字节的高位字段，并将其放入目标的位置 128。
- **00**：这有特殊含义；请参见后面的解释。

这里我们再次使用小端序格式（4, 3, 2, 1），并且不考虑这些值在 `ymm` 寄存器中存储的顺序。

因此，实际上，两个源的 128 位字段是按顺序编号的。

- 源 1 低字段 = `00`
- 源 1 高字段 = `01`
- 源 2 低字段 = `10`
- 源 2 高字段 = `11`

*特殊含义*指的是，如果你在掩码中设置了第三位（索引 3），目标低字段将被清零；如果你设置了第七位（索引 7），目标高字段将被清零。

这里不使用第二位、第三位、第六位和第七位。在大多数情况下，你可以像这样解读 `00110001` 这样的掩码：`00``11``00``01`。

程序中发生的事情如下：

```
vperm2f128    ymm0, ymm12, ymm14, 00100000b
```

这里是 `00`**10**`00`**00**。

| `ymm12` | 7  | 3  | 5  | 1  |
|---------|----|----|----|----|
| `ymm14` | 15 | 11 | 13 | 9  |
| `ymm0`  | 13 | 9  | 5  | 1  |

- 低位 `00` 表示取 `ymm12` 的低字段 (5, 1) 并将其放入 `ymm0` 的低字段。
- 高位 `10` 表示取 `ymm14` 的低字段 (13, 9) 并将其放入 `ymm0` 的高字段。

现在 `ymm0` 包含了一个已完成的行。接下来是下一行。

```
vperm2f128    ymm1, ymm13, ymm15, 00100000b
```

这里是 `00`**10**`00`**00**。

| `ymm13` | 8  | 4  | 6  | 2  |
|---------|----|----|----|----|
| `ymm15` | 16 | 12 | 14 | 10 |
| `ymm1`  | 14 | 10 | 6  | 2  |

- 低位 `00` 表示取 `ymm13` 的低字段 (6, 2) 并将其放入 `ymm1` 的低字段。
- 高位 `10` 表示取 `ymm15` 的低字段 (14, 10) 并将其放入 `ymm1` 的高字段。

现在 `ymm1` 包含了一个已完成的行。下一个是：

```
vperm2f128    ymm2, ymm12, ymm14, 00110001b
```

这里是 `00`**11**`00`**01**：

| `ymm12` | 7  | 3  | 5  | 1  |
|---------|----|----|----|----|
| `ymm14` | 15 | 11 | 13 | 9  |
| `ymm2`  | 15 | 11 | 7  | 3  |

- 低位 `01` 表示取 `ymm12` 的高字段 (7, 3) 并将其放入 `ymm2` 的低字段。
- 高位 `11` 表示取 `ymm14` 的高字段 (15, 11) 并将其放入 `ymm2` 的高字段。

现在 `ymm2` 包含了一个已完成的行。最后一个！

```
vperm2f128    ymm3, ymm13, ymm15, 00110001b
```

这里是 `00`**11**`00`**01**。

| `ymm13` | 8  | 4  | 6  | 2  |
|---------|----|----|----|----|
| `ymm15` | 16 | 12 | 14 | 10 |
| `ymm3`  | 16 | 12 | 8  | 4  |

- 低位 `01` 表示取 `ymm13` 的高字段 (8, 4) 并将其放入 `ymm3` 的低字段。
- 高位 `11` 表示取 `ymm15` 的高字段 (16, 12) 并将其放入 `ymm3` 的高字段。

至此，排列就完成了。剩下的工作就是将 `ymm` 寄存器中的各行以正确的顺序复制到内存中。

## 随机重排版本

我们在第 33 章中已经使用过一个名为 `pshufd` 的重排指令。这里我们使用指令 `vshufpd`，它也通过掩码来控制重排操作。请勿混淆：`pshufd` 指令使用的是 8 位掩码，而我们将要使用的掩码仅占 4 位。

再次说明，我们采用的是小端格式（记住 4、3、2、1 的顺序），并不关心打包值如何在 `ymm` 寄存器中存储，那是处理器的工作。

请参考下表及随后的示例说明。掩码中的低两位控制哪些打包值进入目标寄存器的两个低位位置；掩码中的高两位控制哪些打包值进入目标寄存器的两个高位位置。第 0 位和第 2 位指定从源 1 中选取哪个值，第 1 位和第 3 位指定从源 2 中选取哪个值。

| 从源 2 的高两位值中选择 | 从源 1 的高两位值中选择 | 从源 2 的低两位值中选择 | 从源 1 的低两位值中选择 |
| --- | --- | --- | --- |
| 0 = 源 2 的低值 | 0 = 源 1 的低值 | 0 = 源 2 的低值 | 0 = 源 1 的低值 |
| 1 = 源 2 的高值 | 1 = 源 1 的高值 | 1 = 源 2 的高值 | 1 = 源 1 的高值 |

每个源中的两个低值永远无法进入目标的高位位置，每个源中的两个高值也永远无法进入目标的低位位置。关于部分掩码示例的示意图，请参见图 37-2 的概览。

![../images/483996_1_En_37_Chapter/483996_1_En_37_Fig2_HTML.png](img/483996_1_En_37_Fig2_HTML.png)

图 37-2

重排掩码示例

以下是我们程序中的工作原理：

| `ymm0` | 4 | 3 | 2 | 1 |
| --- | --- | --- | --- | --- |
| `ymm1` | 8 | 7 | 6 | 5 |
| `ymm12` | 源 1 低高值 7 | 源 0 低高值 3 | 源 1 低低值 5 | 源 0 低低值 1 |

```
vshufpd    ymm12,ymm0,ymm1, 0000b
```

| `ymm0` | 4 | 3 | 2 | 1 |
| --- | --- | --- | --- | --- |
| `ymm1` | 8 | 7 | 6 | 5 |
| `ymm13` | 源 1 高高值 8 | 源 0 高高值 4 | 源 1 高低值 6 | 源 0 高低值 2 |

```
vshufpd    ymm13,ymm0,ymm1, 1111b
```

| `ymm2` | 12 | 11 | 10 | 9 |
| --- | --- | --- | --- | --- |
| `ymm3` | 16 | 15 | 14 | 13 |
| `ymm14` | 源 3 低高值 15 | 源 2 低高值 11 | 源 3 低低值 13 | 源 2 低低值 9 |

```
vshufpd    ymm14,ymm2,ymm3, 0000b
```

最后，这是最后一个示例：

| `ymm2` | 12 | 11 | 10 | 9 |
| --- | --- | --- | --- | --- |
| `ymm3` | 16 | 15 | 14 | 13 |
| `ymm15` | 源 3 高高值 16 | 源 2 高高值 12 | 源 3 高低值 14 | 源 2 高低值 10 |

```
vshufpd    ymm15,ymm2,ymm3, 1111b
```

应用重排掩码后，我们在 `ymm` 寄存器中得到了八对数值。我们特意选择了这些寄存器，以便获得与解包版本相同的中间结果。现在需要将这些对重新排列到正确的位置以形成转置矩阵。我们采用与解包部分完全相同的方式，通过 `vperm2f128` 指令对 128 位的字段（块）进行置换。

## 总结

在本章中，你学习了以下内容：

*   矩阵转置有两种实现方法
*   如何使用重排、解包和置换指令
*   重排、解包和置换操作使用不同的掩码