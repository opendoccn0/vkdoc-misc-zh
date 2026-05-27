# MST

现在，我们可以讨论处理加权图的算法了。它们代表了大多数有趣的基于图的解决方案。其中最基础的一个是确定最小生成树。它的目标是只选择那些构成一棵树且总权重最小的图边。生成树在网络路由中扮演着重要角色，有许多协议直接使用它们：`STP`（生成树协议）、`RSTP`（快速生成树协议）、`MSTP`（多生成树协议）等等。

如果我们考虑之前图片中的图，它的`MST`将包含边`1-2`、`1-3`、`3-4`、`3-5`、`5-6`和`7-8`。其总权重为`24`。

尽管有相当多的`MST`算法，但最著名的是`Prim`算法和`Kruskal`算法。两者都依赖于一些有趣的解决方案，值得研究。

## Prim 算法

`Prim`算法从一个任意顶点开始，一次一条边地生长树。在每一步，选择一条一端已在`MST`中、另一端在`MST`外的权重最小的边加入树中。该算法总是具有已处理子图的`MST`，当所有顶点都被访问时，整个图的`MST`就完成了。`Prim`算法最有趣的特性是，其时间复杂度取决于对边按权重排序所选择的数据结构。直接搜索最短边的方法将具有`O(V²)`复杂度，但如果使用优先队列，使用二叉堆可以将其降低到`O(E logV)`，甚至使用斐波那契堆可以达到`O(E + V logV)`。显然，对于大多数图来说，`V logV`远小于`E logV`：对于全连接图，`E`最大可达`V²`。

以下是使用抽象堆实现的`Prim`算法代码：

```
(defvar *heap-indices*)
(defun prim-mst (graph)
(let ((initial-weights (list))
(mst (list))
(total 0)
(*heap-indices* (make-hash-table))
weights
edges
cur)
(rtl:dokv (id node (nodes graph))
(if cur
(push (rtl:pair id (or (elt edges id)
;; a standard constant that is
;; a good enough substitute for infinity
most-positive-fixnum))
initial-weights)
(setf cur id
edges (node-edges node))))
(setf weights (heapify initial-weights))
(loop
(rtl:with (((id weight) (heap-pop weights)))
(unless id (return))
(when (elt edges id)
;; if not, we have moved to the new connected component
;; so there's no edge connecting it to the previous one
(push (rtl:pair cur id) mst)
(incf total weight))
(rtl:dokv (id w edges)
(when (< w weight)
(heap-decrease-key weights id w)))
(setf cur id
edges (rtl:? graph 'nodes id 'edges))))
(values mst
total)))
```

要使其工作，我们需要进行几项修改：
- 首先，所有节点边的列表应改为哈希表，以确保通过子节点`id`进行`O(1)`访问。
- 我们需要实现另一个基本的堆操作`heap-decrease-key`，我们在前一章中没有提到它。对于二叉堆，实际上只需要在特定键的值递减后执行`heap-up`即可。棘手的部分是，它需要在堆中初始搜索该键。为了确保常数时间的搜索，进而实现`O(log n)`的总复杂度，我们需要将指向堆元素的指针存储在一个单独的哈希表中。这就是特殊变量`*heap-indices*`发挥作用的地方。所有堆操作都需要更新其中跟踪的键位置。在这种情况下，使用特殊变量非常方便，它允许我们在不破坏已使用现有`API`的所有代码的情况下扩展它。当然，我们也可以定义一套新的堆操作（姑且称之为`heapify-with-tracking`、`heap-pop-with-tracking`等），并提供一个更新的参数列表，每次调用时都需要传递跟踪哈希表。这是一个更标准且“适当”的解决方案。然而，有时这样做是不可能的，在这种情况下，特殊变量为你的代码添加新功能提供了一个可行的解决方案。我不会在此列出使用新变量的所有堆操作的更新代码（你可以自己开发作为练习）；相反，我们只看看关键函数`heap-down`和`heap-up`的新版本，以及新定义的`decrease-key`操作：

```
(defun heap-down (vec beg &optional (end (length vec)))
(let ((l (hlt beg))
(r (hrt beg)))
(when (= r end)
(> (aref vec l)
(aref vec r)))
l r)))
(when (> (aref vec child)
(aref vec beg))
(rotatef (gethash (aref vec beg) *heap-indices*)
(gethash (aref vec child) *heap-indices*))
(rotatef (aref vec beg)
(aref vec child))
(heap-down vec child end)))))
vec)
(defun heap-up (vec i)
(let ((parent (hparent i)))
(when (> (aref vec i)
(aref vec parent))
(rotatef (gethash (aref vec i) *heap-indices*)
(gethash (aref vec parent) *heap-indices*)))
(rotatef (aref vec i)
(aref vec parent))
(heap-up vec parent))
vec)
(defun heap-decrease-key (vec key decrement)
(let ((i (gethash key *heap-indices*)))
(unless i (error "No key ~A found in the heap: ~A" key vec))
(remhash key *heap-indices*)
(setf (gethash (- key decrement) *heap-indices*) i)
(decf (aref vec i) decrement)
(heap-up vec i)))
```

等等。这看起来还不错，除了我们忘记考虑堆中可能存在重复键的可能性！哈希表无法直接支持这种重复。有什么方法可以挽救我们的方法？一个直接的解决方案（这会使我们的代码更加丑陋，但这是我们为了实际实现看似漂亮的理论想法而必须接受的现实）是在`*heap-indices*`中为每个键维护一个索引栈。只要键匹配，我们并不关心具体检索的是哪个项。以下是更新后的函数版本：
- 堆应该不仅存储键，还要存储值：这是另一个琐碎但相当繁琐的更改，这次我们将不得不传递一对或一个结构体，而不是一个索引，并记住始终访问项的键而不是项本身。大致如下：

```
(defun heap-decrease-key (vec key decrement)
(let ((i (pop (gethash key *heap-indices*))))
(unless i (error "No key ~A found in the heap: ~A" key vec))
(when (null (gethash key *heap-indices*))
(remhash key *heap-indices*))
(push i (gethash (- key decrement) *heap-indices*))
(decf (aref vec i) decrement)
(heap-up vec i)))
(defun heap-up (vec i)
(rtl:with ((i-key (aref vec i))
(parent (hparent i))
(parent-key (aref vec parent)))
(when (> i-key parent-key)
(rtl:removef i (gethash i-key *heap-indices*))
(rtl:removef parent (gethash parent-key *heap-indices*))
(push i (gethash parent-key *heap-indices*))
(push parent (gethash i-key *heap-indices*))
(rotatef (aref vec i)
(aref vec parent))
(heap-up vec parent))
vec)
;; and so on and so forth
```


## 关于堆复杂度的说明

让我们确认一下该实现所声称的复杂度。首先，外层循环对每个顶点执行一次，因此有`V`次迭代。每次迭代都有一个内层循环，涉及一次`heap-pop`（`O(log V)`）和对若干顶点的`heap-update`（也是`O(log V)`），外加少量常数时间操作。`heap-pop`将恰好为每个顶点调用一次，因此总共需要`O(V logV)`次操作；而`heap-update`最多为每条边调用一次（`O(E logV)`）。考虑到`E`通常大于`V`，这就是我们得出最终复杂度估计的方式。

另外，值得注意的是，将索引簿记操作添加到每个基本的堆重排中，并不会改变其基本的对数执行复杂度，尽管它增加了隐藏的常数因子。哈希表访问是 `O(1)`；并且，尽管 `rtl:removef` 执行线性扫描，但我们可以确信，在整个算法执行过程中重复键的数量无法与所有键的数量相比，因为我们不断地执行 `decrease-key` 操作，所以即使一批重复键随机累积，这种状态也不会持续很长时间。

## 斐波那契堆的改进

可以使用斐波那契堆来进一步改进该算法的复杂度特性。它的 `decrease-key` 操作是 `O(1)` 而不是 `O(log V)`，因此我们对 `heap-pop` 操作和 `E` 次 `heap-decrease-key` 操作只需要 `O(V log V)` 的复杂度。与二叉堆不同，斐波那契堆不仅仅是单棵树，而是一组树。这个属性在 `decrease-key` 中被用到：不是将一个元素向上冒泡到堆顶并在此过程中重新排列向量，而是将一棵以此元素为根的新树从当前树中剪切出来。这并非总是能在常数时间内完成，因为可能存在一些会被违反的不变量，这反过来会触发对新生成的两棵树的一些更新。然而，使用平摊成本分析，可以证明平均操作复杂度仍然是 `O(1)`。

以下是根据维基百科改编的对斐波那契堆背后原理的简要描述：

> 斐波那契堆是一个堆的集合。这些树没有预设的形状，在极端情况下，每个元素都可以是它自己独立的树。这种灵活性允许某些操作以惰性方式执行，将工作推迟到后续操作。例如，合并堆只需将两个树的列表连接起来即可，而 `decrease-key` 操作有时会从父节点处剪切一个节点并形成一棵新树。然而，在某些时候，需要将堆排序以实现所需的运行时间。特别地，每个节点最多可以有 `O(log n)` 个子节点，并且以具有 `k` 个子节点的节点为根的子树的大小至少是 `F(k+2)`，其中 `F(k)` 是第 `k` 个斐波那契数。这是通过以下规则实现的：我们最多可以剪切每个非根节点的一个子节点。当第二个子节点被剪切时，该节点本身需要从其父节点处被剪切，并成为一棵新树的根。树的数目会在 `delete-minimum` 操作中减少，此操作会将树链接在一起。

这是一个由三棵树组成的斐波那契堆示例：

```
6  2      1 <- 最小值
|    / | \
5   3  4  7
|
|
```

## 克鲁斯卡尔算法

克鲁斯卡尔算法不是从顶点的角度，而是从边的角度运作。在每一步，它会将当前最小的边添加到树中，除非这条边会产生一个环路。显然，这里最大的挑战是高效地找到环路。然而，好消息是，与普里姆算法一样，我们也已经有一个针对此问题的高效解决方案——并查集。我们已经构建了一个可以被复用于创建更高级算法的技术库，这难道不是很棒吗？实际上，这就是作为算法程序员发展的目标——能够找到一种方法将问题（至少是部分地）简化为一些已知且成熟的解决方案。

与普里姆算法类似，克鲁斯卡尔方法也具有 `O(E log V)` 的复杂度：对于每个顶点，它需要找到不与已构建的部分最小生成树形成环路的*最小*边。使用并查集，此搜索需要 `O(log E)` 的复杂度，但由于 `E` 最多为 `V²`，`log E` 最多是 `log V²`，等于 `2 log V`。与普里姆算法不同，克鲁斯卡尔算法构建的部分最小生成树对于图已处理的部分来说不一定是树。

该算法的实现，使用已有的并查集代码，非常简单，留作读者练习。

## 寻路

到目前为止，我们只研究了无权图的问题。现在，我们可以转向带权图。图中的寻路是一个巨大的课题，在许多领域都至关重要：地图、游戏、网络等等。通常，目标是在有向带权图中找到两个节点之间的最短路径。然而，也可能存在变体，例如：从选定节点到所有其他节点的最短路径，在迷宫中找到最短路径（迷宫可以表示为一个所有边权重都为 1 的网格图），等等。

同样，有两种经典的寻路算法，每种都有其独特的特性使其有趣且值得注意。迪杰斯特拉算法是其替代名称最短路径优先所暗示的贪心算法的经典示例。A* 在其基础上增加了启发式搜索的概念。迪杰斯特拉方法是许多计算机网络路由算法的基础，例如 IS-IS 和 OSPF，而 A* 及其变体常用于游戏以及地图上的寻路。

### 迪杰斯特拉算法

迪杰斯特拉寻路的思想是在图上执行受限的广度优先搜索，只关注那些不会将我们“带离”目标的边。迪杰斯特拉方法与普里姆最小生成树算法非常相似：它也使用一个堆（二叉堆或斐波那契堆）来存储从起点到每个节点的最短路径及其权重（长度）。在每一步，它从堆中选择最小值，将其扩展到邻居节点，并在邻居的权重变得更小时更新它们（权重初始为无穷大）。

对于我们的最短路径优先实现，我们需要使用与并查集实现中相同的技巧——扩展节点结构以包含其权重和到达它的路径：

```
(defstruct (spf-node (:include node))
(weight most-positive-fixnum)
(path (list)))
```

这是主要的算法：

```
(defun spf (graph src dst)
(rtl:with ((nodes (graph-nodes graph))
(spf (list))
;; 以下代码应初始化堆
;; 其中包含一个权重为 0 的节点和所有其他
;; 权重为 MOST-POSITIVE-FIXNUM 的节点
;; （而不是运行 O(n*log n) 的 HEAPIFY）
(weights (init-weights-heap nodes src)))
(loop
(rtl:with (((id weight) (heap-pop weights)))
(cond ((eql id dst)
(let ((dst (elt nodes dst)))
;; 我们返回两个值：路径及其长度
(return (values (cons dst (spf-node-path dst))
(spf-node-weight dst)))))
((= most-positive-fixnum weight)
(return))) ; 不存在路径
(dolist (edge (rtl:? nodes id 'edges))
(rtl:with ((cur (edge-dst edge))
(node (elt nodes cur))
(w (+ weight (spf-node-weight cur))))
(when (< w (spf-node-weight node))
(heap-decrease-key weights cur w)
(setf (spf-node-weight node) w
(spf-node-path node) (cons (rtl:? nodes id)
(rtl:? nodes id 'path))))))))))
```

### A* 算法

有许多方法可以改进原始的 SPF。其中之一是从源点和终点两端并行推进。


# 图算法：A*、最大流与PageRank

## A*算法

`A*` 算法（也称为最佳优先搜索）通过改变路径权重的估算方式来改进 Dijkstra 方法。最初，权重仅是我们搜索中已经走过的距离，这个距离是已知的。但我们无法确切知道剩余路径的长度。然而，在欧几里得空间及类似空间中，三角不等式成立（即两点间的直线距离不大于通过任何其他点连接它们之间的距离），假设直线路径比迂回路径更短并非不合理。这一前提并非总是成立，因为可能存在障碍物，但多数情况下是成立的。因此，我们在权重中增加了第二项，即当前节点与终点之间的直线距离。这个简单的想法支撑了 `A*` 搜索，并使其在许多实际场景中运行得更快，尽管其理论复杂度与简单的 `SPF` 相同。对剩余距离的精确估算被称为算法的启发式函数，需针对不同领域分别指定：对于地图，它是线性距离，但在无法直接计算距离的情况下，也有巧妙的方法来设计类似的估算。

总的来说，该算法是启发式方法最简单的例子之一。基本上，启发式的思想在于找到能够显著提升算法在常见情况下性能的模式，尽管其有效性无法在一般情况下得到证明。这与哈希表或伸展树等不保证每次操作都达到同样最佳性能的方法不就有异曲同工之处吗？不同之处在于，尽管这些技术可能存在局部次优的情况，但它们提供了全局的概率性保证。而对于启发式算法，通常连这样的估算也无法获得，尽管可能对其中某些算法进行此类估算。例如，如果通往终点的直线路径上存在“障碍物”，`A*` 算法的性能就会受影响，并且一般情况下无法预测图的配置以及障碍物会出现在哪里。然而，即使在最坏的情况下，`A*` 的速度至少仍与基本的 `SPF` 相当。

将 `SPF` 算法修改为 `A*` 所需的改动如下：

*   `init-weights-heap` 将使用启发式函数的值而不是 `most-positive-fixnum` 作为初始权重。这种方法还需要我们通过添加某种已访问节点的概念，将循环终止条件从 `(= most-positive-fixnum weight)` 进行修改。

*   在节点权重的公式中将增加一个额外项：`(+ weight (spf-node-weight node) (heuristic node))`。

以下这张在无对角连接的矩形网格上进行路径查找的图片可以很好地展示 `A*` 相对于简单 `SPF` 的优势，其中每个节点都用其二维坐标标记。要使用 Dijkstra 算法找到从节点 `(0 0)` 到 `(2 2)`（长度为 4）的路径，我们需要访问网格中的所有点：

```
0 1 2
0 + .
1 .

0 1 2
0 + . .
1 . .
2 .
0 1 2
0 + . .
1 . . .
2 . .
0 1 2
0 + > v
1 . . v
2 . . +
```

然而，使用 `A*`，我们将直线移动到目标点：

```
0 1 2
0 + .
1 .

0 1 2
0 + .
1 . .

0 1 2
0 + .
1 . . .
2   .
0 1 2
0 + v
1 . > v
2   . +
```

在这些图中，最终路径是根据始终优先打开左邻居的规则选择的。

## 最大流算法

加权有向图常被用来表示各种类型的网络。而这些网络的主要任务之一是有效的容量规划。处理该问题的主要算法是最大流计算。它适用于所谓的传输网络，其中包含三种顶点：源点、汇点和中间节点。源点只有出边，汇点只有入边，而所有其他节点则遵循平衡条件：所有入边和出边的总权重（流量）相等。确定最大流的任务是估算能够从源点流经整个网络到达汇点的最大流量。除了了解网络的实际容量外，它还能帮助找出瓶颈和未被充分利用的边。从这个角度来看，该问题被称为最小割估算。

![传输网络示例](img/502489_1_En_10_Figc_HTML.jpg)

解决这个问题有很多方法。其中最直接、最直观的方法是 `Ford-Fulkerson` 算法。这同样是一种贪心算法，它通过尝试从源点到汇点的所有路径来计算最大流，直到没有剩余容量可用。这些路径被称为“增广路径”，因为它们增加了网络流量。为了跟踪剩余容量，会维护一个原始权重图的副本，称为“残量图”。每当一条新路径被添加到总流量中时，其流量会从残量图中该路径所有边的权重中减去。此外——这也是该算法在贪心情况下仍能达到最优的关键点——相同的流量会被添加到残量图中的反向边上。反向边在原始图中不存在，它们被添加到残量图中，是为了允许后续迭代减少沿某条边的流量，但不会低于零。为什么可能需要这个限制？每个图节点都有最大的输入和输出容量。不同的输入边可能会使输出容量饱和，而使用哪条边最优取决于整个图，因此，在单步贪心操作中，无法确定应通过哪些边引导更多流入流量。反向边实际上通过占用输入容量的值增加了输出容量，从而允许算法在未来必要时重新分配流量。

我们将使用矩阵图表示来实现 `Ford-Fulkerson` 算法——这首先是为了展示其运作过程，同时也因为在矩阵中处理反向边比较容易，因为它们已经存在，只是初始容量为零。然而，由于在大多数情况下这个矩阵将是稀疏的，为了达到最佳效率，就像大多数其他图算法一样，我们需要一种更好的方式来存储边：例如，使用边列表。有了它，我们就可以在处理每条增广路径时直接但懒散地添加反向边：

```lisp
(defstruct mf-edge
  beg end capacity)

(defun max-flow (g)
  (let ((rg (copy-array g))  ; 残量图
        (rez 0))
    (loop :for path := (aug-path rg) :while path :do
      (let ((flow most-positive-fixnum))
        ;; 路径上的流量是瓶颈边（最窄边）的剩余容量
        (dolist (edge path)
          (let ((cap (mf-edge-capacity edge)))
            (when (< cap flow)
              (setf flow cap))))
        ;; 更新总流量
        (incf rez flow)
        ;; 更新残量图：减去正向流量，增加反向流量
        (dolist (edge path)
          (decf (mf-edge-capacity edge) flow)
          (incf (mf-edge-capacity (find-reverse-edge rg edge)) flow))))
    rez))
```

所以，从代码中可以看出，要找到一条增广路径，我们需要从源点开始对图进行 `DFS`，依次检查具有剩余容量的边，以找到通往汇点的路径。

该算法的一个特殊之处在于，我们无法保证最终一定会达到没有增广路径的状态。`FFA` 对整数权重和有理数权重都能正确工作，但当权重为无理数时，它无法保证会终止。（Lisp 的数字塔为程序员提供了使用纯有理数算术代替浮点数的机会，从而确保算法能够终止。）当容量为整数时，`Ford-Fulkerson` 算法的运行时间受 `O(E f)` 约束，其中 `f` 是图中的最大流量。这是因为每条增广路径可以在 `O(E)` 时间内找到，并且它能使流量至少增加 1 的整数倍。`Ford-Fulkerson` 算法的一个变体——`Edmonds-Karp` 算法——保证了终止性，且运行时间与最大流量值无关，其复杂度为 `O(V E²)`。

## PageRank算法

网络分析领域的另一类重要问题是确定“影响力中心”、密集和稀疏区域以及“群组”。`PageRank` 是一种著名的算法，用于根据节点的影响力（即其入站连接的数量和权重）对节点进行排序，这也是谷歌作为搜索引擎最初成功的秘诀。这将是我们本章讨论的最后一个图算法，还有许多其他算法未被涉及。我们将在后续章节中重新讨论其中一些算法，并且一旦你培养出发现隐藏在许多领域中的图结构的能力，你会在许多问题中看到它们。

`PageRank` 算法输出一个概率分布，表示一个随机点击链接的人到达某个特定页面的可能性。这个分布对所有页面的相对重要性进行了排序。该概率以 0 到 1 之间的数值表示，但谷歌曾将其乘以 10 并四舍五入到较大的整数，因此 `PR` 为 10 对应概率 0.9 及以上，而 `PR` 为 1 对应 0 到 0.1 的区间。在 `PageRank` 的上下文中，所有网页都是所谓“网络图”中的节点，而它们之间的链接就是边，最初这些边的权重是相等的。

`PageRank` 是一种迭代算法，可以被视为无监督优化和机器学习中非常流行的`期望最大化`方法的一个实例。`EM` 的总体思路是随机初始化待估计的量，然后利用邻居的信息迭代地重新计算每个量，以将其“移动”到能确保目标函数最优的值。重新计算的周期（即遍历整个数据集且每个节点最多使用一次的迭代）应持续进行，直到整个周期未对优化的损失函数产生显著变化（即我们已达到稳定点），或者已执行了足够次数的迭代为止。有时稳定点可能无法达到，或者需要太长时间才能达到，但根据帕累托原则，20% 的努力可能已经使我们完成了 80% 的目标。

在每个周期中，我们通过将权重从一个节点平均分配给其所有邻居，来重新计算所有节点的 PageRank。拥有更多入站连接的邻居因此会获得更多权重。然而，PageRank 概念增加了一个条件，即一个随机点击链接的虚构浏览者最终会停止点击。传递将继续的概率称为阻尼因子`d`。各种研究测试了不同的阻尼因子，但普遍认为网络图的阻尼因子设定在 0.85 左右。阻尼因子从 1 中减去（在算法的某些变体中，结果除以文档集合中的文档数），然后该项被加到阻尼因子与入站 PageRank 得分之和的乘积上。因此，一个页面的 PageRank 主要源自其他页面的 PageRank。阻尼因子会向下调整这个派生值。

### 实现

实际上，PageRank 既可以通过迭代方法计算，也可以通过代数方法计算。在代数形式中，每次 PageRank 迭代可以简单地表示为：

```
(setf pr (+ (* d (mat* g pr))
(/ (- 1 d) n)))
```

其中`g`是图的关联矩阵，`pr`是每个节点的 PageRank 向量。

然而，PageRank 的明确特性是它针对超大规模图进行估算。也就是说，直接将其表示为矩阵是不可行的，对其进行矩阵运算同样不可行。迭代算法提供了更强的控制能力以及计算分布性，因此在实践中，不仅对于 PageRank，而且对于大多数其他优化技术，它通常是首选方法。因此，PageRank 主要应被视为一种分布式算法。在大型集群上实现它的需求，促使谷歌开发了具有影响力的 MapReduce 分布式计算框架。

以下是迭代法 PageRank 的一个简化实现：

```
(defun pagerank (g &key (d 0.85) (repeat 100))
  (rtl:with ((n (length (nodes g)))
             (pr (make-array n :initial-element (/ 1 n))))
    (loop :repeat repeat :do
      (let ((pr2 (map 'vector (lambda (x) (- 1 (/ d n)))
                       pr)))
        (dokv (i node nodes)
          (let ((p (aref pr i))
                (m (length (node-children node))))
            (rtl:dokv (j child (node-children node))
              (incf (aref pr2 j) (* d (/ p m))))))
        (setf pr pr2)))
    pr))
```

我们使用与之前相同的图表示，并“逆向”执行更新：不是收集所有入边（这需要添加一层既非必要又难以维护的额外数据），而是通过出边逐一传递 PR 值。这种方法也使得计算极易分布式化，因为我们可以将整个图拆分成任意节点集，每个集合的计算可以并行执行：我们只需维护`pr2`向量的本地副本，并在每次迭代结束时通过简单求和进行合并。这种方法天然契合谷歌为在数千台机器上分布式执行 PageRank 及其他类似计算而发明的 MapReduce 框架。内部节点循环构成了`map`步骤的精髓，而`reduce`步骤则在于合并从每个映射器（mapper）获得的向量。为了说明这一点，让我们重构上述代码：

```
;; 此函数将由映射器工作节点执行
(defun pr1 (node n p &key (d 0.85))
  (let ((pr (make-array n :initial-element 0))
        (m (hash-table-count (node-children node))))
    (rtl:dokv (j child (node-children node))
      (setf (aref pr j) (* d (/ p m))))
    pr))

(defun pagerank-mr (g &key (d 0.85) (repeat 100))
  (rtl:with ((n (length (nodes g)))
             (pr (make-array n :initial-element (/ 1 n))))
    (loop :repeat repeat :do
      (setf pr (map 'vector (lambda (x)
                              (- 1 (/ d n)))
                     (reduce 'vec+
                             (map 'vector (lambda (node p)
                                            (pr1 node n p :d d))
                                  (nodes g)
                                  pr)))))
    pr))
```

这里，我们使用了标准的 Lisp `map`和`reduce`函数，但一个 MapReduce 框架会提供替代函数，这些函数在幕后协调所提供代码的并行执行。我们将在本书的第 15 章中更详细地讨论 MapReduce，并介绍一个这样的框架。

还有一点需要注意：后一种方法与原始版本不同之处在于，每个映射器（mapper）在`pr`向量的一个独立隔离版本上独立运行，因此在单次迭代中对后续节点执行 PageRank 时，会看到较旧的输入值`p`。然而，由于该算法是随机的，并且计算顺序并非确定性的，这是可以接受的：它可能仅影响收敛速度（以及因此所需的迭代次数），但不影响最终结果。

## 要点总结

1.  随着我们深入本书的高级主题，复用先前开发的方法、工具和技术的趋势将愈发明显。图算法很好地展示了通过巧妙组合和复用现有数据结构所能获得的新特性和新品质。

2.  许多图算法是贪心的，这意味着它们尝试使用局部最优解来达到全局最优解。这种现象是由图的结构——或者说缺乏结构——所决定的，因为图没有特定的层次结构来引导最优解。然而，贪心不应意味着次优。在许多贪心算法（如 FFA）中，都有办法回溯错误的解决方案。另一些算法则提供了权衡执行速度和最优性的方法。后一种方法的一个很好例子是束搜索（beam search），它具有一个可配置的束宽（beam size）参数，允许程序员在速度和最终结果的最优性之间做出选择。

3.  在 A* 算法中，我们初步了解了启发式算法——这个领域对于许多习惯于主要针对主要场景进行优化来解决问题的程序员来说，可能颇具吸引力。这种方法可能缺乏一些数学严谨性，但它也有其用武之地；我们将在后续章节中看到其他启发式算法，例如蒙特卡洛树搜索（MCTS），它们与 A* 一样，在其各自领域内是最佳的实用解决方案。

4.  随着本书内容的推进，另一个愈发明显的事情是，我们在每个章节中能够详细覆盖的领域所占的比例是多么渺小。对于图也是如此：我们仅仅触及了表面，并概述了处理它们的主要方法。我们在后续章节中也会看到更多与图相关的内容。图算法在大量不一定能直接表述为图问题（如地图或网络）的领域中可能非常有用，因此，培养识别隐藏图结构的直觉，可以帮助程序员复用现有的优雅技术，而不是不得不处理他们自己繁琐的临时解决方案。