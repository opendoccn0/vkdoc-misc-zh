# 发布管理

因此，*解决*循环包依赖关系可能不总是一个问题。一个更大的问题实际上是*发布管理*。

扪心自问：你最初为什么要创建一个包？你很可能想*复用*某些代码。这意味着：你希望多个项目和/或库能够依赖于那段代码。包是复用性的最佳单元，因为它允许你同时共享多个类。它还使你能够结合版本控制和包管理技术（如*发布/复用等价原则*一章所述），来管理代码的新版本发布。通过使用语义化版本控制来支持你的向后兼容承诺以及相应的功能分支和补丁分支，你应该能够为旧版本的包提供支持，同时在新版本的包上进行开发。你想要添加功能（通过发布新的次版本），或者以完全不同的方式做事（通过发布新的主版本）。

假设你在某个项目中开发了一些代码。你计划将这些代码提取到一个可复用的单元，即一个包中。你将这段特定的代码移到它自己的项目中。然后你将其作为一个包发布，从而允许你将该代码作为原项目的一个依赖项添加回去。从那时起，这个包就可以开始独立发展了。通过创建新分支并将其纳入版本控制，你可以开始开发新版本，而不会干扰使用旧版本的人。你还可以修复包含旧版本的分支中遇到的任何错误，就像代码仍属于原项目时你修复那些错误一样。只需将该项目的依赖关系更新到最新的补丁版本，就能避免任何出问题的情况。

通常，开始开发包的新*主*版本的一个原因是，你的包所依赖的某个包将要发布一个新的主版本，这个新版本提供了许多更新、更好的做事方式。这种事情时有发生（想想那些需要跟上框架新主版本的包）。

假设你的包 `A` 的当前版本是 `1.2.3`。`A` 依赖于包 `B`，`B` 当前版本是 `1.4.0`。包 `B` 团队正在开发一个新版本，其中包含了各种酷炫、新颖且因此更好的方式来完成同样的事情。现在，碰巧的是，包 `B` 依赖于包 `C`，而包 `C` 在其下一个主版本中才提供一些有用的类。那么，你可以猜到，由于级联依赖关系，发布 `A` 的一个新主版本可能需要相当长的时间。好了，剧情更加复杂了：包 `C` 又依赖于包 `A`，而且有传言说他们正在发布一个新版本，这使得 `B` 也在等待发布他们的新主版本……

多么曲折的故事。它们都在互相等待！针对这种情况有两种解决方案。他们必须协调行动，同时发布所有相互依赖的包的新主版本。这意味着在某个时刻，他们必须强制发布他们的包，而无法确切地知道它们一起工作是否良好。另一种选择是只通过向后兼容的小步骤逐步迈向新版本，绝不进行跳跃式升级。但是，引用 Anthony Ferrara 的话：

> 每一次发布都会增加更多需要维护的累赘。随着时间的推移，这会对涉及的代码库产生一种停滞效应，使得几乎不可能进行清理和“让事情变得更好”。

## 情况真有那么糟吗？

当依赖关系图存在循环时，协调发布*将会*很困难，尽管这可以通过进行“神风式”发布、增加一些向后兼容性措施以及为涉及的包依赖关系提供友好的版本约束来克服。最终，这可能不会给你带来太多痛苦。循环包依赖关系的问题实际上在那些具有构建过程的编程语言中要大得多。当解析构建过程的依赖关系时，循环依赖甚至可能阻止整个构建过程成功完成。

尽管如此，程序员直觉上会觉得软件中的循环是有问题的，尤其是那些超越单个包界限的循环。所以你可能还是想修复它们。好消息是：有一些简单的方法可以从依赖关系图中消除循环。

## 打破循环的解决方案

首先，有些循环比另一些循环“更真实”。

### 一些伪循环及其消解

考虑这两个彼此有直接依赖关系的包（尽管对于这个例子来说，循环是否由更多包组成并不重要）：

![两个相互依赖的包](img/acyclic-dependencies-principle----direct-cycle.png)

两个相互依赖的包

当一个依赖关系被视为“包依赖关系”时，这意味着*根*包中的部分代码依赖于*另一个*包中的部分代码。大多数情况下，根包包含一个类，该类以本章开头描述的方式之一使用了另一个包中的类。当我们放大查看这两个包时，我们发现，在这种情况下，根包中的一个类（类 `A`）确实依赖于另一个包中的一个类（类 `C`），这解释了包依赖关系的一个方向。

![放大查看实际依赖关系](img/acyclic-dependencies-principle----pseudo-cycle.png)

放大查看实际依赖关系

试图解释为什么这个包依赖关系是*循环*的，我们注意到这种相互依赖是完全没有必要的，因为它涉及到另外两个不相关的类，类 `B` 和类 `D`。

这意味着这两个包以两种不同且不相关的方式被使用，并且类没有被正确分配到这两个包中。这些包简单地违反了*共同复用原则*：并非它们的所有类都在同一时间被一起复用。这也让人联想到*接口隔离原则*，但它是应用于包本身而非仅仅一个类：显然这个包有多个不同的*客户端*，而只有其中一些会导致依赖循环。

我将这种类型的依赖循环称为*伪循环*。通过重新排列代码并创建一个或两个新包，可以很容易地消解它。例如，你可以将类 `B` 和 `D` 放在同一个包中，这使得依赖关系成为该包内部的依赖：

![一种消解伪循环的方案](img/acyclic-dependencies-principle----solution-1-for-pseudo-cycle.png)

一种消解伪循环的方案

或者你可以将 `B` 和 `D` 放在各自独立的包中，这保持了包依赖关系的原样，但至少从依赖关系图中移除了循环：

![另一种消解伪循环的方案](img/acyclic-dependencies-principle----solution-2-for-pseudo-cycle.png)

另一种消解伪循环的方案

当系统的其他部分仅依赖于类 `B` 或仅依赖于类 `D` 时，你应该选择第二种方案，因为根据*共同复用原则*，这些类应该放在单独的包中。



### 真实的循环及其化解

我们已经讨论了一个不错的伪循环，但真实的循环长什么样？它大概是这样的：

![一个真实的循环](img/acyclic-dependencies-principle----real-cycle.png)

一个真实的循环

同样，这两个包之间可能存在任意数量的其他包，只要存在真正的循环即可。

为了让这个例子更具体一点，假设类 `A` 用于处理 Web 表单，类 `B` 是一个通用验证器。表单和验证关系密切，但至少验证并不局限于表单。因此，验证包应该可以在不同的场景中单独使用（例如，验证查询参数或反序列化对象）。

在表单包中，我们看到以下代码：

```
use Validator\Validator;

class Form
{
    private $validator;

    public function __construct(Validator $validator)
    {
        $this->validator = $validator;
    }

    public function isValid()
    {
        $this->validator->validateForm($this);

        return count($this->errors) === 0;
    }

    public function addError($error)
    {
        $this->errors[] = $error;
    }
}
```

在验证器包中，我们看到以下代码：

```
use Form\Form;

class Validator
{
    public function validateForm(Form $form)
    {
        ...

        $form->addError(...);
    }
}
```

上述代码片段暴露了 `Validator` 和 `Form` 之间属于“使用”类型的循环依赖（参见本章开头的耦合类型列表）。

要打破这种类型的循环，仅仅像我们在上一节讨论伪循环时那样移动代码是不够的。我们必须进行一些实际的编程来解决这个问题。我们将重构代码，即改变其结构而不改变其行为，通过应用一些设计模式来实现。有许多可行的解决方案，我将展示一些最常用的方法。

### 依赖反转

我们能做的第一件事是移除对另一个包中类的硬依赖。正如关于*依赖反转原则*的章节中所解释的，我们可以通过依赖*抽象*（即接口）而非*具体*（即类），轻松地反转依赖方向。然后，如果我们把这些接口移到独立的包中，问题就迎刃而解了。

```
interface FormInterface
{
    public function isValid();

    public function addError($error);
}

class Form implements FormInterface
{
    public function __construct(ValidatorInterface $validator)
    {
        ...
    }

    public function isValid()
    {
        ...
    }

    public function addError($error)
    {
        ...
    }
}

interface ValidatorInterface
{
    public function validateForm(FormInterface $form);
}

class Validator implements ValidatorInterface
{
    public function validateForm(FormInterface $form)
    {
        ...
    }
}
```

我们引入了接口，并让现有的类实现这些接口。然后，我们对所有参数进行接口类型提示，而不是类类型提示。当我们将接口放在独立的包中时，就成功地转移了部分有问题的依赖关系，并且依赖图中严格地不再存在循环：

![通过依赖反转移除循环](img/acyclic-dependencies-principle----removing-the-cycle-with-dependency-inversion.png)

通过依赖反转移除循环

这里真正的技巧在于，尽管 `Form` 最初依赖于 `Validator` 的一个实例（作为构造函数参数注入），但 `FormInterface` 并不依赖它，这意味着不存在从 `FormInterface` 到 `ValidatorInterface` 的依赖箭头。

因此，通过使用依赖反转，我们实际上已经化解了依赖图中的循环。然而，这并非现有的最佳解决方案。

### 控制反转

导致 `Form` 和 `Validator` 类紧密耦合的设计问题是：它们彼此了解过多，导致两者之间来回进行大量通信。请记住：将数据验证作为一个独立包的原因是，数据验证不一定局限于验证通过 Web 表单提交的数据。因此，`Validator` 类竟然有一个 `validateForm()` 方法，这至少可以说是令人惊讶的。这明显违反了*接口隔离原则*，因为只有一部分 `Validator` 类的*客户端*会使用该方法。

当一个对象通过调用另一个对象的方法与之通信时，它实际上是在对其进行控制。调用方法会触发另一个对象中的某个动作。当对象互相调用彼此的方法，即*相互通信*时，这应被视为*相互施加控制*。但来回的通信会形成循环。要解决这个循环，我们必须切断对象之间的通信线路，让其他某个或多个对象来负责“交谈”。这基本上会*反转*这些对象的控制行为方向。因此，这种技术被称为*控制反转*。

当你想重构“控制过多”的代码时，有很多选择。事实上，所有被称为“行为型模式”的设计模式（另见著名的“四人帮”书籍：《设计模式：可复用面向对象软件的基础》）都适用于此目的。是否将它们应用于你的情况，仍取决于你的判断。此外，你也不一定非要严格遵循这些模式。

#### 中介者

第一个也是最简单的方案是引入一个*中介者*。`Form` 对象不应再直接调用 `Validator` 对象。相反，它只能调用中介者，而中介者再向 `Validator` 发起任何特定于表单的调用：

```
class FormValidationMediator
{
    private $validator;

    public function __construct(ValidatorInterface $validator)
    {
        $this->validator = $validator;
    }

    public function validate(FormInterface $form)
    {
        $formValues = ...;

        $this->validator->validate($formValues);
    }
}

class Form implements FormInterface
{
    private $formValidator;

    public function __construct(
        FormValidationMediator $formValidator
    ) {
        $this->formValidator = $formValidator;
    }

    public function isValid()
    {
        $this->formValidator->validate($this);

        ...
    }
}
```

这基本上移除了从验证器包到表单包的依赖。`Validator` 现在真正独立了。负责对表单进行验证的中介者应放在自己的包中，该包依赖于表单接口包和验证器接口包：

![通过引入中介者包来移除 `ValidatorInterface` 到 `FormInterface` 的依赖](img/acyclic-dependencies-principle----removing-the-cycle-with-a-mediator.png)

通过引入中介者包来移除 `ValidatorInterface` 到 `FormInterface` 的依赖

| ![提示](img/leanpub_key.png) |



### 受命名模式启发的类

尽管有些人认为将所使用的设计模式名称融入类名本身是最佳实践，但我确实觉得这里的 `FormValidationMediator` 这个名字有些奇怪。根据我的经验，更有意义的做法是根据应用程序的上下文，取一个最恰当的类名，并确保它读起来通顺。然后，如果有助于读者理解当时的情况以及你为何选择特定模式来实现解决方案，你可以在该类的文档块中提及所使用的模式：

```
/**
 * 用于使用通用验证器对象验证表单对象的中介者
 */
class FormValidation
{
    ...
}
```

中介者包也被称为*桥接*包。桥接用于连接两个一起使用时非常有用、但彼此不应知道对方存在或内部运作的包。

在某些情况下，甚至将这种中介者包称为*适配器*包也是合理的。适配器包提供了另一个包中定义的接口的特定实现。拥有适配器包意味着该接口可以存在多种并行实现。对于 `FormValidation` 中介者来说，这种情况不太可能出现，因为这个类应该是使用该特定验证包的表单验证器的“唯一”实现。

如果未来你想使用其他供应商的验证器来验证来自这个特定表单包的表单，那么中介者类的主要特征就会转变为适配器。按照*适配器*设计模式的定义，这将使一个对象的接口与另一个对象的接口兼容。

### 责任链

在打破依赖循环的过程中，另一个有用的模式是*责任链*。你可以使用它来允许应用程序的其他部分接入某个特定流程，并让它们按需执行操作：

```
interface FormValidatorInterface
{
    public function validate(FormInterface $form);
}

class Form implements FormInterface
{
    private $validators = [];

    public function addValidator(FormValidatorInterface $validator)
    {
        $this->validators[] = $validator;
    }

    public function isValid()
    {
        foreach ($this->validators as $validator) {
            $validator->validate($this);
        }
    }
}
```

任何实现了 `FormValidatorInterface` 的类都可以被添加到验证器栈中。这是将*开闭原则*应用于 `Form` 类的一个很好的例子：通过向该类注入其他对象，而不是修改其代码，就可以改变它在验证方面的行为。

请注意，*责任链*的原始配方包含一个独立的请求对象，并且每个候选者都需要显式地将该请求对象传递给下一个候选者。在大多数情况下，这种实现过于复杂。简单地遍历候选者列表更有意义，并且可读性也肯定更好。

使用一组具有相同职责的对象链是解耦包的绝佳方式。该包可以只包含一个接口，其他包可以依赖（即实现）这个接口。使用这些包的项目只需要正确配置对象图即可。

![用于打破依赖循环的责任链](img/acyclic-dependencies-principle----chain-of-responsibility.png)

用于打破依赖循环的责任链

### 中介者与责任链结合：事件系统

最后一种解决方案非常常见，也是打破依赖循环的恰当方式。它是*中介者*模式和*责任链*模式的结合，通常被称为*事件分发器*或*事件管理器*。

事件管理器是一种抽象的中介者：消息的名称和类型不是预先定义的。它只是将消息（事件）传递给委托（事件监听器）。下面你将看到一个简单的事件管理器实现。它允许通过事件名称和一个可调用对象（当事件发生时将被调用）来注册事件监听器：

```
class EventManager
{
    public function registerListener($eventName, callable $listener)
    {
        $this->listeners[$eventName][] = $listener;
    }

public function triggerEvent($eventName, $eventData)
    {
        foreach ($this->getListeners($eventName) as $listener) {
            /* 
             * 调用监听器；
             * 第一个且唯一的参数是 $eventData
             */
            call_user_func($listener, $eventData);
        }
    }

private function getListeners($eventName)
    {
        if (isset($this->listeners[$eventName])) {
            return $this->listeners[$eventName];
        }

// 没有为此事件定义监听器
        return [];
    }
}
```

在 `Form` 类中，我们可以使用事件管理器在表单提交时触发一个事件；让我们将这个事件命名为 `form.submitted`：

```
class Form
{
    private $eventManager;

public function __construct(EventManager $eventManager)
    {
        $this->eventManager = $eventManager;
    }

public function submit(array $data)
    {
        // 创建事件对象，提供正确的上下文
        $event = new FormSubmittedEvent($this, $data);

$this->eventManager->triggerEvent('form.submitted', $event);
    }

...
}
```

`FormSubmittedEvent` 类非常简单。它仅用于携带关于已发生事件的一些上下文数据。在这种情况下，它允许事件监听器检查（并修改）表单对象本身以及提交的数据：

```
class FormSubmittedEvent
{
    private $form;

public function __construct(FormInterface $form, array $data)
    {
        $this->form = $form;
    }

public function getForm()
    {
        return $this->form;
    }

public function getData()
    {
        return $this->data;
    }
}
```

现在我们只需要实现一个事件监听器，它根据提交的数据来验证表单。它监听 `form.submitted` 事件并解包 `FormSubmittedEvent` 对象。当事件对象中的部分提交数据无效时，监听器会向表单对象添加一个错误。

```
class ValidateDataOnFormSubmitListener
{
    public function __construct(ValidatorInterface $validator)
    {
        $this->validator = $validator;
    }

public function onFormSubmit(FormSubmittedEvent $event)
    {
        $form = $event->getForm();
        $submittedData = $event->getData();

if (!$this->validator->validate(...)) {
            // 提交的部分数据无效
            $form->addError(...);
        }
    }
}
```

为了使这一切生效，你需要设置事件管理器并注册表单验证监听器，然后将事件管理器作为 `Form` 对象的构造函数参数传入。

```
$eventManager = new EventManager();
$validationListener = new ValidateDataOnFormSubmitListener();
$eventManager->registerListener(
    'form.submitted',
    // 回掉函数的数组表示法：
    [$validationListener, 'onFormSubmit']
);

$form = new Form($eventManager);

// 将触发事件监听器
$form->submit([...]);
```

`EventManager` 是一个恰当的中*介者*：`Form` 从不直接与 `Validator` 通信，而是始终通过 `EventManager` 进行。在 `EventManager` 内部，监听器形成了一个*责任链*。每个监听器都有机会响应 `form.submitted` 事件。




查看依赖关系图，我们发现没有循环依赖：

![包含事件管理器的新依赖关系图](img/acyclic-dependencies-principle----event-manager.png)
包含事件管理器的新依赖关系图

这里缺少的是事件管理器与事件监听器之间的某种连接。某种意义上，`EventManager`依赖于`ValidateDataOnFormSubmit`­`Listener`类。然而，这是一种运行时依赖。如果查看代码，并没有对`ValidateDataOnFormSubmitListener`类的*严格*依赖。你可以在没有这个特定事件监听器的情况下使用`EventManager`类。因此，它不应导致包之间的依赖关系。

所以，事件管理器是解耦、消除依赖甚至依赖循环的好方法。但它也有缺点。因为事件管理器是*高度抽象的调解器*，有时可能难以阅读和理解使用事件来执行重要操作（如表单验证）的代码。当你觉得出现这种情况时，应考虑选择上面解释的依赖反转解决方案，可能还与*职责链*结合使用。

## 结论

在本章中，我们讨论了耦合的许多方面。首先，我们考察了类之间不同类型的依赖关系，当一个类对另一个类的依赖跨越了包含该类的包的边界时，这些依赖关系可能会导致包依赖。

当沿着依赖关系路径追踪时，有时你会返回最初的包。这种情况下，你的依赖关系图中就存在一个循环。*无环依赖原则*告诉我们，在依赖关系图中不应有循环。考虑到这一点，我们得出结论：循环确实会导致很多麻烦，并且在章末我们了解到，它们其实也不难克服。

打破依赖关系图中的所有循环（形成一个*有向无环图*），使我们能够轻松地在包的历史中创建分支。这意味着，我们可以开发一个包的新次要版本甚至主版本，同时不会阻止其他包取得进展或发布其下一个主版本。因此，没有循环意味着一个包中的变更只会影响到最少数量的其他包。

容易受其他包变更的影响，或者你的包变更时需要其他包也做出变更，这是接下来两章的主题。

## 稳定依赖原则

在上一章中，我们讨论了*无环依赖原则*，它帮助我们防止依赖关系图中出现循环。循环依赖最大的危险在于，你某个依赖中的问题可能会在遍历整个依赖关系图后反噬回来。

即使你的依赖关系图没有循环，一个包的依赖关系仍有可能在未来某个时刻开始引发问题。每当你升级项目的一个依赖时，你希望项目还能像以前一样工作。然而，总存在突然以意外方式开始失败的风险。

如果你的项目在升级依赖后仍然正常工作，那么这些依赖的维护者很可能知道有很多包*依赖于他们的包*。在每个版本中，他们只是修复了错误或添加了一些新功能。他们从未做出会导致依赖包失败的变更。

但如果你的项目在升级后出现了问题，则说明包维护者做出了一些不向后兼容的变更。这类变更会沿着依赖关系图向上冒泡，并在依赖包中引发问题。

当你的某个依赖突然导致失败时，你必须首先反思自己对依赖的选择，而不是指责维护者。有些包非常不稳定，有些则不是。一个包可能因其性质而频繁变更，原因多种多样。也许这些变更是与问题领域相关的，也许是与其某个依赖相关的。

同样，在向项目添加依赖之前，你需要判断：这个依赖将来是否可能发生变更？它的维护者*容易*改变它吗？换句话说，该依赖可以被认为是*稳定的*，还是*不稳定的*？

| ![警告](img/leanpub_warning.png) |

### 语义化版本与稳定性

正如我们在关于*复用/发布等价原则*的章节中所讨论的，“稳定”一词也用于语义化版本的语境中。如果一个包的版本至少为`1.0.0`，并且不处于开发（或 alpha、beta、RC）分支中，则被认为是稳定的。这样的稳定版本承诺其公共 API 不会以不向后兼容的方式改变。*稳定依赖原则*也关乎包的稳定性，但与语义化版本无关。在本章中，“稳定”意味着“不易变更”。在此语境下，一个稳定包是指许多其他包依赖于它，而它本身不依赖其他包（或者只依赖少数其他稳定包）。语义化版本意义上的稳定性显然也与“不易被变更”*相关*，因为包维护者承诺所有相同主版本的版本都保持向后兼容性。



