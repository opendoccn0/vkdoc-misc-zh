# 第九章 使用 Perl 解析 XML

你有一些 XML 格式的数据。这些数据可能来自 SOAP Web 服务，可能来自 RSS 源，也可能来自其他来源。现在你想要读取 XML 并从中提取数据。正如 Perl 的一贯主题，你有多种方法来完成这项任务。

使用 Perl 解析 XML 有着悠久的历史。早期的模块有些古怪，而另一些则不完备。

使用 Perl 解析简单的 XML，嗯，很简单。使用 Perl 解析复杂的 XML 可能相当困难。要记住的重要一点是，XML 只是表示数据的一种方式。那些数据恰好存在于一个 XML 文档中。你编写来解析 XML 的程序首先需要读取 XML，然后像处理任何其他数据输入一样使用结果。

本章将研究使用 Perl 解析 XML。它首先回顾主要的解析方法，然后描述如何使用两个模块：`XML::Simple`和`XML::SAX`。最后，它检查基于树的解析。

## XML 解析方法

回想一下，用 Perl 做同一件事总是有多种方法。XML 解析也不例外。而且，当然，并没有规定说你必须使用 XML 解析器。完全可以自己编写 XML 解析器，就像可以自己编写 Perl 中的任何模块一样，而不是使用已经存在的模块。

主要存在两种解析 XML 文档的方法：

*   **流解析**：基于流的解析器在 XML 被读入解析器时对其进行处理。当遇到新的元素（称为**标记**）时，它们被解析器处理，并通过“事件”过程发送到你的程序中。这意味着程序必须在基于流的解析器遇到每条数据时对其进行处理。基于流的解析器的内存需求低于其基于树的对应物，仅仅是因为它们不存储任何数据；相反，它们一发现数据就将其发送到程序的其余部分。当然，与基于树的解析器相比，较低的内存需求是以复杂性为代价获得的。
*   **树解析**：基于树的解析器将整个 XML 结构加载到内存中供后续处理。这意味着整个文档在你的程序需要处理它之前就已经被解析完毕。反过来，这导致程序比基于流的解析更简单。额外的简单性是以更高的内存需求为代价的。自然，在解析小文档的现代计算机上，所需的内存将是最小的。

所有 XML 解析器的核心都是流解析器。只不过有些解析器自动为你在此基础上构建了一个树结构。`XML::Parser`是 Perl 中一个早期（但仍然有用）的流解析器示例。`XML::SAX`，即 XML 简单 API（Simple API for XML），是另一个基于流的实现，将在本章后面介绍。

## XML 解析注意事项

以下是使用 Perl 处理 XML 时的一些重要的一般性提醒和注意事项：

*   当你构建一个程序来解析 XML 时，它实际上只针对那个 XML 而存在。这意味着用于解析 XML 的程序将不可避免地大多是“一次性”代码。
*   有许多 Perl 模块用于解析 XML 和辅助 XML 工作。无论你使用哪个模块，都期望用作输入的 XML 是**格式良好**的。当输入格式不良的 XML 时，XML 解析模块可能会产生奇怪的结果——如果它们能产生任何结果的话。
*   并非所有 XML 模块都能处理 XML 的所有方面，如命名空间、实体和声明，或者充其量，它们处理这些对象的方式并不都相同。确保输出是正确的，而不仅仅是看起来正确，这一点很重要。如果模块使用不当，XML 输入的一个微小而微妙的变化就可能破坏程序。
*   间距和字符编码是解析 XML 时需要考虑的重要因素。空白字符或不熟悉或意外的字符编码可能导致意外结果。

## 使用 XML::Simple 解析 XML

`XML::Simple`是一个基于树的 XML 解析器的例子，它使用起来比其他 XML 解析器……更简单。`XML::Simple`只有两个子程序：`XMLin()`和`XMLout()`。`XMLin()`用于将 XML 结构读入内存中的哈希表。这个 XML 的来源通常是一个字符串或文件。`XMLin()`子程序返回一个对哈希表的引用。`XMLout()`在接收到包含编码文档的哈希表引用时创建 XML。

考虑这段 XML：

```xml
<?xml version="1.0"?>
<customer-data>
    <customer>
        <first_name>Frank</first_name>
        <last_name>Sanbeans</last_name>
        <dob>3/10</dob>
        <email>frank@example.com</email>
    </customer>
    <customer>
        <first_name>Sandy</first_name>
        <last_name>Sanbeans</last_name>
        <dob>4/15</dob>
        <email>sandy@example.com</email>
    </customer>
</customer-data>
```

这个 XML 被保存在一个名为`example1.xml`的文件中。解析这个 XML 结构的代码如下：

```perl
#!/usr/bin/perl
use strict;
use XML::Simple;

my $xml = XMLin('./example1.xml', forcearray => 1);

foreach my $customer (@{$xml->{customer}}) {
    print "Name: $customer->{first_name}->[0] ";
    print "$customer->{last_name}->[0]\n";
    print "Birthday: $customer->{dob}->[0]\n";
    print "E-mail Address: $customer->{email}->[0]\n";
}
```

代码以熟悉的`use strict`编译指示开始，然后将`XML::Simple`导入命名空间：

```perl
use XML::Simple;
```

使用文件名并设置`forcearray`选项来调用`XMLin()`子程序。`XMLin()`子程序返回一个数组引用，这正是`forcearray => 1`选项的作用：

```perl
my $xml = XMLin('./example1.xml', forcearray => 1);
```

接下来，数组引用被解引用为其组成部分。在示例 XML 中，每个元素在底层被分解为一个`customer`元素，其下有许多其他元素。在`foreach`循环中依次调用并打印这些元素：

```perl
foreach my $customer (@{$xml->{customer}}) {
    print "Name: $customer->{first_name}->[0] ";
    print "$customer->{last_name}->[0]\n";
    print "Birthday: $customer->{dob}->[0]\n";
    print "E-mail Address: $customer->{email}->[0]\n";
}
```

这个程序非常简单，除了打印文件中两个客户列出的每个元素之外，什么也不做。显然，你可以扩展此程序以在`foreach`循环内执行其他功能。输出如下所示：

```
Name: Frank Sanbeans
Birthday: 3/10
E-mail Address: frank@example.com
Name: Sandy Sanbeans
Birthday: 4/15
E-mail Address: sandy@example.com
```

显示的代码使用了`forcearray`选项，但实际上并非必需。此示例中解析的 XML 仅包含单一值——每个客户记录只有一个出生日期、电子邮件地址等的值。解析这个特定 XML 的另一种方法如下所示：

```perl
#!/usr/bin/perl
use strict;
use XML::Simple;

my $xml = XMLin('./example1.xml');

foreach my $customer (@{$xml->{customer}}) {
    print "Name: $customer->{first_name} $customer->{last_name}\n";
    print "Birthday: $customer->{dob}\n";
    print "E-mail Address: $customer->{email}\n";
}
```

这段代码与前面显示的代码之间的区别很微妙。此示例中缺少了对数组第一个元素`->[0]`的引用。当解析具有多值元素的 XML 时，使用`forcearray`访问这些元素会容易得多，正如你将在稍后的“`XML::Simple`选项”一节中看到的那样。

### Data::Dumper

使用`XML::Simple`解析 XML 文件的另一个更简单（尽管可以说用处不大）的方法是使用`Data::Dumper`。你可以使用`Data::Dumper`模块快速打印出正在被`XMLin()`子程序读取和处理的 XML。这有助于调试以及其他情况，例如处理数据库时。与其使用前面示例中的`foreach`循环，不如使用`Data::Dumper`来打印 XML 的内容，如下例所示：

```perl
#!/usr/bin/perl
use strict;
use XML::Simple;
use Data::Dumper;

my $xml = XMLin('./example1.xml', forcearray => 1);
print Dumper($xml);
```

将前面示例的输出与此`Data::Dumper`版本程序的输出进行比较：

```
$VAR1 = {
    'customer' => [
        {
            'email' => [
                'frank@example.com'
            ],
            'dob' => [
                '3/10'
            ],
            'last_name' => [
                'Sanbeans'
            ],
            'first_name' => [
                'Frank'
            ]
        },
        {
            'email' => [
                'sandy@example.com'
            ],
            'dob' => [
                '4/15'
            ],
            'last_name' => [
                'Sanbeans'
            ],
            'first_name' => [
                'Sandy'
            ]
        }
    ]
};
```

请注意，在`Data::Dumper`版本中，每个元素都被放置到其自己的数组中。这是启用`forcearray`选项的结果。将那个输出与禁用了`forcearray`的`XMLin()`调用进行对比：

```
$VAR1 = {
    'customer' => [
        {
            'email' => 'frank@example.com',
            'dob' => '3/10',
            'last_name' => 'Sanbeans',
            'first_name' => 'Frank'
        },
        {
            'email' => 'sandy@example.com',
            'dob' => '4/15',
            'last_name' => 'Sanbeans',
            'first_name' => 'Sandy'
        }
    ]
};
```

## XML::Simple 选项

一些`XML::Simple`选项比其他选项更重要。本节讨论了两种常用的`XML::Simple`选项：`forcearray`和`KeyAttr`。有关所有`XML::Simple`选项的完整列表和解释，请参阅`perldoc XML::Simple`。

### Forcearray

你已经在一个示例中看到过`forcearray`选项，但那个示例实际上并不需要启用`forcearray`。考虑这个 XML：

```xml
<?xml version="1.0"?>
<customer-data>
    <customer>
        <first_name>Frank</first_name>
        <last_name>Sanbeans</last_name>
        <dob>3/10</dob>
        <email>frank@example.com</email>
        <vehicle>Volvo S60</vehicle>
        <vehicle>Honda Accord</vehicle>
    </customer>
    <customer>
        <first_name>Sandy</first_name>
        <last_name>Sanbeans</last_name>
        <dob>4/15</dob>
        <email>sandy@example.com</email>
        <vehicle>McLaren MP4-20</vehicle>
        <vehicle>Chevrolet S-10</vehicle>
    </customer>
</customer-data>
```

以下是解析此 XML 的代码。注意它与本章中第一个示例的相似之处。

```perl
#!/usr/bin/perl
use strict;
use XML::Simple;

my $xml = XMLin('./xml_example2', forcearray => 1);

foreach my $customer (@{$xml->{customer}}) {
    print "Name: $customer->{first_name}->[0] ";
    print "$customer->{last_name}->[0]\n";
    print "Birthday: $customer->{dob}->[0]\n";
    print "E-mail Address: $customer->{email}->[0]\n";
    print "Vehicle(s): @{$customer->{vehicle}}\n";
}
```

代码使用启用了`forcearray`选项的方式读取 XML。然后通过解引用的数组索引访问每个值。唯一的例外是可能具有多个值的`<vehicle>`元素。`<vehicle>`元素通过使用对该特定元素的数组引用来打印。

由于此 XML 数据结构中的五个元素中有四个只能有一个值，你可能希望指定哪些元素应该进入数组，而不是将所有元素都放到数组中。`forcearray`选项不仅可以接受`1`表示启用，`0`表示禁用，还可以接受一个逗号分隔的元素列表，这些元素应该被放入数组。继续前面的示例，仅对`<vehicle>`元素使用`forcearray`如下所示：

```perl
#!/usr/bin/perl
use strict;
use XML::Simple;

my $xml = XMLin('./xml_example2', forcearray => ['vehicle']);

foreach my $customer (@{$xml->{customer}}) {
    print "Name: $customer->{first_name} ";
    print "$customer->{last_name}\n";
    print "Birthday: $customer->{dob}\n";
    print "E-mail Address: $customer->{email}\n";
    print "Vehicle(s): @{$customer->{vehicle}}\n";
}
```

注意，在这个例子中，原始四个元素的数组索引`->[0]`现在消失了，因为它们不再被`XML::Simple`放入数组。

##### KeyAttr

`KeyAttr`选项用于控制元素如何被整合到数组和哈希表中。回想一下之前的示例，该示例显示了使用`Data::Dumper`显示的 XML 结构。将键属性更改为`<email>`元素会显示以下输出：

```
$VAR1 = {
    'customer' => {
        'frank@example.com' => {
            'dob' => '3/10',
            'first_name' => 'Frank',
            'last_name' => 'Sanbeans'
        },
        'sandy@example.com' => {
            'dob' => '4/15',
            'first_name' => 'Sandy',
            'last_name' => 'Sanbeans'
        }
    }
};
```

产生此输出的代码与之前的`Data::Dumper`示例类似。注意在调用`XMLin()`子程序时对`KeyAttr`选项的使用。

```perl
#!/usr/bin/perl
use strict;
use XML::Simple;
use Data::Dumper;

my $xml = XMLin('./example1.xml', forcearray => ['vehicle'], KeyAttr => ['email']);
print Dumper($xml);
```

> **注意** 浏览一下`XML::Simple`的`perldoc`文档。该模块的文档非常好，实际上有助于将选项分类，如“重要的”、“方便的”、“高级的”等。

#### 使用 XML::SAX 解析 XML

`XML::SAX`是一个基于流的解析器。当`XML::SAX`解析 XML 时，遇到的每个新元素都会向解析器发出一个事件信号。`XML::SAX`将该事件的处理交给适当的方法。你有责任为`XML::SAX`传递的事件编写处理程序。

例如，`XML::SAX`会碰到一个 XML 标签的开始。当它这样做时，它会将信息通过事件流传递给解析器。这个解析器实现了许多处理程序来处理那个事件。来自事件的数据通常被放置在哈希表中，但这取决于事件的类型。

已经有为`XML::SAX`编写的解析器。两个这样的处理程序是`XML::LibXML::SAX::Parser`和`XML::SAX::PurePerl`。`XML::LibXML::SAX::Parser`需要`libxml2`库，并且是用 C 语言编写的。正如你可能从名字中猜到的那样，`XML::SAX::PurePerl`完全是用 Perl 编写的。这两个处理程序以及其他一些用于`XML::SAX`的处理程序可能已经安装在你的系统上。在实践中，你会发现你通常会自己编写解析器。

这个程序列出你系统上可用的解析器：

```perl
#!/usr/bin/perl
use XML::SAX;
use strict;

my @parsers = @{XML::SAX->parsers()};
foreach my $parser (@parsers) {
    print "--> ", $parser->{Name}, "\n";
}
```

在我的 Debian（Sarge）系统上，输出如下：

```
--> XML::SAX::PurePerl
--> XML::LibXML::SAX::Parser
--> XML::LibXML::SAX
--> XML::SAX::Expat
```

解析器通过`XML::SAX::ParserFactory`接口来选择。然而，在实践中，程序员经常让`XML::SAX`来决定使用哪个解析器，默认由解析器安装的顺序决定。

尽管这听起来很明显，但解析器实现了用于解析 XML 的函数。解析器方法包括`parse_uri()`、`parse_file()`等。认识到从`XML::SAX`的角度来看，解析器和处理程序之间的区别是很重要的。**解析器**通常是一个以 Perl 模块形式存在的软件，它与`XML::SAX`一起安装，或者可以从 CPAN 安装。另一方面，**处理程序**是你作为 XML 解析编程任务的一部分编写的软件。解析器由`XML::SAX::ParserFactory`创建或实例化，并传递一个参数告诉它将使用哪个处理程序。然后，处理程序实现解析器传递给它的各种事件的接口。请注意，除了要使用的处理程序名称外，还可以向解析器传递许多其他参数。

##### XML::SAX 解析器方法

如前所述，解析器实现了多种解析 XML 的方法。对于大多数方法，你需要将 XML 作为参数传递，以及其他解析选项。解析器方法如下：

*   `parse([options])`：这是一个通用方法，可以接受可选的选项，格式可以是列表、`name => value`对或哈希表。
*   `parse_uri(uri [, options])`：这是一个常用方法，用于解析由 URI 指定的 XML。
*   `parse_file(filestream [, options])`：此方法解析一个文件流，例如一个文件句柄。不要将此方法与接受纯文件（而非流）作为参数混淆。
*   `parse_string(string [, options])`：此方法解析传递给它的字符串中包含的 XML。

##### SAX2 处理程序接口

你创建的处理程序需要实现代码来处理解析器传入的事件。`XML::SAX`提供对事件的访问，以确保符合 SAX2 规范。`XML::SAX`及相关解析器也能处理命名空间。

逻辑上，`XML::SAX`的事件和处理程序可以分组为几类。许多更常见的处理程序属于**内容处理程序**类别。内容处理程序处理文档的实际内容，因此内容处理程序将是你花费大量时间编码的地方。另一个重要的处理程序类别是**错误处理程序**，它使你能够创建自定义的错误处理代码。其他处理程序包括处理 CDATA 段、注释、DTD 和实体的**词法处理程序**。

以下各节将介绍一些内容事件处理程序。

###### 内容事件处理程序

在处理 XML 内容时会遇到的一些事件处理程序如下：

*   `start_document(document)`：`start_document()`方法使用一个空的`document`参数发送。
*   `end_document(document)`：`end_document()`方法可以在 XML 输入结束或发生错误时调用。无论此方法返回什么——无论是错误条件还是正常条件——都将被`parse()`方法用作返回值。
*   `start_element(element)`：当发现新的起始标签时，调用`start_element()`方法。该方法传递一个哈希参数`element`，包含以下内容：
    *   `Name`：元素的名称，包括任何命名空间前缀。
    *   `Attributes`：包含一个属性哈希表（如果有的话）。注意不要将属性与其他 XML 数据混淆。属性本身就是一个哈希表。`attributes`哈希表包含`Name`（全名，包括前缀）、`Value`（属性的值，已修剪以去除空格）、`NamespaceURI`（命名空间的 URI）、`Prefix`（全名中本地部分之前的部分）和`LocalName`（全名中本地的部分）。
    *   `NamespaceURI`：元素的命名空间。
    *   `Prefix`：名称的前缀。
    *   `LocalName`：全名中本地的部分。
*   `end_element(element)`：当发现新的结束标签时，调用`end_element()`方法。该方法传递一个哈希参数`element`，包含以下内容：
    *   `Name`：元素的名称，包括任何命名空间前缀。
    *   `NamespaceURI`：命名空间的 URI。
    *   `Prefix`：全名中本地部分之前的部分。
    *   `LocalName`：全名中本地的部分。
*   `characters(data)`：`characters()`方法用于 XML 中的任何字符数据（纯文本）。此方法最常用于获取 XML 中包含的实际值，但不能保证仅为这些值调用此方法。换句话说，它可能为 XML 中遇到的任何其他字符数据而被调用。`data`参数是一个包含字符串的哈希表。

其他内容处理程序包括`processing_instruction`、`skipped_entity`、`ignorable_whitespace`和`set_document_locator`等。有关这些以及你可能想要编码到处理程序中的其他内容事件处理程序的更多信息，请参阅`XML::SAX`的`perldoc`文档。

###### 错误事件处理程序

存在三个错误事件处理程序：

*   `warning()`：警告是一种不会停止解析器但值得注意的错误。你可以选择不实现此处理程序；在这种情况下，解析器将简单地忽略该警告。
*   `error()`：错误是一个严重的事件，但解析器会继续。无效的 XML 文档就是一个错误的例子。
*   `fatal_error()`：最严重的错误事件，顾名思义，这种类型的事件可能导致 XML 处理停止，尽管解析器可以选择继续。

每个处理程序接受一个参数：异常。

##### 一个基本的解析器和处理程序

现在你已经了解了使用`XML::SAX`解析 XML 的理论，以及一些需要由你的处理程序实现的更重要的事件，是时候开始编写你的第一个解析器了。本节将向你展示如何通过创建你自己的处理程序来处理一些内容事件，从而使用`XML::SAX`编写一个解析例程。

首先，回想一下本章前面的 XML。这个 XML 将贯穿本节使用：

```xml
<?xml version="1.0"?>
<customer-data>
    <customer>
        <first_name>Frank</first_name>
        <last_name>Sanbeans</last_name>
        <dob>3/10</dob>
        <email>frank@example.com</email>
        <vehicle>Volvo S60</vehicle>
        <vehicle>Honda Accord</vehicle>
    </customer>
    <customer>
        <first_name>Sandy</first_name>
        <last_name>Sanbeans</last_name>
        <dob>4/15</dob>
        <email>sandy@example.com</email>
        <vehicle>McLaren MP4-20</vehicle>
        <vehicle>Chevrolet S-10</vehicle>
    </customer>
</customer-data>
```

使用`XML::SAX`解析涉及两个元素：解析器（或主程序代码）和处理程序代码。第一个任务是创建主程序代码，它将`XML::SAX`导入命名空间并设置解析器，以及执行可能希望程序在 XML 特定项之外执行的任何其他功能。然后你编写处理程序代码，这将在很大程度上特定于正在解析的 XML。

###### 编写主程序

你使用`use`编译指示将`XML::SAX`导入命名空间。然而，也需要一个额外的`use`编译指示来导入你尚未编码的处理程序包。

```perl
use XML::SAX;
use MyHandler;
use strict;
```

由于这个处理程序包是你将要创建的，你可以随意命名它（当然，假设使用一个有效的名称）。现在不要担心处理程序包的细节；你很快就会编写它。

接下来，创建一个解析器对象，并传递给它一个对你将要创建的处理程序的引用：

```perl
my $parser = XML::SAX::ParserFactory->parser( Handler => MyHandler->new );
```

接下来调用其中一个解析器方法。对于此示例，假设 XML 存储在名为`example1.xml`的文件中，位于当前目录：

```perl
$parser->parse_uri("example1.xml");
```

这就是主程序代码的全部内容。将主程序保存为`xml-custom.pl`，并使其可执行（`chmod 700 xml-custom.pl`）。

这段代码相当简单。代码的关键在于处理程序包`MyHandler`，你将把它创建为一个单独的文件。由于处理程序包尚不存在，此程序如果现在尝试执行，将产生错误。

###### 创建处理程序包

主程序编写完成后，解析器将被调用，并尝试将事件传递给指定的处理程序。创建一个单独的文件`MyHandler.pm`来保存自定义处理程序的代码。处理程序包的编码如清单 9-1 所示。

**清单 9-1. 用于解析 XML 的处理程序**

```perl
package MyHandler;
use base qw(XML::SAX::Base);

sub start_document {
    my $self = shift;
    my $document = shift;
}

sub start_element {
    my $self = shift;
    my $element = shift;
    print $element->{LocalName}, " = ";
}

sub characters {
    my $self = shift;
    my $char = shift;
    print $char->{Data};
}

1;
```

代码中的第一个任务是将其声明为一个包：

```perl
package MySAXHandler;
```

然后，`XML::SAX::Base`的方法被导入到命名空间中。这使得处理程序包能够利用`XML::SAX`框架：

```perl
use base qw(XML::SAX::Base);
```

接下来是三个子程序：`start_document()`、`start_element()`和`characters()`。解析器在处理 XML 输入时会调用其中的每一个。在此应用程序中，`start_document()`例程主要是一个占位符。

对于解析 XML 数据来说，`start_element()`很重要。然而，在这个简单的例子中，它除了打印每个 XML 元素的名称（如`customer-data`、`customer`、`first_name`、`last_name`等），后跟一个等号外，不做其他事情。

`characters()`是实际 XML 数据作为输出被打印的地方。

###### 运行解析器

你已经创建了主程序和自定义处理程序包。现在可以运行`xml-custom.pl`程序来解析 XML。它应该产生以下输出：

```
customer-data =
customer =
first_name = Frank
last_name = Sanbeans
dob = 3/10
email = frank@example.com
customer =
first_name = Sandy
last_name = Sanbeans
dob = 4/15
email = sandy@example.com
```

解析 XML 时的一个常见错误是 XML 格式不正确。通过利用`Data::Dumper`包快速打印 XML，确保 XML 是格式良好的。此外，确保为你创建的处理程序包使用正确的名称。例如，导入名称错误的处理程序包或在主程序或处理程序代码内部错误地调用它，都会导致错误。

# 包含属性

属性在 XML 领域中很重要。它们作为`start_element()`子程序的一部分进行解析，并且它们的用法乍一看可能不那么明显。这是因为，你会记得，属性在元素的哈希表内作为哈希表发送。

这是之前的示例 XML，这次包含了属性以指示`email`元素是必填字段：

```xml
<?xml version="1.0"?>
<customer-data>
    <customer required="email">
        <first_name>Frank</first_name>
        <last_name>Sanbeans</last_name>
        <dob>3/10</dob>
        <email>frank@example.com</email>
        <vehicle>Volvo S60</vehicle>
        <vehicle>Honda Accord</vehicle>
    </customer>
    <customer required="email">
        <first_name>Sandy</first_name>
        <last_name>Sanbeans</last_name>
        <dob>4/15</dob>
        <email>sandy@example.com</email>
        <vehicle>McLaren MP4-20</vehicle>
        <vehicle>Chevrolet S-10</vehicle>
    </customer>
</customer-data>
```

为简洁起见，假设处理程序包`MyHandler`的代码与之前相同，只是`start_element()`子程序现在看起来像这样：

```perl
sub start_element {
    my $self = shift;
    my $element = shift;
    foreach my $key (keys %{ $element->{Attributes} }) {
        my $attrib = $element->{Attributes}->{$key};
        print $attrib->{Name}, " = ", $attrib->{Value}, "\n";
    }
    print $element->{LocalName}, " = ";
}
```

同样，`MyHandler.pm`（清单 9-1）的其余代码与前面的示例完全相同。现在有一个`foreach`循环来遍历属性哈希表的键，然后打印它们。输出如下所示。注意添加的`required = email`行：

```
customer-data =
required = email
customer =
first_name = Frank
last_name = Sanbeans
dob = 3/10
email = frank@example.com
vehicle = Volvo S60
vehicle = Honda Accord
customer =
required = email
first_name = Sandy
last_name = Sanbeans
dob = 4/15
email = sandy@example.com
vehicle = McLaren MP4-20
vehicle = Chevrolet S-10
```

## 此文件最初编写于 `/home/suehring/.ttreerc`

关于此配置文件内容的更多信息，请参见`perldoc ttree`和`ttree -h`。

使用`ttree`最灵活的方式是为配置文件创建一个单独的目录，并直接使用`.ttreerc`告诉`ttree`该目录的位置。

```
cfg = /path/to/ttree/config/directory
```

打印当前正在进行的操作摘要  
`verbose`

递归进入任何子目录并处理文件  
`recurse`

非模板且应被忽略的文件的正则表达式  
`ignore = \b(CVS|RCS)\b`  
`ignore = ^#`

同理，应被复制而非处理的文件。  
`copy = \.png$`  
`copy = \.gif$`

默认情况下，所有未被忽略或复制的文件都会被接受；如果你希望进一步筛选，可以添加`accept`行。例如：

```
accept = \.html$
accept = \.tt2$
```

用于重写文件后缀的选项（htm => html, tt2 => html）

```
suffix htm=html
suffix tt2=html
```

用于定义模板之间依赖关系的选项

```
depend *=header,footer,menu
depend index.html=mainpage,sidebar
depend menu=menuitem,menubar
```

以下选项通常与特定项目相关，因此你可能更希望将它们放在由`cfg`选项指定的目录中的单独配置文件里，然后使用`-f`参数调用`ttree`，以告知它你要使用哪个配置。

不过，你也可以在`.ttreerc`中添加默认的`src`、`dest`或`lib`选项。`src`和`dest`选项可以在另一个配置文件中重新定义，但请注意`lib`选项会累积，因此在`.ttreerc`中定义的任何`lib`选项都会在每次运行`ttree`时生效。

```
src = /path/to/your/source/page/templates
dest = /path/to/your/html/output/directory
lib = /first/path/to/your/library/templates
# lib = /second/path/to/your/library/templates
```

此运行控制文件中的条目也会用于配置文件中。因此，如果你只维护一个站点，可以保持`.ttreerc`文件不变。但如果你使用 Template Toolkit 维护多个站点，则可能需要创建一个最小的`.ttreerc`文件，并基于每个项目调用单独的`ttree`配置文件。你应该这样做，因为每个`ttree`配置文件都包含要忽略的文件、查找模板文件的目录、输出文件的放置位置等信息。在命令行中为`ttree`指定要使用的配置文件的方式如下：`ttree -f /path/to/project-ttree.cfg`。

## 快速了解 ttree 选项

使用`ttree`创建和管理网站时，通常会用到某些指令和选项。其中一些选项位于前面显示的默认`.ttreerc`文件中。本节简要介绍其中几个选项，后续章节会详细讨论。由于`ttree`对目录内的模板进行操作，因此你需要告诉它在哪里可以找到源模板文件。与此相关，你还需要告诉`ttree`将目标文件或输出文件放在哪里。`-s`和`-d`命令行选项分别指定源目录和目标目录：`ttree -s sourcedir -d destdir`

页眉和页脚是许多网站页面顶部和底部的常见文本。页眉可能包含通用菜单或导航组件，而页脚可能包含版权声明和联系信息。这些文本无需包含在每个要由`ttree`处理的文件中，而是可以使用`pre_process`和`post_process`选项来包含：`ttree -s sourcedir -d destdir --pre_process=headerfile --post-process=footerfile`

在处理带有页眉和页脚的模板时，预处理（`pre_processed`）的页眉经常需要使用变量。例如，网页页眉模板通常需要定义一个标题以放入`<title></title>`标记中。为在每个页面上定义这些变量，开发人员经常在单个模板文件中使用`META`指令来定义一个变量，该变量对所有正在处理的页面（甚至是预处理的页面）都是可访问的。`META`指令将在本章后面的`ttree`完整示例中展示。目前，你只需要知道，如果你使用通用的页眉和页脚，并且需要在预处理的页眉中使用变量，你需要使用`META`来定义它：`[% META variable = "Value" %]`

## 模板模块和 Apache::Template

除了 Template Toolkit 自带的`tpage`和`ttree`命令外，你还可以在 Perl 程序中通过使用熟悉的`use`编译指示将 Template Toolkit 作为模块导入其命名空间来使用它：`use Template;`

你可以将 Template Toolkit 与`Apache::Template`模块一起使用，在启用了`mod_perl`的 Apache 服务器上实时处理模板并通过 Apache 服务器提供它们。`Apache::Template`可从你喜欢的 CPAN 镜像获取。本章将不进一步介绍在 Perl 程序中使用`Apache::Template`和`Template`模块。

## Template Toolkit 语法

Template Toolkit 是一个功能强大且成熟的模板处理包。这种强大和成熟在其语法中尤为明显，语法包括变量、指令、过滤器以及处理语言的其他属性的使用。在本节中，你将了解 Template Toolkit 中的一些主要语法项。

> **注意：** 通过 Template Toolkit 处理模板时，标签（`[%`和`%]`）内的项目将由 Toolkit 作为指令的一部分进行处理。其他文本将完全不被处理。你可以通过截断选项`PRE_CHOMP`和`POST_CHOMP`以及`INTERPOLATE`选项来更改此行为。`INTERPOLATE`很有意思，因为它会导致标签外部的文本被处理，以查找带有`$`前缀的变量。

### 截断（Chomping）

Template Toolkit 的一个副作用是会忽略空白——即使是模板指令块产生的额外空白。这对于 HTML 处理来说通常没问题，但有时可能会给网页设计师带来麻烦。例如，考虑以下代码：

```
Welcome,
[% month = october %]
Thank you for visiting.
```

这将在处理时保留额外的换行符，输出如下：

```
Welcome,

Thank you for visiting.
```

Template Toolkit 允许你通过在指令中使用`-`标志或`PRE_CHOMP`和`POST_CHOMP`选项来控制空白的“截断”。紧跟在开始标签之后的`-`会导致指令之前的换行和空白被删除。直接位于结束标签之前的`-`会导致指令之后的换行和空白被删除。考虑这个例子：

```
Welcome,
[%- month = october %]
Thank you for visiting.
```

使用紧跟在开始标签之后的`-`，处理过程看起来像这样：

```
Welcome,[%- month = october %]
Thank you for visiting.
```

这进而会产生如下输出：

```
Welcome,
Thank you for visiting.
```

另一方面，当你将`-`直接放在结束标签之前时，如下所示：

```
Welcome,
[% month = october -%]
Thank you for visiting.
```

处理过程看起来像这样：

```
Welcome,
[% month = october -%]Thank you for visiting.
```

输出如下所示：

```
Welcome,
Thank you for visiting.
```

`PRE_CHOMP`和`POST_CHOMP`配置指令在存储于配置文件中时，可以在文件或目录级别控制此行为。当设置为`1`时，这些指令的行为如上例所示。当设置为`2`时，换行和空白会被折叠成一个空格，而不是完全删除。`+`可以有效地切换截断行为，它用于单个指令中，以单独控制该指令的截断。换句话说，如果你在配置文件中同时启用了`PRE_CHOMP`和`POST_CHOMP`，但想要对某个特定标签禁用它们，你可以使用以下语法：

```
Welcome,
[%+ month=october +%]
Thank you for visiting.
```

还有其他截断行为可用。你可以在`Template::Manual::Config`的`perldoc`中找到更多关于截断的信息。

### 插值（Interpolation）

使用`INTERPOLATE`选项会导致模板的纯文本中以`$`表示的变量被插值处理。当 Template Toolkit 无法识别变量名称时，必须使用花括号。例如，这段代码不需要花括号：

```
Welcome,
It is now $month
```

然而，这段代码需要花括号：

```
Welcome,
Contact us at $email@$domain.com
```

在前面的例子中，处理过程不知道`$email@$domain.com`是否是一个完整的变量，或者根本不知道如何处理它。在变量周围放置花括号可以让处理器清楚地知道应该插值什么：

```
Welcome,
Contact us at {$email}@{$domain}.com
```

> **注意：** 当启用`INTERPOLATE`时，你必须转义代码中想要使用的任何实际的`$`字符。例如，使用`$1.99`来表示价格会混淆处理器；你应该将其写为`\$1.99`。

### 注释

代码中的注释可以帮助你记住当初为什么这样做。很可能在某个时候，你会回过头来看一段代码，挠头思考这段代码到底是做什么的。你也可以在模板内部使用注释。与 Perl 一样，模板中的注释用井号（`#`）表示。当在模板指令内部使用时，注释会有效地禁用其所在行的处理，如下例所示：

```
[% # This line is not processed, but the next line is PROCESS header
%]
```

请注意，上面例子中的开始标签和注释指示符之间有一个空格。将开始标签和注释字符连接起来会影响注释的工作方式。如果开始标签和注释字符是连在一起的，则整个模板指令将被忽略，例如：

```
[%# This entire directive will be ignored.
PROCESS header
%]
```

这是注释处理中一个非常微妙但重要的区别，它在开始标签内有空格和没有空格的情况之间有所不同。

### 标签样式

无论你使用`tpage`还是`ttree`，都可以指定标签类型来指示解释部分的开始和结束。回想一下，默认的是`[%`和`%]`。`TAGS`指令用于更改此行为，并且你有几种标签选项。例如，以下代码将默认标签更改为 PHP 编程语言中使用的标签约定：

```
[% TAGS php %]
```

用于指示要处理的代码的标签现在变为`<?`和`?>`。

表 12-1 显示了可用的不同标签样式。

**表 12-1.** Template Toolkit 可用的标签

| 标签名称 | 开始和结束标签 |
| --- | --- |
| `asp` | `<%`和`%>` |
| `html` | `<!`和`-->` |
| `mason` | `<%`和`>` |
| `metatext` | `%%`和`%%` |
| `php` | `<?`和`?>` |
| `star` | `[*`和`*]` |
| `template` | `[%`和`%]` |
| `template1` | `[%`或`%%`以及`%]`或`%%` |

除了预定义的标签样式，你还可以创建自定义标签样式。例如，以下代码将标签样式更改为`(`和`)`。

```
[% TAGS (- -) %]
```

你也可以将标签样式作为配置选项进行更改。在实践中，对于站点范围的项目，你更可能从配置文件中更改标签样式，使用`TAG_STYLE`、`START_TAG`和`END_TAG`选项，而不是从单个模板文件中更改它。

## 变量

变量存储用于处理模板的信息。你可以使用字母数字字符和下划线来命名变量。与 Perl 一样，你可以在 Template Toolkit 中使用标量、数组和哈希作为变量，也可以使用子例程作为变量（动态变量）。在本节中，你将了解定义和设置变量（包括静态和动态），并看到一个使用变量的示例。

### 定义和设置变量

在最基本的形式中，变量使用`SET`指令定义和设置。然而，实际上很少使用`SET`指令；大多数时候你会使用简单的赋值。以下代码：`[% album = 5150 %]`在功能上等同于：`[% SET album = 5150 %]`

`GET`指令检索先前在变量中设置的值。与`SET`一样，值也可以隐式检索。此代码检索`album`变量的值：`[% album %]`

设置较长的字符串可以通过将值放在引号中来完成：`[% artist = "Van Halen" %]`  
这个值可以跨多行：

```
[% artist = "Van
Halen"
%]
```

你也可以在同一个指令中设置多个值：

```
[% album = 5150
artist = "Van Halen"
%]
```

请注意，这些行不以分号结尾；这是设置变量时的约定。但是，在检索值时，行必须用分号结尾：

```
[% album;
artist;
%]
```

列表变量通过将值列表放在方括号`[`和`]`中来设置：

```
[% months = [jan,feb,mar,apr,may,jun,jul,aug,sep,oct,nov,dec] %]
```

> **注意：** 在示例中使用逗号分隔值，但这不是必需的。同样可以使用空格。

这些元素使用点表示法访问，第一个索引由`0`表示。例如，以下代码访问刚刚显示的`months`列表示例中的第二个元素：`[% month.1 %]`  
基于之前的示例，`[% month.1 %]`的值是`feb`。

虽然列表或数组由方括号`[`和`]`表示，但哈希由花括号`{`和`}`表示：

```
[% months = {
jan => 'January'
feb => 'February'
mar => 'March'
apr => 'April' }
%]
```

属于哈希键的值使用点运算符和哈希变量进行访问。例如，以下代码访问前一个示例中名为`mar`键的值：`[% months.mar %]`  
`[% months.mar %]`中包含的值是`March`。你还可以使用多个点运算符来创建和检索任意长的嵌套哈希。

> **注意：** 以下划线字符（`_`）开头的变量被定义为私有变量，不会在对象的方法之外使用。

虽然刚刚解释的变量类型是静态的，意味着它们只返回显式设置或赋值给它们的值，但动态变量可以分配给 Perl 子例程和对象，然后这些子例程和对象会处理信息并将信息返回给变量，以便在模板处理中使用。

### 使用变量

在设置或检索变量时，还可以对其执行数学运算：

```
[% GET die1 + die2 %]
```

除了数学运算符，还可以使用逻辑运算符，例如`and`、`or`和`not`：

```
[% GET diceroll or 0 %]
```

当访问变量时，无论是隐式访问还是使用`GET`，它都会被打印到输出中。`CALL`指令允许访问变量，或者更可能是子例程和对象，而不会打印该调用的结果：

```
[% CALL diceroll.roll %]
```

### 虚拟方法

根据`Template::Manual`的`perldoc`，“Template Toolkit 提供了用于操作变量值的虚拟方法。”对于熟悉面向对象概念的程序员来说，其中一些方法可能更易于被称为*属性*。无论如何，这些被称为*虚拟方法*的方法使你能够快速了解变量及其内容的信息。例如，你可以使用`defined`方法查看变量是否已定义：

```
[% IF connection.defined %]
```

你还可以确定变量的长度：

```
[% textvar.length %]
```

还有其他几个虚拟方法可用于匹配、搜索和替换、分割以及执行其他功能。有关这些方法和其他方法的更多信息，请参阅`Template::Manual::VMethods`的`perldoc`。

### 指令

指令是使用模板的核心。在回顾了一些关于使用指令的一般信息之后，本节将继续介绍包含、循环、条件语句、异常处理和 Perl 代码块。

#### 使用指令

你可以通过将指令的输出分配给指令内的变量来检索输出：

```
[% months = PROCESS monthnames %]
```

编写半复杂的处理代码可能会导致模板的可读性问题。与其打开和关闭每一行代码，不如用分号结束一行来指示多行指令，如下例所示：

```
[% PROCESS header;
IF something;
INCLUDE file.txt;
END
%]
```

#### 包含（Includes）

你可以从另一个模板包含内容以重用该模板中的代码。`INCLUDE`、`INSERT`、`PROCESS`和`WRAPPER`指令都可用于在当前模板中插入或处理外部代码。`BLOCK`指令可用于本地化你想要处理但不想为其创建全新文件的模板代码部分。无论你使用哪个选项，`INCLUDE_PATH`选项都决定了要搜索要包含文件的位置。

##### INCLUDE 指令

`INCLUDE`指令导致一个文件被包含在当前模板中。你还可以向`INCLUDE`指令发送参数：

```
[% INCLUDE otherfile album="5150" %]
```

`INCLUDE`指令会局部化变量。这意味着，在包含文件内对变量所做的更改，对于放置了被包含模板的文件是不可见的。如果你计划使用`INCLUDE`，我建议阅读`Template::Manual::Directives`的`perldoc`，以了解使用`INCLUDE`时变量的作用域。

为了演示此行为，首先创建一个名为`diceroll`的文件，内容如下：

```
[% dice = 5 %]
```

你将把该文件的内容引入到一个名为`includeexample.tt`的模板中。以下列表显示了`includeexample.tt`文件的内容：

```
[%- dice = 11 -%]
dice roll is [% dice %]
[%- INCLUDE diceroll -%]
dice roll is now [% dice %]
```

然后使用以下命令将此文件输入到`tpage`中：`tpage processexample.tt`

输出如下：

```
dice roll is 11
dice roll is now 11
```

请注意，`dice`变量的值没有受到`diceroll`文件的影响。此行为与接下来描述的`PROCESS`指令形成对比。

##### PROCESS 指令

`PROCESS`指令与`INCLUDE`指令类似，但显著的区别在于`PROCESS`处理变量的方式。与`INCLUDE`指令不同，通过`PROCESS`指令调用的文件中对变量所做的更改，对于引入该文件的模板将是可见的。让我们用一个例子来演示这种行为。首先，创建一个名为`diceroll`的文件，内容如下：

```
[% dice = 5 %]
```

你将把`diceroll`文件的内容引入到一个名为`processexample.tt`的模板中。以下是`processexample.tt`文件的内容：

```
[% dice = 11 %]
dice roll is [% dice %]
[% PROCESS diceroll %]
dice roll is now [% dice %]
```

然后使用以下命令将此文件输入到`tpage`中：`tpage processexample.tt`

输出如下：

```
dice roll is 11
dice roll is now 5
```

> **提示：** 注意，在这个例子中你没有启用截断。由于截断未启用，输出中有额外的换行符。回想一下，你可以设置预处理或后处理截断（或两者都设置），或者使用破折号来指示应启用截断，如之前的例子所示。

对输出的检查显示，`dice`的值确实被通过`PROCESS`指令调用的文件改变了。

##### INSERT 指令

`INSERT`指令用于在模板的当前位置插入文件的内容。其语法与`INCLUDE`类似：

```
[% INSERT otherfile %]
```

使用加号（`+`）可以通过`INSERT`连接多个文件：

```
[% INSERT file1 + file2 %]
```

##### WRAPPER 指令

`WRAPPER`指令导致一个模板文件包裹在当前文本周围。虽然`WRAPPER`有时很方便，但对该指令的讨论超出了本章的范围。有关`WRAPPER`指令的更多信息，请参阅`Template::Manual::Directives`的`perldoc`。

##### BLOCK 指令

`BLOCK`指令可用于本地化你想要处理但不想为其创建全新文件的模板代码部分。以下是使用`BLOCK`指令的示例：

```
[%- BLOCK blockname -%]
This text is inside of a block and I can send in arguments
since they are so [% argument %]
[%- END -%]
```

然后可以通过`PROCESS`或`INCLUDE`指令调用`BLOCK`内的代码：

```
[% PROCESS blockname argument = "fun" %]
```

当这个例子通过`tpage`运行时，输出如下：

```
This text is inside of a block and I can send in arguments
since they are so fun
```

#### 循环

与 Perl 中的循环一样，你可以在模板语言中使用循环来控制处理流程。模板语言提供了`FOREACH`和`WHILE`类型的循环。`WHILE`用于执行操作直到满足某个条件。`FOREACH`用于处理已知的、应按顺序迭代的数据集。这两个指令都处理其逻辑块内的代码，直到遇到相应的`[% END %]`。

##### FOREACH 指令

`FOREACH`指令的语法如下：

```
[% FOREACH something IN listofthings %]
#执行操作
[% END %]
```

`listofthings`可以是任何有效的列表或数组类型变量，也可以在定义`FOREACH`循环时定义，如**列表 12-3** 所示。

**列表 12-3.**`FOREACH`指令

```
[% FOREACH number IN [ 1..5 ] -%]
[% number %]
[% END -%]
```

当这个例子通过`tpage`（`tpage foreachex.tt`）处理时，输出如下：

```
1
2
3
4
5
```

###### 5. FOREACH 循环中的迭代方法

在`FOREACH`块中，有几种有用的方法可用于遍历项目。这些方法通过一个名为`loop`的变量提供，我将在本章后面讨论。一个名为迭代器（iterator）的对象用于遍历列表。表 12-2 显示了`loop`变量可用的方法。

**表 12-2. FOREACH 指令内可用的方法**

| 指令 | 描述 |
|------|------|
| `count` | 当前在列表中的位置编号，从 1 开始 |
| `first` | 布尔值，指示当前位置是否为列表中的第一个项目 |
| `index` | 当前在列表中的位置编号，从 0 开始 |
| `last` | 布尔值，指示当前位置是否为列表中的最后一个项目 |
| `max` | 列表的最大或最高索引号 |
| `next` | 列表中的下一个项目，如果没有更多项目则返回`undef` |
| `prev` | 列表中的上一个项目，如果当前位置已在第一个项目则返回`undef` |
| `size` | 列表的大小 |

这些方法之间的一些差异很微妙但很重要。例如，`index`和`count`方法都可以提供迭代器在列表中的位置，而`max`和`count`都可以提供列表的大小。

回顾清单 12-3 中的示例。我在其中添加了一些代码来打印`count`、`index`、`size`和`max`，如清单 12-4 所示。

**清单 12-4. 在 FOREACH 指令中使用`loop`变量**

```
[% FOREACH number IN [ 1..5 ] -%]
Item: [% number %]
Count: [% loop.count %]
Index: [% loop.index %]
Max: [% loop.max %]
Size: [% loop.size %]
----------------------
[% END -%]
```

通过`tpage`处理此代码后的输出如下：

```
Item: 1
Count: 1
Index: 0
Max: 4
Size: 5
----------------------
Item: 2
Count: 2
Index: 1
Max: 4
Size: 5
----------------------
Item: 3
Count: 3
Index: 2
Max: 4
Size: 5
----------------------
Item: 4
Count: 4
Index: 3
Max: 4
Size: 5
----------------------
Item: 5
Count: 5
Index: 4
Max: 4
Size: 5
----------------------
```

注意：随着每个项目被处理，`count`和`index`的值会增加，但它们从不同的值开始：`index`从 0 开始，`count`从 1 开始。还要注意`max`和`size`的值保持不变，但因为`max`从 0 开始计数，它列出最大项目数为 4，而`size`显示 5。

与原生 Perl 一样，`FOREACH`循环也适用于在 Template Toolkit 中遍历哈希数据。清单 12-5 中的示例展示了创建一个哈希结构，然后通过`FOREACH`指令遍历它。

**清单 12-5. 使用`FOREACH`遍历哈希数据结构**

```
[%- employees = [
{
name => "Frank Sanbeans"
username => "frank.sanbeans"
}
{
name => "Sandy Sanbeans"
username => "sandy.sanbeans"
}
];
domain = "example.com";
-%]
---===Employees===--
[% FOREACH emp IN employees -%]
Employee Name: [% emp.name %]
Username: [% emp.username %]
E-Mail: [% emp.username %]@[% domain %]
[% END -%]
```

以下是此示例的输出：

```
---===Employees===--
Employee Name: Frank Sanbeans
Username: frank.sanbeans
E-Mail: frank.sanbeans@example.com
Employee Name: Sandy Sanbeans
Username: sandy.sanbeans
E-Mail: sandy.sanbeans@example.com
```

您还可以嵌套`FOREACH`循环。循环特殊变量在嵌套内以及从嵌套退出到主`FOREACH`循环时，其作用域将被正确处理。

## `WHILE`指令

`WHILE`指令的工作方式类似于其原生 Perl 对应物。其语法与`FOREACH`类似，`[% END %]`表示`WHILE`循环执行的块的结束：

```
[%- count = 0 -%]
[% WHILE count < 10 -%]
Count is [% count %]
[% count = count + 1 -%]
[%- END -%]
```

`NEXT`和`LAST`选项也可在`WHILE`循环中使用，它们的工作方式类似于其原生 Perl 对应物。

> **提示** `WHILE`指令内部有一个默认的 1000 次循环限制，以防止无限循环条件。您可以通过设置`$Template::Directive::WHILE_MAX`来更改此值。

## 条件语句

Template Toolkit 提供了`IF-ELSIF-ELSE`、`UNLESS`、`SWITCH`和`CASE`类型的条件语句。与`FOREACH`循环一样，条件语句以`[% END %]`结束。

### `IF-ELSIF-ELSE`和`UNLESS`

在模板语言中使用`IF-ELSIF-ELSE`结构相当简单：

```
[% IF variable = = "true" %]
[% somethingelse = 43 %]
If was true. [% ELSIF variable = "false" %]
[% somethingelse = 12 %]
It's false. [% ELSE %]
The variable was neither true nor false. [% END %]
```

注意，在`IF`和`ELSIF`部分中，相等性测试是`= =`（两个等号之间有一个空格）。这不同于 Perl 风格的相等性测试（使用`eq`或`==`（两个等号之间无空格））。

`UNLESS`条件语句的使用方式与其 Perl 对应物相同，如下所示：

```
[% UNLESS variable = = "true" %]
```

### `SWITCH`和`CASE`

同样类似于 Perl，`SWITCH`和`CASE`类型的条件语句也是可用的，尽管`SWITCH`在技术上并非 Perl 原生，而是`switch`模块的一部分（尽管它将成为 Perl 6 的标准）。借助 Perl 和模板语言之间的这种共性，您可以看到，如果您了解 Perl，应该很容易过渡到 Template Toolkit 语言。

```
[% SWITCH searchengine %]
[% CASE "google" %] Google was chosen.
[% CASE "yahoo" %]
Yahoo was chosen.
[% CASE %]
No choice was made
[% END %]
```

注意，最后一个`CASE`语句没有为变量包含值。如果没有其他匹配，这就是默认情况。

## 异常处理

处理模板时，异常处理和错误捕获是必要的，就像处理 Perl 时一样。这是因为模板可能变得非常复杂，包含与数据库、外部文件和程序的连接。Template Toolkit 提供了`TRY-CATCH`块来捕获模板代码中的错误。`TRY`指令引入一个模板和其他信息进行处理。`TRY`指令继续处理，直到遇到对应的`END`。如果发生错误，则执行`CATCH`块内的代码。请考虑清单 12-6 中的示例。

**清单 12-6. `TRY-CATCH`块**

```
[% TRY %]
This code doesn't do much except maybe fail. [% CALL othercode %]
[% INCLUDE sometemplatefile %] [% CATCH %]
Error: [% error.type %]: [% error.info %]
[% END %]
```

连同一些前导和尾随空行（未显示），此示例的输出如下：

```
This code doesn't do much except maybe fail.
Error: file: sometemplatefile: not found
```

如前面的示例所示，在`CATCH`块中创建了一个名为`error`的特殊对象。该`error`对象有两个属性：`type`和`info`，两者都会被打印出来。您可以使用错误类型来执行更细粒度的异常处理。清单 12-7 展示了捕获`file`类型错误的情况。

**清单 12-7. 向`CATCH`块添加错误类型**

```
[% TRY %]
This code doesn't do much except maybe fail. [% CALL othercode %]
[% INCLUDE sometemplatefile %] [% CATCH file %] File Error: [% error.info %]
[% CATCH %]
Error: [% error.type %]: [% error.info %] [% END %]
```

清单 12-7 的输出如下：

```
This code doesn't do much except maybe fail.
File Error: sometemplatefile: not found
```

代码示例使用了两个新项目。首先，检查错误类型，如果是`file`类型（如`error.type`所报告），则捕获它；同时，还创建了一个默认的`CATCH`块。

`TRY-CATCH`语法的一个额外功能是`FINAL`块。无论`TRY-CATCH`块中发生了什么，`FINAL`块中的内容和代码都会被执行。这对于打印页脚或处理模板所需的其他必要信息非常有用。

## Perl 代码块

如果前面展示的 Template Toolkit 的模板处理能力还不够，您还可以通过在模板内将代码定义在`PERL`块中来执行纯粹的 Perl 代码块。以下示例展示了 Perl 代码块的实际应用：

```
[% PERL -%]
print "Hello, this is Perl!\n";
```

通过`tpage`运行此模板会得到以下输出：

```
Hello, this is Perl!
```

如果您通过`tpage`（例如`tpage listing12-8.tt`）运行此模板，但没有收到输出（可能除了屏幕上闪过的东西），那么您需要启用`EVAL_PERL`选项。最简单的方法是使用`tpage`的`--eval_perl`命令行选项（`tpage --eval_perl listing12-8.tt`）。您也可以在配置文件中启用此选项。

> **注意** 还有一个`RAWPERL`指令可用，但我在本章中没有介绍。有关`RAWPERL`指令的更多信息，请参阅`Template::Manual::Directives`的 perldoc 文档。

## 插件

插件为您的模板提供了与外部世界交互的接口。Template Toolkit 附带了一些标准插件，包括用于日期函数的插件、用于 CGI 模块的插件和用于 DBI 模块的插件等。您也可以指定和编写自己的插件。

### 日期插件

使用插件时，首先需要通过`USE`指令调用它：

```
[% USE date %]
```

之后，在整个模板中可以通过调用`date`变量来使用日期，如下所示：

```
[% USE date -%]
[% date.format %]
```

此模板的输出如下：

```
21:09:07 30-Aug-2005
```

日期插件使用`strftime()`例程来格式化日期。这意味着您在格式化日期以适应需求方面具有极大的灵活性。以下代码展示了使用日期插件仅输出日期的一种方法：

```
[% USE date(format = '%m/%d/%Y') %]
[% date.format %]
```

此代码的输出如下：

```
08/30/2005
```

> **注意** 有关可用日期格式选项的更多信息，请参阅日期手册页（`man date`）。您也可以更改日期格式并操作日期。有关更多信息，请参阅`Template::Plugin::Date`的 perldoc 文档。

### CGI 模块插件

CGI 模块也可以作为插件使用。使用`USE`指令将 CGI 模块引入命名空间：

```
[% USE q = CGI %]
```

然后，您可以使用点号表示法访问 CGI 模块中的子程序，例如：

```
[% USE q = CGI %]
[% q.start_html %]
[% q.h1 %]Hello
[% q.end_html %]
```

此模板的输出如下：

```
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd"> <html lang="en-US"
xml:lang="en-US"><head><title>Untitled Document</title>
</head><body>
<h1 />Hello
</body></html>
```

除了标准的 CGI 子程序和方法之外，还提供了一个特定于 Template Toolkit 的`params()`方法。此方法支持在模板内进行命名参数处理。例如，一个名为`username`的 HTML 表单参数可以这样访问：

```
[% params.username %]
```

> **提示** 确保不要将特定于工具包的`params()`方法与 CGI 模块提供的`param`子程序混淆。两者都可以在这里使用，所以可能会造成混淆。使用您觉得舒服的任何一种。假设像前面的例子一样将 CGI 赋值给`q`，您甚至可以执行类似`q.param('username')`的操作。

### DBI 模块插件

DBI 模块也可以用作插件：

```
[% USE DBI('dbi:mysql:databasename', 'username', 'password') %]
```

可以通过调用`query`方法来执行查询：对于非`SELECT`语句，提供了一个`do`方法：

```
[% DBI.do('DELETE FROM tablename ') %]
```

有关 DBI 模块的更多信息，请参阅`Template::Plugin::DBI`的 perldoc 文档；有关 Template Toolkit 附带的众多其他插件的信息，请参阅`Template::Manual::Plugins`的 perldoc 文档。

> **注意** 在一本面向初学者的书籍的单个章节中，很难涵盖关于像 Template Toolkit 这样复杂而强大的工具的所有知识。我建议您深入阅读`Template::Manual`及其相关文档的 perldoc 文档。在那里，您将了解本章所涵盖内容的许多细微之处，以及我无法在此涵盖的 Template Toolkit 的一些有用方面。

## 使用 Template::Toolkit 构建网站

到目前为止，您已经了解了关于 Template Toolkit 的很多信息。现在是时候探讨使用 Template Toolkit 构建和维护网站的一些方面了。在使用 Template Toolkit 维护网站时，一个好的方法是在目录级别进行全局更改，这意味着使用`ttree`。当对单个页面进行日常更改时，使用`tpage`处理该文件，而不是重新处理所有模板。

考虑模板化如何帮助您，很可能是转换到或为 Template Toolkit 设计网站的第一步。您可能会利用页眉和页脚，因为这些元素在网站的大多数页面中相对常见且静态。您的站点需求和目标将决定您要使用 Template Toolkit 的哪些附加部分。这些可能包括动态内容、复杂变量、插件或工具包的其他部分。在本节中，您将首先了解创建站点配置文件的过程，然后构建站点本身。

### 创建站点配置文件

当您使用 Template Toolkit 创建和维护网站时，项目配置文件对于将模板与输出文件分开以及配置处理器的行为至关重要。您最初将使用工具包的三个主要目录：

*   一个存放模板源文件的**源目录**
*   一个存放最终 HTML 页面的**输出目录**
*   一个存放您可能在项目中使用的通用代码片段的**库目录**

您将使用`INCLUDE`指令（及相关指令）引入这些目录，如下所示：

```
mkdir webproject
cd webproject
mkdir source output lib
```

创建这些目录后，您就可以开始为项目创建配置文件了。回顾本章前面部分，当您首次运行`ttree`时，会创建一个名为`.ttreerc`的示例配置文件。您将使用此文件作为本项目的基础，因此将其复制到您的项目目录中。在`webproject`目录中：

```
cp ~/.ttreerc ./project.cfg
```

编辑`project.cfg`文件，添加配置选项以指示`ttree`指向您的源目录、输出目录和库目录。请注意，默认情况下，这些选项位于示例文件的底部，但被注释掉了。您可以取消注释并编辑它们，或者添加您自己的。无论哪种方式，这三行都应该如下所示：

```
src = /home/youruser/webproject/source
dest = /home/youruser/webproject/output
lib = /home/youruser/webproject/lib
```

您可以通过在配置文件中为每个库目录指定一个单独的`lib`行来使用多个库目录。

配置文件中的其他默认选项包括以下内容（注意，如果缺少这些选项，您应该暂时添加它们，并在您对 Template Toolkit 更加熟悉后稍后调整配置）：

```
# print summary of what's going on
verbose
```