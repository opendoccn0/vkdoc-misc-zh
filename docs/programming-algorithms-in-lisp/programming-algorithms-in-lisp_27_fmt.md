# 9. 树

![../images/502489_1_En_9_Chapter/502489_1_En_9_Figa_HTML.png](img/502489_1_En_9_Figa_HTML.png)

平衡二叉树是一个臭名昭著的面试问题，它伴随着大量的传闻和争论。说实话，和其他 99% 的程序员一样，我从未需要在某个工作相关的项目中执行这个任务。这不仅仅是因为存在现成的库，而且因为自平衡二叉树实际上很少被用到。但树，总的来说，是无处不在的，即使你可能没有意识到它们的存在。我们处理的源代码，在其生命周期的某个阶段，会被表示成树（这里一个流行的术语是抽象语法树或 `AST`，但编译器处理的抽象变体并非唯一一种）。文件系统的目录结构是树。面向对象的类层次结构也是如此。等等。因此，回到面试问题，树确实是一个很好的领域，因为它们可以涵盖许多基本要点：链表数据结构、递归和复杂度。但有一个更好的任务，我在实践中多次遇到，并在面试过程中相当成功地使用过：广度优先树遍历。我们稍后会谈到这一点。

类似于哈希表可以被看作是更复杂的数组（它们有时甚至被称为“关联数组”），树可以被认为是链表的扩展。尽管从技术上讲，一些特定的树并非作为链表数据结构实现，而是基于数组，但大多数树是链式的。和哈希表一样，一些树也允许通过键高效地访问元素，提供了一种键-值存储的替代实现方案。

基本上，树是一种递归的数据结构，由节点组成。每个节点可以有零个或多个子节点。如果节点没有父节点，则称为树的根节点。树的约束条件是根节点始终是唯一的。图可以被认为是树的一种泛化，它没有这个约束，我们将在单独的章节中讨论它们。用图论的术语来说，树是一个无环的、有向的、单组件的图。有向意味着存在单向的父子关系。无环意味着子节点不能直接或通过某些其他节点与父节点相连（否则，哪个是父节点，哪个是子节点？）。树的递归性质体现在，如果我们提取树中任意一个节点及其所有后代，得到的部分仍然是一棵树。我们可以称其为子树。除了适用于树中所有节点的父子关系，或者说更一般的祖先-后代这种“垂直”关系外，我们还可以谈论水平方向的兄弟关系——即具有相同父节点/祖先的一组节点。

另一个重要的树概念是终端（叶）节点与非终端（分支）节点的区别。叶节点没有任何子节点。在某些树中，数据只存储在叶节点中，分支节点则用于以特定方式组织树的结构。在其他树中，数据无差别地存储在所有节点中。

## 实现变体

如前所述，默认的树实现是一种链式结构。链表可以被视为一种退化的树，其中所有节点只有一个子节点。树节点可以有多个子节点，因此在链式表示中，每个树根或子根都是一系列链表的起点（有时称为“路径”）：
```
树:    a
      / \
     b   c
    / \   \
   d   e   f
路径:
a -> b -> d
a -> b -> e
a -> c -> f
b -> d
b -> e
c -> f
```

因此，一个简单的链式树实现看起来和链表的实现很像：
```
(defstruct (tree-node (:conc-name nil))
  key
  children)  ; 代替链表的 next
CL-USER> (rtl:with ((f (make-tree-node :key "f"))
                    (e (make-tree-node :key "e"))
                    (d (make-tree-node :key "d"))
                    (c (make-tree-node :key "c" :children (list f)))
                    (b (make-tree-node :key "b" :children (list d e))))
           (make-tree-node :key "a"
                           :children (list b c)))
#S(TREE-NODE
   :KEY "a"
   :CHILDREN (#S(TREE-NODE
                  :KEY "b"
                  :CHILDREN (#S(TREE-NODE :KEY "d" :CHILDREN NIL)
                             #S(TREE-NODE :KEY "e" :CHILDREN NIL)))
              #S(TREE-NODE
                  :KEY "c"
                  :CHILDREN (#S(TREE-NODE :KEY "f" :CHILDREN NIL)))))
```

与必须从尾部构建到头部的链表类似，我们必须以相反的顺序填充树：从叶子到根。对于链表，作为一种替代方案，我们可以使用 `push` 并在最后反转结果。但对于树来说，并没有像反转这样的操作。

显然，并非只有链表可以作为保存子节点的数据结构。当子节点的数量固定时（例如在二叉树中），它们可以被定义为单独的槽位：比如 `left` 和 `right`。另一种选择是使用键值对，它允许为树的边分配标签（作为键值对的键），但缺点是顺序未定义（除非我们使用像链表哈希表这样的有序键值对）。我们可能还想为边分配权重或其他属性，在这种情况下，要么需要定义一个额外的集合（比如 `child-weights`），要么定义一个单独的 `edge` 结构体来存储所有这些属性。在后一种情况下，`node` 结构体将包含 `edges` 而不是 `children`。事实上，树也可以表示为这样一个 `edge` 结构体的列表，尽管对于大多数用例来说，这种方法效率相当低。

另一种树的表示方法则是直接利用已有的链表实现，而不是重新实现。让我们考虑下面这个简单的 Lisp 形式：
```
(defun foo (bar)
  "Foo function."
  (baz bar))
```

这是一棵树，其根节点包含符号 `defun` 和四个子节点：

*   终端符号 `foo`

*   包含函数参数的树 `(bar)`

*   终端字符串（文档字符串 "Foo function."）

*   包含要计算的形式的树 `(baz bar)`

默认情况下，在基于列表的树中，第一个元素是头节点，其余的是叶子节点。这种表示法非常紧凑且对人类友好，因此不仅用于源代码。例如，在语言学中，你可以看到成分树的类似表示：
```
(TOP (S (NP (DT This)) (VP (VBZ is) (NP (DT a) (NN test))) (. .)))
;; 如果我们想将上面的形式用作 Lisp 代码，
;; 我们需要用 || 保护符号 ".": (|.| |.|) 代替 (. .)
```

它等价于下面的解析树：
```
         TOP
       /   |         \
      |    VP         |
      |    |   \      |
     NP   |    NP     |
     |    |   /  \    |
     DT  VBZ DT  NN   .
    This  is  a  test  .
```

另一种更特殊的替代方案是当我们只对终端节点感兴趣时。这种情况下，没有显式的根节点，每个列表项都是一个子树。下面的树是等价的：
```
(((a b (c d)) e) (f (g h))

          /       \
        /  \      /  \
      / | \ e    f   /\
     a  b /\         g  h
         c  d
```

所有终端节点位于同一深度并且所有非终端节点都存在的一棵树——一棵完全树——如果子节点数量指定，则可以存储在一个向量中。这是一种非常高效的实现，我们将在讨论堆时简要了解它。

最后，树也可以使用矩阵来表示（只需要一半），尽管效率相当低下。

### 树的遍历

需要注意的是，与其他结构不同，树的基本操作（如树的构建、修改、元素的搜索与检索）会因树的变体不同而有所差异。因此，我们将在描述这些变体时进一步讨论它们。

然而，有一种树特有的操作是所有树的表示方式所共有的：遍历。遍历树意味着按特定顺序迭代其子树或节点。最直接的遍历方式被称为深度优先搜索，或 `DFS`。它是一种从父节点到子节点的递归遍历，当从递归返回后，再转向下一个子节点。针对我们基于 `tree-node` 的树，最简单的 `DFS` 可以用如下方式编码：
```
(defun dfs-node (fn root)
  (funcall fn (key root))
  (dolist (child (children root))
    (dfs-node fn child)))
;; 此处，*tree* 取自之前的示例
CL-USER> (dfs-node 'print *tree*)
"a"
"b"
"d"
"e"
"c"
"f"
```

秉承 Lisp 的精神，我们也可以定义一个便捷宏：

### 树的遍历

以下是一个使用宏的深度优先搜索实现：

```lisp
(defmacro dotree-dfs ((value root) &body body)
(let ((node (gensym)))  ; GENSYM 是一个新符号
; 用于防止 NODE 可能的符号冲突
`(dfs-node (lambda (,node)
(let ((,value (key ,node)))
,@body))
,root)))
```

如果我们想遍历一个用列表表示的树，只需做少量改动：

```lisp
(defun dfs-list (fn tree)
;; 我们需要处理子树（列表）和
;; 叶节点（原子）—— 因此，我们只需将所有内容
;; 转换为列表
(let ((tree (rtl:mklist tree)))
(funcall fn (first tree))
(dolist (child (rest tree))
(dfs-list fn child))))
```

```lisp
CL-USER> (dfs-list 'print '(defun foo (bar)
"Foo function."
(baz bar)))
DEFUN
FOO
BAR
"Foo function."
BAZ
BAR
```

递归在树遍历中非常自然：我们甚至可以说，树是数据结构中实现了的递归。这里的好消息是，极少会遇到递归深度限制的问题，因为大多数树并非无穷无尽，而且决定递归深度的树的高度，其增长速度与树大小的对数成正比，^(10) 这是相当缓慢的增长。

这些简单的 DFS 实现是在向下深入树之前应用函数。这种风格被称为**前序**遍历。还有其他风格：**中序**和**后序**。在后序遍历中，函数调用发生在递归返回之后，即在递归上升阶段：

```lisp
(defun post-dfs (fn node)
(dolist (child (children node))
(post-dfs fn child))
(funcall fn (key node)))
```

```lisp
CL-USER> (post-dfs 'print *tree*)
"d"
"e"
"b"
"f"
"c"
"a"
```

中序遍历仅适用于二叉树：先遍历左侧，然后调用`fn`，再深入到右侧。

另一种遍历方法是广度优先搜索（`BFS`）。它不像 `DFS` 那样自然，因为它逐层遍历树，也就是说，它必须首先收集所有深度相同的节点，然后将它们整合起来。在一般情况下，这种方法并不合理，但确实有一些算法需要这种精确的顺序。

以下是针对我们的`tree-node`实现的 BFS（前序）遍历：

```lisp
(defun bfs (fn nodes)
(let ((next-level (list)))
(dolist (node (rtl:mklist nodes))
(funcall fn (key node))
(dolist (child (children node))
(push child next-level)))
(when next-level
(bfs fn (reverse next-level)))))
```

```lisp
CL-USER> (bfs 'print *tree*)
"a"
"b"
"c"
"d"
"e"
"f"
```

BFS 遍历的一个优点是它可以处理可能无限的树，即它适用于以流式方式逐层处理树。

在面向对象编程中，树遍历通常通过所谓的**访问者模式**来实现。基本上，它和将函数传递给遍历过程是相同的方法，只是包装在额外（且过度）的面相对象机制中。以下是一个 Java 中的访问者模式示例：

```java
interface ITreeVisitor {
List children;
void visit(ITreeNode node);
}
interface ITreeNode {
void accept(ITreeVisitor visitor);
}
interface IFn {
void call(ITreeNode);
}
class TreeNode implements ITreeNode {
public void accept(ITreeVisitor visitor) {
visitor.visit(this);
}
}
class PreOrderTreeVisitor implements ITreeVisitor {
private IFn fn;
public PreOrderTreeVisitor(IFn fn) {
this.fn = fn;
}
public void visit(ITreeNode node) {
fn.call(node);
for (ITreeeNode child : node.children())
child.visit(this);
}
}
```

这个例子的精髓在于`visit`方法的实现，它使用当前节点调用函数，并通过递归应用同一个访问者来遍历其子节点。你可以看到，这和我们之前的`dfs-node`完全相同。

一个有趣的树遍历任务是树打印。树的显示方式有很多种。最简单的是目录风格（类似于 Unix 的`tree`工具使用的风格）：

```
$ tree /etc/acpi
/etc/acpi
├── asus-wireless.sh
├── events
│   ├── asus-keyboard-backlight-down
│   ├── asus-keyboard-backlight-up
│   ├── asus-wireless-off
│   └── asus-wireless-on
└── undock.sh
```

这可以通过 DFS 实现，并且只需要跟踪树中的当前层级：

```lisp
(defun pprint-tree-dfs (node &optional (level 0)
(skip-levels (make-hash-table)))
(when (= 0 level)
(format t "~A~%" (key node)))
(let ((last-index (1- (length (children node)))))
(rtl:doindex (i child (children node))
(let ((last-child-p (= i last-index)))
(dotimes (j level)
(format t "~C    "
(if (rtl:? skip-levels j) #\Space #\│)))
(format t "~C── ~A~%"
(if last-child-p #\└ #\├)
(key child))
(setf (rtl:? skip-levels level) last-child-p)
(pprint-tree-dfs child
(1+ level)
skip-levels))))))
```

```lisp
CL-USER> (pprint-tree-dfs *tree*)
a
├── b
│   ├── d
│   └── e
└── c
└── f
```

`1+` 和 `1-` 是 Lisp 中用于给数字加 1/减 1 的标准快捷方式。`skip-levels`参数用于处理最后一个元素，避免打印多余的│。

更复杂的变体是自上而下的打印：

```lisp
;; 来自 CL-NLP 库的示例
CL-USER> (nlp:pprint-tree
'(TOP (S (NP (NN "This"))
(VP (VBZ "is")
(NP (DT "a")
(JJ "simple")
(NN "test")))
(|.| ".")))
TOP
:
S
.-----------:---------.
:          VP         :
:   .---------.       :
NP   :        NP       :
:   :   .----:-----.  :
NN  VBZ DT   JJ    NN  .
:   :   :    :     :  :
This  is  a simple test .
```

这种风格很可能需要 BFS 以及每个节点跨度的精确计算，以便正确对齐所有内容。实现这样一个函数留给读者作为练习，而且我必须说，这将是一个非常有启发性的练习。