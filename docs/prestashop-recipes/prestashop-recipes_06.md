# 5. 预订系统

预订系统如今非常普遍。我们通常在旅游网站上看到它们，客户可以在这些网站上预订几天的汽车、从一个城市到另一个城市的航班、几晚的酒店房间或任何其他旅游相关服务。

在这种机制中，最终支付可以分为两部分：在网站上支付的定金，以及客户获得所请求服务后支付的剩余款项。在预订系统中，你可能需要检查某个产品在特定日期范围内是否可用，或者根本需要检查它是否可用。

在本章中，我们将考察各种实践方案，展示如何将你的 PrestaShop 网站转变为一个预订系统。我们将解释的定制利用 PS 的能力，并在某些情况下对其进行扩展。你将学习以下内容：

*   如何为预订产品包含定金支付
*   如何更改链接模式
*   如何通过启动与产品和服务相关的博客来改善搜索引擎优化
*   如何创建你自己的钩子
*   如何向模块添加配置链接
*   如何创建 YouTube 模块
*   如何在模块安装期间使用 SQL 查询配置你的 PS 站点
*   如何创建用于在订单确认后发送邮件通知的模块
*   如何向订单邮件通知添加更多信息
*   如何通过模块更改 CSS 样式

> 注意：PrestaShop 包含所有便于将其自身转变为预订系统的功能。

## 5-1\. 为预订产品包含定金支付

### 问题

为预订的产品和服务包含定金支付。

### 解决方案

为了解决这个问题，我们将使用 PS 的价格降低系统，如图 5-1 所示，以获得一笔定金支付和客户实际获得其服务或产品时的第二笔支付。

![A431671_1_En_5_Fig1_HTML.jpg](img/A431671_1_En_5_Fig1_HTML.jpg)

图 5-1. 显示产品降价信息的盒子

当我们在 PS 中使用降价时，如图 5-1 所示，我们可以在视觉上获得产品盒子中的两个价格：一个是在网站上支付的实际价格，另一个是旧价格，该价格不再通过网站支付。

从逻辑上讲，这正是我们所需要的。虽然它的视觉显示方式不是我们想要的，但它包含了所有必需的元素：网站上的支付（预订定金）加上下面显示的另一个支付（产品被获取时的价格）。

> 注意：我们可以通过产品编辑页面中的特定价格和 `价格规则 -> 购物车规则` 中的购物车规则，为 PS 中的产品设置降价。



### 工作原理

要创建产品降价活动，我们需要按照路径 `Catalog->Products` 进入 PS 后台，并编辑一个产品。

在`价格`标签页中，我们会找到`特定价格`区域，如图 5-2 所示。

![A431671_1_En_5_Fig2_HTML.jpg](img/A431671_1_En_5_Fig2_HTML.jpg)

图 5-2. 产品编辑页面的价格标签页中的特定价格区域

在此区域，我们可以点击`添加新特定价格`按钮，打开一个面板来添加价格减免。

可以为特定组合、币种、国家、客户、可用日期、指定产品数量等添加价格减免。减免方式可以是百分比或货币单位（例如美元、欧元、英镑），如图 5-3 所示。

![A431671_1_En_5_Fig3_HTML.jpg](img/A431671_1_En_5_Fig3_HTML.jpg)

图 5-3. 产品编辑页面的价格标签页中的特定价格区域

在此区域中，也可以针对前面提到的某些属性（币种、数量等）更改产品价格，或者我们可以坚持使用基础价格。

一旦添加了特定价格，最终就会得到一个如图 5-1 所示的产品框。现在剩下的工作就是改变这个视图，使其看起来像是我们正在处理一笔定金支付，加上在获取服务或产品之后的第二笔付款。

## 5-2. 修改产品视图以显示定金支付

### 问题

您已为某个产品添加了特定价格，并希望将其显示为定金支付。

### 解决方案

为了完成此操作，我们需要编辑当前主题中的 `product.tpl` 文件，将图 5-4 所示的内容修改为类似定金支付的样式。

![A431671_1_En_5_Fig4_HTML.jpg](img/A431671_1_En_5_Fig4_HTML.jpg)

图 5-4. 显示有减免或折扣的产品价格

因此，解决方案是删除显示“-20%”的减免框，并总体上将该视图转换为定金支付视图。

### 工作原理

在 `themes/your_theme/product.tpl` 文件中，找到大约第 268 行附近，一个带有 `id` 为 `reduction_percent` 的 `p` 的 HTML 元素。（列表 5-1）

```
specificPrice || $product->specificPrice.reduction_type != 'percentage'} style="display:none;"{/if}>

{if $product->specificPrice &&$product->specificPrice.reduction_type == 'percentage'}-{$product->specificPrice.reduction*100}%{/if}
```

列表 5-1. 需要编辑的 `product.tpl` 文件部分

应将上述代码修改为列表 5-2 所示的内容。

```
specificPrice || $product->specificPrice.reduction_type != 'percentage'} style="display:none;"{/if}>

{if $product->specificPrice && $product->specificPrice.reduction_type == 'percentage'}-{$product->specificPrice.reduction*100}%{/if}
```

列表 5-2. `product.tpl` 内容的修改

我们只是去除了带有所有相关样式的 id，并在 `if` 语句中设置了一个 `true` 表达式，强制其始终为 `true`，从而避免显示该 `p` HTML 元素。类似地，您也可以对 `id` 为 `reduction_amount` 的元素执行相同操作；图 5-5 显示了结果。

![A431671_1_En_5_Fig5_HTML.jpg](img/A431671_1_En_5_Fig5_HTML.jpg)

图 5-5. 无百分比减免的价格框

在我们刚刚编辑的 HTML 元素上方，找到另一个带有类 `our_price_display` 的段落，并在末尾添加“定金”文本，如列表 5-3 所示。

```
{if $product->quantity > 0}{/if}
{if $priceDisplay >= 0 && $priceDisplay {convertPrice price=$productPrice}

iso_code}" />
{hook h="displayProductPriceBlock" product=$product type="price"}
{/if}
定金
```

列表 5-3. 添加定金文本

现在我们已经完成了关于定金支付的所有设置，接下来修改最终价格。使用本书一直在用的 CSS 编辑模块，更改 `#old_price` 的样式，如列表 5-4 所示。

```
#old_price {
padding-bottom: 15px;
font-size: 27px;
text-decoration: none;
display: inline-block;
font-family: "Open Sans",sans-serif;
line-height: 23px;
color: black;
}
```

列表 5-4. `#old_price` 段落的样式

最终结果如图 5-6 所示。

![A431671_1_En_5_Fig6_HTML.jpg](img/A431671_1_En_5_Fig6_HTML.jpg)

图 5-6. 定金价格和应付余额

在本节中，我们学习了如何在视觉上调整 PS 内置的价格减免或折扣系统，以适应定金系统。

**注意：** 您可能还需要从其他视图中删除产品百分比折扣框。可以始终使用浏览器检查器查找与折扣框关联的代码以及可找到该代码的 `.tpl` 文件。

## 5-3. 计算购物车中的定金金额

### 问题

您想要计算定金金额，以便最终在购物车摘要中显示。

### 解决方案

为了解决这个问题，我们需要修改位于 `classes/Cart.php` 中的重要 `Cart` 类的 `getOrderTotal()` 方法。请记住，此方法是计算应付总金额的方法；因此，它会在整个订购和结账过程中以及被支付模块（银行转账、PayPal、Stripe 等）所使用。

首先，让我们打开 `Cart.php` 文件并找到 `getOrderTotal()` 方法。



### 工作原理

在 `Cart` 类的起始部分，你会遇到如代码清单 5-5 所示的变量声明。

```
const ONLY_PRODUCTS = 1;
const ONLY_DISCOUNTS = 2;
const BOTH = 3;
const BOTH_WITHOUT_SHIPPING = 4;
const ONLY_SHIPPING = 5;
const ONLY_WRAPPING = 6;
const ONLY_PRODUCTS_WITHOUT_SHIPPING = 7;
const ONLY_PHYSICAL_PRODUCTS_WITHOUT_SHIPPING = 8;
```
*代码清单 5-5. 位于 Cart.php 文件第 144 行附近的常量变量声明*

这些变量用于根据不同条件获取不同的金额。更多相关信息请参阅第 4 章，我们在那章中详细说明了此方法。

我们将在原有变量的基础上新增三个常量变量。（代码清单 5-6）

```
const ONLY_PRODUCTS = 1;
const ONLY_DISCOUNTS = 2;
const BOTH = 3;
const BOTH_WITHOUT_SHIPPING = 4;
const ONLY_SHIPPING = 5;
const ONLY_WRAPPING = 6;
const ONLY_PRODUCTS_WITHOUT_SHIPPING = 7;
const ONLY_PHYSICAL_PRODUCTS_WITHOUT_SHIPPING = 8;
const ONLY_DUE = 9;
const ONLY_DEPOSIT = 10;
const ONLY_DEPOSIT_DUE = 11;
```
*代码清单 5-6. 添加到 Cart 类的常量变量*

这些变量将用于本技巧以及接下来两个技巧中，用于筛选你想要的订单总额类型。

如果你只想获取定金支付金额，则通过 `ONLY_DEPOSIT` 进行筛选。如果需要获取应付余额，则通过 `ONLY_DEPOSIT` 变量进行筛选；如果想同时获取两者，则激活 `ONLY_DEPOSIT_DUE` 变量。

现在，在 `getOrderTotal()` 方法的前几行中，找到如代码清单 5-7 所示的数组声明。

```
$array_type = array(
Cart::ONLY_PRODUCTS,
Cart::ONLY_DISCOUNTS,
Cart::BOTH,
Cart::BOTH_WITHOUT_SHIPPING,
Cart::ONLY_SHIPPING,
Cart::ONLY_WRAPPING,
Cart::ONLY_PRODUCTS_WITHOUT_SHIPPING,
Cart::ONLY_PHYSICAL_PRODUCTS_WITHOUT_SHIPPING,
Cart::ONLY_DEPOSIT,
Cart::ONLY_DUE,
Cart::ONLY_DEPOSIT_DUE,
);
```
*代码清单 5-7. 在该数组中，我们添加了新的常量变量。*

为了能够获取定金支付金额，我们需要修改接下来的循环，该循环是 `getOrderTotal()` 方法的一部分，如代码清单 5-8 所示。

```
foreach ($products as $product) {
// products refer to the cart details
if ($virtual_context->shop->id != $product['id_shop']) {
$virtual_context->shop = new Shop((int)$product['id_shop']);
}
if ($ps_tax_address_type == 'id_address_invoice') {
$id_address = (int)$this->id_address_invoice;
} else {
$id_address = (int)$product['id_address_delivery'];
} // Get delivery address of the product from the cart
if (!$address_factory->addressExists($id_address)) {
$id_address = null;
}
// The $null variable below is not used,
// but it is necessary to pass it to getProductPrice because
// it expects a reference .
$null = null;
$price = $price_calculator->getProductPrice(
(int)$product['id_product'],
$with_taxes,
(int)$product['id_product_attribute'],
6,
null,
false,
true,
$product['cart_quantity'],
false,
(int)$this->id_customer ? (int)$this->id_customer : null,
(int)$this->id,
$id_address,
$null,
$ps_use_ecotax,
true,
$virtual_context
);
$address = $address_factory->findOrCreate($id_address, true);
if ($with_taxes) {
$id_tax_rules_group = Product::getIdTaxRulesGroupByIdProduct((int)$product['id_product'], $virtual_context);
$tax_calculator = TaxManagerFactory::getManager($address, $id_tax_rules_group)->getTaxCalculator();
} else {
$id_tax_rules_group = 0;
}
if (in_array($ps_round_type, array(Order::ROUND_ITEM, Order::ROUND_LINE))) {
if (!isset($products_total[$id_tax_rules_group])) {
$products_total[$id_tax_rules_group] = 0;
}
} elseif (!isset($products_total[$id_tax_rules_group.'_'.$id_address])) {
$products_total[$id_tax_rules_group.'_'.$id_address] = 0;
}
switch ($ps_round_type) {
case Order::ROUND_TOTAL:
$products_total[$id_tax_rules_group.'_'.$id_address] += $price * (int)$product['cart_quantity'];
break;
case Order::ROUND_LINE:
$product_price = $price * $product['cart_quantity'];
$products_total[$id_tax_rules_group] += Tools::ps_round($product_price, $compute_precision);
break;
case Order::ROUND_ITEM:
default:
$product_price = /*$with_taxes ? $tax_calculator->addTaxes($price) : */$price;
$products_total[$id_tax_rules_group] += Tools::ps_round($product_price, $compute_precision) * (int)$product['cart_quantity'];
break;
}
}
```
*代码清单 5-8. Cart 类中 `getOrderTotal()` 方法内部的每个循环*

在上一个循环中，购物车中的每个产品都会经过处理，并获取其价格以计算订单总额。正是在这段代码中，我们需要插入计算定金和应付余额支付金额的逻辑。就本技巧所涉及的定金而言，我们不做任何操作。请记住，与我们理念一致的是，折后价格等于定金金额，而 `getOrderTotal()` 方法返回的也正是这个值。

## 5-4. 计算购物车中的应付余额值

### 问题

你想要计算应付余额值，以便最终在购物车摘要中显示。

### 解决方案

为了获取应付余额，我们将修改上一技巧中介绍的 `getOrderTotal()` 方法。具体来说，我们将修改如代码清单 5-8 所示的 `foreach` 语句。



### 工作原理

在清单 5-8 所示代码的正前方，在`Cart`类的`getOrderTotal()`方法中，创建一个新的变量`$balance_due`并将其初始化为 0。然后按清单 5-9 所示编辑`foreach`循环。

```
// 余额到期
$balance_due = 0;
foreach ($products as $product) {
// products 指购物车详情
if ($virtual_context->shop->id != $product['id_shop']) {
$virtual_context->shop = new Shop((int)$product['id_shop']);
}
if ($ps_tax_address_type == 'id_address_invoice') {
$id_address = (int)$this->id_address_invoice;
} else {
$id_address = (int)$product['id_address_delivery'];
} // 从购物车中获取产品的配送地址
if (!$address_factory->addressExists($id_address)) {
$id_address = null;
}
// 下面的 $null 变量未使用，
// 但必须将其传递给 getProductPrice，因为
// 该函数期望一个引用。
$null = null;
$price = $price_calculator->getProductPrice(
(int)$product['id_product'],
$with_taxes,
(int)$product['id_product_attribute'],
6,
null,
false,
true,
$product['cart_quantity'],
false,
(int)$this->id_customer ? (int)$this->id_customer : null,
(int)$this->id,
$id_address,
$null,
$ps_use_ecotax,
true,
$virtual_context
);
// 每个产品的到期余额
$balance_due_product = $price_calculator->getProductPrice(
(int)$product['id_product'],
$with_taxes,
(int)$product['id_product_attribute'],
6,
null,
false,
false,
$product['cart_quantity'],
false,
(int)$this->id_customer ? (int)$this->id_customer : null,
(int)$this->id,
$id_address,
$null,
$ps_use_ecotax,
true,
$virtual_context
);
// 获取产品价格
$balance_due_product *= $product['cart_quantity'];
$balance_due 通过 += $balance_due_product 进行累加
$address = $address_factory->findOrCreate($id_address, true) ;
if ($with_taxes) {
$id_tax_rules_group = Product::getIdTaxRulesGroupByIdProduct((int)$product['id_product'], $virtual_context);
$tax_calculator = TaxManagerFactory::getManager($address, $id_tax_rules_group)->getTaxCalculator();
} else {
$id_tax_rules_group = 0;
}
if (in_array($ps_round_type, array(Order::ROUND_ITEM, Order::ROUND_LINE))) {
if (!isset($products_total[$id_tax_rules_group])) {
$products_total[$id_tax_rules_group] = 0;
}
} elseif (!isset($products_total[$id_tax_rules_group.'_'.$id_address])) {
$products_total[$id_tax_rules_group.'_'.$id_address] = 0;
}
switch ($ps_round_type) {
case Order::ROUND_TOTAL:
$products_total[$id_tax_rules_group.'_'.$id_address] += $price * (int)$product['cart_quantity'];
break;
case Order::ROUND_LINE:
$product_price = $price * $product['cart_quantity'];
$products_total[$id_tax_rules_group] += Tools::ps_round($product_price, $compute_precision);
break;
case Order::ROUND_ITEM:
default:
$product_price = /*$with_taxes ? $tax_calculator->addTaxes($price) : */$price;
$products_total[$id_tax_rules_group] += Tools::ps_round($product_price, $compute_precision) * (int)$product['cart_quantity'];
break;
}
}
```

让我们检查一下清单 5-10 中添加到 `foreach` 语句里的新行。

```
// 每个产品的到期余额
$balance_due_product = $price_calculator->getProductPrice(
(int)$product['id_product'],
$with_taxes,
(int)$product['id_product_attribute'],
6,
null,
false,
false,
$product['cart_quantity'],
false,
(int)$this->id_customer ? (int)$this->id_customer : null,
(int)$this->id,
$id_address,
$null,
$ps_use_ecotax,
true,
$virtual_context
);
```

首先，我们通过调用 `getProductPrice()` 函数获取到期余额值，并将第七个参数（`usereduc`）设为 `false`，即获取不含折扣或减价的价格。这样，根据我们预订系统的理念（该系统依赖于产品特定价格和 PS 折扣系统），我们就能精确得到到期余额。（清单 5-11）

```
$balance_due_product *= $product['cart_quantity'];
$balance_due += $balance_due_product;
```

获取添加到购物车的某个产品的到期余额后，我们将其乘以订购数量；这样就能得到该产品的总到期余额。对于每个产品，将该值累加到 `$balance_due` 变量中，最后我们将得到总到期余额。

在`getOrderTotal()`方法的末尾，为了返回到期余额总计，我们应该有如清单 5-12 所示的代码。

```
if ($type == Cart::ONLY_DUE) {
return Tools::ps_round((float)$balance_due, $compute_precision);
}
return Tools::ps_round ((float)$order_total, $compute_precision);
```

在下一个技巧中，我们将描述对 `getOrderTotal()` 方法所需的最后一项修改。

## 5-5. 获取定金支付加到期余额

### 问题

你希望在我们的预订系统中获取代表定金支付加上这些产品到期余额的值。

### 解决方案

为解决此问题，我们将对 `Cart` 类的 `getOrderTotal()` 方法再添加一处修改。

### 工作原理

我们将使用 `Cart::ONLY_DEPOSIT_DUE` 变量来进行过滤，并在此常量作为 `getOrderTotal()` 方法的参数传递时，返回定金加到期余额。

修改将位于方法的末尾，如清单 5-13 所示。

```
if ($type == Cart::ONLY_DUE_DEPOSIT) {
return Tools::ps_round((float)$balance_due + (float)$order_total, $compute_precision);
}
return Tools::ps_round((float)$order_total, $compute_precision);
}
```

现在，既然我们在 `Cart` 类中已全部就绪，就可以在接下来的技巧中开始分析如何在购物车摘要中展示我们刚添加的这些新信息了。

## 5-6. 将定金和到期余额值纳入购物车摘要

### 问题

你希望将定金和到期余额值添加到购物车摘要中。

### 解决方案

为解决此问题，我们将编辑 `classes/Cart.php` 文件，更具体地说是编辑其中的 `getSummaryDetails()` 方法。




### 工作原理

在`getSummaryDetails()`方法中，计算了购物车摘要中使用的所有 Smarty 变量。该方法的起始几行如清单 5-14 所示。

```
public function getSummaryDetails($id_lang = null, $refresh = false)
{
$context = Context::getContext();
if (!$id_lang)
$id_lang = $context->language->id;
$delivery = new Address((int)$this->id_address_delivery);
$invoice = new Address((int)$this->id_address_invoice);
// New layout system with personalization fields
$formatted_addresses = array(
'delivery' => AddressFormat::getFormattedLayoutData($delivery),
'invoice' => AddressFormat::getFormattedLayoutData($invoice)
);
$base_total_tax_inc = $this->getOrderTotal(true);
$base_total_tax_exc = $this->getOrderTotal(false);
$total_tax = $base_total_tax_inc - $base_total_tax_exc;
Listing 5-14.
getSummaryDetails() 方法的前几行
```

我们将修改清单 5-15 中与 `$base_total_tax_inc` 和 `$base_total_tax_exc` 变量关联的值。

```
$base_total_tax_inc = $this->getOrderTotal(true, Cart::ONLY_DEPOSIT_DUE);
$base_total_tax_exc = $this->getOrderTotal(false);
Listing 5-15.
$base_total_tax_inc 与 $base_total_tax_exc 变量的新值
```

`$base_total_tax_inc` 变量代表产品或服务的总价（定金 + 尾款）。如果想避免涉及任何税费，可以注释掉 `$total_tax = $base_total_tax_inc - $base_total_tax_exc` 这一行，并将 `$total_tax` 设置为 0。

现在找到 `$summary` 数组声明，并按清单 5-16 所示进行编辑，以添加 `total_due` 和 `total_deposit` Smarty 变量。

```
$summary = array(
'delivery' => $delivery,
'delivery_state' => State::getNameById($delivery->id_state),
'invoice' => $invoice,
'invoice_state' => State::getNameById($invoice->id_state),
'formattedAddresses' => $formatted_addresses,
'products' => array_values($products),
'gift_products' => $gift_products,
'discounts' => array_values($cart_rules),
'is_virtual_cart' => (int)$this->isVirtualCart(),
'total_discounts' => $total_discounts,
'total_discounts_tax_exc' => $total_discounts_tax_exc,
'total_wrapping'=> $this->getOrderTotal(true, Cart::ONLY_WRAPPING),
'total_wrapping_tax_exc' => $this->getOrderTotal(false, Cart::ONLY_WRAPPING),
'total_shipping' => $total_shipping,
'total_shipping_tax_exc' => $total_shipping_tax_exc,
'total_products_wt' => $total_products_wt,
'total_products' => $total_products,
'total_price' => $base_total_tax_inc,
'total_tax' => $total_tax,
'total_price_without_tax' => $base_total_tax_exc,
'is_multi_address_delivery' => $this->isMultiAddressDelivery() || ((int)Tools::getValue('multi-shipping') == 1),
'free_ship' =>!$total_shipping && !count($this->getDeliveryAddressesWithoutCarriers(true, $errors)),
'carrier' => new Carrier($this->id_carrier, $id_lang),
'total_due' => $this->getOrderTotal(true, Cart::ONLY_DUE),
'total_deposit' => $this->getOrderTotal(true, Cart::ONLY_DEPOSIT)
);
Listing 5-16.
购物车摘要的 Smarty 变量
```

完成此配方后，清单 5-16 中声明的 Smarty 变量将在与购物车摘要相关的每个模板文件中可用。

## 5-7\. 在购物车摘要中显示定金支付和尾款

### 问题

你希望在购物车摘要中显示定金支付和尾款。

### 解决方案

在配方 5-6 中，我们成功地将定金支付和尾款值与提交给购物车摘要模板文件的 Smarty 变量关联起来；现在只需在 `.tpl` 文件中找到放置这些变量的位置。




### 工作原理

在你的当前主题文件夹中，找到 `shopping-cart.tpl` 文件；这个文件用于创建购物车摘要表格。我们将编辑它，以添加定金和到期应付款。

修改 `shopping-cart.tpl` 的前 50 行，使其看起来像预订摘要，如列表 5-17 所示。

```
{capture name=path}{l s='Your Reservations'}{/capture}
{l s='Reservations summary'}
{if !isset($empty) && !$PS_CATALOG_MODE}
{l s='You have reserved:'}
{$productNumber} {if $productNumber == 1}{l s='product'}{else}{l s='products'}{/if}

{/if}

{if isset($account_created)}

{l s='Your account has been created.'}

{/if}
{assign var='current_step' value='summary'}
{include file="$tpl_dir./order-steps.tpl"}
{include file="$tpl_dir./errors.tpl"}
{if isset($empty)}
{l s='You have no reservations.'}
{elseif $PS_CATALOG_MODE}
{l s='This site has not accepted your new order.'}
{else}
列表 5-17.
将购物车摘要文本修改为预订摘要文本
```

现在，找到 id 为 `cart_summary` 的 HTML 表格元素，并编辑其 `<thead>` 标签内容，以添加 `Deposit` 和 `Balance` `Due` 列，如列表 5-18 所示。

```

{l s='Tour/Car'}
{l s='Description'}
{if $PS_STOCK_MANAGEMENT}
{assign var='col_span_subtotal' value='3'}
{l s='Availability'}
{else}
{assign var='col_span_subtotal' value='2'}
{/if}
{l s='Balance Due'}
{l s='Reservation Deposit'}
{l s='Qty'}
&nbsp;
{l s='Total'}

列表 5-18.
在预订摘要中添加“到期应付款”和“定金”列
```

接下来，我们将修改 `cart-summary` 表格的 `<tfoot>` 标签的最后部分，在预订摘要中添加行，用于详细说明到期应付款和定金支付，如列表 5-19 所示。

```
{* Deposit Due *}

Total Deposit

{displayPrice price=$total_deposit}

{* Balance Due *}

Total Due

{displayPrice price=$total_due}

{l s='Total'}

{hook h="displayCartTotalPriceLabel"}

{if $use_taxes}

{displayPrice price=$total_price}

{else}

{displayPrice price=$total_price_without_tax}

{/if}

列表 5-19.
在预订摘要中添加“到期应付款总额”和“定金总额”行
```

为了添加每个产品的到期应付款值，我们必须编辑 `shopping-cart-product-line.tpl` 文件；该文件用于生成购物车摘要中描述所有产品的行。（列表 5-20）

```
 0}nocustom{else}0{/if}_{$product.id_address_delivery|intval}{if !empty($product.gift)}_gift{/if}" class="cart_item{if isset($productLast) && $productLast && (!isset($ignoreProductLast) || !$ignoreProductLast)} last_item{/if}{if isset($productFirst) && $productFirst} first_item{/if}{if isset($customizedDatas.$productId.$productAttributeId) AND $quantityDisplayed == 0} alternate_item{/if} address_{$product.id_address_delivery|intval} {if $odd}odd{else}even{/if}">

getProductLink($product.id_product, $product.link_rewrite, $product.category, null, null, $product.id_shop, $product.id_product_attribute, false, false, true)|escape:'html':'UTF-8'}">getImageLink($product.link_rewrite, $product.id_image, 'small_default')|escape:'html':'UTF-8'}" alt="{$product.name|escape:'html':'UTF-8'}" {if isset($smallSize)}width="{$smallSize.width}" height="{$smallSize.height}" {/if} />

{capture name=sep} : {/capture}
{capture}{l s=' : '}{/capture}
getProductLink($product.id_product, $product.link_rewrite, $product.category, null, null, $product.id_shop, $product.id_product_attribute, false, false, true)|escape:'html':'UTF-8'}">{$product.name|escape:'html':'UTF-8'}
{if $product.reference}{l s='SKU'}{$smarty.capture.default}{$product.reference|escape:'html':'UTF-8'}{/if}
{if isset($product.attributes) && $product.attributes}getProductLink($product.id_product, $product.link_rewrite, $product.category, null, null, $product.id_shop, $product.id_product_attribute, false, false, true)|escape:'html':'UTF-8'}">{$product.attributes|@replace: $smarty.capture.sep:$smarty.capture.default|escape:'html':'UTF-8'}{/if}

{if $PS_STOCK_MANAGEMENT}
{if $product.quantity_available {if !$product.is_virtual}{hook h="displayProductDeliveryTime" product=$product}{/if}
{/if}
{displayPrice price=$product.price_without_specific_price}
列表 5-20.
shopping-cart-product-line.tpl 文件的前几行，其中已将到期应付款添加到产品行
```

请注意，我们将不含特定价格或折扣的价格作为到期应付款。这与本章所遵循的预订系统方法完美契合；最终结果见图 5-7。

![A431671_1_En_5_Fig7_HTML.jpg](img/A431671_1_En_5_Fig7_HTML.jpg)

图 5-7.
预订摘要中显示的定金和到期应付款值

我们快完成了，但还有一个尚未涉及的点：购物车摘要中的 AJAX 组件。当你点击删除按钮旁边的减号和加号时，所有值（定金、到期应付款、总计）都应更新。这通过 AJAX 调用实现。

为了将 AJAX 调用与我们所做的更改同步，我们需要编辑 `your_theme/js/cart-summary.js` 文件。打开该文件，找到 `updateCartSummary()` 函数。

在其函数体内，大约在第 962 行，我们将修改函数的最后几行，以设置到期应付款和定金支付的值，如列表 5-21 所示。

```
// Cart summary
$('#summary_products_quantity').html(nbrProducts + ' ' + (nbrProducts > 1 ? txtProducts : txtProduct));
if (priceDisplayMethod !== 0)
$('#total_product').html(formatCurrency(json.total_products, currencyFormat, currencySign, currencyBlank));
else
$('#total_product').html(formatCurrency(json.total_products_wt, currencyFormat, currencySign, currencyBlank));
$('#total_price').html(formatCurrency(json.total_price, currencyFormat, currencySign, currencyBlank));
$('#total_due').html(formatCurrency(json.total_due, currencyFormat, currencySign, currencyBlank));
$('#total_deposit').html(formatCurrency(json.total_deposit, currencyFormat, currencySign, currencyBlank));
$('#total_price_without_tax').html (formatCurrency(json.total_price_without_tax, currencyFormat, currencySign, currencyBlank));
$('#total_tax').html(formatCurrency(json.total_tax, currencyFormat, currencySign, currencyBlank));
$('.cart_total_delivery').show();
if (json.total_shipping > 0)
{
if (priceDisplayMethod !== 0)
$('#total_shipping').html(formatCurrency(json.total_shipping_tax_exc, currencyFormat, currencySign, currencyBlank));
else
$('#total_shipping').html(formatCurrency(json.total_shipping, currencyFormat, currencySign, currencyBlank));
}
else
{
if (json.carrier.id != null || json.free_ship)
{
$('#total_shipping').html(freeShippingTranslation);
if (json.is_virtual_cart)
$('.cart_total_delivery').hide();
}
if (!hasDeliveryAddress)
$('.cart_total_delivery').hide();
}
if (json.total_wrapping > 0)
{
$('#total_wrapping').html(formatCurrency(json.total_wrapping, currencyFormat, currencySign, currencyBlank));
$('#total_wrapping').parent().show();
}
else
{
$('#total_wrapping').html(formatCurrency(json.total_wrapping, currencyFormat, currencySign, currencyBlank));
$('#total_wrapping').parent().hide();
}
}
列表 5-21.
在 cart-summary.js 文件中设置定金和到期应付款支付的值
```

现在，当我们从购物车中添加或移除产品时，将看到定金和到期应付款的值正确更新。

## 5-8. 在订单确认邮件中详细说明到期应付款

### 问题

你想在订单确认邮件中详细说明到期应付款的值。

### 解决方案

为了解决这个问题，我们将编辑同名的 `PaymentModule` 类文件，即 `classes/PaymentModule.php`。



### 工作原理

打开`PaymentModule.php`文件，找到`validateOrder()`方法。大约在第 383 行附近，添加清单 5-22 所示的代码行。

```
$balance_due = $this->context->cart->getOrderTotal(false, Cart::ONLY_DUE);
Listing 5-22.
添加到 validateOrder() 方法的代码行
```

现在，找到`$data`数组，并在开头添加`$balance_due`变量，如清单 5-23 所示。

```
$data = array(
'{firstname}' => $this->context->customer->firstname,
'{balance_due}' => $balance_due,
'{lastname}' => $this->context->customer->lastname,
'{email}' => $this->context->customer->email,
'{delivery_block_txt}' => $this->_getFormatedAddress($delivery, "\n"),
'{invoice_block_txt}' => $this->_getFormatedAddress($invoice, "\n"),
'{delivery_block_html}' => $this->_getFormatedAddress($delivery, '', array(
'firstname'    => '%s',
'lastname'    => '%s'
)),
Listing 5-23.
添加到 $data 数组的应付余额值
```

最后，我们访问 PS 后台，依次进入`Localization` -> `Translations`，然后选择翻译类型为“邮件模板翻译”，主题选择`your_theme`，语言选择您商店的当前语言。选择`order_conf`模板并进行编辑（图 5-8）。

![A431671_1_En_5_Fig8_HTML.jpg](img/A431671_1_En_5_Fig8_HTML.jpg)

图 5-8. 在订单确认邮件中添加的应付余额

修改效果见图 5-8。我们只需添加一段“应付余额”文本及对应的变量，并将其加入到`PaymentModule.php`文件中`validateOrder()`方法的`$data`数组中。您也可以在`order_conf`模板的任何位置自由添加应付余额的详细信息；该值将显示在确认邮件中。

### 总结

在本章中，我们探讨了几个示例，展示了如何将 PrestaShop 转变为一个预订系统。在第 5 章中，我们将演示如何将其转变为一个基于事件的系统。

