# 查找所有可匹配的模式
`@data[:responses].keys.each` 遍历每个键。`next unless pattern.is_a?(String)` 确保仅处理字符串类型的模式。

对于每个模式，检查给定的句子是否包含匹配项。在检查前移除替换符号（`*`）。将所有响应推入 `responses` 数组。

```ruby
if sentence.match('\b' + pattern.gsub(/\*/, '') + '\b')
  responses << @data[:responses][pattern]
end
```

如果没有任何匹配，则添加默认响应：

```ruby
responses << @data[:responses][:default] if responses.empty?
```

最后，将响应块扁平化为一维数组：

```ruby
responses.flatten
```

`possible_responses` 接受一个句子，然后使用 `:responses` 哈希中的字符串键来检查匹配情况。每当句子与 `:responses` 中的某个键匹配时，相应的各种合适响应会被推送到 `responses` 数组。该数组会被扁平化，以便返回单个一维数组。

如果没有找到特定匹配的响应，则会使用默认响应（位于 `:responses` 的 `:default` 键下）。

## 组合最终回复

现在你已经在 `response_to` 中拥有了所有所需构件，可以组合出最终回复。让我们从 `responses` 中随机选取一个短语：

```ruby
def response_to(input)
  prepared_input = preprocess(input.downcase)
  sentence = best_sentence(prepared_input)
  responses = possible_responses(sentence)
  responses[rand(responses.length)]
end
```

如果不对经过代词转换的句子进行任何替换，那么这个版本的 `response_to` 就是最终版本。然而，你的机器人能够将用户的部分输入用于回复中。一段示例虚拟机器人数据如下所示：

```ruby
'i like *' => [
  "Why do you like *?",
  "Wow! I like * too!"
]
```

当用户说 "I like" 时，此规则匹配。第一个可能的回复——"Why do you like *?"——包含一个星号，你将使用这个星号来替换用户句子中的一部分，并结合之前在 `WordPlay` 中开发的代词转换方法。

例如，用户可能说："I like to talk to you." 如果代词被转换，你会得到 "You like to talk to me." 如果将 "You like" 之后的部分替换到第一个可能的回复中，你将得到 "Why do you like to talk to me?" 这是一个很棒的回复，能促使用户继续输入，并展示了代词转换技术的强大之处。

因此，如果选中的回复包含星号（你在回复短语中用作占位符的字符），你需要将原始句子的相关部分替换到短语中，并对该部分进行代词转换。

以下是 `possible_responses` 的新版本，改动部分以粗体显示：

```ruby
def possible_responses(sentence)
  responses = []

  # 查找所有可匹配的模式
  @data[:responses].keys.each do |pattern|
    next unless pattern.is_a?(String)

    # 对于每个模式，检查给定的句子是否包含匹配项
    # 在检查前移除替换符号（*）
    # 将所有响应推入 responses 数组
    if sentence.match('\b' + pattern.gsub(/\*/, '') + '\b')

      # 如果模式包含替换占位符，则执行替换
      if pattern.include?('*')
        responses << @data[:responses][pattern].collect do |phrase|

          # 首先，移除占位符之前的所有内容，保留其后所有内容
          matching_section = sentence.sub(/^.*#{pattern}\s+/, '')

          # 然后用代词转换后的文本替换占位符
          phrase.sub('*', WordPlay.switch_pronouns(matching_section))
        end
      else
        # 没有占位符？直接将短语添加到数组
        responses << @data[:responses][pattern]
      end
    end
  end

  # 如果没有匹配项，添加默认响应
  responses << @data[:responses][:default] if responses.empty?

  # 将响应块扁平化为一维数组
  responses.flatten
end
```

这个新版本的 `possible_responses` 会检查模式是否包含星号，如果包含，则提取源句子中正确的部分存入 `matching_section`，对该部分进行代词转换，然后将转换后的内容替换到每个相关短语中。

## 与机器人互动

你已经在 `Bot` 类中实现了基本方法，所以在进一步扩展之前，先按原样玩一下。第一步是为机器人准备一组更好的数据，以便你能进行比本章前面展示的虚拟测试数据更有趣的对话。

### Fred：你的机器人的个性

在本节中，你将修改之前创建的 `bot_data_to_yaml.rb` 脚本，为你的第一个机器人生成一个 YAML 文件。它的名字将是 Fred，你将生成一个名为 `fred.bot` 的机器人数据文件。以下是扩展后的 `bot_data_to_yaml.rb`，包含一组更丰富的短语和替换规则：

```ruby
require 'yaml'

bot_data = {
  :presubs => [
    ["dont", "do not"],
    ["don't", "do not"],
    ["youre", "you're"],
    ["love", "like"],
    ["apologize", "are sorry"],
    ["dislike", "hate"],
    ["despise", "hate"],
    ["yeah", "yes"],
    ["mom", "family"]
  ],
  :responses => {
    :default => [
      "I don't understand.",
      "What?",
      "Huh?",
      "Tell me about something else.",
      "I'm tired of this. Change the subject."
    ],
    :greeting => [
      "Hi. I'm [name]. Want to chat?",
      "What's on your mind today?",
      "Hi. What would you like to talk about?"
    ],
    :farewell => ["Good bye!", "Au revoir!"],
    'hello' => [
      "How's it going?",
      "How do you do?",
      "Enough of the pleasantries!"
    ],
    'sorry' => ["There's no need to apologize."],
    'different' => [
      "How is it different?",
      "What has changed?"
    ],
    'everyone *' => ["You think everyone *?"],
    'do not know' => ["Are you always so indecisive?"],
    'yes' => [
      "At least you're positive about something!",
      "Great."
    ],
    'family' => ["Tell me about your family"],
    'you are *' => [
      "What makes you think I am *?",
      "Are you so sure I am *?"
    ],
    'i am *' => [
      "Is it normal for you to be *?",
      "Do you like being *?"
    ],
    'i do not *' => ["Why don't you *?"],
    'what' => ["Why do you ask?", "Why?", "I don't know. Do you?"],
    'no' => [
      "Really?",
      "Fair enough."
    ],
    'why does *' => [
      "I don't know why *",
      "Do you already know the answer?"
    ],
    'why can\'t i *' => ["Do you want to *?"],
    'why can\'t you *' => ["Do you want me to *?"],
    'hates *' => [
      "Why do you think they hate *?"
    ],
    'hate *' => [
      "Why don't you like *?",
      "Why the dislike of *?"
    ],
    'i like *' => [
      "Why do you like *?",
      "Wow! I like * too!"
    ]
  }
}

# 向用户展示机器人结构的 YAML 数据
puts bot_data.to_yaml
```



```ruby
# 将 YAML 数据写入文件
f = File.open(ARGV.first || 'bot_data', "w")
f.puts bot_data.to_yaml
f.close
```

如果你使用 `ruby bot_data_to_yaml.rb fred.bot` 运行此脚本，你将得到一个名为 `fred.bot` 的 `bot` 数据文件，其中包含与基础机器人对话所需的必要数据。

## 首次真实对话

以下是一个基础程序——我们将其称为 `basic_client.rb`——它可以使用 `Bot` 类，从键盘读取输入并将机器人的响应打印到屏幕上：

```ruby
require_relative 'bot'
bot = Bot.new(name: 'Fred', data_file: 'fred.bot')
puts bot.greeting
while input = gets and input.chomp != 'end'
puts '>> ' + bot.response_to(input)
end
puts bot.farewell
```

> **注意：** `bot.rb` 的完整代码将在本章稍后部分提供，因此如果遇到问题，请查看该代码，以防你所实现的代码缺少任何内容。

这与我们在实现 `Bot` 类之前所设想的脚本几乎相同。你使用了该程序规定的方法名，并使其与之适配。（如果你需要参考，`Bot` 类的完整源代码将在下一节中提供。）

事不宜迟，请试运行一下，看看你是否能进行一次对话。以下是一次演示运行：

```
你好。你想聊些什么？
我不知道
>> 你总是这么优柔寡断吗？
是的，通常是这样
>> 很好。
对不起！
>> 没有必要道歉。
那你为什么不能好好跟我说话？
>> 你希望我跟你好说话吗？
是的
>> 至少你对某件事是积极的！
我不知道
>> 你总是这么优柔寡断吗？
我真可怜，为什么我无法做决定？
>> 你想做决定吗？
每个人都想
>> 你觉得每个人都想吗？
```

机器人可以工作！对话可能有点生硬，而且为了让数据集中的某些短语和词汇被用到而略显刻意，但凭借这个基础机制以及进一步扩展的数据集，更复杂的对话是有可能实现的。不幸的是，提供大型数据集超出了本书的范畴。

在下一节中，将介绍基础机器人的最终代码，然后你将看到如何进一步扩展机器人的功能。

## 主要机器人代码清单

本节提供 `Bot` 类（`bot.rb`）的完整源代码，其中包含 RDoc 可以使用的额外文档。同时还包括一个基础机器人客户端的源代码，你可以使用该客户端通过命令行键盘与机器人进行一对一对话。

> **注意：** 你还需要我们之前编写的 `WordPlay` 类。

由于这段代码带有注释，与本章到目前为止的示例不同，我建议你至少通读以下代码，以了解整个程序作为一组部件是如何运行的。

> **注意：** 你也可以在 [`www.apress.com/`](http://www.apress.com/) 的源代码/下载区域找到这些可供下载的代码清单。

### `bot.rb`

以下是主要 `Bot` 类的源代码：

```ruby
require 'yaml'
require_relative 'wordplay'

# 一个基础聊天机器人的实现
class Bot
attr_reader :name

# 初始化机器人对象，加载外部 YAML 数据
# 文件并设置机器人名称。如果
# 数据加载过程失败，则抛出异常。
def initialize(options)
@name = options[:name] || "无名机器人"
begin
@data = YAML.load(File.open(options[:data_file]).read)
rescue
raise "无法加载机器人数据"
end
end

# 返回机器人数据文件中指定的随机问候语
def greeting
random_response(:greeting)
end

# 返回机器人数据文件中指定的随机告别语
def farewell
random_response(:farewell)
end

# 响应用户输入的文本
def response_to(input)
prepared_input = preprocess(input.downcase)
sentence = best_sentence(prepared_input)
reversed_sentence = WordPlay.switch_pronouns(sentence)
responses = possible_responses(sentence)
responses[rand(responses.length)]
end
private

# 从 :responses 哈希中随机选择一条响应短语
# 并将元数据替换到短语中
def random_response(key)
random_index = rand(@data[:responses][key].length)
@data[:responses][key][random_index].gsub(/\[name\]/, @name)
end

# 对输入到机器人的所有内容执行预处理任务
def preprocess(input)
perform_substitutions(input)
end

# 根据机器人的 :presubs 数据，对提供的输入进行
# 单词和短语的替换
def perform_substitutions(input)
@data[:presubs].each { |s| input.gsub!(s[0], s[1]) }
input
end

# 使用 :responses 中的单字键，我们搜索
# 使用最多这些单字的句子，因为它很可能是需要解析的
# '最佳'句子
def best_sentence(input)
hot_words = @data[:responses].keys.select do |k|
k.class == String && k =~ /^\w+$/
end
WordPlay.best_sentence(input.sentences, hot_words)
end

# 使用提供的句子，遍历机器人的 :responses
# 数据集，收集所有可能用作响应的短语
def possible_responses(sentence)
responses = []

# 查找所有要尝试匹配的模式
@data[:responses].keys.each do |pattern|
next unless pattern.is_a?(String)

# 对于每个模式，检查提供的句子是否包含
# 匹配项。在检查之前移除替换符号 (*)。
# 将所有响应推入 responses 数组。
if sentence.match('\b' + pattern.gsub(/\*/, '') + '\b')

# 如果模式包含替换占位符，
# 执行替换
if pattern.include?('*')
responses << @data[:responses][pattern].collect do |phrase|

# 首先，擦除占位符之前的所有内容，
# 只保留其后部分
matching_section = sentence.sub(/^.*#{pattern}\s+/, '')

# 然后，替换占位符之后的文本，并
# 交换代词
phrase.sub('*', WordPlay.switch_pronouns(matching_section))
end
else

# 没有占位符？直接将短语添加到数组
responses << @data[:responses][pattern]
end
end
end

# 如果没有匹配项，则添加默认响应
responses << @data[:responses][:default] if responses.empty?
```



