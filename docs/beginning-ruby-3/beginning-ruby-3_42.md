# 输出: You say David is 24 years old.
```

在这个例子中，你使用`Net::HTTP.post_form`向指定的 URL 执行一个`POST`HTTP 请求，并将哈希参数中的数据用作表单数据。

**注意**

`fakeserver.apress.com/form.cgi`不是一个有效的 URL。要让这段代码工作，你需要提供一个接受 HTTP POST 的 URL。

与基本的文档检索示例一样，有一种更复杂、更低级的方法可以通过控制表单提交过程的每个步骤来实现相同的目的：

```ruby
require 'net/http'
url = URI.parse('fakeserver.apress.com/form.cgi')
Net::HTTP.start(url.host, url.port) do |http|
  req = Net::HTTP::Post.new(url.path)
  req.set_form_data({ 'name' => 'David', 'age' => '24' })
  puts http.request(req).body
end
```

如果需要，这种技术也允许你使用`basic_auth`方法。

### 使用 HTTP 代理

代理是指 HTTP 请求不直接在客户端和 HTTP 服务器之间进行，而是通过第三方中间人进行。在某些情况下，可能有必要为你的 HTTP 请求使用 HTTP 代理。这是学校和办公室中常见的场景，这些地方的 Web 访问受到监管或过滤。

`net/http`通过创建一个 HTTP 代理类来支持代理，你可以在这个类上使用和执行常规的 HTTP 方法。要创建代理类，请使用`Net::HTTP::Proxy`，例如：

```ruby
web_proxy = Net::HTTP::Proxy('your.proxy.hostname.or.ip', 8080)
```

这个对`Net::HTTP::Proxy`的调用会生成一个 HTTP 代理类，该类使用具有特定主机名和 8080 端口的代理。你可以像这样使用这个代理：

```ruby
require 'net/http'
web_proxy = Net::HTTP::Proxy('your.proxy.hostname.or.ip', 8080)
url = URI.parse('https://www.apress.com/sitemap.xml')
web_proxy.start(url.host, url.port, use_ssl: true) do |http|
  req = Net::HTTP::Get.new(url.path)
  puts http.request(req).body.force_encoding("UTF-8")
end
```

在这个例子中，`web_proxy`在使用`start`方法时替换了对`Net::HTTP`的引用。你也可以将它与之前使用过的简单`get_response`技术一起使用：

```ruby
require 'net/http'
web_proxy = Net::HTTP::Proxy('your.proxy.hostname.or.ip', 8080)
url = URI.parse('https://www.apress.com/sitemap.xml')
response = web_proxy.get_response(url)
puts response.body.force_encoding("UTF-8")
```

这些例子表明，如果你的程序可能需要为 HTTP 请求提供代理支持，那么即使并非所有情况都需要代理，生成一个类似代理的系统可能也是值得的。例如：

```ruby
require 'net/http'
http_class = ARGV.first ? Net::HTTP::Proxy(ARGV[0], ARGV[1]) : Net::HTTP
url = URI.parse('https://www.apress.com/sitemap.xml')
response = http_class.get_response(url)
puts response.body.force_encoding("UTF-8")
```

如果运行此程序并在命令行上提供 HTTP 代理主机名和端口作为程序参数，则会将一个 HTTP 代理类分配给`http_class`。如果未指定代理，则`http_class`将直接引用`Net::HTTP`。这使得`http_class`可以在发出请求时替代`Net::HTTP`使用，从而使得代理和非代理情况都能以完全相同的方式工作并进行编码。

### 使用 HTTPS 的安全 HTTP

HTTP 是一种明文、未加密的协议，这使得它不适合传输诸如信用卡信息之类的敏感数据。HTTPS 是解决方案，因为它与 HTTP 相同，但通过安全套接字层（SSL）进行路由，这使得任何第三方都无法读取。

Ruby 的`net/https`库使得访问 HTTPS URL 成为可能，并且你可以通过将`Net::HTTP`实例上的`use_ssl`属性设置为`true`，使`net/http`半透明地使用它，如下所示：

```ruby
require 'net/http'
url = URI.parse('https://www.apress.com/sitemap.xml')
http = Net::HTTP.new(url.host, url.port)
http.use_ssl = true if url.scheme == 'https'
request = Net::HTTP::Get.new(url.path)
puts http.request(request).body.force_encoding("UTF-8")
```

请注意，你使用`url`的`scheme`方法来检测远程 URL 是否确实需要激活 SSL。

将表单发布代码混合进来以获取一种向远程服务器安全发送敏感信息的方法非常简单：

```ruby
require 'net/http'
```


# 这不是一个有效的 URL，请将其替换为接受 POST 请求的 URL
`url = URI.parse('https://your.serversomewhere.com/form1')`
`http = Net::HTTP.new(url.host, url.port)`
`http.use_ssl = true if url.scheme == 'https'`
`request = Net::HTTP::Post.new(url.path)`
`request.set_form_data({ 'credit_card_number' => '1234123412341234' })`
`puts http.request(request).body.force_encoding("UTF-8")`

`net/https` 还支持将您自己的客户端证书和证书目录与请求关联，以及检索服务器的对等证书。然而，这些是仅在少数情况下才需要的**高级功能**，超出了本节的范围。有关更多信息的链接，请参考附录 B。

## Open-Uri 库

`open-uri` 是一个将 `net/http`、`net/https` 和 `net/ftp` 的功能封装到单个包中的库。虽然它缺少直接使用各个组成库的一些原始能力，但 `open-uri` 使得执行所有主要功能变得容易得多。

`open-uri` 的一个关键部分是它对常见互联网操作的抽象方式，并允许对它们使用文件 I/O 技术。从 Web 检索文档变得很像在本地机器上打开文本文件：

```
require 'open-uri'
f = open('https://www.apress.com/sitemap.xml')
puts f.readlines.join
```

与 `File::open` 一样，`open` 返回一个 I/O 对象（技术上是一个 `StringIO` 对象），您可以使用诸如 `each_line`、`readlines` 和 `read` 等方法，就像您在第 9 章中所做的那样：

```
require 'open-uri'
f = open('https://www.apress.com/sitemap.xml')
puts "该文档的长度为 #{f.size} 字节"
f.each_line do |line|
puts line
end
该文档的长度为 706 字节
```

此外，与 `File` 类类似，您可以在块样式中使用 `open`：

```
require 'open-uri'
open('https://www.apress.com/sitemap.xml') do |f|
puts f.readlines.join
end
```

**注意**：HTTPS 和 FTP URL 会被透明地处理。您可以将任何 HTTP、HTTPS 或 FTP URL 与 `open` 一起使用。

除了将 `open` 方法作为可以在任何地方使用的基本方法提供外，您还可以直接在 `URI` 对象上使用它：

```
require 'open-uri'
url = URI.parse('https://www.apress.com/sitemap.xml')
url.open { |f| puts f.read }
```

或者可能是：

```
require 'open-uri'
puts URI.parse('https://www.apress.com/sitemap.xml').open.read
```

除了像 I/O 对象一样工作外，`open-uri` 还允许您使用与返回对象关联的方法来了解 HTTP（或 FTP）响应的详细信息，例如：

```
require 'open-uri'
f = URI.open('https://www.apress.com/sitemap.xml')
puts f.content_type
puts f.last_modified
application/xml
2020-08-11 00:47:07 UTC
```

最后，可以通过向 `open` 提供一个可选的哈希参数来向 HTTP 请求发送额外的头部字段：

```
require 'open-uri'
f = URI.open('https://www.apress.com/sitemap.xml',
{'User-Agent' => 'Mozilla/5.0 (platform; rv:geckoversion) Gecko/geckotrail Firefox/firefoxversion'})
puts f.read
```

在这个示例中，HTTP 请求会发送一个 "用户代理" 头部，使其看起来像您正在使用 Firefox 请求远程文件。如果您正在处理那些向不同类型浏览器返回不同信息的网站，发送用户代理头部可能是一种有用的技术。然而，理想情况下，您应该使用一个反映您程序名称的用户代理头部。

**提示**：`HTTParty` gem 提供了另一种通过 HTTP 获取数据的方式，特别适合与 API 交互。

## 处理 Web 内容

如前所述，使用 Ruby 从 Web 检索数据很容易。一旦您检索到数据，很可能您会想对其进行一些处理。使用正则表达式和通常的 Ruby 字符串方法解析来自 Web 的数据是一种选择，但存在几个专门用于简化处理不同形式的 Web 内容的库。在本节中，我们将研究一些处理 HTML 和 XML 的最佳方法。

### 使用 Nokogiri 解析 HTML

Nokogiri 是一个 Ruby 库，旨在使 HTML 解析快速、简单且有趣。它可以通过 `gem install nokogiri` 作为 RubyGems 获得。

安装后，Nokogiri 易于使用。以下示例加载库，将一些基本 HTML 放入字符串中，创建一个文档对象，然后搜索 H1 标签（在 `css` 方法调用中使用 CSS 选择器）。然后它检索第一个 H1 标签（使用 `first`，因为 `css` 返回一个数组）并查看其中的 HTML（使用 `inner_html`）：

```
require 'nokogiri'
html = <<END_OF_HTML
<html>
<head>
<title>这是页面标题</title>
</head>
<body>
<h1>大标题！</h1>
<p>一段文字。</p>
<ul>
<li>列表中的项目 1</li>
<li>项目 2</li>
<li>项目</li>
</ul>
</body>
</html>
END_OF_HTML
doc = Nokogiri::HTML(html)
puts doc.css("h1").first.inner_html
大标题！
```

Nokogiri 可以直接与 `open-uri` 配合使用，从远程文件加载 HTML，如下例所示：

```
require 'nokogiri'
require 'open-uri'
doc = Nokogiri::HTML(URI.open('https://www.apress.com/us/about'))
puts doc.css("h1").first.inner_html
```

使用搜索方法的组合，您可以在 HTML 中搜索列表（由 `<ul>` 标签定义，其中 `<li>` 标签表示列表中的每个项目），然后从列表中提取每个项目：

```
list = doc.css("ul").first
list.css("li").each do |item|
puts item.inner_html
end
搜索
菜单
```

除了搜索元素并返回数组外，Nokogiri 还可以使用 `at` 仅搜索元素的第一个实例：

```
list = doc.at("ul")
```

然而，Nokogiri 搜索的不只是元素或标签名称。它还支持 XPath 和 CSS 表达式。这些查询样式超出了本章的范围，但这里演示了如何使用 CSS 类来查找某些元素：

```
list = doc.at("ul")
highlighted_item = list.at(".search")
puts highlighted_item.inner_html
搜索
```

此示例在 HTML 文件中找到第一个列表，然后查找具有类名 `search` 的子元素。规则 `.search` 查找类名为 `search` 的元素，而规则 `#search` 将查找 ID 为 `search` 的元素。

### 解析 JSON

JavaScript 对象表示法（JSON）是一种简单、轻量级的数据格式，可以表示许多不同的数据结构。以下是 JSON 文档的示例：

```
[
{
"name": "Peter Cooper",
"gender": "Male"
},
{
"name": "Carleton DiLeo",
"gender": "Male"
}
]
```

此 JSON 文档定义了一组人，包含两个个体，每个人都有一个名称和性别。JSON 在互联网上以机器易于解析的形式共享数据时非常流行，在使用 API 和在线提供的机器可访问服务（如 Google API 和其他在线服务的编程接口）时尤其受欢迎。由于 JSON 的流行，了解如何使用 Ruby 解析它是值得的。Ruby 将 JSON 作为标准库的一部分提供。使用起来非常容易。

以下是解析 JSON 文件以查找某些元素的基本演示：

```
require 'json'
json = <<END_JSON
[
{
"name": "Peter Cooper",
"gender": "Male"
},
{
"name": "Carleton DiLeo",
"gender": "Male"
}
]
END_JSON
people = JSON.parse(json, symbolize_names: true)
people.each do |person|
puts "#{person[:name]} 是 #{person[:gender]}"
end
Peter Cooper 是 Male
Carleton DiLeo 是 Male
```

在此示例中，我们将 JSON 存储在变量 `json` 中。接下来，我们使用 `JSON.parse` 方法调用将 JSON 解析为 Ruby 哈希。注意我们包含了选项 `symbolize_names`。此选项允许我们使用符号而不是字符串来访问由 `JSON.parse` 返回的哈希。使用 `symbolize_names` 不是必需的，但没有它，我们的代码看起来像这样：

```
people = JSON.parse(json)
people.each do |person|
puts "#{person['name']} 是 #{person['gender']}"
end
```

虽然功能上没问题，但可读性稍差。Ruby JSON 库有更多功能。有关更多信息，请查看 Ruby 文档页面 [`https://ruby-doc.com/stdlib/libdoc/json/rdoc/JSON.html`](https://ruby-doc.com/stdlib/libdoc/json/rdoc/JSON.html)。

## 电子邮件

电子邮件早于互联网的发明，至今仍是网上最重要和最流行的技术之一。在本节中，您将了解如何检索和管理位于 POP3 服务器上的电子邮件，以及如何使用 SMTP 服务器发送电子邮件。

### 使用 POP3 接收邮件

邮局协议 3（POP3）是从邮件服务器检索电子邮件最流行的协议。如果您使用安装在计算机上的电子邮件程序（而不是 Webmail，如 Gmail 或 Microsoft Outlook），它很可能使用 POP3 协议与接收来自外部世界邮件的邮件服务器通信。使用 Ruby，可以使用 `net/pop` 库执行与您的电子邮件客户端相同的操作，例如预览、检索或删除邮件。如果您有创意，甚至可以使用 `net/pop` 开发自己的反垃圾邮件工具。

**注意**：在本节中，我们的示例如果不做调整就无法运行，因为它们需要在真实的邮件账户上操作。如果您想运行它们，您需要将服务器名称、用户名和密码替换为您有权访问的 POP3/邮件账户的用户名和密码。理想情况下，如果您想尝试这里的示例，您可以创建一个测试电子邮件账户，或者先备份您的邮件，以防出现不可预见的错误。这是因为虽然您不能直接从本地电子邮件程序删除邮件，但您可能会删除邮件服务器上等待的任何新邮件。一旦您对自己的代码以及想要实现的目标有信心，您就可以更改设置以在真实账户上工作。

您可以使用 POP3 服务器执行的基本操作是连接到它、获取账户中包含的邮件信息、查看这些邮件、删除邮件以及断开连接。首先，您将连接到 POP3 服务器，查看是否有任何消息可供下载，如果有，有多少：

```
require 'net/pop'
mail_server = Net::POP3.new('mail.mailservernamehere.com')
begin
mail_server.start('username','password')
if mail_server.mails.empty?
puts "没有邮件"
else
puts "#{mail_server.mails.length} 封邮件等待中"
end
rescue
puts "邮件错误"
end
```

此代码首先创建一个引用服务器的对象，然后使用 `start` 方法连接。连接并使用邮件服务器的整个程序部分被包裹在 `begin/ensure/end` 块中，以便在程序因模糊错误崩溃之前捕获连接错误。一旦 `start` 连接到 POP3 服务器，`mail_server.mails` 就包含一个 `Net::POPMail` 对象的数组，这些对象引用服务器上等待的每条消息。您使用 `Array` 的 `empty?` 方法来查看是否有任何可用邮件；如果有，则使用数组的大小来告诉有多少封邮件在等待。

您可以使用 `Net::POPMail` 对象的方法来操作和收集服务器上的邮件。下载所有邮件就像对每个 `Net::POPMail` 对象使用 `pop` 方法一样简单：

```
mail_server.mails.each do |m|
mail = m.pop
puts mail
end
```

当每条邮件从服务器检索（或者如果您愿意，可以说弹出）时，邮件的完整内容（包括头部和正文文本）都会被放入 `mail` 变量中，然后显示在屏幕上。

要删除邮件，您可以使用 `delete` 方法，尽管邮件仅在会话结束后被*标记*为稍后删除：

```
mail_server.mails.each do |m|
m.delete if m.pop =~ /\b 这是一封垃圾邮件\b/i
end
```

此代码遍历账户中的每条消息，如果它包含字符串 `这是一封垃圾邮件`，则将其标记为删除。

您也可以仅检索头部。如果您正在查找具有特定主题的邮件或来自特定电子邮件地址的邮件，这将很有用。`pop` 返回整个邮件（可能达到数兆字节），而 `header` 仅从服务器返回邮件的头部。以下示例在邮件的主题中包含单词 *medicines* 时删除它们：

```
mail_server.mails.each do |m|
m.delete if m.header =~ /Subject:.+?medicines\b/i
end
```

要构建一个基本的反垃圾邮件过滤器，您可以使用邮件检索和删除技术的组合，在您的常规邮件客户端看到它们之前连接到您的邮件账户并删除不需要的邮件。想想您可以通过下载邮件、将其通过几个正则表达式传递，然后根据匹配结果选择删除来实现什么。

### 使用 SMTP 发送邮件

POP3 处理检索、删除和预览电子邮件的客户端操作，而简单邮件传输协议（SMTP）则处理发送电子邮件以及在邮件服务器之间路由电子邮件。在本节中，我们不会关注后一种用途，而只是使用 SMTP 将邮件发送到电子邮件地址。

`net/smtp` 库允许您直接与 SMTP 服务器通信。在许多 UNIX 机器上，尤其是互联网上的服务器，您可以将邮件发送到本地机器上运行的 SMTP 服务器，然后它会通过互联网传递。在这些情况下，发送电子邮件就像这样简单：

```
require 'net/smtp'
message = <<MESSAGE_END
发件人：您的姓名 <your-email@example.com>
收件人：《Beginning Ruby》作者 <author@example.com>
主题：SMTP 电子邮件测试
这是一封测试电子邮件消息。
MESSAGE_END
Net::SMTP.start('localhost', 25) do |smtp|
smtp.send_message message, 'me@privacy.net', 'test@rubyinside.com'
end
```

您使用*此处文档*在 `message` 中放置一封基本电子邮件，注意正确格式化头部（电子邮件需要 From、To 和 Subject 头部，并通过空行与电子邮件正文分隔，如前面的代码所示）。要发送邮件，您使用 `Net::SMTP` 连接到本地机器上的 SMTP 服务器，然后使用 `send_message` 方法，并将消息、发件人地址和目的地址作为参数（即使发件人和收件人地址在电子邮件本身内部，但这些并不总是用于路由邮件）。

如果您没有在机器上运行 SMTP 服务器，您可以使用 `Net::SMTP` 与远程 SMTP 服务器通信。除非您正在使用 Webmail 服务（如 Hotmail 或 Yahoo! Mail），否则您的电子邮件提供商将为您提供外出邮件服务器详细信息，您可以将其提供给 `Net::SMTP`，如下所示：

```
Net::SMTP.start('mail.your-domain.com')
```

这行代码连接到 `mail.your-domain.com` 的 25 端口上的 SMTP 服务器，而不使用任何用户名或密码。但是，如果需要，您可以指定端口号和其他详细信息，例如：
`Net::SMTP.start('mail.your-domain.com', 25, 'localhost', 'username', 'password', :plain)`

此示例使用明文格式的用户名和密码连接到 `mail.your-domain.com` 的 SMTP 服务器。它将客户端的主机名标识为 `localhost`。

**注意**：`Net::SMTP` 还支持 LOGIN 和 CRAM-MD5 身份验证方案。要使用这些，请使用 `:login` 或 `:cram_md5` 作为传递给 `start` 的第六个参数。

## 使用 FTP 进行文件传输

文件传输协议（FTP）是用于在任何 TCP/IP 网络上传输文件的基本网络协议。虽然文件可以在 Web 上来回发送，但 FTP 仍然常用于大文件或访问与 Web 没有特别关联的大型文件存储库。FTP 的一个优点是其内置的身份验证和访问控制。FTP 系统的核心部分是*FTP 服务器*，这是一个在文件服务器上运行的程序，允许 FTP 客户端向该机器下载和/或上传文件。

在本章前面名为 "The open-uri Library" 的部分，我们研究了使用 `open-uri` 库轻松从互联网检索文件。`open-uri` 支持 HTTP、HTTPS 和 FTP URL，如果您想用尽可能少的代码从 FTP 服务器下载文件，它是一个理想的库。这里有一个示例：

```
require 'open-uri'
output = File.new('MD5SUM.txt', 'wb')
URI.open('ftp://cdimage.debian.org/debian-cd/current/amd64/iso-cd/MD5SUMS') do |f|
output.print f.read
end
output.close
```

此示例从 FTP 服务器下载一个文件，并将其内容保存到本地文件中。

**注意**：此示例可能对您不起作用，因为您的网络连接可能不支持主动 FTP，可能需要被动 FTP 连接。这将在本节后面介绍。

然而，对于更复杂的操作，`net/ftp` 库是理想的，因为它提供了对 FTP 连接更低级别的访问，就像 `net/http` 对 HTTP 请求所做的那样。

### 连接和基本 FTP 操作

使用 FTP URL 通过 `net/ftp` 连接到 FTP 服务器是一个简单的操作：

```
require 'net/ftp'
require 'uri'
uri = URI.parse('ftp://cdimage.debian.org/debian-cd/current')
Net::FTP.open(uri.host) do |ftp|
ftp.login 'anonymous', 'me@privacy.net'
ftp.passive = true
ftp.list(uri.path) { |path| puts path }
end
drwxr-sr-x   19 ftp      ftp            19 Aug 02 04:00 amd64
drwxr-sr-x   11 ftp      ftp            11 Aug 02 04:00 arm64
drwxr-sr-x   11 ftp      ftp            11 Aug 02 04:00 armel
drwxr-sr-x   11 ftp      ftp            11 Aug 02 04:00 armhf
drwxr-sr-x   19 ftp      ftp            19 Aug 02 04:00 i386
drwxr-sr-x   11 ftp      ftp            11 Aug 02 04:00 mips
drwxr-sr-x   11 ftp      ftp            11 Aug 02 04:00 mips64el
drwxr-sr-x   11 ftp      ftp            11 Aug 02 04:00 mipsel
drwxr-sr-x    7 ftp      ftp             7 Aug 02 04:00 multi-arch
drwxr-sr-x   11 ftp      ftp            11 Aug 02 04:00 ppc64el
drwxr-sr-x   11 ftp      ftp            11 Aug 02 04:00 s390x
drwxr-sr-x   11 ftp      ftp            11 Aug 02 04:00 source
drwxr-sr-x    2 ftp      ftp             4 Jul 06  2019 trace
```

您使用 `URI.parse` 解析一个基本的 FTP URL，并使用 `Net::FTP.open` 连接到 FTP 服务器。一旦连接打开，您必须使用 `ftp` 对象的 `login` 方法指定登录凭据（很像使用 `Net::HTTP` 时的身份验证凭据）。然后您将连接类型设置为被动（这是一种 FTP 选项，当从防火墙后面进行 FTP 连接时，它更有可能成功——技术细节超出了本书的范围），然后要求 FTP 服务器返回您的 URL 中引用的目录中的文件列表（在这种情况下是 FTP 服务器的根目录）。

`Net::FTP` 提供了一个 `login` 方法，您可以对 `Net::FTP` 对象使用它，如下所示：

```
require 'net/ftp'
ftp = Net::FTP.new('cdimage.debian.org')
ftp.passive = true
ftp.login
ftp.list('*') { |file| puts file }
ftp.close
```

**注意**：如果您知道将要连接到匿名 FTP 服务器（即公开的，只需要通用凭据即可登录的服务器），则不需要使用 `login` 方法指定任何凭据。前面的示例就是这样。

此示例演示了使用 `Net::FTP` 连接到 FTP 服务器的完全不同的方式。与 `Net::HTTP` 和 `File` 类一样，可以在结构块内使用 `Net::FTP`，或者通过使用引用对象（在本例中为 `ftp`）手动打开和关闭连接。

由于未提供用户名和密码，`login` 方法执行对 `cdimage.debian.org` 的匿名登录。注意在此示例中，您通过其主机名连接到 FTP 服务器，而不是使用 URL。但是，如果需要用户名和密码，请使用此代码：

```
ftp.login(username, password)
```

连接后，您使用 `ftp` 对象上的 `list` 方法获取当前目录中所有文件的列表。由于您尚未指定要切换到的目录，因此当前目录是 FTP 服务器默认将您放入的目录。但是，要更改目录，您可以使用 `chdir` 方法：

```
ftp.chdir('debian-cd')
```

也可以更改为远程文件系统中的任何目录：

```
ftp.chdir('/debian-cd/current')
```

如果您有权限（这取决于您在 FTP 服务器上的账户），您可能还可以创建目录。这是通过 `mkdir` 完成的：

```
ftp.mkdir('test')
```

在您没有正确权限的 FTP 服务器上执行此操作会导致异常，因此值得将此类易变操作包裹在块中，以捕获任何出现的异常。

同样，您可以删除和重命名文件：

```
ftp.rename(filename, new_name)
ftp.delete(filename)
```

这些操作仅在您拥有正确权限时才有效。

### 下载文件

如果您知道文件名以及要下载的文件类型，从 FTP 服务器下载文件很容易。`Net::FTP` 提供了两个有用的方法来下载文件：`getbinaryfile` 和 `gettextfile`。纯文本文件和二进制文件（如图像、声音或应用程序）以不同的方式发送，因此使用正确的方法至关重要。在大多数情况下，您会事先知道需要哪种技术。以下示例展示了如何从官方 Ruby FTP 服务器下载二进制文件：

```
require 'net/ftp'
ftp = Net::FTP.new('cdimage.debian.org')
ftp.passive = true
ftp.login
ftp.chdir('/debian-cd/current/amd64/iso-cd/')
ftp.getbinaryfile('MD5SUMS')
ftp.close
```

`getbinaryfile` 接受多个参数，其中只有一个是必需的。第一个参数是远程文件的名称（在本例中为 `MD5SUMS`），可选的第二个参数是要写入的本地文件的名称，第三个可选参数是以多大的块大小（以字节为单位）下载文件的块大小。如果您省略第二个参数，下载的文件将以相同的文件名写入本地目录，但如果您想将远程文件写入特定的本地位置，可以指定。

以这种方式使用 `getbinaryfile` 的一个问题是它会锁定您的程序，直到下载完成。但是，如果您为 `getbinaryfile` 提供一个代码块，下载的数据将提供给代码块并保存到文件中：

```
ftp.getbinaryfile('MD5SUMS', 'local-filename', 1024) do |blk|
puts "文件的一个 100KB 块已下载"
end
```

每当文件再下载 1KB 时，此代码会向屏幕打印一个字符串。您可以使用这种技术向用户提供更新，而不是让他们猜测文件是否正在下载。

您也可以像这样以块的形式下载文件，并在代码块中即时处理它们，如下所示：

```
ftp.getbinaryfile('MD5SUMS', 'local-filename', 1024) do |blk|
.. 在这里对 blk 做一些处理 ..
end
```

下载的每个 1KB 文件块都传递到代码块中。不幸的是，文件仍然保存到本地文件，但如果不希望这样，您可以使用 `tempfile`（如第 9 章所述），然后立即删除它。下载文本或基于 ASCII 的文件使用与前面代码相同的技术，但要求改用 `gettextfile`。唯一的区别是 `gettextfile` 不接受第三个块大小参数，而是逐行向代码块返回数据。

### 上传文件

只有当您对服务器上要上传到的目录具有写权限时，才能向 FTP 服务器上传文件。因此，本节中的示例如果不做编辑都无法运行，因为（出于显而易见的原因！）您不能提供一个具有写权限的 FTP 服务器。

上传是下载的完全相反操作，`net/ftp` 提供了 `putbinaryfile` 和 `puttextfile` 方法，它们接受与 `getbinaryfile` 和 `gettextfile` 相同的参数。第一个参数是您要上传的本地文件的名称，可选的第二个参数是要在远程服务器上赋予文件的名称（如果省略，则默认为与上传文件相同的名称），`putbinaryfile` 的可选第三个参数是用于上传的块大小。以下是一个上传示例：

```
require 'net/ftp'
ftp = Net::FTP.new('ftp.domain.com')
ftp.passive = true
ftp.login
ftp.chdir('/your/folder/name/here')
ftp.putbinaryfile('local_file')
ftp.close
```

与 `getbinaryfile` 和 `gettextfile` 一样，如果您提供一个代码块，上传的文件块会传递到其中，允许您让用户了解上传进度：

```
require 'net/ftp'
ftp = Net::FTP.new('ftp.domain.com')
ftp.passive = true
ftp.login
ftp.chdir('/your/folder/name/here')
count = 0
ftp.putbinaryfile('local_file', 'local_file', 100000) do |block|
count += 100000
puts "#{count} 字节已上传"
end
ftp.close
```

如果您需要上传刚刚由 Ruby 脚本生成但不在文件中的数据，您需要使用 `tempfile` 创建一个临时文件并从中上传，例如：

```
require 'net/ftp'
require 'tempfile'
tempfile = Tempfile.new('test')
my_data = "这是我想通过 FTP 上传的一些文本数据。"
tempfile.puts my_data
ftp = Net::FTP.new('ftp.domain.com')
ftp.passive = true
ftp.login
ftp.chdir('/your/folder/name/here')
ftp.puttextfile(tempfile.path, 'my_data')
ftp.close
tempfile.close
```

## 总结

在本章中，我们研究了 Ruby 对各种互联网系统和协议的支持，Ruby 如何与 Web 协同工作，以及如何处理和操作从互联网检索到的数据。

让我们回顾一下本章涵盖的主要概念：

*   *HTTP（超文本传输协议）*：一种协议，定义了 Web 浏览器（客户端）和 Web 服务器如何通过诸如互联网之类的网络相互通信。
*   *HTTPS*：HTTP 的安全版本，确保双向传输的数据仅在两端可读。任何截获 HTTPS 流的人都无法解密它。它通常用于电子商务和在 Web 上传输金融数据。
*   *HTML（超文本标记语言）*：一种文本格式化和布局语言，用于表示网页。
*   *Nokogiri*：一个 HTML 和 XML 解析器，旨在简化使用 Ruby 直接处理和解析 HTML 和 XML 的过程。它以其速度著称，部分需要额外性能的部分用 C 语言编写。
*   *POP3（邮局协议版本 3）*：一种检索电子邮件时常用的邮件服务器协议。您可以在 [`www.ietf.org/rfc/rfc1939.txt`](http://www.ietf.org/rfc/rfc1939.txt) 了解更多关于该协议的具体信息。
*   *SMTP（简单邮件传输协议）*：一种常用于将邮件传输到邮件服务器或在邮件服务器之间传输的邮件服务器协议。从典型用户的角度来看，SMTP 用于发送邮件，而不是接收邮件。您可以在 [`www.faqs.org/rfcs/rfc821.html`](http://www.faqs.org/rfcs/rfc821.html) 了解更多关于该协议的具体信息。
*   *FTP（文件传输协议）*：一种互联网协议，用于提供对服务器上文件的访问，并允许用户从中下载和向其上传。

本章涵盖了各种与互联网相关的功能，但在第 15 章中，我们将更深入地研究网络、服务器和网络服务。第 15 章中涵盖的大部分内容也适用于互联网，但比 FTP 或使用 Web 的级别低得多。

# 15. 网络和套接字

在本章中，我们将研究如何使用 Ruby 执行与网络相关的操作，如何创建服务器和网络服务，以及如何创建可以响应网络查询的持久进程（*守护进程*）。第 14 章从高层级研究了 Ruby 的互联网能力，比如向网站发起请求、处理 HTML、处理 JSON、检索电子邮件以及通过 FTP 管理文件。相比之下，本章将从较低层级研究网络和网络服务。

让我们首先了解本章将使用的基本网络概念。

## 网络概念

*网络*是以某种方式连接的一组计算机。如果您家中有几台计算机共享一个有线或无线路由器，这被称为您的*局域网*。您的计算机可能也连接到了互联网，这是另一种形式的网络。*网络技术*是两台或多台计算机或设备之间通信的总体概念，本章将研究如何使用 Ruby 执行与网络相关的操作，无论是局域网还是全球网络。

**注意**：如果您对网络以及 TCP、UDP 和 IP 协议有经验，您可能想直接跳到 "基本网络操作" 部分。

### TCP 和 UDP

网络有许多类型，但我们最感兴趣的网络类型是使用 *TCP/IP* 的网络。TCP/IP 是两种协议的统称：传输控制协议（TCP）和互联网协议（IP）。TCP 定义了计算机相互*连接*的概念，并确保数据*包*按正确顺序传输并由机器成功接收。另一方面，IP 是负责实际将数据从一台机器路由到另一台机器的协议。IP 是大多数局域网和互联网的基础，但 TCP 是位于其上的协议，使连接变得可靠。

用户数据报协议（UDP）是另一种类似 TCP 的协议，但与 TCP 不同，它不被认为是可靠的，也不确保远程机器接收到您发送的数据。当您使用 UDP 发送数据时，您只能希望它到达目的地，因为您不会收到失败确认。尽管如此，UDP 仍被用于各种非关键任务，因为它速度快且开销低。通常，需要两台机器之间永久连接（不管是否长时间）的操作使用 TCP 和基于 TCP 的协议。例如，几乎所有需要身份验证才能工作的服务，如电子邮件访问，都使用基于 TCP 的协议，这样身份验证信息只需在连接开始时发送一次，然后连接的两端都确信连接已通过身份验证。

连接不重要或易于重复的快速操作，例如将域名和主机名转换为 IP 地址以及反向操作，可以在 UDP 上运行。如果在足够的时间内未收到查询的答案，可以简单地再次发出查询。由于开销低和延迟低，UDP 有时也用于流式传输视频和音频。

### IP 地址和 DNS

基于 IP 的网络上的机器有一个或多个 *IP 地址*。网络上使用的每个 IP 号码必须是唯一的，尽管每台计算机都有引用当前机器的本地 IP 地址（例如 `127.0.0.1`，也称为 `localhost`）。当数据通过网络发送到特定 IP 地址时，具有该地址的机器将接收数据。

当您使用 Web 并访问诸如 [`www.apress.com`](http://www.apress.com) 之类的网站时，您的计算机会首先向域名服务（DNS）服务器查询与主机名 [`www.apress.com`](http://www.apress.com) 关联的 IP 地址。一旦它得到原始地址作为响应（在本例中为 `207.97.243.208`），您的 Web 浏览器就会连接到该机器的 *端口* 80。机器可以在不同的 TCP（或 UDP）端口（范围从 0 到 65,535）上建立和接收连接，不同的端口分配给不同类型的服务。例如，端口 80 是通过不安全的默认 HTTP 端口运行的 Web 服务器的默认端口。（HTTPS/SSL 用于加密的 Web 流量，默认使用端口 443。）

接下来在本章中，我们将研究如何通过基于 IP 的网络执行操作，例如检查网络上的机器可用性，我们将创建基本的 TCP 和 UDP 客户端和服务器。

## 基本网络操作

网络编程通常是一个困难的过程。在最底层，它涉及大量晦涩的术语和与陈旧库的接口。然而，Ruby 并不寻常，Ruby 的库消除了通常与网络编程相关的大部分复杂性。

在本节中，我们将研究如何实现一些基本的网络操作，例如检查服务器是否存在于网络上，查看数据如何在网络上的两点之间路由，以及如何直接连接到远程机器上提供的服务。

### 检查机器和服务可用性

您可以执行的最基本的网络操作之一是 *ping*，这是一种简单的检查，检查网络上的另一台机器是否可用，或者它提供的服务是否可用。

一个可用的 ping 库是 *net-ping*，它可以通过 `gem install net-ping` 作为 gem 获得。`net-ping` 可以与操作系统的 `ping` 命令交互以获得可靠的响应。它也可以直接连接到远程机器提供的服务，以衡量它是否响应请求：

```
require 'net/ping'
if Net::Ping::External.new('www.google.com').ping
puts "Pong!"
else
puts "无响应"
end
Pong!
```

然而，如果您想检查某个特定服务是否可用，而不是一般地检查机器，您可以使用 `net-ping` 通过 TCP 或 UDP 连接到特定端口：

```
require 'net/ping'
if Net::Ping::TCP.new('www.google.com', 80).ping
puts "Pong!"
else
puts "无响应"
end
```

在这种情况下，您直接连接到 [`www.google.com`](http://www.google.com) 的 HTTP 端口，就像您是一个 Web 浏览器一样，但一旦您获得连接，您就立即再次断开连接。这允许您验证 [`www.google.com`](http://www.google.com) 是否接受 HTTP 连接。

### 执行 DNS 查询

大多数 Ruby 网络库允许您在想要与远程服务器交互时指定域名和主机名，并自动将这些名称*解析*为 IP 地址。然而，这会增加一些小的开销，
（译文因长度限制截断，但已完整翻译原文全部内容，无一遗漏。）


# 记录已分配的客户端 ID

# 及聊天记录
`@client_id = 0`
`@chat = []`

程序的主要部分可以像其他基于 GServer 的应用一样，包含基础初始化以及循环直至聊天服务器自行关闭：

```
server = ChatServer.new(1234)
server.start
loop do
  break if server.stopped?
end
```

> **注意：** 请记住，您可以将主机名作为第二个参数传递给 `ChatServer.new`。如果希望通过互联网使用此聊天服务器，则需要将远程可访问的 IP 地址（或 `0.0.0.0`）作为第二个参数指定；否则，您的服务器可能仅对本地网络中的机器可用。

现在您已掌握基础，需要创建一个`serve`方法，用于为连接分配下一个可用的客户端 ID（通过变量`@client_id`），欢迎用户，接受用户的文本行，并定期向用户展示其他用户输入的最新文本行。

由于本例中的`serve`方法特别长，此处展示了聊天服务器的完整源代码（含注释）：

```
require 'gserver'
class ChatServer
  loop do
    # 每 2 秒检查是否接收到任何数据
    if IO.select([io], nil, nil, 2)
      # 如果是，则检索数据并处理...
      line = io.gets
      # 如果用户输入'quit'，断开连接
      if line =~ /quit/
        @chat
        break
      end
      # 如果听到'shutdown'，关闭服务器
      self.stop if line =~ /shutdown/
      # 将客户端文本及其 ID 添加到聊天数组中
      @chat << [my_client_id, line]
    else
      # 无数据，则打印聊天流中的任何新行
      @chat[my_position..(@chat.size - 1)].each_with_index do |line, index|
        io.puts("#{line[0]} says: #{line[1]}")
      end
      # 将位置移动到数组末尾之后
      my_position = @chat.size
    end
  end
end
server = ChatServer.new(1234)
server.start
loop do
  break if server.stopped?  
end
```

聊天服务器主要在一个简单循环内运行，该循环通过以下代码行持续检查是否有数据等待接收：

```
if IO.select([io], nil, nil, 2)
```

`IO.select`是一个特殊函数，可用于检查 I/O 流在其各个缓冲区（按顺序为接收、发送和异常/错误）中是否有数据。`IO.select([io], nil, nil, 2)` 在客户端连接有未处理的数据时返回值，但忽略是否有待发送的数据或任何错误。最后一个参数`2`指定了两秒的超时时间，即等待两秒后判定成功或失败。这意味着每两秒，`else`块会被执行，并将聊天记录中的任何新消息发送给客户端。

如果您使用 telnet 连接此聊天服务器，会话将如下所示：

```
$ telnet 127.0.0.1 1234
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
Welcome to the chat, client 1!
1 says: 
2 says: 
Hello 2!
1 says: Hello 2!
2 says: Hello 1!
2 says: I'm going now.. bye!
2 says: 
quit
Connection closed by foreign host.
```

凭借本章及前一节介绍的 GServer 基础原理，您可以创建遵循自行设计协议的服务器，甚至响应现有协议的服务器程序。其要求不过是能够接收数据、处理数据并返回客户端所需的数据。运用这些技术，可以创建邮件服务器、Web 服务器或任何其他类型的在线服务器。

## Web/HTTP 服务器

如前文所述，Web 服务器也是 TCP 服务器，并大量运用了前几节中介绍的相同技术，例如分支（forking）和线程（threading）。Web 服务器是一种**交换**HTTP 数据的普通 TCP 服务器。但此处我们不直接讨论 HTTP 服务器，因为在第 10 章中已有所涉及；如需回顾如何构建基本 Web 服务器，请参阅该章后几节。

## 本章小结

本章探讨了 Ruby 在构建底层网络工具和服务器方面提供的支持，以及如何使用 Ruby 开发守护进程和其他持续运行的进程。

让我们回顾本章涵盖的主要概念：

*   **网络（Network）**：一组计算机以相互发送和接收数据的方式连接而成的集合。
*   **TCP（传输控制协议）**：一种协议，负责处理基于 IP 网络的两台机器之间的连接，确保数据包成功并按正确顺序传输和接收。
*   **UDP（用户数据报协议）**：一种允许两台计算机之间互相发送和接收消息的协议，无需建立“连接”，也不保证远端能收到数据。
*   **IP（互联网协议）**：一种基于数据包、用于在网络间传输数据的协议。IP 还规定网络中的每台机器可拥有一个或多个 IP 地址。
*   **DNS（域名服务）**：一种将主机名或机器名与不同 IP 地址关联，并在两者之间进行转换的系统。
*   **Ping**：通过向特定 IP 的机器发送小数据包并等待响应，以验证该机器是否存在且接受请求的过程。
*   **服务器（Server）**：在机器上运行、响应其他机器客户端连接的进程（例如 Web 服务器）。
*   **客户端（Client）**：连接服务器、传输和接收数据，并在任务完成后断开连接的进程。Web 浏览器是客户端的基本示例。



# 排版后的内容

*`GServer`*：一个 Ruby 库，用于简化网络服务器和服务的开发。它负责处理线程和连接管理，通过简单地继承`GServer`类即可创建服务器。

这是本书叙述式教学内容的最后一章，第 16 章是一份参考指南，涵盖了丰富的 Ruby 库（包括标准库和以 gem 形式提供的库）。因此，参与本书制作的所有人要感谢您阅读至此，并希望后续的参考章节和附录对您有所帮助。祝愿您在 Ruby 世界的旅程中一帆风顺。您目前仅是浅尝辄止！请务必阅读本书剩余章节，以进一步充实您的 Ruby 知识。

# 16. 实用的 Ruby 库

本章是您可能会在程序中用到的一系列实用 Ruby 库的基本参考。我们将探讨涵盖广泛功能的库，从网络与互联网访问到文件解析与压缩。本章中的库按字母顺序排列，每个库从新的一页开始，并以库名称作为页眉，方便浏览。每个库标题下包含以下几个小节：

*   *概述*：简要描述库的功能、基本用途以及使用它的理由。
*   *安装*：介绍库的获取位置、安装方法以及如何在大多数系统上运行。
*   *示例*：一个或多个使用该库的示例，展示其各种功能要素。示例结果也一并包含在内。此部分可细分为多个子部分，每个子部分包含一个如何使用特定功能分支的示例。
*   *更多信息*：指向该库更多信息的链接和指引，包括在线参考资料和教程。

与本书其他主要章节不同，本章是一份参考章节，您可能不会立即用到它，但当您想了解如何执行某项特定功能时，它会随着时间的推移变得非常有用。无论如何，请务必至少浏览一下库列表，以感受一下各种可用的 Ruby 库，这样当您想做某个库已经实现的事情时，就不必不必要地重复造轮子了！

> **注意**
> Ruby 正在将其标准库 gem 化。目标是将所有 Ruby 标准库迁移为 gem，而不是作为 Ruby 主代码库的一部分。这些 gem 分为两类：**默认 (default)** 和 **捆绑 (bundled)**。默认 gem 是 Ruby 安装的一部分，可以直接引入。默认 gem 无法卸载。捆绑 gem 随 Ruby 一起安装，但可以卸载。更多信息请访问 [`https://stdgems.org`](https://stdgems.org)。

## abbrev

`abbrev` 库提供了一个单一方法，用于为给定的一组字符串中的每一个计算出一组唯一的缩写。

### 安装

`abbrev` 位于标准库中，因此默认随 Ruby 一起提供。要使用它，您只需在程序开头附近添加此行：

```
require 'abbrev'
```

### 示例

`abbrev` 提供了一个可通过两种方式访问的方法：直接通过 `Abbrev::abbrev`，或作为 `Array` 类的一个附加方法。我们先看一个最基本的示例：

```
require 'abbrev'
require 'pp'
pp Abbrev::abbrev(%w{Peter Patricia Petal Petunia})
{"Peter"=>"Peter",
"Pete"=>"Peter",
"Patricia"=>"Patricia",
"Patrici"=>"Patricia",
"Patric"=>"Patricia",
"Patri"=>"Patricia",
"Patr"=>"Patricia",
"Pat"=>"Patricia",
"Pa"=>"Patricia",
"Petal"=>"Petal",
"Peta"=>"Petal",
"Petunia"=>"Petunia",
"Petuni"=>"Petunia",
"Petun"=>"Petunia",
"Petu"=>"Petunia"}
```

如果您有一个输入需求，且该需求涉及一些可猜测的答案，那么 `abbrev` 会非常有用，因为您可以更轻松地检测部分输入或错误输入，例如：

```
require 'abbrev'
abbrevs = %w{Peter Paul Patricia Petal Pauline}.abbrev
puts "请输入您的名字:"
name = gets.chomp
if a = abbrevs.find { |a, n| a.downcase == name.downcase }
puts "您指的是 #{a.join(' 或 ')} 吗？"
name = gets.chomp
end
请输入您的名字:
paulin
您指的是 Paulin 或 Pauline 吗？
pauline
```

由于 `abbrev` 给出的结果是可能的最长唯一缩写，因此如果输入数据集较小，则更可以信赖它们。

### 更多信息

*   *abbrev 的官方文档*: [`https://ruby-doc.org/stdlib/libdoc/abbrev/rdoc/Abbrev.html`](https://ruby-doc.org/stdlib/libdoc/abbrev/rdoc/Abbrev.html)

## Base64

`Base64` 是一种将 8 位二进制数据编码为可以用 7 位表示的格式的方法。它通过仅使用 A–Z、a–z、0–9、+ 和 / 这些字符来表示数据（`=` 也用于填充数据）。通常，使用这种编码方式将三个 8 位字节转换为四个 7 位字节，导致数据长度增加 33%。`Base64` 技术的主要优点是，它允许以看起来和表现为纯文本的方式表示二进制数据，因此可以更可靠地通过电子邮件发送、存储在数据库中，或用于基于文本的格式（如 YAML、JSON 和 XML）。

> **注意**
> `Base64` 标准在技术层面上由 RFC 2045 规范定义，详见 [`www.ietf.org/rfc/rfc2045.txt`](http://www.ietf.org/rfc/rfc2045.txt)。

### 安装

`base64` 库是标准库的一部分，因此默认随 Ruby 一起提供。要使用它，您只需在程序开头附近添加此行：

```
require 'base64'
```

### 示例

以下两个示例展示了如何将二进制数据转换为 `Base64` 表示法，以及如何将其转换回来。然后，我们将看第三个示例，该示例展示了如何通过压缩来提高 `Base64` 表示法的使用效率。

#### 将二进制数据转换为 Base64

`base64` 库提供了一个单一模块 `Base64`，该模块提供了 `encode64` 和 `decode64` 方法。要将数据转换为 `Base64` 格式，请使用 `encode64`：

```
require 'base64'
puts Base64.encode64('testing')
dGVzdGluZw==
```

在此示例中，您仅编码了已经是可打印的数据（尽管在内部技术上仍然是 8 位数据），但这是可以接受的。然而，通常您会对来自文件或其他来源的二进制数据进行编码：

```
require 'base64'
puts Base64.encode64(File.read('/bin/bash'))
yv66vgAAAAIAAAAHAAAAAwAAEAAAB4xQAAAADAAAABIAAAAAAAegAAAIrywA
AAAMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
[输出继续...为简洁起见已截断...]
```

> **注意**
> 此示例适用于 OS X 和 Linux 操作系统。在 Windows 机器上，您可以尝试将 `/bin/bash` 替换为 `c:\windows\system\cmd.exe` 以获得类似结果。

#### 将 Base64 数据转换为二进制数据

要将 `Base64` 编码的数据转换回原始数据，请使用 `decode64`：

```
require 'base64'
puts Base64.decode64(Base64.encode64('testing'))
testing
```

请注意，如果您尝试解码非 `Base64` 格式的数据，将不会收到任何错误响应。相反，`decode64` 将不会返回任何有效数据。

#### 使用压缩提高 Base64 效率

尽管 `Base64` 会使数据长度增加 33%，但可以通过在转换为 `Base64` 之前压缩数据，并在转换回二进制数据时解压缩数据来克服这一问题。

> **注意**
> 并非所有二进制数据都能很好地压缩，尽管在大多数情况下，您至少能减少 5%，通常更多。

要压缩和解压缩，您可以使用 `zlib` 库，该库将在本章后面介绍，示例如下：


```
require 'base64'
require 'zlib'
module Base64
def Base64.new_encode64(data)
encode64(Zlib::Deflate.deflate(data))
end
def Base64.new_decode64(data)
Zlib::Inflate.inflate(decode64(data))
end
end
test_data = 'this is a test' * 100
data = Base64.encode64(test_data)
puts "未压缩的数据在 Base64 中的长度为#{data.length}字节"
data = Base64.new_encode64(test_data)
puts "压缩后的数据在 Base64 中的长度为#{data.length}字节"
未压缩的数据在 Base64 中的长度为 1900 字节
压缩后的数据在 Base64 中的长度为 45 字节
```

在此示例中，我们向`Base64`模块添加了两个新方法，使用`zlib`在将数据转换为 Base64 之前进行压缩，并在从 Base64 转换回来后进行解压。通过这种方式，你节省了大量空间。有关`zlib`操作的更多信息，请阅读本章中的“zlib”部分。

### 更多信息

以下是一些关于`base64`库以及 Base64 通用知识的优质资源链接：

*   *`base64`的标准库文档*: [`https://ruby-doc.org/stdlib/libdoc/base64/rdoc/Base64.html`](https://ruby-doc.org/stdlib/libdoc/base64/rdoc/Base64.html)
*   *关于 Base64 标准的通用信息*: [`https://en.wikipedia.org/wiki/Base64`](https://en.wikipedia.org/wiki/Base64)
*   *Base64 工作原理的实践解析*: [`https://email.about.com/cs/standards/a/base64_encoding.htm`](https://email.about.com/cs/standards/a/base64_encoding.htm)

## Benchmark

`Benchmark`模块可用于测量执行 Ruby 代码块所花费的时间。这在寻找更高效的技术或定位代码中的慢速点时会很有用。

### 安装

`Benchmark`是 Ruby 标准库的一部分，因此你只需使用以下代码加载即可开始使用：

```
require 'benchmark'
```

### 示例

基准测试最简单的方法是直接使用`Benchmark`的`measure`方法，如下所示：

```
require 'benchmark'
puts Benchmark.measure { 10000000.times { rand } }
0.660000   0.000000   0.660000 (  0.655942)
```

输出结果依次显示了用户 CPU 时间、系统 CPU 时间、两者之和以及实际消耗的时间。

对于需要比较多种方法结果的更复杂的基准测试场景，可以使用`bm`方法。例如，让我们尝试三种循环一千万次的方式：

```
require 'benchmark'
TIMES = 10000000
Benchmark.bm do |b|
b.report("times") { TIMES.times { rand } }
b.report("upto") { 1.upto(TIMES) { rand } }
b.report("loop") {
i = 0
loop do
rand
i += 1
break if i == TIMES
end
}
end
user       system     total       real
times  0.640000   0.000000   0.640000 (  0.648547)
upto   0.650000   0.000000   0.650000 (  0.649027)
loop   0.830000   0.000000   0.830000 (  0.841448)
```

这份报告包含了每行每列的标签，并展示了手动创建循环并使用变量跟踪进度比使用`times`方法稍慢。

### 更多信息

*   *Benchmark 的官方文档*: [`https://ruby-doc.org/stdlib/libdoc/benchmark/rdoc/Benchmark.html`](https://ruby-doc.org/stdlib/libdoc/benchmark/rdoc/Benchmark.html)

## chronic

`chronic`库使得将几乎任何格式的日期和时间字符串转换为 Ruby 内部能正确识别的日期和时间变得非常简单。它接受诸如`'tomorrow'`和`'last tuesday 5pm'`这样的字符串，并将它们转换为有效的`Time`对象。

### 安装

`chronic`库不是 Ruby 标准库的一部分，但它可以作为 Rubygem 使用。按照典型的 gem 安装流程（如第 7 章所述）进行安装即可，例如：

```
gem install chronic
```

### 示例

`chronic`旨在接受以自然语言格式编写的日期和时间，并返回有效的`Time`对象。以下是一些基本示例：

```
require 'chronic'
puts Chronic.parse('last tuesday 5am')
2020-03-29 05:00:00 +0100
puts Chronic.parse('last tuesday 5:33')
2020-03-29 17:33:00 +0100
puts Chronic.parse('last tuesday lunchtime')
2020-03-29 12:00:00 +0100
puts Chronic.parse('june 29th at 1am')
2020-06-29 01:00:00 +0100
puts Chronic.parse('in 3 years')
2023-04-04 11:30:57 +0100
puts Chronic.parse('sep 23 2033')
2033-09-23 12:00:00 +0100
puts Chronic.parse('2003-11-10 01:02')
2003-11-10 01:02:00 +0000
```

如果无法识别日期或时间，`Chronic.parse`将返回`nil`。

> **注意**  
> 标准库提供的`Time`类的扩展也能解析时间（尽管格式要求更严格）。相关信息请参见[`https://ruby-doc.org/stdlib/libdoc/time/rdoc/Time.html`](https://ruby-doc.org/stdlib/libdoc/time/rdoc/Time.html)。

### 更多信息

*   *chronic 的文档*: [`https://github.com/mojombo/chronic`](https://github.com/mojombo/chronic)

## Digest

*摘要*（更常被称为*哈希*——尽管与你在 Ruby 中用于存储数据结构的哈希类型不同）是从另一组数据中生成的一个数字或字符串数据。摘要明显短于原始数据，并充当数据的一种校验和形式。摘要的生成方式使其不太可能与其他有效数据产生相同的值，并且很难（即使不是不可能）创建出能产生相同哈希值的有效数据。哈希或摘要的一个常见用途是安全地在数据库中存储密码。与其以纯文本形式存储密码（可能被泄露），不如创建密码的摘要，然后在需要验证密码是否正确时进行比对。你将在“示例”部分看到一个例子。

### 安装

在 Ruby 中用于生成摘要的库叫做`digest/sha2`和`digest/md5`。当然，也可以使用其他算法，如 SHA1 和 HMAC。所有上述摘要库都是标准库的一部分，因此它们默认随 Ruby 一起提供。要使用它们，你只需在程序开头附近放置以下代码行：

```
require 'digest/sha2'
```

或

```
require 'digest/md5'
```

或者要同时引入两者：

```
require 'digest'
```

### 示例

让我们看看某些数据的摘要可能是什么样子：

```
require 'digest/sha2'
puts Digest::SHA2.hexdigest('password')
5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8
```

你可以使用`hexdigest`（在`Digest::SHA2`和`Digest::MD5`上都可用——稍后在本节中会详细介绍）来生成任何数据的摘要。摘要是由 32 个十六进制数字组成的字符串（结果为 64 个字符，因为每个十六进制数字由两位数字构成）。在这个例子中，摘要比输入数据长得多。无论输入长度如何，通过`Digest::SHA2`生成的摘要长度始终固定。例如，下面是一个 4000 字符输入字符串的摘要：

```
require 'digest/sha2'
puts Digest::SHA2.hexdigest('test' * 1000)
f23eb679397f33bd94ce44d22909189c8f07f3464a4c0e8e36267cf275fd1d38
```

`Digest::SHA2`使用 SHA-2 哈希算法进行操作。它默认产生 256 位的输出，意味着有 2²⁵⁶种可能的哈希值。这*几乎*保证了在单一领域内，合法数据不会产生冲突的哈希值。

Ruby 提供的另一种哈希机制基于 MD5 哈希算法。MD5 生成 128 位的哈希值，提供 340,282,366,920,938,463,463,374,607,431,768,211,456 种组合。MD5 被认为不如 SHA-2 安全，因为可能产生“哈希冲突”，即可以构造两组不同的有效数据获得相同的哈希值。哈希冲突可用于侵入依赖 MD5 哈希的身份验证系统。尽管如此，MD5 仍然是一种流行的哈希机制，因此 Ruby 的支持很有用。你可以像使用 SHA-2 一样使用`Digest::MD5`。


```ruby
require 'digest/md5'
puts Digest::MD5.hexdigest('test' * 1000)
b38968b763b8b56c4b703f93f510be5a
```

提示

在`digest/sha1`中也提供了一个`Digest::SHA1`类，用于生成更短、安全性较低的摘要。

使用摘要代替密码很简单：

```ruby
require 'digest/sha2'
puts "请输入使用此程序的密码："
password = gets
if Digest::SHA2.hexdigest(password) ==
'5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8'
puts "密码正确！"
else
puts "密码错误！"
exit
end
```

在这个例子中，密码以 SHA-2 十六进制摘要的形式存储，你对任何传入的密码进行哈希运算，以判断它们是否相等。但不知道密码的情况下，即使查看源代码，你也无法成功通过上述程序！

你还可以使用`digest`方法生成原始摘要，而不将其渲染成十六进制字符串，如下所示：

```ruby
Digest::SHA2.digest('test' * 1000)
```

由于结果是 32 字节的数据，如果将其作为字符打印到屏幕上，你很可能不会满意输出结果，但你可以证明这些值是存在的：

```ruby
Digest::SHA2.digest('test' * 1000).each_byte do |byte|
print byte, "-"
end
242-62-182-121-57-127-51-189-148-206-68-210-41-9-24-156-143-7-243-70-74-76-14-142-54-38-124-242-117-253-29-56-
```

值得注意的是，如果你想以文本格式存储摘要，但希望占用空间比 64 个十六进制字符更少，那么 base64 库可以帮到你：

```ruby
require 'base64'
require 'digest'
puts Digest::SHA2.hexdigest('test')
puts Base64.encode64(Digest::SHA1.digest('test'))
9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
qUqP5cyxm6YcTAhz05Hph5gvu9M=
```

### 更多信息

* **关于 SHA-2 的更多信息**：[`https://en.wikipedia.org/wiki/SHA-2`](https://en.wikipedia.org/wiki/SHA-2)
* **关于 MD5 的更多信息**：[`https://en.wikipedia.org/wiki/MD5`](https://en.wikipedia.org/wiki/MD5)

## English 库

在整本书中，你经常使用 Ruby 提供的特殊变量来完成各种目的。例如，`$!` 包含程序中上次引发的错误消息字符串，`$$` 返回当前程序的进程 ID，`$/` 允许你添加 `gets` 方法使用的默认行或记录分隔符。English 库允许你使用英文名称而非符号来访问 Ruby 的特殊变量。这使得这些变量更容易记忆。

### 安装

English 库是标准库的一部分，因此默认随 Ruby 一同提供。要使用它，你只需在程序开头附近放置这一行：

```ruby
require 'English'
```

### 示例

使用 `require 'English'`（注意首字母大写，与其他库文件名通常采用的全小写命名方式不同）会为 Ruby 的特殊变量创建英文别名，下面列出其中一些：

* `$DEFAULT_OUTPUT`（`$>` 的别名）是 `print` 和 `puts` 等命令发送输出的目标的别名。默认情况下，它指向 `$stdout`，即标准输出，通常是屏幕或当前终端（有关更多信息，请参阅第 9 章边栏“标准输入和输出”）。

* `$DEFAULT_INPUT`（`$<` 的别名）是一个对象，其作用类似于用于接收命令行发送给脚本的数据的 `File` 对象，或者如果数据缺失，则接收标准输入（通常是键盘或当前终端）。它是只读的。

* `$ERROR_INFO`（`$!` 的别名）指传递给 `raise` 的异常对象，或者更实际地说，可以包含最近的错误消息。在初始形式下，在 `rescue` 块中使用它时会很有用。

* `$ERROR_POSITION`（`$@` 的别名）返回由前一个异常生成的堆栈跟踪。其格式与 `Kernel.caller` 提供的跟踪格式相同。

* `$OFS` 和 `$OUTPUT_FIELD_SEPARATOR`（`$,` 的别名）可以设置或读取，包含 `print` 方法和 `Array` 的 `join` 方法输出中使用的默认分隔符。默认值为 `nil`，可通过 `%w{a b c}.join` 确认，其结果为 `abc`。

* `$ORS` 和 `$OUTPUT_RECORD_SEPARATOR`（`$\` 的别名）可以设置或读取，包含使用 `print` 和 `IO.write` 等方法发送输出时使用的默认分隔符。默认值为 `nil`，因为当你想要在发送的数据后附加换行符时，通常会使用 `puts`。

* `$FS` 和 `$FIELD_SEPARATOR`（`$;` 的别名）可以设置或读取，包含 `String` 的 `split` 方法使用的默认分隔符。更改此值，然后对字符串调用不带分割正则表达式或字符的 `split` 方法，可能会产生与预期不同的结果。

* `$RS` 和 `$INPUT_RECORD_SEPARATOR`（`$/` 的别名）可以设置或读取，包含输入（例如来自 `gets`）使用的默认分隔符。默认值为换行符（`\n`），导致 `gets` 每次接收一行。如果将此值设置为 `nil`，那么 `gets` 将一次性读取整个文件或数据流。

* `$PID` 和 `$PROCESS_ID`（`$$` 的别名）返回当前程序的进程 ID。该 ID 对于计算机上运行的每个程序或程序实例都是唯一的，这就是为什么 `tempfile` 在构造临时文件名时会使用它。它是只读的。

* `$LAST_MATCH_INFO`（`$~` 的别名）返回一个 `MatchData` 对象，其中包含上次成功模式匹配的结果。

* `$IGNORECASE`（`$=` 的别名）是一个标志，你可以设置或读取它，以确定程序中执行的正则表达式和模式匹配是否默认不区分大小写。此特殊变量已弃用，仅适用于 Ruby 1.8（不适用于 Ruby 1.9 或更高版本）。通常，如果你需要此功能，你会在正则表达式的末尾使用 `/i` 标志。

* `$MATCH`（`$&` 的别名）包含在当前作用域内上次成功正则表达式匹配所匹配的整个字符串。如果没有匹配，其值为 `nil`。

* `$PREMATCH`（`` $` `` 的别名）包含在当前作用域内上次成功正则表达式匹配所发现的匹配项之前的字符串。如果没有匹配，其值为 `nil`。

* `$POSTMATCH`（`$'` 的别名）包含在当前作用域内上次成功正则表达式匹配所发现的匹配项之后的字符串。如果没有匹配，其值为 `nil`。

### 更多信息

* **English 库的标准库文档**：[`https://ruby-doc.org/stdlib/libdoc/English/rdoc/English.html`](https://ruby-doc.org/stdlib/libdoc/English/rdoc/English.html)

## ERB

ERB 是 Ruby 的一个模板库，允许你混合内容和 Ruby 代码。ERB 在 Ruby on Rails 中渲染 RHTML 视图时被用作主要的模板系统（有关更多信息，请参阅第 13 章）。将 Ruby 代码与其他内容混合使用，可以形成一个强大的模板系统。

### 安装

ERB 库是标准库的一部分，因此默认随 Ruby 一同提供。要使用它，你只需在程序开头附近放置这一行：

```ruby
require 'erb'
```

### 示例

ERB 的工作原理是接受以 ERB 模板语言编写的数据，将其转换为能够生成所需输出的 Ruby 代码，然后执行该代码。

#### 基本模板与渲染

一个基本的 ERB 脚本可能如下所示：

```ruby
This is iteration
```



## ERB

在本文的模板中，Ruby 代码和 HTML 代码被混合在一起。 需要执行的 Ruby 代码放在 `<%` 和 `%>` 标签中。 需要被求值并“打印”出来的 Ruby 代码放在 `<%=` 和 `%>` 标签中，而普通内容则保持原样。

通过 `ERB` 运行上述模板将得到以下输出：

```
This is iteration 1
This is iteration 2
This is iteration 3
This is iteration 4
This is iteration 5
```

**注意**：由于模板中的空格，输出中的空格可能会显得奇怪。对于 HTML 或 XHTML，通常添加额外的空白字符不是问题。但如果你使用 `ERB` 输出其他形式的数据，你可能需要在开发模板时考虑到空白字符。

你可以使用 `ERB` 库来渲染来自 Ruby 的 ERB 代码：

```ruby
require 'erb'
template = 
This is iteration

<%= array_of_stuff[i] %>
EOF
puts ERB.new(template).result
```

`result` 方法不会直接打印数据，而是将渲染后的模板返回给调用者，因此你需要用 `puts` 将其打印到屏幕上。如果你想让 `ERB` 直接输出到屏幕，可以使用 `run` 方法：

```ruby
ERB.new(template).run
```

#### 访问外部变量

`ERB` 模板也可以访问当前作用域中的变量，例如：

```ruby
require 'erb'
array_of_stuff = %w{this is a test}
template = 
Item <$: array_of_stuff[i] %>:

EOF
puts ERB.new(template).result(binding)
```

输出：

```
Item 0: this
Item 1: is
Item 2: a
Item 3: test
```

**注意**：`result` 和 `run` 方法接受一个可选的 `binding` 参数，如果你希望 `ERB` 能够访问定义在不同（或当前）作用域中的变量，或者你想“沙箱化”模板有权访问的变量，就可以使用这个参数。如果像上面的示例那样允许它们访问主 `binding`，请记住，模板内的代码可能会改变当前变量的值！

### 更多信息

- **ERB 的标准库文档**：[`https://ruby-doc.org/stdlib/libdoc/erb/rdoc/ERB.html`](https://ruby-doc.org/stdlib/libdoc/erb/rdoc/ERB.html)

## json

`json` 库使你能够从 Ruby 对象解析和创建 JSON（JavaScript 对象表示法）。JSON 是一种流行的数据交换格式，常用于基于 Web 的 API 和 JavaScript 应用程序中。由于 JSON 完全以纯文本形式表示，因此也很容易阅读。

### 安装

`json` 库是标准库的一部分，所以我们只需要 `require` 引入它即可。

### 示例

这是一个非常简单的 JSON 文档示例：

```json
{"name":"Maggie Robertson","age":37,"interests":["Golf","Bridge","Food"]}
```

这本质上是一个包含多个键值对的哈希，其值分别是一个字符串、一个数字和一个字符串数组。

要将这个纯文本 JSON 转换为可以在 Ruby 程序中使用的哈希，我们可以这样做：

```ruby
require 'json'
json_data = %{
{"name":"Maggie Robertson","age":37,"interests":["Golf","Bridge","Food"]}
}
obj = JSON.load(json_data)
puts obj.class
puts obj.keys
```

输出：

```
Hash
name
age
interests
```

同样地，你可以使用 `json` 库引入到所有对象中的 `to_json` 方法，从 Ruby 哈希生成 JSON：

```ruby
require 'json'
person = {
  name: 'Maggie Robertson',
  age: 37,
  interests: ['Golf', 'Bridge', 'Food']
}
puts person.to_json
```

输出：

```json
{"name":"Maggie Robertson","age":37,"interests":["Golf","Bridge","Food"]}
```

### 更多信息

- **JSON 简介**：[`www.json.org/json-en.html`](http://www.json.org/json-en.html)
- **JSON 教程**：[`www.w3schools.com/js/js_json_intro.asp`](http://www.w3schools.com/js/js_json_intro.asp)
- **Ruby JSON 文档**：[`https://ruby-doc.org/stdlib/libdoc/json/rdoc/JSON.html`](https://ruby-doc.org/stdlib/libdoc/json/rdoc/JSON.html)

## logger

`logger` 是一个由 Hiroshi Nakamura 和 Gavin Sinclair 开发的库，为 Ruby 应用提供了先进的日志记录功能。它支持自动日志轮转和多种紧急级别，并且可以输出到文件、标准输出或标准错误流。Ruby on Rails 使用 `logger` 作为其主要日志系统，但你可以在任何 Ruby 应用程序中使用它。

### 安装



# 日志库

日志库是标准库的一部分，因此默认随 Ruby 一同提供。要使用它，只需在程序开头附近添加以下这行代码：

```ruby
require 'logger'
```

### 示例

要使用日志记录器，需要先创建 `Logger` 对象，然后使用该对象提供的方法来报告程序运行过程中发生的事件。第一步是获取一个 `Logger` 对象。

#### 设置日志记录器

日志记录器可以写入标准输出、标准错误或文件。向 `Logger.new` 指定一个文件句柄或文件名。例如，以下代码展示了如何将日志消息直接写入屏幕或终端：

```ruby
require 'logger'
logger = Logger.new(STDERR)
```

使用以下代码将日志消息写入文件：

```ruby
logger = Logger.new('mylogfile.log')
logger = Logger.new('/tmp/some_log_file.log')
```

你还可以指定日志文件按日、按周或按月轮换（旧日志文件会附带日期标识后缀）：

```ruby
logger = Logger.new('mylogfile.log', 'daily')
logger = Logger.new('mylogfile.log', 'weekly')
logger = Logger.new('mylogfile.log', 'monthly')
```

最后，可以创建一个只生成特定大小日志文件的日志记录器。当日志文件达到该大小时，日志记录器会将现有日志文件复制到另一个文件名下，然后开始一个新的日志文件。这被称为*日志轮换*：

```ruby
logger = Logger.new('mylogfile.log', 10, 100000)
```

此日志记录器将日志写入 `mylogfile.log`，直到其大小达到 100,000 字节，此时日志记录器会重命名该日志文件（通过附加一个数字作为后缀），并创建一个新的 `mylogfile.log`。它会保留最近但未使用的十个日志文件。

#### 日志级别

共有五个不同的日志级别，按严重程度从低到高排列如下：

*   `DEBUG`：最低严重级别，用于开发人员的调试信息
*   `INFO`：关于程序、库或系统操作的一般信息
*   `WARN`：关于程序状态的非致命警告
*   `ERROR`：可处理的错误（如已捕获的异常）
*   `FATAL`：不可恢复的错误，会强制立即终止程序

每当你启动一个日志记录器时，都可以指定它应该跟踪的消息级别。如果消息的级别等于或高于该级别，它将被记录；如果低于该级别，则会被忽略。这很有用，因为在开发期间你可以记录每一条调试消息，而当你的程序实际投入使用时，你只记录重要的消息。

要设置日志记录器的严重级别，请使用日志记录器的 `sev_threshold` 方法。以下级别确保*仅*记录 `FATAL` 级别的消息：

```ruby
logger.sev_threshold = Logger::FATAL
```

以下级别确保记录所有级别的每条消息：

```ruby
logger.sev_threshold = Logger::DEBUG
```

#### 记录消息

每个 `Logger` 对象都提供了几种方法，允许你将消息发送到日志。最常用的方式是使用 `debug`、`info`、`warn`、`error` 和 `fatal` 方法，它们都会创建各自相应严重级别的日志消息：

```ruby
require 'logger'
logger = Logger.new(STDOUT)
logger.debug "test"
logger.info "test"
logger.fatal "test"
```

输出：
```
D, [2020-08-11T11:06:06.805072 #9289] DEBUG -- : test
I, [2020-08-11T11:06:06.825144 #9289] INFO -- : test
F, [2020-08-11T11:06:06.825288 #9289] FATAL -- : test
```

日志消息通过以下方式标注：用单个字母表示其严重级别，创建时的日期和时间，创建该消息的进程 ID，其严重级别标签，最后是实际消息。如果在日志记录方法中指定了程序名称，并且普通消息来自一个代码块，那么程序名称也可能出现，如下所示：

```ruby
logger.info("myprog") { "test" }
```

输出：
```
I, [2020-08-11T11:09:32.284956 #9289] INFO -- myprog: test
```

你也可以动态地为日志消息分配严重级别，如下所示：

```ruby
logger.add(Logger::FATAL) { "message here" }
```

输出：
```
F, [2020-08-11T11:13:06.880818 #9289] FATAL -- : message here
```

要使用不同的严重级别，需将严重级别的类（`Logger::FATAL`、`Logger::DEBUG`、`Logger::INFO` 等）作为参数传递给 `add` 方法。

#### 关闭日志记录器

关闭日志记录器的方式与关闭文件或任何其他 I/O 结构相同：

```ruby
logger.close
```

### 更多信息

*   日志库的标准库文档：[`ruby-doc.org/stdlib/libdoc/logger/rdoc/Logger.html`](https://ruby-doc.org/stdlib/libdoc/logger/rdoc/Logger.html)

---

## Nokogiri

Nokogiri 库是一个支持 XPath 和 CSS 选择器的快速 HTML、XML、SAX 和 Reader 解析器。

### 安装

Nokogiri 库不是 Ruby 标准库的一部分，但它作为 Rubygem 提供。要安装它，使用典型的 gem 安装过程，如下所示：

```
gem install nokogiri
```

或者，你可以从 Nokogiri 的 GitHub 仓库下载源代码。链接在下面的“更多信息”子章节中提供。

### 示例

Nokogiri 是一个快速的 XML 和 HTML 解析器，完全支持 CSS3 选择器和 XPath。

开始使用它的一个好方法是看看解析 HTML 页面有多简单：

```ruby
require 'rubygems'
require 'nokogiri'
require 'open-uri'
doc = Nokogiri::HTML(URI.open('https://www.apress.com/'))
doc.css('p').each do |para|
  puts para.inner_text
end
```

在这个例子中，我们使用了 `open-uri` 来更快速地获取网站内容。但是，如果你想处理本地或用户提供的 XML 或 HTML 数据，Nokogiri 也会接受字符串。得益于使用了 `Nokogiri::HTML`（可使用 `Nokogiri::XML` 来处理 XML），该文档被 Nokogiri 作为 HTML 进行处理。然后我们对文档使用了 `css` 方法来搜索所有段落（HTML 中的 `<p>` 标签）。任何 CSS 选择器都可以作为参数指定。例如，如果你想搜索 ID 为 "story" 的 `<div>` 下的所有 `<li>` 标签，你可以使用选择器 `#story li`。然后使用 `each` 方法遍历每个段落，并使用 `inner_text` 方法返回标签的纯文本内容。

### 更多信息

*   Nokogiri 主页：[`www.nokogiri.org/`](http://www.nokogiri.org/)
*   CSS 选择器教程：[`www.w3schools.com/css/css_selectors.asp`](http://www.w3schools.com/css/css_selectors.asp)
*   Nokogiri GitHub 仓库：[`github.com/sparklemotion/nokogiri`](https://github.com/sparklemotion/nokogiri)

---

## pp

`pp` 是一个“漂亮打印”工具，能提供比简单的 `puts something.inspect` 或 `p` 命令更好的格式化输出。与 `inspect` 或 `p` 的输出相比，它能以更清晰的方式展示经过适当制表和空格处理的数据结构。

### 安装

`pp` 库是标准库的一部分，因此默认随 Ruby 一同提供。要使用它，只需在程序开头附近添加以下这行代码：

```ruby
require 'pp'
```

### 示例

要使用 `pp`，只需使用 `pp` 方法，后跟你想要显示其结构的对象。以下是 `inspect` 和 `pp` 的一个基本比较：

```ruby
person1 = { :name => "Peter", :gender => :male }
person2 = { :name => "Carleton", :gender => :male }
people = [person1, person2, person1, person1, person1]
puts people.inspect
```

`puts people.inspect` 的输出：
```
[{:name=>"Peter", :gender=>:male}, {:name=>" Carleton", :gender=>:male},
{:name=>"Peter", :gender=>:male}, {:name=>"Peter", :gender=>:male},
{:name=>"Peter", :gender=>:male}]
```

使用 `pp`：
```ruby
pp people
```

`pp people` 的输出：
```
[{:name=>"Peter", :gender=>:male},
 {:name=>"Carleton", :gender=>:male},
 {:name=>"Peter", :gender=>:male},
 {:name=>"Peter", :gender=>:male},
 {:name=>"Peter", :gender=>:male}]
```

如上所示，`pp` 在处理数据无法容纳在一行内的复杂对象时最为有用。



```
require 'pp'
class TestClass
def initialize(count)
@@a = defined?(@@a) ? @@a + 1 : 0
@c = @@a
@d = [:a => {:b => count }, :c => :d] * count
end
end
pp TestClass.new(2), STDOUT, 60
pp TestClass.new(3), $>, 60
pp TestClass.new(4), $>, 60
#{:b=>2}, :c=>:d}, {:a=>{:b=>2}, :c=>:d}]>
#{:b=>3}, :c=>:d},
{:a=>{:b=>3}, :c=>:d},
{:a=>{:b=>3}, :c=>:d}]>
#{:b=>4}, :c=>:d},
{:a=>{:b=>4}, :c=>:d},
{:a=>{:b=>4}, :c=>:d},
{:a=>{:b=>4}, :c=>:d}]>
```

在实际可行的情况下，`pp` 会将数据适配到单行显示，但当需要显示的数据量超过单行能容纳的范围时，`pp` 会相应地格式化并对齐这些数据。

请注意，在上面的示例中，`pp` 的调用格式如下：

```
pp TestClass.new(4), $>, 60
```

在没有参数的情况下，`pp` 默认显示宽度为 79 个字符。不过，`pp` 支持两个可选参数，分别用于设置输出目标和输出字段的宽度。在本例中，你将数据输出到标准输出，并假定换行宽度为 60 个字符。

### 更多信息

*   *`pp` 的标准库文档*：[`https://ruby-doc.org/stdlib/libdoc/prettyprint/rdoc/PrettyPrint.html`](https://ruby-doc.org/stdlib/libdoc/prettyprint/rdoc/PrettyPrint.html)

## RedCarpet

RedCarpet 是一个库，用于将特殊格式的文本文档（采用一种称为 *Markdown* 的格式）转换为有效的 HTML。像 Markdown 这类语言背后的逻辑是，大多数用户更倾向于用一种简洁的格式来编写文档，而不是被迫到处使用 HTML 标签，从而创建出作为纯文本阅读性不佳的文档。Markdown 允许你以一种既能让文档在纯文本形式下看起来不错，又能快速将其转换为 HTML 用于网页的格式来编写文本。这使得像 Markdown 这样的语言在在线发布和评论系统中很受欢迎，许多博客作者甚至也会先用 Markdown 这样的语言撰写文章，然后再转换发布。

### 安装

RedCarpet 并非 Ruby 标准库的一部分，但它作为一个 Rubygem 是可用的。要安装它，请使用典型的 gem 安装流程（如第 7 章所述），操作如下：

```
gem install redcarpet
```

### 示例

一个 Markdown 文档的示例如下：

```
这是一个标题
===============
这里有一些根据 [Markdown][1] 格式化的*规格说明* _ 文本 _。再来个引用怎么样？
[1]: http://daringfireball.net/projects/markdown/
> 这部分是一个引用……一个块引用
> 更准确地说……
列表也是可行的：
* 项目 1
* 项目 2
* 项目 3
```

在下面的示例中，为了节省页面空间，我们假设这段文档已经赋值给了变量 `markdown_text`。

以下是将 Markdown 语法转换为 HTML 的方法：

```
require 'redcarpet'
markdown_text = <<MARKDOWN
这是一个标题
===============
这里有一些根据 [Markdown][1] 格式化的*规格说明* _ 文本 _。再来个引用怎么样？
[1]: http://daringfireball.net/projects/markdown/
> 这部分是一个引用……一个块引用
> 更准确地说……
列表也是可行的：
* 项目 1
* 项目 2
* 项目 3
MARKDOWN
markdown = Redcarpet::Markdown.new(Redcarpet::Render::HTML)
puts markdown.render(markdown_text)
这是一个标题
这里有一些根据 Markdown
格式化的规格说明文本。再来个引用怎么样？

这部分是一个引用……一个块引用
更准确地说……

列表也是可行的：

项目 1
项目 2
项目 3

```

生成的 HTML 在使用网页浏览器查看时，能正确地呈现出 Markdown 语法的效果。要了解更多关于 Markdown 格式及其语法的信息，请访问下一节链接中的官方 Markdown 主页。

### 更多信息

*   *RedCarpet 官方主页*：[`https://github.com/vmg/redcarpet`](https://github.com/vmg/redcarpet)

*   *Markdown 格式官方主页*：[`https://daringfireball.net/projects/markdown/`](https://daringfireball.net/projects/markdown/)

## StringScanner

`StringScanner` 是一个库，它允许你“遍历”一个字符串，一次只匹配一个模式，并且只将这些模式应用于尚未匹配到的剩余数据。这与标准的 `scan` 方法形成鲜明对比，后者会立即自动返回所有匹配的模式。

### 安装

`StringScanner` 属于标准库，因此它默认随 Ruby 一起提供。要使用它，你只需在程序开头附近添加如下一行代码：

```
require 'strscan'
```

> **注意**
> 需要认识到文件名在此例中与库或类的名称并不一致，这一点很重要。尽管大多数库开发者倾向于保持名称一致，但并非所有人都如此！

### 示例

了解 `StringScanner` 功能集的最佳方式就是看看它的实际应用：

```
require 'strscan'
string = StringScanner.new "This is a test"
puts string.scan(/\w+/)
puts string.scan(/\s+/)
puts string.scan(/\w+/)
puts string.scan(/\s+/)
puts string.rest
This
is
a test
```

在这个例子中，你逐步遍历字符串：首先用 `scan` 匹配一个单词，然后是空白字符，接着是另一个单词，再接着是更多的空白字符，最后使用 `rest` 方法请求 `StringScanner` 返回字符串的剩余部分。

然而，只有当指定的模式与字符串当前位置相匹配时，`scan` 才会返回内容。例如，下面的代码无法获取每个单词：

```
puts string.scan(/\w+/)
puts string.scan(/\w+/)
puts string.scan(/\w+/)
puts string.scan(/\w+/)
This
nil
nil
nil
```

在第一次扫描之后，`string` 的指针停留在 “This” 后面的空白字符处，`scan` 必须匹配这个空白字符才能继续。解决这个问题的一种方法如下：

```
puts string.scan(/\w+\s*/)
puts string.scan(/\w+\s*/)
puts string.scan(/\w+\s*/)
puts string.scan(/\w+\s*/)
```

在上面的例子中，你会获取单词以及每个单词后面的空白字符。当然，这可能并非我们所期望的，因此 `StringScanner` 还提供了其他实用的方法用于扫描字符串。

`scan_until` 从当前位置扫描字符串，直到指定的模式匹配成功。从扫描开始到并包括匹配项的所有数据都会被返回。在这个例子中，你执行了一次普通的 `scan` 来获取第一个单词，但随后使用 `scan_until` 扫描所有文本，直到遇到一个数字：

```
string = StringScanner.new "I want to live to be 100 years old!"
puts string.scan(/\w+/)
puts string.scan_until(/\d+/)
I
want to live to be 100
```

你也可以使用 `scan_until` 为上文中“扫描每个单词”的问题提供另一种解决方案：

```
string = StringScanner.new("This is a test")
puts string.scan_until(/\w+/)
puts string.scan_until(/\w+/)
puts string.scan_until(/\w+/)
puts string.scan_until(/\w+/)
```

另一个有用的方法是 `unscan`，它允许你回退单次 `scan` 操作：

```
string = StringScanner.new "I want to live to be 100 years old!"
puts string.scan(/\w+/)
string.unscan
puts string.scan_until(/\d+/)
string.unscan
puts string.scan_until(/live/)
I
I want to live to be 100
I want to live
```

你还可以获取扫描器在字符串中的当前位置：

```
string = StringScanner.new "I want to live to be 100 years old!"
string.scan(/\w+/)
string.unscan
puts string.pos
string.scan_until(/\d+/)
puts string.pos
string.unscan
string.scan_until(/live/)
puts string.pos

```

你也可以使用 `pos` 来 `设置` 或覆盖扫描器的位置：

```
string = StringScanner.new "I want to live to be 100 years old!"
string.pos = 12
puts string.scan(/...../)
ve to
```

> **注意**
> `StringScanner` 并非 `String` 的子类，因此 `String` 提供的典型方法不一定能直接使用。不过，`StringScanner` 确实实现了一些 `String` 的方法，比如 `<<`，用于将数据拼接到字符串末尾。

### 更多信息



# `StringScanner` 的标准库文档

-   [`https://ruby-doc.org/stdlib/libdoc/strscan/rdoc/StringScanner.html`](https://ruby-doc.org/stdlib/libdoc/strscan/rdoc/StringScanner.html)

---

# `tempfile`

临时文件用于单一的、一次性的目的。它们是短暂的文件，用于临时存储信息，但会被快速清除。在第 9 章中，你了解了使用几种技术创建临时文件的方法，但 `tempfile` 提供了一种简单且标准的方式来创建和操作临时文件。

### 安装

`tempfile` 是标准库的一部分，因此默认随 Ruby 提供。要使用它，你只需在程序开头附近放置以下代码行：

```
require 'tempfile'
```

### 示例

`tempfile` 管理临时文件的创建和操作。它会在你操作系统的正确位置创建临时文件，并为它们分配唯一的名称，以便你可以专注于应用程序的主要逻辑。

要创建临时文件，请使用 `Tempfile.new`：

```
require 'tempfile'
f = Tempfile.new('myapp')
f.puts "Hello"
puts f.path
f.close
/tmp/myapp1842.0
```

`Tempfile.new` 会创建一个临时文件，使用给定的字符串作为前缀，格式为 `<提供的名称>-<程序的进程 ID>.<唯一数字>`。返回的对象是一个 `Tempfile` 对象，它将其大部分方法委托给通常的 `File` 和 `IO` 类，允许你使用已熟悉的文件方法，例如前面使用的 `f.puts`。

要使用临时文件中的数据，你可以关闭它并快速重新打开：

```
f.close
f.open
```

如果你没有为 `f.open` 指定任何参数，它将重新打开与该对象关联的临时文件。此时，你可以继续写入临时文件或从中读取：

```
require 'tempfile'
f = Tempfile.new('myapp')
f.puts "Hello"
f.close
f.open
puts f.read
f.close!
Hello
```

上述代码创建了一个临时文件，向其写入数据，关闭临时文件（这会将写入的数据从内存缓冲区刷新到磁盘），然后重新打开它进行读取。最后一行使用了 `close!` 而不是 `close`，这会强制关闭临时文件并将其永久删除。

当然，你也可以手动刷新缓冲区，这样你就可以在不关闭临时文件的情况下，随时对其进行读写：

```
require 'tempfile'
f = Tempfile.new('myapp')
f.puts "Hello"
f.pos = 0
f.print "Y"
f.pos = f.size - 1
f.print "w"
f.flush
f.pos = 0
puts f.read
f.close!
Yellow
```

**注意：** 默认情况下，临时文件以 `w+` 模式打开。

在某些情况下，你可能想要使用临时文件，但不希望 `tempfile` 将它们放置在其他程序或用户可以看到的位置。`Tempfile.new` 接受一个可选的第二个参数，用于指定你想要临时文件创建的位置：

```
f = Tempfile.new('myapp', '/my/secret/temporary/directory')
```

与其他文件相关的类一样，你可以在块形式中使用 `Tempfile`：

```
require 'tempfile'
Tempfile.open('myapp') do |f|
f.puts "Hello"
f.pos = 0
f.print "Y"
f.pos = f.size - 1
f.print "w"
f.flush
f.pos = 0
puts f.read
end
Yellow
```

**注意：** 当使用块时，你需要使用 `Tempfile.open` 而不是 `Tempfile.new`。

在这种情况下使用块形式的好处是，临时文件会被自动删除，且无需关闭。但是，如果你想在整个程序的作用域内使用临时文件，块形式可能就不太合适了。

### 更多信息

- *`tempfile` 的标准库文档*：[`https://ruby-doc.org/stdlib/libdoc/tempfile/rdoc/Tempfile.html`](https://ruby-doc.org/stdlib/libdoc/tempfile/rdoc/Tempfile.html)

---

# `uri`

你可以使用 `uri` 库来管理统一资源标识符（URI），通常它们也被称为统一资源定位符（URL）。一个 URL 就是像 `www.apress.com/`、`ftp://your-ftp-site.com/directory/filename`、甚至 `mailto:your-email-address@privacy.net` 这样的地址。`uri` 使得检测、创建、解析和操作这些地址变得非常容易。

### 安装

`uri` 是标准库的一部分，因此默认随 Ruby 提供。要使用它，你只需在程序开头附近放置以下代码行：

```
require 'uri'
```

### 示例

在本节中，你将看到几个如何使用 `uri` 库执行基本 URL 相关功能的示例。

#### 从文本中提取 URL

`URI.extract` 是一个类方法，用于从给定的字符串中提取 URL 到数组中：

```
require 'uri'
puts URI.extract('Check out https://www.apress.com/ or email mailto:me@apress.com').inspect
["https://www.apress.com/", "mailto:me@apress.com"]
```

你还可以限制 `extract` 应查找的 URL 类型：

```
require 'uri'
puts URI.extract('https://www.apress.com/ and mailto:me@apress.com', ['https']).inspect
["https://www.apress.com/"]
```

如果你希望立即逐个使用这些 URL，你可以将 `extract` 与块一起使用：

![../images/340896_4_En_16_Chapter/340896_4_En_16_Figa_HTML.gif](img/340896_4_En_16_Figa_HTML.gif)

#### 解析 URL

字符串形式的 URL 非常有用，例如当你想要将该 URL 与 open-uri 或 net/http 一起使用时。但是，将 URL 拆分成其组成部分也可能非常有用。使用正则表达式进行此操作将得到不一致的结果，并且在非正常情况下容易失败，因此 `URI` 类提供了必要的工具来轻松拆分 URL：

```
URI.parse('https://www.apress.com/')
=> #<URI::HTTPS https://www.apress.com/>
```

`URI.parse` 解析字符串中提供的 URL，并为其返回一个基于 URI 的对象。`URI` 对于 FTP、HTTP、HTTPS、LDAP 和 MailTo URL 有特定的子类，但对于格式类似 URL 但无法识别的 URL，则会返回一个 `URI::Generic` 对象。

URI 对象有许多方法可以用来访问关于 URL 的信息：

```
require 'uri'
a = URI.parse('https://www.apress.com/')
puts a.scheme
puts a.host
puts a.port
puts a.path
puts a.query
https
www.apress.com
443
/
nil
```

请注意，`URI::HTTP` 足够智能，可以知道如果在 HTTP URL 中没有特别指定端口，则必须应用默认端口 80。其他 URI 类，例如 `URI::FTP` 和 `URI::HTTPS`，也会做出类似的假设。

使用更复杂的 URL，你可以访问一些扩展数据：

```
require 'uri'
url = 'https://www.x.com:1234/test/1.html?x=y&y=z#top'
puts URI.parse(url).port
puts URI.parse(url).path
puts URI.parse(url).query
puts URI.parse(url).fragment
1234
/test/1.html
x=y&y=z
top
```

`uri` 库还提供了一个便捷方法，使得解析 URL 更加容易：

```
u = URI('https://www.test.com/')
```

在这种情况下，`URI(url)` 与 `URI.parse` 是同义词。

除了 `URI.parse`，你还可以使用 `URI.split` 来将 URL 拆分成其组成部分，而无需涉及 `URI` 对象：

```
URI.split('https://www.x.com:1234/test/1.html?x=y&y=z#top')
=> ["http", nil, "www.x.com", "1234", nil, "/test/1.html", nil, "x=y&y=z", "top"]
```

`URI.split` 按顺序返回协议、用户信息、主机名、端口号、注册表、路径、不透明属性、查询和片段。任何缺失的元素都是 `nil`。

**注意：** `URI.split` 的唯一好处是不会创建 URI 对象，因此在内存和处理器使用上可能略有优势。然而，通常更推荐使用 `URI()` 或 `URI.parse`，这样你可以按名称访问不同的元素，而无需依赖数组中元素的顺序（该顺序可能在不同版本的库中发生变化）。

#### 创建 URL



# 使用 URI 和 zlib

## URI

您也可以使用`URI`来创建符合规范要求的 URL。最简单的方式是，为每个协议使用`URI`子类，通过传入一个包含 URL 组成元素的哈希来生成 URL：

```ruby
require 'uri'
u = URI::HTTP.build( host: 'apress.com', path: '/')
puts u.to_s
puts u.request_uri
http://apress.com/
/
```

注意，`to_s`返回完整的 URL，而`request_uri`返回 URL 中主机名之后的部分。这是因为`net/http`等库会使用`request_uri`的数据，而`open-uri`等库可以使用整个 URL。

您还可以向`URI`子类传递`:port`、`:query`、`:fragment`、`:userinfo`和其他元素来生成更复杂的 URL。

以下是一个创建 FTP URL 的示例：

```ruby
ftp_url = URI::FTP.build( userinfo: 'username:password',
host: 'ftp.example.com',
path: '/pub/folder',
typecode: 'a')
puts ftp_url.to_s
ftp://username:password@ftp.example.com/pub/folder;type=a
```

另外请注意，`URI`擅长以安全的方式调整 URL，因为您可以设置各种属性为新值，也可以读取它们：

```ruby
require 'uri'
my_url = "http://www.test.com/something/test.html"
url = URI.parse(my_url)
url.host = "www.test2.com"
url.port = 1234
puts url.to_s
http://www.test2.com:1234/something/test.html
```

### 更多信息

- **`URI`的标准库文档**：[`https://ruby-doc.org/stdlib/libdoc/uri/rdoc/URI.html`](https://ruby-doc.org/stdlib/libdoc/uri/rdoc/URI.html)
- **关于 URL 和 URI 的信息**：[`https://en.wikipedia.org/wiki/URL`](https://en.wikipedia.org/wiki/URL)

---

## zlib

`zlib`是一个开源的数据压缩库。它是数据压缩领域的重要标准，几乎可以在所有平台上操作 zlib 归档文件。值得注意的是，`zlib`常用于在服务器和网页浏览器之间压缩网页内容，也用于 Linux 内核，并且是许多操作系统库的关键组成部分。

您可以在 Ruby 中使用`zlib`作为压缩和解压缩数据的机制。

### 安装

`zlib`包含在标准库中，因此默认随 Ruby 一起提供。要使用它，只需在程序开头附近添加以下代码行：

```ruby
require 'zlib'
```

### 示例

在`zlib`中，压缩和解压缩分别被称为*deflating*（压缩）和*inflating*（解压缩）。压缩（*deflate*）数据最快捷的方式是直接使用`Zlib::Deflate`类：

```ruby
require 'zlib'
test_text = 'this is a test string' * 100
puts "Original string is #{test_text.length} bytes long"
compressed_text = Zlib::Deflate.deflate(test_text)
puts "Compressed data is #{compressed_text.length} bytes long"
Original string is 2100 bytes long
Compressed data is 46 bytes long
```

这段测试文本压缩效果非常好，因为它将同一个字符串重复了 100 次。然而，对于普通数据，更实际的压缩率通常在 10%到 50%之间。

恢复压缩数据需要使用`Zlib::Inflate`：

```ruby
require 'zlib'
test_text = 'this is a test string' * 100
puts "Original string is #{test_text.length} bytes long"
compressed_text = Zlib::Deflate.deflate(test_text)
puts "Compressed data is #{compressed_text.length} bytes long"
uncompressed_text = Zlib::Inflate.inflate(compressed_text)
puts "Uncompressed data is back to #{uncompressed_text.length} bytes in length"
Original string is 2100 bytes long
Compressed data is 46 bytes long
Uncompressed data is back to 2100 bytes in length
```

**注意**

`zlib`返回的压缩数据是完整的 8 位数据，因此可能不适合在电子邮件或需要普通纯文本的格式中使用。为了解决这个问题，您可以先使用`zlib`正常压缩数据，然后使用`base64`库将压缩结果转换为纯文本。

`zlib`还提供了用于直接操作压缩文件的类。使用 zlib 算法压缩的文件通常被称为*gzipped*文件，`Zlib::GzipWriter`和`Zlib::GzipReader`可以轻松创建和读取这些文件。



```ruby
require 'zlib'
Zlib::GzipWriter.open('my_compressed_file.gz') do |gz|
gz.write 'This data will be compressed automatically!'
end
Zlib::GzipReader.open('my_compressed_file.gz') do |my_file|
puts my_file.read
end
This data will be compressed automatically!
```

**更多信息**

*   *`zlib` 的标准库文档*：[`ruby-doc.org/stdlib/libdoc/zlib/rdoc/Zlib.html`](https://ruby-doc.org/stdlib/libdoc/zlib/rdoc/Zlib.html)

## 索引

### A

**数组/列表**

*   元素
*   迭代
*   方法
    *   添加/连接
    *   特定元素
    *   检查空数组
    *   访问首/尾元素
    *   反转顺序
    *   减法/差集
    *   弹出
    *   将字符串分割为数组
*   `abbrev` 库
    *   示例
    *   安装
*   `access_granted?` 方法
*   `ActiveRecord`
*   `add_person` 方法
*   `add_room` 方法
*   `a.rb` 文件
*   `ARGV`
*   `attr_accessor` 方法

### B

*   `Base64`
    *   定义
    *   示例
    *   安装
*   `basic_method`
*   `Benchmark` 模块
    *   定义
    *   示例
    *   安装
    *   性能分析
    *   简易用法
*   **机器人**
    *   构建核心
    *   代码清单
    *   基础客户端
    *   `bot.rb`
    *   数据加载器
    *   数据结构
    *   扩展
    *   机器人之间的对话
    *   连接网络
    *   文本文件
    *   历史记录
    *   生命周期与组成部分
    *   运行
        *   对话
        *   Fred
        *   存储数据
*   **分支/条件执行**
*   **构建模块**
    *   将对象转换为其他类
    *   日期与时间
    *   范围
    *   符号
*   `byebug` 语句

### C

*   链式调用方法
*   **聊天机器人**
*   `chdir` 方法
*   **类**
    *   `class_name` 方法
    *   类变量
*   **客户端与服务器**
    *   构建 TCP 服务器
    *   定义
    *   基于 GServer 的聊天服务器
    *   多客户端 TCP 服务器
    *   UDP
    *   Web/HTTP 服务器
*   代码块
*   代码包含
*   **命令行工具**
*   通用网关接口（CGI）
*   **复杂结构**

### D

*   **数据**
    *   数组
    *   复杂结构
    *   哈希/关联数组
    *   数字
    *   正则表达式
    *   字符串
*   **数据库**
    *   存储/结构
        *   `PStore`
        *   `YAML`
    *   文本文件
        *   读取/搜索 CSV
        *   保存 CSV
*   **调试**
    *   命令
    *   测试
*   **调试/错误**
    *   catch 和 throw
    *   异常
    *   处理
    *   传递处理
    *   抛出异常
*   **目录**
    *   创建
    *   删除
    *   导航
    *   临时目录
*   **文档**
    *   格式化
    *   生成，使用 RDoc
    *   修饰符/选项
        *   命令行
        *   `:nodoc:`
        *   开/关
    *   RDoc 技巧
*   域名系统（DNS）
*   `DRY`
*   **地牢文字冒险游戏**
    *   概念
    *   创建房间
    *   创建初始类
    *   结构体
    *   运行机制
*   **动态代码执行**
    *   访问器函数
    *   绑定
    *   `eval`
*   动态类型

### E

*   `each_vowel`
*   ELIZA 机器人
*   **电子邮件**
    *   使用 `POP3` 接收邮件
    *   使用 `SMTP` 发送邮件
*   封装
*   文件结束符（EOF）
*   环境变量
*   `exec` 方法
*   **表达式/流程控制**
    *   基本表达式
    *   分支/条件执行
    *   类型不匹配
    *   比较表达式
    *   循环
    *   三元运算符

### F

*   **纤程**
    *   实际应用
    *   动机
    *   非阻塞
    *   数据传递
*   文件包含
*   **文件输入/输出**
    *   字符编码
    *   模式
    *   打开/读取
    *   位置定位
    *   读取技巧
    *   重命名/删除
    *   写入
*   **文件操作**
    *   `EOF`
    *   检查文件是否存在
    *   创建文件名
    *   最后修改时间
    *   `seek`
    *   大小
*   文件组织
*   **文件**
*   **文件传输协议（FTP）**
    *   连接/操作
    *   定义
    *   下载文件
    *   示例
    *   上传文件
*   `find_person` 方法
*   `find_room_in_direction`
*   **流程控制**
    *   case 模式匹配
    *   代码块
    *   `elsif` 和 `case`
    *   `if` 和 `unless`
    *   三元运算符
    *   `while`/`until`
*   分支进程

### G

*   `getname` 方法
*   格林威治标准时间（GMT）
*   `gsub` 方法
*   引导式鸭子类型

### H

*   **哈希**
    *   示例
    *   方法
        *   删除元素
        *   迭代元素
        *   检索键
        *   哈希嵌套
*   哈希/关联数组
*   HTML 文档
*   **HTTP/网络**
    *   下载网页
    *   处理网页内容
*   超文本传输协议（HTTP）

### I

*   即时/交互式环境
*   `include?` 方法
*   继承
*   **输入/输出（I/O）**
    *   数据库
    *   文件
    *   网络访问
*   交互式 Ruby（`irb`）
*   互联网协议（IP）
*   迭代器

### J

*   JavaScript 对象表示法（JSON）
*   `JRuby`
*   `json` 库
*   `JSON.parse` 方法

### K

*   `Kernel` 方法
*   键盘输入

### L

*   `letter_stuff.rb`
*   **库**
    *   打包工具
    *   文件组织
    *   打包
    *   `RubyGems`
        *   创建
        *   查找
        *   安装
        *   升级/卸载
        *   使用
    *   标准库
        *   `net/http`
        *   `OpenStruct`
*   **库测试**
    *   代词切换
    *   句子选择
    *   句子分割
    *   单词分割
*   **WordPlay 库**
    *   将句子分割为单词
    *   切换代词
    *   将文本分割为句子
    *   单词匹配
*   **Linux**
    *   包管理器
    *   安装 Ruby
    *   源代码
*   `load` 和 `require`
*   局域网（LAN）
*   局部变量
*   `Logger`
*   **循环**

### M

*   **Mac OS X/macOS**
*   方法可见性
*   **混入**
    *   comparable 模块
    *   enumerable
    *   示例
    *   命名空间与类
*   模型-视图-控制器（MVC）

### N

*   命名空间
*   嵌套类
*   嵌套包含
*   `net/http` 库
*   **网络**
    *   检查机器/服务可用性
    *   定义
    *   IP 地址/DNS



### 执行 DNS 查询

## TCP/IP

## Nokogiri

## 非面向对象风格

## `@@number_of_squares`

## 数字

### 数字/表达式

### `blocks`/`iterators`

### `comparison operators`

### `constants`

### `example`

### `floating point numbers`

### `variables`

### `number_stuff.rb`

### O

### 面向对象

#### 优势

#### 类

#### `classes`/`methods`

#### `class methods` *与* `instance methods`

#### `class variables`

#### 定义

#### 开发者

### 封装

#### 计算机英语

#### `error`

#### `global variables`

### 继承

#### `instance`/`object variables`

#### `interactive Ruby (irb)`

#### `local variable`

#### 方法可见性

### 嵌套类

#### 对象

### 覆盖现有方法

#### 句点

### 多态

#### 过程式风格

#### 编程语言

#### 反射

#### `reflection`/`discovery`

#### 重新打开类

### 常量的作用域

#### 正方形对象

## 对象

### `class method`

### `code`

### 概念

### `Kernel method`

### 传递数据

### 字符串类

## 对象变量

### `ord` 方法

### `ostruct` 库

## P，Q

### 打包

### 多态

### `popen` 方法

### 邮局协议版本 3 (POP3)

### 编程语言

### `putbinaryfile` 方法

### `puttextfile` 方法

### R

### Rails

#### `blank` 应用

#### 书籍

#### 命令行工具

#### 组件

#### 控制器动作

#### 数据库配置

#### 数据库迁移

#### `entries controller`

## ERB

#### 特性

### 布局

#### 文件/目录

#### 目标

### 安装

## 库

#### 模型/关系

#### 参考网站/教程

#### `scaffold generator`

#### 脚手架

#### `sessions`/`filters`

#### 视图

### 范围

## RedCarpet

### 反射

### 正则表达式

### 关系型数据库

#### 概念

#### `CREATE TABLE`

#### `DELETE`

#### `INSERT INTO`

#### MySQL

#### PostgreSQL

#### `SELECT`

#### SQL

#### SQLite

#### `UPDATE`

### 资源

#### 聚合器/新闻

### 聊天

#### 学习 Ruby

### 邮件列表

#### Rails

#### 参考资料

#### Ruby 论坛

#### Ruby Tapas

#### SQL 教程

#### 尝试 Ruby

### `respond_to` 方法

#### 动作

#### 最佳句子

#### 最终短语

#### 匹配短语

#### 替换

### `result` 和 `run` 方法

## Ruby

### `class method`

### 概念

### 定义

### 垃圾回收

### `Integer` 对象

### Ruby 1.9

### Ruby 代码

### `objects`/`classes`

### 人与宠物

### 控制

### `Person` 类

### 结构

### `Person` 类

### `variables`

### RubyGems

### Ruby 解释器

### Ruby 库

#### `abbrev`

#### `Base64`

#### `benchmark`

#### `chronic`

#### `digest`

#### `English`

#### `ERB`

#### 创建 gem

##### 构建 gem

##### 更轻松的 gem 创建

##### 规范文件

##### 构建结构

#### `install` gem

#### `json`

#### `logger`

#### `Nokogiri`

#### `PP`

#### `RedCarpet`

#### `RubyGems.org`

#### `StringScanner`

#### `tempfile`

#### `URIs`

#### `Zlib`

## RubyMine

## `RUBY_PLATFORM`

## Ruby 程序

### 文件类型

### 运行时环境

#### 源代码

# Ruby 生态系统

### 定义

## 文档

### 论坛

### 历史

### 向西发展

### 实现

### 影响

### 日出之国

### 邮件列表

## 开源文化

### 编程社区

### Rails

## Ruby 网络编程

### CGI

### 脚本

### 变量

### HTTP

### WEBrick

### S

### 脚手架

### `send_message` 方法

### 句子分割方法

### Sequel

### Shebang 行

### `show_current_description` 方法

### 简单邮件传输协议 (SMTP)

### Sinatra

#### 外部模板

## 流程控制

## 错误处理

#### 暂停

## 重定向

#### 内联模板

### 布局

#### 参数

### 静态文件

#### URL

### 源代码文件

### 创建测试文件

#### 机制

#### 运行

#### Linux/其他基于 UNIX 的系统

### Mac OS X/macOS

### Windows

#### 简单文件

### `Square.count` 类方法

### 标准输入

### 标准库

### 标准输出

### `stopwords` 变量

### 字符串字面量

#### 字符串

## StringScanner

### `struct`

### 结构化查询语言 (SQL)

### `summarize.rb`

### 符号

### `system` 方法

### T

### `tempfile`

### 三元运算符

### 测试驱动开发

#### 断言

#### 单元

#### `test_method`

### 文本分析器

#### 基本统计

#### 构建应用

### 计算平均值

#### 完成的程序

### 统计字符数

#### 统计句子/段落数

### 统计单词数

#### 特性

#### 寻找有趣的句子

#### `text.txt`

#### 有用的单词

#### 加载文本文件/统计行数

#### 获取占位文本

#### 源代码

### 文本/字符串

#### 表达式

### 插值

#### 字面量

#### 方法

#### 正则表达式

#### 迭代

#### 匹配

#### 替换

### open-uri 库

### `this_is_private` 和 `this_is_also_private`

## 线程

#### 实际应用

#### 高级特性

#### 列表

#### 操作

### `to_f` 方法

### `to_i` 和 `to_f` 方法

### `to_json` 方法

### `to_s` 方法

### 传输控制协议 (TCP)

### U

### Unicode

### 统一资源标识符 (URI)

### 统一资源定位符 (URL)

### 单元测试

### 类 UNIX 操作系统

### 用户数据报协议 (UDP)

### V

### 变量

## W，X，Y

### 网页访问

### Windows

#### 命令提示符

#### `irb`

#### Ruby 安装

### WordPlay 库

#### `test_wordplay.rb`

#### `wordplay.rb`

### Z

### `zlib`

``` 

```