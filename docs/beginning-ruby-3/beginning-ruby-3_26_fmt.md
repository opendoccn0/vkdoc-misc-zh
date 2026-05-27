# 将响应块展平为平面数组

`responses.flatten`
`end`
`end`

### `basic_client.rb`

此基础客户端通过键盘接收用户输入，并将机器人的响应打印回屏幕。这是最简单的客户端形式：

```ruby
require_relative 'bot'
bot = Bot.new(name: ARGV[0], data_file: ARGV[1])
puts bot.greeting
while input = $stdin.gets and input.chomp != 'end'
puts '>> ' + bot.response_to(input)
end
puts bot.farewell
```

按如下方式使用该客户端：

```
ruby basic_client.rb
```

**注意**

你可以在本章下一节“扩展机器人”中找到基础网页、机器人间交互和文本文件客户端的代码清单。

## 扩展机器人

将所有机器人功能良好地分离在独立类中并采用多个可协作方法的一个重要好处是，你可以轻松调整和添加功能。在本节中，我们将探讨一些扩展基础机器人功能的方法，使其能处理除键盘之外的其他输入源。

当你开始创建核心`Bot`类时，你看到了一个示例客户端应用程序，它接受键盘输入，将其传递给机器人，并打印响应。这种简单结构展示了将应用程序的不同部分抽象为松散耦合的类，如何使应用程序更易于修改和扩展。你可以利用这种松散耦合来创建与其他形式输入配合使用的客户端。

**注意**

在设计大型应用程序时，牢记不同部分之间松散耦合的实用性非常重要。这样，如果规格或需求随时间变化，无需对任何代码进行重大重写即可达到预期效果。

### 使用文本文件作为对话源

你可以创建一个文本文件，其中包含完整的单向对话，并将其传递给机器人，以测试不同机器人对同一对话的响应。请参考以下示例：

```ruby
require_relative 'bot'
bot = Bot.new(name: ARGV[0], data_file: ARGV[1])
user_lines = File.readlines(ARGV[2])
puts "#{bot.name} says: " + bot.greeting
user_lines.each do |line|
puts "You say: " + line
puts "#{bot.name} says:" + bot.response_to(line)
end
```

该程序将机器人的名称、数据文件名和对话文件名作为命令行参数接收，将用户侧对话读取到数组中，然后遍历数组，依次将每一行传递给机器人。

### 将机器人连接到 Web

许多应用程序的一个常见用途是将其与 Web 连接，以便任何人都能使用。使用第 10 章涵盖的`WEBrick`库，这是一个相当简单的过程：

```ruby
require 'webrick'
require_relative 'bot'

# 响应 HTTP/Web 请求并与机器人交互的类
class BotServlet < WEBrick::HTTPServlet::AbstractServlet

Talk To A Bot
%RESPONSE%

You say:

}
def do_GET(request, response)

# 将请求标记为成功，并设置 MIME 类型以支持 HTML
response.status = 200
response.content_type = "text/html"

# 如果用户提供了文本，则做出响应
if request.query['line'] && request.query['line'].length > 1
bot_text = $bot.response_to(request.query['line'].chomp)
else
bot_text = $bot.greeting
end

# 格式化文本并替换到 HTML 模板中
bot_text = %Q{I say: #{bot_text}}
response.body = @@html.sub(/\%RESPONSE\%/, bot_text)
end
end

# 在本地机器的 1234 端口创建 HTTP 服务器

# 可通过 http://localhost:1234/ 或 http://127.0.0.1:1234/ 访问
server = WEBrick::HTTPServer.new( :Port => 1234 )
$bot = Bot.new(name: "Fred", data_file: "fred.bot")
server.mount "/", BotServlet
trap("INT"){ server.shutdown }
server.start
```

运行此脚本后，你可以通过访问`http://127.0.0.1:1234/`或`http://localhost:1234/`，使用 Web 浏览器与机器人对话。图 12-3 显示了预期的效果示例。

![../images/340896_4_En_12_Chapter/340896_4_En_12_Fig3_HTML.jpg](img/340896_4_En_12_Fig3_HTML.jpg)

**图 12-3** 使用 Web 浏览器访问机器人 Web 客户端

或者，你可以创建一个 CGI 脚本（命名为`bot.cgi`或类似名称），该脚本可用于任何支持 Ruby 语言的网页托管服务提供商：

```ruby
#!/usr/bin/env ruby
require_relative 'bot'
require 'cgi'

# 一个基本的 HTML 模板，创建一个包含表单和文本输入框的简单页面

# 用于用户与机器人对话。它使用一些占位文本（%RESPONSE%）

# 以便稍后轻松替换机器人的响应
html = %q{

Talk To A Bot
%RESPONSE%

You say:

}

# 设置 CGI 环境并使参数易于访问
cgi = CGI.new
params = cgi.params
line = params['line'] && params['line'].first
bot = Bot.new(name: "Fred", data_file: "fred.bot")

# 如果用户提供了文本，则做出响应
if line && line.length > 1
bot_text = bot.response_to(line.chomp)
else
bot_text = bot.greeting
end

# 格式化文本并替换到 HTML 模板中
```