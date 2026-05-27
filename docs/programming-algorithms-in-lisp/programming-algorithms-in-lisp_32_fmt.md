# 10. 图

![图](img/502489_1_En_10_Figa_HTML.png)

图在本书中已经多次被提及，并且是在相当不同的上下文中。实际上，如果你熟悉图，你就能发现可以在非常不同的领域中使用它们来解决那些并非明确以图的形式阐述的问题。因此，在本章中，我们将讨论如何处理图，以便在一定程度上培养这种直觉。

但首先，让我们列出图直接应用的最突出例子，其中一些我们将在本章中看到实际操作：

*   寻路
*   网络分析
*   规划、编译器等方面的依赖分析
*   各种优化问题
*   分布式计算及优化
*   知识表示及推理
*   自然语言处理中的语义表示

图可以被视为树的一种泛化：实际上，正如我们之前所说，树是连通的有向无环图（DAG）。但在图与树的使用模式上有一个重要的区别。与树相比，图更经常地具有与边相关联的权重，这为处理图的算法以及可以用图形式表示的可能数据都增加了一个全新的维度。因此，虽然树的主要应用是反映某种层次结构，但对于图来说，其重点通常更多是基于权重来确定连通性及其程度。

## 图表示

图本质上是一组节点（称为“顶点”，`V`）以及节点间连接（“边”，`E`）的枚举。边可以是有向的或无向的（即双向的），也可以是有权重的或无权的。有多种方式可用于表示这些集合，它们在不同场景下具有不同的实用性。以下是几种最常见的表示方法：

*   作为链表结构：`(defstruct node data links)`，其中 `links` 可以是其他 `node` 的列表（可能带有权重），也可以是 `edge` 结构体的列表，表示为 `(defstruct edge source destination weight)`。对于有向图，这种表示类似于单向链表；但对于无向图，则类似于更重的双向链表。
*   作为邻接矩阵（`V x V`）：该矩阵以顶点为索引，当顶点之间没有连接时矩阵元素为零，有连接时则为非零的权重值（对于无权图，值为 1）。无向图的邻接矩阵是对称的，因此只需存储其对角线以上的半部分。
*   作为邻接表，为每个顶点枚举其相连的其他顶点以及连接的权重。
*   作为关联矩阵（`V x E`）：该矩阵类似于邻接表表示，但浪费了更多空间。邻接表可以被视为关联矩阵的一种稀疏表示。不过，矩阵表示法对于超图（每条边连接超过两个顶点）可能更有用。
*   仅作为边的列表。

## 拓扑排序

根据图的不同属性以及作用于其上的特定算法，图可以分为几种类型：

*   不连通图（包含多个不相连的子图）、连通图和完全连通图（每个顶点都与其他所有顶点相连）
*   有环图和无环图，包括有向无环图（DAG）
*   二分图，当存在两组顶点，且一组中的每个顶点只与另一组中的顶点相连时

在实践中，有向无环图相当重要。这些是有向图，其中不存在从一个顶点出发并返回到该顶点的路径。它们在优化调度和计算、确定历史依赖关系及其他类型的依赖关系（例如，在数据流编程甚至电子表格中）等方面有应用。特别是，每个编译器都会使用 DAG，甚至 `make` 在构建操作计划时也会用到。在 DAG 上的基本算法是拓扑排序。它创建了图中顶点的偏序关系，确保每个子顶点始终排在其所有祖先之前。

这里有一个例子。这是一个 DAG：

![DAG 示例](img/502489_1_En_10_Figb_HTML.jpg)

以下是其拓扑排序的几种变体：

```
6 4 5 3 2 1 8 7
6 4 5 2 3 1 8 7
8 7 6 4 5 3 2 1
8 7 6 4 5 2 3 1
```

由于图是不连通的，并且遍历顶点的顺序并非完全确定，因此存在多种变体。有两种常见的拓扑排序方法：Kahn 算法和基于 DFS 的算法。以下是 DFS 版本：

1.  选择一个任意顶点，从其开始执行 DFS，直到找到一个在 DFS 期间未被访问过的、没有子节点的顶点。
2.  在执行 DFS 时，将每个顶点添加到已访问集合中。同时检查该顶点是否已被访问过，否则图就不是无环的。
3.  然后，将找到的顶点添加到结果排序数组中。
4.  返回上一个顶点，并重复搜索下一个没有子节点的后代，然后将其添加。
5.  最后，当当前顶点的所有子节点都被访问后，将其添加到结果数组中。
6.  对下一个未访问的顶点重复此过程，直到没有未访问的顶点为止。

为什么这个算法能满足所需的约束条件？首先，显而易见，它将访问所有顶点。其次，当我们添加一个顶点时，它的所有后代都已经被添加了——这满足了主要要求。最后，算法执行过程中会进行一致性检查，确保没有环存在。

在开始实现之前，与其他图算法一样，考虑哪种表示对于这个问题最有效是合理的。默认的链表结构非常适合，因为我们需要遍历每个节点的所有出边。如果我们必须按入边遍历，那就不适用了，但矩阵表示可以：

```lisp
(defstruct node
  id edges)
(defstruct edge
  src dst label)
(defstruct (graph (:conc-name nil) (:print-object pprint-graph))
  (nodes (make-hash-table)))  ; 从节点 id 到节点的映射
```

像往常一样，我们需要一种比默认打印函数更直观的方式来显示图。但考虑到图可能具有任意结构，且边可能相交，这相当棘手。对于小图，最简单的方法就是直接绘制邻接矩阵。我们将把它用于示例（依赖于我们能够控制节点 `id` 集合这一事实）：

```lisp
(defun pprint-graph (graph stream)
  (let ((ids (sort (rtl:keys (nodes graph)) '<)))
    (format stream "~{    ~A~}~%" ids)  ; 这里，Tab 用于空格
    (dolist (id1 ids)
      (let ((node (rtl:? graph 'nodes id1)))
        (format stream "~A" id1)
        (dolist (id2 ids)
          (format stream "    ~:[~;x~]"   ; 这里也是 Tab
                  (find id2 (rtl:? node 'edges) :key 'edge-dst)))
        (terpri stream)))))
```

另外，让我们创建一个函数来简化图的初始化：

```lisp
(defun init-graph (edges)
  (rtl:with ((rez (make-graph))
             (nodes (nodes rez)))
    (loop :for (src dst) :in edges :do
      (let ((src-node (rtl:getsethash src nodes (make-node :id src))))
        (rtl:getset# dst nodes (make-node :id dst))
        (push (make-edge :src src :dst dst)
              (rtl:? src-node 'edges))))
    rez))
```

```lisp
CL-USER> (init-graph '((7 8)
                      (1 3)
                      (1 2)
                      (3 4)
                      (3 5)
                      (2 4)
                      (2 5)
                      (5 4)
                      (5 6)
                      (4 6)))
1   2   3   4   5   6   7   8
1       x   x
2               x   x
3               x   x
4                       x
5               x       x
7                                     x
```

因此，我们已经在实践中看到了三种不同的图表示方法：链表、矩阵和边列表。现在，我们可以实现并测试拓扑排序。

```lisp
(defun topo-sort (graph)
  (let ((nodes (nodes graph))
        (visited (make-hash-table))
        (rez (rtl:vec)))
    (rtl:dokv (id node nodes)
      (unless (gethash id visited)
        (visit node nodes visited rez)))
    rez))

(defun visit (node nodes visited rez)
  (dolist (edge (node-edges node))
    (rtl:with ((id (edge-dst edge))
               (child (elt nodes id)))
      (unless (find id rez)
        (assert (not (gethash id visited)) nil
                "The graph isn't acyclic for vertex: ~A" id)
        (setf (gethash id visited) t)
        (visit child nodes visited rez))))
  (vector-push-extend (node-id node) rez)
  rez)

CL-USER> (topo-sort (init-graph '((7 8)
                                  (1 3)
                                  (1 2)
                                  (3 4)
                                  (3 5)
                                  (2 4)
                                  (2 5)
                                  (5 4)
                                  (5 6)
                                  (4 6))))
#(8 7 6 4 5 2 3 1)
```

这种跟踪已访问节点的技术几乎用于所有图算法。如前所述，它可以通过使用额外的哈希表（如示例中所示）或通过在顶点/边结构中添加一个布尔标志来实现。