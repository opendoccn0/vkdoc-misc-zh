# 里氏替换原则

*里氏替换原则*可以表述为：

> 派生类必须能够替换其基类。

这个原则的有趣之处在于它包含了一个人名：里斯科夫（Liskov）。这是因为该原则最初是由芭芭拉·里斯科夫（Barbara Liskov）提出的（尽管措辞有所不同）。但除此之外，这里并没有令人意外之处；也没有巨大的概念跳跃。派生类（或通常所说的“子类”）能够替换其基类（或“父类”），这似乎是合乎逻辑的。当然，实际情况远不止于此。这个原则并不仅仅是对显而易见之事的陈述。

剖析这个原则，我们认识到两个概念部分。首先，它涉及派生类和基类。其次，它涉及可替换性。

好在，我们已经从经验中知道什么是*派生类*：它是扩展了某个其他类（即*基类*）的类。根据你所使用的编程语言，基类可以是具体类、抽象类或接口。如果基类是*具体类*，它没有任何“缺失”（也称为*虚*）方法。在这种情况下，派生类（或子类）会覆盖父类中已实现的其中一个或多个方法。另一方面，如果基类是*抽象类*，则存在一个或多个*纯虚方法*，这些方法必须由派生类实现。最后，如果基类的*所有*方法都是纯虚方法（即它们只有签名而没有方法体），那么通常将这种基类称为*接口*。

```
/**
 * 一个具体类，所有方法都已实现，但可被派生类覆盖
 */
class ConcreteClass
{
    public function implementedMethod()
    {
        ...
    }
}

/**
 * 一个抽象类：某些方法需要由派生类实现
 */
abstract class AbstractClass
{
    abstract public function abstractMethod();

    public function implementedMethod()
    {

    }
}

/**
 * 一个接口：所有方法都需要由派生类实现
 */
interface AnInterface
{
    public function abstractMethod();
}
```

现在我们全面了解了基类和派生类。但派生类要具有*可替换性*是什么意思呢？似乎存在很大的讨论空间。通常来说，可替换性意味着作为子类或实现接口的类要*行为良好*。那么“行为良好”就是指行为“符合预期”或“遵守约定”。

将这两个概念结合起来，*里氏替换原则*指出，如果我们创建一个扩展了另一个类或实现了某个接口的类，那么它的行为必须符合预期。

然而，“行为符合预期”这样的措辞仍然相当模糊。这就是为什么指出*里氏替换原则*的违反情况可能相当困难。在开发人员之间，对于某件事是否算违反该原则甚至可能存在分歧。有时这关乎个人品味。有时这取决于编程语言本身以及它为面向对象编程提供的构造。

尽管如此，我们仍可以指出一些常见的错误实践，这些实践会导致类无法很好地替换其父类，或无法很好地实现接口。因此，尽管该原则本身是以肯定方式陈述的，但接下来我们将讨论一些反复出现的违反该原则的情况。这将让你了解，作为类或接口的替代品，*行为恶劣*意味着什么。这也会间接帮助你形成关于如何作为派生类*行为良好*的想法。

## 违反情况：派生类未实现所有方法

当一个类没有为其父类（或为此目的实现的接口）的所有方法提供适当的实现时，就明显违反了*里氏替换原则*。替代品未能完成其应做的所有事情，属于不良行为。以这个 `FileInterface` 为例：

```
interface FileInterface
{
    public function rename($name);

public function changeOwner($user, $group);
}
```

很明显，文件总有文件名和所有者，并且两者都可以更改。但你可能也会想到，对于某些文件，更改所有者可能根本无法实现。例如，使用 Dropbox 等云存储提供商存储的文件。如果我们为 `FileInterface` 创建一个 Dropbox 实现，就必须阻止用户尝试更改文件的所有者，因为这对 Dropbox 文件来说根本行不通：

```
class DropboxFile implements FileInterface
{
    public function rename($name)
    {
        ...
    }

public function changeOwner($user, $group)
    {
        throw new BadMethodCallException(
            'Dropbox 文件未实现此功能'
        );
    }
}
```

像这样抛出异常应被视为替代品的不良行为：当有人调用 `DropboxFile` 的 `changeOwner()` 方法时，他们的整个应用程序可能会在没有预警的情况下崩溃。

尽管如此，当用户使用的类是 `DropboxFile` 时，我们并不希望他们调用 `FileInterface::changeOwner()`。所以也许我们可以要求用户使用这样简单的条件检查来避免调用：

```
if (!($file instanceof DropboxFile)) {
    $file->changeOwner(...);
}
```

这将防止 `changeOwner()` 内部抛出令人讨厌的异常。不幸的是，这不是一个可行的解决方案。这些代码很可能会在用户的整个代码库中重复出现，迅速成为他们的维护负担。

除了抛异常，我们或许可以对无法更改 `DropboxFile` 所有者这一事实保持沉默。实现这个简单方案可能非常诱人：

```
class DropboxFile implements FileInterface
{
    ...

public function changeOwner($user, $group)
    {
        // 嘘... 这个功能不支持，但谁需要知道呢？
    }
}
```

不幸的是，我们不能这样做：更改文件的所有者是一个*重要操作*。毕竟这关系到安全。系统的其他部分可能依赖 `DropboxFile::changeOwner()` 来*真正*更改文件的所有者，例如，使前所有者无法访问该文件。如果由于某种原因，对于给定类型的文件这不可能实现，那么应该通过其约定来明确说明。换句话说：它的接口不应提供那些让用户*误以为*此操作可行的功能。

最佳解决方案是拆分接口（另请参阅*接口隔离原则*）。

```
interface FileInterface
{
    public function rename($name);
}

interface FileWithOwnerInterface extends FileInterface
{
    public function changeOwner($user, $group);
}
```

这些接口共同构成了文件类型的层次结构。有由 `FileInterface` 定义的通用文件类型（仅提供重命名文件的方法）。然后是文件的一个子类型，其所有者可以更改。定义了这些接口后，`DropboxFile` 类将只实现通用的 `FileInterface`：

```
class DropboxFile implements FileInterface
{
    public function rename($name)
    {
        ...
    }
}
```

而任何其他支持更改所有权的文件类型，例如 `LocalFile`，则实现 `FileWithOwnerInterface`：

```
class LocalFile implements FileWithOwnerInterface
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

![新的文件类层次结构](img/liskov-substitution-principle----file-class-hierarchy.png)



