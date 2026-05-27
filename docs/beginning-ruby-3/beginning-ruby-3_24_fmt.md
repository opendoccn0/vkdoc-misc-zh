# 将 YAML 数据写入文件

```ruby
f = File.open(ARGV.first || 'bot_data', "w")
f.puts bot_data.to_yaml
f.close
```

这个简短的程序允许你在 `bot_data` 哈希中定义机器人数据，然后在写入文件之前将 YAML 表示形式显示在屏幕上。文件名通过命令行指定，如果未提供，则默认为 `bot_data`：

```
ruby bot_data_to_yaml.rb
```

```yaml
:presubs:
- - dont
- don't
- - youre
- you're
- - love
- like
:responses:
i like *:
- Why do you like *?
- Wow! I like * too!
:default:
- I don't understand.
- What?
- Huh?
hello:
- How's it going?
- How do you do?
:greeting:
- Hi. I'm [name]. Want to chat?
:farewell:
- Good bye!
```

请注意，由于 YAML 数据是纯文本，你可以直接在文件中编辑它，或者只需调整 `bot_data` 结构并重新运行 `bot_data_to_yaml.rb`。从现在开始，我们假设你已经运行了此脚本，并在当前目录中生成了上述 YAML 文件作为 `bot_data`。

现在你已经有了一个基本的数据文件，你需要构造 `Bot` 类并让它的 `initialize` 方法使用该文件。

## 构造 Bot 类与数据加载器

让我们创建 `bot.rb` 和 `Bot` 类的起始部分：

```ruby
require 'yaml'
require_relative 'wordplay'
class Bot
  attr_reader :name
  def initialize(options)
    @name = options[:name] || "Unnamed Bot"
    begin
      @data = YAML.load(File.read(options[:data_file]))
    rescue
      raise "Can't load bot data"
    end
  end
end
```

`initialize` 方法设置每个新创建的对象，并使用 `options` 哈希填充两个类变量 `@name` 和 `@data`。通过 `attr_reader` 提供对 `@name` 的外部访问。`File.open` 与 `read` 方法一起打开数据文件并读取完整内容，交由 YAML 库处理。`YAML.load` 将 YAML 数据转换为原始的哈希数据结构，并将其赋值给 `@data` 类变量。如果数据文件打开或 YAML 处理失败，则会引发异常，因为机器人没有数据就无法工作。

现在你可以创建 `greeting` 和 `farewell` 方法，这些方法从机器人的数据集中随机显示一条问候和告别消息。这些方法在用户首次开始使用机器人时或机器人客户端即将退出时使用：

```ruby
def greeting
  @data[:responses][:greeting][rand(@data[:responses][:greeting].length)]
end
def farewell
  @data[:responses][:farewell][rand(@data[:responses][:farewell].length)]
end
```

哎！这看起来可不太优雅。你可以通过 `@data[:responses]` 访问问候语（和告别语），但选择随机的短语方式很繁琐。这看起来是个创建 `private` 方法的好机会，该方法可以从选定的响应组中获取随机短语：

```ruby
private
def random_response(key)
  random_index = rand(@data[:responses][key].length)
  @data[:responses][key][random_index].gsub(/\[name\]/, @name)
end
```

这个方法简化了从 `@data` 中特定短语集获取随机短语的流程。`random_response` 的第二行执行替换操作，因此任何包含 `[name]` 的响应都会被替换为机器人的名称。例如，演示问候语之一是 "Hi. I'm [name]. Want to chat?"。但是，如果你创建了机器人对象并指定名称为 "Fred"，那么输出将显示为 "Hi. I'm Fred. Want to chat?"。

注意：请记住，私有方法是无法从类外部调用的方法。由于 `random_response` 仅在类内部需要，因此它是成为私有方法的完美候选。

让我们更新 `greeting` 和 `farewell` 以使用 `random_response`：

```ruby
def greeting
  random_response :greeting
end
def farewell
  random_response :farewell
end
```

将通用功能分离到不同的方法中是不是很棒？与之前混乱的代码相比，这些方法现在看起来简单得多，并且意义一目了然。

注意：这种技术在你拥有“丑陋”或复杂的代码，并且希望将其隐藏在一个可以从任何地方调用的单一方法中时也很实用。将复杂代码隐藏在后台，并让其余代码尽可能保持简单。

## `response_to` 方法

`Bot` 类的核心是 `response_to` 方法。它用于将用户输入传递给机器人并获取机器人的响应。然而，该方法本身应该很简单，每个所需操作只有一行，用于调用执行每个步骤的私有方法。

`response_to` 必须执行以下操作：

1. 接受用户输入。
2. 执行预处理替换，如机器人数据文件中所述。
3. 将输入拆分为句子，并选择关键词最丰富的句子。
4. 搜索与响应短语集键的匹配项。
5. 对用户输入执行代词转换。
6. 随机选择一条匹配的短语（如果无匹配则选择默认短语），并将用户输入替换到结果中。
7. 返回完整的输出短语。

让我们逐一查看每个操作。

### 接受输入并执行替换

首先，你以基本参数的形式接受 `response_to` 方法的输入：

```ruby
def response_to(input)
end
```

然后你继续执行机器人数据文件中 `:presubs` 数组指定的预处理单词和短语替换。你可能还记得，`:presubs` 数组是一个数组的数组，指定了应更改为其他单词或短语的单词和短语。这样做的原因是你可以用一个短语处理多个术语。例如，如果你将所有 "yeah" 实例替换为 "yes"，那么无论用户说的是 "yeah" 还是 "yes"，都会显示相关的短语，即使该短语仅匹配 "yes"。

由于你专注于保持 `response_to` 的简洁性，你将使用单个方法调用：

```ruby
def response_to(input)
  prepared_input = preprocess(input).downcase
end
```

现在你可以将 `preprocess` 实现为私有方法：

```ruby
private
def preprocess(input)
  perform_substitutions input
end
```

然后你可以实现替换方法本身：

```ruby
def perform_substitutions(input)
  @data[:presubs].each { |s| input.gsub!(s[0], s[1]) }
  input
end
```

这段代码循环遍历 `:presubs` 数组中定义的每个替换，并对输入使用 `gsub!`。

此时，你可能会想，为什么需要一连串的方法才能到达 `perform_substitutions` 方法？为什么不直接从 `response_to` 调用它呢？

这里的理由是，你正在尽可能地将逻辑与程序中的其他逻辑分离。这就是大型应用程序的工作方式，因为它使你能够更轻松地扩展它们。例如，如果你将来想执行更多的预处理任务，你可以简单地为其创建方法并从 `preprocess` 调用它们，而无需对 `response_to` 做任何更改。虽然这看起来效率不高，但从长远来看，它实际上产生了易于扩展和阅读的代码。一点冗余是换取高度灵活性的代价。你会在其他 Ruby 程序中看到许多类似的技术，这就是为什么在这里如此强调地演示它。

### 选择最佳句子

在你获得预处理后的输入后，是时候将其拆分为句子并选择最佳的句子了。你可以在 `response_to` 中添加另一行：

```ruby
def response_to(input)
  prepared_input = preprocess(input.downcase)
  sentence = best_sentence(prepared_input)
end
```

然后你可以将 `best_sentence` 实现为私有方法：

```ruby
def best_sentence(input)
  hot_words = @data[:responses].keys.select do |k|
    k.class == String && k =~ /^\w+$/
  end
  WordPlay.best_sentence(input.sentences, hot_words)
end
```

首先，`best_sentence` 从 `:responses` 哈希的键中收集一个单词数组。它查找所有字符串类型的键（你不希望 `:default`、`:greeting` 或 `:farewell` 符号混入其中）并且只包含一个单词。然后你使用这个列表，结合本章前面开发的 `WordPlay.best_sentence` 方法，从用户输入中选择匹配最多“热门”单词的句子（如果有的话）。

你可以根据自己的喜好以任何风格重写此方法。如果你只想选择用户输入中的第一个句子，那很容易：

```ruby
def best_sentence(input)
  input.sentences.first
end
```

或者选择最长的句子呢？

```ruby
def best_sentence(input)
  input.sentences.sort_by { |s| s.length }.last
end
```

同样，通过将选择最佳句子的小逻辑放在单独的方法中，你可以在不干扰大型方法的情况下改变程序的工作方式。

### 寻找匹配短语

现在你已经有了要解析的句子，并且替换已经完成。下一步是找到适合作为所选句子响应的短语，并随机选择一个。

让我们再次扩展 `response_to`：

```ruby
def response_to(input)
  prepared_input = preprocess(input.downcase)
  sentence = best_sentence(prepared_input)
  responses = possible_responses(sentence)
end
```

并实现 `possible_responses`：

```ruby
def possible_responses(sentence)
  responses = []
```