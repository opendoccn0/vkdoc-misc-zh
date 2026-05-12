# 13. 两种 Web 应用程序方法：Rails 和 Sinatra

在本章中，我们将探讨 Web 应用程序框架——这些代码库提供了易于重用的结构和设计模式，用于开发 Web 应用程序。如果你想为 Web 开发一些有用的东西，你可能会发现 Web 应用程序框架非常有用，而 Ruby 在这方面有绝佳的选择，我们将介绍其中两个：Rails 和 Sinatra。

## 背景

Ruby 最著名的 Web 应用程序框架是*Ruby on Rails*，本章大部分内容将致力于介绍它。我们将逐步开发一个（非常）基础的 Rails 应用程序，并将其与数据库一起运行。在介绍完 Rails 之后，我们将简要地看一下 Sinatra，这是另一个提供轻量级方法的库，快速且易于学习。

### 我们方法的局限性和优势

在此阶段，非常重要的是要认识到 Web 应用程序开发是开发领域中的一个重要分支。本书是一本 Ruby 入门书籍，而不是一本 Web 应用程序开发书籍，因此本章重点在于简要介绍 Rails 和 Sinatra 所涉及的概念，以及在哪里可以学到更多知识，而不是详尽地展示如何从头开始开发完整的应用程序。如果你想深入学习并沿着这条开发路线前进，Apress 出版了一系列专门关于 Ruby on Rails 和 Web 开发的书籍。此外，本章还提供了更多资源和教程的链接。

除了篇幅限制之外，本章不过多关注细节的一个关键原因是，Web 应用程序框架尤其具有快速变化的历史。事实上，自 2006 年本书第一版以来，本章已不得不完全重写两次，因为相关技术已经过时。为了防止你在本书出版一两年后阅读时遇到太多过时的代码，我们将专注于高层次的概念，并快速举例说明它们与代码的关系。然后，当你决定自己研究 Web 应用程序框架时，即使具体技术已经改变，你也能了解它们的基本运作方式。

### 所涵盖框架的优缺点

Rails 和 Sinatra 很容易成为 Rubyists 使用的两个流行的 Web 应用程序框架，它们各有明显的优缺点：

- Rails 是一个庞大、健壮的 Web 应用程序框架，内置了许多功能。Rails 可用于构建大型和小型应用程序，但它往往比其他框架消耗更多的内存和资源。一个典型的 Rails 应用程序将由几十个文件组成，并具有由模型、视图和控制器（稍后会解释）构成的严格结构。Rails 之所以流行，是因为它功能强大、相当标准化，而且，不可否认，它拥有足够多的社区支持来保持其受欢迎程度的增长。

- 就特性而言，Sinatra 几乎与 Rails 完全相反。它快速、轻量、实用，并且一个应用程序可以构建在单个 Ruby 文件中。它缺乏任何强制性的结构（尽管你可以构建自己的结构），并且开箱即用的功能较少；你通常需要调用其他 Ruby 库来填补基础知识，例如数据库支持。尽管如此，Sinatra 因其极度的简单性以及适用于小型、敏捷的 Web 应用程序和服务而备受青睐。

## Rails: Ruby 的杀手级应用

由于 Rails 在使 Ruby 更受欢迎方面的重要性以及它在 Rubyists 中的普遍受欢迎程度，Rails 常被称为“Ruby 的杀手级应用”。它是吸引新开发者加入 Ruby 的最大因素，并且网上许多流行的 Ruby 相关项目（包括 Twitter 和 GitHub）都倾向于以某种形式使用 Rails。

在你开始使用 Rails 之前，首先必须了解它是什么以及为什么使用它，以及如何让它运行起来，因为它的安装过程比其他 Ruby 库更复杂。

### 什么是 Rails 以及为什么使用它？

Ruby on Rails 是一个开源的 Web 应用程序开发框架。它使 Web 应用程序的开发变得简单。有关 Rails 背后的一些非技术历史，包括其开发的动机，请参阅第 5 章。

Rails（以及其他 Web 应用程序框架）的目标是使开发 Web 应用程序变得简单、直接，并且尽可能用更少的代码行。默认情况下，Rails 做了大量假设，并有一个适用于大多数 Web 应用程序的默认配置。覆盖 Rails 的大部分默认假设很容易，但这些默认设置是为了保持初始应用程序开发的简单性。用 Rails 的术语来说，这通常被称为“约定优于配置”。也就是说，无需处理大量复杂的配置文件即可开始，因为会采用合理的默认值。

Rails 应用程序基于*模型-视图-控制器*（MVC）架构模式运行。这意味着它们主要分为三个部分：*模型*、*视图*和*控制器*。这些组件具有以下角色：

- *模型*：用于表示应用程序使用的数据形式，并包含操作和检索这些数据的逻辑。在 Rails 中，模型以类的形式表示。你可以将模型视为控制器代码和数据之间的抽象化、理想化的接口。这些数据形式不是字符串或数组这样的低级事物，而是特定于领域的事物，如用户、网站、视频、动物或教室（可以分别由名为 `User`、`Website`、`Video`、`Animal` 和 `Classroom` 的类来表示）。

- *视图*：这些是模板（通常由 HTML 和 Ruby 代码混合而成），用于构建 Web 应用程序用户在其浏览器中或通过其他客户端看到的数据。视图可以呈现为供 Web 浏览器使用的 HTML、XML、RSS 或其他格式。虽然视图可以包含 HTML 和 Ruby 代码的任意组合，但通常只应使用生成视图所需的最少 Ruby 代码，因为控制器应处理大部分逻辑。

- *控制器*：控制器提供将模型（及其关联数据）和视图绑定在一起的逻辑。它们处理输入，调用模型提供的方法，并将数据传递给视图。在 Rails 中，控制器包含称为动作的方法，这些方法通常代表与该控制器相关的每个动作，例如“显示”、“隐藏”、“查看”、“删除”等。

这些组件之间的基本关系如图 13-1 所示。

![../images/340896_4_En_13_Chapter/340896_4_En_13_Fig1_HTML.jpg](img/340896_4_En_13_Fig1_HTML.jpg)

**图 13-1** 应用程序的用户、视图、控制器和模型之间的交互

**注意**

你可以在[`https://en.wikipedia.org/wiki/Model-view-controller`](https://en.wikipedia.org/wiki/Model-view-controller)了解更多关于 MVC 范式的信息。

使用 Rails 最常见的动机是，它消除了使用其他技术开发 Web 应用程序所需的大量基础工作。诸如数据库访问、动态页面元素（使用*Ajax*——异步 JavaScript 和 XML）、模板化和数据验证等功能要么是预配置的，要么只需要几行代码即可配置。

Rails 也鼓励良好的开发实践。所有 Rails 应用程序都带有对单元测试（以及其他形式的测试）的支持，Rails 的指导原则是“不要重复自己”（称为 DRY）和“约定优于配置”。

### 安装 Rails

Rails 框架由几个不同的库组成，但安装很简单，因为所有部分都以 gem 的形式分发。以下是截至 6.0 版本 Rails 的主要组成库列表：

- *Rails*：Ruby on Rails 框架的核心库，将其他库联系在一起。

- *Action Mailer*：一个使从 Rails 应用程序发送电子邮件变得容易的库。第 14 章提供了 ActionMailer 的基本概述，包括如何将其与 Rails 分开使用来发送邮件。

- *Action Pack*：一个用于处理和响应请求的框架。该框架包括执行路由、定义控制器和渲染视图的组件。

- *Active Record*：一个*对象关系映射器*，将数据库表与类联系起来。如果你有一个引用数据库表中某行的 ActiveRecord 对象，你可以像处理任何其他 Ruby 对象一样处理该对象（通过使用属性和其他方法），并且更改将存储在相关的数据库表中。第 9 章提供了 ActiveRecord 的基本概述。

- *Active Support*：一个收集了各种 Rails 功能使用的支持和实用程序类的库。例如，ActiveSupport 实现了许多用于操作时间、数字、数组和哈希的有用方法。

- *Active Job*：一个用于定义任务的框架，这些任务可以独立于 Web 应用程序通常的请求和响应周期执行。

- *ActiveStorage*：使在云中上传和引用文件变得容易。

- *ActiveModel*：ActiveRecord 的构建块。这个库允许你使用通用模板创建模型。

- *ActionView*：一个用于处理视图模板查找和渲染的框架。

- *ActionText*：为 Rails 提供富文本编辑功能。它包括 Trix 编辑器（[`https://trix-editor.org/`](https://trix-editor.org/)），可在你的应用程序中用作富文本编辑器。

通常，你不需要了解或关心这些元素作为独立库的每一个，因为你可以使用 RubyGems 一次性安装它们。在安装 Rails 之前，你必须先安装 Node.js。访问[`https://nodejs.org/en/download/`](https://nodejs.org/en/download/)查找并下载适用于你操作系统的最新 Node.js。安装好 node 后，通过运行以下命令验证其是否已安装：

```
node –version
```

你应该会看到已安装的 node 版本。确保它大于 8.16.0。接下来，你需要安装 Yarn。访问[`https://classic.yarnpkg.com/en/docs/install`](https://classic.yarnpkg.com/en/docs/install)查找并下载适用于你操作系统的最新 Yarn。安装好 Yarn 后，通过运行以下命令验证其是否已安装：

```
yarn -v
```

最后，像这样安装 Rails gem：

```
gem install rails
```

通过在终端中运行以下命令验证 Rails 是否已安装：

```
rails -v
```

**注意**

在类 UNIX 操作系统上使用 `sudo` 或作为超级用户运行可能会解决权限问题，但不推荐这样做。如果你在安装 gem 时遇到问题，请尝试使用 rbenv（[`https://github.com/rbenv/rbenv`](https://github.com/rbenv/rbenv)）或 rvm（[`https://rvm.io/`](https://rvm.io/)）来管理你的 Ruby 环境。

#### 数据库注意事项

由于 Rails 主要用于开发数据驱动的 Web 应用程序，因此有必要在计算机上安装可用的数据库系统。

数据库引擎在第 9 章中介绍过，你可以将所有这些数据库引擎（MySQL、SQLite 和 PostgreSQL）与 Ruby on Rails 一起使用。在生产环境中，大多数开发者使用 MySQL 或 PostgreSQL，因为 Rails 对这些数据库引擎的支持最好，但 SQLite 是 Rails 的“默认”选项，因为它非常容易设置，并且对于开发目的来说足够快（有些站点甚至在生产环境中使用它也没有问题）。

为了本章的目的，请确保你已安装 SQLite3，并像这样安装 SQLite3 gem：

```
gem install sqlite3
```

通过在终端中运行以下命令验证 sqlite3 是否已安装：

```
sqlite3 -version
```

在 Linux 上，如果未安装 SQLite3 库，安装 `sqlite3-ruby` gem 可能会引发错误。在 Ubuntu 和 Debian 上，这很容易解决：

```
apt-get install sqlite3 libsqlite3-dev
```

在 Red Hat、CentOS 或其他 Red Hat 衍生发行版上，你可以使用以下命令：

```
yum install sqlite sqlite-devel
```

如果你使用的是不同的发行版，或者在安装 SQLite3 时遇到持续问题，最好的帮助来源是通过在 Google 上搜索“install sqlite3 [你的操作系统名称]”找到的众多随机博客文章。

### 构建一个基础的 Rails 应用程序

如前一节所述，Rails 之所以流行，是因为它使 Web 应用程序的开发变得容易。在本节中，我将通过演示如何生成一个非常基础的 Web 应用程序来展示这一点，并且我们将研究其某些部分是如何工作的。

#### 创建一个空白的 Rails 应用程序

由于你可以使用 Rails 开发小型和大型应用程序，不同类型的文件被组织到不同的目录中，以便在大型项目中保持元素分离以保持整洁。许多预先创建的文件也会放置在一个新的空白 Rails 项目中。查看这些文件和整体目录结构的最快方法是直接创建一个新的 Rails 项目。

你在本章中的项目将是创建一个简单的日记应用，类似于博客（或网络日志）。最终的应用将允许你查看日记，以及添加、删除或编辑特定的条目。

能够创建、读取、更新和删除项目的这一基本功能集被称为*CRUD*，这是 Web 应用程序中常用的结构。例如，一个照片画廊站点允许你添加、查看、编辑和删除照片，这些都是 CRUD 操作。因此，开发一个基本日记工具的机制很容易转移到开发大多数其他类型的 Web 应用程序上。

**注意**

CRUD 是一个缩写，指代允许创建、读取、更新和删除离散项目的系统概念。

##### Rails 命令行工具

当你安装 Rails 时，一个名为 `rails` 的脚本也被安装了。你使用 `rails` 脚本来创建新的 Rails 项目、它们的默认文件和目录结构。要使用它，请导航到文件系统中你想要存储 Rails 项目的位置（可能在此过程中创建一个 `rails` 目录），然后运行 `rails new`，并将应用程序名称作为唯一参数指定：

```
rails new mydiary
```

**提示**

默认情况下，SQLite 将被指定为在上述代码生成的 `database.yml` 文件中的数据库类型。然而，如果你要使用 MySQL，请改用 `rails mydiary -d mysql`。如果你想查看更多可用的命令行选项，可以尝试 `rails -h`。

会生成许多文件和目录，但不要感到不知所措！在本章中你甚至不会用到其中的许多文件，因为它们适用于更高级的情况，与我们正在研究的基础 Web 应用程序开发无关。在大多数情况下，Rails 会提供合理的默认值，所以除非你在做一些特殊的事情，否则不需要更改很多文件。尽管如此，我们将在下一节中看看这些目录的用途。

#### Rails 应用程序中的文件和目录

在本节中，我们将浏览由 `rails` 创建的文件和目录，并了解它们的用途。不要被本节内容吓倒。如果有你不理解的地方，请继续往下看，因为这里提到的大多数新术语和概念将在本章后续使用它们时进行解释。

`rails` 生成以下主要文件夹：

- `app`：包含大部分与应用程序直接关联的 Ruby 源代码和输出模板。它包含几个其他文件夹，我将在下面介绍。

- `app/assets`：存储图像和 CSS 文件的地方，这些文件可以稍后编译成更高效的“打包”版本。

- `app/javascript`：存储 JavaScript 文件的地方。由于 Rails 6 增加了 Webpacker 支持，JavaScript 与其它资源分开放置在不同的文件夹中。Webpacker 提供了现代 JavaScript 开发所需的许多强大功能。在此处了解更多关于 Webpacker 的信息：[`https://github.com/rails/webpacker`](https://github.com/rails/webpacker)。

- `app/channel`：包含 ActionCable 的文件。ActionCable 是一个允许 Rails 与 websocket 配合使用的框架。

- `app/mailers`：包含处理电子邮件的代码。例如，欢迎电子邮件的代码将存储在这里。

- `app/controllers`：包含控制器文件。在一个空项目中，只存在 `application_controller.rb`。`application_controller.rb` 是一个应用程序级别的控制器，你可以在其中定义其他控制器将继承的方法。

- `app/helpers`：包含辅助文件——提供可以从视图中使用的方法的 Ruby 源代码文件。

- `app/models`：包含应用程序中每个模型的文件。在一个空项目中，尚未定义模型，因此此目录为空。

- `app/views`：包含应用程序的输出模板（视图）。通常，每个控制器在 `app/views` 下都有自己的文件夹，模板位于这些文件夹中。还有一个 `layouts` 文件夹，Rails 用它来存储通用的应用程序级模板。

- `bin`：包含从终端运行的、针对应用程序定制的脚本，例如 `rails` 和 `bundle`。

- `config`：一个重要的文件夹，包含应用程序的配置文件。例如，`database.yml` 是一个 YAML 文件，其中包含有关应用程序将使用的数据库的信息。

- `db`：用于数据库转储、备份和迁移的文件夹。

- `lib`：包含第三方库和 Rake 任务。插件在很大程度上取代了曾经放置在 `lib` 中的库所提供的功能。

- `log`：包含与应用程序运行相关的日志文件。

- `node_modules`：包含由 Webpacker 管理的 JavaScript 库和依赖项。Webpacker 将使用 npm 或 Yarn 下载库并存储在这里。

- `public`：包含在你的应用程序 URL 方案下可访问的非动态文件，例如 JavaScript 库（在 `public/javascripts` 中）、图像（在 `public/images` 中）和 CSS 样式表（在 `public/stylesheets` 中）。这个文件夹还包含几个“分发”脚本和一个 `.htaccess` 文件，在某些情况下可用于运行你的应用程序（例如当你选择使用 CGI 或 FastCGI 执行方法时——这两种方法都不推荐）。

- `test`：包含 Rails 应用程序的测试子系统。这个文件夹将在本章后面的“测试”部分进行更详细的介绍。

- `tmp`：临时存储区域，用于存储由你的 Rails 应用程序创建和使用的数据（包括缓存和会话文件）。

在本章接下来的部分中，当你创建文件以使你的基础应用程序工作时，我将再次简要提到其中一些文件夹。

#### 数据库配置

之前我说过 Rails 应用程序通常依赖于数据库。考虑到这一点，在此阶段有必要在你的数据库服务器上为你的应用程序创建一个数据库。

**注意**

你*可以*开发一个无需永久存储数据或无需数据库即可运行的应用程序，但这并不典型。

默认情况下，你的 Rails 应用程序将使用 SQLite 数据库，并且当你首次运行数据库迁移（稍后介绍）时，它会自动生成该数据库。但是，如果你使用任何其他数据库引擎，则为你的应用程序创建数据库的技术将因数据库类型以及数据库服务器的安装方式而异。

数据库配置设置存储在 `database.yml` 中。由于我们使用的是 SQLite，因此无需更改这些设置，但无论如何还是值得一看。

忽略注释，你会在 `database.yml` 中注意到三个主要部分，名为“development”、“test”和“production”。这些部分代表你的应用程序可以运行的三种不同*环境*。例如，在开发时，你希望你的应用程序返回详细的错误消息并自动检测你对代码所做的更改。在生产环境（最好将其视为“部署”环境）中，你希望速度快、有缓存并且非详细的错误消息。提供测试环境是为了可以在与你常规数据不同的数据库上进行测试。“development”部分用于配置你的本地开发环境。

`database.yml` 告诉 Rails 如何访问与应用程序关联的数据库，因此确保这些细节正确至关重要。如果不正确，当你尝试运行最终的应用程序时，你会收到错误消息（不过，值得庆幸的是，这些错误通常会给出一

些很好的线索来告诉你如何解决问题）。

#### 使用脚手架

一个没有任何模型的 Rails 应用程序根本不是一个可工作的应用程序。你构建的任何应用程序都需要至少一个模型。在我们的例子中，我们首先要关注虚拟日记中“条目”的概念。

Rails 有一个称为*脚手架*的概念，它将生成默认的（但功能完整的）代码，这些代码将执行必要的数据库和代码工作，以创建一个模型、该模型的控制器以及一些用于与该模型数据交互的默认视图。可以逐步完成，甚至完全手动完成，但脚手架使你能够更快地启动和运行。

回想一下我们之前用来生成 Rails 项目所有必需文件的 Rails 生成器。脚手架是比这更高一级的逻辑步骤。脚手架不是创建 Rails 项目所需的文件，而是创建一些代码（包括用于为模型创建数据库表的数据库*迁移*）和视图，这些代码和视图用于在应用程序中表示单个模型。

然后，你可以在这个基础脚手架上构建自己的额外视图和控制器方法。它旨在为你提供一个快速启动，而无需你从头开始编码所有内容（当然，如果你愿意，也可以从头开始编码，特别是如果你的目标与脚手架提供的功能大相径庭时）。

**注意**

在 Rails 中，模型和数据库表通常有直接关系。如果你有一个名为 `Entry` 的模型，那么默认情况下，它将与名为 `entries` 的数据库表相关联。Rails 负责处理模型类名和数据库表名之间的复数化。

对于我们的日记应用程序，条目最初将仅包含一个标题和一些内容。还有 Rails 默认添加到表中的其他属性（或数据库意义上的“列”），例如 `id`（一个唯一的数字标识符）。默认迁移代码中还添加了一个指令来创建时间戳列：`created_at`（创建行/关联对象的时间戳）和 `updated_at`（上次修改行/关联对象的时间戳）。由于这种自动化，只需要向脚手架生成器指定两个自定义的附加属性即可开始。

要为你的 `entries` 表生成脚手架，请再次使用 `generate` 脚本：

```
rails generate scaffold Entry title:string content:text
invoke  active_record
create    db/migrate/20200807024733_create_entries.rb
create    app/models/entry.rb
invoke    test_unit
create      test/models/entry_test.rb
create      test/fixtures/entries.yml
invoke  resource_route
route    resources :entries
invoke  scaffold_controller
create    app/controllers/entries_controller.rb
invoke    erb
create      app/views/entries
create      app/views/entries/index.html.erb
create      app/views/entries/edit.html.erb
create      app/views/entries/show.html.erb
create      app/views/entries/new.html.erb
create      app/views/entries/_form.html.erb
invoke    test_unit
create      test/controllers/entries_controller_test.rb
create      test/system/entries_test.rb
invoke    helper
create      app/helpers/entries_helper.rb
invoke      test_unit
invoke    jbuilder
create      app/views/entries/index.json.jbuilder
create      app/views/entries/show.json.jbuilder
create      app/views/entries/_entry.json.jbuilder
invoke  assets
invoke    scss
create      app/assets/stylesheets/entries.scss
invoke  scss
create    app/assets/stylesheets/scaffolds.scss
```

脚手架生成器为我们做了很多工作！生成器创建了一些视图文件（在 `app/views/entries` 中），使我们能够查看我们的条目、创建新条目和编辑它们。它还生成了一个“entries”控制器（在 `app/controllers` 中）、一些虚拟测试（在 `test/*` 中）和一个数据库迁移（在 `db/migrate` 中；请注意，迁移的文件名以时间戳开头，因此它会有所不同）。

但是什么是数据库迁移，它为什么重要？

#### 数据库迁移

我之前提到过，在 Rails 中，模型和数据库表是直接相关的。因此，与 Rails 模型相关的表必须在数据库中存在。

迁移提供了一种基于 Ruby 的方式来定义数据库表。你无需自己编写 SQL，而是指定你想要存在的表、列和索引，然后运行迁移，Rails 的 ActiveRecord 库会为你完成繁重的工作。更棒的是，你可以对同一个表进行多次迁移，这样如果你以后决定向表中添加一列，你可以创建一个新的迁移并指定你想要添加一个新列。

迁移被认为是可取的，因为它们提供了一种编程方式来*升级*和*降级*数据库。由于迁移是普通的源代码，如果需要，你也可以将它们放入你的源代码管理系统中，并在多个开发者之间共享。迁移提供了抽象化和机械化，使得管理与 Rails 应用程序相关的数据库更改变得容易。

你在上一节中运行的脚手架生成器生成了一个数据库迁移。让我们看看它是如何工作的。你可以在 `db/migrate` 目录中找到它——它的文件名将以 `"create_entries.rb"` 结尾，因为文件名的第一部分是时间戳。它应该包含以下内容：

```ruby
class CreateEntries < ActiveRecord::Migration[6.0]
def change
create_table :entries do |t|
t.string :title
t.text :content
t.timestamps
end
end
end
```

一个单一的迁移在单个文件中定义为一个继承自 `ActiveRecord::Migration` 的类，它使用 `create_table` 方法创建 `entries` 表，该方法接收一个表示表名的符号（`:entries`）和一个代码块，在代码块中可以定义属性/列。

在这种情况下，创建了一个名为 `title` 的字符串列和一个名为 `content` 的文本列。还创建了“时间戳”列。在撰写本文时，这些是 `created_at` 和 `updated_at`；它们分别存储创建行的时间和上次修改行的时间。

**注意**

字符串列和文本列之间的区别在于，经典地，字符串列用于存储短的（通常是固定长度的）文本字符串，而文本列可以存储短字符串和非常长的文本块。

你的应用程序已经准备好了一个迁移来创建 `entries` 表。要让它运行，你需要调用一个名为 `db:migrate` 的*rake 任务*（有关这些任务的更多信息，请参见下面的“Rake 任务”边栏），该任务将运行所有尚未处理的迁移：

```
rake db:migrate
== 20200807024733 CreateEntries: migrating ====================================
-- create_table(:entries)
-> 0.0010s
== 20200807024733 CreateEntries: migrated (0.0011s) ===========================
```

输出验证了 `CreateEntries` 迁移已运行，现在 `entries` 表（具有指定的列）存在于与你的应用程序关联的数据库中。本质上，你现在有了一个随时可以使用的 Rails 应用程序！

**注意**

关于迁移，本节的篇幅所能涵盖的还有很多。幸运的是，Rails 文档团队有一个关于迁移、它们如何工作以及如何创建和自定义你自己的迁移的精彩指南。你可以在[`https://guides.rubyonrails.org/migrations.html`](https://guides.rubyonrails.org/migrations.html)找到迁移指南。

**Rake 任务**

Rake 任务是与你的应用程序相关的管理任务，由 Rake 工具管理。Rake，意思是“Ruby Make”，是一个你可以用来处理和触发对 Ruby 项目和代码执行操作的工具，它通常用于 Rails 项目中，以执行诸如启动单元测试和执行迁移等操作。

要执行一个 Rake 任务，你只需运行 `rake` 后跟任务名称：

```
rake <task_name>
```

你也可以像这样获取所有可用 Rake 任务的列表：

```
rake --tasks
```

使用 Rails 6，默认有 67 个任务。为了节省空间，这里不列出它们，但值得浏览列表以了解有哪些任务可用。

#### 运行基础的、脚手架构建的应用

你已经运行了脚手架生成器，查看了 `entries` 表的数据库迁移，并使用 `db:migrate` rake 任务使你的数据库与代码同步。这就是你获得一个可工作应用程序所需要做的一切！要尝试它，你需要运行提供基本 Web 服务器的 `server` 脚本，通过它可以访问应用程序：

```
rails server
=> Booting Puma
=> Rails 6.0.3.2 application starting in development
=> Run `rails server --help` for more startup options
Puma starting in single mode...
* Version 4.3.5, codename: Mysterious Traveller
* Min threads: 5, max threads: 5
* Environment: development
* Listening on tcp://127.0.0.1:3000
* Listening on tcp://[::1]:3000
Use Ctrl-C to stop
```

此时，应用程序处于闲置状态。这是因为它在等待服务 HTTP 请求（例如来自你的 Web 浏览器的请求）。

打开你选择的 Web 浏览器，使用输出提供的 URL（本例中为 `http://localhost:3000/`，但根据你的操作系统和网络设置，你的机器上可能是 `http://127.0.0.1:3000/`）访问该应用程序。你应该会看到一个类似于图 13-2 的页面。

![../images/340896_4_En_13_Chapter/340896_4_En_13_Fig2_HTML.jpg](img/340896_4_En_13_Fig2_HTML.jpg)

**图 13-2** 默认的 Rails 应用程序 index.html 页面

你看到的页面是来自 `public` 文件夹的 `index.html` 文件。这是因为如果在 Rails 应用程序中找不到与你的 Web 浏览器加载的 URL 关联的操作，Rails 应用程序应返回 `public` 文件夹中的文件（如果有匹配的文件），否则返回错误消息。由于 Web 服务器上默认加载的页面通常是 `index.html`，因此返回 `public/index.html`。

当你为 `Entry` 模型生成脚手架时，创建了一个名为 `entries` 的控制器，即 `app/controllers/entries_controller.rb`。默认情况下，你使用格式为 `http://[hostname]/[controller]/[action]` 的 URL 访问 Rails 应用程序中的控制器方法。

**注意**

不要过于担心这个，但为了完整性，即使 `http://[hostname]/[controller]/[action]` 是默认格式，它也可以被覆盖。由于 `entries` 是作为脚手架*资源*创建的，你也可以使用 `http://[hostname]/entries/[id]` 作为 `http://[hostname]/entries/show/[id]` 的替代方案，因为路由会自动创建，根据使用的 HTTP 动词（`GET`、`PUT`、`POST` 或 `DELETE`）将请求路由到某些方法——例如，一个 `DELETE` HTTP 请求可以在适用时自动路由到 `destroy` 动作。

因此，对于这个应用程序，加载 `http://localhost:3000/entries`（将 `localhost` 替换为你本地机器上使用的主机名）。没有指定动作名称，但默认情况下假设动作名称为 `index`，并且脚手架已经实现了这个动作。如果成功，你会看到一个基本条目列表，如图 13-3 所示。

![../images/340896_4_En_13_Chapter/340896_4_En_13_Fig3_HTML.jpg](img/340896_4_En_13_Fig3_HTML.jpg)

**图 13-3** 条目脚手架的基本列表或索引视图

图 13-3 中的条目列表明显是空的。这是因为你的 `entries` 表中没有数据。不过，表的列标题很明显（`Title` 和 `Content`），并且有一个 New Entry 链接。

点击 New Entry 会将你带到 `http://localhost:3000/entries/new`——`entries` 控制器中的 `new` 方法——并向你展示一个包含表单的页面，该表单允许你填写单个条目的数据。这个视图如图 13-4 所示。

![../images/340896_4_En_13_Chapter/340896_4_En_13_Fig4_HTML.jpg](img/340896_4_En_13_Fig4_HTML.jpg)

**图 13-4** entries 控制器的 new 方法，用于创建新条目

至此，你可以创建新的



