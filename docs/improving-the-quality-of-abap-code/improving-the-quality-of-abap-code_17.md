# 10. 创建您自己的自定义 ATC 检查

SAP 提供了一些出色的自动化静态代码检查工具，其中最著名的是由代码检查器驱动的 `ATC`（ABAP 测试驾驶舱）。然而，任何特定组织都不可避免地会需要检查一些完全符合其自身特定需求的内容。

这些检查在标准系统中不会提供，因此在本章中，您将学习如何编写任何您能想到的新检查，并使它们与标准 SAP `ATC` 工具无缝集成。

按照时间顺序，本章将分为三个部分，实际上分别涉及过去、现在和未来。

*   首先，“过去之灵”将讨论一些开发者迄今为止为了通过开源 GitHub 项目扩展可用 `ATC` 检查范围所做的工作。
*   然后，“现在之灵”将详细告诉您如何在您的 ABAP 系统中创建一个自定义的 `ATC` 检查，以查找并高亮显示您可能遇到的任何特定于组织的代码问题。
*   最后，“未来之灵”将讨论自定义 ABAP Eclipse 插件的概念，以及它们如何将 `ATC` 检查提升到一个全新的水平——预示着非常光明的未来。

## 开源 ATC 项目

在第 2 章讨论 TDD 时，我们谈到了两个开源项目，您可以从 GitHub 下载它们，以便将额外的 `ATC` 检查导入到您的开发系统中。这里值得重述一下。要安装这些开源项目，您需要首先在 SAP 系统中安装 `abapGit`，您可以按照以下 URL 中的说明进行操作：

[`https://docs.abapgit.org/guide-install.html`](https://docs.abapgit.org/guide-install.html)

一旦 `abapGit` 安装完毕，您就可以使用该工具从以下仓库下载额外的 `ATC` 检查：

*   [`https://github.com/larshp/abapOpenChecks`](https://github.com/larshp/abapOpenChecks)
*   [`https://github.com/SAP/code-pal-for-abap`](https://github.com/SAP/code-pal-for-abap)

“ABAP Open Checks” 是两者中较早的项目，由 `abapGit` 的发明者 Lars Hvam Petersen 创建。这些检查更多地涉及代码的外观而非功能正确性；也就是说，它们会突出显示代码可能难以理解从而导致难以维护的区域。

几年后，当 SAP 员工创建了 “Code Pal for ABAP” 时，这一概念得到了进一步发展（尽管这是一个开源项目，世界上任何人都可以为其做出贡献）。“Code Pal” 的概念基于 Robert Martin（Uncle Bob）在其 2009 年同名书籍中提出的“整洁代码”原则，并根据以下风格指南针对 ABAP 进行了改编：

[`https://github.com/SAP/styleguides/blob/master/clean-abap/CleanABAP.md`](https://github.com/SAP/styleguides/blob/master/clean-abap/CleanABAP.md)

“ABAP Open Checks” 的代码库会定期更新，但 “Code Pal” 项目在撰写本文时仍然相当新，因此每个月都会有一个新的主要版本发布。到目前为止，只有 11 位贡献者，主要来自 SAP，但也包括创建了 “ABAP Open Checks” 项目的 Lars。

由于这些是开源项目，有几点值得注意，如下：

*   这些是社区项目，因此即使有 SAP 员工贡献，也没有来自 SAP 的官方支持。如果您下载的内容不起作用或导致短转储，您必须自行修复。
*   您当然可以在相关的 GitHub 网站上通过提交问题来报告错误，并且会有人在适当的时候查看该错误。然而，当您遇到此类错误时，更好的做法是自己调查并修复它，然后将解决方案发布到 GitHub 上——您甚至可以创建一个“拉取请求”，在其中提交修复后的代码，一旦获得项目所有者批准，该代码就可以合并到核心项目代码库中。
*   您可以针对新的检查提出建议。但是，在您阅读完本章后，您将知道如何自行创建此类新检查，如果您愿意，您可以提议将您的新检查作为新增内容添加到开源项目中。

`ATC` 检查的好处在于，您只需激活那些您认为有价值的检查，无论是标准的 SAP `ATC` 检查，还是您从开源项目获得的检查。没有任何两个组织会在哪些检查有用、哪些检查无意义上达成一致。事实上，即使是两个开发者也不会在这件事上达成一致；您的团队必须达成某种共识。

在本章的其余部分，我们将集中讨论这样一种场景：您在自定义代码中发现了一个反复出现的问题，这个问题对您个人而言是个问题，但对世界上的每个 SAP 客户来说可能都不是问题。因此，您将需要创建一个自定义的 `ATC` 检查来查找您的特定问题。



## 自定义代码检查示例

我们将从一个简单的示例开始，这个示例可能不太真实，只是为了让你熟悉创建自定义 ATC 检查的流程。正如你将看到的，一旦掌握了基本流程，转向更复杂的实际案例就不会太难了，因为你所需要的只是能够使用 ABAP 进行编程！无论如何，让我们从这个简单示例开始吧。

如你所知，在 ABAP 程序的许多地方，如果某个操作成功完成（例如，对数据库表的 SQL 读取或对内表的读取），系统变量就会被设置为零。

有两种方法可以检查这一点：

* `IF SY-SUBRC = 0`
* `IF SY-SUBRC IS INITIAL`

这两个语句在功能上是完全相同的。`SY-SUBRC`的初始值确实为零。然而，许多人非常讨厌第二种写法，并认为任何使用这种写法的人都应该被处决。为了讨论方便，我们假设你也有同样的感受，并且想创建一个自定义 ATC 检查，以查找并清除所有使用`IF SY-SUBRC IS INITIAL`的地方。

在本节中，我们将自下而上地进行阐述，从构建自定义 ATC 检查所需的基础模块开始：

* 理解 ATC 接口
* 创建 ATC 类别类
* 创建 ATC 自定义检查类

接下来是为自定义检查创建文档，以便最终用户（程序员）了解该检查的用途，当然，TDD 也会一如既往地被提及。

然后，我们将继续编写实际的检查类，以及如何在检查失败时将错误消息传播到 ATC。最后，我们还会介绍如何将你新的检查附加到代码检查器中，以便将其添加到你的默认检查变体中。

### 接口

在标准 SAP 系统中，有许多地方（通过 IMG 进行配置）会调用一个函数模块，并且该函数模块是动态调用的。如果该函数模块具有错误的“接口”或“签名”——即输入和输出参数——那么标准程序就会转储。

这类函数模块的例子包括 BI 提取器、从变式配置调用的自定义函数模块，以及最常见的 F4 搜索帮助函数模块。当然，这类 Z 函数模块的问题在于，程序员必须手动创建签名（通常通过从其他地方复制），并且有可能出错，从而导致在动态调用函数模块时发生短转储。

随着从函数模块转向面向对象的类，出错的可能性就消失了，因为相关的类必须实现一个接口（这里指的是 SE24 意义上的接口），因此复制粘贴错误的可能性就不存在了。换句话说，实现类继承了一个不可更改的签名。

本书自始至终都在强调此类接口的重要性。在面向对象术语中，接口是声明一个类（或一组类）能做什么；即它能给调用者提供什么服务。有时你甚至会遇到一个没有任何方法或属性的接口（这看起来有点疯狂），它只是对类用途的声明——这些就是所谓的标记接口。一个例子是`IF_SERIALIZABLE_OBJECT`，它表示该类可以通过 XML/JSON 进行上传/下载。SAP 建议大多数类都实现此接口。

在本章讨论的具体示例中，我们想要表明我们的 Z 类将用于 ATC 检查。这样的类确实实现了“标记”接口`IF_SERIALIZABLE_OBJECT`，但更重要的是，它还实现了`IF_CI_TEST`接口来表明它将被 ATC 使用。

### 接口 IF_CI_TEST

如你所知，当一个类实现了一个接口时，它必须为该接口中的所有方法提供代码，即使该实现只是一个空方法。在这种情况下，这些方法如图 10-1 所示。

![../images/501950_1_En_10_Chapter/501950_1_En_10_Fig1_HTML.jpg](img/501950_1_En_10_Fig1_HTML.jpg)

图 10-1

`IF_CI_TEST` 方法

在本书前面部分讨论接口这个棘手的话题时，曾提到有时会使用接口创建一个基类，其中包含大多数实现该接口的类中都会相同的代码，后续类将从该基类继承，这里的情况正是如此。在该接口的默认实现（`CL_CI_TEST_ROOT`）中，其中一个方法在调用时会导致短转储，另外两个方法则什么都不做，因此在接下来的几节中，你将看到需要做哪些改进。


### 创建一个类别类

在事务代码 `SCI` 中，如果选择菜单路径 *Code Inspector ➤ Management of ➤ Tests*（该菜单路径的最后一个词在 ABAP 7.52 及更高版本中称为 *Checks*），你将看到当前代码检查器中所有可用检查类的技术名称列表。这些包括 SAP 提供的标准检查，以及你下载的任何开源检查列表，再加上你自己创建的检查。

你会注意到，所有标准 SAP 检查类的命名约定都以前缀 `CL_CI_` 开头。如果一个类的名称中包含单词 `category`，则意味着它根本不是检查类，而是一个用于对一或多个检查类进行分组的容器。通常，对于你自己的自定义检查列表，只需要一个类别类。

完全没有必要在此重新发明轮子。SAP 已经为你完成了大部分工作，在此过程的每一步中，你只需复制 SAP 的标准类，并重新定义当前任务需要修改的 5% 内容。SAP 希望你继承标准类；否则，他们就会将这些类设为最终类，而你就*必须*重新发明轮子了。

假设，出于本示例的目的，你在一个名为 "Chuckles Circus" 的组织的 IT 部门工作。鉴于太阳马戏团是 SAP 的旗舰客户，这个例子并没有听起来那么傻。

因此，自定义 ATC 检查过程的第一步是将标准 SAP "类别" 类 `CL_CI_CATEGORY_TEMPLATE` 复制到一个名为 `ZCL_CI_CATEGORY_CHUCKLES` 的自定义类别类中。

你的新类继承了 `IF_CI_TEST` 的默认实现（即，你可以在 "属性" 选项卡中看到超类是 `CL_CI_CATEGORY_ROOT`），以及一个包含你需要重新定义的通用代码的 `CONSTRUCTOR` 方法，如图 10-2 所示。

![../images/501950_1_En_10_Chapter/501950_1_En_10_Fig2_HTML.jpg](img/501950_1_En_10_Fig2_HTML.jpg)

图 10-2

自定义类别类

在你重新定义的 `CONSTRUCTOR` 方法内部，你需要设置三个类属性，如下所示：

- **描述**，它将出现在 SCI 配置列表中。你可以硬编码这个值，但我注意到 "Code Pal" 使用一个标准 SAP 类来读取当前类的实际名称，因此这才是正确的方法。硬编码总是不好的。因此，在你的自定义类别类中添加一个名为 `GET_CLASS_DESCRIPTION` 的新方法，并按后文所述进行编码。
- **类别**，指这组新的自定义检查将出现在其下的更高级别类别。因此，它总是设置为 `CL_CI_CATEGORY_TOP`，以便出现在标准 SAP 代码检查器检查树之下。
- **位置**——如果为 `001`，则新的检查类别将出现在 SAP 标准检查列表的顶部（就像 "Code Pal" 检查一样）；如果设置为 `999`，则新的类别将出现在底部（就像 "ABAP 开放检查" 一样）。在本例中，我们也将选择 `999`，以便将新类别放在 "ABAP 开放检查"（如果已安装）的上方。你可以有多个编号相同的类别。

因此，重新定义的 `CONSTRUCTOR` 方法和从 "Code Pal" 示例中复制的 `GET_CLASS_DESCRIPTION` 方法最终看起来如代码清单 10-1 所示。

```
METHOD CONSTRUCTOR.
super->constructor( ).
description = get_class_description(  ).
category    = 'CL_CI_CATEGORY_TOP'."#EC NOTEXT
position    = '998'.
ENDMETHOD.
METHOD get_class_description.
TRY.
result = NEW cl_oo_class( myname )->class-descript.
CATCH cx_class_not_existent.
"This should be impossible
"We are talking about the name of the current class
result = 'Description Not Available'(001).
ENDTRY.
ENDMETHOD.
```

代码清单 10-1

重新定义的 `CONSTRUCTOR` 加上新增方法

`MYNAME` 属性继承自 `CL_CI_CATEGORY_ROOT`，其值在该类的构造函数中设置。你在类中创建的 `GET_CLASS_DESCRIPTION` 方法需要定义为 `PROTECTED`，以便在需要时可以被继承，并且它有一个类型为字符串的 `RETURNING` 参数。将此逻辑放在单独方法中的唯一原因是，如果对 `CL_OO_CLASS` 的方法调用失败，会引发异常，而所需的异常处理会“污染”构造函数方法。

最终结果是，在 SCI 事务的检查类列表底部出现了一个新条目，如图 10-3 所示。

![../images/501950_1_En_10_Chapter/501950_1_En_10_Fig3_HTML.jpg](img/501950_1_En_10_Fig3_HTML.jpg)

图 10-3

新类别类出现在 SCI 列表中

稍后，你将通过勾选其左侧的复选框来“激活”这个类别类，但目前这样做毫无意义，因为该类别内还没有任何自定义检查类。



### 创建实际的自定义检查类

两个开源检查类项目都遵循在类别类名称中使用“category”一词的惯例，但在其他方面它们都偏离了 SAP 的命名方式。SAP 在类名中使用“test”一词，而这两个开源项目都使用“check”一词。我猜想这是因为标准的 SAP 类是在菜单路径以“test”结尾时创建的，而较新的类则是在菜单路径以“check”结尾时创建的。此外，当 SAP 再次更改菜单路径名称时，这两个术语都将过时。

“Code Pal”检查类都以 `Y` 开头，格式为 `Y_CHECK_SOMETHING`，其中 `SOMETHING` 是在剩余可用字符数内对检查内容的描述性名称。“ABAP Open Checks”使用格式 `ZCL_AOC_CHECK_XX`，其中 `XX` 是一个数字，因此您必须查看文本描述才能了解其检查内容。

因此，在创建第一个自定义检查类时，您有几种命名约定可供选择，或者可以创建自己的命名约定，因为显然这并不重要。

一种可能性是从 SAP 约定开始，在前面加一个 `Z`；例如 `ZCL_CI_`。我不觉得有在名称中添加 `TEST` 或 `CHECK` 一词的迫切需要，因为名称中的 `CI` 代表代码检查器，因此此前缀表明这是一个检查类。您必须始终注意，ABAP 类名只有 30 个字符可用，因此前缀应尽量保持最少。

因此，在本例中，要创建的类将被命名为 `ZCL_CI_SYSUBRC_IS_INITIAL`，长度为 25 个字符，与未来某个开源项目中的类发生名称冲突的可能性几乎为零。

更重要的问题是，新的检查类应该继承哪个类。超类始终是 `CL_CI_TEST_SCAN`。您是要创建一个继承自该类的基类，并在其中添加所有可重用的自定义内容，还是直接继承该类？如果您要创建几十个自定义检查类，那么拥有自己的基类就非常有意义。然而，为了使本示例保持简单，您将通过将标准模板类 `CL_CI_TEST_SCAN_TEMPLATE` 复制到您的新类 `ZCL_CI_SYSUBRC_IS_INITIAL` 来创建自定义 ATC 检查。一旦您理解了基本原理，以后可以做得更复杂。复制后，不要忘记更改类描述——这一步很容易忘记。类描述应该是您希望出现在代码检查器的 SCI 列表中的内容。

`CL_CI_TEST_SCAN_TEMPLATE` 继承自类 `CL_CI_TEST_SCAN`，而您刚刚从中复制的类自然也继承自该类。因此，您的新类继承了大约 200 亿个属性和方法——幸好您不必从头创建所有内容。当然，您必须对模板进行一些更改，但数量不多，这将使您能够专注于重要的部分；即新的自定义代码。

首先，使用与清单 10-1 中完全相同的代码，从类别类中精确复制 `GET_CLASS_DESCRIPTION` 方法。`MYNAME` 变量的设置方式与之前完全相同。

接下来，您需要更改构造函数。模板类的构造函数中充满了设置少量属性的注释代码，您需要更改这些代码以设置实际的属性值。这与您在更改类别类的构造函数时所做的操作非常相似。在本例中，属性如下：

- **描述** — 这将出现在描述检查的 SCI 列表中。由于硬编码不好，将使用与上一节相同的技巧。
- **类别** — 这将是上一节创建的类别类的名称，以便代码检查器知道此检查应列在哪个类别下。我还没有找到避免在此处硬编码该名称的绝妙解决方案。
- **版本** — 从“000”开始，每当您对此类进行更改时，都应该增加此数字，但我怀疑是否有人这样做过。
- **两个属性标志（可选）** — 这意味着，如果此标志为 `TRUE`，则程序员将在 SCI 中看到一个弹出框，他们可以在其中为此检查配置某些值；例如，如果检查圈复杂度，则为最大嵌套级别。在本示例中，我们将不使用此类属性。

最终结果如清单 10-2 所示。

```
METHOD constructor.
  super->constructor( ).
  description = get_class_description( ).
  category    = 'ZCL_CI_CATEGORY_CHUCKLES'.
  version     = '000'.
*  HAS_ATTRIBUTES = 'X'.           "optional
*  ATTRIBUTES_OK  = 'X' or ' '.    "optional
ENDMETHOD.
清单 10-2
自定义检查类的 CONSTRUCTOR 方法
```

只需编写该代码，您的新检查类就会神奇地出现在事务代码 SCI 的可用检查列表中，如图 10-4 所示。

![../images/501950_1_En_10_Chapter/501950_1_En_10_Fig4_HTML.jpg](img/501950_1_En_10_Fig4_HTML.jpg)

**图 10-4** 新检查类现在出现在 SCI 列表中



### 创建文档

在关于用户友好性的章节中，你了解到不仅要对最终用户友好，还要对开发者友好，并为所有 ABAP 类添加文档。这一点在此处变得更为重要。当最终用户（此处的开发人员）在事务代码`SCI`中点击类名右侧的蓝色信息图标（如图 10-5 所示），或在创建代码检查器变式时，开发者期望看到一个关于该检查的描述弹出，如果没有弹出，他们会感到非常惊讶。

![../images/501950_1_En_10_Chapter/501950_1_En_10_Fig5_HTML.jpg](img/501950_1_En_10_Fig5_HTML.jpg)

*图 10-5 创建用于代码检查器的文档*

SAP 期望你进入事务代码`SE61`来创建文档。对于类别类和检查类，你都需要创建类型为“类属性”（`CA`）的文档，其名称与类名相同，后缀为“0000”，如图 10-5 所示。

实际上，除了大致描述你最初为何觉得需要编写自定义检查之外，对于类别类并没有太多可说的。然而，对于每个实际的检查类，你需要详细描述该检查的作用、所检查的情况为何不佳，以及编写代码的更优方法是什么。

该方法`DISPLAY_DOCUMENTATION`会自动读取此文档，它调用函数模块`DOCU_GET_FOR_F1HELP`，在`SE61`中查找以类名命名的`CA`条目。开源项目会做一些更花哨的处理，重新定义该方法以将用户引导至网页查看文档，但我个人强烈倾向于以最少的工作量实现功能，因此重用标准 SAP 文档方法乍一看似乎是前进的方向。

然而，由于我坚信要为每个自定义的`SE24`类编写文档，重复编写类描述文档显得很浪费；也就是说，既在`SE24`中通过按下“文档”按钮提供文档，又在`SE61`中单独维护一个包含完全相同文本的`CA`条目。

因此，我忍不住重新定义了`DISPLAY_DOCUMENTATION`方法，复制了标准的 SAP 代码，稍作清理，并将它从使用类属性（`CA`）标识符改为使用标识符`CL`（代表“类”）。这样一来，检查的描述只需存储在一个地方。你只需在创建类时直接从`SE24`定义文档，而无需再费心执行额外的`SE61`步骤。

在清单 10-3 中，你可以看到我复制并进行微小修改的一些标准 SAP 代码。我以超类中显示文档的方法里的标准 SAP 代码作为起点。在我的新版本中，代码首先尝试获取系统语言下的标准类文档（`CL`），如果失败，则尝试“主语言”（即创建该文档时所用的语言）。然后调用标准文本显示函数来展示文档。清单中看到的所有常量（如`CLASSIC_SAPSCRIPT`）都在超类`CL_CI_TEST_ROOT`中定义。

```
METHOD if_ci_test~display_documentation.
DATA: header          TYPE thead,
text_lines      TYPE tline_tab,
dummy_info      TYPE help_info,
dummy_functions TYPE STANDARD TABLE OF editexcl,
object          TYPE dokhl-object,
language        TYPE sylangu.
object(30) = myname.
CALL FUNCTION 'DOCU_GET_FOR_F1HELP'
EXPORTING
id     = 'CL'
langu  = sy-langu
object = object
IMPORTING
head   = header
TABLES
line   = text_lines
EXCEPTIONS
OTHERS = 1.
IF sy-subrc  0.
SELECT SINGLE masterlang
FROM  tadir INTO language
WHERE pgmid   = 'R3TR'
AND  object   = 'CLAS'
AND  obj_name =  myname.
IF sy-subrc EQ 0.
CALL FUNCTION 'DOCU_GET_FOR_F1HELP'
EXPORTING
id     = 'CL'
langu  = language
object = object
IMPORTING
head   = header
TABLES
line   = text_lines
EXCEPTIONS
OTHERS = 1.
ENDIF.
ENDIF.
IF sy-subrc  = 0.
CALL FUNCTION 'HELP_DOCULINES_SHOW'
EXPORTING
help_infos        = dummy_info
overlay_header    = header
classic_sapscript = classic_sapscript
TABLES
excludefun        = dummy_functions
helplines         = text_lines
EXCEPTIONS
OTHERS            = 1.
ENDIF.
IF sy-subrc  0.
MESSAGE
ID sy-msgid TYPE 'S' NUMBER sy-msgno
WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4
DISPLAY LIKE sy-msgty.
ENDIF.
ENDMETHOD.
```

*清单 10-3 重定义的`DISPLAY_DOCUMENTATION`方法*

### 测试你的类

作为实验，我使用类浏览器从“Open ABAP Checks”项目中选择了一个自定义检查类，并从“Code Pal”项目中选择了一个，在两个类中都按下了“本地测试类”按钮。我非常高兴地看到这两个类都存在单元测试，并使用了测试替身来模拟被检查的代码。然后，我怀着极大的忐忑选择了一个标准的 SAP 检查类，再次按下“本地测试类”按钮——同样地，此处也有单元测试，尽管没有“恰当地”使用测试替身。尽管如此，其中的寓意是明确的——所有现有的 ATC 检查类都拥有自动化的单元测试，因此很可能是以 TDD（测试驱动开发）的方式开发的，你也应该这样做，以便于测试你的类。



### 编写实际检查代码

您可以通过在自定义检查类中重新定义 `RUN` 方法来编写实际检查代码。这分为两部分。首先，您对传入 `RUN` 方法的源代码进行分析，以检测该检查旨在发现的**坏代码**。其次，如果您找到了目标内容，就比 U2 更胜一筹，然后调用 `INFORM` 方法，传入问题的详细信息，这些信息将显示在代码检查器结果中。

如果查看 `RUN` 结果，您会发现它没有参数。传入数据通过成员变量接收。作为您新类基用的模板类已经重新定义了 `RUN` 方法，并给出了大量关于该过程应如何工作的有用注释。

此时，您需要回顾 ABAP 编译器处理 ABAP 代码的方式——它将每个程序分解为语句和标记。语句是像 `RETURN` 或 `IF SOMETHING GT SOMETHING` 这样的内容——即一系列以句点结尾的单词。而标记是一种颜色鲜艳、嘴巴巨大的鸟——哦，等一下，那是犀鸟。标记实际上是对每个语句中每个单词的表示。

您通常需要同时分析多个不同的语句——例如，在查找相同的代码块时，或者检查 `SELECT/ENDSELECT` 循环中间是否存在 `EXIT` 语句。在我们的示例中，我们只是逐个检查每个语句，查看其中是否包含 `IF SY-SUBRC IS INITIAL`。

在 `RUN` 方法中，有两个内表：一个包含所有语句，另一个包含所有标记。标记表如图 10-6 所示。

![../images/501950_1_En_10_Chapter/501950_1_En_10_Fig6_HTML.jpg](img/501950_1_En_10_Fig6_HTML.jpg)

图 10-6

标记表

从图 10-6 可以看出，您大概能猜到识别我们正在寻找的模式并不太困难。唯一需要注意的是，您必须同时比较内表中的几行，但这并不是一个非常特殊的编程任务。顺便提一句，与 ATC 检查无关，HANA 数据库中甚至有一些内置函数可以在 SQL 查询期间执行此类任务（同时查看多行）。

在本例中，我们处理的是一个内表，因此需要查询 `TOKENS` 表，以识别编入了不良行为的语句。您还需要使用 `STATEMENTS` 表来定位被检查程序中存在问题的行号。这样，开发人员就可以从代码检查器直接跳转到程序中需要修改代码的确切位置。

因此，算法如下：

*   遍历所有语句。忽略那些内部完全没有 `SY-SUBRC` 的语句。
*   如果提到了 `SY-SUBRC`，则记下 `SY-SUBRC` 所在的标记编号，然后检查该标记之前和之后的条目，看是否存在我们正在寻找的“邪恶”模式。
*   如果检测到邪恶模式，则通过调用 `INFORM` 方法将该事实通知代码检查器。

生成的代码如代码清单 10-4 所示。

```
METHOD run.
CONSTANTS: lc_code TYPE sci_errc VALUE '0001'.
DATA: error_count     TYPE sci_errcnt,
      line_as_string  TYPE string,
      subrc_found     TYPE abap_bool,
      subrc_position  TYPE sy-tabix,
      column_in_error TYPE token_col.
"确保我们有源代码可供检查！
IF ref_scan IS INITIAL.
  CHECK get( ) = abap_true.
ENDIF.
IF ref_scan->subrc NE 0.
  "发生了非常严重的错误
  RETURN.
ENDIF.
"查看每个语句以获取行/列号
"注意：你必须循环到 STATEMENT_WA - 标准 SAP 代码假设你这样做
LOOP AT ref_scan->statements INTO statement_wa.
  CHECK statement_wa-from tokens
  ASSIGNING FIELD-SYMBOL()
  FROM statement_wa-from TO statement_wa-to.
  IF <statement>-str = 'SY-SUBRC'.
    subrc_found    = abap_true.
    subrc_position = sy-tabix.
    EXIT."退出循环
  ENDIF.
ENDLOOP.
IF subrc_found EQ abap_false.
  "此处无内容，继续处理
  CONTINUE."继续下一个语句
ENDIF.
DATA(token_plus_1) = subrc_position + 1.
DATA(token_plus_2) = subrc_position + 2.
READ TABLE ref_scan->tokens
  ASSIGNING <token> INDEX token_plus_1.
IF sy-subrc NE 0.
  CONTINUE.
ELSEIF <token>-str NE 'IS'.
  CONTINUE.
ENDIF.
READ TABLE ref_scan->tokens
  ASSIGNING <token> INDEX token_plus_2.
IF sy-subrc NE 0.
  CONTINUE.
ELSEIF <token>-str NE 'INITIAL'.
  CONTINUE.
ENDIF.
"如果我们已经到达这里，则表示检测到了问题
DATA(bad_token_number) = subrc_position.
DATA(include_program) = get_include( p_ref_scan = ref_scan ).
DATA(line_in_error)   = get_line_abs( bad_token_number ).
column_in_error       = get_column_abs( bad_token_number ).
error_count           = error_count + 1.
line_as_string        = line_in_error.  "类型转换
"让外界知道出了问题
"你必须告知他们
inform( p_sub_obj_type = c_type_include      "PROG
        p_sub_obj_name = include_program
        p_position     = statement_position
        p_line         = line_in_error
        p_column       = column_in_error
        p_errcnt       = error_count
        p_kind         = c_note"这是一个评论/注释
        p_test         = myname             "是 Michael Caine
        p_code         = lc_code            "虚拟值
        p_suppress     = '”#EC GET_A_LIFE'
        p_param_1      = line_as_string ).
ENDLOOP."语句
ENDMETHOD.
```

代码清单 10-4

自定义检查的代码

### 编写错误消息

此时，如果您在包含所检查问题的示例程序上运行代码检查器检查，那么坏代码确实会显示在代码检查器中，但会附带一条隐晦的消息：“程序 XYZ 不存在。”

这对于分析问题所在帮助不大，因此您需要重新定义 `GET_MESSAGE_TEXT` 方法。在此方法中，您可以在导入参数 `P_CODE` 中传入任何您觉得有用的信息，而想要显示的消息将通过导出参数 `P_TEXT` 传出。

在本例中，我们只是传入了一个虚拟值“0001”，它将作为诊断消息之前的消息编号出现在报告中。生成的诊断文本将是一条消息，大意是程序员不应使用 `SY-SUBRC IS INITIAL`。这里不需要做任何特别的事情。在代码检查器中，如果开发人员对 ATC 检查消息的简短文本感到困惑，并希望获得额外信息，他们可以随时按下蓝色信息图标，获取整个类的文档。

由于消息是硬编码的，代码清单 10-5 看起来并不令人印象深刻。在实际应用中，我会使用文本符号或通过 `MESSAGE INTO` 语句设置错误文本，以便该文本可以翻译成其他语言。

```
METHOD get_message_text.
  p_text = '首选 SY-SUBRC = 0 而非 SY-SUBRC IS INITIAL'.
ENDMETHOD.                          "GET_MESSAGE_TEXT
```

代码清单 10-5

定义代码检查器消息

尽管如此，结果会按预期显示，如图 10-7 所示。在此情况下，结果显示在“信息”列中，因为之前我们在代码清单 10-4 中将 `C_NOTE` 传递给了参数 `P_KIND`。如果我们传递的是 `C_ERROR`，那么它就会出现在红色列中。

![../images/501950_1_En_10_Chapter/501950_1_En_10_Fig7_HTML.jpg](img/501950_1_En_10_Fig7_HTML.jpg)

图 10-7

自定义检查显示在代码检查器中



### 将类添加到 SCI 检查列表中

在 SCI 事务中，你现在可以让新检查可被“消费”；也就是说，将其激活，以便开发者能够将你的新检查添加到他们的默认代码检查器变式中。

这仅需通过 *Code Inspector ➤ Management of ➤ Tests* 菜单路径调出 SCI 中的检查列表，找到你的类别和检查类，然后勾选它们左侧的复选框即可，如图 10-8 所示。

![../images/501950_1_En_10_Chapter/501950_1_En_10_Fig8_HTML.jpg](img/501950_1_En_10_Fig8_HTML.jpg)

**图 10-8** 激活自定义检查类

当你按下保存时，系统会要求你选择一个传输请求来存储刚才所做的更改。这对我来说一直毫无意义——你要把这个更改传输到哪里去呢？你只在开发系统中执行这些检查。

无论如何，完成该更改后，当你创建或维护一个“检查变式”时，新的检查类别和检查就会出现在事务 SCI 中，如图 10-9 所示。

![../images/501950_1_En_10_Chapter/501950_1_En_10_Fig9_HTML.jpg](img/501950_1_En_10_Fig9_HTML.jpg)

**图 10-9** 将新检查添加到默认检查变式中

至此，工作就完成了——此后，当你对任何 Z 代码运行代码检查器时，你的新检查都会被考虑在内。

## Eclipse 中 ABAP 的自定义检查

现在是时候再次讨论 Eclipse（ADT）中的 ABAP 了。乍一看，这似乎有点前言不搭后语，但请耐心听我讲。

正如你所见，如果有某种你不喜欢的糟糕编码实践，你可以编写一个自定义的 ATC 检查来查找该问题并高亮显示它。其理念是开发者会运行所有 ATC 检查，并在看到检查结果时足够重视并采取行动；也就是说，手动修改代码。

正如你在本书中看到的，许多开发者根本懒得这样做。为什么呢？因为这很枯燥，是件苦差事，有点像*艰苦的工作*。他们从未考虑过，不修复代码日后会给他们（或其他人）带来比最初修复代码多出百倍的工作量。

因此，如果程序员真的很懒（我认为所有优秀的程序员都是如此），那么他们就会希望避免因不修复问题而导致的所有额外工作。理想情况下，当 ATC 检查发现此类问题时，他们会盯着屏幕说：“我希望这个问题能消失”，然后——嘿，变！——代码就会神奇地自我修复，而无需开发者实际动手。

令人惊讶的是，在 ADT 环境中，这实际上是可行的。在本书前面，你已经读到了两个所谓快速修复的例子，当你遇到某个特定问题时，按下 CTRL + F1，问题就消失了。

- 在阅读第 2 章关于 TDD 的内容时，你看到了如何只需编写一个对（尚不存在的）方法的调用，快速修复就会自动为你创建该方法的定义和实现——甚至根据方法调用中使用的变量正确键入签名中的变量。
- 在第 8 章讨论 S/4HANA 中的代码时，你看到了如何对整个代码库运行 ATC 检查，并一键同时修复特定问题（例如 `ORDER BY` 问题）的每一个实例。正常情况下，可能有数千个地方需要你手动修改代码。

整个 Eclipse 框架基于插件运行。ADT 本身就是一个大型插件，每个版本都会提供更多“快速修复”（不过具体有哪些可用，也取决于你的 ABAP 后端版本）。

编写 ABAP 插件不仅仅是 SAP 员工的工作。目前已经有六到七个用于 ADT 的开源 ABAP 插件。每年都有更多插件问世，当然它们也随着版本迭代而变得更好。就本章而言，最相关的是 ABAP 开发者 Lukasz Pegiel 开发的“ABAP Quick Fixes”：

[`https://marketplace.eclipse.org/content/abap-quick-fix`](https://marketplace.eclipse.org/content/abap-quick-fix)

进入 Eclipse，选择菜单选项 *Help* `=>` *Eclipse Marketplace*，然后搜索 *ABAP* 一词。会显示一个类似于图 10-10 的结果列表。

![../images/501950_1_En_10_Chapter/501950_1_En_10_Fig10_HTML.jpg](img/501950_1_En_10_Fig10_HTML.jpg)

**图 10-10** 开源 ADT 插件

只需点击 Install 或 Update 即可完成——新的快速修复将自动开始出现。

举个例子：30 年前，清单 10-6 中的 ABAP 语句是很常见的。

```
MOVE 'EQ' TO S_WERKS-OPTION.
```

**清单 10-6** `MOVE` 语句

然而，`MOVE` 语句在大约 2000 年时就已过时。每个人都应该立即停止使用它，但他们并没有，结果在世界各地的各种 ABAP 代码中，这个语句可能被使用了数百万次。你确实需要更改所有这些代码（因为最终过时的语句会在新的 ABAP 版本中导致语法错误），但这很枯燥，而且看不到明显的好处。

但是，在安装开源“ABAP Quick Fix”后，当检测到这样的 `MOVE` 语句时，你可以选择自动将其更改为“直接赋值”，修复后的代码如清单 10-7 所示。

```
S_WERKS-OPTION = 'EQ'.
```

**清单 10-7** 修正后的 `MOVE` 语句

因此，为 `IS INITIAL` 短语编写一个自定义的 ATC 检查固然很好，但如果你能编写自己的 ADT 插件来查找此类情况并实现快速修复，那岂不是更好？遗憾的是，这超出了本书的范围——毕竟你不是用 ABAP 来编写 Eclipse 插件——但互联网上有大量文档介绍如何进行此类练习；本章末尾你会找到两个链接。

作为一项智力练习，我挑选了一个现有的快速修复，并思考它是否可以做得更好。目前，如果你的程序中多次出现相同的代码块，你可以选中其中一个块，高亮它，然后使用快速修复将该代码提取到它自己的方法中。然后，你需要手动将所有其他相同的代码块替换为你的新方法。

我突然想到，既然存在一个开源 ATC 检查来识别此类重复代码块，那么也许可以更进一步，开发一个 ADT 插件来用新方法自动替换所有这些块。然后，如果敢想的话，如果这能在多个程序之间工作呢？

我问了那个 ATC 检查的作者这是否可能，他说——理论上——是可能的。我说这正是我想知道的。半小时后，他回复我说，在让这个东西在现实中运作起来之前，他无法安下心来。在撰写本文时，还没有这样的插件——但这个故事的重点是，一切皆有可能。在这个领域，你能取得的成就不受技术限制，而完全受限于你的想象力。



## 总结

前面的章节都聚焦于如何利用现有工具和方法提升 ABAP 代码质量。作为本书的收尾，你了解到了超越此范畴的可行途径。

首先，你看到了 SAP 内外的开发者如何通过创建开源项目来建立自己的 ATC 检查，从而拓展当前可实现的范围。接着，你通过一个详细示例学习了如何创建自定义 ATC 检查。

最后，你进一步了解到如何通过使用`ABAP in Eclipse (ADT)`编写插件，不仅能够查找你想发现的任何问题，还能自动进行修正。

## 推荐阅读

创建`ABAP in Eclipse (ADT)`插件（Christian Drumm）：

[`https://blogs.sap.com/2014/08/27/creating-a-abap-in-eclipse-plug-in-using-the-adt-sdk/`](https://blogs.sap.com/2014/08/27/creating-a-abap-in-eclipse-plug-in-using-the-adt-sdk/)

创建 ADT 插件的代码片段（Matthew Billingham）：

[`https://blogs.sap.com/2020/06/05/a-few-code-snippets-while-developing-an-adt-plugin/`](https://blogs.sap.com/2020/06/05/a-few-code-snippets-while-developing-an-adt-plugin/)


好的，作为一名高级文档工程师和翻译员，我将根据您的注意事项和示例，将给定的英文文本翻译成中文。


