# 文件类的新层级结构

我们终于让代码重新遵循了*里氏替换原则*。每个派生类（`DropboxFile`、`LocalFile`）现在都能很好地作为基类（`FileInterface`、`FileWithOwnerInterface`）的替代品：基类的所有方法都在派生类中得到了正确实现。

### 违反情况：不同的替代品返回不同类型的值

这一违反情况尤其适用于非严格类型编程语言，例如 PHP。这些语言在返回值类型等方面允许存在大量不确定性。

若编程语言无法固定方法返回值的类型，常见的解决方案是在方法的文档注释块中加以说明，如下所示：

```
interface RouterInterface
{
    /**
     * @return Route[]
     */
    public function getRoutes();

...
}
```

`getRoutes()` 方法应返回一个可迭代对象（因此用 `[]` 表示），其中包含 `Route` 对象。但不同的路由器实现可能返回不同类型可迭代对象，例如数组或（在 PHP 中）实现了 [`Traversable`](http://php.net/traversable) 接口的对象。比如，`SimpleRouter` 返回一个简单的 `Route` 对象数组：

```
class SimpleRouter implements RouterInterface
{
    public function getRoutes()
    {
        $routes = [];

// 向 $routes 添加 Route 对象
        $routes[] = ...;

return $routes;
    }
}
```

但 `AdvancedRouter` 返回一个更为复杂的 `RouteCollection` 对象，该对象实现了 `Traversable`（实际上，它实现了 [`Iterator`](http://php.net/iterator) 接口，而 `Iterator` 本身实现了 `Traversable`）：

```
class AdvancedRouter implements RouterInterface
{
    public function getRoutes()
    {
        $routeCollection = new RouteCollection();

...

return $routeCollection;
    }
}

class RouteCollection implements Iterator
{
    ...
}
```

现在 `AdvancedRouter` 和 `SimpleRouter` 看起来像是 `RouterInterface` 的良好替代品，但实际上并非如此。尽管两个类都实现了 `getRoutes()` 方法，但它们返回的值类型却不同。

这种对*里氏替换原则*的违反可能在一段时间内未被察觉，当人们仅使用简单的 `foreach` 循环遍历 `getRoutes()` 的返回值时：

```
// $router 实现了 RouterInterface，因此 $routes 是可迭代的
$routes = $router->getRoutes();

foreach ($routes as $route) {
    // $route 是一个 Route 对象
}
```

这在所有情况下都能正常工作，因为 `foreach` 既可以遍历数组的值，也可以遍历迭代器提供的值。但由于许多可迭代对象（至少是所有数组）同时也是可计数的，总有一天有人可能会尝试这样做：

```
if (count($routes) > 10) {
    ...
}
```

使用 `SimpleRouter` 时这会正常工作，但使用 `AdvancedRouter` 时则不会，因为 `RouteCollection` 并未实现 [`Countable`](http://php.net/countable) 接口。因此，父类与其派生类之间的关系存在问题。

与我们之前讨论的违反情况相反，问题不在于 `SimpleRouter` 和 `AdvancedRouter` 是 `RouterInterface` 的不良替代品。真正的问题在于其 `getRoutes()` 方法返回值类型定义模糊：`Route[]`。

解决方案是更严格地定义返回值类型，不允许意外偏离预期类型。因此，接口和抽象类应始终使用[特定类型](http://phpdoc.org/docs/latest/references/phpdoc/types.html)严格记录其返回值：

```
/**
 * @return array<Route>
 */
```

然而，当我们使用 `array` 类型提示时，这仍然会留下一些疑问。数组是非常模糊的数据结构。该接口的实现者可能会疑惑他们应该使用什么类型的键：整数还是字符串？以及这些键的预期值是什么？

由于仍然存在这种模糊性，我们最好引入一个新的接口以确保没有歧义：

```
interface RouterInterface
{
    /**
     * @return RouteCollectionInterface
     */
    public function getRoutes();
}

interface RouteCollectionInterface extends Iterator, Countable
{
}
```

通过引入这个新的路由集合接口，派生类（即 `SimpleRouter` 和 `AdvancedRouter`）将更容易作为基类（即 `RouterInterface`）的优良替代品：现在它们的 `getRoutes()` 方法应该返回什么已经很明确了。

![新的依赖关系图](img/liskov-substitution-principle----route-collection.png)

新的依赖关系图

| ![提示](img/leanpub_key.png) |

### 允许更具体的返回类型

*里氏替换原则*不允许错误或不具体的返回类型。不过，派生类可以返回*基类所规定类型的子类型*的值。考虑返回类型 `RouteCollectionInterface`：任何实现了该接口的对象值都可作为正确的返回值：

```
class AnyRouteCollectionClass
    implements RouteCollectionInterface
{
    ...
}
```

任何路由集合类都是 `RouteCollectionInterface` 的派生类，因此允许作为返回值。同样地，任何*扩展*了此类路由集合类的类也适用，因为扩展类也应是 `CollectionInterface` 的良好替代品。 |



### 违反原则：派生类在方法参数上限制更严格

如前所述，良好的替代意味着要实现所有必需的方法，并根据基类的契约返回正确的结果。在方法参数方面，替代类需要比契约定义的*更宽松或同等宽松*。

一个方法在参数上“更宽松或更严格”是什么意思？让我们来看看所谓的“群发邮件程序”。其接口表明它应该有一个方法：`sendMail()`：

```
interface MassMailerInterface
{
    public function sendMail(
        TransportInterface $ransport,
        MessageInterface $message,
        RecipientsInterface $recipients
    );
}
```

该接口的派生类（即基类）应使用提供的邮件传输程序一次性向所有收件人发送消息。`TransportInterface` 隐藏了消息如何物理发送给收件人的复杂细节。例如，可能存在使用 `sendmail`、SMTP 或 PHP 内置 `mail()` 函数来投递邮件的 `TransportInterface` 实现。

下面你将看到一个 `MassMailerInterface` 的部分实现，它使用 SMTP 一次性向大量收件人发送电子邮件。它首先要做的是验证用户是否为 `$transport` 提供了正确类型的参数（毕竟，该类仅适用于 SMTP，因此它需要一个 SMTP 传输程序）：

```
class SmtpMassMailer implements MassMailerInterface
{
    public function sendMail(
        TransportInterface $transport,
        MessageInterface $message,
        RecipientsInterface $recipients
    ) {
        if (!($transport instanceof SmtpTransport)) {
            throw new InvalidArgumentException(
                'SmtpMassMailer only works with SMTP'
            );
        }

...
    }
}
```

像这样限制允许的参数集合，`SmtpMassMailer` 违反了*里氏替换原则*。作为基类 `MassMailerInterface` 的替代类，它本应与*任何*邮件传输程序一起工作，只要它是 `TransportInterface` 类型的对象即可。然而，`SmtpMassMailer` 在方法参数上比基类*限制更严格*。这是一种糟糕的替代行为。

解决此问题的唯一方法是确保基类的契约能更好地反映派生类的需求。显然，将 `TransportInterface` 作为 `$transport` 的类型提示不够具体，因为事实证明，并非每种邮件传输程序都适合群发邮件。

每当我们像这样思考类设计时，都需要留意如下短语：

> 并非每个……都是……
> 
> 并非每个……都可以用作……

它们通常表明类的类型层次结构存在问题。在这种特定情况下，我们的基类/接口需要反映出存在不同类型的邮件传输程序。重新定义类层次结构时，我们可能会定义一个通用的 `TransportInterface` 和一个专门的 `TransportWithMassMailSupportInterface`，后者继承自 `TransportInterface`。然后 `SmtpTransport` 应实现 `TransportWithMassMailSupportInterface`，而其他传输程序仅实现 `TransportInterface`。

![新的类图](img/liskov-substitution-principle----transport-interfaces.png)

新的类图

```
class SmtpTransport implements TransportWithMassMailSupportInterface
{
    ...
}
```

最后，我们可以将 `$transport` 参数的预期类型更改为 `TransportWithMassMailSupportInterface`，以防止向 `sendMail()` 方法提供错误类型的传输程序：

```
interface MassMailerInterface
{
    public function sendMail(
        TransportWithMassMailSupportInterface $transport,
        MessageInterface $message,
        RecipientsInterface $recipients
    );
}
```

然后我们可以修改 `SmtpMassMailer`，并移除对所提供的 `$transport` 参数类型的额外检查：

```
class SmtpMassMailer implements MassMailerInterface
{
    public function sendMail(
        TransportWithMassMailSupportInterface $transport,
        MessageInterface $message,
        RecipientsInterface $recipients
    ) {
        /*
         * 不再需要验证 $transport，它支持
         * 群发邮件
         */

...
    }
}
```

最终，`SmtpMassMailer` 遵循了*里氏替换原则*。它作为一个替代类表现良好，因为它没有对其基类（`MassMailerInterface`）的输入参数施加更多限制。

根据你的具体情况，引入这层额外的抽象可能并不合理。也许你正试图以一种抽象的方式重新定义一些实际上*仅仅是具体的东西*。或者，你试图在事物之间找到相似之处，但可能因为不存在而找不到。例如，除了 SMTP 传输程序之外，可能完全无法使用任何其他传输程序进行群发邮件。这意味着除了 SMTP 群发邮件程序之外，不可能存在任何其他群发邮件程序。那么，我们可以直接将所有内容定义为一个具体的类：

```
class SmtpMassMailer
{
    public function sendMail(
        SmtpTransport $transport,
        MessageInterface $message,
        RecipientsInterface $recipients
    ) {
        ...
    }
}
```

由于 `SmtpMassMailer` 并非派生自某个基类，因此它不再违反*里氏替换原则*。



### 违规：暗中编程更具体的类型

像接口这样的基类用于暴露明确的公共 API。例如，下面 `HttpKernelInterface` 的公共 API 仅包含一个按定义公开的方法：

```
interface HttpKernelInterface
{
    /**
     * @return Response
     */
    public function handle(Request $request);
}
```

有时派生类会拥有额外的公共方法。这些方法构成了其*隐式*的公共 API：

```
class HttpKernel implements HttpKernelInterface
{
    public function handle(Request $request)
    {
        ...
    }

    public function getEnvironment()
    {
        ...
    }
}
```

`getEnvironment()` 方法并未在 `HttpKernelInterface` 中定义。因此，无论何时你想使用此方法，都必须显式依赖 `HttpKernel` 类，而非接口，就像 `CachedHttpKernel` 所做的那样。它包装了一个 `HttpKernel` 实例，并添加了附加的 HTTP 缓存功能：

```
class CachedHttpKernel implements HttpKernelInterface
{
    public function __construct(HttpKernel $kernel)
    {
        if ($kernel->getEnvironment() === 'dev') {
            ...
        }
    }

    public function handle(Request $request)
    {
        ...
    }
}
```

作为 `CachedHttpKernel` 的创建者，我们可能希望使其更具通用性，允许用户包装 `HttpKernelInterface` 的*任何*实例。这只需要对类的构造函数进行简单修改：

```
class CachedHttpKernel implements HttpKernelInterface
{
    public function __construct(HttpKernelInterface $kernel)
    {
        if ($kernel->getEnvironment() === 'dev') {
            ...
        }
    }

    ...
}
```

你可能已经发现了问题：我们仍在调用 `getEnvironment()` 方法，当 `$kernel` 保证是 `HttpKernel` 实例时，这样做是合理的，但如今我们无法再确定：现在我们只知道 `$kernel` 是 `HttpKernelInterface` 的实例。

它可能仍然是 `HttpKernel` 的一个实例，由于这是一个 PHP 示例，在这种情况下代码会完美运行。代码的有效性仅在运行时确定，因此即使类型不匹配，如果 `$kernel` 上存在 `getEnvironment()` 方法，我们可能仍然能够调用它。

所以 `CachedKernel` 假装是良好的可替换类层次结构的一部分，而实际上它并非如此。它打破了实现并仅需要 `KernelInterface` 的 `handle()` 方法的传统，从而违反了*里氏替换原则*。

此问题的解决方案是注意遵守基类的契约。例如，我们可以扩展接口，使其包含所需的 `getEnvironment()` 方法：

```
interface KernelInterface
{
    public function handle(Request $request);

    public function getEnvironment();
}
```

或者，我们可以拆分接口，就像我们之前在多次场合所做的那样：

```
interface HttpKernelInterface
{
    public function handle(Request $request);
}

interface HttpKernelWithEnvironmentInterface
    extends HttpKernelInterface
{
    public function getEnvironment();
}
```

然后你可以要求更具体类型的对象：

```
class CachedHttpKernel implements HttpKernelInterface
{
    public function __construct(
        HttpKernelWithEnvironmentInterface $kernel
    ) {
        ...
    }
}
```

作为最后的手段，你可以在调用实际参数的 `getEnvironment()` 方法之前，验证它是否实现了所需接口：

```
class CachedHttpKernel implements HttpKernelInterface
{
    public function __construct(HttpKernelInterface $kernel)
    {
        if ($kernel instanceof HttpKernelWithEnvironmentInterface) {
            $environment = $kernel->getEnvironment();
            ...
        }
    }
}
```

除了是一个临时解决方案外，这让人感觉这里明显错过了多态性的机会。

## 结论

*里氏替换原则*要求派生类成为良好的替代品。我们讨论了一些成为不良替代品的例子。基于这些不良替代品的反面例子，我们可以形成对“成为良好替代品”含义的认识。一个良好的替代品：

-   为基类的所有方法提供实现。
-   返回基类所规定的类型。
-   不对方法的参数施加额外约束。
-   不使用非严格类型来破坏基类提供的契约。

## 接口隔离原则

SOLID 的第四个原则是*接口隔离原则*。它给出了以下指示：

> 创建细粒度且特定于客户端的接口。

“细粒度接口”指方法数量较少的接口。“特定于客户端”意味着接口应定义那些从*使用*该接口的客户端的角度来看有意义的方法。

为了理解这一原则，就像上一章一样，我们将讨论一些常见的违反情况。每次违规之后，都会附带修复问题的代码更改。



### 违反原则：泄漏的抽象

让我们重新审视章节中关于*里氏替换原则*的一个例子，即`FileInterface`：

```
interface FileInterface
{
    public function rename($name);

    public function changeOwner($user, $group);
}
```

该接口作为文件的抽象表示，适用于任何可想象的文件系统或机器：本地或远程、物理或内存等。`FileInterface`试图为不同类型的底层*真实*文件定义一些通用基础。无论使用何种文件系统，每个文件至少可以被重命名，并且其所有者可以被更改。

根据*里氏替换原则*，每个实现`File`­`Interface`的类都应该是该接口的良好替代品。你应该能够以相同的方式使用它们中的每一个。因此，如果一个类实现了`FileInterface`，它应该实现该接口中定义的所有方法，以便在相应的文件系统上完成预期的行为。

以`DropboxFile`类为例，它包含了在 [Dropbox](https://www.dropbox.com/) 文件夹中存储文件的实现细节（Dropbox 是一种云存储服务）：

```
class DropboxFile implements FileInterface
{
    public function rename($name)
    {
        /*
         * 调用 Dropbox API 来更改此文件的名称
         */

        ...
    }

    public function changeOwner($user, $group)
    {
        // 对于 Dropbox 文件无关，因此没有实现
    }
}
```

这个`FileInterface`的 Dropbox 实现显然违反了*里氏替换原则*（正如我们之前讨论过的）。它不是`File`­`Interface`合适的子类，因为并非每个方法都实现了。当调用`changeOwner()`方法时，它并没有执行我们期望它执行的操作。

这不能归咎于 Dropbox 作为存储平台。你可以在 Dropbox 文件夹中存储文件，也可以重命名它们，但就是无法更改它们的所有者。因此，我们必须得出结论：`FileInterface`本身存在问题：我们最初以为，无论通过何种方式存储，所有类型的文件都可以更改所有权。但这似乎是一个错误的信念。这意味着`FileInterface`是对“文件”概念的不恰当的概括。这种不恰当的概括通常被称为“泄漏的抽象”。

我第一次了解到泄漏的抽象，是在阅读 Joel Spolsky 关于[泄漏的抽象](http://www.joelonsoftware.com/articles/LeakyAbstractions.html)的文章时。他在其中提到了*泄漏抽象定律*：

> 所有非平凡的抽象，在某种程度上，都是有漏洞的。

作为程序员，我们整天都在寻找*抽象*。我们希望将某个特定的事物视为更一般的事物。当我们始终如一地这样做时，之后我们就可以毫无畏惧地用其他特定事物替换任何特定事物。系统不会崩溃，因为它的每一部分都只依赖于一般的、抽象的事物（另请参阅下一章关于*依赖反转原则*的内容）。

正如泄漏抽象定律所言，大多数（所有？）抽象的问题是它们是*有漏洞的*，这意味着永远不可能抽象掉所有底层的特殊性。在`FileInterface`的例子中，很明显，更改所有者并非所有类型文件的真正通用属性。因此，`FileInterface`显然应该被称为“泄漏的抽象”。

#### 重构：创建独立的接口并使用多重继承

为了解决这个问题，有几种方案。显而易见的方案是增强`FileInterface`。我们可以添加一个方法，用于检查特定类型的文件是否支持“更改所有权”行为：

```
interface FileInterface
{
    /**
     * @return boolean 所有者是否可以更改
     */
    public function canChangeOwner();

    public function changeOwner($user, $group);
}
```

在不支持更改所有权的`FileInterface`的特定实现上调用`canChangeOwner()`应返回`false`。而如果用户仍然调用了`changeOwner()`，则应抛出异常。

这种方案要求`FileInterface`的所有子类都实现相同的方法，仅仅是为了那些不支持更改所有权的类。这并不可取。此外，该接口的每个*客户端*在调用`changeOwner()`之前都需要先调用`canChangeOwner()`。这被称为“时间耦合”，是一种设计味道。它将导致大量代码重复（以及巨大的维护负担）和难以发现的错误。

一个更好的选择是将`FileInterface`拆分为更细粒度的接口：

```
interface FileInterface
{
    public function rename($name);
}

interface SupportsChangeOfOwnershipInterface
{
    public function changeOwner($user, $group);
}
```

常规的`LocalFile`类同时实现了这两个接口：

```
class LocalFile
    implements FileInterface, SupportsChangeOfOwnershipInterface
{
    public function rename($name)
    {
        ...
    }

    public function changeOwner($user, $group)
    {
        ...
    }
}
```

而`DropboxFile`类只实现了其中一个：

```
class DropboxFile implements FileInterface
{
    public function rename($name)
    {
        ...
    }
}
```

![文件类层次结构](img/interface-segregation-principle----file-class-hierarchy.png)

文件类层次结构

将原始的`FileInterface`拆分（或“隔离”，正如*接口隔离原则*所称）产生了两个更细粒度的接口。

##### 我们做了什么？

通过隔离原始接口，我们创建了更细粒度的接口。我们之所以这样做，是因为我们了解到了一些关于“文件”领域的新知识。我们发现，并非所有可想象的文件类型都能更改其所有者。

由此产生的*细粒度*接口现在也更*针对客户端*，正如我们所期望的那样。考虑`FileImporter`类：

```
class FileImporter
{
    public function import(FileInterface $file)
    {
        ...

        $file->rename(...);
    }
}
```

`FileImporter`类是`FileInterface`的一个*客户端*。它不需要更改文件所有者的方式，它只需要能够重命名该文件。因此，它接受任何是更通用的`FileInterface`实例的对象。

现在考虑`FilePermissionManager`类：

```
class FilePermissionManager
{
    public function transferOwnership(
        SupportsChangeOfOwnershipInterface $file,
        $newOwner,
        $newGroup
    ) {
        ...

        $file->changeOwner($newOwner, $newGroup);
    }
}
```

`FilePermissionManager`类是另一个客户端。它只需要一种更改文件所有权的方法。因此，它接受实现了`SupportsChangeOf`­`OwnershipInterface`的对象，因为该接口恰好拥有完成此任务所需的方法。



### 违反原则：多种用途

有时，一个类的接口（即其公共 API）包含过多方法，并非因为抽象泄漏，而是因为它服务于多种用途。该对象的某些客户端会调用与该对象其他客户端截然不同的方法集。

几乎所有现有的*服务容器*实现都是拥有不同客户端的类的最佳示例，因为许多服务容器既被用作依赖注入（或控制反转）容器，*又*被用作服务定位器。

服务容器是一种用于检索其他对象（即*服务*）的对象：

```
interface ServiceContainerInterface
{
    public function get($name);

    ...
}

// $serviceContainer 是 ServiceContainerInterface 的一个实例
$mailer = $serviceContainer->get('mailer');
```

`mailer` 服务将返回一个完全初始化并可用作邮件程序的对象。这实现了服务的延迟加载。由于服务容器负责为你定位服务，因此服务容器也被称为“服务定位器”（更多关于为何大多数情况下使用服务定位器并非好主意的信息，请阅读 Paul Jones 的[这篇文章](http://paul-m-jones.com/archives/4792)）。

在你能从服务容器检索服务之前，系统的其它某部分需要正确配置它。容器应被告知如何初始化诸如 `mailer` 之类的服务。这正是服务容器作为*依赖注入*容器的特性：

```
interface ServiceContainerInterface
{
    public function get($name);

    public function set($name, callable $factory);
}

// $serviceContainer 是 ServiceContainerInterface 的一个实例

// 配置 mailer 服务，它需要一个 transport 服务
$serviceContainer->set(
    'mailer',
    function () use ($serviceContainer) {
        return new Mailer(
            $serviceContainer->get('mailer.transport')
        );
    }
);

// 配置 mailer transport 服务
$serviceContainer->set(
    'mailer.transport',
    function () use ($serviceContainer) {
        return new MailerSmtpTransport();
    }
);
```

应用程序的其他部分无需再关心如何实例化和初始化 `mailer` 服务——创建逻辑全部由其它部分处理（这就是它被称为*控制反转*的原因）。

有趣的是，配置服务容器（即将其用作控制反转容器）的用途与从服务容器获取服务（即将其用作服务定位器）的用途完全不同。然而，由于 `get()` 和 `set()` 方法都定义在 `ServiceContainerInterface` 中，因此任何服务容器类都实现了这两种用途。

这意味着任何依赖于 `ServiceContainerInterface` 的客户端既可以*获取*先前定义的服务，也可以*定义*新服务。实际上，`ServiceContainerInterface` 的大多数客户端只执行其中一种任务。客户端要么配置服务容器（例如在应用程序引导时），*要么*从中获取服务（在应用程序运行期间）。

当一个接口试图同时服务于多种类型的客户端（就像 `ServiceContainerInterface` 那样）时，它就违反了*接口隔离原则*。这样的接口粒度不够细，无法做到客户端专用。

### 重构：分离接口与多重继承

其中一种客户端是负责通过配置可用服务来引导服务容器的应用程序部分。这样的客户端只需要 `ServiceContainerInterface` 中使其可变的部分，即其 `set()` 方法。另一种客户端是，例如，一个为处理请求而获取服务的控制器。这种客户端仅需要 `get()`，*而*不需要 `set()`。客户端之间的差异应体现在可用的接口上，例如将接口拆分为 `MutableServiceContainerInterface` 和 `ServiceLocatorInterface`。

```
interface MutableServiceContainerInterface
{
    public function set($name, callable $factory);
}

interface ServiceLocatorInterface
{
    public function get($name);
}
```

现在，每个客户端都可以请求各自恰当类型的服务容器。在实际操作中，会有一个单一的 `ServiceContainer` 类，它通过同时实现 `MutableServiceContainerInterface` *和* `ServiceLocatorInterface` 来同时服务于两种类型的客户端：

```
class ServiceContainer implements
    MutableServiceContainerInterface
    ServiceLocatorInterface
{
    public function set($name, callable $factory)
    {
        ...
    }

    public function get($name)
    {
        ...
    }
}
```

![`ServiceContainer` 类层次结构](img/interface-segregation-principle----service-container-interfaces.png)

`ServiceContainer` 类层次结构

任何客户端都无需为此困扰，因为它们都不依赖于 `ServiceContainer` 类，而只依赖于其中一个接口：

```
class Kernel
{
    public function initializeServiceContainer(
        MutableServiceContainerInterface $serviceContainer
    ) {
        $serviceContainer->set(...);
    }
}

class SomeController
{
    private $serviceLocator;

    public function __construct(
        ServiceLocatorInterface $serviceLocator
    ) {
        $this->serviceLocator = $serviceLocator;
    }

    public function indexAction()
    {
        $mailer = $this->serviceLocator->get('mailer');

        ...
    }
}
```

让 `ServiceContainer` 类实现这两个接口并非绝对必要。这只会让代码维护对你来说更容易。需要从中领悟的要点是：一个*类*是否严格遵守*接口隔离原则*并不重要。只要应用程序的所有部分只依赖于该类公共 API 中一个小型的、客户端专用的部分，那就没问题。为了使客户端能够做到这一点，请确保始终提供一个接口。然后，每当你注意到不同的客户端倾向于使用其方法的不同子集时，就拆分该接口。

| ![提示](img/leanpub_key.png) |

#### 容器互操作性

这里值得一提的一个有趣项目是[容器互操作性项目](https://github.com/container-interop/container-interop)，它试图为 PHP 生态系统中的服务容器定义通用接口。它们的推理与我们在此处相同：配置容器和从中获取条目这两个独立的用途应由独立的接口来体现。



### 违规：仅有类，没有接口

假设你正在开发一个名为 `FabulousORM` 的包，它应该提供比现有任何 ORM 都更好的对象关系映射器。你定义了一个 `EntityManager` 类，用于在关系数据库中持久化实体（对象）。该类通过工作单元来计算需要对数据库执行的实际变更。`EntityManager` 类有一些公有方法（`persist()` 和 `flush()`），以及一个私有方法，用于在内部将 `UnitOfWork` 对象提供给其他方法：

```
class EntityManager
{
    public function persist($entity)
    {
        ...
    }

    public function flush()
    {
        ...
    }

    private function getUnitOfWork()
    {
        ...
    }
}
```

在你的项目中使用该包的人，可以在他们自己的类中依赖 `EntityManager`，就像 `UserRepository` 所做的那样：

```
class UserRepository
{
    public function __construct(EntityManager $entityManager)
    {
        ...
    }
}
```

不幸的是，我们无法使用接口作为 `$entityManager` 的类型提示，因为 `EntityManager` 类并未实现任何接口。因此，我们最多只能使用该类本身作为类型提示。

尽管 `EntityManager` 类没有*显式的*接口，但它仍然有一个*隐式的*接口。类的每个方法都有特定的作用域（`public`、`protected` 或 `private`）。当像 `UserRepository` 这样的客户端依赖 `EntityManager` 类时，它实际上依赖的是 `EntityManager` 的所有公有方法：`persist()` 和 `flush()`。客户端无法调用任何其他作用域（即 `protected` 或 `private`）的方法。因此，这些公有方法组合起来就构成了 `EntityManager` 的*隐式接口*。

#### 隐式接口中的隐式变更

有一天，你决定在 ORM 包中添加一个 `Query` 类。它可用于查询数据库并从中检索实体。这个 `Query` 类需要 `EntityManager` 内部使用的 `UnitOfWork` 对象。于是你决定将其私有的 `getUnitOfWork()` 方法改为公有方法。这样，`Query` 类就可以依赖 `EntityManager` 类并使用它的 `getUnitOfWork()` 方法：

```
class EntityManager
{
    ...

    /**
     * 此方法需要设为公有，因为 Query 类会使用它
     */
    public function getUnitOfWork()
    {
        ...
    }
}

class Query
{
    public function __construct(EntityManager $entityManager)
    {
        $this->entityManager = $entityManager;
    }

    public function someMethod()
    {
        $this->entityManager->getUnitOfWork()->...
    }
}
```

这个新的公有方法 `getUnitOfWork()` 会自动成为 `EntityManager` 隐式接口的一部分。从这一刻起，`EntityManager` 的所有客户端都隐式地依赖这个方法，即使它们可能只需要 `persist()` 和 `flush()` 方法。

这是一个危险的情况。也许有些客户端会开始使用这个公开的 `getUnitOfWork()` 方法，并对工作单元做一些通常绝不会被授权的危险操作。

向类的隐式接口添加方法还会导致向后兼容性问题。假设有一天你重构了 `Query` 类，并移除它对 `EntityManager` 类的依赖。既然不再有任何类需要公有的 `getUnitOfWork()` 方法，你便决定将它重新设为私有。这时，所有使用之前公有方法 `getUnitOfWork()` 的客户端都会崩溃。

#### 重构：添加头接口和角色接口

你可以通过为 `EntityManager` 类提供的每个用例定义一个接口来解决这个问题。例如，你可以将“持久化实体”这个主要用例定义为 `PersistsEntitiesInterface`：

```
interface PersistsEntitiesInterface
{
    public function persist($entity);

    public function flush();
}
```

然后你可以引入第二个接口 `HasUnitOfWorkInterface`，用于定义另一个用例：

```
interface HasUnitOfWorkInterface
{
    public function getUnitOfWork();
}
```

接着，你可以添加一个组合了这两个接口的主接口，以及一个实现该主接口的类：

```
interface EntityManagerInterface extends
    PersistsEntitiesInterface,
    HasUnitOfWorkInterface
{
}

class EntityManager implements EntityManagerInterface
{
    ...
}
```

![EntityManager 类层次结构](img/interface-segregation-principle----entity-manager-interfaces.png)  
EntityManager 类层次结构

我们刚刚定义的几个接口描述了类可以扮演的*角色*：`PersistsEntitiesInterface` 和 `HasUnitOfWorkInterface`。此外还有一个接口组合了这些角色，共同构成了我们所知的一个*实体管理器*，它“可以持久化实体”并且“拥有一个工作单元”：即 `EntityManagerInterface`。

马丁·福勒分别称这些不同类型的接口为角色接口和头接口。你可以通过观察使用该类的不同客户端来确定类的角色接口。然后，将一起使用的方法分组到不同的接口中，就像我们对 `EntityManager` 类所做的那样。

头接口通常最容易定义，因为：

> 你只需要复制[类的]公有方法即可，无需动脑。

但通常仅定义一个头接口是不够的，就像 `EntityManager` 的情况：客户端除了 `persist()` 和 `flush()` 之外，不需要任何其他的公有方法。如果头接口包含其他公有方法，比如 `getUnitOfWork()`，那它们就是多余的。正如罗伯特·马丁所说：

> 客户端不应被迫依赖它们不使用的方法。

因此，你必须始终根据不同类型客户端将使用的方法来拆分接口。这样做会有几个优点：

*   接口是对类公开 API 的一种承诺。提供小接口有助于你信守承诺，因为接口需要变更的可能性会小得多。
*   你可以自由地通过删除或重命名公有方法来更改类的实现，只要这些方法未在接口中定义。

作为类设计者，为你的类提供接口（头接口和角色接口）非常重要。这是因为 SOLID 原则中的最后一条——依赖反转原则——指出你应该依赖抽象，而不是具体实现。类是具体的，接口是抽象的。因此，如果你只提供类而不提供接口，其他人甚至无法遵循依赖反转原则，因为你迫使他们依赖具体实现。

## 依赖反转原则

类设计 SOLID 原则中的最后一条关注的是类之间的依赖关系。它告诉类应该依赖于什么样的东西：

> 依赖抽象，而不是具体实现。

该原则的名称中包含“反转”一词，由此我们可以推断，如果不遵循这一原则，我们通常依赖的是具体实现，而不是抽象。该原则告诉我们反转这种方向：我们应该始终依赖抽象。



### 依赖倒置示例：FizzBuzz 生成器

有一个著名的编程任务可以很好地说明依赖倒置原则，它叫“FizzBuzz”，常被用作一个小测验，用来考察编程岗位的求职者能否当场实现一组需求。需求如下：

-   生成一个从 1 到 `n` 的整数列表。
-   能被 3 整除的数应替换为“Fizz”。
-   能被 5 整除的数应替换为“Buzz”。
-   能同时被 3 *和* 5 整除的数应替换为“FizzBuzz”。

一个直接的实现可能如下所示：

```php
class FizzBuzz
{
    public static function generateList($limit)
    {
        $list = [];

        for ($number = 1; $number <= $limit; $number++) {
            $list[] = self::generateElement($number);
        }

        return $list;
    }

    private static function generateElement($number)
    {
        if ($number % 3 === 0 && $number % 5 === 0) {
            return 'FizzBuzz';
        }

        if ($number % 3 === 0) {
            return 'Fizz';
        }

        if ($number % 5 === 0) {
            return 'Buzz';
        }

        return $number;
    }
}
```

这里只使用了静态方法，因为我们没有利用对象属性。当然，也可以使用普通的函数。

就任务本身而言，这是对需求的*具体*实现。通读代码，我们可以在特定的一行代码中找到需求的每一个方面：关于数字可除性的需求，以及数字列表从 1 开始到给定数字结束的需求，等等。

当候选人写出了类似上面的代码后，面试官会添加另一个需求：

> 应该可以在不修改 `FizzBuzz` 类的情况下，添加另一个规则。

#### 使 `FizzBuzz` 类对扩展开放

目前，`FizzBuzz` 类既未对扩展开放，也未对修改关闭。如果某天需要将能被 7 整除的数字替换为“Whizz”，在不实际修改 `FizzBuzz` 类代码的情况下，是不可能实现这个变更的。

思考 `FizzBuzz` 的设计以及如何使其更灵活，我们注意到 `generateElement()` 方法包含了大量细节。而在同一个类中，`generateList()` 方法则相当通用。它只是生成一个递增的数字列表，从 1 开始（这有点具体），到给定的数字结束。所以 `FizzBuzz` 有两个职责：生成数字列表，以及根据 FizzBuzz 规则将某些数字替换为其他内容。

这些 FizzBuzz 规则容易发生变化。而需求是，当规则改变时，我们不应修改 `FizzBuzz` 类本身。让我们应用在 *开闭原则* 一章中学到的一些知识。例如，我们可以将规则外部化，并像这样使用它们：

```php
class FizzBuzz
{
    public static function generateList($limit)
    {
        ...
    }

    private static function generateElement($number)
    {
        $fizzBuzzRule = new FizzBuzzRule();
        if ($fizzBuzzRule->matches($number)) {
            return $fizzBuzzRule->getReplacement();
        }

        $fizzRule = new FizzRule();
        if ($fizzRule->matches($number)) {
            return $fizzRule->getReplacement();
        }

        $buzzRule = new BuzzRule();
        if ($buzzRule->matches($number)) {
            return $buzzRule->getReplacement();
        }

        return $number;
    }
}
```

关于规则的细节可以在具体的规则类中找到。例如，`FizzRule` 类看起来是这样的：

```php
class FizzRule
{
    public function matches($number)
    {
        return $number % 3 === 0;
    }

    public function getReplacement()
    {
        return 'Fizz';
    }
}
```

这是朝着正确方向迈出的一步。尽管具体的数字（3、5、3 和 5）已被移至具体的规则类中，但 `generateElement()` 中的代码仍然非常具体。添加新规则仍然需要修改 `generateElement()` 方法，所以我们尚未使该类对扩展开放。

#### 从 `FizzBuzz` 类中移除具体性

我们可以通过为规则类引入一个接口，并允许将多个规则注入到 `FizzBuzz` 对象中，来从 `FizzBuzz` 类中移除这种具体性：

```php
interface RuleInterface
{
    public function matches($number);

    public function getReplacement();
}

class FizzBuzz
{
    private $rules = [];

    public function addRule(RuleInterface $rule)
    {
        $this->rules[] = $rule;
    }

    public function generateList($limit)
    {
        ...
    }

    private function generateElement($number)
    {
        foreach ($this->rules as $rule) {
            if ($rule->matches($number)) {
                return $rule->getReplacement();
            }
        }

        return $number;
    }
}
```

现在我们需要确保每个具体的规则类都实现 `RuleInterface`，然后 `FizzBuzz` 类就可以用来生成带有不同规则的数字列表了：

```php
class FizzRule implements RuleInterface
{
    ...
}

$fizzBuzz = new FizzBuzz();
$fizzBuzz->addRule(new FizzBuzzRule());
$fizzBuzz->addRule(new FizzRule());
$fizzBuzz->addRule(new BuzzRule());
...

$list = $fizzBuzz->generateList(100);
```

现在我们拥有了一段高度通用的代码，即 `FizzBuzz` 类，它“根据一组灵活的规则生成数字列表并替换某些数字”。

在这个描述中没有提到“FizzBuzz”，在 `FizzBuzz` 类的代码中也没有提到“Fizz”或“Buzz”。实际上，应该对 `FizzBuzz` 类进行重命名，以便更好地传达其职责。当然，命名是我们工作中最难的部分之一，`NumberListGenerator` 也并不是一个特别具有表现力的名字，但它比 `FizzBuzz` 更能描述其用途。

回顾 `FizzBuzz` 类的初始实现，现在可以清楚地看到，该类已经拥有一个抽象任务：它只是生成一个数字列表。只有规则是高度详细的（能被 3 整除、能被 5 整除等）。用 *依赖倒置原则* 的话来说，就是抽象依赖于细节。根据该原则，这种依赖方向是错误的，应该被倒置过来。它导致 `FizzBuzz` 类对扩展关闭，因为如果不修改它，就无法添加另一个规则。

![具有具体依赖的 `FizzBuzz`](img/dependency-inversion-principle----fizzbuzz-concrete-dependencies.png)

`FizzBuzz` 具有具体依赖

通过引入 `RuleInterface` 并添加实现 `RuleInterface` 的具体规则类，我们修正了依赖方向。高度抽象的 `FizzBuzz` 类现在开始依赖于其他抽象的东西，即“规则”。同时，具体的细节——那些具体的规则类——依赖于抽象的东西，即 `RuleInterface`。而这正是 *依赖倒置原则* 所要求的状态：

> 抽象不应依赖于细节。细节应依赖于抽象。

![具有抽象依赖的 `FizzBuzz`](img/dependency-inversion-principle----fizzbuzz-abstract-dependencies.png)

`FizzBuzz` 具有抽象依赖

现在我们已经看到了 *依赖倒置原则* 的实际应用，接下来可以看看一些明显违反该原则的情况。与前几章一样，每个违反情况后面都会有一个建议的重构，用以修复问题。



### 违规：高层类依赖低层类

第一个违规源于混合了不同抽象层次。考虑以下`Authentication`类：

```
use Doctrine\DBAL\Connection;

class Authentication
{
    private $connection;

    public function __construct(Connection $connection)
    {
        $this->connection = $connection;
    }

    public function checkCredentials($username, $password)
    {
        $user = $this->connection->fetchAssoc(
            'SELECT * FROM users WHERE username = ?',
            [$username]
        );

        if ($user === null) {
            throw new InvalidCredentialsException('User not found');
        }

        // validate password
        ...
    }
}
```

`Authentication`类需要一个数据库连接（这里用基于[PDO](http://php.net/pdo)的 [Doctrine DBAL 库](http://docs.doctrine-project.org/projects/doctrine-dbal/)中的`Connection`对象表示）。它使用该连接从数据库获取用户数据。

![`Authentication`类依赖于`Connection`](img/dependency-inversion-principle----authentication-connection.png)

`Authentication`类依赖于`Connection`

这种方法存在许多问题。通过回答关于该类的以下两个问题，可以清晰地阐明这些问题：

> **对于身份验证机制来说，知道用户数据来自何处是否重要？**  
> 绝对不重要。`Authentication`类真正需要的只是用户数据，可以是一个数组，或者更佳的是表示用户的对象。数据的*来源*是无关紧要的。

> **是否可以从数据库以外的其他位置获取用户数据？**  
> 目前这是不可能的。`Authentication`类需要一个`Connection`对象，即*数据库*连接。你无法用它从文本文件或某些外部 Web 服务等来源检索用户数据。

总之，该类既违反了*单一职责原则*，也违反了*开闭原则*。根本原因还在于违反了*依赖反转原则*：`Authentication`类本身是一个*高层抽象*，但它却依赖于一个非常*低层的具体实现*：数据库连接。这种特定依赖使得`Authentication`类无法从数据库以外的任何其他位置获取用户数据。

实际上，`Authentication`类所需要的只是一个能提供用户数据的东西——我们称其为“用户提供器”。`Authentication`类无需知道获取用户数据的实际过程（无论数据来自数据库、文本文件、LDAP 服务器等）。它只需要用户数据。

`Authentication`类不关心用户数据本身的来源，这是一件好事。这样，该类就变得高度可复用。所有关于获取用户数据的实现细节都将被排除在该类之外。这将使该类的使用者能够轻松实现自己的“用户提供器”。

#### 重构：抽象和具体都依赖于抽象

重构高层的`Authentication`类以使其遵循*依赖反转原则*，首先需要移除对低层`Connection`类的依赖。然后，添加一个对提供用户数据的更高层依赖，即`UserProvider`类：

```
class Authentication
{
    private $userProvider;

    public function __construct(UserProvider $userProvider)
    {
        $this->userProvider = $userProvider;
    }

    public function checkCredentials($username, $password)
    {
        $user = $this->userProvider->findUser($username);

        if ($user === null) {
            throw new InvalidCredentialsException('User not found');
        }

        // validate password
        ...
    }
}

class UserProvider
{
    private $connection;

    public function __construct(Connection $connection)
    {
        $this->connection = $connection;
    }

    public function findUser($username)
    {
        return $this->connection->fetchAssoc(
            'SELECT * FROM users WHERE username = ?',
            [$username]
        );
    }
}
```

`Authentication`类与数据库不再有任何关系。取而代之的是，`UserProvider`类处理了从数据库获取用户所需的一切操作。

![`Authentication`依赖于`UserProvider`](img/dependency-inversion-principle----authentication-userprovider-connection.png)

`Authentication`依赖于`UserProvider`

在不同的用户提供器实现之间切换仍然不容易。`Authentication`类依赖于具体的`UserProvider`类。如果有人想从文本文件获取用户数据，他们将不得不扩展此类并重写其`findUser()`方法：

```
class TextFileUserProvider extends UserProvider
{
    public function findUser($username)
    {
        ...
    }
}
```

这样，他们就会继承`UserProvider`类本身实现的任何行为，这并非理想情况。解决方案是为每个想成为用户提供器的类提供一个接口：

```
interface UserProviderInterface
{
    public function findUser($username);
}
```

那么，每个实现`UserProviderInterface`的类都可以并且应该有一个更有意义的名称，例如`DoctrineDbalUserProvider`：

```
class DoctrineDbalUserProvider implements UserProviderInterface
{
    ...
}

class TextFileUserProvider implements UserProviderInterface
{
    ...
}
```

当然，我们还需要更改`Authentication`类构造函数中的类型提示：

```
class Authentication
{
    private $userProvider;

    public function __construct(UserProviderInterface $userProvider)
    {
        $this->userProvider = $userProvider;
    }

    ...
}
```

![`Authentication`依赖于`UserProviderInterface`](img/dependency-inversion-principle----authentication-userproviderinterface.png)

`Authentication`依赖于`UserProviderInterface`

如依赖关系图所示，高层类`Authentication`不再依赖于像`Connection`这样的低层具体类。相反，它依赖于另一个高层的抽象事物：`UserProviderInterface`。两者在概念上大致处于同一层次。像从文件读取和从数据库获取数据这样的低层操作，由低层类（即具体的用户提供器）执行。这些用户提供器类也依赖于高层抽象，因为它们实现了`UserProviderInterface`。这完全符合*依赖反转原则*，该原则指出：

> 高层模块不应依赖于低层模块。两者都应依赖于抽象。

我们所做更改的一个很好的副作用是代码的可维护性得到了极大提升。当用于从数据库获取用户数据的某个查询中发现错误时，再也没有理由去修改`Authentication`类了。必要的修改只会发生在特定的用户提供器内部，在本例中即`DoctrineDbalUserProvider`。这意味着这次重构大大降低了意外破坏身份验证机制本身的风险。

| ![warning](img/leanpub_warning.png) |



#### 仅依赖接口是不够的

从 `UserProvider` 到 `UserProviderInterface` 的转变是重要的一步，因为它帮助 `Authentication` 类的使用者轻松切换用户提供者的实现。但仅仅为一个类添加接口并不总能解决所有与依赖相关的问题。考虑这样一个 `UserProviderInterface` 的替代版本：

```
interface UserProviderInterface
{
    public function findUser($username);

    public function getTableName();
}
```

这完全不是一个有用的接口。它直接违反了里氏替换原则。并非所有实现该接口的类都能成为良好的替代品：其中一些无法返回“表名”。但更重要的是：`UserProviderInterface` 混淆了不同的抽象层级，将“查找用户”这样的高层级概念与“数据库表名”这样的低层级概念混为一谈。因此，即使我们引入这个不恰当的接口，试图让 `Authentication` 类依赖抽象而非具体实现，这个目标也无法达成。事实上，`Authentication` 类仍然依赖于具体且低层级的实现，即一个基于表的用户提供者。

### 违规：类依赖另一个包中的类

在本节中，我们将讨论一种常见的违反*依赖倒置原则*的情况，这对包开发者尤其重要。假设某个类需要某种方式来触发应用级事件。通常的解决方案是使用事件调度器（有时也称为“事件管理器”）。问题在于：市面上有许多可用的事件调度器，它们的 API 都略有不同。例如，[Symfony 的 `EventDispatcherInterface`](https://github.com/symfony/EventDispatcher/blob/master/EventDispatcherInterface.php) 看起来像这样：

```
interface EventDispatcherInterface
{
    public function dispatch($eventName, Event $event = null);

    public function addListener(
        $eventName,
        $listener,
        $priority = 0
    );

    ...
}
```

注意，事件应该有一个名称，即字符串（例如“new_user”），并且在触发（或“调度”）事件时，你可以提供一个携带额外上下文数据的事件对象。当事件监听器（可以是任何 PHP 可调用对象）被通知事件发生时，事件对象将被丰富并用作第一个参数：

```
use Symfony\Component\EventDispatcher\Event;

class NewUserEvent extends Event
{
    private $user;

    public function __construct(User $user)
    {
        $this->user = $user;
    }

    public function getUser()
    {
        return $this->user;
    }
}

class EventListener
{
    public function onNewUser(NewUserEvent $event)
    {
        ...
    }
}
```

[另一个框架 Laravel 的事件调度器](http://laravel.com/api/source-class-Illuminate.Events.Dispatcher.html)看起来像这样：

```
class Dispatcher
{
    public function listen($event, $listener, $priority = 0)
    {
        ...
    }

    public function fire($event, array $payload = [])
    {
        ...
    }

    ...
}
```

注意，它并没有实现接口。而且，事件的上下文数据（即“负载”）不是事件对象，而是由数组组成，当监听器被通知事件时，该数组将被用作函数参数：

```
class EventListener
{
    public function onNewUser(User $user)
    {
        ...
    }
}

$dispatcher = new Dispatcher();
$dispatcher->listen('new_user', [new EventListener(), 'onNewUser']);

$user = new User();
$dispatcher->fire('new_user', [$user]);
```

看起来你可以用这两个事件调度器做大致相同的事情，即触发事件和监听事件。但具体操作方式却截然不同。

现在，你正在开发的包中包含一个 `UserManager` 类。使用这个类你可以注册新用户。之后，你想要调度一个应用级事件，以便应用程序的其他部分能够响应新用户已存在这一事实（例如，新用户可能应该收到一封欢迎邮件）。

```
use Illuminate\Events\Dispatcher;

class UserManager
{
    public function register(User $user)
    {
        // 持久化用户数据
        ...

        // 触发事件：“new_user”
    }
}
```

假设你想在 Laravel 应用中使用包含 `UserManager` 类的这个包。Laravel 已经在其控制反转（IoC）容器中提供了 `Dispatcher` 类的一个实例作为 `dispatcher` 服务。这意味着你可以将其作为 `UserManager` 类的构造函数参数注入：

```
use Illuminate\Events\Dispatcher;

class UserManager
{
    private $dispatcher;

    public function __construct(Dispatcher $dispatcher)
    {
        $this->dispatcher = $dispatcher;
    }

    public function create(User $user)
    {
        ...

        $this->dispatcher->fire('new_user', ['user' => $user]);
    }
}
```

几周后，你开始使用 Symfony 框架构建一个项目。你想重用 `UserManager` 类，并将包含它的包安装到新项目中。Symfony 应用也将其服务容器中的 `event_dispatcher` 服务作为一个随时可用的事件调度器。但这个事件调度器是 `EventDispatcherInterface` 的一个实例。将 Symfony 事件调度器作为 `UserManager` 类的构造函数参数是*不可能*的，因为参数类型与注入服务的类型不匹配。你实际上*阻碍了* `UserManager` 类的重用。

如果你仍然想在 Symfony 项目中使用 `UserManager` 类，就需要在项目中添加对 `illuminate/events` 包的额外依赖，以使 Laravel 的 `Dispatcher` 类可用。你必须在已有的 Symfony 事件调度器旁边，为它配置一个服务。最终你会拥有两个全局事件调度器。然后你仍然需要在这两种调度器之间搭建桥梁，因为在 Laravel `Dispatcher` 上触发的事件不会自动在 Symfony 事件调度器上触发。事实上，它们的类型甚至互不兼容（事件对象与数组）。


#### 解决方案：引入抽象层并通过组合消除依赖

正如我们之前讨论的，依赖具体类本身就存在隐患，因为它会导致用户难以切换该依赖的不同实现。因此，我们应该引入自己的接口，将此类与任何具体的事件分发器实现解耦：

```
interface DispatcherInterface
{
    public function dispatch($eventName, array $context = []);
}
```

这个抽象的事件分发器不依赖于特定框架，它仅提供一个可用于触发事件的方法。现在我们可以修改 `UserManager` 类，使其只接受实现了我们自定义 `DispatcherInterface` 接口的事件分发器实例：

```
class UserManager
{
    private $dispatcher;

    public function __construct(DispatcherInterface $dispatcher)
    {
        $this->dispatcher = $dispatcher;
    }
}
```

现在 `UserManager` 已完全与框架解耦。它使用自己的事件分发器，该分发器具有通用性且仅包含最少的必要细节。

当然，我们的 `DispatcherInterface` 本身不是一个可工作的事件分发器。我们需要搭建这个接口与 Laravel 和 Symfony 具体事件分发器之间的桥梁。这可以通过使用*适配器*模式来实现。通过对象组合，我们让 Laravel 的 `Dispatcher` 类与 `DispatcherInterface` 兼容：

```
use Illuminate\Events\Dispatcher;

class LaravelDispatcher implements DispatcherInterface
{
    private $dispatcher;

    public function __construct(Dispatcher $dispatcher)
    {
        $this->dispatcher = $dispatcher;
    }

    public function dispatch($eventName, array $context = [])
    {
        $this->dispatcher->fire($eventName, array_values($context));
    }
}
```

通过引入 `DispatcherInterface`，我们为其他框架的用户扫清了实现自己适配器类的道路。这些适配器类只需遵循 `DispatcherInterface` 定义的公共 API，底层则可以使用各自框架特有的事件分发器。例如，Symfony 事件分发器的适配器看起来是这样的：

```
use Symfony\Component\EventDispatcher\EventDispatcherInterface;
use Symfony\Component\EventDispatcher\GenericEvent;

class SymfonyDispatcher implements DispatcherInterface
{
    private $dispatcher;

    public function __construct(EventDispatcherInterface $dispatcher)
    {
        $this->dispatcher = $dispatcher;
    }

    public function dispatch($eventName, array $context = [])
    {
        $this->dispatcher->dispatch(
            $eventName,
            new GenericEvent(null, $context)
        );
    }
}
```

在引入 `DispatcherInterface` 之前，`UserManager` 依赖的是*具体*的东西——Laravel 特有的事件分发器实现：

![`UserManager` 对具体的 Laravel `Dispatcher` 存在依赖](img/dependency-inversion-principle----dependency-laravel-dispatcher.png)

`UserManager` 对具体的 Laravel `Dispatcher` 存在依赖

引入 `DispatcherInterface` 后，`UserManager` 类现在依赖的是*抽象*的东西。换句话说，我们反转了依赖方向，这正是*依赖反转原则*所倡导的：

![`UserManager` 依赖抽象分发器，多个适配器依赖于此抽象分发器](img/dependency-inversion-principle----dependency-on-dispatcherinterface.png)

`UserManager` 依赖抽象分发器，多个适配器依赖于此抽象分发器

## 结论

如本章所示，当其他人开始使用你的类时，遵循*依赖反转原则*会很有帮助。他们希望你的类具有抽象性，只依赖其他抽象事物，而将具体细节留给少数承担特定职责的小型类。

在代码中应用*依赖反转原则*，将使用户能够轻松地将你代码中的特定部分替换为针对其具体情况定制的其他部分。同时，*你的*代码保持通用、抽象，因此具备高度可复用性。

#### 前瞻：抽象依赖

尽管*依赖反转原则*是一个类设计原则，但它本质上关注的是类之间的关系。这种关系常常超越包的边界。因此，*依赖反转原则*在包级别上有很强的共鸣。

类应依赖抽象，而非具体实现。与此类似，包应朝着抽象的方向进行依赖，远离具体实现。由于包同时包含接口和类，每个包应只依赖那些接口与具体类比率更高或相等的其他包。这个包设计原则被称为*稳定抽象原则*，也是我们最后一个要讨论的原则。

