# 完整的程序

你已经掌握了基础完整程序的源代码，但现在是时候将前几节中所有新增的扩展功能添加到 `analyzer.rb` 中，以创建文本分析器的最终版本。

**注意**：请记住，本书的源代码可在 [`www.apress.com`](http://www.apress.com) 的源代码区域获取，因此不必严格从本书中手动输入代码。

开始吧：

```
# analyzer.rb -- 文本分析器
stopwords = %w{the a by on for of are with just but and to the my I has some in}
lines = File.readlines(ARGV[0])
line_count = lines.size
text = lines.join
# 统计单词数、字符数、段落数和句子数
word_count = text.split.length
character_count = text.length
character_count_nospaces = text.gsub(/\s+/, '').length
paragraph_count = text.split(/\n\n/).length
sentence_count = text.split(/\.|\?|!/).length
# 构建文本中非停用词列表，
# 统计数量，并计算非停用词占所有单词的百分比
all_words = text.scan(/\w+/)
good_words = all_words.reject{ |word| stopwords.include?(word) }
good_percentage = ((good_words.length.to_f / all_words.length.to_f) * 100).to_i
# 通过精选一些句子来总结文本
sentences = text.gsub(/\s+/, ' ').strip.split(/\.|\?|!/)
sentences_sorted = sentences.sort_by { |sentence| sentence.length }
one_third = sentences_sorted.length / 3
ideal_sentences = sentences_sorted.slice(one_third, one_third + 1)
ideal_sentences = ideal_sentences.select { |sentence| sentence =~ /is|are/ }
# 向用户返回分析结果
puts "#{line_count} 行"
puts "#{character_count} 个字符"
puts "#{character_count_nospaces} 个字符（不含空格）"
puts "#{word_count} 个单词"
puts "#{sentence_count} 个句子"
puts "#{paragraph_count} 个段落"
puts "每段平均 #{sentence_count / paragraph_count} 个句子"
puts "每句平均 #{word_count / sentence_count} 个单词"
puts "非填充词占比 #{good_percentage}%"
puts "摘要：\n\n" + ideal_sentences.join(". ")
puts "-- 分析结束"
```

**注意**：你是否注意到 `good_words` 这一行不再使用 `select` 而是使用了 `reject`？这是一个让你快速思考的练习：请分析这两个方法的区别，以及为什么在这里用 `reject` 替代了原先的代码。

现在，用《雾都孤儿》文本运行完整的 `analyzer.rb`，输出结果如下：

```
119 行
6289 个字符
5142 个字符（不含空格）
1111 个单词
45 个句子
20 个段落
每段平均 2 个句子
每句平均 24 个单词
非填充词占比 76%
摘要：
' The surgeon leaned over the body, and raised the left hand. Think what it is to be a mother, there's a dear young lamb do. 'The old story,' he said, shaking his head: 'no wedding-ring, I see. What an excellent example of the power of dress, young Oliver Twist was. ' Apparently this consolatory perspective of a mother's prospects failed in producing its due effect. ' The surgeon had been sitting with his face turned towards the fire: giving the palms of his hands a warm and a rub alternately. ' 'You needn't mind sending up to me, if the child cries, nurse,' said the surgeon, putting on his gloves with great deliberation. She had walked some distance, for her shoes were worn to pieces; but where she came from , or where she was going to, nobody knows. ' He put on his hat, and, pausing by the bed-side on his way to the door, added, 'She was a good-looking girl, too; where did she come from
-- 分析结束
```

尝试用你选择的其他文本（也许是某个网页）运行 `analyzer.rb`，看看能否改进它的功能。这款应用程序非常适合运用你在接下来几章中学到的概念进行改进，所以如果你想找一些代码来练习，请记住它。

## 代码注释

你可能注意到源代码中带有 `#` 符号的文本。这些是*注释*，通常用于程序开发中，以惠及原始开发者以及任何可能需要阅读源代码的人。它们对于做笔记尤其有用，可以提醒你为什么采取某个特定操作步骤——这些步骤日后你可能会忘记。

你可以在任何 Ruby 源代码文件中将注释放在单独的行，甚至放在一行代码的末尾。以下是在 Ruby 中进行注释的一些有效示例：

```
puts "2+2 = #{2+2}" # 将 2+2 相加得到 4
### 单独一行上的注释
```

只要注释单独占一行或位于一行的末尾，就没有问题。请大胆添加注释，你的代码将更容易理解，尤其是当你很久以后再次查看时。

## 本章小结

在本章中，你开发了一个完整的、基础的应用程序，实现了一组需求和期望的功能。然后，你通过一些非必需但有用的细节对其进行了扩展。Ruby 使快速开发应用程序变得轻而易举。

本章中开发的应用程序表明，如果你有大量文本需要处理或大量计算需要完成，并且你害怕手动完成这些工作，那么 Ruby 可以为你分担压力。

为了保持简单，我们在应用程序中没有使用任何方法或流程控制。它只是逐步执行一个过程，给出一组结果。这是实用程序的最简单形式。更复杂的程序无疑会涉及流程控制和方法，我们将在接下来的章节中更深入地探讨这些内容。

第 4 章标志着本书第一部分实践编程练习的结束。接下来，在第 5 章中，你将了解 Ruby 的历史、Ruby 开发者社区，以及 Ruby 中某些特性背后的历史原因。你还将学习如何从 Ruby 社区获取帮助并成为其中的一员。代码只是成为优秀程序员旅程的一半！

