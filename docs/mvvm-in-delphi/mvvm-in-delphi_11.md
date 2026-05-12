# 2. 设置`POSApp`

如引言所述，在本书中，我们将研究如何将应用程序转换为遵循`MVVM`模式。示例应用程序是一个用于购买服装的`POS`客户端。第一个版本将采用一种混合了用户界面和应用程序`Model`（业务逻辑）的方法。这种类型的设计被称为整体式设计，这基本上就是你在处理所谓的遗留代码时所遇到的情况，特别是如果你的应用程序是在 1980 年代和 1990 年代创建的。

> **注意**：你会在旧应用程序（遗留系统）中遇到整体式设计，但如果你在快速应用开发（`RAD`）环境（例如`Delphi`自带的`IDE`）中过于紧密地遵循开发工作流，也可能会形成这种结构。`RAD`使得为`GUI`元素生成的事件编写代码并在同一行中访问数据感知组件（非`GUI`元素）变得非常容易。这种编码的便利性会在应用程序的`Model`和表示层之间造成一种紧密耦合的设计思维。反过来，这与表示模式的理念相悖。关于`RAD`环境及其隐含方法的更多细节，请参见`Begel (2007)`和`Gerber (2007)`。

让我们将这个应用程序称为`POSApp`。`POSApp`的需求如下：

*   用户可以为一次销售创建发票。
*   用户可以通过名称选择客户，并查看他们的未结余额和折扣率（基于每个客户的预定义费率）。还有一个“零售客户”用于一般（匿名）销售。
*   用户可以在每次销售的发票中添加和移除商品，并调整数量。
*   用户可以应用相关折扣率。
*   用户可以看到销售总额。



## POSApp 表单

`POSApp` 包含两个屏幕。主屏幕（见图 2-1）显示销售总额，并包含一个允许用户开具发票的按钮。

![A371064_1_En_2_Fig1_HTML.jpg](img/A371064_1_En_2_Fig1_HTML.jpg)

图 2-1. `POSApp` 的主屏幕

第二个屏幕更为复杂，如图 2-2 所示。它包含一个弹出菜单，允许用户选择客户。然后，用户可以查看该客户的未结余额以及其享有资格获得的折扣率。

![A371064_1_En_2_Fig2_HTML.jpg](img/A371064_1_En_2_Fig2_HTML.jpg)

图 2-2. `POSApp` 的发票屏幕

表单中还有一个区域，用户可以在其中选择要销售的商品并设置数量。如果用户想从发票中删除某项，当他们右键单击商品列表时，会弹出一个弹出窗口（见图 2-3）。当前余额会显示；用户可以打印发票或取消发票。

![A371064_1_En_2_Fig3_HTML.jpg](img/A371064_1_En_2_Fig3_HTML.jpg)

图 2-3. 右键单击发票项目以显示弹出菜单

如果你认为这些屏幕在用户体验和界面设计方面并非最佳，那你是对的。该应用程序的重点不是呈现一个漂亮、优化的用户界面，而是提供一个可运行的应用程序，用以演示 MVVM 框架。

让我们开始构建 `POSApp`。

1. 打开 Delphi IDE 并创建一个新的空白多设备项目（选择文件 ➤ 新建 ➤ 多设备应用程序 ➤ 空白应用程序）。
2. 你的项目只有一个表单（`Unit1.pas`）。将表单重命名为 `MainForm`，并将标题更改为 `POSApp`。保存表单并将其命名为 `MainScreenForm.pas`。
3. 在右侧边栏中，你可以看到项目管理器。如果你看不到项目管理器，请使用“视图”菜单并选择“项目管理器”菜单项。
4. 右键单击 `Project1.exe` 标签，然后单击“保存”并输入名称 `POSApp`。
5. 右键单击项目管理器中的 `ProjectGroup1` 标签，然后选择“保存项目组”。将项目组保存为 `POSAppProjectGroup`。你很可能在 `ProjectGroup` 标签中看到不同的编号。这不影响此处的代码，你可以继续执行后续步骤。
6. 向 `MainForm` 中添加三个 `TLabel` 组件和一个 `TButton` 组件。
7. 根据图 2-4 重命名组件并编辑其属性。

![A371064_1_En_2_Fig4_HTML.jpg](img/A371064_1_En_2_Fig4_HTML.jpg)

图 2-4. `MainScreenForm` 的组件及其属性

8. 向项目中添加第二个多设备表单。除了执行第 1 步中的过程外，另一种方法是右键单击项目管理器中的 `POSApp.exe` 元素（见图 2-5），然后从向导中选择“HD 表单”。

![A371064_1_En_2_Fig5_HTML.jpg](img/A371064_1_En_2_Fig5_HTML.jpg)

图 2-5. 用于向项目添加表单的弹出菜单

9. 将表单命名为 `SalesInvoiceForm` 并保存为 `InvoiceForm.pas`。然后，使用图 2-6 添加组件、重命名它们并调整其属性。

![A371064_1_En_2_Fig6a_HTML.jpg](img/A371064_1_En_2_Fig6a_HTML.jpg) ![A371064_1_En_2_Fig6b_HTML.jpg](img/A371064_1_En_2_Fig6b_HTML.jpg) ![A371064_1_En_2_Fig6c_HTML.jpg](img/A371064_1_En_2_Fig6c_HTML.jpg) ![A371064_1_En_2_Fig6d_HTML.jpg](img/A371064_1_En_2_Fig6d_HTML.jpg)

图 2-6. `InvoiceForm` 的组件及其属性

至此，我们已经为你的应用程序创建了用户界面。使用项目 ➤ 选项菜单项，然后单击“表单”。然后，从左侧列表中选择 `InvoiceForm`，并使用相关按钮将其传输到右侧列表，如图 2-7 所示。这将阻止应用程序自动创建 `InvoiceForm`。你也可以从 `InvoiceForm.pas` 中移除以下代码。我们将手动创建表单。

![A371064_1_En_2_Fig7_HTML.jpg](img/A371064_1_En_2_Fig7_HTML.jpg)

图 2-7. `POSApp` 项目的表单选项

![A371064_1_En_2_Figa_HTML.gif](img/A371064_1_En_2_Figa_HTML.gif)

切换到 `MainScreenForm.pas` 单元。我们现在将向 `ButtonInvoice` 添加代码，以便打开 `InvoiceForm`。选择 `ButtonInvoice`，单击 `OnClick` 事件（或直接单击按钮本身），并添加以下代码。你还需要确保在单元的 `uses` 子句中声明了 `InvoiceForm`。

```pascal
uses
..., InvoiceForm;
procedure TMainForm.ButtonInvoiceClick(Sender: TObject);
var
tmpInvoiceForm: TSalesInvoiceForm;
begin
tmpInvoiceForm:=TSalesInvoiceForm.Create(self);
tmpInvoiceForm.ShowModal;
end;
```

编译并运行应用程序。单击“开具发票”按钮。现在你应该能够看到发票表单了。

## 混合业务与表示层

在本节中，我们将以混合业务逻辑和表示层的方式来开发 `POSApp`。我们将遵循使用 RAD 工具且开发者不考虑任何设计模式（称为单体设计）时演变出的典型设计。然后，在本书的其余部分，我们将把这个应用程序重构为 MVVM 模式。

我们需要为 `POSApp` 定义以下实体（类）：

*   `TCustomer`：一个表示客户的类，用于跟踪客户姓名、当前未结余额、客户有资格享受的折扣率以及客户 ID。
*   `TItem`：一个包含待售商品的类。它有商品描述、价格和 ID 号字段。
*   `TInvoice`：一个表示发票的类。它具有 ID 字段和序列号（发票编号）。
*   `TInvoiceItem`：每张发票都包含特定交易的商品。此类为每个发票项目维护以下数据：ID（序号）、`ItemID`、`InvoiceID`（商品所属的发票）、每件商品的价格以及商品数量。

### 类的声明

为了保持代码的组织性，我们将所有类的声明放在一个单元中。向项目添加一个新单元（你可以使用弹出菜单中的“添加新项 ➤ 单元”选项，如图 2-5 所示），并将其保存为 `Declarations.pas`。然后，向该单元添加以下代码。

```pascal
unit Declarations;
interface
type
TCustomer = class
private
fID: Integer;
fName: string;
fDiscountRate: Double;
fBalance: Currency;
public
property ID: integer read fID write fID;
property Name: string read fName write fName;
property DiscountRate: double read fDiscountRate write fDiscountRate;
property Balance: Currency read fBalance write fBalance;
end;
TItem = class
private
fID: Integer;
fDescription: string;
fPrice: Currency;
public
property ID: integer read fID write fID;
property Description: string read fDescription write fDescription;
property Price: Currency read fPrice write fPrice;
end;
TInvoice = class
private
fID: integer;
fNumber: integer;
fCustomerID: integer;
public
property ID: Integer read fID write fID;
property Number: Integer read fNumber write fNumber;
property CustomerID: Integer read fCustomerID write fCustomerID;
end;
TInvoiceItem = class
private
fID: integer;
fInvoiceID: integer;
fItemID: integer;
fUnitPrice: Currency;
fQuantity: integer;
public
property ID: integer read fID write fID;
property InvoiceID: integer read fInvoiceID write fInvoiceID;
property ItemID: integer read fItemID write fItemID;
property UnitPrice: Currency read fUnitPrice write fUnitPrice;
property Quantity: Integer read fQuantity write fQuantity;
end;
implementation
end.
```



### 数据库单元

创建一个新的单元并将其保存为 `Database.pas`。该单元代表应用程序的持久化介质。在实际应用中，你很可能使用本地和/或远程数据库，但在本例中，我们将使用硬编码数据。我们将在类的 `Create` 事件中手动生成客户记录、余额和折扣率。

现在，我们将创建一个 `TDatabase` 类来模拟“持久化”数据。在 `Database.pas` 单元的 `interface` 部分，添加以下代码：

```
uses Declarations, System.Generics.Collections;
type
TDatabase = class
private
fCustomers: TObjectList;
fItems: TObjectList;
public
constructor Create;
destructor Destroy; override;
end;
```

我们创建的类并没有提供公开私有字段的方法。在此阶段，我们将按照描述，使用构造函数来模拟在“持久化”介质中创建记录的过程。在本章后续部分，我们将进一步开发该类，以便根据我们的需求提供对私有字段的访问。

构造函数和析构函数在 `implementation` 部分的代码如下所示。如你所见，我们创建了一组客户和商品来模拟从动态存储中检索到的数据。

```
{ TDatabase }
constructor TDatabase.Create;
var
tmpCustomer: TCustomer;
tmpItem: TItem;
begin
inherited;
fCustomers:=TObjectList.Create;
//创建模拟客户
tmpCustomer:=TCustomer.Create;
tmpCustomer.ID:=1;
tmpCustomer.Name:='John';
tmpCustomer.DiscountRate:=12.50;
tmpCustomer.Balance:=-Random(5000);
fCustomers.Add(tmpCustomer);
tmpCustomer:=TCustomer.Create;
tmpCustomer.ID:=2;
tmpCustomer.Name:='Alex';
tmpCustomer.DiscountRate:=23.00;
tmpCustomer.Balance:=-Random(2780);
fCustomers.Add(tmpCustomer);
tmpCustomer:=TCustomer.Create;
tmpCustomer.ID:=3;
tmpCustomer.Name:='Peter';
tmpCustomer.DiscountRate:=0.0;
tmpCustomer.Balance:=-Random(9000);
fCustomers.Add(tmpCustomer);
tmpCustomer:=TCustomer.Create;
tmpCustomer.ID:=4;
tmpCustomer.Name:='Retail Customer';
tmpCustomer.DiscountRate:=0.0;
tmpCustomer.Balance:=0.0;
fCustomers.Add(tmpCustomer);
fItems:=TObjectList.Create;
//创建模拟待售商品
tmpItem:=TItem.Create;
tmpItem.ID:=100;
tmpItem.Description:='T-shirt';
tmpItem.Price:=13.55;
fItems.Add(tmpItem);
tmpItem:=TItem.Create;
tmpItem.ID:=200;
tmpItem.Description:='Trousers';
tmpItem.Price:=23.45;
fItems.Add(tmpItem);
tmpItem:=TItem.Create;
tmpItem.ID:=300;
tmpItem.Description:='Coat';
tmpItem.Price:=64.00;
fItems.Add(tmpItem);
tmpItem:=TItem.Create;
tmpItem.ID:=400;
tmpItem.Description:='Shirt';
tmpItem.Price:=28.00;
fItems.Add(tmpItem);
end;
destructor TDatabase.Destroy;
begin
fCustomers.Free;
fItems.Free;
inherited;
end;
```

### 总销售额

`POSApp` 的主界面有一个字段用于显示总销售额。如果要实现这一点，我们需要一种方式来存储每次开具发票时产生的销售额。与之前一样，在实际应用中，该数值通常存储在数据库中，或者通过访问数据库实时计算。这里，我使用一个普通的文本文件来跟踪发票金额。诚然，这是一种简单且欠妥的方法，但足以满足我们的需求。Delphi 通过提供 `TIniFile` 类，为我们提供了一种非常便捷的方式来满足需求。

注意

如果你不熟悉 Delphi 中的 `TIniFile` 类，请查阅此资源（DocWiki, 2016a）。

在 `TDatabase` 类中，添加一个私有字段用于保存文件的路径和文件名，以及两个过程：一个用于检索总销售额（`GetTotalSales`），另一个用于保存每张发票的销售额（`SaveCurrentSales`）。你还需要更新构造函数以及 `implementation` 部分的 `uses` 子句。

![A371064_1_En_2_Figc_HTML.gif](img/A371064_1_En_2_Figc_HTML.gif)

![A371064_1_En_2_Figb_HTML.gif](img/A371064_1_En_2_Figb_HTML.gif)

注意

在展示代码时，我尝试在范围允许的复杂性内使用良好的编程实践。在上面的代码中，我使用了 `try...finally` 块来确保即使抛出异常，INI 对象也能被正确管理。你可以通过此链接（DocWiki, 2016b）了解更多关于异常处理的知识。

我们将 `fFullFileName` 的值初始化为指向可执行文件所在的文件夹。如果你的目标设置为 Win32 且构建配置设置为 Debug，那么 `POSApp.data` 文件将被创建在：

```
{你存储项目文件的路径}\Win32\Debug
```

`GetTotalSales` 打开 INI 文件并从文件的 Sales 部分加载总销售额。`SaveCurrentSales` 获取当前发票的金额并将其添加到已保存的销售额中。

## 主窗体

我们需要实现的最后一件事是让主界面能够更新总销售额。返回到 `MainScreenForm` 单元，创建一个名为 `UpdateTotalSales` 的私有过程。

```
uses
..., Database;
type
TMainForm = class(TForm)
...
procedure FormCreate(Sender: TObject);
procedure FormDestroy(Sender: TObject);
private
procedure UpdateTotalSales;
public
{ Public declarations }
end;
```

在 `OnCreate` 事件中输入以下代码，然后编写 `UpdateTotalSales`（在类声明的任意位置点击，按下 Ctrl+Shift+C。Delphi 会自动创建该过程的框架）。

```
procedure TMainForm.FormCreate(Sender: TObject);
begin
UpdateTotalSales;
end;
procedure TMainForm.UpdateTotalSales;
var
tmpSales: Currency;
tmpDatabase: TDatabase;
begin
tmpSales:=0.00;
tmpDatabase:=TDatabase.Create;
try
tmpSales:=tmpDatabase.GetTotalSales;
finally
tmpDatabase.Free;
end;
LabelTotalSalesFigure.Text:=Format('%10.2f',[tmpSales]);
end;
```

`POSApp` 会在创建窗体时更新总销售额标签。你还希望这在 `InvoiceForm` 界面中完成发票时发生。为此，在 `ButtonInvoice` 的 `OnClick` 事件中添加对 `UpdateTotalSales` 的调用。

```
procedure TMainForm.ButtonInvoiceClick(Sender: TObject);
var
...
begin
...
UpdateTotalSales;
end;
```

## 销售发票窗体

现在，让我们转到 `InvoiceForm` 单元。打开窗体并进入 `Code` 面板。为了实现发票功能，我们需要一些变量来跟踪发票。以下字段被引入到 `TSalesInvoiceForm` 的 `private` 部分。你还需要更新该单元的 `uses` 部分。

![A371064_1_En_2_Figd_HTML.gif](img/A371064_1_En_2_Figd_HTML.gif)

我们需要初始化这些类，并在窗体关闭时释放它们。将以下代码添加到窗体的 `OnCreate` 和 `OnDestroy` 事件中。

![A371064_1_En_2_Fige_HTML.gif](img/A371064_1_En_2_Fige_HTML.gif)

检查 `InvoiceForm` 可以发现，存在一个定义用户何时可以访问哪些字段的工作流程。例如，在用户选择客户（即使是通用的匿名零售客户）之前，向发票添加商品或应用折扣是没有意义的。这意味着我们需要对组件的属性进行初始设置。一旦窗体被创建，我们就可以设置界面。将以下过程添加到窗体的 `private` 部分并完成代码。

![A371064_1_En_2_Figf_HTML.gif](img/A371064_1_En_2_Figf_HTML.gif)

首先，我们设置标签，清空弹出框，并禁用分组框。然后，我们从数据库加载客户列表（`GetCustomerList`）和商品列表（`GetItems`），并更新相关的弹出框。



### 检索数据

切换回`Database`单元，并向`TDatabase`类中添加以下函数。现在，我们将添加方法来公开先前声明的`private`字段。

```
interface
...
type
TDatabase = class
private
...
public
...
function GetCustomerList: TObjectList;
function GetItems: TObjectList;
...
end;
implementation
...
function TDatabase.GetCustomerList: TObjectList;
begin
result:=fCustomers;
end;
function TDatabase.GeTItems: TObjectList;
begin
result:=fItems;
end;
```

这些函数只需从`TDatabase`类中返回列表。回到`InvoiceForm`，`SetupGUI`过程会清空编辑框和字符串网格，并隐藏底部的动画进度指示器和标签。如果运行`POSApp`并打开一张发票，你应该能够从弹出框中选择一个客户。

在客户详情分组框中，最后需要完成的工作是：当用户从弹出框中选择客户名称时，更新显示的折扣率和未结余额字段。在`Database`单元中，客户列表存储为`TCustomer`类的对象列表。当用户在客户弹出框中进行选择时，我们只有客户的名称。因此，我们需要一种方法从名称获取`TCustomer`类。回到`Database`单元，并添加以下函数。

```
interface
...
type
TDatabase = class
private
...
public
...
function GetCustomerFromName(const nameStr: string): TCustomer;
...
end;
implementation
function TDatabase.GetCustomerFromName(const nameStr: string): TCustomer;
var
tmpCustomer: TCustomer;
begin
if not Assigned(fCustomers) then Exit;
result:=nil;
for tmpCustomer in fCustomers do
begin
if tmpCustomer.Name=nameStr then
begin
result:=tmpCustomer;
exit;
end;
end;
end;
```

现在我们有了从客户名称检索`TCustomer`类的方法。切换到`InvoiceForm`单元，点击`PopupBoxCustomer`组件的`OnChange`事件，并添加以下代码：

![A371064_1_En_2_Figg_HTML.gif](img/A371064_1_En_2_Figg_HTML.gif)

这段代码逻辑清晰；在获取到相应的`TCustomer`类后，它会相应地更新用户界面并启用相关部分。当客户弹出菜单发生变化时，代码还会清空字符串网格。

与之前从名称检索客户类的需求类似，我们需要能够从其描述中获取商品类。在`Database`单元中，添加以下方法。

```
type
TDatabase = class
private
...
public
...
function GetItemFromDescription(const desc: string): TItem;
...
end;
...
implementation
...
function TDatabase.GetItemFromDescription(const desc: string): TItem;
var
tmpItem: TItem;
begin
result:=nil;
if not Assigned(fItems) then Exit;
for tmpItem in fItems do
begin
if tmpItem.Description=desc then
begin
result:=tmpItem;
exit;
end;
end;
end;
```

### 更新窗体

当用户选择客户时，`PopupBoxItems`菜单被启用。我们将添加代码来更新所选商品和数量的列表。点击“添加商品”按钮，并添加以下代码。

![A371064_1_En_2_Figi_HTML.gif](img/A371064_1_En_2_Figi_HTML.gif)

![A371064_1_En_2_Figh_HTML.gif](img/A371064_1_En_2_Figh_HTML.gif)

该方法执行一系列验证检查，并将新的发票条目添加到`fCurrentInvoiceItems`列表中。我们使用上一个方法末尾的两个过程来更新用户界面（字符串网格和显示发票总金额的标签）。你可以用以下代码实现这两个过程。

![A371064_1_En_2_Figk_HTML.gif](img/A371064_1_En_2_Figk_HTML.gif)

![A371064_1_En_2_Figj_HTML.gif](img/A371064_1_En_2_Figj_HTML.gif)

我们需要为之前提到的出现在`UpdateInvoiceGrid`中的`GetItemFromID`过程（位于`Database`单元）添加代码。

```
type
TDatabase = class
private
...
public
...
function GetItemFromID(const id: Integer): TItem;
...
end;
...
implementation
...
function TDatabase.GetItemFromID(const id: Integer): TItem;
var
tmpItem: TItem;
begin
result:=nil;
if not Assigned(fItems) then Exit;
for tmpItem in fItems do
begin
if tmpItem.ID=id then
begin
result:=tmpItem;
exit;
end;
end;
end;
```

运行应用程序。你应该能够向发票中添加商品，并查看更新后的发票金额。

还剩下几项工作要做。在`InvoiceForm`中，选择`PopupMenuItems`弹出菜单组件，打开项目编辑器，并创建一个标签为“删除条目”的`TMenuItem`。选择你创建的菜单项，并实现其`OnClick`事件。

```
interface
...
type
TSalesInvoiceForm = class(TForm)
...
procedure MenuItemDeleteItemClick(Sender: TObject);
private
...
public
{ Public declarations }
end;
...
implementation
...
procedure TSalesInvoiceForm.MenuItemDeleteItemClick(Sender: TObject);
var
tmpInvoiceItem: TInvoiceItem;
begin
if (StringGridItems.Selected>=0) and
(StringGridItems.Selected<=StringGridItems.RowCount-1) then
begin
for tmpInvoiceItem in fCurrentInvoiceItems do
if tmpInvoiceItem.ID=
StringGridItems.Cells[4,StringGridItems.Selected].ToInteger then
begin
fCurrentInvoiceItems.RemoveItem(tmpInvoiceItem, TDirection.FromBeginning);
break;
end;
end;
UpdateInvoiceGrid;
UpdateBalance;
end;
```

选中`CheckBoxDiscount`复选框，并编写其`OnChange`事件来更新折扣金额，因为你已经在`UpdateBalance`中考虑了折扣。

```
interface
...
type
TSalesInvoiceForm = class(TForm)
...
procedure CheckBoxDiscountChange(Sender: TObject);
private
...
public
{ Public declarations }
end;
...
implementation
...
procedure TSalesInvoiceForm.CheckBoxDiscountChange(Sender: TObject);
begin
UpdateBalance;
end;
```

当用户准备开具发票时，他们选择“打印发票”按钮。如果要取消，只需选择“取消”。这两个按钮的`OnClick`事件背后的代码如下所示：

![A371064_1_En_2_Figl_HTML.gif](img/A371064_1_En_2_Figl_HTML.gif)

“取消”按钮仅关闭窗体，而“打印发票”按钮会显示一条消息并将发票金额存储到我们的“数据库”中。

至此，我们已经完成了`POSApp`。如你所见，这种实现将访问数据库和执行计算（业务逻辑）的代码，与更新用户界面（表示层）的代码放在一起。如果你想用另一个窗体替换当前窗体，就需要花费大量时间和精力来开发新窗体的所有过程。实际上，这不必是一个完全全新的窗体。即使替换窗体中的组件，你也会面临同样的困难。

例如，在`SalesInvoiceForm`单元中，我们在多个地方执行了一些计算并相应地更新了图形用户界面元素。如果在某个时候，我们想以饼图形式显示折扣率，或者添加一个跟踪条让用户为发票项目定义数量，那么我们就需要遍历窗体内所有这些地方，并修改检索或显示这些信息的代码。这类复杂情况容易导致错误和缺陷，而通过 MVVM 方法可以将其最小化甚至避免。

### 总结

在本章中，我们创建了`POSApp`应用程序，其代码混合了业务逻辑、表示层和视图状态。换句话说，在此阶段，`POSApp`是一个高度耦合的应用程序。

到本书结束时，我们将拥有一个能够以最小工作量替换视图或图形元素的应用程序版本。在下一章中，我们将从编码角度探讨 MVVM 架构的基础，并开发一种方法，使我们能够将`POSApp`转换为 MVVM 应用程序。



