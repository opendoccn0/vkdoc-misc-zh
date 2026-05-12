# 使用 `switch_pronouns` 测试更复杂的句子转换
```ruby
def test_mixed_pronouns
  assert_equal("you gave me life",
    WordPlay.switch_pronouns("i gave you life"))
  assert_equal("i am not what you are",
    WordPlay.switch_pronouns("you are not what i am"))
end
```

## 构建机器人的核心

上一节中，你整合了 `WordPlay` 库，以提供机器人所需的一些功能，例如基本的句子和单词分割。现在，你可以着手充实机器人本身的逻辑了。

你将在一个 `Bot` 类中创建机器人，这样就能创建多个机器人实例，为它们分配不同的名称和数据集，并分别处理它们。这是最清晰的结构，因为它能让你将机器人的逻辑与和机器人交互的逻辑分离开。例如，如果你最终的 `Bot` 类存在于 `bot.rb` 中，那么编写一个允许用户通过键盘与机器人对话的 Ruby 程序可以如此简单：

```ruby
require_relative 'bot'
bot = Bot.new(name: "Botty", data_file: "botty.bot")
puts bot.greeting
while input = gets and input.chomp != 'goodbye'
  puts ">> " + bot.response_to(input)
end
puts bot.farewell
```

在创建 `Bot` 类时，你会将这个精简的客户端程序作为基准。在之前的例子中，你创建了一个 `bot` 对象并传入了一些参数，这让你能够使用机器人的方法，配合键盘输入，使机器人与用户对话。

在某些情况下，先编写你预期最终会实现的、更高级、更抽象的代码示例，然后再编写底层代码来满足它，这是很有用的。这虽然与测试驱动开发不完全相同，但原理相似。你先编写最简单、最抽象的代码，然后逐步深入到细节。

接下来，让我们看看机器人在一次正常会话中期望如何运作，然后开始逐一开发所需的功能。

### 程序的生命周期与组成部分

到目前为止，我们一直专注于用语言描述我们想要做的事情。不过，在图 12-2 中，我们将更直观地看看我们将要开发的机器人与访问它的客户端的整体生命周期。

你的整个应用程序将由四部分组成：

1.  `Bot` 类，位于 `bot.rb` 中，包含所有机器人的逻辑及其子类。
2.  `WordPlay` 库，位于 `wordplay.rb` 中，包含 `WordPlay` 类和 `String` 的扩展。
3.  基本的“客户端”应用程序，用于创建机器人并允许用户与其交互。你将首先创建一个基本的键盘输入客户端，但我们会在本章后面探讨一些替代方案。
4.  一个辅助程序，用于轻松生成机器人的数据文件。

图 12-2 展示了一个示例客户端应用程序及其关联的 `bot` 对象的基本生命周期。客户端程序创建一个机器人实例，然后不断请求用户输入并将其传递给机器人。响应被打印到屏幕上，循环一直持续到用户决定退出。

![../images/340896_4_En_12_Chapter/340896_4_En_12_Fig2_HTML.png](img/340896_4_En_12_Fig2_HTML.png)

*图 12-2 — 展示机器人客户端和机器人对象示例生命周期的基本流程图*

你将开始组装 `Bot` 类，然后了解机器人将如何查找和处理其数据。

### 机器人数据

首先需要关注的问题之一是机器人从哪里获取数据。机器人的数据包括预处理期间要执行的词替换信息，以及机器人可在其响应中使用的无数关键词和短语。

#### 数据结构

你将把机器人的数据保存在一个哈希表中，大致如下：

```ruby
bot_data = {
  :presubs => [
    ["dont", "don't"],
    ["youre", "you're"],
    ["love", "like"]
  ],
  :responses => {
    :default   => [
      "I don't understand.",
      "What?",
      "Huh?"
    ],
    :greeting  => ["Hi. I'm [name]. Want to chat?"],
    :farewell  => ["Good bye!"],
    'hello'    => [
      "How's it going?",
      "How do you do?"
    ],
    'i like *' => [
      "Why do you like *?",
      "Wow! I like * too!"
    ]
  }
}
```

主哈希表有两个父级元素：`:presubs` 和 `:responses`。`:presubs` 元素引用了一个数组的数组，其中包含在机器人形成响应之前要对用户输入进行的替换。在这个例子中，机器人会展开一些缩写，并将所有提及的“love”替换为“like”。查看 `:responses` 时，原因就变得很清楚了。

> **注意：** 上述数据结构故意只放少量内容，以节省空间来进行实用性讨论。到本章结束时，你将拥有一套更完整的数据供机器人使用。这种风格的数据结构在第 3 章中也做过介绍。

`:responses` 引用了另一个哈希表：它包含名称为 `:default`、`:greeting`、`:farewell`、`'hello'` 和 `'i like *'` 的元素。这个哈希表包含了机器人将用作响应的所有不同短语，或者用于创建完整短语的模板。分配给 `:default` 的数组包含一些当机器人无法根据输入确定说什么时要随机使用的短语。那些与 `:greeting` 和 `:farewell` 关联的数组包含通用的问候和告别短语。

更有趣的是与 `'hello'` 和 `'i like *'` 关联的数组。当输入与每个数组的哈希键匹配时，就会使用这些短语。例如，如果用户说“hello computer”，则会匹配 `'hello'`，并从数组中随机选择一个响应。如果用户说“i like computers”，则会匹配 `'i like *'`，并且星号用于将用户输入的剩余部分（在“i like”之后）替换到机器人的输出短语中。如果使用第二个短语，这可能会产生类似“Wow! I like computers too”的输出。

#### 外部存储数据

使用哈希表使数据访问变得容易（而不是依赖例如数据库），并且在选择句子和执行匹配时速度很快。但是，由于你的机器人类需要能够处理多个数据集，因此有必要将每个机器人的数据哈希表存储在一个文件中，该文件可以在启动机器人时选择。

在第 9 章中，你了解了对象持久化的概念，即 Ruby 数据结构可以被“冻结”并存储。你使用的一个库叫做 `PStore`，它以一种人类不可读的二进制格式存储 Ruby 数据结构；另一个库是 `YAML`，它是人类可读的，并以一种特殊格式化的文本文件表示。对于这个项目，你将使用 `YAML`，因为你希望能够动态更改数据文件，以更改机器人将说的内容，并测试新的短语，而无需每次都构建一个全新的文件。

你可以手动创建数据文件，然后让 `Bot` 类加载它们，但为了简化工作，你将创建一个可以为你创建初始数据文件的小程序，就像你在第 9 章中所做的那样。一个理想的名字是 `bot_data_to_yaml.rb`：

```ruby
require 'yaml'

bot_data = {
  :presubs => [
    ["dont", "don't"],
    ["youre", "you're"],
    ["love", "like"]
  ],
  :responses => {
    :default       => [
      "I don't understand.",
      "What?",
      "Huh?"
    ],
    :greeting      => ["Hi. I'm [name]. Want to chat?"],
    :farewell      => ["Good bye!"],
    'hello'        => [
      "How's it going?",
      "How do you do?"
    ],
    'i like *'     => [
      "Why do you like *?",
      "Wow! I like * too!"
    ]
  }
}

# 向用户展示机器人结构的 YAML 数据
puts bot_data.to_yaml
```



