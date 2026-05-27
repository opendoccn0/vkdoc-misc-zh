# 类设计

## 引言

### SOLID 原则

像你我这样的开发者需要借助一些原则来辅助决策：我们每天、每时每刻都面临着无数的选择。因此，如果存在一些我们认为是正确的原则，我们很乐意遵循它们。原则是指导方针，或是“你应该做的事”。它们并非强制性的命令。你并非*必须*遵循这些原则，但理论上你*应该*这样做。

在创建类时，有许多你应该遵循的指导方针，例如：选择描述性强的名称、控制变量数量、少用控制结构等。但这些实际上属于通用的编程准则。它们能让你的代码保持可读性、可理解性，从而更易维护。同时，这些准则相当具体，因此你的团队可能会对其严格执行（例如“每个方法内最多两层缩进”、“最多三个实例变量”等）。

在这些通用编程准则之外，还有一些更深入的、可应用于类设计的原则。这些原则威力强大，但在大多数情况下较为抽象，因此很难严格贯彻。每个原则都会带来一定的讨论空间。此外，并非所有原则都能或应该一直应用（这一点与通用编程准则不同：若不遵守通用准则，你的代码很快便会开始阻碍你）。

我提到的这些原则被命名为"SOLID 原则"，由罗伯特·马丁提出。在接下来的章节中，我将对每个原则进行简要概述。尽管 SOLID 原则关注的是类的设计，但在本书中讨论它们仍然恰如其分，因为类设计的原则与我们将在第二部分讨论的包设计原则是相互呼应的。

### 为何要遵循这些原则？

当你学习 SOLID 原则时，可能会问自己：我为什么要坚持遵循它们？以*开闭原则*为例：“你应该能够在不修改类的情况下扩展其行为。”实际上，为什么要这样？通过打开一个类的文件并做出修改来改变其行为，难道就那么糟糕吗？或者以*依赖反转原则*为例，它指出：“要依赖抽象，而非具体实现。”这又是为什么？依赖具体实现有什么不对吗？

当然，在接下来的章节中，我会悉心向你解释为何应该运用这些原则，以及不遵循它们会带来什么后果。但在你深入阅读之前，我需要先阐明一点：类设计的 SOLID 原则旨在让你的代码库为未来的变更做好准备。你希望这些变更是局部的而非全局的，是微小的而非重大的。

### 为变更做好准备

不妨思考一下这个问题：为什么你希望尽可能少地对现有代码进行改动，并且每次改动的幅度尽可能小？首先，任何一次改动都可能存在破坏整个系统的风险。其次，每次修改现有类都需要投入时间：既要理解它原本的功能，又要确定在何处添加或删除代码行。此外，修改该类已有的单元测试也会增加额外负担。更重要的是，每次变更都可能需要经过审核流程，可能要求重新构建整个系统，甚至需要其他团队更新他们的系统来适应这些变化。

这几乎会让我们得出一个结论：我们不想修改现有代码。然而，一概拒绝变更就太过极端了。大多数真实业务会随着时间大幅变化，其软件需求亦然。因此，作为一名软件开发者，你需要学会拥抱变化。为了让自身能够更轻松地应对快速变化的需求，你需要让你的代码为此做好准备。幸运的是，有很多方法可以实现这一点，而这些方法都可以从以下五个 SOLID 类设计原则中提炼出来。

## 单一职责原则

*单一职责原则*指出：

> 一个类应该只有一个，也只能有一个，需要变更的理由。

这里有一个奇妙的跳跃——从原则讨论“职责”转向了解释“需要变更的理由”。其实这并不奇怪，只要你思考一下便会明白：每一项职责本身就是一种需要变更的理由。

### 职责过多的类

让我们来看一个具体的、可能很熟悉的例子：一个用于向新用户发送确认邮件的类。它有一些依赖项，例如用于渲染邮件正文的模板引擎、用于翻译邮件主题的翻译器，以及实际发送邮件的邮件发送器。这些依赖项都通过其接口进行注入（这样做是好的，参见依赖反转原则）：

```php
class ConfirmationMailMailer
{
    private $templating;
    private $translator;
    private $mailer;

    public function __construct(
        TemplatingEngineInterface $templating,
        TranslatorInterface $translator,
        MailerInterface $mailer
    ) {
        $this->templating = $templating;
        $this->translator = $translator;
        $this->mailer = $mailer;
    }

    public function sendTo(User $user)
    {
        $message = $this->createMessageFor($user);

        $this->sendMessage($message);
    }

    private function createMessageFor(User $user)
    {
        $subject = $this
            ->translator
            ->translate('Confirm your mail address');

        $body = $this
            ->templating
            ->render('confirmationMail.html.tpl', [
                'confirmationCode' => $user->getConfirmationCode()
            ]);

        $message = new Message($subject, $body);

        $message->setTo($user->getEmailAddress());

        return $message;
    }

    private function sendMessage(MessageInterface $message)
    {
        $this->mailer->send($message);
    }
}
```

![初始状态](img/single-responsibility-principle----confirmation-mail-mailer.png)

初始状态

### 职责即是变更的原因

当你向别人介绍这个类时，你会说它有两项工作，或者说两项职责：*创建*确认邮件，以及*发送*它。这两项职责同时也是它变更的两个原因。每当关于邮件创建或邮件发送的需求发生变化时，这个类就必须被修改。这也意味着，当其中任何一个职责需要变更时，整个类都需要被打开和修改，而其中大部分内容可能与所要求的变更本身毫无关系。

由于修改现有代码是需要被避免，或至少要加以限制的事情（参见引言），而职责正是变更的原因，因此我们应该尽量最小化每个类的职责数量。这同时也最小化了该类需要被打开以进行修改的可能性。

因为一个没有任何职责的类是一个毫无用处的类，所以在最小化职责数量方面，我们能做到的最好程度，就是将其减少到一个。于是便有了*单一*职责原则。

| ![提示](img/leanpub_key.png) |

### 识别违反单一职责原则的情况

以下是可能违反*单一职责原则*的类的一些症状列表：

- 该类有许多实例变量

- 该类有许多公有方法

- 该类的每个方法都使用了其他实例变量

- 特定任务被委托给私有方法

这些都是从该类中提取所谓的“协作类”的充分理由，从而将其部分职责委派出去，使其遵循单一职责原则。

### 重构：使用协作类

我们现在知道`ConfirmationMailMailer`做得太多，因此是一个负担。我们能够（并且在这种情况下应该）重构该类的方式是提取协作类。由于这个类是一个“邮件发送器”，我们让它保留*向用户发送消息*的职责。但我们将*创建消息*的职责提取出来。创建对象传统上需要用到“工厂”，因此我们引入`ConfirmationMailFactory`：

```
class ConfirmationMailMailer
{
    private $confirmationMailFactory;
    private $mailer;

    public function __construct(
        ConfirmationMailFactory $confirmationMailFactory
        MailerInterface $mailer
    ) {
        $this->confirmationMailFactory = $confirmationMailFactory;
        $this->mailer = $mailer;
    }

    public function sendTo(User $user)
    {
        $message = $this->createMessageFor($user);

        $this->sendMessage($message);
    }

    private function createMessageFor(User $user)
    {
        return $this->confirmationMailFactory->createMessageFor($user);
    }

    private function sendMessage(MessageInterface $message)
    {
        $this->mailer->send($message);
    }
}

class ConfirmationMailFactory
{
    private $templating;
    private $translator;

    public function __construct(
        TemplatingEngineInterface $templating,
        TranslatorInterface $translator
    ) {
        $this->templating = $templating;
        $this->translator = $translator;
    }

    public function createMessageFor(User $user);
    {
        /*
         * 基于给定的 User 创建 MessageInterface 的实例
         */
        $message = ...;

        return $message;
    }
}
```

现在，确认邮件的创建逻辑已经被妥善地放在了`ConfirmationMailFactory`中。如果能为这个工厂类定义一个接口就更好了，但目前这样也没问题。

![引入`ConfirmationMailFactory`](img/single-responsibility-principle----confirmation-mail-factory.png)

引入`ConfirmationMailFactory`

## 单一职责的优势

作为重构到单一职责的附带效果，这两个类都更容易测试了。你现在可以分别测试这两项职责。通过测试`ConfirmationMailFactory`的`createMessageFor()`方法，可以验证所创建消息的正确性。而现在测试`ConfirmationMailMailer`的`sendTo()`方法也相当容易，因为你可以模拟整个消息创建过程，只专注于发送消息。

总的来说，你会注意到单一职责的类更容易测试。单一职责会使类更小，因此你只需编写更少的测试就能覆盖这个类。这对你的大脑来说更容易理解。此外，这些小类会拥有更少的私有方法，而私有方法的效果需要在单元测试中进行验证。

最后，更小的类也更易于维护：更容易理解它们的目的，并且所有的实现细节都在它们应该归属的地方：即负责它们的类中。

## 小小展望：共同封闭原则

虽然*单一职责原则*应应用于类，但在略有不同的方式下，它也应用于类的组合（也称为*包*）。在包设计的语境中，“只有一个变更原因”变成了“对同一类变更封闭”。对应的包原则称为*共同封闭原则*。

一个有点夸张的不遵循*共同封闭原则*的例子，是一个既知道如何连接 MySQL 数据库，又知道如何生成 HTML 页面的包。这样的包有太多职责，会因各种原因被打开（即修改）。对于这样的包，解决方案是将它们拆分成更小的包，每个包职责更少，因此变更的原因也更少。

类的*单一职责原则*和包的*共同封闭原则*之间还有一个有趣的相似之处，我想在此快速提及：在大多数情况下，遵循这些原则会减少类（及包）之间的耦合。

当一个类有很多职责时，它很可能也有许多依赖关系。为了完成其目标，它可能会通过构造函数参数注入许多对象。例如，`ConfirmationMailMailer`需要一个翻译服务、一个模板引擎和一个邮件发送器来创建并发送确认邮件。通过依赖这些对象，它直接与它们耦合。当我们应用*单一职责原则*并将创建消息本身的职责移交给一个新类`ConfirmationMailFactory`时，我们减少了`ConfirmationMailMailer`的依赖数量，从而降低了它的耦合度。

同样的情况也适用于*共同封闭原则*。当一个包有很多依赖关系时，它与每个依赖都紧密耦合，这意味着其中一个依赖发生变化很可能也需要该包发生变化。对包应用*共同封闭原则*意味着减少包需要变更的原因。移除依赖关系，或将它们延迟到其他包，是实现这一目标的一种方式。