# 仅在安装了……时才能使用的类

请注意，之前的示例涉及的是提供*独立*功能层的软件包，但这些功能都具有*相同的依赖项*（本例中是其他 Symfony 组件或整个 Symfony 框架）。接下来的示例将涉及软件包内具有不同依赖关系的功能层。

让我们来看看包含 [Monolog](https://github.com/Seldaek/monolog) 日志记录器的 [`monolog/monolog`](https://packagist.org/packages/monolog/monolog) 包。该包的主要类是 `Logger` 类（显而易见）。然而，日志消息的实际处理是由 `HandlerInterface` 的实例完成的。通过组合不同的处理器、激活策略、格式化程序和处理器，可以配置日志记录的每一部分。该包试图为所有你能写入日志消息的地方提供支持，例如文件、日志服务器、数据库等。这产生了以下文件列表（这个列表相当大，但仍然比实际列表短）：

```
.
├── Formatter
│   ├── ChromePHPFormatter.php
│   ├── FormatterInterface.php
│   ├── GelfMessageFormatter.php
│   ├── JsonFormatter.php
│   ├── LogstashFormatter.php
│   └── WildfireFormatter.php
├── Handler
│   ├── AmqpHandler.php
│   ├── BufferHandler.php
│   ├── ChromePHPHandler.php
│   ├── CouchDBHandler.php
│   ├── CubeHandler.php
│   ├── DoctrineCouchDBHandler.php
│   ├── ErrorLogHandler.php
│   ├── FingersCrossedHandler.php
│   ├── FirePHPHandler.php
│   ├── GelfHandler.php
│   ├── HandlerInterface.php
│   ├── HipChatHandler.php
│   ├── MailHandler.php
│   ├── MongoDBHandler.php
│   ├── NativeMailerHandler.php
│   ├── NewRelicHandler.php
│   ├── NullHandler.php
│   ├── PushoverHandler.php
│   ├── RavenHandler.php
│   ├── RedisHandler.php
│   ├── RotatingFileHandler.php
│   ├── SocketHandler.php
│   ├── StreamHandler.php
│   ├── SwiftMailerHandler.php
│   ├── SyslogHandler.php
│   ├── TestHandler.php
│   └── ZendMonitorHandler.php
├── Logger.php
└── Processor
    ├── MemoryProcessor.php
    ├── ProcessIdProcessor.php
    └── PsrLogMessageProcessor.php
```

开发者可以安装这个包，并开始为*其开发环境中已有*的任何存储设施实例化处理器类。作为用户，你无需考虑应该安装哪个包，始终使用主包即可。这似乎具有很高的可用性因素：难道这不简单吗？无论你处于何种情况，只需安装 `monolog/monolog` 包，即可立即使用（这被称为“开箱即用”的方法）。

正如我们将要看到的，这种设计选择给用户和包维护者都带来了诸多复杂性。问题是：这个包并未完全诚实地声明其依赖关系。它包含了各种功能的代码，但所有这些代码需要许多不同的额外组件才能正常运行。例如，`MongoDBHandler` 需要安装 `mongo` PHP 扩展。现在当我安装这个包时，Composer 不会验证该扩展是否已安装，因为它被列为包定义文件中的一个可选依赖项（`ext-mongo`，位于 `suggest` 键下）：

```
{
  "name": "monolog/monolog",
  ...
  "require": {
    "php": ">=5.3.0",
    "psr/log": "~1.0"
  },
  ...
  "suggest": {
    "mlehner/gelf-php": "发送日志消息到 GrayLog2",
    "raven/raven": "发送日志消息到 Sentry",
    "doctrine/couchdb": "发送日志消息到 CouchDB",
    "ext-mongo": "发送日志消息到 MongoDB",
    "aws/aws-sdk-php": "发送日志消息到 AWS 服务"
    ...
  },
  ...
}
```

因此，如果我的开发环境中没有安装 `mongo` 扩展，但安装了 `monolog/monolog` 包，并且我想使用它的 `MongoDBHandler` 将日志消息存储在 Mongo 数据库中，我就必须*手动*将 `ext-mongo` 作为依赖项添加到自己的项目中：

```
{
    "require": {
        "ext-mongo": ...
    }
}
```

我遇到的第一个阻碍问题是，我不知道需要安装哪个版本的 `mongo` PHP 扩展才能使用 `MongoDBHandler`。除了尝试安装最新的稳定版本并*希望*它被 `MongoDBHandler` 支持之外，没有其他办法。只有当 `MongoDBHandler` 附带能够完全指定其行为的单元测试时，我才能确切知晓这一点。然后我可以运行测试，看看它们是否与我刚安装的特定版本 `ext-mongo` 兼容。这是我对将 `MongoDBHandler` 作为 Monolog 核心包的一部分这一设计选择的第一个反对意见。

对这种方法的第二个反对意见是，它迫使我向*自己项目的*依赖项列表中添加 `mongo` 扩展。这是非常错误的，因为它不是*我的*项目的依赖项，而是 `monolog/monolog` 包的依赖项：它是该包中*某个类的*依赖项。我自己的项目可能完全不包含任何与 MongoDB 相关的代码，却因为我想使用 `MongoDBHandler` 类而不得不在我的项目中要求安装 `mongo` 扩展。

因此，`monolog/monolog` 包未能妥善处理其依赖关系，我不得不自己来处理。但这与我使用依赖项或包管理器来安装*我的*每个依赖项作为供应商包的原因大相径庭。我希望包能够*完全负责管理自己的依赖关系*：了解包内每个类的依赖关系并猜测需要手动安装哪些才能使用它们，这不是我的责任。此外，我不应该成为那个需要找出哪个版本的依赖项与包内代码兼容的人。这是包维护者的任务。

那么，为什么 `monolog/monolog` 的维护者没有将 `ext-mongo` 依赖项添加到所需的包列表中呢？嗯，想象一下，一个开发者只想使用 `StreamHandler`，它只是将日志消息添加到实际文件系统中的文件里。他们不需要 Mongo 数据库，也不需要安装 `mongo` 扩展。如果 `ext-mongo` 是必需的依赖项，那么安装 `monolog/monolog` 包将迫使他们也安装 `mongo` 扩展，即使真正需要该扩展的代码在他们的环境中永远不会被执行。这就是为什么 `ext-mongo` 只是一个*建议的依赖项*。

但这个理由适用于 `monolog/monolog` 包提供的每一个特定的处理器。并且几乎所有的处理器都将被某个特定的用户独占使用，这意味着该包同样多次违反了*共同复用原则*。对于包中的任何一个处理器，其他处理器及其可选的依赖项可能永远不会被同时使用。



### 建议重构

解决这个问题的方法很简单：拆分 `monolog/monolog` 包。每个处理器应该拥有自己的包，并包含其*真正*的依赖项。例如，`MongoDBHandler` 应位于 `monolog/mongo-db-handler` 包中：

```
{
    "name": "monolog/mongo-db-handler",
    "require": {
        "php": ">=5.3.2",
        "monolog/monolog": "~1.6",
        "ext-mongo": ">=1.2.12,<1.6-dev"
    }
}
```

这样一来，每个特定处理器包都可以明确声明其依赖项以及这些依赖项支持的版本，并且不再存在可选的依赖项（请稍加思考：依赖项如何才能真正做到“可选”？）。如果我选择安装 `monolog/mongo-db-handler`，我可以放心，每个依赖项都会为我检查，并且在安装该包后，其中的每一行代码都可以在我的开发环境中执行。

![具有显式依赖关系的 `monolog` 包。](img/common-reuse-principle----monolog-packages.png)

具有显式依赖关系的 `monolog` 包。

此前，`monolog/monolog` 的包定义文件包含了一些有用的建议，提示用户可安装哪些其他扩展和包以解锁某些功能。现在，既然 `ext-mongo` 依赖项已移至 `monolog/mongo-db-handler` 包，用户如何知道他们可以使用 Mongo 数据库来存储日志消息？好吧，这个 `monolog/mongo-db-handler` 包本身可以列在 `monolog/monolog` 包的建议依赖项下：

```
{
  "name": "monolog/monolog",
  ...
  "suggest": {
    "monolog/mongo-db-handler": "将日志消息发送到 MongoDB",
    "monolog/gelf-handler": "将日志消息发送到 GrayLog2",
    "monolog/raven-handler": "将日志消息发送到 Sentry",
    ...
  },
  ...
}
```

### 一个包应该“可链接”

让我们最后再看一下 `MongoDBHandler`，因为它目前仍然是 `monolog/monolog` 包的一部分。我们已经得出结论：安装该包后，如果不先安装 `mongo` PHP 扩展，你将无法使用这个类。如果不这样做，并尝试使用这个特定的处理器，我们将会遇到各种错误，尤其是与未找到类相关的错误。然而，`MongoDBHandler` 内部的代码在严格意义上是正确的，只是在这个项目的上下文中无法工作。

我们需要在这里就正确性进行概念上的划分，这种划分在 PHP 开发者中并不常见。在许多编程语言中，代码问题可能发生在*编译*时或*链接*时。编译代码意味着检查其语法、构建抽象语法树、将高级代码转换为低级代码。编译步骤的结果是目标文件，需要将它们链接在一起才能执行。在链接过程中，对类和函数的引用将被验证。如果某个函数或类在任何目标文件中都未定义，链接器将产生错误。

PHP 的一个特点是它没有链接过程。是的，它会编译代码，但如果一个类或函数不存在，只有在运行时才会被发现，而且即使在大多数情况下，也会发现得很晚。

我坚信，尽管 PHP 允许我们在这一点上非常灵活，但我们必须教会自己更多地以“编译型语言”的方式思考。我们必须问自己：这段代码能编译吗？当然，否则它就是格式错误的代码。而对于我包中每个明确的、非可选的依赖项，我们得问：这段代码能“链接”吗？如果 `MongoDBHandler` 仍然留在 `monolog/monolog` 包中（该包将 `mongo` 扩展作为建议依赖项），那么答案将是“不能”。如果我们将 `MongoDBHandler` 移至它自己的 `monolog/mongo-db-handler` 包（该包对 `ext-mongo` 有显式依赖），那么答案将是“能”，正如它应该的那样。

### 更清晰的发布

我想在此讨论 `monolog/monolog` 包的最后一个特性，这再次指向我们应该为每个特定处理器创建独立包的方向。

正如我们在关于*发布/复用等价原则*的章节中看到的，一个包要成为一个好的软件产品至关重要。优秀软件的一个重要特征是，新版本不会引入向后兼容性的破坏。然而，`monolog/monolog` 包中的 `MongoDBHandler` 显示了为向后兼容而斗争的明显迹象：

```
...

class MongoDBHandler extends AbstractProcessingHandler
{
    ...

public function __construct($mongo, $database, $collection, ...)
    {
        if (!($mongo instanceof MongoClient
            || $mongo instanceof Mongo)) {
            throw new InvalidArgumentException('...');
        }

...
    }

...
}
```

第一个构造函数参数 `$mongo` 根本没有预定义类型。相反，参数的有效性在构造函数内部进行检查，并且这个验证步骤允许我们使用两种不同的 `$mongo` 对象。它应该是 `MongoClient` 或 `Mongo` 的实例。两者都来自 `mongo` PHP 扩展的类，但从扩展的版本 `1.3.0` 开始，`Mongo` 类已被弃用。

所以现在这个类的构造函数中有一个丑陋的 `if` 子句，它阻止了 `$mongo` 参数被严格类型化，即使我在开发环境中安装了最新版本的 `mongo` 扩展。这应该是没有必要的。我希望处理器看起来像这样：

```
...

class MongoDBHandler extends AbstractProcessingHandler
{
    ...

public function __construct(MongoClient $mongo, $database, ...)
    {
        // 无需额外验证

...
    }

...
}
```

但如果我们移除这个 `if` 子句，这个类对于系统中安装了较旧版本 `mongo` 的用户来说将毫无用处。

解决这一困境的唯一方法是在 `monolog/monolog` 包的版本控制仓库中创建额外的分支：为需要特殊处理的 MongoDB 版本范围创建分支，例如 `monolog/monolog@mongo_db_older_than_1_3_0` 和 `monolog/monolog@mongo_db`。当然，这很快就会变成一团糟。`monolog/monolog` 包还有更多处理器可能需要此类处理。

让我们快进到已经建议的解决方案：将 `MongoDBHandler` 移到它自己的包中：

```
{
    "name": "monolog/mongo-db-handler",
    "require": {
        "php": ">=5.3.2",
        "monolog/monolog": "~1.6",
        "ext-mongo": ">=1.2.12,<1.6-dev"
    }
}
```

这个 `monolog/mongo-db-handler` 包托管在单独的仓库中，因此它不需要跟上核心 `monolog/monolog` 包的版本。这意味着可以添加与不同版本 `mongo` 扩展相对应的分支。例如，你可以有一个 `1.2` 分支和一个 `1.3` 分支，分别对应所支持的 `mongo` 扩展版本。然后，安装了 `1.2` 版本 `mongo` 扩展的用户可以将其添加到项目的包定义文件中：

```
{
    "require": {
        "monolog/monolog-db-handler": "1.2.*"
    }
}
```

拥有最新版本 `mongo` 扩展的用户只需选择 `"~1.3"` 作为版本约束即可。



## 根据（可选）依赖项拆分包不仅对包的使用者有利，也能极大地帮助维护者。

他们可以让其他人来维护特定于 MongoDB 的处理程序包，让一位本就密切关注 `mongo` 扩展版本的人来负责。此人不必具备修改核心 `monolog/monolog` 包的权限。核心包由此自动变得更稳定，因为它改动的理由更少了（可参考下一章关于*共同闭包原则*的内容）。这对其用户而言本身就是一件好事，他们无需因为某个自己并未使用的处理程序发生变更，而去跟踪每个新发布的版本。

### 附加功能

我们探讨了明显与非明显的功能层级，以及为何这些特征会构成违反*共同复用原则*的包。有时功能并非真正的层级，而是某个单独类，这类类同样不应归属于某个包内。在本例中，就是我自行创建的 [`matthiasnoback/microsoft-translator`](https://packagist.org/packages/matthiasnoback/microsoft-translator) 包中的 `CachedClient` 类。它包含 [MicrosoftTranslator](https://github.com/matthiasnoback/microsoft-translator) 库，该库可用于通过 Microsoft（必应）翻译 API 来翻译文本。这个翻译器依赖于 [`kriswallsmith/buzz`](https://packagist.org/packages/kriswallsmith/buzz) 包，其中包含了 [Buzz](https://github.com/kriswallsmith/Buzz) 浏览器。Buzz 是一个简单的 HTTP 客户端，而我的包利用其 `Browser` 类向 Microsoft OAuth 和翻译 API 发起 HTTP 请求，从其（精简后的）目录结构便可猜到这一点：

```
.
├── Buzz
├── Exception
├── MicrosoftOAuth
└── MicrosoftTranslator
```

在开发此库的过程中，我意识到我的应用程序可能会向 Microsoft 翻译 API 发起大量重复调用。例如，它会多次请求将单词“Submit”翻译成荷兰语。尽管每次都会触发新的 HTTP 请求，但 API 的响应始终相同。为了避免这些重复请求，我决定为包添加一个缓存层，并认为通过将 Buzz 浏览器客户端包装在 [`CachedClient`](https://github.com/matthiasnoback/microsoft-translator/blob/master/src/MatthiasNoback/Buzz/Client/CachedClient.php) 中是个好主意。`CachedClient` 会分析每个传入的请求，并在缓存中查找是否已处理过此请求。如果是，则直接返回缓存的响应；否则，将请求转发给真正的 Buzz 客户端，随后将新的响应存储到缓存中。

![`microsoft-translator` 包的依赖关系图。](img/common-reuse-principle----microsoft-translator-packages-before.png)

`microsoft-translator` 包的依赖关系图。

尽管当时我认为这个库的设计相当不错，但现在我会尝试消除对 Buzz 的依赖。Buzz 并没有什么特别之处，以至于这个包*真的*需要它。实际上，它需要的仅仅是“某个 HTTP 客户端”。因此，我会为 HTTP 客户端定义一个接口（`HttpClientInterface`），然后创建一个单独的包 `matthiasnoback/microsoft-translator-buzz`，用于提供基于 Buzz 实现的 `HttpClientInterface`。

但这个库的设计还存在另一个问题：它包含了这个极其有用的 `CachedClient` 类。正因为如此有用，（几乎）每个使用此包的用户都会将该 `CachedClient` 类与包中的其他类一起使用。所以这里没有立即违反*共同复用原则*。然而，假设你的项目已经依赖于 `kriswallsmith/buzz` 包，并且你需要一个针对 Buzz 浏览器客户端的缓存实现。`matthiasnoback/microsoft-translator` 包已经包含了这样的实现，因此你只需安装它，仅使用其中的 `CachedClient` 类，而无需同一包中的其他类。这就很清楚地表明，该包确实违反了*共同复用原则*：如果你使用了这个包中的一个类，你不会使用该包中*所有*其他的类。

#### 建议的重构

正如你可能已经猜到的，这个问题的解决方案是将 `CachedClient` 类提取出来，放到另一个与 Microsoft 翻译器毫无关联的包 `matthiasnoback/cached-buzz-client` 中，该包仅依赖于 `kriswallsmith/buzz`。这样一来，任何人都可以在其项目中仅安装此包，并将缓存层用于 Buzz 客户端。甚至更好的是：这个包可以与 `microsoft-translator` 包独立演进。其他人可以通过添加功能或修复 bug 来为其做贡献。这些改进将对所有依赖 `matthiasnoback/cached-buzz-client` 包的用户开放。

![将 `CachedClient` 类移出后，`microsoft-translator` 包的依赖关系图。](img/common-reuse-principle----microsoft-translator-packages-after.png)

将 `CachedClient` 类移出后，`microsoft-translator` 包的依赖关系图。



##### 子包

我们刚才讨论的 `CachedClient` 类是一个单一类的“额外功能”的好例子。为了仅使用一个类就在项目中安装包含多个类的整个包似乎有些小题大做。但当然，这是一个渐变的问题：一个包中，有多少个类或多大比例的类可以保持完整而不被拆分成多个其他包，才是可以接受的？

一个包含一组可以一起重用、而实际上不需要包中其余部分的包的典型案例是 [`friendsofsymfony/rest-bundle`](https://packagist.org/packages/friendsofsymfony/rest-bundle) 包。它包含了 [`FOSRestBundle`](https://github.com/FriendsOfSymfony/FOSRestBundle)，这是一个 Symfony 的扩展，可帮助你创建 REST API。它有几个*功能分层*，但其中一层特别有趣：它似乎独立存在，与该包的其它彼此关联的功能分离开来。这个功能被称为 [`QueryParamFetcher`](https://github.com/FriendsOfSymfony/FOSRestBundle/blob/master/Request/ParamFetcher.php)。它用于验证查询和请求参数（例如，断言“`page` 查询参数是一个正整数”）。

```
.
├── Controller
│   └── Annotations
        ├── QueryParam.php
        └── RequestParam.php
├── Decoder
├── EventListener
├── Request
│   ├── ParamFetcherInterface.php
│   ├── ParamFetcher.php
│   ├── ParamReaderInterface.php
│   ├── ParamReader.php
├── Response
├── Routing
└── View
```

`QueryParamFetcher` 被添加到该包中，因为 Symfony 框架本身没有提供这样的验证框架。我认为框架确实应该自身提供此功能，因为仅仅信赖查询参数而未对其进行充分清理和验证，会导致许多错误。因此，`FOSRestBundle` 提供此功能是非常好的。但问题是：如果我想在自己的应用程序中使用它，我需要将 `rest-bundle` 包添加为依赖项，即使我没有用到该包中的其他任何功能。这很糟糕，因为我仍然需要将这个包加载到我的 Symfony 项目中并进行配置，这可能会对我的应用程序产生副作用（即使该包的维护者已经将这种可能性降到了最低）。

将这一组类移到另一个包中，例如 `query-param-fetcher`，将是轻而易举的事。`rest-bundle` 包本身可以依赖于这个新包，同时，所有像我一样希望单独使用这个强大功能的开发者也能做到这一点。

## 结论

关于*共同复用原则*，我们已经了解了很多。现在应该清楚，有一些充分的理由来拆分包。这些理由对用户和维护者都有好处。一个遵循*共同复用原则*的包具有以下特征：

-   **内聚性**：它包含的所有类都是关于同一事物的。用户不需要为了只使用一个类或一组类而安装整个包。
-   **无“可选”依赖项**：它的所有依赖项都是真正的需求，这些依赖项被显式声明，并具有合理的版本范围。用户无需手动向他们的项目添加额外的依赖项。
-   **利用依赖反转** 使依赖项变得抽象而非具体。
-   **因此，它们是开闭原则的体现**：添加或修改替代实现并不意味着修改这个包，而是创建一个额外的包。

#### 指导性问题

为了帮助你决定每个类是否应该属于你正在开发的包，我创建了一些指导性问题。在实践中，我倾向于直接在我正在开发的包内创建类。之后，基于通过问自己这些问题而明确的一些思考，我可能会决定是否将其移到另一个包：

-   这个类是否引入了依赖项？如果是，这个依赖项是可选的/建议性的吗？如果是这样，你就需要创建一个包含此类的新包，并显式声明其依赖项。
-   这个类在没有包中其余部分的情况下是否有用？如果有用，你就需要创建一个新包，以便用户可以分别依赖于前者和/或后者的包。

问自己这两个问题，并遵循它们给出的建议，将自动根据依赖性和功能性来划分你的包。这两个概念也正是人们会依赖一个包而不会依赖另一个包的主要原因：该包是否引入了过多或过少他们需要的功能，以及它的依赖项是否与他们自己项目的依赖项兼容。如果一个包的依赖项或功能与用户的需求不匹配，他们就不会安装这个包。

#### 何时应用该原则

你可以在包开发周期的不同时刻应用*共同复用原则*，例如，当你为现有类创建一个新包时。你需要做的第一件事是将那些*总是被一起使用*的类分组，并将它们放入一个包中。当你需要类 `A` 且*它*需要类 `B` 时，将这些类放入不同的包（`package-a` 和 `package-b`）中是个坏主意。分离这些类将要求想要使用类 `A` 的开发者同时安装 `package-a` 和 `package-b`。

但是，在向现有包添加新类时，也应该持续应用*共同复用原则*。你需要检查你即将添加的新类是否将*总是*与该包中的所有其他类一起被使用。很可能的是，通过向包中添加一个新类，你是在给这个包增加一些并非所有将该包作为依赖项的项目用户都会使用的功能。

#### 何时违反该原则

正如我们将在本书下一部分中看到的（其中包含许多现实中的包设计示例），*共同复用原则*是一个只能被最大化的原则。你不可能*总是*完美地遵循它。可以想象，在某些时候，你可能会选择将两个*可以*分开使用的类放在同一个包中。这样你会严格地违反该原则，但这样做可能有充分的理由。首先：便利性。你创建的每一个包都需要一些额外的维护工作。这需要你作为包的维护者投入时间和精力，并且你能够或愿意维护的包的数量是有限的。

另一个违反该原则的原因是你可能非常了解你的目标受众。当你了解到几乎所有使用你包的开发者都是在使用 Laravel 框架构建的项目中使用它时，你可以不那么严格地遵循*共同复用原则*，并向你的包中添加一些可能只在某人使用全栈 Laravel 框架时才有意义的类。这些类通常应属于一个单独的包，因为理论上它们可以分开使用，但在实践中它们总是被一起使用，这使你可以将它们放在同一个包中。



#### 为何不应违反该原则

然而，在大多数情况下，有以下充分理由支持*不*违反*共同复用原则*：包中的每个类都容易发生变化。也许它的某个方法存在错误，或者某些功能需要修改，甚至其接口需要调整并引入向后兼容性破坏。作为包的使用者，你需要跟踪所有变更，并决定是否以及何时升级到新版本。这需要时间，因为升级包后，你必须检查项目中所有使用该包中类的部分。你或许为此编写了自动化测试，也可能没有。

然而，你不能选择*不*升级。你需要确保项目依赖所有包的最新稳定版本，以防止未来出现问题。如果你依赖的包很庞大，包含大量类并涉及各种功能，升级它将是个大麻烦。项目代码与包代码之间存在许多接触点，这意味着变更会产生大量副作用。

相反，当你依赖的包很小时，跟踪变更会更容易，升级包的痛苦也会减轻。接触点会更少，升级破坏项目的可能性也因此小得多。

因此，保持包小巧并只放入用户实际会使用的类，将极大地帮助你的包的用户。这样他们就能无所畏惧地升级依赖。

## 共同封闭原则

在上一章中，我们讨论了*共同复用原则*。这是包内聚性的第二条原则，它告诉我们应将那些会与包内其他类一起使用的类放入同一个包中。如果用户想单独使用某个类或一组类，那就需要拆分包。

包内聚性的第三条原则称为*共同封闭原则*。它与*共同复用原则*密切相关，因为它为你提供了关于粒度的另一个视角：针对哪些类应该放在一个包里、哪些不应该，你会得到另一个答案。该原则指出：

> 包中的类应对相同类型的变更共同封闭。影响某个包的变更将影响该包中的所有类。

因此，“共同封闭”实际上意味着针对相同类型的变更*被封闭*。就包中的代码而言，这意味着当需要变更时，所请求的变更很可能只会影响一个包。反之，当需求发生变化并影响一个包时，它很可能影响该包内的所有类。

这一原则的主要依据是，我们希望将变更限制在尽可能少的包中。那些将你的包作为依赖项添加到其项目中的人，可能会持续跟踪该包的新版本，以保持项目所有代码处于最新状态。当包的新版本可用时，用户会升级项目以使用新版本。但他们只会在*你*对包所做的更改与*他们*项目中使用该包的方式相关时才这么做，因为每次升级都需要他们验证代码在新版本包下仍能正确运行。

作为包的维护者，你应该遵循*共同封闭原则*，以防止自己因各种不相关的原因而“打开”一个包进行修改。这有助于你避免发布与大多数用户无关的新版本。基于这一目标，该原则建议你将具有不同变更原因的类放入不同的包中。

这些原因可以分为几种类型，我们将在以下章节逐一讨论。

### 依赖项之一的变更

设想一个仍使用已废弃的 PHP `mysql_*` 函数与 MySQL 数据库交互的包。你决定移除包中所有出现这些函数的地方，转而[使用更好的替代方案 PDO](http://www.phptherightway.com/#databases)。你开始着手处理，但很快发现包内所有类中只有两个类需要修改。这意味着该包违反了*共同封闭原则*：包内的文件并未对相同类型的变更全部封闭。只有某些类受到最近需求变更的影响，而许多类则不受影响。换句话说：大多数类对与数据库管理相关的变更是封闭的，而有些类则不是。

那些一起被修改的类本应放在一个单独的包中。这个包将包含所有会因相同类型的变更而受到影响的类——即负责向 MySQL 数据库发送数据和从数据库接收数据的类。相反，其他包将包含所有与访问数据库的具体方式无关的类。



### Assetic

一个真实世界的包示例，包含了针对多种不同变更而封闭的类，即[`kriswallsmith/assetic`](https://packagist.org/packages/kriswallsmith/assetic)包，其中包含用于管理 Web 资源（例如，合并、压缩和过滤 JS 与 CSS 文件）的 [Assetic](https://github.com/kriswallsmith/assetic) 库。

查看其目录结构（为了更清晰地展示，我已移除许多文件），你可以看到它包含核心类以及许多被称为“过滤器”（filters）的类，这些过滤器用于修改资源文件的内容（例如，将 Less 编译为 CSS、压缩 JS 等）。

```
.
└── Assetic
    ├── Asset
    ├── Cache
    ├── Exception
    ├── Factory
    ├── Filter
    │   ├── CoffeeScriptFilter.php
    │   ├── CompassFilter.php
    │   ├── CssEmbedFilter.php
    │   ├── CssImportFilter.php
    │   ├── CssMinFilter.php
    │   ├── CssRewriteFilter.php
    │   ├── DartFilter.php
    │   ├── EmberPrecompileFilter.php
    │   ├── FilterCollection.php
    │   ├── FilterInterface.php
    │   ├── GoogleClosure
    │   ├── GssFilter.php
    │   ├── HandlebarsFilter.php
    │   ├── JpegoptimFilter.php
    │   ├── JpegtranFilter.php
    │   ├── JSMinFilter.php
    │   ├── JSMinPlusFilter.php
    │   ├── LessFilter.php
    │   ├── LessphpFilter.php
    │   ├── OptiPngFilter.php
    │   ├── PackagerFilter.php
    │   ├── PackerFilter.php
    │   ├── PhpCssEmbedFilter.php
    │   ├── PngoutFilter.php
    │   ├── RooleFilter.php
    │   ├── Sass
    │   ├── ScssphpFilter.php
    │   ├── SprocketsFilter.php
    │   ├── StylusFilter.php
    │   ├── TypeScriptFilter.php
    │   ├── UglifyCssFilter.php
    │   ├── UglifyJs2Filter.php
    │   ├── UglifyJsFilter.php
    │   └── Yui
    └── Util
```

乍一看，这个包明显违反了*共同复用原则*。显而易见，并非该包中的所有类都会被一起使用，因为许多过滤器不会被同一用户同时使用。也许每个用户实际上只需要其中的两三个。

但当我们从用户视角切换到包维护者视角，并尝试应用*共同封闭原则*时，我们应当注意到，这些类并非对所有类型的变更都是封闭的。例如，如果 Less 编译器的工作方式或`RooleFilter`所期望的输入类型发生任何变化，则只需修改包内的一两个类。之后，包维护者需要发布整个包的新版本，以便所有用户都能使用这些变更。这将要求用户升级他们的项目（并且可能会从仓库引入许多不相关的变更），这可能带来不必要的副作用，也可能不会。

为了使 Assetic 符合*共同封闭原则*，其维护者应该为每个过滤器创建单独的包。每个特定于过滤器的包仅对特定类型的变更敏感（即对其自身依赖项的变更，例如 Less 编译器）。主`assetic`包不会受到任何此类变更的影响。这意味着当某个专用过滤器发生变化时，只需发布该过滤器特定包的新版本。在这种情况下，将无需发布主`assetic`包的新版本。

遵守关于（可选）依赖项变更的*共同封闭原则*，将因此防止不必要的包发布。这实际上将减轻用户的负担。他们无需因为那些与他们无关的变更而升级其依赖项。

### 应用层中的变更

我们讨论的第一类变更在某种程度上是包外部的：它是由某个依赖项（无论是包、扩展还是编程语言本身）的变更引起的。第二类变更与所谓的*架构层*（architectural layers）有关。

层是将*单一职责原则*应用于应用程序的一种方式。一种众所周知的应用程序分层方法是将模型与视图分离，并将控制器置于两者之间。控制器将调节从前端控制器到模型再返回视图的流量。

根据与你交谈的人不同，这些所谓的应用层之间还有其他划分。可能存在一个领域层，但它不应负责存储数据。因此，还有一个基础设施层。该层还处理与外部服务的通信，例如搜索引擎、任务队列或键值存储。

然而，层的一般概念是，它由许多关注同类事物的类组成，例如存储某些东西、为呈现给用户做准备、计算与业务领域相关的内容等。这意味着层本质上是类的一种组织原则。但*包*也是！

层首先是在应用程序中引入的，以防止你到处修改文件。当你使用分层架构时，很明显，从一种持久化工具切换到另一种不需要你在许多不同位置修改大量类。为此类变更而需要修改的类都在基础设施层中，你不会在表示层（presentation layer）中找到任何与数据库相关的内容。

将项目代码组织到包中具有相同目标：你希望将与某个职责相关的代码集中在一个地方。原因是，当需求发生变化时，你希望修改尽可能少的包。通过遵循*共同封闭原则*可以实现这一点，该原则既普遍适用于包，也同样适用于层。

作为一个组织单元，层比包更难以捉摸。代码编写在方法中，方法属于类，类属于包。包不属于层，正如类不属于包那样。尽管如此，例如与表示层相关的包，共同构成了表示层。

因此，构成一个层的类，被放置在一个包内，就像应用程序中的其他类一样。而*共同封闭原则*指出，类被放在同一个包内，意味着它们应该对同一种类的变更封闭。这一点同样适用于与特定层相关的类。例如，与基础设施相关的类不应与表示层相关的类放在同一个包中，因为那样它们就不会对同一种类的变更保持封闭：有些类对表示层的变更是封闭的，而另一些类则对基础设施层的变更是封闭的。

这意味着，包含关注同一事物且因此容易受到类似变更影响的类的包，也应根据它们所属的应用层进行分离。例如，当你有一个负责计算财务数据的包（这是领域层的职责）时，该包不应同时包含与将该数据渲染为 HTML 表格相关的类（这是属于表示层的职责）。



