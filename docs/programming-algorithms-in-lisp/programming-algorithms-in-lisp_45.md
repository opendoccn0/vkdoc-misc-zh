# 排版后的内容

## 基本 TSP 解决方案

让我们编写基本 TSP 解决方案的代码。像往常一样，我们必须选择合适的图表示。从某种角度来看，我们处理的是一个完全连通图，因此任何表示都可以工作，而矩阵表示将是最方便的。然而，存储一个`n²`大小的数组并不是最佳选择，尤其是对于较大的`n`。一种更好的“分布式”表示在这里可能会很有用。不过，对于 TSP 图，一个更好的方法是对我们常用的优化技巧做相反处理：用计算换存储空间。当图是完全连通时，通常存在某种底层的度量空间包含所有顶点。一个常见的例子是欧几里得空间，其中每个顶点都有一个坐标（例如，纬度和经度）。无论使用哪种表示顶点位置的方法，关键要求是在任何时刻都能（快速地）计算度量。在这种条件下，我们根本不需要存储边。因此，我们的图将只是一个顶点列表。

### 示例：美国州首府

我们使用美国州首府的示例。每个顶点将表示为一对浮点数（`lat`和`lon`）。我们可以从维基百科关于[美国首府](https://en.wikipedia.org/w/index.php%253Ftitle%253DList_of_state_and_territorial_capitols_in_the_United_States%2526action%253Dedit%2526section%253D1)的文章中检索原始数据，并使用以下代码片段提取所需的值，^((22)) 其中做了一些简化：

```commonlisp
(defstruct city
  name lat lon)

(defparameter *wp-link* 
  "https://en.wikipedia.org/w/index.php?title=List_of_state_and_territorial_capitols_in_the_United_States&action=edit&section=1")

(defparameter *cs*
  (rtl:with ((raw (drakma:http-request *wp-link*))
             (coords-regex (ppcre:create-scanner
                            "\\{\\{coord\\|(\\d+)\\|(\\d+)\\|([.\\d]+)\\|.\\|(\\d+)\\|(\\d+)\\|([.\\d]+)\\|.\\|type"))
             (capitals (list)))
    (flet ((dms->rad (vec off)
             (* (/ pi 180)
                (+     (aref vec (+ off 0))
                       (/ (aref vec (+ off 1)) 60)
                       (/ (aref vec (+ off 2)) 3600)))))
      (dolist (line (rtl:split
                      #\Newline
                      (rtl:slice raw
                                 (search "{| class=\"wikitable sortable\""
                                         raw)
                                 (search ""
                                         raw))))
        (when (and (rtl:starts-with "|" line)
                   (search "{{coord" line))
          (rtl:with ((_ coords (ppcre:scan-to-strings coords-regex line))
                     (coords (rtl:map* 'read-from-string coords)))
            (push (make-city
                    :name (slice line (position-if 'alpha-char-p line)
                                 (position-if (lambda (ch)
                                                (member ch '(#\] #\|)))
                                              line :start 1))
                    :lat (dms->rad coords 0)
                    :lon (dms->rad coords 3))
                  capitals)))))
    (coerce capitals 'vector)))
```

```commonlisp
CL-USER> (length *cs*)
```

### 定义度量

我们还需要定义度量。不过，在地球上计算距离并不像在平面上那么简单。通常，作为第一次近似，使用`haversine`公式，该公式提供表面上“直线”最短距离的估计（忽略地形）：

```commonlisp
(defun earth-dist (c1 c2)
  (rtl:with ((lat1 (city-lat c1))
             (lat2 (city-lat c2))
             (a (+ (expt (sin (/ (- lat2 lat1) 2))
                        2)
                   (* (cos lat1)
                      (cos lat2)
                      (expt (sin (/ (- (city-lon c2) (city-lon c1)) 2))
                           2)))))
    (* 1.2742e7  ; 地球直径
       (atan (sqrt a) (sqrt (- 1 a))))))
```

### 计算路径长度

有了度量之后，让我们定义计算整个路径长度的函数，并将其用于若干随机路径（我们将使用`RUTILS`函数`shuffle`来生成随机路径）：

```commonlisp
(defun path-length (path)
  (let ((rez (earth-dist (aref path 0) (aref path -1))))
    (dotimes (i (1- (length path)))
      (incf rez (earth-dist (aref path i) (aref path (1+ i)))))
    rez))
```

```commonlisp
CL-USER> (path-length *cs*)
9.451802301259182d7
CL-USER> (path-length (rtl:shuffle *cs*))
9.964776273250546d7
CL-USER> (path-length (rtl:shuffle *cs*))
1.009761841183094d8
```

我们可以看到，平均路径长度大约为 10000 公里。然而，我们不知道最短或最长的路径是什么，要可靠地找出它们，需要评估`50!`条路径……尽管我们接受了在当前技术下不可能做到这一事实，但还不是放弃的时候。是的，我们可能无法找到绝对最佳路径，但至少可以尝试改进随机路径。之前的三个计算结果已经有 5%的差异。所以，如果运气好，也许我们纯粹靠随机就能找到更好的路径。让我们使用常用的`argmin`模式尝试一千条路径：

```commonlisp
(defun random-search (path n)
  (let ((min (path-length path))
        (arg path))
    (loop :repeat n :do
      (rtl:with ((path (rtl:shuffle path))
                 (len (path-length path)))
        (when (< len min)
          (setf min len
                arg path))))
    (values arg min)))
```

```commonlisp
CL-USER> (setf *print-length* 2)
2
```

```commonlisp
CL-USER> (random-search *cs* 1000)
(#S(CITY :NAME "Atlanta" :LAT 0.5890359059538811d0 ...)
 #S(CITY :NAME "Montpelier, Vermont" :LAT 0.772521512027179d0 ...) ...)
7.756170773802838d7
```

好了，我们获得了大约 20%的改进。那么，尝试 1,000,000 种组合呢？

```commonlisp
CL-USER> (time (random-search *cs* 1000000))
Evaluation took:
  31.338 seconds of real time
...
(#S(CITY :NAME "Boise, Idaho" :LAT 0.7612723873453388d0 ...)
 #S(CITY :NAME "Helena, Montana" :LAT 0.813073800024579d0 ...) ...)
6.746660953705506d7
```

很好，又改进了 15%。我们应该继续增加样本量吗？也许，经过一天的计算，我们能够再将路径长度缩短 20-30%。这已经是很大的进步了。当然，我们也可以并行化算法或使用超级计算机来分析更多变体。但应该有比简单暴力更聪明的方法，对吧？



