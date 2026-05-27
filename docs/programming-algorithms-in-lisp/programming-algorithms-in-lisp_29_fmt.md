# 伸展树

伸展树是一种既易于理解又易于实现的 BST。它也在实践中非常有用。它的约束条件最少，并且有一个很好的特性：最近访问的元素会靠近根节点。因此，伸展树可以自然地充当 LRU 缓存。然而，存在一些性能退化的情况，会导致 `O(n)` 的访问性能，尽管由于摊还分析（我们稍后会讨论），伸展树操作的平均复杂度是 `O(log n)`。

平衡伸展树的方法是将我们访问/插入的元素移动到根节点的位置。这种移动通过一系列称为树旋转的操作来执行。特定的旋转模式构成了算法的一个步骤。对于所有的 BST，只有两种可能的树旋转，它们构成了所有平衡算法的基础模块。旋转可以是左旋或右旋。其目的是将左子节点或右子节点放到其父节点的位置，同时保留所有其他子节点的顺序。这些旋转可以通过以下图表来说明，其中 `x` 是父节点，`y` 是将要成为新父节点的目标子节点，而 `A`、`B` 和 `C` 是子树。我们说旋转是围绕 `x -> y` 这条边进行的。

左旋：

```
x          y
/ \        / \
y   C  ->  A   x
/ \            / \
A   B          B   C
```

右旋：

```
x              y
/ \            / \
A   y    ->    x   C
/ \        / \
B   C      A   B
```

正如你所见，左旋和右旋是互补的操作，也就是说，连续执行一次左旋和一次右旋会使树恢复到原始状态。在旋转过程中，内部子树 (`B`) 的父节点从 `y` 变为了 `x`。

以下是旋转的实现：

```
(defstruct (bst-node (:conc-name nil)
                     (:print-object (lambda (node out)
                                      (format out "[~a-~@[~a~]-~@[~a~]]"
                                              (key node)
                                              (lt node)
                                              (rt node)))))
  key
  val  ; 在示例中我们不会用到这个槽位，
       ; 但在实际的用例中，
       ; 没有值的树是没什么用的 ;)
  lt   ; 左子节点
  rt)  ; 右子节点

(defun tree-rotate (node parent grandparent)
  (cond
    ((eql node (lt parent)) (setf (lt parent) (rt node)
                                  (rt node) parent))
    ((eql node (rt parent)) (setf (rt parent) (lt node)
                                  (lt node) parent))
    (t (error "NODE (~A) is not the child of PARENT (~A)"
              node parent)))
  (cond
    ((null grandparent) (return-from tree-rotate node))
    ((eql parent (lt grandparent)) (setf (lt grandparent) node))
    ((eql parent (rt grandparent)) (setf (rt grandparent) node))
    (t (error "PARENT (~A) is not the child of GRANDPARENT (~A)"
              parent grandparent))))
```

你可能已经注意到，我们需要向这个函数传递的不仅是执行旋转所围绕的边上的节点，还需要传递目标的祖父节点，以便将更改链接到树上。如果没有提供 `grandparent`，则认为 `parent` 是根节点，我们需要在旋转之后，单独将持有树引用的变量重新赋值为 `child`。

伸展树将旋转组合成三种可能的操作：

- `zig` 步骤用于在目标节点已经是根节点的直接子节点时，使其成为新的根节点。它通过一次左/右旋转（取决于目标是在根节点的左侧还是右侧）后跟一次赋值来完成。

- `zig-zig` 步骤是两次 zig 步骤的组合，当目标节点及其父节点同为左子节点或右子节点时执行。第一次旋转围绕目标节点及其父节点之间的边进行，第二次旋转围绕目标节点及其在第一次旋转后成为其新父节点的原祖父节点进行。

- 当目标节点及其父节点方向不一致时，执行“之字形”（`zig-zag`）步骤：即一个节点是左子节点而另一个是右子节点，反之亦然。在这种情况下，相应的，首先需要围绕父节点进行一次左旋转，然后围绕其原祖父节点（现已变为目标节点的新父节点）进行一次右旋转，反之亦然。

不过，根据我们实现的树旋转方法，我们不必区分这三个不同的步骤，因为它们可以一次性处理完成，因此 `splay` 操作的实现变得非常简单：

```
(defun splay (node &rest chain)
  (loop :for (parent grandparent) :on chain :do
    (tree-rotate node parent grandparent))
  node)
```

这里及伸展树操作实现的关键点在于，使用从子节点到根节点的反向节点链，这样可以端到端地执行一系列 `splay` 操作，并对树结构进行自定义修改。

从代码中可以清楚地看出，伸展操作所需的最大步数与树的高度相同，因为每次旋转都会将目标元素提升一级。现在，我们来讨论为什么所有伸展树操作都是 `O(log n)`。元素访问需要在树中对该元素进行二分查找，假设树是平衡的，则查找复杂度为 `O(log n)`，然后将其伸展到根节点——同样也是 `O(log n)`。删除操作需要先查找，然后将该元素与其左子树的最右子节点或右子树的最左子节点（直接前驱/后继）交换——使其成为无子节点——然后移除它，最后伸展被移除节点的父节点。而更新操作，最坏情况下是先删除再插入。

以下是基于 `bst-node` 构建，并仅限使用算术比较运算的伸展树实现。所有高级函数，如 `st-search`、`st-insert` 或 `st-delete`，都会返回操作后得到的新树根，调用方代码应使用此新树根替换之前的树根：

```
(defun node-chain (item root &optional chain)
  "返回两个值：与 ITEM 相等的节点或离它最近的节点，以及从根节点到该节点的节点链，基于 ROOT 的伸展树。"
  (if root
      (with-slots (key lt rt) root
        (let ((chain (cons root chain)))
          (cond ((= item key) (values root
                                      chain))
                ((< item key) (node-chain item lt chain))
                (t (node-chain item rt chain)))))
      (values nil
              chain)))

(defun st-search (item root)
  (rtl:with ((node chain (node-chain item root)))
    (when node
      (apply 'splay chain))))

(defun st-insert (item root)
  (assert root nil "Can't insert item into a null tree")
  (rtl:with ((node chain (st-search item root)))
    (unless node
      (let ((parent (first chain)))
        ;; 这里，我们利用 := 表达式的性质：它返回被设置的值
        (push (setf (rtl:? parent (if (> (key parent) item)
                                      'lt
                                      'rt))
                    (make-bst-node :key item))
              chain)))
    (apply 'splay chain)))

(defun idir (dir)
  (case dir
    (rtl:lt 'rt)
    (rtl:rt 'lt)))

(defun closest-child (node)
  (dolist (dir '(lt rt))
    (let ((parent nil)
          (current nil))
      (do ((child (funcall dir node) (funcall (idir dir) child)))
          ((null child) (when current
                          (return-from closest-child
                            (values dir
                                    current
                                    parent))))
        (setf parent current
              current child)))))

(defun st-delete (item root)
  (rtl:with ((node chain (st-search item root))
             (parent (second chain)))
    (if (null node)
        root  ; ITEM was not found
        (rtl:with ((dir child child-parent (closest-child node))
                   (idir (idir dir)))
          (when parent
            (setf (rtl:? parent (if (eql (lt parent) node)
                                    'lt
                                    'rt))
                  child))
          (when child
            (setf (rtl:? child idir) (rtl:? node idir))
            (when child-parent
              (setf (rtl:? child-parent idir) (rtl:? child dir))))
          (if parent
              (apply 'splay (rest chain))
              child)))))
          
(defun st-update (old new root)
  (st-insert new (st-delete old root)))
```

删除操作有些棘手，因为需要处理不同的情况：删除根节点、根节点的直接子节点或其他节点。

现在让我们在 REPL 中测试伸展树的操作（将`pprint-bst`编码为`pprint-tree-dfs`的轻微修改，这作为练习留给读者）：

```
CL-USER> (defparameter *st* (make-bst-node :key 5))
CL-USER> *st*
[5--]
CL-USER> (pprint-bst (setf *st* (st-insert 1 *st*)))

├──.
└── 5
CL-USER> (pprint-bst (setf *st* (st-insert 10 *st*)))

├── 1
│    ├── .
│    └── 5
└── .
CL-USER> (pprint-bst (setf *st* (st-insert 3 *st*)))

├── 1
└── 10
│    ├── .
│    └── 5
CL-USER> (pprint-bst (setf *st* (st-insert 7 *st*)))

├── 3
│    ├── 1
│    └── 5
└── 10
CL-USER> (pprint-bst (setf *st* (st-insert 8 *st*)))

├── 7
│    ├── 3
│    │    ├── 1
│    │    └── 5
│    └── .
└── 10
CL-USER> (pprint-bst (setf *st* (st-insert 2 *st*)))

├── 1
└── 8
│    ├── 7
│    │    ├── 3
│    │    │    ├── .
│    │    │    └── 5
│    │    └── .
│    └── 10
CL-USER> (pprint-bst (setf *st* (st-insert 4 *st*)))

├── 2
│    ├── 1
│    └── 3
└── 8
│    ├── 7
│    │    ├── 5
│    │    └── .
│    └── 10
CL-USER> *st*
[4-[2-[1--]-[3--]]-[8-[7-[5--]-]-[10--]]]
```

如您所见，树在每次插入时都会不断重新排列。

当在树中找到元素并访问它时，也会触发树的重构：

```
CL-USER> (pprint-bst (st-search 5 *st*))

├── 4
│    ├── 2
│    │    ├── 1
│    │    └── 3
│    └── .
└── 8
│    ├── 7
│    └── 10
```

对于伸展树的插入和删除操作，还可以有另一种实现方式：首先，在要添加/删除元素的位置将树分裂成两棵子树，然后再将它们合并。对于插入操作，合并是通过将新元素设为根节点，并将之前分裂出的两棵子树分别链接到它的左、右子节点来完成的。对于删除操作，分裂伸展树需要先将目标元素伸展到根节点，然后将两棵子树分开（移除已成为根节点的目标元素）。合并操作也是`O(log n)`，通过将左子树的最右节点（最大元素）伸展到根来实现，这样它就没有右子节点了。然后可以将右子树链接到这个空位。

尽管对伸展树的常规访问需要伸展我们触碰过的元素，但树的遍历应该在不进行伸展的情况下实现。或者，更确切地说，应该直接使用标准的 DFS/BFS 过程。首先，这种方法可以将操作的复杂度保持在`O(n)`，而不会增加由伸展操作带来的不必要的`log n`倍数。此外，按中序访问所有元素会触发边界情况，并将伸展树转化为一个链表——这正是我们想要避免的情况。

### 复杂度分析

# 伸展树的均摊分析

以上所有考量均基于一个假设，即所有树操作都是 `O(log n)` 的。但我们尚未对此进行证明。事实证明，对于伸展树而言，这并不是一个简单的任务，需要进行**均摊分析**。从根本上说，这种方法会计算所有操作在所有树元素上的平均成本。均摊分析使我们能够放心地使用许多高级数据结构，对于这些结构，虽然无法证明单个操作所需的时间界限，但数据结构在其整个生命周期中的总体性能是符合这些界限的。

均摊分析的主要工具是**势能法**。其核心思想是，对于每个操作，不仅要考虑其直接成本，还要考虑该操作对其他操作所带来的*潜在*成本的变化。对于伸展树，我们可以观察到，只有 `zig-zig` 和 `zig-zag` 步骤对分析是重要的，因为 `zig` 步骤在每个伸展操作中只发生一次，并且最多将树的高度改变 1。此外，`zig-zig` 和 `zig-zag` 具有相同的势能。

严格计算精确的势能需要大量数学证明，我们在此没有篇幅展开，因此仅列出主要结果：

1.  整个伸展树的势能是所有节点秩（`rank`）的总和，其中秩是以该节点为根的子树中元素数量的对数：

```lisp
(defun rank (node)
  (let ((size 0))
    (dotree-dfs (_ node)
      (incf size))
    (log size 2)))
```

2.  单个 `zig-zig`/`zig-zag` 步骤所产生的势能变化可以按以下方式计算：

```lisp
(+ (- (rank grandparent-new) (rank grandparent-old))
   (- (rank parent-new) (rank parent-old))
   (- (rank node-new) (rank node-old)))
```

由于 `(= (rank node-new) (rank grandparent-old))`，它可以简化为：

```lisp
(- (+ (rank grandparent-new) (rank parent-new))
   (+ (rank parent-old) (rank node-old)))
```

这个值不大于：

```lisp
(- (+ (rank grandparent-new) (rank node-new))
   (* 2 (rank node-old)))
```

接着，由于对数函数的凹性，这个值可以简化为：

```lisp
(- (* 3 (- (rank node-new) (rank node-old))) 2)
```

任何步骤的均摊成本都比势能的变化大 2 个操作，因为我们需要执行 2 次树旋转，所以它不会超过：

```lisp
(* 3 (- (rank node-new) (rank node-old)))
```

3.  当对整个伸展操作进行求和时，这个表达式会“ telescoping ”为 `(* 3 (- (rank root) (rank node)))`，即 `O(log n)`。`Telescoping` 指的是，当我们计算所有 `zig-zag`/`zig-zig` 步骤的成本总和时，内部项会相互抵消，只留下边界项。在最坏情况下，秩的差值是 `log n`，因为根的秩是 `(log n 2)`，而任意节点的秩介于该值和 `(log 1 2)`（0）之间。

4.  最后，对于 `m` 次伸展操作，总成本为 `O(m log n + n log n)`，其中 `m log n` 项表示一系列 `m` 次操作的总均摊成本，而 `n log n` 则是其带来的势能变化。

如前所述，上述论述只是对势能法应用的一个粗略审视，跳过了某些重要细节。如果你想了解更多，可以从 [CS Theory StackExchange 上的讨论](https://cstheory.stackexchange.com/questions/22277/splay-tree-potential-function-why-sum-the-logs-of-the-sizes)开始。

总之，与哈希表类似，伸展树操作对具体元素的性能取决于树中所有元素的插入/移除顺序，也就是说，它具有不可预测的（随机的）性质。与其他一些能提供精确性能保证的二叉搜索树变体相比，这是一个劣势。另一个劣势在于，某些情况下，树会不断地被重构，这使得它基本不适合用作持久化数据结构，并且可能也与许多存储选项不兼容。然而，伸展树结构简单，并且在许多情况下，由于其 `LRU`（最近最少使用）特性，可能比其他二叉搜索树更受青睐。

## 红黑树与 AVL 树

另一种与伸展树具有类似复杂度特征、并且总体上采用相似重平衡方法的二叉搜索树是替罪羊树。这两种二叉搜索树都不需要存储关于树当前状态的任何额外信息，这导致了其操作中的随机性。尽管这种随机性在所有树访问中被平滑化了，但在某些使用场景中可能仍然不可接受。

另一种排除随机因素的替代方法是追踪树的状态。追踪可以通过在每个树节点上增加 1 位（如红黑树）或 2 位（即所谓的平衡因子，如 AVL 树）来实现。^(¹¹) 然而，对于包括 `Lisp` 在内的大多数高级语言，我们需要大费周章，甚至执行底层不可移植的 hack，才能确保只为此数据花费 1 或 2 位空间，因为标准的结构体实现即使对于一个比特大小的槽位也会分配整个字。此外，在 `C` 语言中同样如此，由于缓存对齐，结构体的大小也会与内存字边界对齐。因此，总的来说，我们通常并不关心需要追踪的数据是一个位标志还是一个完整的整数计数器。

红黑树的平衡保证是：对于每个节点，左右子树的高度最多相差两倍。这种边界条件发生在较长的路径包含交替的红黑节点，而较短的路径只包含黑节点时。通过满足以下不变量来确保平衡：

1.  每个树节点都被分配一个标签：红色或黑色（基本上是一个 1 位标志：0 或 1）。

2.  根节点应为黑色（0）。

3.  所有叶子节点也都是黑色（0）。叶子节点不保存任何数据。满足此属性的一个良好实现策略是拥有一个常量单例终结节点，所有前驱节点都链接到它：`(defparameter *rb-leaf* (make-rb-node))`。

4.  如果父节点是红色（1），那么它的两个子节点都应该是黑色（0）。由于模拟叶子节点的存在，每个节点恰好有两个子节点。

5.  从给定节点到其任何后代叶子节点的每条路径都应包含相同数量的黑色节点。

因此，为了保持树的平衡状态，当约束条件被违反时，插入/更新/删除操作应该执行重平衡。罗伯特·塞奇威克提出了红黑树的最简版本，称为左倾红黑树。`LLRB` 树维护了一个额外的不变量：所有红色链接（除了在插入和删除期间外）都必须左倾，这使得操作的实现最为简单。下面，我们可以看到插入操作的概要：

```lisp
(defstruct (rb-node (:include bst-node) (:conc-name nil))
  (red nil :type boolean))

(defun rb-insert (item root &optional parent)
  (let ((node (make-rb-node :key item)))
    (when (null root)
      (return-from rb-insert node))
    (when (and (red (lt root))
               (red (rt root)))
      (setf (red root) (not (red root))
            (red (lt root)) nil
            (red (rt root)) nil))
    (cond ((< (key root) value)
           (setf (lt root) (rb-insert node (lt root) root)))
          ((> (key root) value)
           (setf (rt root) (rb-insert node (rt root) root))))
    (when (and (red (rt root))
               (not (red (lt root))))
      (setf (red (lt root)) (red root)
            root (tree-rotate (lt root) root parent)
            (red root) t))
    (when (and (red (lt root))
               (not (red (rt root))))
      (setf (red (rt root)) (red root)
            root (tree-rotate (rt root) root parent)
            (red root) t)))
  root)
```

这段代码更像是一个概要。你可以轻松地在互联网上找到红黑树的完整实现。关键是要理解其操作原理。此外，我们不会详细讨论 `AVL` 树。只需说明它们基于相同的原理，但使用了一组不同的平衡操作即可。

# 二叉搜索树与 B 树

当需要保证最坏情况下的性能时，例如在实时系统中，红黑树和 AVL 树都可以使用。此外，它们也是实现我们稍后将讨论的持久化数据结构的基础。Java 的 `TreeMap` 以及许多语言标准库中的类似数据结构，都是使用这些二叉搜索树（BST）之一实现的。Linux 内核中也同时包含了这两种树的实现，并将其用作各种队列的数据结构。

好了，现在你知道如何平衡一棵二叉树了。:D

## B 树

B 树是二叉搜索树的一种泛化，它允许拥有超过两个子节点。子节点的数量并非无限制，必须在一个预定义的范围内。例如，最简单的 B 树——2-3 树——允许有两个或三个子节点。这类树结合了自平衡树的主要优势（对数级别的访问时间）和数组的优势（局部性），后者能够实现更快的缓存访问或存储检索。这就是 B 树主要用于数据存储系统的原因。总的来说，B 树的实现执行了我们在 `prod-sort` 中看到的相同技巧：当序列变得足够小，能够放入 CPU 的缓存行时，就切换到顺序查找。

B 树的每个内部节点都包含一定数量的键。对于 2-3 树，这个数量是 1 或 2。这些键作为分离值，用于划分子树。例如，如果键是 `x` 和 `y`，那么最左边子树中的所有值都小于 `x`，中间子树中的所有值都介于 `x` 和 `y` 之间，而最右边子树中的所有值都大于 `y`。示例如下：

```
[ 7 . 18 ]
/        |        \
[ 1 . 3 ]    [ 10 . 15 ]    [ 20 . _ ]
```

这棵树有四个节点。每个节点有两个键槽，并且可能有零个（在叶节点的情况下）、两个或三个子节点。它的节点结构可能如下所示：

```lisp
(defstruct 23-node
key1
key2
val1
val2
lt
md
rt)
```

然而，一个更通用的 B 树节点 `bt-node` 可能会包含用于存储键/值和子节点链接的数组：

```lisp
(defstruct bt-node
(keys (make-array *max-keys*))
(vals (make-array *max-keys*))
(children (make-array (1+ *max-keys*))))
```

在 B 树中搜索元素的方式与二叉搜索树非常相似。区别在于，在每个节点中，最多需要进行 `*max-keys*` 次比较，而不是一次。插入操作则更为复杂，因为它可能需要重新排列树中的项目以满足其不变性。插入后，通过拆分一个即将溢出、拥有 `(1+ n)` 个键的节点，使其变成两个包含 `(/ n 2)` 个键的兄弟节点，并将中间值键插入到父节点，从而保持 B 树的平衡。这就是为什么通常 B 树节点中键的数量范围被选择在 `k` 和 `(* 2 k)` 之间。此外，在实践中，`k` 的值会相当大，大约在几十甚至上百的量级。树的深度只有在根节点被拆分时才会增加，从而维持了平衡。类似地，在删除操作后，通过合并或重新分配兄弟节点之间的键，以维持非根节点的最小键数，从而保持 B 树的平衡。合并会减少父节点中的键数，可能迫使父节点与它的兄弟节点进行合并或重新分配键，依此类推。随着元素的添加，树的深度会缓慢增长，但整体深度的增加并不频繁，并且会导致所有叶节点离根节点都远了一步。

特别为存储系统开发，并被用于许多文件系统（如 NTFS 和 ext4）和数据库（如 Oracle 和 SQLite）的 B 树版本是 B+树。B+树可以被看作是每个节点只包含键（而非键值对）的 B 树，并且在底部增加了一个带有链接叶节点的额外层级。B+树的叶节点通过链表相互链接，使得范围查询或（有序地）遍历数据块变得更简单、更高效。这样的特性在 B 树中是无法实现的，因为并非所有键都存在于叶节点中：有些键存储在根节点或中间节点中。

然而，一个专门为 SSD 使用而开发的新型 Linux 文件系统，名为 `btrfs`，它使用的是普通 B 树而非 B+树，因为前者可以实现写时复制，这对于实现高效的快照是必需的。B+树的问题在于其叶节点是相互链接的，因此，如果一个叶节点进行了写时复制，它的兄弟节点和父节点也必须如此，然后是它们的兄弟节点和父节点，依此类推，直到整棵树都被复制。我们可以想起与单向链表相比，双向链表存在的相同情况。因此，`btrfs` 使用了一种没有叶节点链接的修改版 B 树，每个树节点都关联一个 `refcount`，但这个计数存储在一个特设的空闲映射结构中。

总的来说，B 树是二叉搜索树非常自然的延续，因此我们将不再这里花费更多时间。我相信如何整体处理它们应该是清楚的。当然，有很多 B 树变体都有其细微差别，但这些应该在考虑它们所针对的特定问题的语境中进行研究。

## 堆

二叉树的一个变体是二叉堆。堆被用于许多不同的算法中，例如路径查找、编码、最小生成树等。它甚至拥有自己的 `O(log n)` 排序算法——优雅的堆排序。在堆中，每个元素要么是其子树中的最小元素（最小堆），要么是最大元素（最大堆）。它也是一棵完全树，并且最后一层必须从左到右填充。这一不变性使得堆非常适合跟踪元素的优先级。因此，优先队列通常基于堆实现。所以，了解这种特殊数据结构的存在是很有益的。

堆的约束条件允许以一种紧凑高效的方式来表示它——作为一个简单的向量。它的第一个元素是堆的根节点，第二个和第三个是其左右子节点（如果存在），依此类推，通过递归实现。这种排列方式使得我们可以通过基于偏移量的简单公式（其中元素由其索引标识）来访问任何元素的父节点和子节点：

```lisp
(defun hparent (i)
  "Calculate the index of the parent of the heap element with an index I."
  (floor (- i 1) 2))

(defun hrt (i)
  "Calculate the index of the right child of the heap element with an index I."
  (* (+ i 1) 2))

(defun hlt (i)
  "Calculate the index of the left child of the heap element with an index I."
  (- (hrt i) 1))
```

因此，要实现一个堆，我们无需定义自定义的节点结构，而且还能在 `O(1)` 时间内访问任意元素！以下是将任意数组重排成最小堆形式的实用程序（换句话说，我们可以将二叉堆视为数组元素的一种特殊排列）。它通过迭代地将每个元素与其子节点交换，直到它比两个子节点都大，从而将其放置到合适的位置：

```lisp
(defun heapify (vec)
  (let ((mid (floor (length vec) 2)))
    (dotimes (i mid)
      (heap-down vec (- mid i 1))))
  vec)

(defun heap-down (vec beg &optional (end (length vec)))
  (let ((l (hlt beg))
        (r (hrt beg)))
    (when (and (< r end)
               (> (aref vec l)
                  (aref vec r)))
      (setf l r))
    (when (and (< l end)
               (> (aref vec l)
                  (aref vec beg)))
      (rotatef (aref vec beg)
               (aref vec l))
      (heap-down vec l end)))
  vec)
```

以下是反向操作，用于将元素向上冒泡至堆中：

```lisp
(defun heap-up (vec i)
  (when (> (aref vec i)
           (aref vec (hparent i)))
    (rotatef (aref vec i)
             (aref vec (hparent i)))
    (heap-up vec (hparent i)))
  vec)
```

此外，与其他数据结构一样，能够以方便的形式可视化堆的内容，以及检查其不变性，也是至关重要的。这些任务可以通过以下函数来完成：


```
(defun draw-heap (vec)
(format t "~%")
(rtl:with ((size (length vec))
(h (+ 1 (floor (log size 2)))))
(dotimes (i h)
(let ((spaces (make-list (- (expt 2 (- h i)) 1)
:initial-element #\Space)))
(dotimes (j (expt 2 i))
(let ((k (+ (expt 2 i) j -1)))
(when (= k size) (return))
(format t "~{~C~}~2D~{~C~}"
spaces (aref vec k) spaces)))
(format t "~%"))))
(format t "~%")
vec)
(defun check-heap (vec)
(dotimes (i (floor (length vec) 2))
(when (= (hlt i) (length vec)) (return))
(assert (not (> (aref vec (hlt i)) (aref vec i)))
() "左子节点 (~A) 大于位置 ~A 处的父节点 (~A)。"
(aref vec (hlt i)) i (aref vec i))
(when (= (hrt i) (length vec)) (return))
(assert (not (> (aref vec (hrt i)) (aref vec i)))
() "右子节点 (~A) 大于位置 ~A 处的父节点 (~A)。"
(aref vec (hrt i)) i (aref vec i)))
vec)
CL-USER> (check-heap #(10 5 8 2 3 7 1 9))
左子节点 (9) 大于位置 3 处的父节点 (2)。
[Condition of type SIMPLE-ERROR]
CL-USER> (check-heap (draw-heap (heapify #(1 22 10 5 3 7 8 9 7 13))))

13              10
9       3       7       8
5   7   1
#(22 13 10 9 3 7 8 5 7 1)
```

由于堆的规则性质，通过广度优先搜索来绘制它比大多数其他树要简单得多。

与有序树一样，堆元素的插入和删除需要对某些元素进行重新定位：

```
(defun heap-push (node vec)
(vector-push-extend node vec)
(heap-up vec (1- (length vec))))
(defun heap-pop (vec)
(rotatef (aref vec 0) (aref vec (- (length vec) 1)))
;; PROG1 用于返回第一个形式的结果
;; 而非最后一个，就像 PROGN 那样
(prog1 (vector-pop vec)
(heap-down vec 0)))
```

现在，我们可以实现堆排序了。其思路是迭代地、逐个元素地将数组排列成堆的顺序。每次排列将花费`log n`时间，因为我们将元素向下推到一棵完全二叉树中，其高度为`log n`。并且我们需要执行`n`次这样的迭代：

```
(defun heapsort (vec)
(heapify vec)
(dotimes (i (length vec))
(let ((last (- (length vec) i 1)))
(rotatef (aref vec 0)
(aref vec last))
(heap-down vec 0 last)))
vec)
CL-USER> (heapsort #(1 22 10 5 3 7 8 9 7 13))
#(1 3 5 7 7 8 9 10 13 22)
```

排序算法已经那么多了，为什么还要发明另一种呢？这是个完全合理的观点，但堆的优势在于它们能持续将最大/最小元素保持在顶部，这样如果你只需要顶部元素，就无需进行完整排序，甚至无需深入树中。如果我们需要像优先队列那样频繁访问这些元素，这种简化尤其有用。

实际上，堆不一定要是一棵树。除了二叉堆，还有二项堆、斐波那契堆等其他类型的堆，它们甚至可能不一定是树，而是树的集合（**森林**）。在接下来的章节中，我们将在讨论一些算法时更详细地介绍其中一些堆，这些算法因其使用而在性能上产生显著差异。