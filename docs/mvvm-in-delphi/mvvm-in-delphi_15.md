# 6. 用户交互

视图（包括窗体、控制台和其他数据呈现方式）的创建是为了向用户呈现信息和数据，并允许他们与软件进行交互。用户交互是每种设计模式（包括 MVVM）不可或缺的一部分。如第 4 章所述，本项目实现模式各元素之间双向通信的方式是使用“提供者-订阅者” (ProSu) 框架。在本章中，我们将学习如何将 ProSu 投入实践并实现用户交互。



## 选择客户

当用户从弹出框中选择客户时，`POSApp` 会从数据库中检索折扣率和未结余额，并更新 `InvoiceForm` 中的相关字段。它会启用用于发票项目和余额的组框，清除网格中所有残留项目，并重置折扣复选框。

1.  如图 4-2 所示，视图（`InvoiceForm`）作为订阅者，视图模型作为提供者。使用我们在上一章开发的项目，或者从本书附带的代码中打开 `POSAppMVVMInvoiceForm`。转到 `Model.Interfaces` 并声明一个属性来持有提供者类以及一个 getter 方法。我们还需要在 `uses` 部分中添加相关单元。

    ```
    unit Model.Interfaces;
    interface
    uses
    ..., Model.ProSu.Interfaces;
    type
    ...
    IInvoiceViewModelInterface = interface
    ...
    function GetProvider: IProviderInterface;
    ...
    property Provider: IProviderInterface read GetProvider;
    end;
    ```

2.  在 `ViewModel.Invoice` 单元中，添加 `Model.ProSu.Interfaces` 和 `Model.ProSu.Provider` 单元的引用，在 `TInvoiceViewModel` 类中声明一个 `private` 变量来持有提供者类，并开发在类接口中声明的方法。此外，在构造函数中添加代码以初始化提供者类。

    ```
    unit ViewModel.Invoice;
    interface
    ...
    implementation
    uses
    ...
    Model.ProSu.Interfaces, Model.ProSu.Provider;
    type
    TInvoiceViewModel = class(TInterfacedObject, IInvoiceViewModelInterface)
    private
    ...
    fProvider: IProSuProviderInterface;
    ...
    function GetProvider: IProviderInterface;
    public
    …
    end;
    ...
    constructor TInvoiceViewModel.Create;
    begin
    ...
    fProvider:=CreateProSuProviderClass;
    end;
    function TInvoiceViewModel.GetProvider: IProviderInterface;
    begin
    result:=fProvider;
    end;
    ...
    end.
    ```

3.  在 `View.InvoiceForm` 单元中，添加以下代码。

    ```
    unit View.InvoiceForm;
    interface
    ...
    type
    TSalesInvoiceForm = class(TForm)
    ...
    private
    ...
    fSubscriber: ISubscriberInterface;
    ...
    public
    ...
    end;
    implementation
    ...
    procedure TSalesInvoiceForm.SetViewModel(
    const newViewModel: IInvoiceViewModelInterface);
    begin
    fViewModel:=newViewModel;
    if not Assigned(fViewModel) then
    raise Exception.Create('Sales Invoice View Model is required');
    fSubscriber:=CreateProSuSubscriberClass;
    fViewModel.Provider.Subscribe(fSubscriber);
    ...
    end;
    ```

我们现在拥有一个从 ViewModel 开始、到 View 结束的通信通道。接下来，我们需要检索客户弹出框中所选客户的详细信息。

4.  转到 `Model.Declarations` 并创建此记录。

    ```
    unit Model.Declarations
    ...
    interface
    ...
    type
    ...
    TCustomerDetailsText = record
    DiscountRate,
    OutstandingBalance: string;
    end;
    implementation
    end.
    ```

5.  在 `Model.Interfaces` 中，声明 `GetCustomer` 过程。

    ```
    unit Model.Interfaces
    ...
    interface
    ...
    type
    ...
    IInvoiceModelInterface = interface
    ...
    procedure GetCustomer (const customerName: string; var customer: TCustomer);
    end;
    IInvoiceViewModelInterface = interface
    ...
    procedure GetCustomerDetails (const customerName: string; var customerDetails: TCustomerDetailsText);
    end;
    implementation
    end.
    ```

6.  在 `Model.Invoice` 中，开发实际的过程。

    ```
    unit Model.Invoice;
    interface
    ...
    implementation
    uses
    ..., System.SysUtils;
    type
    TInvoiceModel = class (TInterfacedObject, IInvoiceModelInterface)
    private
    ...
    public
    ...
    procedure GetCustomer (const customerName: string; var customer: TCustomer);
    end;
    ...
    procedure TInvoiceModel.GetCustomer(const customerName: string;
    var customer: TCustomer);
    begin
    if trim(customerName)='' then
    customer:=nil
    else
    begin
    customer.ID:=fDatabase.GetCustomerFromName(trim(customerName)).ID;
    customer.Name:=fDatabase.GetCustomerFromName(trim(customerName)).Name;
    customer.DiscountRate:=fDatabase.GetCustomerFromName(trim(customerName)).DiscountRate;customer.Balance:=fDatabase.GetCustomerFromName(trim(customerName)).Balance;
    fInvoice.CustomerID:=customer.ID;
    end;
    end;
    end.
    ```

7.  在 `ViewModel.Invoice` 中，检索客户类并根据视图逻辑转换数据。

    ![A371064_1_En_6_Figa_HTML.gif](img/A371064_1_En_6_Figa_HTML.gif)

8.  在 `View.InvoiceForm` 中获取客户详情组框组件的标签，与初始化 `InvoiceForm` 组件的文本和标题非常相似。我们编写了一个新的 `UpdateCustomerDetails` 过程，该过程最初在 `SetupGUI` 中被调用以重置字段。为此，我声明了一个私有的 `fCustomerDetailsText` 字段，并将 `uses` 声明移到了 `interface` 部分。此外，还引入了一个重置字符串网格的方法（`CleanInvoiceGrid`）。

    ![A371064_1_En_6_Figb_HTML.gif](img/A371064_1_En_6_Figb_HTML.gif)

模型是设计中访问持久化存储介质的部分。ViewModel 和 View 都不知道数据集是如何以及从哪些源被检索的。如果你检查 ViewModel 中 `GetCustomerDetails` 的代码，可以很容易地看到，这是我们决定如何在视图中呈现信息的部分。换句话说，我们已将信息的视图逻辑封装在 ViewModel 中。类似地，表单中的 `UpdateCustomerDetails` 方法不关心要呈现字段的实际内容以及哪些组框应被激活、停用或禁用；这些操作是在 ViewModel 层级完成的。

## 向发票添加项目

选择客户后，用户需要在发票中添加项目。我们有一个包含项目的弹出框菜单、一个用于输入数量的字段以及一个将项目添加到发票的按钮。添加的项目会出现在字符串网格中。



### 模型

管理发票项目属于业务逻辑的一部分，因此是模型（Model）的职责。因此，我们需要添加项目到发票、删除项目、获取发票中的项目数量以及计算发票总金额的流程。

1.  在 `Model.Interfaces` 单元的 `IInvoiceModelInterface` 声明中添加以下代码。

    ```
    IInvoiceModelInterface = interface
    ...
    procedure AddInvoiceItem(const itemDescription: string; const quantity: integer);
    procedure GetInvoiceItems (var itemsList: TObjectList);
    procedure DeleteAllInvoiceItems;
    procedure CalculateInvoiceAmounts;
    function GetInvoiceRunningBalance:Currency;
    function GetNumberOfInvoiceItems: integer;
    property InvoiceRunningBalance: Currency read GetInvoiceRunningBalance;
    property NumberOfInvoiceItems: integer read GetNumberOfInvoiceItems;
    end;
    ```

2.  在 `Model.Invoice` 单元中开发代码。

    ```
    type
    TInvoiceModel = class (TInterfacedObject, IInvoiceModelInterface)
    private
    ...
    fRunningBalance: Currency;
    function GetInvoiceRunningBalance:Currency;
    function GetNumberOfInvoiceItems: integer;
    public
    ...
    procedure AddInvoiceItem(const itemDescription: string; const quantity: integer);
    procedure GetInvoiceItems (var itemsList: TObjectList);
    procedure GetInvoiceItemFromID (const itemID: Integer; var item: TItem);
    procedure DeleteAllInvoiceItems;
    procedure CalculateInvoiceAmounts;
    end;
    ...
    procedure TInvoiceModel.AddInvoiceItem(const itemDescription: string; const quantity: integer);
    var
    tmpInvoiceItem: TInvoiceItem;
    tmpItem: TItem;
    begin
    if trim(itemDescription)='' then
    Exit;
    tmpItem:=fDatabase.GetItemFromDescription(trim(itemDescription));
    if not Assigned(tmpItem) then
    Exit;
    tmpInvoiceItem:=TInvoiceItem.Create;
    tmpInvoiceItem.ID:=tmpItem.ID;
    tmpInvoiceItem.InvoiceID:=fInvoice.ID;
    tmpInvoiceItem.UnitPrice:=tmpItem.Price;
    tmpInvoiceItem.Quantity:=quantity;
    fCurrentInvoiceItems.Add(tmpInvoiceItem);
    end;
    procedure TInvoiceModel.GetInvoiceItems(
    var itemsList: TObjectList);
    var
    tmpInvoiceItem: TInvoiceItem;
    i: integer;
    begin
    if not Assigned(itemsList) then
    Exit;
    itemsList.Clear;
    for i:=0 to fCurrentInvoiceItems.Count-1 do
    begin
    tmpInvoiceItem:=TInvoiceItem.Create;
    tmpInvoiceItem.ID:=fCurrentInvoiceItems.Items[i].ID;
    tmpInvoiceItem.InvoiceID:=fCurrentInvoiceItems.Items[i].InvoiceID;
    tmpInvoiceItem.ItemID:=fCurrentInvoiceItems.Items[i].ItemID;
    tmpInvoiceItem.UnitPrice:=fCurrentInvoiceItems.Items[i].UnitPrice;
    tmpInvoiceItem.Quantity:=fCurrentInvoiceItems.Items[i].Quantity;
    itemsList.Add(tmpInvoiceItem);
    end;
    end;
    procedure TInvoiceModel.GetInvoiceItemFromID(const itemID: Integer;
    var item: TItem);
    var
    tmpItem: TItem;
    begin
    if not Assigned(item) then
    Exit;
    tmpItem:=fDatabase.GetItemFromID(itemID);
    if Assigned(tmpItem) then
    begin
    item.ID:=tmpItem.ID;
    item.Description:=tmpItem.Description;
    item.Price:=tmpItem.Price
    end;
    end;
    procedure TInvoiceModel.CalculateInvoiceAmounts;
    var
    tmpItem: TInvoiceItem;
    begin
    fRunningBalance:=0.00;
    for tmpItem in fCurrentInvoiceItems do
    fRunningBalance:=fRunningBalance+(tmpItem.Quantity*tmpItem.UnitPrice);
    end;
    function TInvoiceModel.GetInvoiceRunningBalance: Currency;
    begin
    CalculateInvoiceAmounts;
    Result:=fRunningBalance;
    end;
    procedure TInvoiceModel.DeleteAllInvoiceItems;
    begin
    fCurrentInvoiceItems.Clear;
    end;
    function TInvoiceModel.GetNumberOfInvoiceItems: integer;
    begin
    result:=fCurrentInvoiceItems.Count;
    end;
    ```

### 视图模型

1.  在 `Model.Interface` 和 `ViewModel.Invoice` 单元中添加并开发以下流程。

    ```
    unit Model.Interface;
    implementation
    ...
    type
    ...
    IInvoiceViewModelInterface = interface
    ...
    procedure AddInvoiceItem(const itemDescription: string; const quantity: integer);
    procedure DeleteAllInvoiceItems;
    end;
    implementation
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
    public
    ...
    procedure AddInvoiceItem(const itemDescription: string; const quantity: integer);
    procedure DeleteAllInvoiceItems;
    end;
    procedure TInvoiceViewModel.AddInvoiceItem(const itemDescription: string;
    const quantity: integer);
    begin
    fModel.AddInvoiceItem(itemDescription, quantity);
    end;
    procedure TInvoiceViewModel.DeleteAllInvoiceItems;
    begin
    fModel.DeleteAllInvoiceItems;
    end;
    ```

2.  视图模型（ViewModel）负责完成所有必要的工作，将数据准备成适合呈现的形式。这里所说的“适合”意味着视图模型应以一种能够直接在窗体的字符串网格中显示的方式，将数据呈现给视图（View）。这体现了 MVVM 模式的灵活性：我们利用视图模型层根据视图的需求调整和操作数据的呈现状态，而无需更改视图（或模型）的结构元素。
3.  该字符串网格有五列，并且接收字符串。针对这种组合，有多种数据准备方式。我将使用一组与字符串网格列对应的数组。诚然，这并不是实现此效果的最佳方式，但在此例中，足以演示视图模型的功能。
4.  打开 `Model.Declarations` 并添加以下记录。

    ```
    unit Model.Declarations;
    interface
    ...
    type
    ...
    TInvoiceItemsText = record
    DescriptionText,
    QuantityText,
    UnitPriceText,
    PriceText,
    IDText: array of string;
    InvoiceRunningBalance,
    InvoiceTotalBalance: string;
    end;
    implementation
    end.
    ```

5.  在 `Model.Interfaces` 单元中声明一个属性和一个 getter 函数，并在 `ViewModel.Invoice` 中编写该流程的代码。


```delphi
unit Model.Interfaces;
interface
...
type
...
IInvoiceViewModelInterface = interface
...
function GetInvoiceItemsText: TInvoiceItemsText;
...
property InvoiceItemsText: TInvoiceItemsText read GetInvoiceItemsText;
end;
implementation
end.
unit ViewModel.Invoice;
interface
...
implementation
uses
...
type
TInvoiceViewModel = class(TInterfacedObject, IInvoiceViewModelInterface)
private
...
function GetInvoiceItemsText: TInvoiceItemsText;
public
...
end;
...
function TInvoiceViewModel.GetInvoiceItemsText: TInvoiceItemsText;
var
tmpRunning: Currency;
tmpInvoiceItems: TObjectList;
i, tmpLen: integer;
tmpItem: TItem;
begin
tmpLen:=0;
SetLength(fInvoiceItemsText.DescriptionText,tmpLen);
SetLength(fInvoiceItemsText.QuantityText,tmpLen);
SetLength(fInvoiceItemsText.UnitPriceText,tmpLen);
SetLength(fInvoiceItemsText.PriceText,tmpLen);
SetLength(fInvoiceItemsText.IDText, tmpLen);
tmpRunning:=0.00;
tmpInvoiceItems:=TObjectList.Create;
fModel.GetInvoiceItems(tmpInvoiceItems);
for i := 0 to tmpInvoiceItems.Count-1 do
begin
tmpLen:=Length(fInvoiceItemsText.DescriptionText)+1;
SetLength(fInvoiceItemsText.DescriptionText,tmpLen);
SetLength(fInvoiceItemsText.QuantityText,tmpLen);
SetLength(fInvoiceItemsText.UnitPriceText,tmpLen);
SetLength(fInvoiceItemsText.PriceText,tmpLen);
SetLength(fInvoiceItemsText.IDText, tmpLen);
tmpItem:=TItem.Create;
fModel.GetInvoiceItemFromID(tmpInvoiceItems.Items[i].ID, tmpItem);
fInvoiceItemsText.DescriptionText[tmpLen-1]:=tmpItem.Description;
tmpItem.Free;
fInvoiceItemsText.QuantityText[tmpLen-1]:=tmpInvoiceItems.Items[i].Quantity.ToString;
fInvoiceItemsText.UnitPriceText[tmpLen-1]:=format('%10.2f',[tmpInvoiceItems.Items[i].UnitPrice]);
fInvoiceItemsText.PriceText[tmpLen-1]:=
format('%10.2f',[tmpInvoiceItems.Items[i].UnitPrice*tmpInvoiceItems.items[i].Quantity]);
fInvoiceItemsText.IDText[tmpLen-1]:=tmpInvoiceItems.Items[i].ID.ToString;
end;
tmpInvoiceItems.Free;
tmpRunning:=fModel.InvoiceRunningBalance;
fInvoiceItemsText.InvoiceRunningBalance:=Format('%10.2f', [tmpRunning]);
fInvoiceItemsText.InvoiceTotalBalance:=Format('%10.2f', [tmpRunning]);
fPrintButtonEnabled:=fModel.NumberOfInvoiceItems > 0;
Result:=fInvoiceItemsText;
end;
```

最后一个过程演示了在 ViewModel 层对 Model 数据进行典型操作，以呈现视图逻辑。它还改变了打印按钮的状态，使视图状态与数据状态同步。

### 视图

在`InvoiceForm`中，我们需要从 ViewModel 检索更新后的数据，并在表单中呈现。

在`View.InvoiceForm`中，声明一个名为`fInvoiceItemsText`的私有变量，并为“添加”按钮的点击事件添加代码。我们还需要一个更新字符串网格中项目的过程（`UpdateInvoiceGrid`），以及一个更新发票总计余额的过程（`UpdateBalances`）。以下代码（以**粗体**标出）还更新了`SetViewModel`过程，使其调用`UpdateBalances`，以便用发票余额初始化标签。

![A371064_1_En_6_Figd_HTML.gif](img/A371064_1_En_6_Figd_HTML.gif)

![A371064_1_En_6_Figc_HTML.gif](img/A371064_1_En_6_Figc_HTML.gif)

更新带有发票项目的网格的最简单方法是在`ButtonAddItemClick`事件中调用`UpdateInvoiceGrid`。但我们不打算采用这种方法。相反，我们将请求 ViewModel 通知视图发票项目已发生变化，因此是时候刷新字符串网格了。

为了实现这一效果，我们将使用第 4 章开发的 ProSu 框架。

1.  在`Model.ProSu.InterfaceActions`中添加一个动作（`actInvoiceItemsChanged`），用于表示需要更新带有发票项目的网格。

    ```
    unit Model.ProSu.InterfaceActions;
    interface
    type
    TInterfaceAction = (actUpdateTotalSalesFigure, actInvoiceItemsChanged);
    TInterfaceActions = set of TInterfaceAction;
    implementation
    end.
    ```

2.  在`View.InvoiceForm`中，声明一个新的过程（`NotificationFromProvider`），用于从消息提供者触发动作，将其注册到提供者，并编写更新网格的代码。

    ![A371064_1_En_6_Fige_HTML.gif](img/A371064_1_En_6_Fige_HTML.gif)

3.  在`ViewModel.Invoice`中，创建一个新的过程，用于向订阅者发送消息（`SendNotification`）。按如下方式在`AddInvoiceItem`和`DeleteAllInvoiceItems`中调用它。

    ![A371064_1_En_6_Figf_HTML.gif](img/A371064_1_En_6_Figf_HTML.gif)

编译`POSApp`并运行。从弹出框中选择一个客户。选择一个项目，尝试将其添加到发票中。您应该能够看到网格更新了项目和余额。

您可能会争辩说，在此视图中无需创建通知循环来获取发票项目网格的更新。我们可以很容易地在视图中检索`fViewModel.InvoiceItemsText`并发布数据。这确实正确，并且也能很好地工作。我在此选择使用 ProSu 的原因是想展示 ViewModel（或 Model）如何发起通信。

例如，在真实应用中，我们可能会遇到由于供需关系导致商品价格实时变化的情况。由于我们构建此应用的方式，我们可以轻松实现此场景。即使客户正在开具发票，ViewModel 也可以发送`actInvoiceItemsChanged`来报告任何更新。

> **注意：** 此阶段的 GUI 存在一个小问题。如果您选择一个客户并向发票中添加几个项目，您可以看到余额。从弹出框中选择另一个客户会清空网格，但不会初始化余额。这是因为我们没有从 Model 中删除发票项目。要修复此问题，请在`View.InvoiceForm`的`PopupBoxCustomerChange`过程中添加以下代码。

```
procedure TSalesInvoiceForm.PopupBoxCustomerChange(Sender: TObject);
begin
fViewModel.GetCustomerDetails(PopupBoxCustomer.Text,fCustomerDetailsText);
fViewModel.DeleteAllInvoiceItems;
PopupBoxItems.ItemIndex:=-1;
UpdateCustomerDetails;
end;
```

### 总结

本章我们迈出了几大步。我们转换了`InvoiceForm`中最重要的部分，以在业务逻辑、视图状态和视图逻辑之间建立边界。我们还看到了上一章中开发的方法，以及之前学到的工具和概念，是如何共同服务于 MVVM 设计目标的。

