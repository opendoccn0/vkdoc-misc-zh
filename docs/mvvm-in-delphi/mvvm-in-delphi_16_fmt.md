# 7. 输入验证

当前的`POSApp`展示了如何使用`MVVM`模式捕获用户交互。在这种实现中，它没有对用户输入的数据进行任何检查。例如，用户可能在数量字段中输入负数甚至字符。这将产生错误并阻塞应用程序。本章将解释如何处理这种情况。

## 检查输入

本节展示如何根据三条验证规则检查用户输入的数据：用户必须在按下“添加”按钮前选择一个项目，数量字段不能为空，且数量必须是非零正数。

1. 使用上一章的项目（也可在代码文件中找到，名为 `POSAppMVVMUserInteraction`），并添加新类型。这些类型将用于在 `Model.ProSu.InterfaceActions` 中标识错误，并在 `Model.Declarations` 中声明一个用于处理错误通知的新类。

```pascal
unit Model.ProSu.InterfaceActions;
interface
type
...
TInterfaceError = (errInvoiceItemEmpty, errInvoiceItemQuantityEmpty,
errInvoiceItemQuantityNonPositive,
errInvoiceItemQuantityNotNumber, errNoError);
TInterfaceErrors = set of TInterfaceError;
Implementation
end.
unit Model.Declarations;
interface
...
type
...
TErrorNotificationClass = class (TInterfacedObject, INotificationClass)
private
fActions: TInterfaceErrors;
fActionMessage: string;
public
property Actions: TInterfaceErrors read fActions write fActions;
property ActionMessage: string read fActionMessage write fActionMessage;
end;
implementation
end.
```

2. 在 `Model.Interfaces` 的 `IInvoiceViewModelInterface` 接口部分添加两个过程。这两个过程都接受一个字符串作为参数。我们将传递弹出框和编辑字段所提供的任何内容。请记住，视图（`InvoiceForm`）不知道（也不应该知道）用户输入的数据类型；换句话说，表单不知道数量编辑字段必须是数字。

`procedure ValidateItem (const newItem: string);`
`procedure ValidateQuantity (const newQuantityText: string);`

```pascal
IInvoiceViewModelInterface = interface
...
procedure ValidateItem (const newItem: string);
procedure ValidateQuantity (const newQuantityText: string);
end;
```

3. `ViewModel` 负责对字符串执行检查。在更大、更复杂的应用程序中，`Model` 也可以进行验证和执行检查。

4. 在 `ViewModel.Invoice` 中创建一个过程，用于向订阅者发送错误消息。

```pascal
type
TInvoiceViewModel = class(TInterfacedObject, IInvoiceViewModelInterface)
private
...
procedure SendErrorNotification (const errorType: TInterfaceErrors;
const errorMessage: string);
public
...
end;
...
procedure TInvoiceViewModel.SendErrorNotification (const errorType: TInterfaceErrors;
const errorMessage: string);
var
tmpErrorNotificationClass: TErrorNotificationClass;
begin
tmpErrorNotificationClass:=TErrorNotificationClass.Create;
try
tmpErrorNotificationClass.Actions:=errorType;
tmpErrorNotificationClass.ActionMessage:=errorMessage;
fProvider.NotifySubscribers(tmpErrorNotificationClass);
finally
tmpErrorNotificationClass.Free;
end;
end;
```

5. 在验证过程中编写以下代码。

```pascal
procedure TInvoiceViewModel.ValidateItem(const newItem: string);
begin
if trim(newItem)='' then
SendErrorNotification([errInvoiceItemEmpty], '请选择一个项目')
else
SendErrorNotification([errNoError], '');
end;
procedure TInvoiceViewModel.ValidateQuantity(const newQuantityText: string);
var
value,
code: integer;
begin
if trim(newQuantityText)='' then
begin
SendErrorNotification([errInvoiceItemQuantityEmpty], '请输入数量');
Exit;
end;
Val(trim(newQuantityText), value, code);
if code<>0 then
begin
SendErrorNotification([errInvoiceItemQuantityNotNumber], '数量必须是数字');
Exit;
end;
if trim(newQuantityText).ToInteger<=0 then
begin
SendErrorNotification([errInvoiceItemQuantityNonPositive],
'数量必须为正数');
Exit;
end;
SendErrorNotification([errNoError], '');
end;
```

6. 现在，我们唯一需要做的是在 `View.InvoiceForm` 中处理错误信号。我们已经有一个用于管理来自提供者的信号的过程（`NotificationFromProvider`）；因此，我们只需相应地更新它。

![A371064_1_En_7_Figa_HTML.gif](img/A371064_1_En_7_Figa_HTML.gif)

7. 在此设计中，验证检查通过发送一个指示错误（`errInvoiceItemEmpty`、`errInvoiceItemQuantityEmpty`、`errInvoiceItemQuantityNonPositive` 或 `errInvoiceItemQuantityNotNumber`）或指示无错误的 `errNoError` 的动作来报告任何错误。该过程在 `NotificationFromProvider` 过程中进行，因此我们不得在 `ButtonAddClick` 事件中添加项目。添加项目的过程现在由 `NotificationFromProvider` 方法处理。

![A371064_1_En_7_Figb_HTML.gif](img/A371064_1_En_7_Figb_HTML.gif)

## 零散内容

至此，我们已经完成了 `InvoiceForm` 中的主要任务。在我们将 `POSApp` 最初的单体设计完全重写之前，还剩下一些工作。这些剩余任务包括：从发票中删除项目、对发票总金额应用折扣、打印发票以及关闭表单。

### 从发票中删除项目

当用户右键单击发票项目列表时，会弹出一个弹出菜单，其中包含删除所选项目的选项。要实现此功能，请遵循以下步骤：

1. 在 `Model.Interfaces` 的 `IInvoiceModelInterface` 中添加 `DeleteInvoiceItem`。

```pascal
IInvoiceModelInterface = interface
...
procedure DeleteInvoiceItem (const delItemID: integer);
end;
```

2. 在 `Model.Invoice` 中开发该过程。

```
implementation
...
type
TInvoiceModel = class (TInterfacedObject, IInvoiceModelInterface)
private
...
public
...
procedure DeleteInvoiceItem (const delItemID: integer);
...
end;
...
procedure TInvoiceModel.DeleteInvoiceItem(const delItemID: integer);
var
i: integer;
begin
if delItemID<=0 then
Exit;
for i := 0 to fCurrentInvoiceItems.Count-1 do
begin
if fCurrentInvoiceItems.Items[i].ID=delItemID then
begin
fCurrentInvoiceItems.Delete(i);
break;
end;
end;
end;
```

3. 回到`Model.Interfaces`，为 ViewModel 添加一个类似的`DeleteInvoiceItem`。请注意，这一次，该过程接收文本作为参数，因为这是视图从字符串网格获取数据后可以传递给 ViewModel 的内容。

```
IInvoiceViewModelInterface = interface
...
procedure DeleteInvoiceItem (const delItemIDAsText: string);
end;
```

4. 在`ViewModel.Invoice`中，将代码添加到`DeleteInvoiceItem`。

```
type
TInvoiceViewModel = class(TInterfacedObject, IInvoiceViewModelInterface)
private
...
public
...
procedure DeleteInvoiceItem (const delItemIDAsText: string);
end;
...
procedure TInvoiceViewModel.DeleteInvoiceItem(const delItemIDAsText: string);
begin
if (trim(delItemIDAsText)='') then
Exit;
fModel.DeleteInvoiceItem(delItemIDAsText.ToInteger);
SendNotification([actInvoiceItemsChanges]);
end;
```

5. 在`View.Invoice`中，我们只需从 ViewModel 调用`DeleteInvoiceItem`。然后，ViewModel 会通知 View 发票项目和余额已发生更改。

6. 在`View.InvoiceForm`中，为`PopupMenuItems`弹出菜单组件的`MenuItemDeleteItem`菜单项添加一个事件处理程序。

```
type
TSalesInvoiceForm = class(TForm)
...
procedure MenuItemDeleteItemClick(Sender: TObject);
private
...
public
...
end;
...
procedure TSalesInvoiceForm.MenuItemDeleteItemClick(Sender: TObject);
begin
if (StringGridItems.Selected>=0) and
(StringGridItems.Selected<=StringGridItems.RowCount-1) then
fViewModel.DeleteInvoiceItem(StringGridItems.Cells[4, StringGridItems.Selected]);
end;
```

## 将折扣应用于发票

`折扣`复选框会通知`POSApp`应用客户折扣，随后该折扣将显示在表单顶部。我们将通过在 ViewModel 和 Model 中声明属性，并从 View 中修改 ViewModel 的属性来实现此功能。

1. 在`Model.Interfaces`中为`IInvoiceModelInterface`和`IInvoiceViewModelInterface`声明属性。

    ```pascal
    IInvoiceModelInterface = interface
    ...
    function GetInvoiceDiscount: Currency;
    ...
    property InvoiceDiscount: Currency read GetInvoiceDiscount;
    end;
    IInvoiceViewModelInterface = interface
    ...
    procedure SetDiscountApplied (const discount: boolean);
    function GetDiscountApplied: boolean;
    ...
    property DiscountApplied: boolean read GetDiscountApplied write SetDiscountApplied;
    end;
    ```

2. 在`ViewModel.Invoice`单元中添加该过程和函数的代码。

    ```pascal
    type
    TInvoiceViewModel = class(TInterfacedObject, IInvoiceViewModelInterface)
    private
    ...
    fDiscountChecked: boolean;
    ...
    procedure SetDiscountApplied (const discount: boolean);
    function GetDiscountApplied: boolean;
    public
    ...
    end;
    ...
    function TInvoiceViewModel.GetDiscountApplied: boolean;
    begin
    result:=fDiscountChecked;
    end;
    procedure TInvoiceViewModel.SetDiscountApplied(const discount: boolean);
    begin
    fDiscountChecked:=discount;
    end;
    ```

3. 在`Model.Declarations`中，为`TInvoiceItemsText`添加一个字段。

    ```pascal
    TInvoiceItemsText = record
    ...
    InvoiceDiscountFigure,
    InvoiceTotalBalance: string;
    end;
    ```

4. 开发在`Model.Invoice`单元中声明的过程。注意辅助过程，它根据`customerID`提供客户记录（`GetCustomerFromID`）。

    ![A371064_1_En_7_Figc_HTML.gif](img/A371064_1_En_7_Figc_HTML.gif)

5. 在`ViewModel.Invoice`中，我们需要开发`DiscountApplied`属性的 getter 和 setter。我们还需要更新`GetInvoiceItemsText`函数以在计算中纳入折扣。
```

```markdown
# 发票视图模型与表单交互

## 实现视图模型逻辑

首先，在 `TInvoiceViewModel` 中实现 `DiscountApplied` 属性的读写方法，并完善 `GetInvoiceItemsText` 方法以处理折扣计算。

```pascal
type
TInvoiceViewModel = class(TInterfacedObject, IInvoiceViewModelInterface)
private
    ...
    procedure SetDiscountApplied(const discount: boolean);
    function GetDiscountApplied: boolean;
public
    ...
end;
...

function TInvoiceViewModel.GetDiscountApplied: boolean;
begin
    result := fDiscountChecked;
end;

procedure TInvoiceViewModel.SetDiscountApplied(const discount: boolean);
begin
    fDiscountChecked := discount;
end;

function TInvoiceViewModel.GetInvoiceItemsText: TInvoiceItemsText;
var
    ...
    tmpDiscount: Currency;
begin
    ...
    tmpRunning := 0.00;
    tmpDiscount := 0.00;
    tmpInvoiceItems := TObjectList.Create;
    fModel.GetInvoiceItems(tmpInvoiceItems);
    for i := 0 to tmpInvoiceItems.Count - 1 do
    begin
        tmpLen := Length(fInvoiceItemsText.DescriptionText) + 1;
        SetLength(fInvoiceItemsText.DescriptionText, tmpLen);
        SetLength(fInvoiceItemsText.QuantityText, tmpLen);
        SetLength(fInvoiceItemsText.UnitPriceText, tmpLen);
        SetLength(fInvoiceItemsText.PriceText, tmpLen);
        SetLength(fInvoiceItemsText.IDText, tmpLen);
        tmpItem := TItem.Create;
        fModel.GetInvoiceItemFromID(tmpInvoiceItems.Items[i].ID, tmpItem);
        fInvoiceItemsText.DescriptionText[tmpLen - 1] := tmpItem.Description;
        tmpItem.Free;
        fInvoiceItemsText.QuantityText[tmpLen - 1] := tmpInvoiceItems.Items[i].Quantity.ToString;
        fInvoiceItemsText.UnitPriceText[tmpLen - 1] := Format('%10.2f', [tmpInvoiceItems.Items[i].UnitPrice]);
        fInvoiceItemsText.PriceText[tmpLen - 1] :=
            Format('%10.2f', [tmpInvoiceItems.Items[i].UnitPrice * tmpInvoiceItems.Items[i].Quantity]);
        fInvoiceItemsText.IDText[tmpLen - 1] := tmpInvoiceItems.Items[i].ID.ToString;
    end;
    tmpInvoiceItems.Free;
    tmpRunning := fModel.InvoiceRunningBalance;
    if fDiscountChecked then
        tmpDiscount := fModel.InvoiceDiscount;
    fInvoiceItemsText.InvoiceRunningBalance := Format('%10.2f', [tmpRunning]);
    fInvoiceItemsText.InvoiceDiscountFigure := Format('%10.2f', [tmpDiscount]);
    fInvoiceItemsText.InvoiceTotalBalance := Format('%10.2f', [tmpRunning - tmpDiscount]);
    fPrintButtonEnabled := fModel.NumberOfInvoiceItems > 0;
    Result := fInvoiceItemsText;
end;
```

## 连接视图与视图模型

接下来，连接用户界面。转到 `View.InvoiceForm`，编写 `CheckBoxDiscount` 的 `change` 事件。然后更新 `UpdateBalances` 方法以包含折扣金额和复选框状态。

```pascal
type
TSalesInvoiceForm = class(TForm)
    ...
    procedure CheckBoxDiscountChange(Sender: TObject);
private
    ...
public
    ...
end;
...

procedure TSalesInvoiceForm.CheckBoxDiscountChange(Sender: TObject);
begin
    fViewModel.DiscountApplied := CheckBoxDiscount.IsChecked;
    fInvoiceItemsText := fViewModel.InvoiceItemsText;
    UpdateBalances;
end;

procedure TSalesInvoiceForm.UpdateBalances;
begin
    ...
    LabelDiscount.Text := fInvoiceItemsText.InvoiceDiscountFigure;
    CheckBoxDiscount.IsChecked := fViewModel.DiscountApplied;
end;
```

编译并运行项目。添加一个享有折扣的客户，添加几个项目，然后选中和取消选中折扣复选框。您应该能够看到金额已更新。

## 打印发票并关闭表单

当用户尝试打印发票时，`ViewModel` 会改变动画指示器和打印标签的可见性，并将请求推送给 `Model`。然后，`ViewModel` 通知 `View` 流程已完成。会出现一条确认消息，同时发票表单向主表单发送一条消息以更新销售额数据。最后，表单关闭。再次强调，起点是接口声明。

1.  在 `Model.Interfaces` 中，声明两个相同的过程（`PrintInvoice`），一个用于 `Model`，一个用于 `ViewModel`。

    ```pascal
    IInvoiceModelInterface = interface
    ...
    procedure PrintInvoice;
    end;

    IInvoiceViewModelInterface = interface
    ...
    procedure PrintInvoice;
    end;
    ```

2.  在 `Model.Invoice` 单元中实现 `PrintInvoice`。

    ```pascal
    type
    TInvoiceModel = class (TInterfacedObject, IInvoiceModelInterface)
    private
        ...
        procedure PrintInvoice;
    public
        ...
    end;
    ...

    procedure TInvoiceModel.PrintInvoice;
    begin
        fDatabase.SaveCurrentSales(fRunningBalance - fDiscount);
    end;
    ```

3.  基于第 2 章开发的原始 `POSApp`，我们希望当用户打印发票时动画指示器和打印标签能够显示出来。在 MVVM 设计中，这意味着 `View` 需要知道何时更新控件的状态，这些信息来自 `ViewModel`。之前开发的 `ProSu` 框架在这里再次派上用场。`ViewModel` 将通知 `View` 更新组件状态。

4.  在发票打印完成后也有类似的行为预期。我们需要在 `Model.ProSu.InterfaceActions` 中声明一个新的接口动作，如下所示。

    ![A371064_1_En_7_Figd_HTML.gif](img/A371064_1_En_7_Figd_HTML.gif)
```

5. `ViewModel.Invoice` 单元操纵 `View` 的状态，访问 `Model`，并实现 `View` 的逻辑。

![A371064_1_En_7_Fige_HTML.gif](img/A371064_1_En_7_Fige_HTML.gif)

6. 在 `View.Invoice` 中，我们在 `NotificationFromProvider` 过程中处理通知，并编写 `PrintInvoice` 的点击事件。

```
type
TSalesInvoiceForm = class(TForm)
...
procedure ButtonPrintInvoiceClick(Sender: TObject);
private
...
end;
...
procedure TSalesInvoiceForm.ButtonPrintInvoiceClick(Sender: TObject);
begin
fViewModel.PrintInvoice;
end;
...
procedure TSalesInvoiceForm.NotificationFromProvider(
const notifyClass: INotificationClass);
...
begin
if notifyClass is TNotificationClass then
begin
tmpNotifClass:=notifyClass as TNotificationClass;
if actInvoiceItemsChanges in tmpNotifClass.Actions then
UpdateInvoiceGrid;
if actPrintingStart in tmpNotifClass.Actions then
begin
AniIndicatorProgress.Visible:=fViewModel.AniIndicatorProgressVisible;
LabelPrinting.Visible:=fViewModel.LabelPrintingVisible;
end;
if actPrintingFinish in tmpNotifClass.Actions then
begin
ShowMessage('Invoice Printed');
AniIndicatorProgress.Visible:=fViewModel.AniIndicatorProgressVisible;
LabelPrinting.Visible:=fViewModel.LabelPrintingVisible;
self.Close;
end;
end;
...
end;
```

7. 我们需要做的最后一件事情是更新 `MainForm` 中的总销售额数据。这一次，由 `InvoiceForm` 向 `MainForm` 发送消息来执行更新。在 ProSu 设计中，`InvoiceForm` 是提供者，`MainForm` 扮演订阅者的角色。

8. 在 `View.InvoiceForm` 中，添加以下代码。同时，我们还需要在 `uses` 子句中声明 `Model.ProSu.Provider`。

```
type
TSalesInvoiceForm = class(TForm)
...
private
...
fProvider: IProviderInterface
...
procedure UpdateMainBalance;
public
property Provider: IProviderInterface read fProvider;
end;
...
implementation
uses
...,  Model.ProSu.Provider;
...
procedure TSalesInvoiceForm.NotificationFromProvider(
const notifyClass: INotificationClass);
...
begin
if notifyClass is TNotificationClass then
begin
tmpNotifClass:=notifyClass as TNotificationClass;
if actInvoiceItemsChanges in tmpNotifClass.Actions then
UpdateInvoiceGrid;
if actPrintingStart in tmpNotifClass.Actions then
begin
AniIndicatorProgress.Visible:=fViewModel.AniIndicatorProgressVisible;
LabelPrinting.Visible:=fViewModel.LabelPrintingVisible;
end;
if actPrintingFinish in tmpNotifClass.Actions then
begin
ShowMessage('Invoice Printed');
AniIndicatorProgress.Visible:=fViewModel.AniIndicatorProgressVisible;
LabelPrinting.Visible:=fViewModel.LabelPrintingVisible;
UpdateMainBalance;
self.Close;
end;
end;
...
end;
...
procedure TSalesInvoiceForm.SetViewModel(
const newViewModel: IInvoiceViewModelInterface);
begin
...
fProvider:=CreateProSuProviderClass;
end;
procedure TSalesInvoiceForm.UpdateMainBalance;
var
tmpNotificationClass: TNotificationClass;
begin
tmpNotificationClass:=TNotificationClass.Create;
tmpNotificationClass.Actions:=[actUpdateTotalSalesFigure];
if Assigned(fProvider) then
fProvider.NotifySubscribers(tmpNotificationClass);
tmpNotificationClass.Free;
end;
```

9. 最后，在 `View.MainForm` 中，让主表单订阅 `InvoiceForm` 的提供者，并直接从 `ViewModel` 中获取总销售额数据。

![A371064_1_En_7_Figg_HTML.gif](img/A371064_1_En_7_Figg_HTML.gif)

![A371064_1_En_7_Figf_HTML.gif](img/A371064_1_En_7_Figf_HTML.gif)

最后一步是为取消按钮创建事件。这只是一个关闭 `View.InvoiceForm` 的直接调用。

```
type
TSalesInvoiceForm = class(TForm)
...
procedure ButtonCancelClick(Sender: TObject);
private
...
end;
...
procedure TSalesInvoiceForm.ButtonCancelClick(Sender: TObject);
begin
self.Close;
end;
```

## 总结

至此，我们已经完成了基于 MVVM 方法的 `POSApp` 的开发。在本章中，我们从用户交互向前迈进了一步，探讨了 MVVM 范式、ProSu 模式以及 MVVM 各组件间双向消息交换如何帮助我们验证用户输入。我们实现了不同类型的验证，并评估了在需要完成涉及不同步骤的流程（例如打印发票）时，`View` 和 `ViewModel` 如何同步。

### 索引

A, B, C, D, E, F, G, H
- Concept2 性能监视器

I, J, K
- 发票表单
    - 删除项目
    - 模型
    - 视图
    - 视图模型
    - 虚拟变量
    - 模型
    - 设置
    - 视图
    - 视图模型

L
- 遗留代码

M, N
- 主表单
    - 虚拟变量
    - 模型
    - 视图
    - 视图模型
- 模型-视图-视图模型 (MVVM)
    - 禁用和隐藏元素
    - 输入验证
    - 双向通信
    - 用户交互
- 单体设计方案

O
- 观察者模式

P, Q, R
- 表示模式
    - MVC
    - MVP
    - MVVM
- 提供者-订阅者 (ProSu) 框架

S
- 关注点分离 (SoC)

T, U
- 三层应用架构
    - 业务层
    - 数据访问层
    - 表示层
- 三层应用架构与 MVC
- 三层应用架构与 MVP
- 三层应用架构与 MVVM

V, W, X, Y, Z
- 视图逻辑
- 视图状态