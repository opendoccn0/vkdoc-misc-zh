# 第 2 章 声明数据模型

这种风格使得算法对于代码的阅读者或维护者来说更加清晰。

`maxmin [x] = (x, x)`

`maxmin (x:xs) = ( if x > xs_max then x else xs_max , if x < xs_min then x else xs_min )`  

`where (xs_max, xs_min) = maxmin xs`

## 卫语句

*卫语句*是模式匹配语法的一部分，它允许你使用布尔条件来细化模式，这些条件必须在成功匹配后由绑定的值满足。

卫语句有助于编写更清晰的代码并避免某些问题，帮助你充分发挥模式匹配的全部能力。

两个例子可以清晰地说明卫语句的必要性。第一个例子是将斐波那契函数扩展到任意整数值。如果请求获取非负数的斐波那契数，你会将值包装在`Just`中，否则返回`Nothing`。使用目前介绍的语法，你可以编写如下代码：

```haskell
ifibonacci :: Integer -> Maybe Integer
ifibonacci n = if n < 0
               then Nothing
               else case n of
                      0 -> Just 0
                      1 -> Just 1
                      n' -> let Just f1 = ifibonacci (n'-1)
                                Just f2 = ifibonacci (n'-2)
                            in Just (f1 + f2)
```

此时，你对清晰代码的直觉告诉你，最初的负数检查隐藏了部分算法逻辑，而算法主体主要通过模式匹配来表达。事实确实如此。除此之外，请注意`case`语句中使用了绑定`n'`。你本可以重用`n`，但解释器会报错，指出变量名遮蔽了之前的定义。尽管解释器完全清楚代码中引用的是哪个`n`，但重复使用相同的名称可能会给其他开发者造成混淆。在 Haskell 代码中，通常使用相同的标识符，但在其后加上`'`（读作*prime*）来表示高度相关的绑定。

我要介绍的另一个数学函数是`n`和`k`的二项式系数，通常写作$\binom{n}{k}$。该系数表示从`n`个球中无放回地取出`k`个球的所有可能组合数。利用著名的杨辉三角，可以给出该系数的封闭定义如下：

$$
\binom{n}{k} =
\begin{cases}
1, & k = 0 \lor n = k \\
\binom{n-1}{k-1} + \binom{n-1}{k}, & \text{其他情况}
\end{cases}
$$

你的任务是将这个数学定义翻译成 Haskell 代码。初步尝试如下：

```haskell
binom _ 0 = 1
binom x x = 1
binom n k = (binom (n-1) (k-1)) + (binom (n-1) k)
```

但遗憾的是，这种方法无法让解释器满意，它会报错"`x`的冲突定义"。这个错误是因为模式中变量只能出现一次的限制。一个可能的解决方案是彻底改变函数的结构。这再次表明，模式匹配似乎并未提供你所期望的全部能力。

解决这两个函数中遇到的问题的方法是使用卫语句。卫语句本身就是模式的一部分，因此如果守卫条件失败，它允许回溯（选择其他备选方案），这与先匹配模式再检查条件的做法不同。守卫中的布尔条件通过`|`符号与模式的其余部分分隔，并允许使用匹配期间绑定的变量。下面是使用卫语句重写斐波那契和二项式函数的方式：

```haskell
ifibonacci n | n < 0 = Nothing
ifibonacci 0 = Just 0
ifibonacci 1 = Just 1
ifibonacci n | otherwise = let Just f1 = ifibonacci (n-1)
                               Just f2 = ifibonacci (n-2)
                           in Just (f1 + f2)

binom _ 0 = 1
binom x y | x == y = 1
binom n k = (binom (n-1) (k-1)) + (binom (n-1) k)
```

除了使用卫语句，你还会注意到前面代码中的另一个细节。在最后一个模式中使用`otherwise`是 Haskell 中的常见约定。虽然使用`otherwise`并不会给代码增加任何功能（不使用守卫是等价的），但它清晰地表明剩下的模式处理了所有未被其他情况覆盖的情形。

任何返回布尔值的表达式都可以用于守卫。这意味着你也可以调用自己定义的函数。例如，下面的代码在数字是 2、3 或 5 的倍数时返回特殊字符串，否则返回默认字符串：

```haskell
multipleOf :: Integer -> Integer -> Bool
multipleOf x y = (mod x y) == 0

specialMultiples :: Integer -> String
specialMultiples n | multipleOf n 2 = show n ++ " is multiple of 2"
specialMultiples n | multipleOf n 3 = show n ++ " is multiple of 3"
specialMultiples n | multipleOf n 5 = show n ++ " is multiple of 5"
specialMultiples n | otherwise = show n ++ " is a beautiful number"
```

对于这个需要对同一参数检查多个条件的例子，Haskell 允许一种更紧凑的声明方式。你不必每次都写`specialMultiples n`。

```haskell
specialMultiples :: Integer -> String
specialMultiples n
  | multipleOf n 2 = show n ++ " is multiple of 2"
  | multipleOf n 3 = show n ++ " is multiple of 3"
  | multipleOf n 5 = show n ++ " is multiple of 5"
  | otherwise = show n ++ " is a beautiful number"
```

到目前为止，我已经介绍了对用户自定义数据类型、列表、元组以及守卫的模式匹配。练习 2-6 中的任务将帮助你确保理解这些概念。

### 练习 2-6. 更多模式匹配与守卫

到目前为止，我已经介绍了对列表、元组以及守卫的模式匹配。以下任务将帮助你确保理解这些概念：

- 定义著名的阿克曼函数。尝试使用守卫：

  ```
  A(m, n) = 
    n + 1,                 m = 0
    A(m - 1, 1),           m > 0, n = 0
    A(m - 1, A(m, n - 1)), m > 0, n > 0
  ```

- 定义`unzip`函数，该函数接收一个元组列表并返回两个列表，一个包含所有第一个元素，另一个包含所有第二个元素。示例如下：

  `unzip [(1,2),(3,4)] = ([1,3],[2,4])`.

## 视图模式（View Patterns）

有时，你想要对一个值进行模式匹配，但该值并未以某种方式直接编码。因此，你需要在对值进行匹配之前对其进行预处理。对于这种情况，你可以使用*视图模式*。这些模式通过一种新的语法元素`(function -> pattern)`扩展了之前所有的模式，该语法将函数应用于值，然后将结果与模式进行匹配。例如，回忆一下本章开头的`clientName`函数，让我们添加一个`responsibility`函数：

```haskell
responsibility :: Client -> String
responsibility (Company _ _ _ r) = r
responsibility _ = "Unknown"
```

现在你可以创建一个函数来判断某个客户是否特殊。我们将满足以下条件的客户视为特殊客户：该客户是公司的董事，或者客户的名字是 `"Mr. Alejandro"`。视图模式使得代码非常清晰。

```haskell
specialClient :: Client -> Bool
specialClient (clientName -> "Mr. Alejandro") = True
specialClient (responsibility -> "Director") = True
specialClient _ = False
```

哎呀！看起来你匆忙中犯了某种错误。请注意以下解释器错误信息：

# Illegal view pattern: clientName -> "Mr. Alejandro"

```
Illegal view pattern: clientName -> "Mr. Alejandro"
Use ViewPatterns to enable view patterns
```

出现这个问题的原因是视图模式并非 Haskell 2010 规范的一部分，而是 GHC 开发者所做的一个扩展。因此，你需要显式地启用对该扩展的兼容性。你可以通过向编译器或解释器添加特殊选项来实现这一点，但建议的方法是向文件中添加一个编译指示。编译指示（pragma）是一种特殊的注释，由编译器解释，用于启用或禁用某些标志。在这种情况下，你需要在源代码的开头包含以下内容：

```haskell
{-# LANGUAGE ViewPatterns #-}
```

如果你在解释器中工作，则需要执行一个 `:set` 命令来启用扩展。请注意，扩展名称必须以 `-X` 为前缀。

```
Prelude> :set -XViewPatterns
```