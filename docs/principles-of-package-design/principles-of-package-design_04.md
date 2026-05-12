# 开闭原则

*开闭原则*指出：

> 你应该能够扩展一个类的行为，而无需修改它。

同样，从原则的名称到其解释需要做一个小的语言跳跃：当一段代码的行为可以*无需*修改而轻松改变时，这段代码可以被视为对扩展“开放”。无需实际修改即可改变代码行为这一事实，使其对修改“封闭”。



### 对扩展关闭的类

看看下面的 `GenericEncoder` 类。注意 `encodeToFormat()` 方法中的分支结构，它根据 `$format` 参数的值来选择正确的编码器：

```
class GenericEncoder
{
    public function encodeToFormat($data, $format)
    {
        if ($format === 'json') {
            $encoder = new JsonEncoder();
        } elseif ($format === 'xml') {
            $encoder = new XmlEncoder();
        } else {
            throw new InvalidArgumentException('Unknown format');
        }

        $data = $this->prepareData($data, $format);

        return $encoder->encode($data);
    }
}
```

![初始情况](img/open-closed-principle----generic-encoder.png)

初始情况

假设你想用 `GenericEncoder` 将数据编码为当前不支持的 Yaml 格式。显而易见的解决方案是为此创建一个 `YamlEncoder` 类，然后在现有的 `encodeToFormat()` 方法中添加一个额外的条件分支：

```
class GenericEncoder
{
    public function encodeToFormat($data, $format)
    {
        if (...) {
            ...
        } elseif (...) {
            ...
        } elseif ($format === 'yaml') {
            $encoder = new YamlEncoder();
        } else {
            ...
        }
        ...
    }
}
```

不难想象，每次你想添加另一种格式的编码器时，`GenericEncoder` 类本身都需要被*修改*：不修改其代码，就无法改变其行为。这就是为什么 `GenericEncoder` 类不能被视作*对扩展开放*且*对修改关闭*。

让我们看看同一个类的 `prepareData()` 方法。就像 `encodeToFormat()` 方法一样，它也包含了一些格式特定的逻辑：

```
class GenericEncoder
{
    public function encodeToFormat($data, $format)
    {
        ...
        $data = $this->prepareData($data, $format);
        ...
    }

    private function prepareData($data, $format)
    {
        switch ($format) {
            case 'json':
                $data = $this->forceArray($data);
                $data = $this->fixKeys($data);
                // 贯通
            case 'xml':
                $data = $this->fixAttributes($data);
                break;
            default:
                throw new InvalidArgumentException(
                    'Format not supported'
                );
        }

        return $data;
    }
}
```

`prepareData()` 方法也是*对扩展关闭*代码的另一个典型例子，因为*不可能*在无需修改代码的情况下增加对其他格式的支持。此外，这类 switch 语句不利于维护。当你需要修改这段代码时（例如引入新格式），你很可能会引入一些代码重复，或者仅仅因为忽略了"贯通"情况而犯错。

### 重构：抽象工厂

我们想要修复这种糟糕的设计，它迫使我们不断深入 `GenericEncoder` 类来修改格式特定的行为。我们首先需要将解析格式对应编码器的职责委托给其他类。当你将职责视为变更的原因时（参见前一章），这一点就完全讲得通了：查找正确的格式特定编码器的逻辑是容易变动的，因此最好将此职责转移到另一个类。

这个新类正可以是"抽象工厂"设计模式的一个实现。其抽象性体现在它的 `create()` 方法被约束为返回一个给定接口的实例。我们不关心它的具体类；我们只想获取一个具有 `encode($data)` 方法的对象。因此，我们需要为这类格式特定的编码器定义一个接口：

```
/**
 * 格式特定编码器的接口
 */
interface EncoderInterface
{
    /**
     * 对给定数据进行编码
     *
     * @param mixed $data
     * @return string
     */
    public function encode($data);
}
```

现在确保每个现有的格式特定编码器都实现了这个接口：

```
class JsonEncoder implements EncoderInterface
{
    ...
}

class XmlEncoder implements EncoderInterface
{
    ...
}

class YamlEncoder implements EncoderInterface
{
    ...
}
```

![引入 `EncoderInterface`](img/open-closed-principle----encoder-interfaces.png)

引入 `EncoderInterface`

现在我们可以将格式特定编码器的创建逻辑转移到一个仅负责此职责的类中。我们将其命名为 `EncoderFactory`：

```
class EncoderFactory
{
    public function createForFormat($format)
    {
        if ($format === 'json') {
            return new JsonEncoder();
        } elseif ($format === 'xml') {
            return new XmlEncoder();
        } elseif (...) {
            ...
        }

        throw new InvalidArgumentException('Unknown format');
    }
}
```

然后我们必须确保 `GenericEncoder` 不再创建任何格式特定的编码器。相反，它应该将此工作委托给通过构造函数参数接收的 `EncoderFactory`：

```
class GenericEncoder
{
    private $encoderFactory;

    public function __construct(
        EncoderFactory $encoderFactory
    ) {
        $this->encoderFactory = $encoderFactory;
    }

    public function encodeToFormat($data, $format)
    {
        $encoder = $this->encoderFactory->createForFormat($format);

        $data = $this->prepareData($data, $format);

        return $encoder->encode($data);
    }
}
```

通过将对正确编码器的创建职责交由编码器工厂负责，`GenericEncoder` 现在遵循了*单一职责原则*。

使用编码器工厂来获取给定格式的正确编码器，意味着添加一个额外的格式特定编码器不再需要修改 `GenericEncoder` 类。我们需要修改的是 `EncoderFactory` 类。

但当我们审视 `EncoderFactory` 时，发现其中仍然存在一份硬编码的支持格式及其对应编码器的列表，甚至更糟，类名也是硬编码的。这意味着 `EncoderFactory` 现在是*对扩展关闭的*。因此它违反了*开闭原则*。

| ![问题](img/leanpub_question-circle.png) |



### 快速重构机会：动态类名？

这里似乎有一些唾手可得的机会，正等待被利用。你可能已经注意到，在 `switch` 语句中存在显著的对称性：对于 `json` 格式返回了一个 `JsonEncoder` 实例，对于 `xml` 格式则返回了一个 `XmlEncoder`，以此类推。如果你的编程语言像 PHP 一样支持动态类名，这可以轻松重构为不再硬编码的形式：

```
$class = ucfirst(strtolower($format)) . 'Encoder';
if (!class_exists($class)) {
    throw new InvalidArgumentException('Unknown format');
}
```

是的，这实际上是等效的代码。它更短，并且消除了对 `switch` 语句的需求。它甚至引入了一点灵活性：为了扩展其行为，你不再需要修改代码。对于 Yaml 格式的新编码器，我们只需要创建一个遵循命名约定的新类：`YamlEncoder`。仅此而已。然而，使用动态类名来使类像这样可扩展会引入一些新问题，并且无法修复一些现有的问题：

-   引入命名约定仅为你作为代码维护者提供了一些灵活性。当其他人想添加对新格式的支持时，他们必须将类放入你的命名空间中，这虽然可行，但不够用户友好。
-   一个更大的问题是：创建逻辑仍然被简化为 `new ...()`。例如，如果某个编码器类存在依赖项，则无法注入这些依赖项（例如作为构造函数参数）。我们将在下文讨论这个问题。

### 重构：让抽象工厂对扩展开放

我们可以采取的第一步是通过为编码器工厂定义一个接口来应用 *依赖倒置原则*：

```
interface EncoderFactoryInterface
{
    /**
     * 为给定格式创建一个编码器
     *
     * @param string $format
     * @return EncoderInterface
     */
    public function createForFormat($format);
}
```

我们已经拥有的 `EncoderFactory` 应该实现这个新接口，并且 `GenericEncoder` 的构造函数参数应该将接口作为类型提示：

```
class EncoderFactory implements EncoderFactoryInterface
{
    ...
}

class GenericEncoder
{
    public function __construct(
        EncoderFactoryInterface $encoderFactory
    ) {
        ...
    }
    ...
}
```

通过这样做，我们添加了第一个扩展点：如果将来有任何开发者想要更改编码器创建逻辑，他们不必被迫修改现有类。只需实现 `EncoderFactoryInterface`，并将他们自己的编码器工厂实现作为 `GenericEncoder` 的构造函数参数提供即可。

![引入 EncoderFactoryInterface](img/open-closed-principle----encoder-factory.png)

引入 `EncoderFactoryInterface`

尽管这是朝着编写对扩展开放、对修改关闭的类迈出的第一步，但仅仅为了支持另一种格式而重新实现 `EncoderFactoryInterface` 似乎有些低效。当一种新格式出现时，我们希望继续使用同一个旧的 `EncoderFactory`，但又希望在不触及类本身代码的情况下支持新格式。此外，如果某个编码器需要另一个对象来完成其任务，目前也无法将该对象作为构造函数参数提供，因为每个编码器的*创建逻辑*都被硬编码在 `EncoderFactory` 类中。

换句话说，如果不修改 `EncoderFactory` 类，就无法扩展或更改其行为：编码器工厂决定为任何给定格式创建哪个编码器以及如何创建的逻辑无法从外部更改。但将这种逻辑移出 `EncoderFactory` 类相当容易，从而使该类对扩展开放。

有几种方法可以使像 `EncoderFactory` 这样的工厂对扩展开放。我选择将专门的工厂注入到 `EncoderFactory` 中：

```
class EncoderFactory implements EncoderFactoryInterface
{
    private $factories = array();

    /**
     * 注册一个可调用对象，该对象为给定格式返回
     * EncoderInterface 的实例。
     *
     * @param string $format
     * @param callable $factory
     */
    public function addEncoderFactory($format, callable $factory)
    {
        $this->factories[$format] = $factory;
    }

    public function createForFormat($format)
    {
        $factory = $this->factories[$format];

        // 该工厂是一个可调用对象
        $encoder = $factory();

        return $encoder;
    }
}
```

对于每种格式，都可以注入一个 [可调用对象](http://www.php.net/manual/en/language.types.callable.php)。`createForFormat()` 方法接收该可调用对象，调用它，并将其返回值用作给定格式的实际编码器。

这种完全动态且可扩展的实现允许开发者添加任意数量的特定于格式的编码器。注入特定于格式的编码器的方式如下：

```
$encoderFactory = new EncoderFactory();

$encoderFactory->addEncoderFactory(
    'xml',
    function () {
        return new XmlEncoder();
    }
);

$encoderFactory->addEncoderFactory(
    'json',
    function () {
        return new JsonEncoder();
    }
);

$genericEncoder = new GenericEncoder($encoderFactory);

$data = ...;

$jsonEncodedData = $genericEncoder->encode($data, 'json');
```

通过引入可调用工厂，我们使 `EncoderFactory` 免除了为每个编码器提供正确构造函数参数的责任。换句话说，我们将关于*创建逻辑*的知识推到了 `EncoderFactory` 之外，这使得它同时遵循了*单一职责原则*和*开闭原则*。



### 重构：多态

我们已经花费了一些精力为编码器实现了一个漂亮的抽象工厂，但 `GenericEncoder` 在编码数据之前仍然有一个丑陋的 `switch` 语句来准备数据：

```
class GenericEncoder
{
    private function prepareData($data, $format)
    {
        switch ($format) {
            case 'json':
                $data = $this->forceArray($data);
                $data = $this->fixKeys($data);
                // 这里无需 break，继续执行
            case 'xml':
                $data = $this->fixAttributes($data);
                break;
            default:
                throw new InvalidArgumentException(
                    '不支持的格式'
                );
        }

        return $data;
    }
}
```

我们应该把这个与格式相关的数据准备逻辑放到哪里？换句话说：在编码之前准备数据是*谁*的职责？是 `GenericEncoder` 应该做的事情吗？不，因为准备数据是与格式相关的，而不是通用的。是 `EncoderFactory` 吗？不，因为它只知道如何创建编码器。是某个特定格式的编码器吗？是的！它们最了解如何为自己的格式准备数据。

因此，让我们通过向 `EncoderInterface` 添加一个 `prepareData($data)` 方法，并在 `GenericEncoder` 的 `encodeToFormat()` 方法中调用它，来将“准备数据”方法委托给具体的编码器：

```
interface EncoderInterface
{
    public function encode($data);

    /**
     * 执行任何为编码数据做准备所需的操作。
     *
     * @param mixed $data
     * @return mixed
     */
    public function prepareData($data);
}

class GenericEncoder
{
    public function encodeToFormat($data, $format)
    {
        $encoder = $this->encoderFactory->createForFormat($format);

        /*
         * 准备数据现在由特定格式的编码器负责
         */
        $data = $encoder->prepareData($data);

        return $encoder->encode($data);
    }
}
```

对于 `JsonEncoder`，代码会变成这样：

```
class JsonEncoder implements EncoderInterface
{
    public function encodeToFormat($data, $format)
    {
        ...
    }

    public function prepareData($data)
    {
        $data = $this->forceArray($data);
        $data = $this->fixKeys($data);

        return $data;
    }
}
```

这并非一个很好的解决方案，因为它引入了一种称为“时序耦合”的问题：在调用 `encodeToFormat()` 之前，你总是必须先调用 `prepareData()`。如果不这样做，你的数据可能无效且尚未准备好进行编码。

因此，我们应该将准备数据的过程作为实际编码过程的一部分，放在特定格式的编码器内部。每个编码器应自行决定在编码之前是否需要以及如何准备提供的数据。

```
class JsonEncoder implements EncoderInterface
{
    public function encode($data)
    {
        $data = $this->prepareData($data);

        return json_encode($data);
    }

    private function prepareData($data)
    {
        ...

        return $data;
    }
}
```

在这个场景中，`prepareData()` 方法是一个私有方法。它不是特定格式编码器公共接口的一部分，因为它只在内部使用。`GenericEncoder` 不再需要调用它。我们只需将其从 `EncoderInterface` 中移除，现在它暴露了一个非常简洁的 API：

```
interface EncoderInterface
{
    public function encode($data);
}
```

## 结论

我们在本章开头使用的 `GenericEncoder` 非常具体。一切都是硬编码的，因此不修改它就无法改变其行为。我们首先将创建特定格式编码器的职责移出，交给编码器工厂。接着，我们通过为编码器工厂引入一个接口，应用了依赖反转原则。最后，我们使编码器工厂完全动态化：允许从外部注入新的特定格式编码器工厂，即无需修改编码器工厂本身的代码。

最终，我们让 `GenericEncoder` 变得*真正*通用。当我们需要增加对另一种格式的支持时，不再需要修改其代码。我们只需在编码器工厂中注入另一个可调用对象即可。这使得两个类 (`GenericEncoder` 和 `EncoderFactory`) 都*对扩展开放，对修改关闭*。

| ![提示](img/leanpub_key.png) |

##### 识别违反*开闭原则*的类

以下是一些可能未对扩展开放的类的特征列表：

* 该类包含用于确定策略的条件判断。
* 在该类或相关类中，反复出现使用相同变量或常量的条件判断。
* 该类包含对其他类或类名的硬编码引用。
* 在该类内部，使用 `new` 操作符创建对象。

|

### 包需要可扩展的类

在你的项目中，对每个类应用*开闭原则*将极大地有利于未来需求（或需求变更）的实现。当一个类的行为可以从外部改变，而无需修改其代码时，人们会觉得这样做很安全。他们不必担心会破坏某些东西，甚至无需修改该类已有的单元测试。

对于包而言，*开闭原则*还有另一个重要意义。一个包会被用于许多不同的项目和不同的场景。这意味着包中的类不应过于具体，要为以不同方式实现细节留出空间。当行为*必须*具体化时（在某个点上，包必须对某些事情有明确的意见），应该能够在不实际修改代码的情况下改变该行为。尤其因为大多数情况下，用户如果不自行克隆并维护整个包，就无法修改这些代码。

这就是为什么*开闭原则*非常有用，并且在设计注定要放入可复用包的类时，应广泛且慷慨地应用它。



