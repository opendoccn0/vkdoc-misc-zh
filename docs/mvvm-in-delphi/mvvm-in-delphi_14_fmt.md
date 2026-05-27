# 转换 InvoiceForm

在前几章中，我们开发了一套方法论，指导我们如何将应用程序转换为遵循 MVVM 设计。总结起来，步骤如下：

1. 识别应用程序执行的每个过程、类和视图的不同任务。
2. 根据 MVVM 范式，识别这些任务中哪些属于 Model、ViewModel 和 View 的职责。
3. 考虑将程序与函数从 View 移至 ViewModel 和 Model。
4. 通过开发必要的属性、过程和函数，构建所需的链接，使新代码在 View-ViewModel-Model 的正常方向上能正常运行。
5. 根据应用程序的设计需求，为新代码添加支持 View-ViewModel-Model 之间双向通信的功能。

## InvoiceForm 的视图

本节通过参数化表单的标签和按钮标题来开始转换 `InvoiceForm`，就像我们对主屏幕所做的那样。图 5-1 展示了视图如何从 ViewModel 和 Model 中检索标签和按钮的标题。该方法与图 3-1 类似。我们还将像之前一样使用虚拟标签值（图 3-1）。

![A371064_1_En_5_Fig1_HTML.jpg](img/A371064_1_En_5_Fig1_HTML.jpg)

图 5-1. MVVM 设计中的 InvoiceForm

请遵循以下步骤：

1. 打开上一章开发的项目，或者从本书附带的代码文件中加载 `POSAppMVVMFullInterfaces`。
2. 向项目添加一个新表单，并将其在 `Views` 文件夹中另存为 `View.InvoiceForm`。
3. 在 IDE 中打开该表单，并使用“虚拟”标签添加组件（标签、分组框和按钮），如图 2-6 所示。

> **提示**
> 在本书的代码文件中，你可以在 `Thin Forms` 文件夹中找到 `InvoiceForm` 文件（`View.InvoiceForm.fmx` 和 `View.InvoiceForm.pas`）。为了方便，你可以将它们导入到你的项目中，而无需从头创建表单。

4. 打开 `View.MainForm`，点击 `ButtonInvoice` 按钮，并将以下代码添加到 `ButtonInvoiceClick` 事件中。你还需要在 `implementation uses` 子句中添加 `View.InvoiceForm`。

```pascal
unit View.MainForm;
interface
...
type
  TMainForm = class(TForm)
  ...
    procedure ButtonInvoiceClick(Sender: TObject);
  ...
  end;
...
implementation
uses
  ..., View.InvoiceForm;
{$R *.fmx}
{ TMainForm }
procedure TMainForm.ButtonInvoiceClick(Sender: TObject);
var
  tmpInvoiceForm: TSalesInvoiceForm;
begin
  tmpInvoiceForm:=TSalesInvoiceForm.Create(self);
  try
    tmpInvoiceForm.ShowModal;
  finally
    tmpInvoiceForm.Free;
  end;
end;
...
end.
```

如果你在此阶段编译并运行该项目，可以点击主屏幕上的“开具发票”按钮，并获取带有“虚拟”标签的发票表单。

> **提示**
> 在代码文件中，你可以打开 `POSAppMVVMStart` 项目。该项目实现了前面的步骤，你可以用它来处理后续页面中引入的更改。`POSAppMVVMInvoiceForm` 项目包含了我们将在本章中进行的更改。

## InvoiceForm 的模型

现在我们需要为 `InvoiceForm` 的标签提供标题和文本。如先前所述，我们将采用与处理 `MainScreen` 表单中标签标题翻译时相同的方法。

打开 `Model.Declarations` 单元，并定义一个记录来存储标签值和按钮标题。你可以参考图 5-1 作为指导。

1. 创建一个新单元，并将其在 `Models` 文件夹下另存为 `Model.Invoice.pas`。该单元承载 `InvoiceForm` 的模型。
2. 加载 `Model.Interfaces` 单元，并为发票表单的模型声明一个新接口。目前，我们只需要一个函数来提供对表单标签的访问。

```pascal
unit Model.Interfaces;
interface
...
type
  ...
  IInvoiceModelInterface = interface
    ['{A286914B-7979-4726-8D9C-18865B47CD12}']
    function GetInvoiceFormLabelsText: TInvoiceFormLabelsText;
  end;
implementation
end.
```

3. 在 `Model.Invoice` 单元中，添加以下代码。我们定义了发票表单模型的类和一个用于访问的函数。

## 已实现的 Model 单元

以下是 `Model.Invoice` 单元的实现代码。

```pascal
unit Model.Invoice;
interface
uses
  Model.Interfaces;
function CreateInvoiceModelClass: IInvoiceModelInterface;
implementation
uses
  Model.Declarations;
type
  TInvoiceModel = class (TInterfacedObject, IInvoiceModelInterface)
  private
    fInvoiceFormLabelsText: TInvoiceFormLabelsText;
  public
    function GetInvoiceFormLabelsText: TInvoiceFormLabelsText;
  end;
function CreateInvoiceModelClass: IInvoiceModelInterface;
begin
  result:=TInvoiceModel.Create;
end;
{ TInvoiceModel }
function TInvoiceModel.GetInvoiceFormLabelsText: TInvoiceFormLabelsText;
begin
  fInvoiceFormLabelsText.Title:='销售发票';
  fInvoiceFormLabelsText.CustomerDetailsGroupText:='客户详情';
  fInvoiceFormLabelsText.CustomerText:='客户:';
  fInvoiceFormLabelsText.CustomerDiscountRateText:='折扣率:';
  fInvoiceFormLabelsText.CustomerOutstandingBalanceText:='未结余额:';
  fInvoiceFormLabelsText.InvoiceItemsGroupText:='发票项目';
  fInvoiceFormLabelsText.InvoiceItemsText:='项目:';
  fInvoiceFormLabelsText.InvoiceItemsQuantityText:='数量:';
  fInvoiceFormLabelsText.InvoiceItemsAddItemButtonText:='添加项目';
  fInvoiceFormLabelsText.InvoiceItemsGridItemText:='项目';
  fInvoiceFormLabelsText.InvoiceItemsGridQuantityText:='数量';
  fInvoiceFormLabelsText.InvoiceItemsGridUnitPriceText:='单价';
  fInvoiceFormLabelsText.InvoiceItemsGridAmountText:='金额';
  fInvoiceFormLabelsText.BalanceGroupText:='余额';
  fInvoiceFormLabelsText.BalanceInvoiceBalanceText:='发票余额:';
  fInvoiceFormLabelsText.BalanceDiscountText:='折扣';
  fInvoiceFormLabelsText.BalanceTotalText:='总计:';
  fInvoiceFormLabelsText.PrintInvoiceButtonText:='打印发票';
  fInvoiceFormLabelsText.PrintingText:='正在打印发票…';
  fInvoiceFormLabelsText.CancelButtonText:='取消';
  result:=fInvoiceFormLabelsText;
end;
end.
```

以下是 `Model.Declarations` 单元的部分代码，其中定义了 `TInvoiceFormLabelsText` 记录类型。

```pascal
unit Model.Declarations;
interface
...
type
  ...
  TInvoiceFormLabelsText = record
    Title,
    CustomerDetailsGroupText,
    CustomerText,
    CustomerDiscountRateText,
    CustomerOutstandingBalanceText,
    InvoiceItemsGroupText,
    InvoiceItemsText,
    InvoiceItemsQuantityText,
    InvoiceItemsAddItemButtonText,
    InvoiceItemsGridItemText,
    InvoiceItemsGridQuantityText,
    InvoiceItemsGridUnitPriceText,
    InvoiceItemsGridAmountText,
    BalanceGroupText,
    BalanceInvoiceBalanceText,
    BalanceDiscountText,
    BalanceTotalText,
    PrintInvoiceButtonText,
    PrintingText,
    CancelButtonText: string;
  end;
implementation
...
end.
```

### Invoice Form 的 ViewModel

我们已经创建了设计的两个侧面组件（`Model` 和 `View`）。现在需要将这两者结合起来。这是发票表单 `ViewModel` 的任务，它将从 `Model` 获取标签和标题，并将其提供给 `View`。为此，我们需要访问 `Model` 并找到一种检索标签的方法。我们将通过声明一个属性来完成最后一部分。

1. 打开 `Model.Interfaces` 单元并声明合适的接口。

```
unit Model.Interfaces;
interface
...
type
IInvoiceViewModelInterface = interface
['{87D2F27E-8B33-46C5-B44C-DBFC58A871BC}']
function GetModel: IInvoiceModelInterface;
procedure SetModel(const newModel: IInvoiceModelInterface);
function GetLabelsText: TInvoiceFormLabelsText;
property Model: IInvoiceModelInterface read GetModel write SetModel;
property LabelsText: TInvoiceFormLabelsText read GetLabelsText;
end;
implementation
end.
```

2. 创建一个名为 `ViewModel.Invoice` 的新单元，并按照以下代码开发 `ViewModel`。

# Unit ViewModel.Invoice

```pascal
unit ViewModel.Invoice;
interface
uses
Model.Interfaces;
function CreateInvoiceViewModelClass: IInvoiceViewModelInterface;
implementation
uses
Model.Declarations;
type
TInvoiceViewModel = class(TInterfacedObject, IInvoiceViewModelInterface)
private
fModel: IInvoiceModelInterface;
fLabelsText: TInvoiceFormLabelsText;
function GetModel: IInvoiceModelInterface;
procedure SetModel(const newModel: IInvoiceModelInterface);
function GetLabelsText: TInvoiceFormLabelsText;
public
property Model: IInvoiceModelInterface read GetModel write SetModel;
property LabelsText: TInvoiceFormLabelsText read GetLabelsText;
end;
function CreateInvoiceViewModelClass: IInvoiceViewModelInterface;
begin
result:=TInvoiceViewModel.Create;
end;
{ TInvoiceViewModel }
function TInvoiceViewModel.GetLabelsText: TInvoiceFormLabelsText;
begin
result:=fModel.GetInvoiceFormLabelsText;
end;
function TInvoiceViewModel.GetModel: IInvoiceModelInterface;
begin
result:=fModel;
end;
procedure TInvoiceViewModel.SetModel(const newModel: IInvoiceModelInterface);
begin
fModel:=newModel;
end;
end.
```

这段代码遵循了我们在前面章节中开发的设计模式——它使用接口，在单元内部隐藏类实现，并在 View、ViewModel 和 Model 之间创建松散耦合。

## 从 ViewModel 检索标签

我们现在准备使用 ViewModel 提供的标签和标题来更新发票表单。切换到 `View.InvoiceForm` 单元并添加以下代码。

![A371064_1_En_5_Figb_HTML.gif](img/A371064_1_En_5_Figb_HTML.gif)

![A371064_1_En_5_Figa_HTML.gif](img/A371064_1_En_5_Figa_HTML.gif)

这段代码只有在让表单、ViewModel 和 Model 彼此感知时，才会更改表单组件的标签和标题。在 `View.MainForm` 单元中，更新 `ButtonInvoiceClick` 事件以创建不同的元素。

![A371064_1_En_5_Figc_HTML.gif](img/A371064_1_En_5_Figc_HTML.gif)

如果你执行 `POSApp`，应该能够在发票表单中看到正确的标签和标题。代码中有几点需要注意：

- `ButtonInvoiceClick` 事件将发票表单的 Model、ViewModel 和 View 声明为局部变量。许多开发者认为 Model 和 ViewModel 应声明为表单的私有变量。毫无疑问这也可以做到。我选择使用局部变量，因为在变量作用域有限的情况下（就像本例这样），我更倾向于拥有组织良好且简洁的代码。

- 在同一事件中，我们独立创建 Model、ViewModel 和 View，然后继续赋值。这是处理创建顺序问题的一种方法。在 MVVM 社区中，关于接下来创建模式的哪个部分（View-ViewModel-Model）存在讨论。例如，在本例中，你可以创建 ViewModel 并将其赋值给表单。然后 ViewModel 会创建 Model 并将其赋值给自己。这种方法在 MVVM 编码中有其用武之地，但实现起来并不总是容易。

- 从 Model 检索标签和标题值的任务相当简单。正如你所见，在本例中，ViewModel 只是将 Model 中的值传递给 View，没有任何处理。在更广泛的开发者社区（不仅仅是 Delphi 程序员中），许多人认为在这种情况下，MVVM 模式带来了额外的编码，却没有提供显著的优势。有时，他们用术语“样板代码”来形容此类情况。可能存在一些简单案例，其中 MVVM 似乎并未提高效率，这或许是真的。但总的来说，每当需要大量处理数据和信息以生成松散耦合的复杂输出和精密的用户界面时，MVVM 就会大放异彩。该模式在这些情况下表现出色，因为它提供了一个中间层（ViewModel），为开发者留出了根据需求灵活操作的空间，而无需触及 Model 或 View。例如，在标签这个案例中，假设你有两个独立的模型，分别提供英语和希腊语标签，但希腊语翻译不完整。ViewModel 可以检索希腊语标签，并从英语模型中填补空缺。

## 设置发票表单

按照当前的方法，在我们将表单的不同部分拆分以符合 MVVM 设计规则之前，需要先确定表单实现了哪些步骤。查看 `FormCreate` 事件，可以看到创建表单时初始化了两个主要组件——表单的类和图形元素（见图 5-2）。

![A371064_1_En_5_Fig2_HTML.gif](img/A371064_1_En_5_Fig2_HTML.gif)

图 5-2. InvoiceForm 的初始设置

`FormCreate` 初始化跟踪发票所需的类（数据库、发票和发票项目类）。然后，调用 `SetupGUI` 过程，该过程更改表单的标题，初始化弹出框（客户和项目），禁用发票项目（组框、余额组框和“打印发票”按钮），并初始化发票余额标签。然后，该过程从数据库检索客户和项目列表，将列表填充到相应的弹出框中，并设置这些元素的初始值。它将数量设置为 1，清空网格，然后隐藏动画指示器和带有“`Printing...`”文本的标签。

接下来，我们需要明确 MVVM 模式中的哪些组件负责执行这些任务。在某些情况下，这可能很简单，但在其他情况下，可能需要更复杂的方法。图 5-3 检查了 `FormCreate` 事件，并确定该事件定义了发票表单的业务逻辑（模型）的三个类。因此，我们需要在模型中声明并初始化这些类。

![A371064_1_En_5_Fig3_HTML.gif](img/A371064_1_En_5_Fig3_HTML.gif)

图 5-3. MVVM 设计中的 FormCreate 事件

打开 `Model.Invoice` 单元，并在 `TInvoiceModel` 类的 `private` 部分中声明以下变量。您还需要在 `Implementation uses` 子句中添加 `System.Generics.Collections`，并实现类的构造函数和析构函数。

```pascal
unit Model.Invoice;
interface
...
implementation
uses
..., System.Generics.Collections;
type
TInvoiceModel = class (TInterfacedObject, IInvoiceModelInterface)
private
...
fDatabase: IDatabaseInterface;
fInvoice: TInvoice;
fCurrentInvoiceItems: TObjectList;
public
...
constructor Create;
destructor Destroy; override;
end;
constructor TInvoiceModel.Create;
begin
fDatabase:=CreateDatabaseClass;
fInvoice:=TInvoice.Create;
fInvoice.ID:=1;
fInvoice.Number:=Random(3000);
fCurrentInvoiceItems:=TObjectList.Create;
end;
destructor TInvoiceModel.Destroy;
begin
fCurrentInvoiceItems.Free;
fInvoice.Free;
inherited;
end;
```

**注意**

在 `Create` 事件中，我们为 `TDatabase` 使用了一个接口类，但为 `TInvoice` 使用了一个普通类。这是因为我们在第 4 章中决定将该类（以及其他几个类）保持为普通形式。

您还可能注意到，我们在 `TInvoiceModel` 类中使用了一个新的数据库类。这意味着每次创建发票表单时，也会实例化一个新的数据库类。诚然，对于业务线应用程序来说，这并非最佳设计。在这种情况下，通常会有一个单独的类提供对数据库的访问，并将其注入到每个需要访问数据库的类、组件或过程中。在某些情况下，您可能会在应用程序的整个生命周期内保持数据库连接打开。在 `POSApp` 中，数据库类非常通用且范围有限，但它使我们能够专注于设计模式。

`FormCreate` 调用 `SetupGUI` 过程，该过程将发票表单的标题标签更改为包含发票编号（见图 5-4）。更改标题属于视图的范畴，而发票编号来自模型。在标题中包含发票编号的选择是一个非常简单的示例，说明了所谓的视图状态，这是由 ViewModel 执行的。

![A371064_1_En_5_Fig4_HTML.jpg](img/A371064_1_En_5_Fig4_HTML.jpg)

图 5-4. MVVM 中 `SetupGUI` 的第一部分

打开 `Model.Interfaces` 单元，并将以下函数和属性添加到 `IInvoiceModelInterface` 和 `IInvoiceViewModelInterface` 的声明中。

```
type
...
IInvoiceModelInterface = interface
...
procedure SetInvoice(const newInvoice: TInvoice);
procedure GetInvoice(var invoice: TInvoice);
end;
...
IInvoiceViewModelInterface = interface
...
function GetTitleText: string;
...
property TitleText: string read GetTitleText;
end;
```

转到 `Model.Invoice` 单元，并像以下代码一样实现 `GetInvoice` 和 `SetInvoice` 过程。然后，打开 `ViewModel.Invoice` 并创建 `GetTitleText`。

```
unit Model.Invoice;
interface
...
implementation
...
type
TInvoiceModel = class (TInterfacedObject, IInvoiceModelInterface)
...
public
...
procedure SetInvoice(const newInvoice: TInvoice);
procedure GetInvoice(var invoice: TInvoice);
end;
...
procedure TInvoiceModel.GetInvoice(var invoice: TInvoice);
begin
invoice:=fInvoice;
end;
procedure TInvoiceModel.SetInvoice(const newInvoice: TInvoice);
begin
fInvoice:=newInvoice;
end;
...
end.
unit ViewModel.Invoice;
interface
...
implementation
...
type
TInvoiceViewModel = class(TInterfacedObject, IInvoiceViewModelInterface)
private
...
function GetTitleText: string;
public
...
end;
...
function TInvoiceViewModel.GetTitleText: string;
var
tmpInvoice: TInvoice;
begin
fModel.GetInvoice(tmpInvoice);
result:=fModel.GetInvoiceFormLabelsText.Title+' #'+IntToStr(tmpInvoice.Number)
end;
...
end.
```

`GetTitleText` 通过访问发票模型为 `InvoiceForm` 创建正确的标题。我们需要实现的最后一步是从 `InvoiceForm` 调用 `GetTitleText`。在 `View.InvoiceForm` 中，创建一个名为 `SetupGUI` 的新私有过程。在发票表单的初始版本中，`SetupGUI` 在表单的构造函数中被调用。在此实现中，这将不起作用，因为我们在创建表单后才分配发票表单的 ViewModel。调用 `SetupGUI` 的合适位置是在分配 ViewModel (`SetViewModel`) 的末尾。此外，根据图 5-4，`SetupGUI` 清空两个弹出框和字符串网格，并设置数量编辑字段的默认值。

![A371064_1_En_5_Figd_HTML.gif](img/A371064_1_En_5_Figd_HTML.gif)

运行 `POSApp` 并打开一个发票表单。现在您可以在表单顶部看到发票编号。

## 禁用与隐藏元素

原始 `SetupGUI` 中的其余操作遵循了用于更新 `InvoiceForm` 标题的模式。本节将探讨如何禁用和隐藏表单中的元素。禁用和隐藏是视图组件的两种状态。因此，它们代表了`视图`状态，进而必须由 ViewModel 控制。正是这个 ViewModel 通过查看来自 Model 的数据来决定视图状态。

打开 `Model.Interfaces`，并在 `IInvoiceViewModelInterface` 中声明以下属性和函数。

```
...
IInvoiceViewModelInterface = interface
...
function GetGroupBoxInvoiceItemsEnabled: Boolean;
function GetGroupBoxBalanceEnabled: Boolean;
function GetButtonPrintInvoiceEnabled: Boolean;
function GetAniIndicatorProgressVisible: Boolean;
function GetLabelPrintingVisible: Boolean;
...
property GroupBoxInvoiceItemsEnabled: boolean read GetGroupBoxInvoiceItemsEnabled;
property GroupBoxBalanceEnabled: boolean read GetGroupBoxBalanceEnabled;
property ButtonPrintInvoiceEnabled: Boolean read GetButtonPrintInvoiceEnabled;
property AniIndicatorProgressVisible: Boolean read GetAniIndicatorProgressVisible;
property LabelPrintingVisible: Boolean read GetLabelPrintingVisible;
end;
```

然后，在 `ViewModel.Invoice` 单元中编写这些函数的实现。在此单元中，你需要创建类的构造函数来设置组件的初始状态。

# ViewModel.Invoice 单元

```
unit ViewModel.Invoice;
interface
...
implementation
...
type
TInvoiceViewModel = class(TInterfacedObject, IInvoiceViewModelInterface)
private
...
fInvoiceItemsEnabled,
fBalanceEnabled,
fPrintButtonEnabled,
fAniIndicatorVisible,
fPrintingLabelVisible: boolean;
...
function GetGroupBoxInvoiceItemsEnabled: Boolean;
function GetGroupBoxBalanceEnabled: Boolean;
function GetButtonPrintInvoiceEnabled: Boolean;
function GetAniIndicatorProgressVisible: Boolean;
function GetLabelPrintingVisible: Boolean;
public
constructor Create;
...
end;
...
{ TInvoiceViewModel }
constructor TInvoiceViewModel.Create;
begin
fInvoiceItemsEnabled:=false;
fBalanceEnabled:=false;
fPrintButtonEnabled:=false;
fAniIndicatorVisible:=false;
fPrintingLabelVisible:=false;
end;
function TInvoiceViewModel.GetAniIndicatorProgressVisible: Boolean;
begin
result:=fAniIndicatorVisible;
end;
function TInvoiceViewModel.GetButtonPrintInvoiceEnabled: Boolean;
begin
result:=fPrintButtonEnabled;
end;
function TInvoiceViewModel.GetGroupBoxBalanceEnabled: Boolean;
begin
result:=fBalanceEnabled;
end;
function TInvoiceViewModel.GetGroupBoxInvoiceItemsEnabled: Boolean;
begin
Result:=fInvoiceItemsEnabled;
end;
function TInvoiceViewModel.GetLabelPrintingVisible: Boolean;
begin
result:=fPrintingLabelVisible;
end;
...
end.
```

`View.InvoiceForm` 包含两个过程——`UpdateGroups` 和 `UpdatePrintingStatus`。这使我们能够独立于分组来更新打印标签。这些过程的初始调用在 `SetViewModel` 中完成。

```
unit View.InvoiceForm;
interface
...
type
TSalesInvoiceForm = class(TForm)
...
private
...
procedure UpdateGroups;
procedure UpdatePrintingStatus;
public
...
end;
implementation
...
procedure TSalesInvoiceForm.SetViewModel(
const newViewModel: IInvoiceViewModelInterface);
begin
...
UpdateGroups;
UpdatePrintingStatus;
end;
procedure TSalesInvoiceForm.UpdateGroups;
begin
GroupBoxInvoiceItems.Enabled:=fViewModel.GroupBoxInvoiceItemsEnabled;
GroupBoxBalance.Enabled:=fViewModel.GroupBoxBalanceEnabled;
ButtonPrintInvoice.Enabled:=fViewModel.ButtonPrintInvoiceEnabled;
end;
procedure TSalesInvoiceForm.UpdatePrintingStatus;
begin
AniIndicatorProgress.Visible:=fViewModel.AniIndicatorProgressVisible;
LabelPrinting.Visible:=fViewModel.LabelPrintingVisible;
end;
...
end.
```

## 获取客户与商品列表

我们按照与之前类似的步骤来获取客户和商品列表。我们从 `Model.Invoice` 单元的接口开始，在该单元中公开了从数据库中检索数据的过程。然后，在 `ViewModel.Invoice` 接口中声明新的属性和过程，并在相应的单元中编写相关代码。

```
unit Model.Interfaces
...
IInvoiceModelInterface = interface
['{A286914B-7979-4726-8D9C-18865B47CD12}']
function GetInvoiceFormLabelsText: TInvoiceFormLabelsText;
procedure SetInvoice(const newInvoice: TInvoice);
procedure GetInvoice(var invoice: TInvoice);
procedure GetCustomerList(var customers: TObjectList);
procedure GetItems(var items: TObjectList);
end;
IInvoiceViewModelInterface = interface
procedure GetCustomerList(var customers: TObjectList);
procedure GetItems(var items: TObjectList);
...
end;
...
end.
unit Model.Invoice;
interface
...
implementation
...
type
TInvoiceModel = class (TInterfacedObject, IInvoiceModelInterface)
private
...
public
...
procedure GetCustomerList(var customers: TObjectList);
procedure GetItems(var items: TObjectList);
end;
...
procedure TInvoiceModel.GetCustomerList(var customers: TObjectList);
begin
customers:=fDatabase.GetCustomerList
end;
procedure TInvoiceModel.GetItems(var items: TObjectList);
begin
items:=fDatabase.GetItems
end;
...
end.
unit ViewModel.Invoice;
interface
...
implementation
...
type
TInvoiceViewModel = class(TInterfacedObject, IInvoiceViewModelInterface)
private
...
procedure GetCustomerList(var customers: TObjectList);
procedure GetItems(var items: TObjectList);
public
...
end;
...
procedure TInvoiceViewModel.GetCustomerList(
var customers: TObjectList);
begin
if not Assigned(fModel) then
Exit;
fModel.GetCustomerList(customers);
end;
procedure TInvoiceViewModel.GetItems(var items: TObjectList);
begin
if not Assigned(fModel) then
Exit;
fModel.GetItems(items);
end;
end.
```

### 总结

在本章中，我们开始整合前面章节中开发的工具和技能。我们形式化了一种将代码转换为 MVVM 模式的方法，并开始将其应用于 `InvoiceForm`。此转换关注的是那些不随用户交互而改变的内容。在下一章中，我们将学习如何使 MVVM 响应用户事件。