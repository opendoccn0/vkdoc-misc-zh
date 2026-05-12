# 同时发送用于支持 HTML 格式的 MIME 标头
`bot_text = %Q{I say: #{bot_text}}`
`puts "Content-type: text/html\n\n"`
`puts html.sub(/\%RESPONSE\%/, bot_text)`

**注意**

你还需要确保上传 `bot.rb`、`wordplay.rb` 以及机器人数据文件。

## 机器人之间的对话

除了让用户与机器人交互之外，你还可以让机器人*彼此*交互！由于只需在机器人实例上调用一个方法即可获得回应，你可以通过几行代码在两个机器人之间来回传输回应：

```ruby
require_relative 'bot'
fred = Bot.new(name: 'Fred', data_file: 'fred.bot')
chris = Bot.new(name: 'Chris', data_file: 'fred.bot')
r = fred.greeting
10.times do
puts "#{fred.name} said: " + r
r = chris.response_to(r)
puts "#{chris.name} said: " + r
r = fred.response_to(r)
end
```

这可能会产生如下对话（由于数据文件中某些多重回应的随机性，对话内容会有所不同）：

```
Fred said: Hi. What would you like to talk about?
Chris said: Why?
Fred said: What?
Chris said: I don't know. Do you?
Fred said: What?
Chris said: Why do you ask?
Fred said: I don't understand.
Chris said: Tell me about something else.
Fred said: Tell me about something else.
Chris said: Tell me about something else.
Fred said: I'm tired of this. Change the subject.
Chris said: What?
Fred said: Why?
Chris said: Tell me about something else.
Fred said: I don't understand.
Chris said: What?
Fred said: Why do you ask?
Chris said: What?
Fred said: Why?
Chris said: Huh?
```

这并非有史以来最精彩的对话，但看着两个冒牌治疗师彼此交流确实很有趣。当然，如果你成功开发出两个能够进行引人入胜对话的机器人，你就走上了人工智能明星之路！

你的机器人数据的关键问题是，默认数据中没有任何可以被其他短语捕捉的关键词，因此两个机器人陷入了互相抛出默认短语的循环之中。这就是为什么如果你想用机器人做任何看起来令人印象深刻的事情，扩展基础数据集是很重要的。

## 总结

在本章中，我们探讨了开发一个简单的聊天机器人，过程中开发了一个库，为该库编写了测试，将机器人的词汇表存储在外部文件中，并研究了通过数据库或将其连接到网站来扩展项目的多种方法。

本章标志着本书第二部分的结束。现在，你应该掌握了足够的 Ruby 知识，可以称得上是一名扎实、但仍需不断学习的 Ruby 开发者。你应该能够理解网上大部分 Ruby 文档，并能够高效地将 Ruby 用于专业或娱乐目的。

本书第三部分将更深入地探讨 Ruby 的库和框架，从 Ruby on Rails 和 Web 到通用网络和库使用。第 16 章介绍了大量不同的 Ruby 库及其使用方法，在你开发自己的程序时，它将特别有用，这样你就不必经常重新发明轮子了！

