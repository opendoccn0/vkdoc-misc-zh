# 采样

既然我们已经在这本书中多次提及采样，我认为现在正适合介绍几个简单的采样技巧，它们可能会在许多不同问题中派上用场。

## 有放回与无放回采样

SGD 中使用的采样是最简单的随机选择形式，其执行方式是从集合中随机选取一个元素，并重复指定次数。这种采样称为“有放回”采样。原因在于，选取一个元素后，它并不会从集合中移除（即可以视为被一个相同的元素“替换”），因此可以被再次选中。这种方法是最容易实现和理解的。此外还有一种“无放回”版本，在选取元素后会将其从集合中移除。这确保了每个元素只能被选中一次，但也会导致后续迭代中选取元素的概率发生变化。

以下是这些采样方法的抽象实现（因为我们没有指定集合的表示形式及相关 `size`、`remove-item` 和 `empty?` 过程）：

```
(defun sample (n set &key (with-replacement t))
  (loop :repeat n
        :for i := (random (size set))
        :collect (rtl:? set i)
        :unless with-replacement :do
          (remove-item set i)
          (when (empty? set) (loop-finish))))
```

## 基于分布的采样

这种最简单的方法从均匀概率分布中采样，即假设集合中的每个元素被选中的概率相等。在许多任务中，这些概率需要有所不同。对于这种情况，需要一种更通用的采样实现：

```
(defun sample-from-dist (n dist)
  ;; 这里，DIST 是一个哈希表，键为元素
  ;; 值为它们的概率
  (let ((scale (reduce '+ (rtl:vals dist))))
    (loop :repeat n :collect
      (let ((r (* scale (random 1.0)))
            (acc 0))
        (rtl:dotable (k v dist)
          (incf acc v)
          (when (>= acc r)
            (return k)))))))

CL-USER> (sample-from-dist 10 #h(:foo 2 :quux 1 :baz 10))
(:BAZ :BAZ :BAZ :QUUX :BAZ :BAZ :BAZ :BAZ :BAZ :FOO)
```

我很惊讶自己需要反复讲述这个简单的采样技巧。在这种方法中，所有元素被放置在一个 `[0, 1)` 区间上，占用的部分与其在概率分布中的权重成正比（在上面的分布中，`:baz` 将占据 80% 的权重）。然后我们在该区间内随机取一个点，并判断它落在哪个部分。

## 蓄水池采样

我想在此展示的最后一个采样方法——在编程面试中相当流行——是蓄水池采样。它处理的是来自无限集合的均匀采样。那么，如何表示一个无限集合呢？出于实际目的，可以将其视为一个数据流。因此，元素会按顺序从该流中读取，我们需要决定哪些要收集，哪些要跳过。这通过以下过程实现：

```
(defun reservoir-sample (n stream)
  (let ((rez (make-array n :initial-element nil)))  ; 蓄水池
    (handler-case
      (loop :for item := (read stream)
            :for i :from 0
            :for r := (random (1+ i))
            :do (cond
                  ;; 用前 N 个元素填充蓄水池
                  ((< i n) (setf (aref rez i) item))
                  ;; 否则，以递减的概率替换元素
                  ((< r n) (setf (aref rez r) item)))
            :finally (return rez))
      (end-of-file () rez))))

CL-USER> (with-input-from-string (in "foo foo foo foo bar bar baz")
           (reservoir-sample 3 in))
#(BAR BAZ FOO)

CL-USER> (with-input-from-string (in "foo foo foo foo bar bar baz")
           (reservoir-sample 3 in))
#(FOO FOO FOO)

CL-USER> (with-input-from-string (in "foo foo foo foo bar bar baz")
           (reservoir-sample 3 in))
#(BAZ FOO FOO)

CL-USER> (with-input-from-string (in (format nil "~{~A ~}"
                                         (loop :for i :from 0 :to 100
                                               :collect i)))
           (reservoir-sample 10 in))
#(30 42 66 68 76 5 22 39 51 24)  ; 注意 5 仍然停留在它最初被放置的位置
```