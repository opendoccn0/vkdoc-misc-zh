# DELETE /entries/1.json

```ruby
def destroy
  @entry.destroy
  respond_to do |format|
    format.html { redirect_to entries_url, notice: '条目已成功删除。' }
    format.json { head :no_content }
  end
end
```

```ruby
private

# 使用回调来共享各动作之间的公共设置或约束条件。
def set_entry
  @entry = Entry.find(params[:id])
end

# 仅允许通过一组受信任的参数。
def entry_params
  params.require(:entry).permit(:title, :content)
end
```

这段代码展示了 Ruby 控制器是作为继承自 `ApplicationController`（位于 `app/controllers/application_controller.rb`）的类实现的，而 `ApplicationController` 又继承自 Rails 的核心类 `ActionController::Base`。

当用户尝试访问 `entries` 控制器的 `index` 方法时，控制权被委托给 `EntriesController` 类中的 `index` 方法（或称动作），该方法单独展示如下：

```ruby
# GET /entries
# GET /entries.json
def index
  @entries = Entry.all
end
```

这段代码就其功能而言非常简单。它使用 `@entries = Entry.all` 收集数据库中所有的 `Entry` 对象（由 `entries` 表中的行表示）。

`Entry` 是模型类，模型继承自 `ApplicationRecord`，而 `ApplicationRecord` 继承自 `ActiveRecord::Base`，后者提供了适用于在该模型关联表中导航和查找数据的方法。因此，`Entry.all` 会返回 `entries` 表中的所有行（作为对象），并将它们作为数组放入 `@entries` 中。

紧接着，Rails 会自动知道要渲染正确的模板来显示条目。接下来我们来看看它的工作方式。

## 视图与嵌入式 Ruby（ERB）

现在让我们来看一下上一节中研究的索引控制器动作对应的视图。视图模板位于 `app/views/entries/index.html.erb`：

```erb
<h1>条目</h1>

<table>
  <tr>
    <th>标题</th>
    <th>内容</th>
  </tr>

  <% @entries.each do |entry| %>
    <tr>
      <td><%= entry.title %></td>
      <td><%= entry.content %></td>
    </tr>
  <% end %>
</table>
```

如果你熟悉 Ruby 和 HTML，你会注意到这个视图本质上是 HTML 中嵌入了 Ruby（Ruby 代码位于 `<%` 和 `%>` 标签之间）。在 Ruby 和 Rails 的术语中，这被称为 `ERB` 模板。

> **注意**：`ERB` 模板的文件扩展名是 `.erb`。基于 HTML 的模板在 Rails 中通常使用双扩展名 `.html.erb`。这种命名约定允许你拥有许多根名称相同但响应类型不同的 erb 文件。

列表视图的核心部分包含以下代码：

```erb
<% @entries.each do |entry| %>
  <tr>
    <td><%= entry.title %></td>
    <td><%= entry.content %></td>
  </tr>
<% end %>
```

这个视图代码导致页面的主要动态部分被渲染：即实际的条目列表。有几个关键点需要注意。整个部分是对 `@entries` 的每个元素进行循环（使用 `@entries` 的 `each` 方法和一个代码块）。你应该记得，你的控制器代码将数据库中的 `Entry` 对象放入了 `@entries` 数组中，所以视图代码会遍历每个元素（即每个条目）。接下来，两个表格列（使用 `<td>` HTML 标签）分别显示当前条目的标题和内容。这是通过 `<%= entry.title %>` 和 `<%= entry.content %>` 代码块实现的。位于 `<%=` 和 `%>` 标签内的表达式会被解释并替换到最终的 HTML 输出中。

在条目的数据显示完成后，你会看到以下内容：

```erb
<%= link_to '查看', entry %>
<%= link_to '编辑', edit_entry_path(entry) %>
<%= link_to '删除', entry, method: :delete, data: { confirm: '确定要删除吗？' } %>
```

需要关注的重要部分是 `link_to` 方法的调用。`link_to` 是 Rails 提供的一个特殊方法，用于生成指向应用程序内其他控制器和/或动作的 HTML 链接。让我们看看第一行：

视图中一般的 Ruby 代码位于 `<%` 和 `%>` 标签内，而那些会产生需要在文档中渲染的内容（即在网页上显示的内容）的 Ruby 代码则被包含在 `<%=` 和 `%>` 标签内（如之前的 `<%= entry.title %>` 列）。`link_to` 方法接受用于链接的文本，然后接受指定链接去向的参数。

在 `<%= link_to '查看', entry %>` 这个例子中，`link_to` 假定由于传入了一个 `entry` 对象，因此你想链接到只显示该条目的页面——具体来说就是 `/entries/[条目的 id]`。在第二个例子 `<%= link_to '编辑', edit_entry_path(entry) %>` 中，使用了 `edit_entry_path` 快捷方法（以 `entry` 对象作为参数）来提供参数哈希，以链接到 `/entries/[条目的 id]/edit`。最后一个例子 `<%= link_to '删除', entry, method: :delete, data: { confirm: '确定要删除吗？' } %>` 提供了 `entry` 对象（与"查看"版本一样），但使用了 `method` 参数指定了 HTTP `DELETE` 方法，因此 `link_to` 足够智能，能够意识到在这种情况下你希望将链接指向 `entries` 控制器的 `destroy` 方法。

然而，除了这些快捷方式之外，我们来看看如何直接操作 `link_to` 的参数以获得你想要的结果。

让我们回顾一下各种 `link_to` 示例的生成输出（假设 `entry` 变量中存在一个基本的 `Entry` 对象）：

```ruby
link_to '查看', entry
# => <a href="/entries/1">查看</a>

link_to '编辑', edit_entry_path(entry)
# => <a href="/entries/1/edit">编辑</a>

link_to '删除', entry, method: :delete, data: { confirm: '确定要删除吗？' }
# => <a data-confirm="确定要删除吗？" rel="nofollow" data-method="delete" href="/entries/1">删除</a>
```

```erb
<%= link_to 'Show', entry %>
<%= link_to 'Show', :id => entry.id %>
Example Entry
<%= link_to 'Show', :id => entry.id %>
Show
```

理解这些示例的工作原理至关重要，因为 Rails 渲染的视图中的许多元素（无论是用于生成链接、包含图片，还是创建用于将数据提交回应用的表单）都会包含此类模式。

在此阶段，您可能会疑惑为什么不能直接在视图中编写所需的 HTML 并手动构建链接，例如：

```html
<a href="/entries/1">Show</a>
```

而不是使用：

```erb
<%= link_to 'Show', :id => entry.id %>
```

简单的答案是*您可以这样做*！然而，从风格上讲，Rails 开发者更喜欢让 Rails 的*辅助方法*（例如 `link_to`）来完成组装将来可能需要更改的 HTML 片段的工作。例如，将来您可能会出于某种原因选择将 URL 中的“entries”部分改为“entry”，而使用 Rails 您可以通过修改应用的路由来实现这一点。辅助方法（如 `link_to`）生成的链接会自动反映新的约定，而如果您像之前那样使用 HTML 硬编码，则需要在视图中进行大量的搜索和替换工作！

## 模型与关系

到目前为止，您的应用只有一个与日记条目相关的模型 `Entry`。然而，ActiveRecord 库提供的一个主要好处是能够轻松地在模型之间建立关系。例如，您可以创建另一个名为 `User` 的模型，用于关联系统中能够发布日记条目的不同用户。

ActiveRecord 和模型关系（也称为`关联`）的深度足以并且确实占据整本书的篇幅，因此超出了本介绍的范围。但在本节中，我们将看一个关于 ActiveRecord 模型如何相互关联的基本示例。

在本章的前面部分，您已经了解了 ActiveRecord 对象在基本层面上的工作方式，例如：

```ruby
entry = Entry.find(1)
entry.title = 'Title of the first entry'
entry.save
```

数据库中的列成为您可以在对象上获取和设置的属性，然后您可以使用对象的 `save` 方法将这些对象保存回数据库。

如果您想实际查看前面的示例，请尝试使用 Rails 控制台。与 `irb` 类似，Rails 控制台允许开发者运行命令。与 `irb` 不同的是，Rails 控制台会加载整个 Rails 环境，以便您可以访问项目中的所有代码。运行控制台很简单。使用终端，进入 Rails 项目的根目录并输入以下命令：

```bash
rails console
Running via Spring preloader in process 85677
Loading development environment (Rails 6.0.2.2)
irb(main):001:0>
```

假设您有一个 `User` 模型，其中包含用户名、电子邮件地址和其他用户相关信息等列。现在假设您希望将用户和条目直接关联起来。您可能希望能够做这样的事情：

```ruby
entry = Entry.find(1)
entry.user.name = 'Name of whoever posted the entry'
entry.user.email = 'Their email address'
```

这确实是 ActiveRecord 的一对多关系所实现的功能。在模型之间建立这种关系很简单。考虑分别位于 `app/models/entry.rb` 和 `app/models/user.rb` 的两个模型：

```ruby
class Entry < ApplicationRecord
  belongs_to :user
end
```

您需要在 `User` 模型中使用这段代码：

```ruby
class User < ApplicationRecord
  has_many :entries
end
```

ActiveRecord 被设计为允许使用近乎自然语言的机制来定义模型关系。在我们的 `Entry` 模型中，我们说 `Entry` 对象“`belongs_to`” `User` 对象。在 `User` 模型中，我们说一个 `User` 对象“`has_many`”相关联的 `Entry` 对象。

除了关系本身，您唯一需要设置的是 `entries` 表中一个用于使关系生效的列。您需要为每个 `Entry` 对象存储关联用户的 `id`，因此需要在 `entries` 表中添加一个名为 `user_id` 的整数列。您可以通过创建新的迁移并使用类似于 `add_column :entries, :user_id, :integer` 的指令，或者通过 SQL（通过其他客户端）手动添加列来完成此操作。

一旦定义了模型关系并建立了数据之间的关系——这就像执行 `entry.user = User.find(1)` 一样简单——您就可以跨关系访问数据了。例如，在显示条目的视图中，您可能会有如下视图代码：

```erb
Posted by <%= entry.user.name %> at <%= entry.user.email %>
```

ActiveRecord 还支持`多对多`关系。例如，考虑虚构的 `Student` 和 `Class` 模型之间的关系。一个学生可以同时与多个班级相关联，而每个班级又可以包含多个学生。使用 ActiveRecord，您可以通过连接表和 `has_and_belongs_to_many` 关系来定义这些关系，或者通过一个中间模型（如 `Enrollment`）来定义，该模型使用带有 `:through` 参数的 `has_many` 来定义 `Student` 和 `Class` 之间的关联。

> **注意**
> 需要指出的是，在 Rails 中不允许使用名为 `Class` 的模型，因为 Ruby 内置了一个名为 `Class` 的类。请注意保留关键字，并避免使用其他地方已使用的名称！

各种可能的关系类型的文档位于官方 Ruby on Rails 文档中：[`https://guides.rubyonrails.org/association_basics.html`](https://guides.rubyonrails.org/association_basics.html)。

## Sessions 和 Filters

Rails 应用提供的一个有用特性是对 sessions 的支持。当 Web 浏览器向您的应用发起请求时，Rails 会静默地发送一个包含该浏览器唯一标识符的 cookie。每当该浏览器发起后续请求时，它会将携带唯一标识符的 cookie 发送回来，因此应用始终知道是之前某次访问的访客在发起新的请求。您可以使用 `session` 的功能来存储特定于某个访客的信息，以供后续请求使用。

Sessions 在网站上通常用于购物车或记录您访问过的页面等功能。例如，如果您在电子商务网站上向购物车添加商品，所选的商品会存储在与您 `session ID` 关联的数据存储中。当您前来结账时，您的 `session ID` 将用于在 session 系统的数据存储中查找特定于您 session 的数据，并找出购物车中的内容。

为了在您的 Rails 应用中演示基本的 session 存储，我们将统计并显示用户访问您应用中操作的次数。为此，您需要有一种方法来对应用的每个请求执行此逻辑。您可以向每个控制器动作添加逻辑，但更简单的方法是使用一个名为 `before_action` 的过滤器方法。`before_action` 是一个您可以在控制器类级别使用的方法，用于定义一个方法（或多个方法）应在执行当前请求的控制器动作方法之前执行。过滤器使得在每个请求之前（或在对特定方法组或特定控制器的请求之前）执行通用操作成为可能。

> **注意**
>
> 在 Rails 中，使用过滤器（filters）的一个常见用途是确保访问者经过身份验证并获得授权，以访问特定的控制器并执行特定的操作。如果你有一个名为 `AdminController` 的控制器类，你可能想添加一个 `before_action`，在允许访问者使用其中潜在的危险操作之前，确保该访客已作为管理员用户登录到网站。

在这个例子中，你将使用 `before_action` 在对应用程序的每个请求之前执行一些逻辑。为此，你将向 `app/controllers/application_controller.rb` 添加一些代码，以便应用程序中的每个控制器（虽然本例中只有一个 `entries`）都会受到该过滤器的影响。

这是添加新代码之前的 `app/controllers/application_controller.rb`：

```ruby
class ApplicationController < ActionController::Base
end
```

这是实现请求计数代码（并删除注释）后的同一个文件：

```ruby
class ApplicationController < ActionController::Base
  before_action :count_requests_in_session

  def count_requests_in_session
    session[:requests] ||= 0
    session[:requests] += 1
  end
end
```

你使用 `before_action` 并传入一个符号作为参数，该符号代表了 `count_requests_in_session` 方法。

> **提示**
>
> 在 [`https://guides.rubyonrails.org/action_controller_overview.html#filters`](https://guides.rubyonrails.org/action_controller_overview.html#filters) 了解更多关于过滤器的信息。

在 `count_requests_in_session` 方法内部，使用了 Rails 提供的一个名为 `session` 的哈希。`session` 自动与当前会话相关联，因此你写入或读取的任何内容都始终与当前会话关联。

在此例中，如果 `session[:requests]` 尚未定义，则将其初始化为 `0`，然后在下一行递增计数。现在你可以非常轻松地从视图中访问此信息。转到 `app/views/entries/index.html.erb`，并在文件顶部添加这一行：

```erb
<%= session[:requests] %>
```

如果你现在加载 `http://localhost:3000/entries`，你会在页面顶部看到 `1`。重新加载页面，该数字会随着每次刷新而增加。这就是会话在起作用！

## 其他功能

尽管你已经成功创建了一个基本的 Rails 应用程序，但到目前为止，我只涵盖了最基本的内容。在本节中，我将快速介绍一些关键领域，在您进一步独立探索 Rails 之前，您会想了解这些内容。

### 布局

在本章前面开发的 Rails 应用程序中，你让脚手架为你创建视图。然后你查看了创建的视图以了解其工作原理。脚手架生成器还创建了一个*布局*（layout），这是一种超级模板，用于渲染特定操作之外通用代码。例如，大多数 HTML 文档会像这样开始：

```html
<!DOCTYPE html>
<html>
<head>
  <title>Page Title Here</title>
</head>
<body>
```

并且，至少，一个典型的 HTML 文档会像这样结束：

```html
</body>
</html>
```

在 Rails 中，布局是特殊的、通用的包装器模板，多个视图可以使用它。你无需在每个视图中重复 HTML 头部和尾部代码，而是可以将每个视图的输出简单地嵌入到布局中。默认情况下，如果 `app/views/layouts` 目录下存在一个与当前控制器同名的文件，它将被用作布局。

在脚手架应用程序的例子中，使用的布局是 `app/views/layouts/application.html.erb`。让我们来看一下：

```erb
<!DOCTYPE html>
<html>
<head>
  <title>Mydiary</title>
  <%= stylesheet_link_tag "application", media: "all" %>
  <%= javascript_include_tag "application" %>
  <%= csrf_meta_tags %>
</head>
<body>

<%= yield %>

</body>
</html>
```

该布局包含了基本的 HTML 头部和尾部元素，但也使用了一些特殊的 Rails 代码来包含样式表（使用 `stylesheet_link_tag` 方法）、JavaScript 以及其他页面依赖的资源。`<%= yield %>` 代码将渲染过程让渡给当前操作的视图，因此当前视图的内容会在该位置被渲染。

如果你愿意，可以通过在 `entries` 控制器中的渲染点（即在相关方法或操作中）添加一行代码来强制视图不使用布局显示，如下所示：

```ruby
render layout: false
```

你也可以通过向 `render` 提供一个布局名称来指定使用不同的布局：

```ruby
render layout: 'some_other_layout'
```

这将会使用 `app/views/layouts/some_other_layout.html.erb` 作为该操作视图的布局。

> **注意**
>
> 你可以在 [`https://guides.rubyonrails.org/layouts_and_rendering.html`](https://guides.rubyonrails.org/layouts_and_rendering.html) 了解更多关于布局的信息。

## 下一步去哪里：参考资料、书籍和示例应用

Rails 自 2004 年底以来一直广受欢迎，并吸引了成千上万开发者的兴趣，其中许多人撰写关于该框架的博客或免费发布他们自己的 Rails 应用程序源码。你也可以查看一些大型的 Rails 应用程序以获取灵感。

学习 Rails 的最佳方法（在掌握基础知识之后）是跟上框架开发过程中添加的新功能，阅读他人的应用程序源码，并进行实验。Rails 不是可以*迅速掌握*的东西。

本节提供了几个有用的参考资料、书籍和示例应用程序的链接，供您探索。

### 参考网站和教程

以下是一些有用的参考网站和教程，可帮助你开始使用 Rails：

- **官方 Ruby on Rails API**（[`https://api.rubyonrails.org/`](https://api.rubyonrails.org/)）：Ruby on Rails 框架的官方文档。几乎记录了 Rails 提供的所有类和方法。
- **Ruby on Rails 指南**（[`https://guides.rubyonrails.org/`](https://guides.rubyonrails.org/)）：由社区知名成员编写的一套非常实用的 Ruby on Rails 指南。它们写得非常好，并且与最新版本的 Rails 保持同步。
- **Rails 入门指南**（[`https://guides.rubyonrails.org/getting_started.html`](https://guides.rubyonrails.org/getting_started.html)）：一份写得非常精彩的 Rails 介绍，涵盖了本章的许多相同内容。然而，本指南的优势在于它将与最新版本的 Rails 保持同步，这在发生重大变更时可能对你有用。

### Rails 书籍

有几本书会带你从头到尾学习 Rails，从设置和查看脚手架应用（如本章）到构建包含多个模型和自定义视图的完整应用，并部署到 Web 上。

我推荐研究以下书籍：

- 《Agile Web Development with Rails 4》，作者 Sam Ruby、Dave Thomas 和 David Heinemeier Hansson（Pragmatic Bookshelf，2013）：许多 Rails 开发者认为《Agile Web Development with Rails》是 Rails 的权威教程书，特别是考虑到 Rails 的创造者 David Heinemeier Hansson 一直参与其开发。其最新版本于 2013 年 9 月出版，专门针对 Rails 4.0，尽管其中大部分内容现在依然相关。
- 《The Rails Tutorial》，作者 Michael Hartl：在过去几年中，这基本上已成为 Rails 教程。它是一本付费电子书和一套截屏视频，但你也可以在网络上免费阅读其内容。它非常出色，引导你完成构建完整 Rails 应用的整个过程。在读完本书后，我强烈建议你继续学习它。它可以在`http://railstutorial.org/`获取。

# Sinatra：轻量级、简单的 Web 应用

`Sinatra`自称是一款“用于快速创建 Web 应用的 DSL”。它并非传统意义上的框架，而是一个提供 HTTP 部署功能的库。然而，本质上它是一个非常轻量级的 Web 应用框架，让你能够以尽可能简单的方式为现有应用添加 HTTP 功能，或者从零开始构建新应用。

`Sinatra`最初完全由`Blake Mizerany`独立开发，并于 2007 年首次亮相，但直到 2009 年初才迎来爆发式增长，如今已有众多开发者为其负责。

要安装`Sinatra`，可以运行：

```
gem install Sinatra
```

你可以访问项目主页`http://sinatrarb.com/`获取更多说明。

## Sinatra 的极致简洁性

与 Rails 不同，`Sinatra`不强制推行 MVC 或 REST 等概念。`Sinatra`在功能上非常“贴近底层”。你可以随心所欲地将整个应用写在一个 Ruby 文件中，或者，也可以开发大量类，将应用分散到数百个文件中，大展拳脚。`Sinatra`几乎允许任何开发风格，不提供类似 Rails 的公式或约束。

要了解`Sinatra`应用能有多简单，最好的方法始终是尝试一个示例应用：

```ruby
require 'sinatra'
get '/' do
"Hello, world!"
end
```

将代码保存到名为`hello_world.rb`的文件中。通过运行以下命令启动`Sinatra`服务器：

```
ruby hello_world.rb
```

一个 HTTP 服务器将在本机的 4567 端口启动。你可以尝试访问`http://localhost:4567/`，此时应该会看到返回“Hello, world!”。

除了加载`Sinatra`的必要步骤外，唯一的命令就是`get`，它有一个参数指向路径（`"/"`），用于提供附加代码块的结果（本例中仅返回字符串“Hello, world!”）。

**注意**：您可以通过在命令行中指定`-p [PORT]`选项（例如`ruby sinatra1.rb -p 1234`）让`Sinatra`应用在不同端口上运行。使用`-h`选项可以查看其他命令行功能。

将`Sinatra`与 Rails 进行比较时，值得注意的是，这个应用只是一个包含几行代码的单个文件。没有庞大的辅助代码框架，也没有数据库。这有利有弊，具体取决于你正在开发的内容。如果你选择加载数据库库，在`Sinatra`应用中的工作方式与在常规 Ruby 应用中相同。你也可以选择使用`PStore`或`CSV`，正如我们在第 9 章所做的那样。关键点在于这完全取决于你。`Sinatra`非常灵活！

## 通用 URL 路由与参数匹配

在上一节中，我们看了一个应用，它在对 URL 根路径的 HTTP `GET` 请求时返回一个字符串。当然，我们可以更进一步：

```ruby
require 'sinatra'
get '/' do
"Hello, world!"
end
get '/bye' do
"Leaving already?"
end
get '/time' do
Time.now.to_s
end
```

在这个例子中，我们为不同的指定 URL 提供不同的内容——这并不复杂。但如果想动态处理 URL 中提供的内容或参数呢？这也是可行的：

```ruby
get '/add/:a/:b' do
(params[:a].to_i + params[:b].to_i).to_s
end
```

**注意**：为简洁起见，我将从后面的示例中省略`requires`。

这次我们使用了一种特殊格式来表示 URL 中的*命名参数*。这些参数随后会通过`params`哈希提供给代码块（参数在 Rails 中的工作方式类似）。如果我们运行最后一个示例并请求`/add/5/6`，那么`5`会进入`params[:a]`，`6`会进入`params[:b]`，这使得我们可以将它们相加并将结果返回给 HTTP 客户端。

也可以使用块参数来访问命名参数。此示例在功能上与上一个示例等效：

```ruby
get '/add/:a/:b' do |a, b|
(a.to_i + b.to_i).to_s
end
```

**提示**：`Sinatra`还支持通配符和正则表达式参数。这些超出了本入门介绍的范围，但可以在`Sinatra`的 README 文档`www.sinatrarb.com/intro.html`中找到基本示例。

还可以支持其他 HTTP 动词，例如`POST`、`PUT`和`DELETE`。你可以使用`post`、`put`和`delete`方法来定义块，而不是使用`get`。以下是一个在同一个 URL 上同时使用`get`和`post`来实现表单的示例：

```ruby
get '/' do
%q{
Enter your name:
}
end
post '/' do
"Hello #{params[:name]}!"
end
```

如果你访问`http://localhost:4567/`，填写文本字段并点击“Go!”按钮，你的 Web 浏览器将向同一个 URL 发出`POST` HTTP 请求，示例中的第二个方法将被执行。

## 视图、模板和静态文件

与 Rails 一样，视图构成了 Web 应用中用户在浏览器中看到并与之交互的部分。在前一节的基础示例中，我们只是从`Sinatra`路由方法（`get`、`post`、`put`和`delete`）返回包含 HTML 的字符串。幸运的是，你不必局限于这种风格，`Sinatra`提供了一些便捷的快捷方式，让视图处理起来更加容易。

### 内联模板和文件内模板

`Sinatra`开箱即用地提供了对 ERB、Haml、Builder（用于 XML）和 Sass（用于 CSS）模板渲染器的便捷访问，前提是你已经安装了它们各自的 gem，例如：

```ruby
before do
@people = [
{ name: "Beatrice", age: 20 },
{ name: "Eugenie", age: 18 },
{ name: "Louise", age: 6 }
]
end
get '/' do
erb %{
<p><%= @people.map { |p| "#{p[:name]} is #{p[:age]} years old" }.join("</p>\n<p>") %></p>
}
end
```

在这个例子中，我们使用了一个作为字符串提供给`erb`方法的 ERB 模板（很像 Rails 视图通常使用的模板），然后该方法将 ERB 模板渲染成最终字符串返回给客户端。这通常被称为*内联*模板。在这种情况下，输出如下：

```html
<p>Beatrice is 20 years old</p>
<p>Eugenie is 18 years old</p>
<p>Louise is 6 years old</p>
```

**注意**：你可以在第 16 章中了解更多关于 ERB 的信息。

### 前置过滤器

请注意，在本节的第一个示例中，`@people`变量是在`before`代码块中定义的。`before`块设计用于在每个请求之前执行的代码。`before`块中发生的任何内容都将与请求的处理共享相同的对象作用域（如`get`块中所示）。因此，在此示例中，使用`before`块是为了为 ERB 模板提供一个简单的数据结构。

如果你熟悉 Haml、Builder 或 Sass 模板系统，你可以类似地使用它们分别渲染 HTML、XML 和 CSS。

也可以将模板存储在源代码文件的*末尾*，并从对`erb`、`haml`、`builder`或`sass`的调用中引用它们，例如：

```ruby
get '/' do
erb :index
end
__END__
@@ index
<p><%= @people.map { |p| "#{p[:name]} is #{p[:age]} years old" }.join("</p>\n<p>") %></p>
```

**注意**：为简洁起见，此示例中未显示`before`块。

此示例的工作方式与上一个完全相同，不同之处在于模板已被移到了主 Ruby 源代码之后的一个特殊数据区域。在 Ruby 中，如果使用了`__END__`分隔符，那么它之后的任何文本都不会作为 Ruby 代码处理，而是作为应用的*输入*（如果应用选择读取它）。`Sinatra`可以利用此功能将命名模板放入源代码文件本身。

以这种方式使用的模板以`@@ [name]`为前缀，这样模板就可以通过模板渲染命令（此处为`erb`）使用代表模板名称的符号（例如，`erb :index`）来引用。

### 布局

与 Rails 类似，Sinatra 支持为通用模板创建布局。例如，完整的 HTML 文件通常包含 `<html>` 和 `<head>` 定义、标题、样式表引用、JavaScript 等。你不必在每个模板中都编写这些代码，而是可以创建一个包裹视图的布局。

在 Sinatra 中，布局的定义方式与其他模板相同。如果你定义了一个名为 `layout` 的模板，那么模板渲染方法（如 `erb`）默认会使用它，例如：

```
before do
  @people = [
    { name: "Beatrice", age: 20 },
    { name: "Eugenie", age: 18 },
    { name: "Louise", age: 6 }
  ]
end

get '/' do
  erb :index
end

__END__

@@ layout

<html>
  <head><title>My App</title></head>
  <body>
    <%= yield %>
  </body>
</html>

@@ index

<p><%= @people[0][:name] %> is <%= @people[0][:age] %> years old</p>
```

该应用包含两个模板：`layout` 和 `index`。当渲染 `index` 模板时，`erb` 会检测到存在名为 `layout` 的模板，并先渲染该模板，仅在遇到 `yield` 方法时才转向 `index` 模板。这样生成的页面包含 `layout` 的全部 HTML，同时在嵌入区域内呈现 `index` 的特定 HTML。

当然，你可以使用多个布局。例如，如果定义了第二个名为 `anotherlayout` 的布局，你可以指定 `erb` 渲染它：

```ruby
erb :index, layout: :anotherlayout
```

你也可以选择不渲染任何布局：

```ruby
erb :index, layout: false
```

### 外部模板与布局

将模板和布局置于源代码文件中，可以构建出非常小巧且易于理解的应用；但当应用达到一定规模后，这种写法会变得冗长——不仅难以阅读，也难以维护！幸运的是，你可以将模板（包括布局）放入外部文件，Sinatra 会在渲染时自动加载。

默认情况下，外部模板文件应位于源代码所在目录的 `views` 子目录中。但你也可以通过应用开头的 `set` 指令覆盖该路径：

```ruby
set :views, File.dirname( FILE ) + '/templates'
```

文件夹准备就绪后，你可以将视图文件命名为 `[模板名称].[格式]` 的形式放入其中。例如，假设我们按以下方式渲染视图：

```ruby
erb :index, :layout => 'mylayout'
```

如果没有定义名为 `index` 的内联模板，Sinatra 将在 `views` 目录（或你指定的目录）中查找 `index.erb` 文件。类似地，如果使用 `sass`、`haml` 或 `builder` 方法，它们会查找对应的扩展名。布局的处理方式也完全相同。对于上述代码，Sinatra 会查找 `mylayout.erb` 文件。

### 静态文件

大多数 Web 应用会依赖静态文件（通常用于渲染视图）。静态文件包括 JavaScript 文件、图片或样式表等。Sinatra 可以直接提供这些文件，而无需为它们定义模板或以编程方式处理。

默认情况下，静态文件应位于 `public` 子目录中。与外部模板目录类似，你同样可以自定义静态文件目录：

```ruby
set :public, File.dirname( FILE ) + '/myfiles'
```

当 Sinatra 应用收到请求（例如 `/images/box.gif`）时，它会首先检查 `public/images/box.gif` 是否存在，再决定是否将请求分发到应用。如果文件存在，则直接返回该文件；如果不存在，请求将进入应用，要么匹配到路由，要么产生错误。

### 请求流程控制

到目前为止，我们学习了如何让 Sinatra 应用针对特定 URL 的请求返回内容，但尚未涉及流程控制。如果只想在特定条件下显示页面，或在满足其他条件时将用户重定向到其他地方，该怎么办？如果需要抛出错误呢？本节将介绍这些情况。

### 重定向

假设你想构建一个简单、草根式的 Web 应用，只有输入正确密码的人才能获取数据。你可以这样编写：

```ruby
require 'sinatra'

get '/' do
  erb :index, :layout => :layout
end

post '/secretdata' do
  erb :secretdata
end

__END__

@@ layout
<html>
<head><title>我的应用</title></head>
<body><%= yield %></body>
</html>

@@ index
<form action="/secretdata" method="post">
  密码：<input type="text" name="password">
  <input type="submit">
</form>

@@ secretdata
这是我们的秘密数据：北纬 30 度，西经 12 度
```

你的应用是一个常规的 Sinatra 应用，所有模板都内嵌在源文件中。索引模板包含一个密码输入表单，通过 HTTP `POST` 请求将密码发送到 `/secretdata` 动作。随后渲染“秘密数据”。

在这个示例中，无论你输入什么密码（甚至完全不输入密码），都能看到秘密数据。那么，如果用户输入错误密码，你想将其重定向回表单页面，该怎么办？只需修改 `/secretdata` 动作：

```ruby
post '/secretdata' do
  redirect '/' if params[:password] != 'xyzzy'
  erb :secretdata
end
```

现在，你使用 Ruby 的常规 `if` 语句来检查密码参数是否不等于 `'xyzzy'`，如果不等于，则重定向回索引 URL（`/`）。

Sinatra 中的 `redirect` 比 Rails 中的 `redirect_to` 简单得多。它的参数就是你要重定向的目标 URL，可以是绝对 URL 或相对 URL（如前面示例所示）。使用绝对 URL，你可以将用户重定向到任何地方：

```ruby
redirect 'http://www.google.com/'
```

### 终止

在上一节中，我们研究了一个基本的“秘密数据”应用，除非提供正确密码，否则会阻止访问特定页面。本节我们将继续沿用这个示例的背景，探讨终止和传递。假设你的应用是供其他计算机程序使用，而非面向使用浏览器的用户。当密码错误时重定向到首页，对自动化客户端来说意义不大；通常你会返回一个 HTTP 错误码和对应的消息。在密码错误的情况下，通常会返回 403 状态码和“Forbidden”消息。

> **提示**
> 更多关于 HTTP 状态码和消息的内容，请访问 [`https://en.wikipedia.org/wiki/List_of_HTTP_status_codes`](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)。

当你希望请求停止并返回特定消息（而非渲染页面）时，可以使用 Sinatra 的 `halt` 方法来*终止*请求。让我们重写上一节应用中的 `/secretdata` 方法来实现这一功能：

```ruby
post '/secretdata' do
  halt 403 if params[:password] != 'xyzzy'
  erb :secretdata
end
```

在这个例子中，你将重定向替换为对 `halt` 方法的调用。如果你想设置 HTTP 状态码并返回一条消息，可以传入一个包含这些项目的数组。或者，你也可以只传入 HTTP 状态码，但最好同时返回一条消息，以防有用户*正在*访问你的应用，却不知道 403 到底意味着什么！

### 错误处理

如果你尝试访问 Sinatra 应用中未由任何路由方法处理的 URL，则会显示一个错误页面。你可以通过定义 `not_found` 块来控制此错误页面的显示内容：

```ruby
require 'sinatra'

not_found do
  "抱歉，你迷路了！"
end
```

如果你运行这个应用，对它的每一个请求都会返回 `not_found` 块中的 HTML 内容，因为没有定义任何路由来处理对任何 URL 的请求。请注意，如果你愿意，也可以定义外部（或内部）视图，并用 `erb` 方法以常规方式渲染它。

除了 `not_found` 之外，Sinatra 还提供了一种在应用中发生致命错误时定义响应内容的方法。例如，让我们构建一个简单的除法应用：

```ruby
require 'rubygems'
require 'sinatra'

set :show_exceptions, false

error do
  redirect 'http://en.wikipedia.org/wiki/Division_by_zero'
end

get '/divide/:a/:b' do |a, b|
  "#{a.to_i / b.to_i}"
end
```

## 总结

在本章中，我们探讨了如何使用 Rails 和 Sinatra 开发一些非常基础的 Web 应用。尤其是 Rails，它开箱即用提供了强大的功能，使你能够在短时间内开发出功能完备、基于数据库的 Web 应用。另一方面，Sinatra 则展示了将小型 Web 应用组合在一起可以多么简单。

本章仅仅是蜻蜓点水，因为 Rails 是一个庞大且复杂的框架（虽然使用简单，但高级用法涉及许多复杂的细节）。关于 Rails 的书籍比本书还要厚，因此本章只是提供一个初步印象。你可以使用上一节中的参考资料来了解更多关于该框架的内容，并可以查阅 Apress 出版的一系列关于 Rails 的书籍（请访问 [`www.apress.com`](http://www.apress.com)）。同样，Sinatra 也比我们这里所能触及的深度要深得多。

像 Rails 这样的大型框架初看可能很复杂，但 `rails` 工具创建的目录结构和默认文件，其复杂性只是为了通过提供熟悉的架构和关注点分离，让你的开发工作更轻松。一旦你熟悉了 Rails 提供的布局和工具，开发 Web 应用就是一个简单、有序的过程。

让我们回顾一下本章介绍的主要概念：

- **Ruby on Rails**：由 David Heinemeier Hansson 开发的基于 Ruby 的 Web 应用开发框架。关于 Ruby on Rails 背后的历史，请参见第 [5] 章。
- **框架**：一组可用作应用开发基础的库和工具。
- **模型**：代表应用使用的数据形式的类，包含操作和检索这些数据的逻辑。
- **视图**：生成 Web 应用用户将看到的页面的模板和 HTML 代码（更准确地说，是包含 HTML 和嵌入式 Ruby 代码的代码）。视图可以输出 HTML（供浏览器使用）、XML、RSS 等格式的数据。
- **控制器**：处理用户输入并控制哪些数据发送给视图进行输出的类。控制器包含将模型、数据和视图绑定在一起的逻辑。
- **动作**：控制器中包含的方法，当父 Web 应用收到对特定 URL 的请求时，这些方法被调用。
- **CRUD（创建、读取、更新、删除）**：可以对离散项目执行的四种基本操作，大多数 Web 应用都通用。在 Rails 中，这些操作可以对应 HTTP 动词 `PUT`、`GET`、`POST` 和 `DELETE`。
- **ActiveRecord**：一个使用类和对象将数据库、行、列和 SQL 抽象为标准 Ruby 语法的库。它是 Ruby on Rails 框架的主要组成部分。

## Ruby 与 Web 开发术语

- **路由**: 将 URL 翻译成所需控制器和动作的过程，通过使用路由模式实现。
- **会话**: 为应用程序的新用户分配唯一 ID 的过程，该唯一 ID 在每次后续请求中来回传递，从而可以跟踪该用户。
- **插件**: 用于 Ruby on Rails 框架的库，可以“插入”到你的应用程序中。插件可以覆盖 Rails 的默认行为，或通过新功能扩展框架，例如认证系统，你可以轻松地从应用程序中使用这些新功能。插件是基于每个应用程序安装的，而不是针对整个 Rails 框架。
- **Sinatra**: 一个轻量级框架（或库），用于在 Ruby 中开发面向 Web 的应用程序，无需大量辅助代码。一个 Sinatra 应用程序可以用几行代码表示。其官方网站位于 `http://sinatrarb.com/`。

在本章中，我们研究了在有组织的框架下开发 Web 应用程序。在下一章中，我们将研究更直接地使用互联网协议。你可以将第 14 章中介绍的技术与你的 Rails 应用程序结合使用，以便它们可以与在线可用的其他服务通信，例如电子邮件、FTP 和其他网站的数据。

# 14. Ruby 与互联网

在本章中，我们将研究如何使用 Ruby 与互联网以及互联网上可用的各种服务，从 Web 到电子邮件和文件传输。
互联网最近已成为软件开发中不可避免的一部分，Ruby 拥有大量可用于处理众多互联网服务的库。在本章中，我们将重点介绍几种更流行的服务：Web、电子邮件（POP3 和 SMTP）以及 FTP，以及如何处理我们检索到的数据。
在第 15 章中，我们将研究如何使用 Ruby 以及更低级的网络功能（例如 `ping`、`TCP/IP` 和 `socket`）来开发实际的服务器或守护程序代码。然而，本章侧重于从互联网访问和使用数据，而不是 Ruby 网络功能的细节。

## HTTP 与 Web

超文本传输协议（HTTP）是一种互联网协议，它定义了 Web 服务器和 Web 客户端（例如 Web 浏览器）如何相互通信。HTTP 以及整个 Web 的基本原则是，Web 上可用的每个资源（例如网页）都有一个唯一的统一资源定位符（URL），并且 Web 客户端可以使用 HTTP 动词（例如 `GET`、`POST`、`PUT` 和 `DELETE`）来检索或以其他方式操作这些资源。例如，当 Web 浏览器检索网页时，会向该网页的正确 Web 服务器发出 `GET` 请求，然后该服务器返回网页的内容。
在第 10 章中，我们简要介绍了 HTTP，并开发了一些简单的 Web 服务器应用程序，以演示 Ruby 应用程序如何使其功能在互联网上可用。在本节中，我们将研究如何从 Web 检索数据、解析数据并生成 Web 兼容的内容。

## 下载网页

你可以在 Web 上执行的最基本操作之一是下载单个网页或文档。首先，我们将研究如何使用最常用的 Ruby HTTP 库 `net/http`，然后再介绍一些值得注意的替代方案。

### net/http 库

`net/http` 库是 Ruby 的标准库，是访问网站最常用的库。以下是一个基本示例：

```ruby
require 'net/http'
Net::HTTP.start("www.apress.com", use_ssl: true) do |http|
  req = Net::HTTP::Get.new('/sitemap.xml')
  body = http.request(req).body
  puts body.force_encoding("UTF-8")
end
```

此示例加载 `net/http` 库，连接到 Web 服务器 `www.apress.com`（本书的出版商页面），并对 `/sitemap.xml` 执行 HTTP `GET` 请求。返回并显示页面的 HTML。此请求的等效 URL 是 `www.apress.com/sitemap.xml`，如果你在 Web 浏览器中加载该 URL，你将得到与 Ruby 相同的响应。

> **注意**
> 在示例中，有一些我们尚未了解的内容：`force_encoding("UTF-8")`。此方法强制 Ruby 使用 UTF-8 编码输出响应正文。根据你使用的操作系统，这可能需要也可能不需要。编码是计算中的一个重要主题，但我们不会在本书中介绍它。有关更多信息，请查看 Ruby 文档页面：`https://ruby-doc.org/core/Encoding.html`。

如示例所示，`net/http` 库是基础性的。你不能直接传递给它一个 URL，而必须传递 Web 服务器的 URL，然后是资源路径。你还必须指定 `GET` HTTP 请求类型，并使用 `request` 方法触发请求。你可以通过使用 Ruby 自带的 `URI` 库来简化代码，该库提供了多种方法将 URL 转换为 `net/http` 所需的各种部分。以下是一个示例：

```ruby
require 'net/http'
url = URI.parse('https://www.apress.com/sitemap.xml')
Net::HTTP.start(url.host, url.port, use_ssl: true) do |http|
  req = Net::HTTP::Get.new(url.path)
  body = http.request(req).body
  puts body.force_encoding("UTF-8")
end
```

在此示例中，你使用 `URI` 类（由 `net/http` 自动加载）来解析提供的 URL。返回一个对象，其方法 `host`、`port` 和 `path` 提供 URL 的不同部分供 `Net::HTTP` 使用。请注意，在此示例中，你向主 `Net::HTTP.start` 方法提供了三个参数：URL 的主机名、URL 的端口号以及一个配置 `Net::HTTP` 使用 SSL 的选项哈希。端口号是可选的，但 `URI.parse` 足够智能，可以返回 HTTP 端口号 443。

可以产生一个更简单的示例：

```ruby
require 'net/http'
url = URI.parse('https://www.apress.com/sitemap.xml')
response = Net::HTTP.get_response(url)
puts response.body.force_encoding("UTF-8")
```

无需显式创建 HTTP 连接并发出 `GET` 请求，`Net::HTTP.get_response` 允许你一步完成请求。我们移除了 `use_ssl`，因为 `get_response` 会从 URL 判断是否需要 SSL。在某些情况下，这可能不够灵活，但如果你只是想从 Web 检索文档，这是一个理想的方法。

### 检查错误和重定向

到目前为止，我们的示例都假设你使用的是有效的 URL，并且访问的文档实际存在。但是，`Net::HTTP` 会根据请求是否成功，或者客户端是否被重定向到另一个 URL，返回不同的响应，你可以检查这些情况。在以下示例中，创建了一个名为 `get_web_document` 的方法，该方法接受单个 URL 作为参数。它解析 URL，尝试获取所需的文档，然后对响应应用 `case/when` 块：

```ruby
require 'net/http'
def get_web_document(url)
  uri = URI.parse(url)
  response = Net::HTTP.get_response(uri)
  case response
  when Net::HTTPSuccess
    return response.body.force_encoding("UTF-8")
  when Net::HTTPRedirection
    return get_web_document(response['Location'])
  else
    return nil
  end
end
puts get_web_document('https://www.apress.com/sitemap.xml')
puts get_web_document('https://www.apress.com/doesnotexist.xml')
puts get_web_document('https://ruby-doc.org/core')
```

> **注意**
> `https://ruby-doc.org/core` 重定向到最新版本的 Ruby 核心库。这有助于演示重定向得到了正确处理。

如果响应的类是 `Net::HTTPSuccess`，则会返回响应的内容；如果响应是重定向（由返回的 `Net::HTTPRedirection` 对象表示），则会再次调用 `get_web_document`，并使用远程服务器指定的重定向目标 URL。如果响应既不是成功也不是重定向请求，则说明发生了某种类型的错误，并返回 `nil`（因此前面的结果中有一个空行）。

如果你愿意，可以以更精细的方式检查错误。例如，错误 404 表示"文件未找到"，通常在尝试请求远程 Web 服务器上不存在的文件时出现。当此错误发生时，`Net::HTTP`会返回一个`Net::HTTPNotFound`类的响应。然而，当处理错误 403"禁止访问"时，`Net::HTTP`会返回一个`Net::HTTPForbidden`类的响应。

> **注意**
> HTTP 错误及其关联的 `Net::HTTP` 响应类的列表可在 [`www.ruby-doc.org/stdlib/libdoc/net/http/rdoc/classes/Net/HTTP.html`](http://www.ruby-doc.org/stdlib/libdoc/net/http/rdoc/classes/Net/HTTP.html) 找到。

### 基本认证

除了基本的文档检索，`net/http`还支持许多 Web 服务器用来保护其密码保护区域中文档的*基本认证*方案。这个演示展示了使用`Net::HTTP.start`执行整个请求的灵活性是如何派上用场的：

```ruby
require 'net/http'
url = URI.parse('http://browserspy.dk/password-ok.php')
Net::HTTP.start(url.host, url.port) do |http|
  req = Net::HTTP::Get.new(url.path)
  req.basic_auth('test', 'test')
  puts http.request(req).body
end
```

> **注意**
> 对于未受保护的 URL 的请求，认证会被忽略。但是，如果你试图访问一个受基本认证保护的 URL，`basic_auth`允许你指定你的凭证。

### 发布表单数据

在迄今为止的示例中，我们只从 Web 上检索数据。另一种交互形式是将数据*发送到*Web 服务器。最常见的例子是当你填写网页上的*表单*时。你可以从 Ruby 执行相同的操作，例如：

```ruby
require 'net/http'
url = URI.parse('fakeserver.apress.com/form.cgi')
response = Net::HTTP.post_form(url, {'name' => 'David', 'age' => '24'})
puts response.body
```

> **注意**
> 包含了 `set :show_exceptions, false` 指令，因为当处于开发模式时，Sinatra 默认会显示一个有用的“异常”页面，这会覆盖你在 `error` 块中定义的内容。

如果你运行这个应用并访问 `http://127.0.0.1:4567/divide/40/10`，会得到响应“4”。然而，尝试访问 `http://127.0.0.1:4567/divide/10/0`，你会被“调皮地”重定向到一个关于除以零危险的维基百科页面！你可能不想这样对待真实用户，但原理已经讲清楚了。在某种程度上，`error` 块在处理 Ruby 异常时的工作方式与 `rescue` 块类似。

> **提示**
> 如果你需要复习 `rescue`，可以返回第 [8] 章的“异常和错误处理”部分。

与 `rescue` 类似，Sinatra 的 `error` 块也可以被定义为只响应特定类型的异常，无论是常规的 Ruby 异常还是你自己创建的异常。可以在关联代码块之前，将单个异常类或异常类数组作为参数提供。