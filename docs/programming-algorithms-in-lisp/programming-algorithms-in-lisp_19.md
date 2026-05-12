# 归并排序

说到排序，我们在前一章讨论的数组排序算法对于列表而言效率并不高，因为它们基于交换操作，而在列表情况下交换操作是 `O(n)` 的。因此，需要另一种方法，并且存在许多高效的列表排序算法，其中最著名的就是归并排序。它的工作原理是将列表分成两个相等的部分，直到得到微不足道的单元素列表，然后将排序后的列表合并成更大的排序列表。正如我们在前面的示例中看到的，对已排序列表的合并过程是高效的。这种方法的一个优点是它的稳定性，即在合并过程实现得当的情况下，能够保持相等元素的原始顺序：

```
(defun merge-sort (list comp)
(if (null (rest list))
list
(let ((half (floor (length list) 2)))
(merge-lists (merge-sort (subseq seq 0 half) comp)
(merge-sort (subseq seq half) comp))
comp))))
(defun merge-lists (l1 l2 comp)
(let ((rez ()))
(do ()
((and (null l1) (null l2)))
(let ((i1 (first l1))
(i2 (first l2)))
(cond ((null i1) (dolist (i l2)
(push i rez))
(return))
((null i2) (dolist (i l1)
(push i rez))
(return))
((funcall comp i1 i2) (push i1 rez)
(setf l1 (rest l1)))
(t (push i2 rez)
(setf l2 (rest l2))))))
(reverse rez)))
```

与二分查找相同的复杂度分析也适用于该算法。在递归树的每一层，我们执行 `O(n)` 次操作。每个元素被推入结果列表一次，并反转一次，最多有四次比较操作：三次空值检查和一次 `comp` 函数调用。我们还需要在 `subseq` 操作中为每个元素执行一次复制，并在递归下降过程中计算列表的长度（尽管可以将其记忆化并作为函数调用参数传递）。这总计每个元素不超过十次操作，这是一个常数。而树的高度，正如我们已经知道的，是 `(log n 2)`。因此，总复杂度为 `O(n * log n)`。

现在让我们测量一下这种排序实际所需的时间，并将其与第 5 章中 `prod-sort`（使用最优数组访问器）的时间进行比较：

```
CL-USER> (rtl:with ((lst (random-list 10000))
(vec (make-array 10000 :initial-contents lst)))
(print-sort-timings "Prod" 'prod-sort vec)
(print-sort-timings "Merge " 'merge-sort lst))
= 随机向量的 Prod 排序 =
评估耗时：
0.048 秒的实时时间
= 已排序向量的 Prod 排序 =
评估耗时：
0.032 秒的实时时间
= 逆序向量的 Prod 排序 =
评估耗时：
0.044 秒的实时时间
= 随机向量的归并排序 =
评估耗时：
0.007 秒的实时时间
= 已排序向量的归并排序 =
评估耗时：
0.007 秒的实时时间
= 逆序向量的归并排序 =
评估耗时：
0.008 秒的实时时间
```

有趣的是，归并排序的速度竟然快了大约五倍，尽管看起来递归每一层所需的操作次数至少是快速排序的两到三倍。为什么会得到这样的结果，留给读者作为练习：我会从分析函数调用开始，看看大部分时间都浪费在哪里了……

很显然，`merge-lists` 过程的工作方式与我们之前讨论的对已排序列表进行集合论操作的方式类似。事实上，它在 Lisp 标准库中已经提供。使用标准的 `merge`，归并排序可以以完全函数式且泛型的方式编写，以支持任何类型的序列：

```
(defun merge-sort (seq comp)
(if (or (null seq)  ; 避免昂贵的长度计算
(<= (length seq) 1))
seq
(let ((half (floor (length seq) 2)))
(merge (type-of seq)
(merge-sort (subseq seq 0 half) comp)
(merge-sort (subseq seq half) comp)
comp))))
```

归并排序与数组排序函数相比，仍然有一个显著的区别：它不是原地排序。因此，它还需要 `O(n * log n)` 的额外空间来保存在每次迭代中产生的半子列表。原地对它们进行排序和合并是不可能的。有一些方法可以在一定程度上减少这种额外空间的使用，但无法完全消除。

## 归并排序的并行化

然而，如果我们考虑并行化此过程的问题，归并排序的额外空间缺点可能就无关紧要了。任何算法并行化实现的一般思路是，以能够将运行时间按执行工作的工人数量成比例减少的方式来分割工作。在理想情况下，如果我们有 `m` 个工人并且能够均匀地分配工作，运行时间应该减少 `m` 倍。对于归并排序来说，这意味着 `O(n/m * log n)`。然而，这种理想的缩减并不总是可以实现，因为算法中通常存在瓶颈，要求所有或部分工人等待其中一个完成其工作。

这是一个简单的并行归并排序实现，它使用了 `eager-future2` 库，该库基于 Lisp 实现的多线程能力增加了高级数据并行能力：

```
(defun parallel-merge-sort (seq comp)
(if (or (null seq) (<= (length seq) 1))
seq
(rtl:with ((half (floor (length seq) 2))
(thread1 (eager-future2:pexec
(merge-sort (subseq seq 0 half) comp)))
(thread2 (eager-future2:pexec
(merge-sort (subseq seq half) comp))))
(merge (type-of seq)
(eager-future2:yield thread1)
(eager-future2:yield thread2)
comp))))
```

`eager-future2:pexec` 过程将每个 `merge-sort` 提交给管理系统中多个 CPU 线程的线程池，并继续程序执行而不等待其返回，而 `eager-future2:yield` 会暂停执行，直到执行相应 `merge-sort` 的线程返回。

当我在我的机器上（配备四个 CPU）使用串行和并行归并排序运行测试函数时，得到了以下结果：

```
CL-USER> (rtl:with ((lst1 (random-list 10000))
(lst2 (copy-list lst1)))
(print-sort-timings "Merge " 'merge-sort lst1)
(print-sort-timings "Parallel Merge "
'parallel-merge-sort lst2))
= 随机向量的归并排序 =
评估耗时：
0.007 秒的实时时间
114.29% CPU
= 已排序向量的归并排序 =
评估耗时：
0.006 秒的实时时间
116.67% CPU
= 逆序向量的归并排序 =
评估耗时：
0.007 秒的实时时间
114.29% CPU
= 随机向量的并行归并排序 =
评估耗时：
0.003 秒的实时时间
266.67% CPU
= 已排序向量的并行归并排序 =
评估耗时：
0.003 秒的实时时间
266.67% CPU
= 逆序向量的并行归并排序 =
评估耗时：
0.005 秒的实时时间
220.00% CPU
```

加速比大约为 2 倍，这也反映在 CPU 利用率从大约 100%（即一个 CPU）上升到 250%。这些数字是正确的，因为合并过程仍然是串行执行的，并且仍然是瓶颈。在归并排序并行化中，有更复杂的方法可以实现最优的 `m` 倍加速，但由于其复杂性，我们在此不进行讨论。



