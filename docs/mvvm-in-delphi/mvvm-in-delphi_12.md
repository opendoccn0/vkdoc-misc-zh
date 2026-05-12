# 3. MVVM 作为设计理念

在上一章中，我们采用一体化方式开发了 `POSApp`。我们将通过审视视图并考虑哪些功能应保留在视图中、哪些功能将由 ViewModel 和 Model 交付，来开始将应用程序转换为 MVVM 架构。我从视图开始探索 MVVM 模式，但这并非必须；你也可以从 Model 或 ViewModel 开始设计。此处，我们以视图为起点，因为这样更容易展示如何在 MVVM 领域中设计应用程序的方法。

**注意**

你对 MVVM 模式越熟悉，就越容易先设计出 ViewModel。ViewModel 充当 Model 和 View 之间的桥梁，允许大型项目中的不同团队独立并行工作，而不会偏离重点。例如，你可能有一组开发人员负责应用程序的 Model 和 ViewModel，另有一位设计师负责用户界面和体验，而后者无需等待开发人员完成应用程序的重要部分。

## MainScreen 的视图

`POSApp` 的主屏幕非常简单。它包含一些静态标签、一个用于打开发票表单的按钮，以及一个显示更新后销售额的标签。最明显应归属于 ViewModel 或 Model 的元素是总销售额。我们将总销售额的可视化映射到 ViewModel 中的一个属性，该属性再通过函数从 Model 本身获取值。图 3-1 展示了这一关系。目标是创建一个尽可能精简、不包含定义视图逻辑和视图状态的元素的视图。因此，我们将静态标签的文本和按钮的文本视为参数化内容（例如，在需要翻译的应用程序中），并将它们映射到单独的字段和属性。

![A371064_1_En_3_Fig1_HTML.jpg](img/A371064_1_En_3_Fig1_HTML.jpg)

**图 3-1.** MVVM 方法中的主屏幕

请按照以下步骤操作：

1. 创建一个新文件夹来存放新版本的 `POSApp`，命名为 `POSAppMVVM`。在此文件夹内，创建三个新文件夹，分别命名为 `Models`、`ViewModels` 和 `Views`。
2. 在 Delphi 中创建一个新的多设备应用程序（空白应用程序），将新单元保存为 `Views` 文件夹中的 `Views.MainForm`，将项目保存到 `POSAppMVVM` 文件夹中并命名为 `POSAppMVVM`，然后将项目组保存到 `POSAppMVVM` 文件夹中并命名为 `POSAppMVVMProjectGroup`。
3. 转到 `MainForm` 的设计选项卡，按照上一章的方法添加表单组件（请参考图 2-4）。这次，为标签使用占位文本（我们稍后将从 ViewModel 获取实际值）。

**提示**

为了方便起见，本书代码中包含了 `MainForm` 空白版本的 `Views.ModelForm.fmx` 和 `Views.ModelForm.pas` 文件。它们位于 `Thin Forms` 文件夹中。你可以将它们导入到空项目中（使用图 2-5 中的菜单和“添加”选项），而无需从头创建组件。

表单的设计器和 IDE 环境的项目管理器应显示为类似于图 3-2 的样子。请注意，右侧边栏中的表单文件位于 `Views` 文件夹中。这有助于我们在开发项目时保持文件组织有序。

![A371064_1_En_3_Fig2_HTML.jpg](img/A371064_1_En_3_Fig2_HTML.jpg)

**图 3-2.** IDE 主窗口

## MainScreen 的 Model

如讨论所述（见图 3-1），MainForm 的 Model 提供两个函数。请记住，Model 现在负责访问所有数据源，并执行所有必要操作以向 ViewModel 提供数据。

1. 创建一个新单元，并将其保存为 `Models` 文件夹中的 `Model.Main.pas`。
2. 你需要第一个版本 `POSApp` 中的 `Declarations.pas` 和 `Database.pas` 单元。复制原始文件并将它们粘贴到 `Models` 文件夹中。然后，将这些单元添加到项目中。为了保持一致性，你可以将文件重命名为 `Model.Declarations` 和 `Model.Database`，但这并非必须。如果决定重命名，你也需要更改单元声明。
3. 创建一个新单元，并将其保存为 `Model.Main.pas`。

根据计划，我们需要能够检索组件的标签。我们可以为每个标签创建单独的函数，但我们将采用更简单的方法。我们将创建一个记录（record），并用所需的值填充它。我们还需要检索更新后的总销售额，这个任务最初是在 `MainForm` 中完成的。

加载 `Model.Declarations` 单元，并声明以下记录。`Title` 字段保存 `LabelTitle` 组件的标题；`IssueButtonCaption` 引用 `ButtonInvoice` 的文本；`TotalSalesText` 用于 `LabelTotalSales` 元素。

![A371064_1_En_3_Figa_HTML.gif](img/A371064_1_En_3_Figa_HTML.gif)

切换到 `Model.Main` 单元，并添加以下代码。你需要在 `uses` 子句中声明 `Model.Declarations`、`Model.Database` 和 `System.SysUtils` 单元。

现在，你可以添加 `GetTotalSales`，这是该单元的最后一个函数。这是对 `Model.Database` 单元中相应函数的简单引用。

![A371064_1_En_3_Figc_HTML.gif](img/A371064_1_En_3_Figc_HTML.gif)

![A371064_1_En_3_Figb_HTML.gif](img/A371064_1_En_3_Figb_HTML.gif)

## MainScreen 的 ViewModel

如第 1 章所述，ViewModel 可以直接访问 Model。创建一个新单元，并将其保存为 `ViewModels` 文件夹中的 `ViewModel.Main.pas`。我们将构建接收来自 Model 的数据，并将其转换为对视图有意义的（视图逻辑/视图状态）信息的代码。

![A371064_1_En_3_Fige_HTML.gif](img/A371064_1_En_3_Fige_HTML.gif)

![A371064_1_En_3_Figd_HTML.gif](img/A371064_1_En_3_Figd_HTML.gif)

我们可以通过将视图链接到 ViewModel 来继续推进。打开 `View.MainForm` 表单，并包含以下代码片段。

![A371064_1_En_3_Figg_HTML.gif](img/A371064_1_En_3_Figg_HTML.gif)

![A371064_1_En_3_Figf_HTML.gif](img/A371064_1_En_3_Figf_HTML.gif)

我创建了两个方法（`UpdateLabels` 和 `UpdateTotalSalesFigure`）来刷新图形元素。虽然我可以直接将代码包含在 `SetViewModel` 中，但保持代码分离有几个实用的原因，这在下一章中会变得更为明显。

## 创建类

如果你编译并执行项目，只会看到带有“占位”标签的主表单。这是因为我们尚未为 ViewModel 和 Model 创建类。如第一章所述，关于应该先创建 MVVM 结构的哪一部分，存在不同的方法。在此例中，为了简单起见，我将在创建视图之后创建 ViewModel 和 Model，因为我们已经在 `MainForm` 中。当我们创建 `InvoiceForm` 时，出于演示目的，将采用另一种方法。

在 `MainForm` 的 `OnCreate` 和 `OnDestroy` 事件中编写以下代码。

![A371064_1_En_3_Figi_HTML.gif](img/A371064_1_En_3_Figi_HTML.gif)

![A371064_1_En_3_Figh_HTML.gif](img/A371064_1_En_3_Figh_HTML.gif)



## 代码工作原理

当创建`MainForm`时，`OnCreate`事件会创建`TMainModel`的新实例。随后，它会创建一个新的 ViewModel 类（`fViewModel`），并将 Model 赋值给 ViewModel。最后，将 ViewModel 附加到 View 上，从而完成 M-VM-V 的链条（见图 3-3）。你可能会注意到代码中的一个细节：`mainModel`变量是`FormCreate`过程中的局部变量，但即使该过程结束，它仍然存在。这是因为我们将`mainModel`链接到了一个在`MainForm`（`fViewModel`）整个生命周期内都存在的变量上。

![A371064_1_En_3_Fig3_HTML.jpg](img/A371064_1_En_3_Fig3_HTML.jpg)

**图 3-3.** `POSApp`中类的创建顺序

### 在主窗体外部创建 ViewModel 和 Model

正如你所注意到的，我们在窗体内部完成了 ViewModel 和 Model 类的全部创建工作。这种做法受到一些 MVVM 爱好者的批评，理由是让所有元素都位于 View 中并不符合 MVVM 原则，并且以这种方式将各部分紧密耦合在一起，会给测试带来困难。我的观点是，这种情况只有在设置应用程序的主窗体时才会出现。关于元素分离的争论，我们仅仅是在窗体的一个过程中创建了类，而窗体本身并不直接与 ViewModel 或 Model 交互，通信遵循了 MVVM 的逻辑。尽管如此，我还是会展示如何从 View 外部来创建 ViewModel 和 Model。

1.  将`POSAppMVVMProjectGroup`及其所有文件以不同的名称保存到另一个文件夹。本书附带的代码将文件夹和项目组命名为`POSAppMVVMMainForm`。
2.  打开`View.MainForm`，删除`FormCreate`过程。
3.  执行`POSApp`。你应该会看到显示着“虚拟”标签和标题的主屏幕。

我们将在创建主窗体之前创建 ViewModel 和 Model 类。

1.  进入“项目” ➤ “选项” ➤ “窗体”菜单，将`MainForm`从“自动创建窗体”列表移动到“可用窗体”列表中，正如你在上一章中所做的那样（回顾图 2-7）。
2.  如果你使用的是本书的代码，请在项目管理器面板中选择`POSAppMVVM.exe`或`POSAppMVVMMainForm.exe`。打开`.exe`文件的源码（从图 2-5 所示的菜单中选择“查看源码”）或按`Ctrl+V`。
3.  输入以下代码行：

![A371064_1_En_3_Figj_HTML.gif](img/A371064_1_En_3_Figj_HTML.gif)

在图形化展示中，类和窗体的创建顺序如图 3-4 所示。在此情况下，`MainForm`单元非常简单，仅包含用于更新总数标签的代码。

![A371064_1_En_3_Fig4_HTML.jpg](img/A371064_1_En_3_Fig4_HTML.jpg)

**图 3-4.** 在`MainForm`外部创建类的顺序

### 关于代码的说明

在为实现`MainForm`的 MVVM 模式而开发的代码中，有几点需要注意。

1.  `Model.Main`和`View.MainForm`的实现都非常轻量。
2.  `ViewModel.Main`负责数据呈现给视图的方式。`GetLabelsText`函数处理默认值，`GetTotalSalesValue`函数则格式化从模型检索到的销售数据。
3.  你可能会好奇我为何不直接在窗体中设置标题，而要大费周章地从模型中获取标签。尽管在这个应用中看起来是件小事，但这正是一个挑战我们看待窗体方式的好机会。例如，考虑一下如果要求提供在运行时更改界面语言的能力，你将如何更改设计。采用这种设计，你只需转到模型单元，在`GetMainFormLabelsText`函数中添加几行代码即可获取翻译后的文本。
4.  承接上一点，现在视图与可视化元素的文本完全分离。这意味着你可以将窗体文件发送给熟悉 Delphi 的用户界面设计师（注释掉用于类创建和数据检索的代码行），他们可以为你完成所有的可视化工作。他们甚至可以按照他们认为最适合工作流程的方式重新排列组件。当你收到返回的文件时，你只需要取消代码中所有相关行的注释即可。
5.  本例通过定义属性，在相关类中暴露了 Model 和 ViewModel。同样，我也可以使用`SetModel`（在`ViewModel.Main`中）和`SetViewModel`（在`View.MainForm`中）来达到相同的效果（在这种情况下，这两个方法都应声明为 `public`）。属性允许创建流畅接口，你可以直接编写`mainViewModel.Model:=mainModel;`，而无需调用过程`mainViewMode.SetModel(mainModel);`。除此之外，并没有其他实际的好处，因此可以认为这是个人偏好问题。
6.  通过声明`TMainViewModel`，并将 ViewModel 和 Model 分别设置给窗体和 ViewModel，我们实现的是高度的隔离性，从而也实现了 ViewModel 和窗体类的可重用性。这就是所谓的依赖注入的一个例子。它允许程序员在运行时修改类所需的任何变量（依赖项）。例如，如果需要，你可以在不关闭主窗体或重启应用程序的情况下更改其 ViewModel。
7.  如果我们想控制主窗体中标签的颜色，我们必须在 ViewModel 中创建一个新字段，并且`GetTotalSalesValue`将设置其值。Model 和 View 将无需知道我们如何确定标签的颜色，从而将视图逻辑和视图状态与视图本身分离开来。

### 我们是如何转换 MainScreen 的

至此，我们已将`MainScreen`转换为遵循 Model-ViewModel-View 范式。图 3-5 解释了我们遵循的步骤。

![A371064_1_En_3_Fig5_HTML.gif](img/A371064_1_En_3_Fig5_HTML.gif)

**图 3-5.** 代码转换为 MVVM

1.  我们从`MainScreen`窗体（视图）开始。我们识别出可视化元素，并决定不能在窗体中保留任何决定可视化元素内容的代码。相反，我们在视图中保留的唯一代码只是将任何值传递给适当的可视化元素（控件）。因此，我们需要移除`UpdateTotalSales`方法中决定视图状态和视图逻辑的部分。初始化值属于视图状态，格式化值属于视图逻辑。
2.  第一步的操作意味着我们需要一个“地方”来格式化和初始化总销售额。显而易见的场所就是 ViewModel。ViewModel 决定了视图状态和视图逻辑如何实现。因此，ViewModel 格式化`TotalSalesValue`并提供对视图的访问。我们将代码从原始的`UpdateTotalSales`移到了 ViewModel 中名为`TotalSalesValue`的方法下。
3.  剩下的就是初始化并随后更新传递给视图的值。这是 Model 的工作。全新的独立方法（`GetLabelsText`和`GetTotalSales`）出现在 Model 中。

### 总结

在本章中，我们转换了应用程序的第一个窗体，使其遵循 MVVM 原则。图 3-5 及其说明概括了我们实现这一转换所遵循的步骤。你可以将其视为一种方法论的第一部分，该方法论使我们能够处理单体应用。在我们继续转换`POSApp`的第二个窗体之前，需要开发一些工具来建立对 MVVM 元素的双向访问。下一章将讨论这些工具。



