# 分支定界法

元启发式算法通常可归类为局部搜索优化方法，因为它们以自底向上的方式运作：选择一个随机解并通过逐步改进来优化。相反的方法是全局搜索，它试图通过缩小整个问题空间来系统性地寻找最优解。我们已经在语法分析中看到过两种完成任务的替代模式——自顶向下和自底向上，这种模式也出现在其他可以将问题表述为搜索任务的领域中。

自顶向下系统性地评估组合搜索空间如何可能？显然，不可能评估整个空间。但有些方法允许算法排除掉确定包含次优解的大量区域，并将搜索范围缩小到基数可能小得多的相关域部分。如果我们能通过这种方式丢弃大量变体，就能有更多时间评估其他部分，从而获得更好的结果（例如通过局部搜索）。

经典的全局搜索由分支定界法（`B&B`）代表。它将所有候选解集合视作一棵有根树，完整集合位于根节点。算法探索这棵树的各个分支，这些分支代表解集的子集。在枚举某个分支的候选解之前，算法会根据最优解的上下估计界对该分支进行检查：如果它无法产生比当前已找到的最优解更好的解，则将其丢弃。该算法的关键特性是高效的边界估计。当无法进行边界估计时，算法会退化为穷举搜索。

以下是 `B&B` 的骨架实现。与遗传算法的实现类似，它依赖于为每个搜索问题分别提供关键过程的实现。对于 `TSP` 问题，函数将接收一个图，其顶点的所有排列构成搜索空间。我们将使用`branch`结构体来表示正在处理的子空间。通过固定特定的边子集，我们可以缩小搜索范围——这样，子空间将仅包含那些来自未连接到这些边的顶点可能排列的变体：

```
(defstruct branch
  (upper most-positive-fixnum)
  (lower 0)
  (edges (list)))
```

`b&b`过程将对图`g`进行操作，并可以选择工作直到找到最短路径，或在`n`步后终止：

```
(defun b&b (g &key n)
  (rtl:with ((cur (vertices g))
             (min (cost cur)))
    (arg cur)
    (q (make-branch :upper min :lower (lower-bound g (list))))
    (loop :for i :from 0
          :for branch := (pop q) :while branch :do
            (when (eql i n) (return))
            (if (branchp branch)
                (dolist (item (branch-out branch))
                  ;; 我们只保留那些至少理论上
                  ;; 能改进当前解的子分支
                  (when (< (branch-lower item) upper)
                    (push item q)))
                (let ((cost (branch-upper branch)))
                  (when (< cost lower)
                    (setf lower cost
                          arg branch)))))
    (values cur
            cost)))
```

实现`branch-out`函数很简单：它需要通过向当前边集添加一条新边来生成所有可能的变体，并且还应对每个变体调用`lower-bound`来计算其边界。

最具挑战性的部分是找出计算`lower-bound`的方法。关键的洞察在于：图中的每条路径都不会短于连接到每个顶点的最短边长度之和的一半。因此，对于固定了边`e1`、`e2`和`e3`的分支，其下界将是这些边的长度之和，加上所有其他未被固定边覆盖的顶点所连接的最短边长度之和的一半。这是能使算法运作的最直接且粗略的近似：

```
(defun lower-bound (graph pinned-edges)
  (let ((cost 0)
        (forbidden-edges (apply 'rtl:hash-set 'eql pinned-edges)))
    (dolist (v (vertices graph))
      (let ((min1 most-positive-fixnum)
            (min2 most-positive-fixnum))
        (dolist (e (edges v))
          (unless (rtl:in# e forbidden-edges))
            (let ((len (edge-length e)))
              (cond ((< len min1) (setf min1 len))
                    ((< len min2) (setf min2 len))))))
        (incf cost (/ (+ min1 min2) 2)))
    (reduce '+ (mapcar 'edge-length pinned-edges)
            :initial-value cost)))
```

这个实现可以在效率以及寻找更智能的下界估计方法两方面进一步改进。如何设计使其更精确，以及评估这些改进在计算复杂度上是否值得应用，留给读者作为练习。

`B&B`还可以使用额外的启发式方法进一步优化性能，代价是可能产生略微次优的解。例如，当上下界之间的差距小于某个阈值时，可以停止分支。另一种改进是使用优先队列而非栈（如示例所示），以便优先处理最有希望的分支。

我想在全局启发式搜索背景下提及的另一件事是`蒙特卡洛树搜索`（`MCTS`），在我看来，它采用了与`B&B`非常相似的策略。它目前是在回合制及其他类似游戏（如围棋或象棋）的决策树中找到接近最优路径的主导方法。`B&B`与`MCTS`的区别在于：通常`B&B`会使用保守的精确下界来决定跳过哪些分支。而`MCTS`则是通过从分支中采样若干随机项并计算其平均得分，来估计该分支产生最优解的潜力。因此，它可以被视为`B&B`的“软”变体。这两种方法也可以结合使用，例如用于对`B&B`队列中的分支进行优先级排序。顺便提一句，“蒙特卡洛”这个术语被应用于许多以均匀随机抽样为基础的算法。