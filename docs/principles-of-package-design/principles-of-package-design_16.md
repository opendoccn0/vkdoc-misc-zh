# 稳定性（Stability）

一个包的稳定性，取决于修改其代码的难易程度。这并非关乎代码是否整洁或易于重构，而是指该包相对于其他包的*责任*大小，以及它是否容易受其任意依赖项变更的影响。

正如我之前提到的，一个包依赖项的变更很可能会向上传递到该包本身。你通常需要修改自己的包，以适应其依赖项的变化。如果你的依赖项很多，那么依赖项更新后，你极可能也需要修改自己的包。如果依赖项很少，甚至没有，那么依赖项更新时，你基本不会遇到任何问题。

![一个高度依赖其他包的程序包。](img/stable-dependencies-principle----dependent-package.png)

一个高度依赖其他包的程序包。

当一个包因依赖项变更而需要频繁修改时，可以认为它高度*不稳定*（*instable*）。如果它很少受依赖项变更的影响（由于没有或只有少数依赖项），那么这个包就可以被认为是高度*稳定*（*stable*）的。

![一个不依赖其他包的程序包。](img/stable-dependencies-principle----independent-package.png)

一个不依赖其他包的程序包。

依赖关系图中还有一个需要关注的方向：*指向*某个包的方向。换句话说：有多少其他包依赖于这个给定的包？如果这个数量很大，那么修改这个包就会很困难，因为太多其他包依赖于它，这些局部修改可能会要求在*其他地方*进行大量调整。

![一个有大量其他包依赖它的责任重大的包。](img/stable-dependencies-principle----responsible-package.png)

一个有大量其他包依赖它的责任重大的包。

另一方面，如果指向该包的依赖项数量很少，甚至没有，那么该包的维护者修改起来就非常容易，因为这些修改对*其他包*的影响微乎其微。

![一个没有其他包依赖它的“不负责任”的包。](img/stable-dependencies-principle----irresponsible-package.png)

一个没有其他包依赖它的“不负责任”的包。

我们将没有其他包依赖的包称为“不负责任”的包，因为无论对它做任何修改，它都无需承担责任。换句话说，包维护者可以自由地修改任何他们想改的内容。相反，有大量依赖者的包可以称为“负责任的”，因为它的维护者不能随意修改。任何修改都应该预见到会对依赖它的包产生影响。

## 并非所有包都能高度稳定

当然，如果没有包依赖于其他包，那么也就没有包会依赖于*它*，这样它同时就是“不负责任的”和“独立的”。但这会让这种包变得毫无用处，简直就是一个代码孤岛。然而，大多数包都介于*高度独立且负责任*和*高度依赖且不负责任*之间。

更独立且更负责任的包应被视为*高度稳定*。这些包不需要因为其某个依赖项的变更而修改，但其他包严重依赖它们，所以它们自身也无法轻易修改。

![一个高度稳定的包：没有依赖项，只有依赖者。](img/stable-dependencies-principle----highly-stable-package.png)

一个高度稳定的包：没有依赖项，只有依赖者。

这些高度稳定的包通常是实现某些抽象概念的小型代码库，这些概念在许多不同的场景中都很实用。

在尺度的另一端，那些更依赖其他包但同时非常不负责任的包，应被视为*高度不稳定*。这些包很容易受其任何依赖项变更的影响，但没有其他任何包依赖它们，所以它们修改起来没有问题，因为这种修改不会产生连锁反应。

![一个高度不稳定的包：依赖项很多，没有依赖者。](img/stable-dependencies-principle----highly-unstable-package.png)

一个高度不稳定的包：依赖项很多，没有依赖者。

这些高度不稳定的包很可能包含具体实现，例如与某个特定的持久化库耦合，或者可能包含容易变更的业务规则的具体实现。那些只在特定应用程序框架上下文中有用的代码，也很有可能位于一个不稳定的包中，因为根据本章使用的定义，框架本身也是高度不稳定的。

## 不稳定的包应该只依赖更稳定的包

直觉上，一个不稳定的包依赖一个稳定的包是可以的。毕竟，稳定的包不太可能对已经不稳定的包产生负面影响。然而，反过来——一个*稳定*的包依赖一个*不稳定*的包——是不可接受的。不稳定包的易变性会对稳定包的稳定性构成威胁，实际上会使其稳定性降低。

为了防止包设计者引入“不良”依赖，*稳定依赖原则*告诉我们：

> 设计中包之间的依赖关系应指向包稳定性的方向。一个包只应该依赖于比*它*更稳定的包。

换句话说：较不稳定的包可以依赖更稳定的包。稳定的包不应依赖不稳定的包。

## 衡量稳定性

稳定性实际上是一个可量化的单位，我们可以用它来判断依赖关系图中的任何包是否满足*稳定依赖原则*。

表达稳定性的传统方法是计算包的`I`指标。首先，你需要统计包*外部*依赖于包*内部*某个类的类的数量。我们将这个值称为`C-in`。然后，你需要统计包*内部*的任何类所依赖的包*外部*的类的数量。我们称之为`C-out`。

![计算中心包的`C-in`和`C-out`。](img/stable-dependencies-principle----calculating-c-in-and-c-out.png)

计算中心包的`C-in`和`C-out`。

然后，你可以通过计算 `C-out` 除以 `C-in + C-out` 来确定该包的 `I` 指标。这意味着 `I` 将在 `0` 到 `1` 之间，其中 `1` 表示该包最大程度地不稳定，`0` 表示该包最大程度地稳定。

一个高度*稳定*的包是*负责任的*：它有许多依赖者，因此 `C-in` 是一个很大的数字。同时它又是*独立的*：它没有依赖项，所以 `C-out = 0`。这意味着 `I = 0`，因为 `C-out / (C-in + C-out) = 0`。

一个高度*不稳定*的包是高度*依赖*的：它有许多依赖项，因此 `C-out` 是一个很大的数字。但它也是*不负责任的*：没有其他包依赖它，所以 `C-in = 0`。那么 `I = 1`，因为 `C-out / (C-in + C-out) = 1`。

当然，这些都是非常极端的例子。大多数包的 `I` 既不是 `0` 也不是 `1`，而是介于两者之间。例如，上图中中心的那个包，其 `C-out` 为 `3`，`C-in` 为 `2`，因此该包的 `I` 值为 `3/(2+3) = 3/5`，即 `0.6`。


### 降低不稳定性，提升稳定性

根据*稳定依赖原则*，设计中包之间的依赖关系应“朝着包稳定性的方向”。换言之，在依赖图中每前进一步，都应导向更稳定的包。更稳定也意味着更不稳定，因此我们只允许在依赖图中向`I`值更低的包前进。

![一个所有依赖均指向稳定性方向的包示例。](img/stable-dependencies-principle----depending-in-the-direction-of-stability.png)

一个所有依赖均指向稳定性方向的包示例。

当为您的包绘制此类图表时，将`I`值较低的包放在底部，将`I`值较高的包放在顶部会很有帮助。这样每个依赖箭头都应指向下方，因为这是稳定性的方向。如果箭头指向上方，则违反了*稳定依赖原则*（我们稍后会讨论如何强制箭头重新指向正确方向）。

![一个依赖方向并非全部指向稳定性的包示例。](img/stable-dependencies-principle----depending-against-the-direction-of-stability.png)

一个依赖方向并非全部指向稳定性的包示例。

在接下来的章节中，我们将讨论一些违反*稳定依赖原则*的情况，以及如何修复它们（前提是您有能力这样做！）。

### 违规情况：您的稳定包依赖于不稳定的第三方包

在以下违反*稳定依赖原则*的示例中，我使用了 [Gaufrette 库](https://github.com/KnpLabs/Gaufrette)，它提供了一个文件系统抽象层。它允许您从本地文件系统切换到内存文件系统，甚至 Dropbox 或 Amazon 存储，而无需修改自己的代码。

下面的 `FileCopy` 类是我自己的包的一部分。其复制机制的简单实现允许您在任何两个文件系统之间复制文件。它依赖于 Gaufrette 库提供的 `Filesystem` 类。

```
use Gaufrette\Filesystem as GaufretteFilesystem

class FileCopy
{
    private $source;
    private $target;

    public function __construct(
        GaufretteFilesystem $source,
        GaufretteFilesystem $target
    ) {
        $this->source = $source;
        $this->target = $target;
    }

    public function copy($filename)
    {
        $fileContents = $this->source->get($filename);

        $this->target->write($filename, $fileContents);
    }
}
```

包含 `FileCopy` 类的包，我们暂且称之为 `filesystem-manipulation`，显式依赖于包含 `Filesystem` 类的 `knplabs/gaufrette` 包：

```
{
    "name": "filesystem-manipulation",
    "require": {
        "knplabs/gaufrette": "~0.1"
    }
}
```

目前 `FileCopy` 是该包中唯一的类。它依赖于另一个包中的一个类，导致该包的 `C-out` 为 `1`。在使用 `filesystem-manipulation` 包的项目中，有一个包使用了 `FileCopy` 类，因此 `C-in` 也是 `1`，这使得 `I` 为 `1/(1+1) = 1/2`。

![计算 `filesystem-manipulation` 的 `I` 值](img/stable-dependencies-principle----calculating-i-for-filesystem-manipulation-package.png)

计算 `filesystem-manipulation` 的 `I` 值

当我们对 `knplabs/gaufrette` 包进行相同计算时，需要统计该包外被包内类依赖的类数量，结果为 `54`。因此 `C-out = 54`。在当前项目中，只有 `FileCopy` 类依赖于 `knplabs/gaufrette` 的某个类，所以 `C-in = 1`。这导致 `I` 值相当高：`54/(54+1) = 54/55`，几乎等于 `1`。

因此，`knplabs/gaufrette` 实际上是一个非常不稳定的包，远比 `filesystem-manipulation` 包不稳定。然而，`filesystem-manipulation` 包却依赖于整个 `knplabs/gaufrette` 包。这显然违反了*稳定依赖原则*，因为我们的包并非都朝着稳定性的方向进行依赖。相反，我们的包是朝着不稳定性的方向依赖。当我们根据稳定性对包进行排序并绘制依赖箭头时，这一点更加清晰：

![`filesystem-manipulation` 包依赖于一个更不稳定的包。](img/stable-dependencies-principle----filesystem-manipulation-package-violates-sdp.png)

`filesystem-manipulation` 包依赖于一个更不稳定的包。

`knplabs/gaufrette` 之所以如此不稳定，是因为它包含了许多具体的文件系统适配器，例如 Dropbox、Amazon S3、SFTP 等。这些适配器并不会同时被所有人使用。因此，根据*共同复用原则*，它们本应放在不同的包中。

`filesystem-manipulation` 包并不需要所有这些特定的文件系统适配器，它只需要 `Filesystem` 类，该类提供了与任何特定文件系统通信的通用方法。


### 解决方案：使用依赖反转

为了修正依赖关系图，并强制箭头指向稳定的方向，我们非常希望将 `Filesystem` 类（即*实际的*文件系统抽象层）放入一个单独的包中：`knplabs/gaufrette-filesystem-abstraction`。然后，适配器类应放入其他包中，例如 `knplabs/gaufrette-amazon-adapter`、`knplabs/gaufrette-sftp-adapter` 等。接下来，我们可以将对 `knplabs/gaufrette` 的依赖更改为对 `knplabs/gaufrette-filesystem-abstraction` 的依赖，这样就可以解决问题了。

然而，我们无法这样做，因为我们并非 `knplabs/gaufrette` 的维护者。因此，我们需要求助于另一种解决方案，该方案在关于*依赖反转原则*的章节中已有描述。首先，我们不依赖于仍然位于高度不稳定的包中的 `Gaufrette\Filesystem` 类，而是在我们自己的 `filesystem-manipulation` 包中定义我们自己的 `FilesystemInterface`：

```
interface FilesystemInterface
{
    public function read($path);

    public function write($path, $contents);
}
```

然后，我们让 `FileCopy` 的构造函数接受实现了这个新 `FilesystemInterface` 的对象：

```
class FileCopy
{
    ...

    public function __construct(
        FilesystemInterface $source,
        FilesystemInterface $target
    ) {
        ...
    }

    ...
}
```

现在，我们实际上可以从 `filesystem-manipulation` 包的包定义中移除对 `knplabs/gaufrette` 的依赖了。事实上，这个包一下子变得独立了：它没有任何依赖关系。这意味着它的 `I` 值现在是 `0`，因此被认为高度稳定。

如前所述，我们仍然想使用 Gaufrette 库。因此，我们需要在 `FilesystemInterface` 和 `Gaufrette\Filesystem` 类之间搭建桥梁。我们可以通过引入一个新类 `GaufretteFilesystemAdapter` 来实现这一点。

```
use Gaufrette\Filesystem as GaufretteFilesystem;

class GaufretteFilesystemAdapter implements FilesystemInterface
{
    private $gaufretteFilesystem;

    public function __construct(
        GaufretteFilesystem $gaufretteFilesystem
    ) {
        $this->gaufretteFilesystem = $gaufretteFilesystem;
    }

    public function read($path)
    {
        return $this->gaufretteFilesystem->get($path);
    }

    public function write($path, $contents)
    {
        $this->gaufretteFilesystem->write($path, $contents);
    }
}
```

这个类通过组合的方式使用了 Gaufrette 文件系统对象，并且仍然是 `FilesystemInterface` 的合适替代品。我们将这个类放在一个新包 `gaufrette-filesystem-adapter` 中。由于该类同时需要 `FilesystemInterface` 和 `Gaufrette\Filesystem` 类，因此它依赖于 `knplabs/gaufrette` 和 `filesystem-manipulation` 两者：

```
{
    "name": "gaufrette-filesystem-adapter",
    "require": {
        "knplabs/gaufrette": "1.*",
        "filesystem-manipulation": "*"
    }
}
```

这个新 `gaufrette-filesystem-adapter` 包的 `C-out` 是 `2`，因为它使用了包外部的两个类。它的 `C-in` 是 `0`，因为没有其他包使用此包中的类。这意味着 `I = 2/(2+0) = 1`。它是高度不稳定的（即易于更改），这对于一个适配器包来说完全没问题。

让我们看看这一切对依赖关系图及其中的箭头产生了什么影响：

![每个包都朝着稳定的方向依赖。](img/stable-dependencies-principle----filesystem-manipulation-conforms-to-sdp.png)

每个包都朝着稳定的方向依赖。

这些包按照稳定性的方向排序，所有依赖箭头都指向下方，这意味着系统中的任何包都不再违反*稳定依赖原则*。

所有这些都是在不对第三方代码做任何更改的情况下完成的。我们将*依赖反转原则*应用于 `FileCopy` 类，通过让它依赖于抽象的东西而不是具体的东西。这自动使 `FileCopy` 类易于扩展：其他人可以实现他们自己的 `Filesystem` 适配器，并使其兼容，例如兼容 [`Flysystem` 文件系统抽象库](https://github.com/thephpleague/flysystem)。这也使得 `filesystem-manipulation` 更易于维护，因为 `knplabs/gaufrette` 中的更改将不再影响它。

不受外部更改的影响使得 `filesystem-manipulation` 包非常稳定：它不太可能因为其依赖关系而改变（因为它不再有任何依赖关系）。它以前的不稳定性被转移到了更具体的 `gaufrette-filesystem-adapter` 包上，该包从今以后容易受到 `knplabs/gaufrette` 中更改的影响。但是，尽管 `gaufrette-filesystem-adapter` 包中的代码很可能发生变化，但它不会对系统的其他部分构成威胁，因为没有其他包依赖于它。



### 一个包可以兼具负责任与不负责任

正如我先前快速指出的，`knplabs/gaufrette` 包存在一些设计问题。它包含了一些并非所有项目中使用该包的用户都会用到的类，因此违反了*共同复用原则*。同时，它也包含了一些无法针对同类变更进行封闭的类（实际上就是同一批类），因此违反了*共同封闭原则*。

现在，当我们从稳定性的角度审视 `knplabs/gaufrette` 包时，可以清楚地看到，将这些本不属于同一模块的类组合在一起，正是导致该包变得非常不稳定的原因。它引入了许多外部依赖，使得其他包依赖它变得不再安全。

对于那些期望高度可复用的包来说，依赖不安全并不是一个好特性。事实上，一个可靠的包应该非常安全地供他人依赖：它应该是稳定的。换句话说：它应该是独立且负责任的。

在上一节中，我们讨论了一种针对此稳定性问题的解决方案。该方案引入了接口和适配器来重新调整依赖方向。我们之所以需要诉诸此方案，是因为我们无法执行真正必要的操作：即将该包拆分为一个包含更通用可复用部分（如 `Gaufrette\Filesystem` 类和 `Gaufrette\Adapter` 接口）的包，以及一个或多个包含更具体、更具体化部分（如针对 SFTP、Dropbox 等的文件系统适配器）的包。

第一个包将没有依赖项，只有依赖方，这将使其变得独立且负责任，即非常稳定。我们可以将其命名为 `knplabs/gaufrette-filesystem-abstraction`。其他包则根据它们提供具体实现的文件系统来命名，例如 `knplabs/gaufrette-sftp-adapter`。这些包中的每一个都可以拥有特定文件系统实现所需的任意数量的依赖项。当然，它们中的每一个都会依赖于 `knplabs/gaufrette-filesystem-abstraction`，因为该包将包含每个文件系统适配器需要实现的接口。这将使那些适配器包变得有依赖且不负责任（即没有其他包依赖它们）。

![重构后的 `knplabs/gaufrette-*` 包](img/stable-dependencies-principle----gaufrette-packages-conforming-to-sdp.png)

重构后的 `knplabs/gaufrette-*` 包

妙处在于，在这样的包组合中，`knplabs/gaufrette-filesystem-abstraction` 将非常稳定，而包含 `FileCopy` 类的 `filesystem-manipulation` 包可以安全地依赖它。`filesystem-manipulation` 包本身的 `I` 值为 `1/2`，而 `knplabs/gaufrette-filesystem-abstraction` 的 `I` 值为 `0`，后者更低。所有包的依赖关系都将遵循稳定性的方向，因此*稳定依赖原则*将不会被违反。

## 结论

在我们把 `Gaufrette\Filesystem` 类和 `Gaufrette\Adapter` 接口从主包中移出，放入一个小巧且非常稳定的包之后，在其他包中使用该类或接口就变得安全多了，因为新创建的 `knplabs/gaufrette-filesystem-abstraction` 包非常稳定。

此处值得汲取的教训是：当你有能力将一个包拆分为多个具有不同稳定级别的包时，你应该这样做。你将使他人更容易在自己的项目里使用*你的*代码，而不会引入额外的不稳定性。如果你因项目非自己维护（或项目不接受拉取请求）而无法做到这一点，那么引入适配器设计模式仍然非常简单，它可以帮助你立即解决任何稳定性问题。

## 稳定抽象原则

我们现在已经到达了与包耦合相关的最后一个设计原则，这实际上意味着我们已经到达了*所有*包设计原则的终点。这个原则，即*稳定抽象原则*，与稳定性相关，就像*稳定依赖原则*一样。虽然前一个原则告诉我们要“沿着稳定性的方向依赖”，但这个原则指出，包应该沿着*抽象性*的方向依赖。




