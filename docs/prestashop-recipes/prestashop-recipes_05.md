# 4. 类与控制器

类的概念源于面向对象编程范式。在该范式中，对象和类的概念紧密相关。对象是此范式的核心元素，它们试图与“现实生活”中的对象建立对应关系。我们可以创建一个名为`Dog`的对象，它试图代表现实中的狗，并包含其许多属性（如颜色、身高）和功能（如吠叫、进食、睡眠）。要创建`Dog`对象，我们需要一个可遵循的“蓝图”或可依据构建的“模型”；这个蓝图或模型就是类。

类通过属性和功能来描述对象将如何呈现。对象则是类的具体实现。对象是具体的，而类更像是对对象是什么的描述。PrestaShop 使用 PHP 开发，PHP 是一种面向对象的编程语言，融合了类、对象、继承等概念。

继承是面向对象范式相关的另一个概念。它指的是一个类从其他类继承，从而获得其所有方法和属性的能力。随着本章节不同配方的推进，我们将逐步探讨所有这些概念。

控制器体现了 MVC（模型-视图-控制器）范式的主要组件之一，PrestaShop 正是这一范式的典型代表。在该范式中，应用程序通常分为三层：模型层（与数据库操作相关）、视图层（与模板及浏览器中显示的所有内容相关，如 CSS、JS 等）以及控制器层（与用户从商店请求 URL 后执行的逻辑相关）。

在本章中，我们将研究多种自定义 PrestaShop 类和控制器的配方。在许多情况下，这些自定义将扩展 PrestaShop 的功能和行为。您将学习以下内容：

*   如何向`Product`类添加新字段
*   如何在 PrestaShop 后台的产品编辑页面添加新选项卡
*   如何使用模块在后台的产品编辑页面添加新选项卡
*   如何在产品页面上显示新产品字段
*   如何为虚拟产品启用组合
*   如何向多个收件人发送订单确认消息
*   如何获取产品价格
*   如何获取产品名称和数量
*   如何获取产品类别和特性
*   如何获取订单总额

> **注意：** PrestaShop 类位于 PrestaShop 包根目录的“classes”文件夹中。控制器同样位于 PrestaShop 包根目录的“controllers”文件夹中。每个控制器文件都以`Controller`后缀结尾。

## 4-1. 为产品类添加视图字段

### 问题

您想为 PrestaShop 网站的产品添加新字段。

### 解决方案

假设我们想为 PrestaShop 产品添加一个“预订日期”字段，或许是为了能够知道某个特定产品/服务从何时起被网站上预订或购买。此字段将在后台的产品编辑页面可见。

为了实现此自定义，我们将修改 PrestaShop 数据库中的`product`和`product_shop`表。我们还将修改位于`classes/Product.php`文件中的`Product`类，以及位于`your_admin_folder/themes/default/template/controllers/products`目录下的`informations.tpl`模板文件。

> **注意：** 请记住，`your_admin_folder`是 PrestaShop 包中原有的“admin”文件夹，在安装 PrestaShop 时会重命名；它包含后台的所有文件。

### 工作原理

首先，我们将`classes/Product.php`文件复制到`override/classes`文件夹。然后，编辑其中包含的`Product`类，将其名称改为“Product”并使其继承自`ProductCore`。（清单 4-1）

```
class Product extends ProductCore {
...
}
```

**清单 4-1.** 在`override/classes/Product.php`中重命名类

接下来，添加`$booking_dates`变量，该变量将代表 PrestaShop 产品的新字段。我们将其添加到`$available_now`字段变量之后，如清单 4-2 所示。

```
class ProductCore extends ObjectModel
{
/** @var string 税率名称 */
public $tax_name;
/** @var string 税率 */
public $tax_rate;
/** @var int 制造商 ID */
public $id_manufacturer;
/** @var int 供应商 ID */
public $id_supplier;
/** @var int 默认分类 ID */
public $id_category_default;
/** @var int 默认商店 ID */
public $id_shop_default;
/** @var string 制造商名称 */
public $manufacturer_name;
/** @var string 供应商名称 */
public $supplier_name;
/** @var string 名称 */
public $name;
/** @var string 长描述 */
public $description;
/** @var string 短描述 */
public $description_short;
/** @var int 可用数量 */
public $quantity = 0;
/** @var int 加入购物车的最小数量 */
public $minimal_quantity = 1;
/** @var string 现可购买 */
public $available_now;
/** @var string 预订日期 */
public $booking_dates;
/** @var string 稍后购买 */
public $available_later;
```

**清单 4-2.** 添加了`$booking_dates`变量的产品类片段

要完成对`Product`类的编辑，我们需要将其添加到`$definition`数组中，定义其类型（`STRING`）和验证方式。（清单 4-3）

```
public static $definition = array(
'table' => 'product',
'primary' => 'id_product',
'multilang' => true,
'multilang_shop' => true,
'fields' => array(
/* 经典字段 */
'id_shop_default' =>            array('type' => self::TYPE_INT, 'validate' => 'isUnsignedId'),
'id_manufacturer' =>            array('type' => self::TYPE_INT, 'validate' => 'isUnsignedId'),
'id_supplier' =>                array('type' => self::TYPE_INT, 'validate' => 'isUnsignedId'),
'booking_dates' =>              array('type' => self::TYPE_STRING, 'shop' => true, 'validate' => 'isGenericName'),
...
```

**清单 4-3.** 产品类中添加了`booking_dates`字段的`$definition`数组片段

在完成对`Product`类的这些修改后，还需要将其反映到 PrestaShop 数据库中。为此，我们将访问 phpMyAdmin，并向`product`和`product_shop`表中添加一个新的`booking_dates`列。

访问 phpMyAdmin 后，选择您的 PrestaShop 数据库。在顶部菜单中，点击“结构”选项卡。在`available_now`列之后添加新列，类型为长度为 255 的`varchar`，并允许空值（图 4-1）。

![A431671_1_En_4_Fig1_HTML.jpg](img/A431671_1_En_4_Fig1_HTML.jpg)

**图 4-1.** 为`product`和`product_shop`表定义新列`booking_dates`

最后，我们将编辑`your_admin_folder/themes/default/template/controllers/products/informations.tpl`文件。这是后台显示产品编辑页面的模板文件；让我们在`product-pack-container` div 之后添加一个新的 HTML `div`元素。（清单 4-4）

```
{* 添加的 Div 元素 *}
<div class="form-group">
    <label class="control-label col-lg-3">
        {l s='预订日期'}
    </label>
    <div class="col-lg-9">
        <input type="text" name="booking_dates" id="booking_dates" value="{$booking_dates|htmlentitiesUTF8}"/>
    </div>
</div>
```

**清单 4-4.** 添加到`informations.tpl`模板文件的片段

现在，我们可以进入后台，编辑一个产品，并看到我们的新字段已可用，如图 4-2 所示。

![A431671_1_En_4_Fig2_HTML.jpg](img/A431671_1_En_4_Fig2_HTML.jpg)

**图 4-2.** 带有新`booking_dates`字段的 PrestaShop 后台产品页面

在本配方中，我们展示了如何为 PrestaShop 的产品创建新字段。在后续的配方中，我们将探讨如何为 PrestaShop 产品创建新选项卡。

## 4-2. 在 PrestaShop 后台的产品编辑页面添加新选项卡

### 问题

您想为 PrestaShop 后台的产品编辑页面添加一个新选项卡，或许是为了显示额外的产品字段或附加的产品信息。



### 解决方案

在本书中，我们将介绍两种在 PS 后台的产品编辑页面添加新选项卡的方法。第一种方法将在本食谱中介绍，即通过直接修改或覆盖 PrestaShop 文件来完成所需的定制；第二种方法则是通过开发并安装一个具有所需功能（添加新选项卡）的模块来实现定制。这种方法将在食谱 4-3 中演示。

### 工作原理

为了添加新选项卡，我们需要编辑 `controllers/admin/AdminProductsController.php` 文件。打开文件后，找到 `_construct()` 方法，定位到 `$this->available_tabs_lang` 和 `$this->available_tabs` 的赋值代码，然后按照代码清单 4-5 所示添加你的新选项卡。

```
$this->available_tabs_lang = array(
'Informations' => $this->l('信息'),
'Pack' => $this->l('套装'),
'VirtualProduct' => $this->l('虚拟产品'),
'Prices' => $this->l('价格'),
'Seo' => $this->l('SEO'),
'Images' => $this->l('图片'),
'Associations' => $this->l('关联'),
'Shipping' => $this->l('配送'),
'Combinations' => $this->l('组合'),
'Features' => $this->l('特性'),
'Customization' => $this->l('定制'),
'Attachments' => $this->l('附件'),
'Quantities' => $this->l('数量'),
'Suppliers' => $this->l('供应商'),
'Warehouses' => $this->l('仓库'),
'Bookings' => $this->l('预约'),
);
$this->available_tabs = array('Quantities' => 6, 'Warehouses' => 14);
if ($this->context->shop->getContext() != Shop::CONTEXT_GROUP) {
$this->available_tabs = array_merge($this->available_tabs, array(
'Informations' => 0,
'Pack' => 7,
'VirtualProduct' => 8,
'Prices' => 1,
'Seo' => 2,
'Associations' => 3,
'Images' => 9,
'Shipping' => 4,
'Combinations' => 5,
'Features' => 10,
'Customization' => 11,
'Attachments' => 12,
'Suppliers' => 13,
'Bookings' => 15
));
}
代码清单 4-5. 编辑 `_construct()` 方法以添加新的预约选项卡
```

以此为例，并遵循食谱 4-1 中介绍的方法，我们将创建一个与预约相关的选项卡，并使用在食谱 4-1 中添加的产品预约字段。

代码清单 4-5 中显示的第一个数组允许我们为每个选项卡指定一个翻译字符串，第二个数组则定义了每个选项卡的名称。

注意

在 `available_tabs` 数组中，我们定义了每个选项卡的名称及其关联的值，该值指示了它在包含所有选项卡的左侧面板中的位置。因此，更改或交换这些数字将会改变选项卡在产品页面上的显示顺序。

一旦我们执行了这些简单的编辑，新的“预约”选项卡就应该在后台中显示出来，如图 4-3 所示。

![A431671_1_En_4_Fig3_HTML.jpg](img/A431671_1_En_4_Fig3_HTML.jpg)

图 4-3.

PS 后台产品编辑页面中的预约选项卡

如果我们现在点击这个选项卡，会发现它是空的；它没有显示任何内容。我们如何才能让它显示一个包含“预约日期”文本字段的表单，就像我们在食谱 4-1 中添加的那样呢？

要在选项卡中显示内容，我们需要创建一个 `.tpl` 文件，其文件名必须与选项卡名称完全一致（使用小写字母），并将其存放在 `your_admin_folder/themes/default/template/controllers/products` 目录下。在这个例子中，文件路径应为 `your_admin_folder/themes/default/template/controllers/products/bookings.tpl`（图 4-4）。

![A431671_1_En_4_Fig4_HTML.jpg](img/A431671_1_En_4_Fig4_HTML.jpg)

图 4-4.

显示 `bookings.tpl` 模板文件的 `your_admin_folder/themes/default/template/controllers/products` 文件夹

这是添加到 `bookings.tpl` 文件中的内容。其中部分内容来自 `informations.tpl` 模板（代码清单 4-6）。

```

 {l s='预约'}

{l s='预约日期'}

booking_dates|htmlentitiesUTF8}"/>

getAdminLink('AdminProducts')|escape:'html':'UTF-8'}{if isset($smarty.request.page) && $smarty.request.page > 1}&amp;submitFilterproduct={$smarty.request.page|intval}{/if}" class="btn btn-default"> {l s='取消'}
 {l s='保存'}
 {l s='保存并继续'}

代码清单 4-6.
bookings.tpl 文件的内容
```

"form-group" 的 div 元素代码与我们在食谱 4-1 中使用的代码相同。"panel-footer" 的 div 元素定义了后台大多数分区中都有的底部区域，其中包含“保存”和“保存并继续”按钮，或者像产品编辑页面中那样同时包含这两个按钮。

现在，我们可以在“预约”选项卡中看到一些内容，如图 4-5 所示。

![A431671_1_En_4_Fig5_HTML.jpg](img/A431671_1_En_4_Fig5_HTML.jpg)

图 4-5.

产品编辑页面中的预约部分

在下一节中，我们将看到如何通过使用模块来实现相同的结果，而不是覆盖或直接编辑 PS 文件。

## 4-3. 使用模块在后台产品编辑页面添加新选项卡

### 问题

你想在 PS 后台的产品编辑页面中添加一个新选项卡，可能是为了显示额外的产品字段或附加产品信息，并且你希望通过一个模块来实现这一添加。


### 解决方案

为解决此问题，我们将首先构建模块的核心组成部分（`.php` 和 `.tpl` 文件），正如前几章中我们已经掌握的方法。如在配方 4-2 中所示，我们将演示如何为产品编辑页面添加一个新标签页，创建一个与预订相关的模块。

首先，在模块文件夹中创建一个 `bookings` 文件夹，然后添加当前所需的文件：`bookings.php` 和 `logo.png`（或 `logo.gif`）。PHP 主文件（`bookings.php`）的开头部分应如代码清单 4-7 所示。

```
name = 'bookings';
$this->tab = 'front_office_features';
$this->version = '1.0.0';
$this->author = 'Arnaldo Perez Castano';
$this->need_instance = 0;
$this->ps_versions_compliancy = array('min' => '1.6', 'max' => _PS_VERSION_);
$this->bootstrap = true;
parent::__construct();
$this->displayName = $this->l('Bookings');
$this->description = $this->l('Add Bookings Tab to product edit page');
$this->confirmUninstall = $this->l('Are you sure you want to uninstall?');
}
代码清单 4-7.
预订模块的 __construct() 方法
```

这足以让我们的新模块显示在 PS 后台的“模块与服务”区域，如图 4-6 所示。

![A431671_1_En_4_Fig6_HTML.jpg](img/A431671_1_En_4_Fig6_HTML.jpg)

图 4-6.

预订模块显示在 PS 后台的模块列表中

让我们来看看该模块的 `install()` 和 `uninstall()` 方法，如代码清单 4-8 所示。

```
public function install()
{
if (!parent::install() ||
!$this->registerHook('displayAdminProductsExtra'))
return false;
return true;
}
public function uninstall()
{
if (!parent::uninstall())
return false;
return true;
}
代码清单 4-8.
预订模块的 install() 和 uninstall() 方法
```

请注意，我们注册了两个尚未研究过的钩子。`displayAdminProductsExtra` 钩子将允许我们为产品编辑页面添加新标签页，如代码清单 4-9 所示。

```
public function hookdisplayAdminProductsExtra($params)
{
$product = new Product((int)Tools::getValue('id_product'));
if (Validate::isLoadedObject($product))
{
$this->context->smarty->assign(array(
'bookings' => $product->booking_dates
));
return $this->display(__FILE__, 'bookings.tpl');
}
}
代码清单 4-9.
hookdisplayAdminProductsExtra() 方法
```

在 `displayAdminProductsExtra()` 方法中，我们使用 `Validate` 类的 `isLoadedObject()` 方法来检查对象是否已正确加载。如果已加载，则分配 `bookings` Smarty 变量并显示 `bookings.tpl` 模板，如图 4-7 所示。

![A431671_1_En_4_Fig7_HTML.jpg](img/A431671_1_En_4_Fig7_HTML.jpg)

图 4-7.

安装模块后的结果

如图 4-7 所示，得到的结果与配方 4-2 完全相同。另请注意，在本配方及配方 4-2 中，我们都假设 `bookings_date` 字段已添加到 `Product` 类和 PS 数据库中。

> **注意**：通过模块创建新标签页时，一个有用的钩子是 `actionProductUpdate` 钩子，它在产品发生更改时被调用，允许我们从标签页中获取数据并进行处理。

## 4-4. 在产品页面上显示新的产品字段

### 问题

你已在 PS 数据库中创建了一个新的产品列，并在 `Product` 类中创建了相应的新字段。现在你希望在产品页面上显示该新字段。

### 解决方案

延续本章一直遵循的思路，假设我们已在 PS 数据库中，特别是在产品表中，创建了一个 `booking_dates` 字段，并且在 `Product` 类中也有相应字段。

要在产品页面上显示这个新字段，我们只需编辑 `product.tpl` 模板文件。如果需要添加一些额外信息，或者使模板文件中的代码更易读，我们也可以编辑 `ProductController.php` 文件。


### 工作原理

回想一下在秘籍 4-1 中创建的新产品字段，如果我们希望以最纯粹的形式将该新字段添加到产品页面，只需在 `themes/your_theme/product.tpl` 中合适的位置添加清单 4-10 中的代码（不考虑 HTML 元素）。

```
 Booking {$product->booking_dates}
清单 4-10.
在 product.tpl 中添加的 booking_dates 产品字段
```

如图 4-8 所示，`booking_dates` 字段的值现在将显示在产品页面上。

![A431671_1_En_4_Fig8_HTML.jpg](img/A431671_1_En_4_Fig8_HTML.jpg)

**图 4-8.** 产品页面上显示的 `booking_dates` 字段值

如果我们想执行比仅显示 `booking_dates` 字段更复杂的操作（例如预处理阶段），可以在 `controllers/front/ProductController.php` 文件中添加一个新的 Smarty 变量来封装该预处理阶段的结果。

编辑或覆盖 `ProductController.php` 文件，并找到 `initContent()` 方法。在接近末尾处，你将看到清单 4-11 中的代码。

```
$this->context->smarty->assign(array(
'stock_management' => Configuration::get('PS_STOCK_MANAGEMENT'),
'customizationFields' => $customization_fields,
'id_customization ' => empty($customization_datas) ? null : $customization_datas[0]['id_customization'],
'accessories' => $accessories,
'return_link' => $return_link,
'product' => $this->product,
'booking' => $this->product->booking_dates,
'product_manufacturer' => new Manufacturer((int)$this->product->id_manufacturer, $this->context->language->id),
'token' => Tools::getToken(false),
'features' => $this->product->getFrontFeatures($this->context->language->id),
'attachments' => (($this->product->cache_has_attachments) ? $this->product->getAttachments($this->context->language->id) : array()),
'allow_oosp' => $this->product->isAvailableWhenOutOfStock((int)$this->product->out_of_stock),
'last_qties' =>  (int)Configuration::get('PS_LAST_QTIES'),
'HOOK_EXTRA_LEFT' => Hook::exec('displayLeftColumnProduct'),
'HOOK_EXTRA_RIGHT' => Hook::exec('displayRightColumnProduct'),
'HOOK_PRODUCT_OOS' => Hook::exec('actionProductOutOfStock', array('product' => $this->product)),
'HOOK_PRODUCT_ACTIONS' => Hook::exec('displayProductButtons', array('product' => $this->product)),
'HOOK_PRODUCT_TAB' =>  Hook::exec('displayProductTab', array('product' => $this->product)),
'HOOK_PRODUCT_TAB_CONTENT' =>  Hook::exec('displayProductTabContent', array('product' => $this->product)),
'HOOK_PRODUCT_CONTENT' =>  Hook::exec('displayProductContent', array('product' => $this->product)),
'display_qties' => (int)Configuration::get('PS_DISPLAY_QTIES'),
'display_ht' => !Tax::excludeTaxeOption(),
'jqZoomEnabled' => Configuration::get('PS_DISPLAY_JQZOOM'),
'ENT_NOQUOTES' => ENT_NOQUOTES,
'outOfStockAllowed' => (int)Configuration::get('PS_ORDER_OUT_OF_STOCK'),
'errors' => $this->errors ,
'body_classes' => array(
$this->php_self.'-'.$this->product->id,
$this->php_self.'-'.$this->product->link_rewrite,
'category-'.(isset($this->category) ? $this->category->id : ''),
'category-'.(isset($this->category) ? $this->category->getFieldByLang('link_rewrite') : '')
),
'display_discount_price' => Configuration::get('PS_DISPLAY_DISCOUNT_PRICE'),
));
清单 4-11.
在 ProductController 类的 initContent() 方法中分配的 Smarty 变量
```

在上一个数组中插入你的 Smarty 变量名称，后跟其内容。它看起来可能像清单 4-12 这样。

```
'booking' => '预订日期为：'.$this->product->booking_dates
清单 4-12.
预订 Smarty 变量
```

然后在 `product.tpl` 文件中，你只需添加清单 4-13 中的代码。

```
 {$booking}
清单 4-13.
在 product.tpl 的 h3 标签中添加的预订 Smarty 变量
```

正如我们所见，最后一段代码的结果将是文本 `'预订日期为：havanadanceclass.com'`。

**注意：**截至目前，我们已经为 `booking_dates` 字段关联了常见的字符串作为值。我们可以通过在后台和前端保存字段之前实施某些验证，来强制仅保存日期字符串。

## 4-5. 为虚拟产品启用组合功能

### 问题

您希望为虚拟产品启用“组合”选项卡。

### 解决方案

为了解决此问题，我们需要编辑文件 `controllers/admin/AdminProductsController.php`、`your_admin_folder/themes/default/template/controllers/products/combinations.tpl` 以及 `js/admin/products.js`。



### 工作原理

首先，编辑 `controllers/admin/AdminProductsController.php` 文件，定位到 `initFormAttributes()` 方法，如代码清单 4-14 所示。

```
public function initFormAttributes($product)
{
$data = $this->createTemplate($this->tpl_form);
if (!Combination::isFeatureActive()) {
$this->displayWarning($this->l('This feature has been disabled. ').
''.$this->l('Performances').'');
} elseif (Validate::isLoadedObject($product)) {
if ($this->product_exists_in_shop) {
if ($product->is_virtual) {
$data->assign('product', $product);
$this->displayWarning($this->l('A virtual product cannot have combinations .'));
} else {
$attribute_js = array();
$attributes = Attribute::getAttributes($this->context->language->id, true);
foreach ($attributes as $k => $attribute) {
$attribute_js[$attribute['id_attribute_group']][$attribute['id_attribute']] = $attribute['name'];
natsort($attribute_js[$attribute['id_attribute_group']]);
}
$currency = $this->context->currency;
$data->assign('attributeJs', $attribute_js);
$data->assign('attributes_groups', AttributeGroup::getAttributesGroups($this->context->language->id));
$data->assign('currency', $currency);
$images = Image::getImages($this->context->language->id, $product->id);
$data->assign('tax_exclude_option', Tax::excludeTaxeOption());
$data->assign('ps_weight_unit', Configuration::get('PS_WEIGHT_UNIT'));
$data->assign('ps_use_ecotax', Configuration::get('PS_USE_ECOTAX'));
$data->assign('field_value_unity', $this->getFieldValue($product, 'unity'));
$data->assign('reasons', $reasons = StockMvtReason::getStockMvtReasons($this->context->language->id));
$data->assign('ps_stock_mvt_reason_default', $ps_stock_mvt_reason_default = Configuration::get('PS_STOCK_MVT_REASON_DEFAULT'));
$data->assign('minimal_quantity', $this->getFieldValue($product, 'minimal_quantity') ? $this->getFieldValue($product, 'minimal_quantity') : 1);
$data->assign('available_date', ($this->getFieldValue($product, 'available_date') != 0) ? stripslashes(htmlentities($this->getFieldValue($product, 'available_date'), $this->context->language->id)) : '0000-00-00');
$i = 0;
$type = ImageType ::getByNameNType('%', 'products', 'height');
if (isset($type['name'])) {
$data->assign('imageType', $type['name']);
} else {
$data->assign('imageType', ImageType::getFormatedName('small'));
}
$data->assign('imageWidth', (isset($image_type['width']) ? (int)($image_type['width']) : 64) + 25);
foreach ($images as $k => $image) {
$images[$k]['obj'] = new Image($image['id_image']);
++$i;
}
$data->assign('images', $images);
$data->assign($this->tpl_form_vars);
$data->assign(array(
'list' => $this->renderListAttributes($product, $currency),
'product' => $product,
'id_category' => $product->getDefaultCategory(),
'token_generator' => Tools::getAdminTokenLite('AdminAttributeGenerator'),
'combination_exists' => (Shop::isFeatureActive() && (Shop::getContextShopGroup()->share_stock) && count(AttributeGroup::getAttributesGroups($this->context->language->id)) > 0 && $product->hasAttributes())
));
}
}
Listing 4-14.
initFormAttributes() 方法的起始行
```

现在，我们来移除以下 `if` 语句，如代码清单 4-15 所示。

```
if ($product->is_virtual) {
body-if
}
else {
body-else
}
Listing 4-15.
需要移除的 if 语句
```

`Body-if` 和 `body-else` 分别表示 `if` 和 `else` 语句中的代码。我们保留这些代码体，并移除其余代码，这样，将不再有代码清单 4-15 中的行，我们最终会得到如代码清单 4-16 所示的代码。

```
body-if
body-else
Listing 4-16.
保留 if 和 else 语句的代码体
```

最终的代码将如代码清单 4-17 所示。

```
public function initFormAttributes($product)
{
$data = $this->createTemplate($this->tpl_form);
if (!Combination::isFeatureActive()) {
$this->displayWarning($this->l('This feature has been disabled. ').
' '.$this->l('Performances').'');
} elseif (Validate::isLoadedObject($product)) {
if ($this->product_exists_in_shop ) {
$attribute_js = array();
$attributes = Attribute::getAttributes($this->context->language->id, true);
foreach ($attributes as $k => $attribute) {
$attribute_js[$attribute['id_attribute_group']][$attribute['id_attribute']] = $attribute['name'];
natsort($attribute_js[$attribute['id_attribute_group']]);
}
$currency = $this->context->currency;
$data->assign('attributeJs', $attribute_js);
$data->assign('attributes_groups', AttributeGroup::getAttributesGroups($this->context->language->id));
$data->assign('currency', $currency);
$images = Image::getImages($this->context->language->id, $product->id);
$data->assign('tax_exclude_option', Tax::excludeTaxeOption());
$data->assign('ps_weight_unit', Configuration::get('PS_WEIGHT_UNIT'));
$data->assign('ps_use_ecotax', Configuration::get('PS_USE_ECOTAX'));
$data->assign('field_value_unity', $this->getFieldValue($product, 'unity'));
$data->assign('reasons', $reasons = StockMvtReason::getStockMvtReasons($this->context->language->id));
$data->assign('ps_stock_mvt_reason_default', $ps_stock_mvt_reason_default = Configuration::get('PS_STOCK_MVT_REASON_DEFAULT'));
$data->assign('minimal_quantity', $this->getFieldValue($product, 'minimal_quantity') ? $this->getFieldValue($product, 'minimal_quantity') : 1);
$data->assign('available_date', ($this->getFieldValue($product, 'available_date') != 0) ? stripslashes(htmlentities($this->getFieldValue($product, 'available_date'), $this->context->language->id)) : '0000-00-00');
$i = 0;
$type = ImageType ::getByNameNType('%', 'products', 'height');
if (isset($type['name'])) {
$data->assign('imageType', $type['name']);
} else {
$data->assign('imageType', ImageType::getFormatedName('small'));
}
$data->assign('imageWidth', (isset($image_type['width']) ? (int)($image_type['width']) : 64) + 25);
foreach ($images as $k => $image) {
$images[$k]['obj'] = new Image($image['id_image']);
++$i;
}
$data->assign('images', $images);
$data->assign($this->tpl_form_vars);
$data->assign(array(
'list' => $this->renderListAttributes($product, $currency),
'product' => $product,
'id_category' => $product->getDefaultCategory(),
'token_generator' => Tools::getAdminTokenLite('AdminAttributeGenerator'),
'combination_exists' => (Shop::isFeatureActive() && (Shop::getContextShopGroup()->share_stock) && count(AttributeGroup::getAttributesGroups($this->context->language->id)) > 0 && $product->hasAttributes())
));
}
Listing 4-17.
已修改的 initFormAttributes() 方法
```

接下来，编辑 `your_admin_folder/themes/default/template/controllers/products/combinations.tpl` 文件。该文件的第一行代码如代码清单 4-18 所示。

```
{if isset($product->id) && !$product->is_virtual}
Listing 4-18.
combinations.tpl 文件中的第一行代码
```

我们将移除 `!product->is_virtual` 条件，以确保组合对虚拟产品可见。

最后，编辑 `the js/admin/products.js` 文件；这个文件负责在“信息”选项卡中点击“虚拟产品”时隐藏“组合”选项卡。在此文件中，定位到如代码清单 4-19 所示的函数/代码段。它应该在大约第 1080 行。

```
this.switchProductType = function(){
if (product_type == product_type_pack)
{
$('#pack_product').attr('checked', true);
}
else if (product_type == product_type_virtual)
{
$('#virtual_product').attr('checked', true);
$('#condition').attr('disabled', true);
$('#condition option[value=new]').attr('selected', true);
}
else
{
$('#simple_product').attr('checked', true);
}
$('input[name="type_product"]').on('click', function(e)
{
// 重置设置
$('a[id*="VirtualProduct"]').hide();
$('#product-pack-container').hide();
$('div.is_virtual_good').hide();
$('#is_virtual').val(0);
tabs_manager.onLoad('VirtualProduct', function(){
$('#is_virtual_good').removeAttr('checked');
});
product_type = $(this).val();
$('#warn_virtual_combinations').hide();
$('#warn_pack_combinations').hide();
// 直到在包装中添加产品
// 如果产品是 PTYPE_PACK，保存按钮将禁用
if (product_type == product_type_pack)
{
if (has_combinations)
{
$('#simple_product').attr('checked', true);
$('#warn_pack_combinations').show();
}
else
{
$('#product-pack-container').show();
// 如果包装选项卡尚未加载完成，加载事件触发时将进行更改
$("#product-tab-content-Pack").bind('loaded', function(){
$('#ppack').val(1).attr('checked', true).attr('disabled', true);
});
$("#product-tab-content-Quantities").bind('loaded', function(){
$('.stockForVirtualProduct').show();
});
$('a[id*="Combinations"]').hide();
$('a[id*="Shipping"]').show();
$('#condition').removeAttr('disabled');
$('#condition option[value=new]').removeAttr('selected');
$('.stockForVirtualProduct').show();
// 如果启用包装，选择包装后将自动切换到包装页面
}
}
// 需要修改的 else if -->
else if (product_type == product_type_virtual)
{
if (has_combinations)
{
$('#simple_product').attr('checked', true);
$('#warn_virtual_combinations').show();
}
else
{
$('a[id*="VirtualProduct"]').show();
$('#is_virtual').val(1);
tabs_manager.onLoad('VirtualProduct', function(){
$('#is_virtual_good').attr('checked', true);
$('#virtual_good').show();
});
tabs_manager.onLoad('Quantities', function(){
$('.stockForVirtualProduct').hide();
});
// 需要修改的行
$('a[id*="Combinations"]').hide();
$('a[id*="Shipping"]').hide();
tabs_manager.onLoad('Informations', function(){
$('#condition').attr('disabled', true);
$('#condition option[value=refurbished]').removeAttr('selected');
$('#condition option[value=used]').removeAttr('selected');
});
}
}
else
{
// 第三种情况：product_type 为 PTYPE_SIMPLE (0)
$('a[id*="Combinations"]').show();
$('a[id*="Shipping"]').show();
$('#condition').removeAttr('disabled');
$('#condition option[value=new]').removeAttr('selected');
$('.stockForVirtualProduct').show();
}
// 此部分处理保存按钮的显示和警告
handleSaveButtons();
});
};
Listing 4-19.
products.js 中的 switchProductType 函数
```

我们在需要修改的 `else if` 语句上方添加了一条注释。很明显，它就是包含 `product_type == product_type_virtual` 条件的那一个。在其代码体中，我们将找到需要修改的行，如代码清单 4-20 所示。

```
$('a[id*="Combinations"]').hide();
Listing 4-20.
switchProductType 函数中需要修改的行
```

因为我们希望组合对虚拟产品可见，我们将 `hide()` 方法改为 `show()`，如代码清单 4-21 所示。

```
$('a[id*="Combinations"]').show();
Listing 4-21.
switchProductType 函数中已修改的行
```

如果现在尝试在 PS 后台创建一个新产品，并选择“虚拟产品”选项，我们将看到“组合”选项卡已启用（图 4-9）。

![A431671_1_En_4_Fig9_HTML.jpg](img/A431671_1_En_4_Fig9_HTML.jpg)

**图 4-9.** 启用“组合”选项卡的虚拟产品

在本节操作中，我们编辑了 `.tpl`、`.js` 和 `.php` 文件来解决我们的问题，现在我们可以对虚拟产品进行组合操作了。

**注意：** 有时我们会呈现函数的完整代码体，旨在为读者提供一种简便的方法来搜索需要编辑的代码。因此，这种方法的目的是便于解决所提出的问题。



## 4-6. 向不同收件人发送订单确认信息

### 问题

您希望将客户在 PS 网站购买后收到的订单确认邮件发送给不同的收件人。

### 解决方案

如果您希望在电子邮件收件箱中收到有关 PS 网站上执行的新订单的通知，有多种方案可选。首先，可以安装免费的**邮件提醒**模块。该模块可配置为在特定事件触发时向多个邮箱地址发送通知；其中一种通知便是在网站产生新订单时触发。

该模块使用自己的邮件模板，因此如果您配置 PS 默认包含的订单确认模板（图 4-10），最终收到的信息可能会遗漏某些内容。

![A431671_1_En_4_Fig10_HTML.jpg](img/A431671_1_En_4_Fig10_HTML.jpg)

图 4-10. PS 后台管理中的订单确认邮件模板

另一种方案是通过编辑`classes/PaymentModule.php`文件，将 PS 默认的订单确认邮件模板同时发送给客户和其他收件人（即您自己）。

### 工作原理

一如既往，建议通过将文件复制到`override/classes`目录来覆盖`PaymentModule.php`文件。

该文件包含`PaymentModule`类，大多数支付模块都继承自此类。我们将在其中找到`validateOrder()`方法，其签名如代码清单 4-22 所示。

```
public function validateOrder($id_cart, $id_order_state, $amount_paid, $payment_method = 'Unknown', $message = null, $extra_vars = array(), $currency_special = null, $dont_touch_amount = false, $secure_key = false, Shop $shop = null)
代码清单 4-22. validateOrder() 方法签名
```

此方法负责在数据库中验证订单并发送确认邮件。因此，我们需要编辑此方法，以便向订单确认邮件添加额外的收件人。

在大约第 777 行附近，我们应该能找到代码清单 4-23 中的代码。

```
if (Validate::isEmail($this->context->customer->email)) {
Mail::Send((int)$order->id_lang,
'order_conf',
Mail::l('Order confirmation', (int)$order->id_lang),
$data,
$this->context->customer->email,
$this->context->customer->firstname.' '.$this->context->customer->lastname,
null,
null,
$file_attachement,
null, _PS_MAIL_DIR_, false, (int)$order->id_shop
);
代码清单 4-23. validateOrder() 方法中第 777 行附近的代码
```

`Validate`是 PS 的一个类，位于`classes`文件夹中，顾名思义，它包含用于验证邮件、姓名、图片属性等的不同静态方法。`isEmail()`方法用于验证给定的电子邮件地址是否有效。

`Mail`类同样位于`classes`文件夹中，旨在作为 PrestaShop 使用的邮件对象。它包含一个静态方法`Send()`。其签名如代码清单 4-24 所示。

```
public static function Send($id_lang, $template, $subject, $template_vars, $to,
$to_name = null, $from = null, $from_name = null, $file_attachment = null, $mode_smtp = null, $template_path = _PS_MAIL_DIR_, $die = false, $id_shop = null, $bcc = null, $reply_to = null)
代码清单 4-24. Mail.php 文件中的 Send() 函数
```

通常，这些参数都是不言自明的。如果我们想将这份订单确认邮件发送给其他人，只需复制上述代码，并将第五个参数（`$to`）设置为新收件人的邮箱地址即可。（代码清单 4-25）

```
if (Validate::isEmail($this->context->customer->email)) {
Mail::Send((int)$order->id_lang,
'order_conf',
Mail::l('Order confirmation', (int)$order->id_lang),
$data,
$this->context->customer->email,
$this->context->customer->firstname.' '.$this->context->customer->lastname,
null,
null,
$file_attachement,
null, _PS_MAIL_DIR_, false, (int)$order->id_shop
);
if (Validate::isEmail($this->context->customer->email)) {
Mail::Send((int)$order->id_lang,
'order_conf',
Mail::l('Order confirmation', (int)$order->id_lang),
$data,
'arnaldo.skywalker@gmail.com',
$this->context->customer->firstname.' '.$this->context->customer->lastname,
null,
null,
$file_attachement,
null, _PS_MAIL_DIR_, false, (int)$order->id_shop
);
代码清单 4-25. 添加新收件人
```

通过将`$this->context->customer->email`更改为新收件人的邮箱地址，我们现在就可以向该收件人发送与客户在网站购买后收到的相同的确认邮件。

## 4-7. 获取产品价格

### 问题

您希望获取某个产品的价格。

### 解决方案

可以使用`classes/Product.php`中的静态函数`getPriceStatic()`来获取产品价格。

请记住，PrestaShop 基于 MVC（模型-视图-控制器）设计模式，因此在此情况下，`classes`文件夹代表模型，`controllers`文件夹代表控制器，而`themes`文件夹中的内容则代表视图。

另一种解决方案是使用`Product.php`中`Product`类的`getPrice()`方法。这种方法需要创建一个实例对象。



### 工作原理

`getPriceStatic()` 函数的签名如代码清单 4-26 所示。

``` 
/**
* 返回产品价格
*
* @param int      $id_product            产品 ID
* @param bool     $usetax                是否含税（可选）
* @param int|null $id_product_attribute  产品属性 ID（可选）。
*     如果设为 false，则不应用组合价格影响。
*     NULL 则应用默认组合价格影响。
* @param int      $decimals              小数位数（可选）
* @param int|null $divisor               无手续费多次付款时使用（可选）
* @param bool    $only_reduc             仅返回减免金额
* @param bool     $usereduc              设置返回金额是否包含减免
* @param int      $quantity              数量折扣计算所需（默认值：1）
* @param bool     $force_associated_tax  已弃用 - 未使用 强制应用关联税。
*               仅当参数 $usetax 为 true 时生效
* @param int|null $id_customer           客户 ID（用于客户组减免）
* @param int|null $id_cart               购物车 ID。当 Cookie 无法访问时需要
*               （例如，在支付模块、定时任务等内部）
* @param int|null $id_address            客户地址 ID。根据访客位置
*             计算含税价格时需要
* @param null     $specific_price_output 如果根据上述参数应用了特定价格，
*         此变量将填充对应的 SpecificPrice 对象
* @param bool     $with_ecotax           在价格输出中插入生态税。
* @param bool     $use_group_reduction
* @param Context  $context
* @param bool     $use_customer_price
* @return float   产品价格
*/
public static function getPriceStatic($id_product, $usetax = true, $id_product_attribute = null, $decimals = 6, $divisor = null, $only_reduc = false, $usereduc = true, $quantity = 1, $force_associated_tax = false, $id_customer = null, $id_cart = null, $id_address = null, &$specific_price_output = null, $with_ecotax = true, $use_group_reduction = true, Context $context = null, $use_customer_price = true)
代码清单 4-26.
getPriceStatic() 签名
```

每个参数都在方法详情部分（顶部）以`@param`的形式展示，后面跟着类型和描述。（代码清单 4-27）

``` 
$price = Product::getPriceStatic(
11,
$usetax,
$id_product_attribute,
$decimals,
$divisor,
$only_reduc,
true,
$quantity,
$force_associated_tax,
$id_customer,
$id_cart,
$id_address,
$specific_price_output,
$with_ecotax,
$use_group_reduction,
$context,
$use_customer_price
);
代码清单 4-27.
获取 ID 为 11 的产品价格并应用价格减免
```

一个值得关注的参数是布尔类型的`$usereduc`。它允许我们获取应用了价格减免或未应用减免的产品价格。

最终的方法是使用实例方法`getPrice()`，如代码清单 4-28 所示。

``` 
/**
* 获取产品价格
* 与静态方法 getPriceStatic 相同，无需指定产品 ID
*
* @param bool $tax 是否含税（可选）
* @param int $id_product_attribute 产品属性 ID（可选）
* @param int $decimals 小数位数（可选）
* @param int $divisor 无手续费多次付款时使用（可选）
* @return float 产品价格（欧元）
*/
public function getPrice($tax = true, $id_product_attribute = null, $decimals = 6, $divisor = null, $only_reduc = false, $usereduc = true, $quantity = 1)
代码清单 4-28.
getPrice() 签名
```

如前所述，在使用此函数之前，我们需要一个对象实例。（代码清单 4-29）

``` 
// ID 为 11 的产品实例
$product = new Produc(11);
// 获取含税价格
$product_price = $product->getPrice(true);
代码清单 4-29.
获取 ID 为 11 的产品价格
```

在代码清单 4-29 中，我们获取了 ID 为 11 的产品的实例，随后通过`getPrice()`方法并应用税费获取了其价格。我们将在后续章节进一步探讨这些函数及其参数。

## 4-8. 获取产品名称和数量

### 问题

你想要获取产品的名称和数量。

### 解决方案

要获取产品名称和数量，我们可以使用位于`classes/Product.php`文件中的`Product`类的静态函数`getProductName()`和`getQuantity()`。

### 工作原理

`getProductName()`的签名如代码清单 4-30 所示。

``` 
/**
* 获取指定产品在指定语言下的名称
*
* @since 1.5.0
* @param int $id_product
* @param int $id_product_attribute 可选
* @param int $id_lang 可选
* @return string
*/
public static function getProductName($id_product, $id_product_attribute = null, $id_lang = null)
代码清单 4-30.
getProductName() 签名
```

要获取名称，我们必须提供产品 ID；这是唯一的必选参数。`$id_product_attribute`和`$id_lang`是可选参数。（代码清单 4-31）

``` 
// 获取 ID 为 13 的产品在当前语言下的名称
$name = Product::getProductName(13);
代码清单 4-31.
获取 ID 为 13 的产品名称
```

要获取数量，我们使用静态函数`getQuantity()`。（代码清单 4-32）

``` 
/**
* 获取产品可用数量
*
* @param int $id_product 产品 ID
* @param int $id_product_attribute 产品属性 ID（可选）
* @return int 可用数量
*/
public static function getQuantity($id_product, $id_product_attribute = null, $cache_is_pack = null)
代码清单 4-32.
getQuantity() 签名
```

代码清单 4-33 展示了如何获取指定产品 ID 的数量。

``` 
// 获取 ID 为 13 的产品，组合 ID 为 2 的特定组合数量
$quantity = Product::getQuantity(13, 2);
代码清单 4-33.
获取 ID 为 13、组合 ID 为 2 的产品数量
```

还有另一个获取产品数量的函数，即`getRealQuantity()`。该函数会考虑参数中定义的特定仓库。

## 4-9. 获取产品分类和特征

### 问题

你想要获取产品的分类和特征。

### 解决方案

要获取产品分类，我们可以使用位于`classes/Product.php`文件中的静态函数`getProductCategories()`。要获取产品特征，我们可以使用同样来自`Product.php`的静态函数`getFrontFeaturesStatic()`。



### 工作原理

`getProductCategories()` 函数具有清单 4-34 所示的签名。

```/**
* getProductCategories return an array of categories which this product belongs to
*
* @return array of categories
*/
public static function getProductCategories($id_product = '')
清单 4-34.
getProductCategories() 函数签名
```

如我们所见，唯一需要的参数是产品 ID。（清单 4-35）

```// Getting categories in the current language
$categories = Product::getProductCategoriesFull(13, $this->context->language->id);
清单 4-35.
获取 ID 为 13 的产品的分类
```

要获取特征，我们可以使用静态函数 `getFrontFeaturesStatic()`。（清单 4-36）

```/*
* Select all features for a given language
*
* @param $id_lang Language id
* @return array Array with feature's data
*/
public static function getFrontFeaturesStatic($id_lang, $id_product)
清单 4-36.
getFrontFeaturesStatic() 函数签名
```

清单 4-37 中的代码展示了如何获取给定产品 ID 的特征。

```// Gets featuresfor a product with id 13
$features = Product::getFrontFeaturesStatic($this->context->language->id, 13);
清单 4-37.
以当前语言获取 ID 为 13 的产品的特征
```

我们还可以使用类方法 `getFrontFeatures()` 和 `getCategories()` 获取实例产品的特征和分类。

## 4-10\. 获取订单总额

### 问题

你想获取订单总额。

### 解决方案

订单总额是在 `classes/Cart.php` 文件中 `Cart` 类的一个名为 `getOrderTotal()` 的非常重要的方法中计算的。

### 工作原理

`getOrderTotal()` 函数具有清单 4-38 所示的签名。

```/**
* This function returns the total cart amount
*
* Possible values for $type:
* Cart::ONLY_PRODUCTS
* Cart::ONLY_DISCOUNTS
* Cart::BOTH
* Cart::BOTH_WITHOUT_SHIPPING
* Cart::ONLY_SHIPPING
* Cart::ONLY_WRAPPING
* Cart::ONLY_PRODUCTS_WITHOUT_SHIPPING
* Cart::ONLY_PHYSICAL_PRODUCTS_WITHOUT_SHIPPING
*
* @param bool $withTaxes With or without taxes
* @param int $type Total type
* @param bool $use_cache Allow using cache of the method CartRule::getContextualValue
* @return float Order total
*/
public function getOrderTotal($with_taxes = true, $type = Cart::BOTH, $products = null, $id_carrier = null, $use_cache = true)
清单 4-38.
Cart.php 中的 getOrderTotal() 函数
```

第一个参数指示总额是否包含税金。`$type` 变量充当过滤机制，其中 `Cart::BOTH` 表示总额将包含运费和包装费。其他 `Cart` 的备选值不言自明。`$products` 变量表示属于订单的产品列表，`$id_carrier` 表示与订单关联的承运商，`$use_cache` 指示是否使用 `CartRule::getContextualValue` 方法的缓存。（清单 4-39）

```$total_products = $this->getOrderTotal(false, Cart::BOTH);
清单 4-39.
将订单总额存储在变量中
```

在整个购物过程中，支付模块和 PS 后台管理会使用此方法，根据 `Cart` 变量的值获取不同的总额。我们将在第 5 章中进一步了解。

### 总结

在本章中，我们考察了 PrestaShop 中的类和控制器；本章的实践方案演示了如何通过修改这些 PS 核心文件来更改后台管理和前端界面。在第 5 章中，我们将描述如何将 PS 转变为预订系统。

