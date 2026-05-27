# 4. 双向通信

请花点时间回顾一下到目前为止为 `POSApp` 开发的代码。特别是，尝试识别视图、视图模型和模型之间进行通信的方式。然后考虑图 3-4 以及初始标签标题的获取方式。根据此图以及第 1 章中对 MVVM 模型布局的描述，我们可能会注意到，由于每个组件对该布局中其他组件的了解有限，因此每个组件都通过单向的方式与下一个组件通信。视图知道视图模型，但视图模型对视图一无所知。同样，视图模型知道模型，但反之则不然。到目前为止，这种设计在 `POSApp` 中一直运行良好，因为我们只是想要获取标签的值。

但是，如果我们回过头来运行第 2 章中开发的 `POSApp` 版本，就会注意到，每当成功开出一张新发票时，`MainScreen` 中的“总销售额”数据都会更新。这意味着，除了 MVVM 模型描述的、源自视图的现有通信通道之外，还需要一个最终能传递到视图的通信通道（见图 4-1）。在这种情况下，我们如何满足这种双向通信的需求呢？

![A371064_1_En_4_Fig1_HTML.jpg](img/A371064_1_En_4_Fig1_HTML.jpg)
图 4-1. 双向通信需求

## 提供者-订阅者 (ProSu) 框架

解决这一新挑战有许多可接受的方法。我们可以在 `InvoiceForm` 的视图中创建一个变量甚至是一个属性，并将其直接链接到 `MainScreenForm`（`LabelTotalSalesFigure`）中表示“总销售额”数据的标签。然后，在 `InvoiceForm` 关闭之前，它会用新值更新 `LabelTotalSalesFigure`。虽然这是一种常见的方法，但我们将在这里选择放弃，因为这会在两个元素之间建立紧密的耦合，从而留下强依赖性。相反，我们将转向实现不同（且未知）数量元素之间更松散耦合的模式。

本节我们将研究的模式通常被称为观察者模式。这是一种在松散耦合的对象之间进行的状态变更的一对多通信。该模式在各种资料中都得到了深入研究，最著名的是 Gamma 等人（1994 年）的著作。图 4-2 展示了该模式。在这种模式中，一个充当消息提供者（也称为发布者）的类将消息发送给多个类（观察者）。对所传输消息的解释以及由此采取的行动路径，完全是观察者的职责。

![A371064_1_En_4_Fig2_HTML.jpg](img/A371064_1_En_4_Fig2_HTML.jpg)
图 4-2. 提供者-订阅者设计模式

为了满足我们的需求，我们将开发自己的实现，而不是使用现成的。我们不应将此视为限制；如果您熟悉其他实现方式，请随意使用。

我们将这个版本称为 ProSu 框架（提供者-订阅者）。由于一些不属于本书和本章范围的诸多原因，实现该模式的一个非常高效且灵活的方法是使用接口。

> **注意：** 接口就像一个包含定义明确的过程和函数的类，但不提供这些方法的实现；相反，它作为一个蓝图，指示我们在使用该接口的类中应该看到哪些过程和函数。接口在真实的类中实现，并且允许在 Delphi 中实现多重继承类。如果您需要复习接口的相关主题，请查阅 Delphi 附带的文档，或参考以下资源（DocWiki, 2015）。

让我们回到 `PosAppMVVMMainForm` 项目。ProSu 单元将为我们的应用程序提供支持。为了保持良好的代码整洁度，我们将把它们放在单独的文件夹中。

1. 转到我们保存项目和项目组的文件夹。

2. 创建一个名为 `SupportCode` 的新文件夹。

图 4-3 总结了 ProSu 框架的工作方式。任何需要遵循提供者消息的类（订阅者）都通过使用提供者的 `Subscribe` 方法向其订阅（步骤 1）。每当提供者想要提醒订阅者时，它会使用 `NotifySubscriber` 方法发出信号（步骤 2）。

![A371064_1_En_4_Fig3_HTML.jpg](img/A371064_1_En_4_Fig3_HTML.jpg)
图 4-3. 提供者-订阅者实现细节

此方法在订阅者端调用 `UpdateSubscriber` 方法（步骤 3）。您会注意到，在图 4-3 中，订阅者具有一个 `UpdateMethod` 属性和一个 `SetUpdateSubscriberMethod`。这是因为我们希望订阅者类能够适应代码中的任何类（对于提供者类也是如此）。这意味着，订阅者用来响应提供者信号的实际方法不是预先已知的，而是依赖于类的。`SetUpdateSubscriberMethod` 和 `UpdateMethod` 提供了一种实现此功能的方法，正如我们将在接下来的代码中看到的那样。总的来说，该框架对未知类的这种适应性是建立在接口的灵活性之上的。现在，让我们深入了解代码。

在 `POSAppMVVMMainForm` 项目中，添加一个名为 `Model.ProSu.Interfaces.pas` 的新单元。（还记得吗？我曾说过我们会尽量保持代码整洁。）将该单元保存在我们之前创建的 `SourceCode` 文件夹中。然后，添加以下代码。

![A371064_1_En_4_Figa_HTML.gif](img/A371064_1_En_4_Figa_HTML.gif)

此单元定义了该框架的接口。按照创建 `Model.ProSu.Interfaces.pas` 单元时的相同步骤，使用以下代码创建一个名为 `Model.ProSu.Provider.pas` 的新单元：

![A371064_1_En_4_Figc_HTML.gif](img/A371064_1_En_4_Figc_HTML.gif)

![A371064_1_En_4_Figb_HTML.gif](img/A371064_1_En_4_Figb_HTML.gif)

我们定义了 `ProSuProvider` 类，它实现了 `IProviderInterface` 并代表提供者。我们需要一种方法来跟踪订阅者，我们将通过引入一个私有的 `TList` 变量来实现这一点。然后，我们通过操作 `TList<T>` 属性来实现 `Subscribe`、`Unsubscribe` 和 `NotifySubscribers` 方法。`Subscribe` 将一个接口化的订阅者添加到列表中，`Unsubscribe` 将其移除，而 `NotifySubscribers` 则调用订阅者的 `UpdateSubscriber` 方法。除此之外，`Create` 和 `Destroy` 方法负责管理 `fSubscriberList`。

框架的最后一部分涉及订阅者。我们需要像之前一样再创建一个单元（`Model.ProSu.Subscriber.pas`），并按照以下代码实现它。订阅者单元直接明了且简单。

```
unit Model.ProSu.Subscriber;
interface
uses Model.ProSu.Interfaces;
type
TProSuSubscriber = class (TInterfacedObject, ISubscriberInterface)
private
fUpdateMethod: TUpdateSubscriberMethod;
public
procedure UpdateSubscriber (const notifyClass: INotificationClass);
procedure SetUpdateSubscriberMethod (newMethod: TUpdateSubscriberMethod);
end;
implementation
{ TProSuSubscriber }
procedure TProSuSubscriber.SetUpdateSubscriberMethod(
newMethod: TUpdateSubscriberMethod);
begin
fUpdateMethod:=newMethod;
end;
procedure TProSuSubscriber.UpdateSubscriber(const notifyClass: INotificationClass);
begin
if Assigned(fUpdateMethod) then
fUpdateMethod(notifyClass);
end;
end.
```

## 双向通信（再探）

我们开发 ProSu 框架是为了满足之前发现的需求：视图（`MainForm`）除了能主动与 ViewModel 通信外，还需要能接收通知。观察者模式正好实现了这一点；它允许视图从 `InvoiceForm` 接收通知以更新总销售额数据。

让我们看看这是如何工作的。我们将使用一个简单的表单来模拟打印发票的功能，并研究如何让 `MainForm` 更新销售额数据。完整代码可在本书文件中的 `POSAppMVVMMainFormTest` 文件夹内找到。

1. 在 `POSAppMVVMMainForm` 项目中添加一个新表单，将名称改为 `TestPrintInvoiceForm`，并将其保存在 `Views` 文件夹中，文件名为 `View.TestPrintInvoice.pas`。

2. 添加一个新按钮（`TButton`），将其重命名为 `ButtonPrintInvoice`，并将 `text` 属性改为“Print Invoice”。此按钮的目的是模拟完成发票的过程（类似于我们在 `InvoiceForm` 中的操作）。`TestPrintInvoice` 按钮将使用新的更新后销售额数据通知 `MainForm`，并关闭 `TestPrintInvoiceForm`。

3. 目前阶段，`TestPrintInvoiceForm` 的设计以及 `ButtonPrintInvoice` 的属性并不重要。

4. 根据图 4-1 和图 4-3，我们可以进行对比，将 `MainForm` 指定为观察者角色，将 `TestPrintInvoiceForm` 指定为提供者角色，以便在 ProSu 范式下将这两个表单联系起来。

切换到 `TestPrintInvoiceForm` 的代码视图，声明一个 `private` 变量为 `IProviderInterface`，并将其作为只读属性暴露出去。然后，在 `FormCreate` 事件中添加以下代码。我们还需要将 `Model.ProSu.Interfaces` 和 `Model.ProSu.Provider` 单元添加到 `uses` 子句中。

```
interface
uses
..., Model.ProSu.Interfaces, Model.ProSu.Provider;
type
TTestPrintInvoiceForm = class(TForm)
...
procedure FormCreate(Sender: TObject);
private
fProvider: IProviderInterface;
public
property Provider: IProviderInterface read fProvider;
end;
implementation
uses Model.ProSu.Provider;
procedure TTestPrintInvoiceForm.FormCreate(Sender: TObject);
begin
fProvider:=TProSuProvider.Create;
end;
```

我们不需要在 `FormDestroy` 事件中释放 `fProvider`，因为接口会管理它们自身的生命周期。作为最后一步，我们需要在 `PrintInvoice` 按钮的 `OnClick` 事件中编写代码。该事件将使用 `fProvider` 来更新订阅者。基本上，我们需要告知订阅者的信息包含两部分：更新总销售额标签，并提供新的总销售额值。

为了实现这一点，我们需要查看 `Model.ProSu.Interfaces` 单元中 `NotifySubscribers` 方法的声明。该方法的声明显示，我们只能传递一个 `INotificationClass` 接口参数。这相当幸运，因为该接口的实现是完全抽象的。考虑到接口的灵活性，`INotifcationClass` 声明告诉我们的是：我们可以向订阅者传递任何我们需要的类，只要该类实现了 `INotificationClass` 接口（该接口定义本身是空的）。

在项目中添加一个新单元，将其保存在 `SupportCode` 文件夹中，并命名为 `Model.ProSu.InterfaceActions`。此单元将为任何我们希望订阅者执行的操作提供引用。将以下代码添加到这个新单元中。

```
unit Model.ProSu.InterfaceActions;
interface
type
TInterfaceAction = (actUpdateTotalSalesFigure);
TInterfaceActions = set of TInterfaceAction;
implementation
end.
```

在这个单元中，我们只做了一件事：声明可供订阅者使用的操作。目前，我们只有一个操作（`UpdateTotalSalesFigure`），但后续章节将引入更多操作。我们还声明了一组操作（`set`），以便订阅者可以通过提供者的一次调用执行多个操作。

现在我们需要声明通知类。打开 `Model.Declarations` 单元，添加对 `Model.ProSu.InterfaceActions` 和 `Model.ProSu.Interfaces` 单元的引用，并声明以下类。

![A371064_1_En_4_Figd_HTML.gif](img/A371064_1_En_4_Figd_HTML.gif)

回到 `TestPrintInvoiceForm`，实现 `ButtonPrintInvoice` 的 `OnClick` 事件。我们还需要添加 `Model.Declarations` 和 `Model.ProSu.InterfaceActions` 单元。

```
interface
...
type
TTestPrintInvoiceForm = class(TForm)
...
procedure ButtonPrintInvoiceClick(Sender: TObject);
private
...
public
...
end;
...
implementation
...
uses ..., Model.Declarations, Model.ProSu.InterfaceActions;
procedure TTestPrintInvoiceForm.ButtonPrintInvoiceClick(Sender: TObject);
var
tmpNotificationClass: TNotificationClass;
begin
tmpNotificationClass:=TNotificationClass.Create;
try
tmpNotificationClass.Actions:=[actUpdateTotalSalesFigure];
tmpNotificationClass.ActionValue:=Random(1300);
fProvider.NotifySubscribers(tmpNotificationClass);
finally
tmpNotificationClass.Free;
end;
end;
```

现在是时候测试 ProSu 框架是否生效了。打开 `View.MainForm` 单元，声明一个新的 `private` 变量，以指明此表单在 ProSu 领域中扮演订阅者的角色。

```
interface
uses
..., Model.ProSu.Interfaces;
type
TMainForm = class(TForm)
...
private
...
fSubscriber: ISubscriberInterface;
...
public
...
end;
...
implementation
...
uses
Model.ProSu.Subscriber;
procedure TMainForm.FormCreate(Sender: TObject);
...
begin
...
fSubscriber:=TProSuSubscriber.Create;
end;
```

创建 `ButtonInvoice` 的 `OnClick` 事件，并添加以下代码。该代码会创建 `TestPrintInvoiceForm`，并将 `MainForm` 订阅到该表单。

![A371064_1_En_4_Fige_HTML.gif](img/A371064_1_En_4_Fige_HTML.gif)

如果我们编译并执行 `POSAppMVVM`，我们将能够打开多个测试表单。但是，当我们按下“Print Invoice”按钮时，不会看到总销售额标签被更新。这是因为，到目前为止，我们只是通知了订阅者（`MainForm`）有关销售额值的变更，但并未在 `MainForm` 中处理这个信号。实际上，我们在信号处理上还差一步。表单尚未意识到有待处理的消息。这就是我们接下来要修复的问题。

当我们开发 `IProSuSubscriber` 接口和 `TProSuSubscriber` 类时，我们实现了 `SetUpdateSubscriberMethod` 方法。这个方法将帮助我们解决当前面临的问题。我们需要在订阅者（`MainForm`）中声明一个过程，并将其传递给提供者；然后，当需要传递消息时，提供者只需调用这个方法即可。

在 `View.MainForm` 单元中，声明 `NotificationFromProvider` 过程，并将其传递给提供者。

![A371064_1_En_4_Figf_HTML.gif](img/A371064_1_En_4_Figf_HTML.gif)

现在，我们开发 `NotificationFromProvider` 方法来更新总销售额标签。

# ProSu 框架与 MVVM 架构

```
procedure TMainForm.NotificationFromProvider(
const notifyClass: INotificationClass);
var
tmpNotifClass: TNotificationClass;
begin
if notifyClass is TNotificationClass then
begin
tmpNotifClass:=notifyClass as TNotificationClass;
if actUpdateTotalSalesFigure in tmpNotifClass.Actions then
LabelTotalSalesFigure.Text:=format('%10.2f',[tmpNotifClass.ActionValue]);
end;
end;
```

我们首先将 `notifyClass` 转换为 `TNotificationClass`（类型转换），然后向提供程序检查所需的操作。如果操作是 `actUpdateTotalSalesFigure`，我们就更新“总销售额”标签。编译并运行应用程序，打开几个发票表单并点击“打印发票”按钮。您应该能够看到主表单中的总销售额在变化。

`注意`

我们处理提供程序消息的方式违反了 MVVM 设计，因为我们跳过了从 ViewModel 获取值的步骤。通常情况下，我们应该调用 `UpdateTotalSalesFigure` 方法。但我们没有这样做，因为目的是测试 ProSu 框架，并确认消息可以传递回视图。在后续内容中，我们将恢复使用 ViewModel。

我们已经测试了 ProSu 框架，现在掌握了在视图和 ViewModel 之间以及 ViewModel 和模型之间建立双向通信的工具。我们不再需要 `TestPrintInvoiceForm` 单元，因此你可以将其从项目中移除，或者仅删除 `ButtonInvoiceClick` 方法中的代码。在随书附带的代码文件中，你可以加载 `POSAppMVVMInterfaces` 项目。

## 让代码更高效

我们已经建立了组织代码的方式，定义了 MVVM 各元素的不同职责和操作，并建立了多个元素之间的双向通信。在继续将 `InvoiceForm` 转换为 MVVM 模式之前，我将讨论一些能让编码更高效的代码改动。这一步对于 MVVM 并非至关重要，但属于良好实践。它遵循现代代码架构，并且非常适合我们的情况。在下一章中，我们将广泛使用接口。本节将介绍一种代码结构形式，它将实际的类隐藏在单元的实现部分，并通过接口暴露它们。

`注意`

关于接口的优势，你可以查阅许多文章和资料。我推荐阅读这篇文章（Hodges，2016）以及这个关于 S.O.L.I.D 原则的精彩示例（Csaba，2013）。后一篇文章将接口置于软件开发的更广阔背景中。

我们将从 `Model.Database` 单元开始，通过接口暴露 `TDatabase` 类。为此，我们将在单元的接口部分声明一个接口，并将类声明移至实现部分。然后，需要一个函数来访问该类。

1.  打开 `Model.Database` 单元。

2.  将 `TDatabase` 声明移至 `Implementation` 部分。

3.  在单元的 `Interface` 部分，声明此接口。

```
    type
    IDatabaseInterface = interface
    ['{DDE3E13A-0EC5-4712-B068-9B510977CF71}']
    function GetCustomerList: TObjectList;
    function GetCustomerFromName(const nameStr: string): TCustomer;
    function GetItems: TObjectList;
    function GetItemFromDescription(const desc: string): TItem;
    function GetItemFromID(const id: Integer): TItem;
    function GetTotalSales: Currency;
    procedure SaveCurrentSales(const currentSales: Currency);
    end;
```

4.  将 `TDatabase` 的声明部分改为如下：

```
    type
    TDatabase = class (TInterfacedObject, IDatabaseInterface)
```

5.  在 `Interface` 部分，声明以下函数：

```
    function CreateDatabaseClass: IDatabaseInterface;
```

6.  在 `Implementation` 部分，实现 `CreateDatabaseClass` 函数：

```
    function CreateDatabaseClass: IDatabaseInterface;
    begin
    result:=TDatabase.Create;
    end;
```

7.  每次我们需要 `TDatabase` 类时，将声明 `IDatabaseInterface` 并使用 `CreateDatabaseClass`。

8.  打开 `Model.Main` 单元，更改 `fDatabase` 的类型。

![A371064_1_En_4_Figg_HTML.gif](img/A371064_1_En_4_Figg_HTML.gif)

9.  在 `TMainModel.Create` 中，修改创建 `TDatabase` 类的行。你的代码应如下所示：

![A371064_1_En_4_Figh_HTML.gif](img/A371064_1_En_4_Figh_HTML.gif)

10.  接口无需显式释放，因为它们可以管理自身的生命周期。这意味着我们不需要在 `TMainModel` 类的析构函数中使用 `fDatabase.Free` 这一行。你可以删除整个析构方法。

接下来，在 `Model.Main` 单元中，按照第 2 至第 9 步操作，转换 `TMainModel` 类。你的单元现在如下所示：

```
unit Model.Main;
interface
uses Model.Declarations, Model.Database;
type
IMainModelInterface = interface
['{345910DF-654D-43CF-BDE8-E708A9F33624}']
function GetMainFormLabelsText: TMainFormLabelsText;
function GetTotalSales: Currency;
end;
function CreateMainModelClass: IMainModelInterface;
implementation
uses
System.SysUtils;
type
TMainModel = class (TInterfacedObject, IMainModelInterface)
private
fMainFormLabelsText: TMainFormLabelsText;
fDatabase: IDatabaseInterface;
public
function GetMainFormLabelsText: TMainFormLabelsText;
function GetTotalSales: Currency;
constructor Create;
end;
{ TMainModel }
...
function CreateMainModelClass: IMainModelInterface;
begin
result:=TMainModel.Create;
end;
```

我们现在需要更改在项目源代码中使用 `IMainModel` 的方式（在项目管理器中选择 `.exe` 文件，然后按 Ctrl+V）。

![A371064_1_En_4_Figi_HTML.gif](img/A371064_1_En_4_Figi_HTML.gif)

为了适应 `TMainModel` 类的新用法，我们需要修改的最后一段代码位于 `ViewModel.Main` 中。

# 主视图模型的实现与接口重构

```
unit ViewModel.Main;
interface
...
type
TMainViewModel = class
private
fModel: IMainModelInterface;
procedure SetModel (const newModel: IMainModelInterface);
...
public
property Model: IMainModelInterface read fModel write SetModel;
...
end;
implementation
procedure TMainViewModel.SetModel(const newModel: IMainModelInterface);
begin
fModel:=newModel;
end;
```

如果执行 `POSApp`，你应该能在编译过程中不出现任何错误的情况下看到 `MainForm`。你现在可以使用我们迄今为止开发的方法，更改所有已创建的类。此处我不包含所有更改内容，因为它们重复且会占用大量篇幅。你可以在提供的代码 `POSAppMVVMMainFormFullInterfaces` 中找到这些文件的新版本。总之，以下是相对于旧代码的更改。括号中显示了接口的名称和创建该类的函数名称。

### `Model.ProSu.Provider`

1.  将 `TProSuProvider` 移至 `Implementation` 部分。
2.  添加一个 `CreateProSuProviderClass` 函数。

### `Model.ProSu.Subscriber`

1.  将 `TProSuSubscriber` 移至 `Implementation` 部分。
2.  添加一个 `CreateProSuSubscriberClass` 函数。

### `ViewModel.Main`

1.  `TMainViewModel`（`IMainViewModelInterface`；`CreateMainViewModelClass`）。
2.  `Model` 属性具有一个 `GetModel` getter 函数。
3.  `LabelsText` 属性具有一个 `GetLabelsText` getter 函数。

### `View.MainForm`

1.  `TMainForm` 类中的 `fViewModel` 属性声明为 `IMainViewModelInterface`。
2.  `TMainForm` 类中的 `fSubscriber` 属性声明为 `ISubscriberInterface`。
3.  `ViewModel` 属性声明为 `IMainViewModelInterface`。
4.  在类的定义和过程的实现中均使用 `procedure SetViewModel (const newViewModel: IMainViewModelInterface)`。
5.  在项目文件中，更改 `mainViewModel` 的声明：

    ```
    var
    ...
    mainViewModel: IMainViewModelInterface;
    ```

6.  在项目文件中，`mainViewModel:=CreateMainViewModelClass;`
7.  在 `TMainForm.Create` 中，`fSubscriber:= CreateProSuSubscriberClass;`
8.  移除 `TMainForm.FormDestroy` 事件。

在继续处理 `InvoiceForm` 之前，我们还需要完成最后一步：开发 ProSu 单元时，我们创建了一个专用单元，用于保存所有接口声明。这是一个好习惯，现在我们也需要将 Model、ViewModel 和数据库的接口声明移动到一个新单元中。

1.  创建一个新单元，并将其保存为 `Models` 文件夹中的 `Model.Interfaces`。
2.  将 `IDatabaseInterface` 声明从 `Model.Database` 单元移至 `Model.Interfaces` 单元。
3.  在 `Model.Databases` 的 `uses` 子句中添加 `Model.Declarations` 单元。
4.  在 `Model.Interfaces` 的 `uses` 子句中添加 `System.Generics.Collections`。
5.  在 `Model.Main` 的 `Implementation uses` 子句中添加 `Model.Interfaces`。
6.  将 `IMainModelInterface` 声明从 `Model.Main` 单元移至 `Model.Interfaces` 单元。
7.  在 `Model.Main` 的 `Interface uses` 子句中添加 `Model.Interfaces` 单元。
8.  在 `ViewModel.Main` 的 `Implementation uses` 子句中添加 `Model.Interfaces` 单元。
9.  将 `IMainViewModelInterface` 声明从 `ViewModel.Main` 单元移至 `Model.Interfaces` 单元。
10. 在 `View.MainForm` 文件的 `uses` 子句中添加 `Model.Interfaces` 单元。

**注意**

在这个阶段，我们已经将代码组织到小型、可管理的单元中。接口在这方面发挥了很大帮助。我们转换了所有与 MVVM 关联的核心类；但是，我们没有触及 `Model.Declarations` 单元中的类。在实际的应用中，你可能也希望为这些类使用接口。在本章的其余部分，我们将使用 `Model.Declarations` 的原始版本（不带接口），因为将这些类转换为使用接口需要额外的工作，而这与本书的范围无关。这对你来说可能是一个挑战！

## 总结

ProSu 框架（观察者模式）提供了一种在 MVVM 不同组件之间建立双向通信的方法。S.O.L.I.D 原则的基本实现，以及我们在前几章中开发的知识和方法，为我们继续转换应用程序的最后一部分 `InvoiceForm` 提供了工具。这将是下一章的重点。