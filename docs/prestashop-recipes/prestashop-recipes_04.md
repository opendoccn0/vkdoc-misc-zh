# 3. 主题开发

在今天我们的网页中，拥有出色的网页设计是每个人的普遍需求；客户欣赏并常常被现代、精致且优雅的设计所吸引。PrestaShop 提供了通过使用主题来改变设计的可能性。

主题本质上是一个包含 CSS、JS、图片和 Smarty 模板文件（扩展名为`.tpl`的文件）的文件夹，这些文件组合在一起，代表了一种特定的网页设计。您可以找到面向不同类型企业的主题：服装、美术、出版、汽车、旅游等等。PS 允许您选择适合您需求和产品的主题。因此，如果您正在销售汽车配件，您可能会选择汽车主题。如果您有预订服务，您可能想要选择一个旅游主题。

在本章中，我们将探讨各种用于创建和自定义 PrestaShop 主题的实践指南。我们将解释 PS 主题与 JQuery、AJAX、CSS、HTML、Smarty 等术语之间的关系。您将学习以下内容：

*   如何创建一个 PS 主题
*   如何在 PS 首页创建欢迎文本
*   如何将图片滑块设置为全宽
*   如何在产品页面添加日期时间选择器
*   如何在点击“添加到购物车”按钮时保存自定义字段
*   如何更改 PS 主题的字体
*   如何创建评价模块
*   如何根据产品类别在产品页面显示页眉
*   如何自定义电子邮件模板
*   如何向电子邮件模板添加新变量
*   如何修改社交网络模块以添加 TripAdvisor 链接
*   如何修改“我的账户”页脚模块以显示感兴趣的链接列表
*   如何通过添加产品组合来生成产品属性
*   如何在不组合的情况下将属性关联到产品

> **注意：** PrestaShop 使用 Smarty 引擎模板将应用程序的视觉部分（HTML， CSS， JS）与逻辑部分（PHP）分离。通过这种方式，网页设计师可以独立处理 Smarty、CSS 和 JS 文件（扩展名分别为`.tpl`、`.css`和`.js`），而网页程序员则处理 PHP 文件（扩展名为`.php`）。

## 3-1. 如何创建 PS 主题

### 问题

您想为您的 PS 网站创建一个自定义布局/设计。

### 解决方案

要创建自定义布局或设计，我们需要创建一个自定义主题。我们可以在后台按照路径 `偏好设置->主题` 来完成此操作（图 3-1）。

![A431671_1_En_3_Fig1_HTML.jpg](img/A431671_1_En_3_Fig1_HTML.jpg)

**图 3-1.** PS 后台中的主题部分

在主题部分，我们可以选择我们主题的页眉标志，以及用于电子邮件、发票、移动版等的标志。要创建一个新主题，我们点击右上角的 **添加新主题** 按钮。

然后我们将进入一个页面，在该页面中我们可以选择多种选项为我们的 PS 网站添加新主题，如图 3-2 所示。

![A431671_1_En_3_Fig2_HTML.jpg](img/A431671_1_En_3_Fig2_HTML.jpg)

**图 3-2.** 将新主题集成到 PS 的多种方式

1.  **从您的电脑导入：** 它允许我们从电脑以`.zip`文件的形式导入一个 PS 主题。
2.  **从网络导入：** 这与前一个选项相同，但假设文件在网络上；您需要提供一个 URL，在本例中，该 URL 以`.zip`文件结尾。
3.  **从 FTP 导入：** 它假设一个`.zip`文件已被复制到您 PS 包的主题文件夹中，并允许您选择其中一个。
4.  **创建一个新主题：** 它复制一个现有主题以供后续自定义，或者允许您从头开始创建一个新主题。

我们选择最后一个选项，这将允许我们创建一个新主题；如图 3-3 所示。

![A431671_1_En_3_Fig3_HTML.jpg](img/A431671_1_En_3_Fig3_HTML.jpg)

**图 3-3.** 创建新主题

同样，此时我们有两个选择：我们可以从零开始创建我们的主题，或者我们可以使用现有主题作为基础。建议始终利用一个基础主题，通过从`default-bootstrap`主题复制缺失文件来利用它。PrestaShop 是一个电子商务网站，需要为其包含的所有功能提供多种视图（`.tpl`文件）；因此，最好使用基础主题来包含这些文件。

一旦我们点击 **保存** 按钮，一个以主题目录名命名的新文件夹将在主题文件夹中创建。

> **注意：** 创建新主题时，“默认左列”和“默认右列”字段指示`LEFT_COLUMN`和`RIGHT_COLUMN`钩子是否会被包含在主题中，从而显示附加到这些钩子上的模块。

### 原理

创建主题后，我们可以转到 PS 包根目录下的主题文件夹，找到一个以主题目录名命名的文件夹（图 3-4）。

![A431671_1_En_3_Fig4_HTML.jpg](img/A431671_1_En_3_Fig4_HTML.jpg)

**图 3-4.** 主题文件夹中的哈瓦那舞蹈课主题

即使我们创建了一个新主题，PS 仍然将旧主题设置为您商店的当前主题；我们需要更新到新主题。

在后台的 `偏好设置->主题` 下，我们可以在底部找到您 PS 网站可用主题的列表，如图 3-5 所示。

![A431671_1_En_3_Fig5_HTML.jpg](img/A431671_1_En_3_Fig5_HTML.jpg)

**图 3-5.** 在 PS 后台中选择您的主题

最后，我们通过点击 **使用此主题** 按钮（当鼠标悬停在主题框上时出现）来设置我们刚刚创建的主题（哈瓦那舞蹈课）。如果您转到您的 FTP 账户并访问您的主题文件夹，您将看到您新主题的文件，如图 3-6 所示。

![A431671_1_En_3_Fig6_HTML.jpg](img/A431671_1_En_3_Fig6_HTML.jpg)

**图 3-6.** 新主题哈瓦那舞蹈课的文件

> **注意：** 代表您主题的图片名为`preview.jpg`，您可以覆盖它来更改它；它位于您主题文件夹的根目录。

## 3-2. 在 PS 首页创建欢迎文本

### 问题

您想在 PS 首页添加一条欢迎消息，或许还想详细说明通过您的网站购买或预订产品和服务的一些好处。

### 解决方案

与我们的首页内容对应的模板文件（`.tpl`）是`index.tpl`，因此我们首先需要找到该文件所在的活动主题（图 3-7）。

![A431671_1_En_3_Fig7_HTML.jpg](img/A431671_1_En_3_Fig7_HTML.jpg)

**图 3-7.** `index.tpl` 文件

一旦我们找到该模板，我们可以使用任何文本编辑器编辑它。记事本即可胜任此任务。



### 工作原理

在 `index.tpl` 文件中，你会找到一系列代码，这些代码对应着页眉和页脚之间的可视化元素。内容以清单 3-1 中的代码行开始。

```
{*
* 2007-2016 PrestaShop
*
* NOTICE OF LICENSE
*
* This source file is subject to the Academic Free License (AFL 3.0)
* that is bundled with this package in the file LICENSE.txt.
* It is also available through the world-wide-web at this URL:
* http://opensource.org/licenses/afl-3.0.php
* If you did not receive a copy of the license and are unable to
* obtain it through the world-wide-web, please send an email
* to license@prestashop.com so we can send you a copy immediately.
*
* DISCLAIMER
*
* Do not edit or add to this file if you wish to upgrade PrestaShop to newer
* versions in the future. If you wish to customize PrestaShop for your
* needs please refer to http://www.prestashop.com for more information .
*
*  @author PrestaShop SA 
*  @copyright  2007-2016 PrestaShop SA
*  @license    http://opensource.org/licenses/afl-3.0.php  Academic Free License (AFL 3.0)
*  International Registered Trademark & Property of PrestaShop SA
*}
```

在 Smarty 模板中，所有包含在 `{* ... *}` 中的内容都是注释，这意味着上述文本永远不会在浏览器中显示。在这些注释正下方，我们可以编写任何 HTML 代码，用于表示要包含的欢迎区域和优势区域。

欢迎来到哈瓦那经典老爷车之旅

如今的哈瓦那仍是一片神秘的热带天堂。与世界隔绝超过 50 年，让这座城市仿佛凝固在时光中。当人们游览哈瓦那时，会感觉仿佛穿越回了四五十年代。乘坐经典美国老爷车兜风，这段奇妙的旅程将令人终生难忘。

我们将为您打造穿越时光的体验，这是一生一次的绝妙体验！！！

我们根据对城市的了解及其最受欢迎的景点，预先设计了城市观光路线。如果您有特定的行程想要添加，我们的服务也可以灵活调整（可能需要额外付费，请咨询您的司机）。

我们可以在哈瓦那几乎任何地点安排接送，包括酒店、私人住宅（Casa Particular）、餐厅或 paladars，只需在预订行程时提供具体完整的地址。

我们还提供英语导游服务。您的司机知识渊博，可能会用“西班牙式英语”提供有限的导游服务，但他会专注于驾驶，因此可能会遗漏许多游览细节。请在预订行程时选择添加此项服务。

清单 3-1.
重构目录摘要

之前的代码加上一些 CSS 样式，在我们安装的 PS 中产生了如图 3-8 所示的效果。

![A431671_1_En_3_Fig8_HTML.jpg](img/A431671_1_En_3_Fig8_HTML.jpg)

图 3-8.

在 `index.tpl` 文件中包含欢迎信息的结果

`$img_dir` 变量是一个 PrestaShop 变量，它指示当前主题中 img 文件夹的路径，即 `ps_package/themes/your_theme_name/img/`。

**注意：** 您在 `index.tpl` 文件开头添加的所有内容，都将显示在图片轮播之后、HomeFeatured 模块之前。这是放置您的业务介绍（如欢迎信息、为什么选择我们等）的理想位置。

## 3-3\. 全宽图片轮播

### 问题

您希望首页上的图片轮播能够全宽显示，而不是像 PS 默认那样被限制在特定宽度。

### 解决方案

默认情况下，图片轮播（作为一个模块）并不会全宽显示（图 3-9）。

![A431671_1_En_3_Fig9_HTML.jpg](img/A431671_1_En_3_Fig9_HTML.jpg)

图 3-9.

全新安装的 PS 中的图片轮播

如果我们希望轮播以 100% 的宽度显示，则需要进行布局修改，因为该轮播包含在一个限制其最大宽度的 `div` HTML 元素中。我们可以使用浏览器的检查器检查页面，并查看默认布局，如图 3-10 所示。

![A431671_1_En_3_Fig10_HTML.jpg](img/A431671_1_En_3_Fig10_HTML.jpg)

图 3-10.

在 Mozilla Firefox 中点击 Q 按钮检查 PS 首页

**注意：** 现今大多数网络浏览器都提供了用于调试和检查网页代码的开发工具。如果我们查看图 3-10 中所示的控制台，会注意到一个 `div` HTML 元素施加了 `max-width` 限制。

### 工作原理

为了将图片轮播设置为 100% 宽度，我们必须移除其旁边的两张图片。因此，我们进入 PS 后台的“模块”部分，找到“主题配置器”模块，并点击其“配置”按钮；我们将被带到一个包含图 3-11 所示的页面。

![A431671_1_En_3_Fig11_HTML.jpg](img/A431671_1_En_3_Fig11_HTML.jpg)

图 3-11.

主题配置器的配置页面

在配置页面底部，我们会看到附加到“顶部”钩子上的两张图片。只需点击每张图片行右侧下拉框中的“删除”项即可将其删除。

现在，我们会看到轮播居中显示在首页上（图 3-12），因此剩余的任务是将其从包裹它的 `div` HTML 元素中移出，并使其更宽。

![A431671_1_En_3_Fig12_HTML.jpg](img/A431671_1_En_3_Fig12_HTML.jpg)

图 3-12.

轮播居中

如果我们检查代码，会注意到 `id` 为 `top_column` 的 `div` HTML 元素是另一个 `id` 为 `homepage_slider` 的 `div` 的直接父级，而后者正是我们图片轮播的容器。现在，第一个 `div`（`top_column`）又被包裹在第三个 `id` 为 `slider_row` 的 `div` 元素中，如图 3-13 所示。

![A431671_1_En_3_Fig13_HTML.jpg](img/A431671_1_En_3_Fig13_HTML.jpg)

图 3-13.

包裹轮播的 `div` 元素

这就是我们需要在文件 `themes/your_theme/header.tpl` 中找到的 `div` 元素，如清单 3-2 所示。

```
{if $page_name !='index' && $page_name !='pagenotfound'}
{include file="$tpl_dir./breadcrumb.tpl"}
{/if}

{hook h="displayTopColumn"}
```

清单 3-2.
`header.tpl` 文件片段

我们现在将 `slider_row` div 从 `columns` div 中移出。

```
{hook h="displayTopColumn"}

{if $page_name !='index' && $page_name !='pagenotfound'}
{include file="$tpl_dir./breadcrumb.tpl"}
{/if}
```

清单 3-3.
将轮播 Div 移出 `top_column` Div

现在我们返回 PS 后台，找到“图片轮播”模块，并点击其“配置”按钮。在“设置”部分，我们将“最大宽度”字段设置为零并保存。这将表明我们不希望轮播有最大宽度（图 3-14）。

![A431671_1_En_3_Fig14_HTML.jpg](img/A431671_1_En_3_Fig14_HTML.jpg)

图 3-14.

将最大宽度设置为零

最后，我们删除所有 PS 默认图片，并将其替换为宽度非常大的图片；建议让图片占据全宽，以避免处理 `img` HTML 标签本身的宽度和高度属性，并防止失去合适的图片比例（图 3-15）。

![A431671_1_En_3_Fig15_HTML.jpg](img/A431671_1_En_3_Fig15_HTML.jpg)

图 3-15.

全宽图片轮播

在图片轮播模块的配置页面中，您现在可以根据需要调整过渡速度。

## 3-4\. 为产品页面添加日期时间选择器

### 问题

您需要在产品页面上添加一个日期时间选择器字段，用于指定配送或预订服务的日期/时间。



### 解决方案

为了解决这个问题，我们将把一个`JQuery`日历集成到我们的`PS`产品页面中，让客户能够选择其服务的日期/时间（图 3-16）。

![A431671_1_En_3_Fig16_HTML.jpg](img/A431671_1_En_3_Fig16_HTML.jpg)

**图 3-16.** `JQuery` `datetimepicker`

`PrestaShop`包含一个日期/时间选择器，可在后台的不同页面中使用。你可以通过访问“统计”部分并点击`From`或`To`文本框字段找到它，如图 3-17 所示。为了简化任务，我们将重用此日历来解决我们的问题。

![A431671_1_En_3_Fig17_HTML.jpg](img/A431671_1_En_3_Fig17_HTML.jpg)

**图 3-17.** “统计”部分中的`Datetimepicker`

该解决方案可以分为三个主要部分。首先，我们需要定义一个文本字段，作为指定日期/时间的容器。其次，我们在产品页面中包含使`datetimepicker`正常工作所需的脚本和样式表链接。最后，我们在`product.tpl`文件中包含一个使`datetimepicker`可用的脚本。

### 工作原理

解决方案的第一部分包括为需要指定日期的产品页面添加一个“个性化字段”。为此，我们访问`PS`后台，按照路径`目录->产品`操作，选择要添加（日期字段）的产品，然后点击其“个性化”选项卡，如图 3-18 所示。

![A431671_1_En_3_Fig18_HTML.jpg](img/A431671_1_En_3_Fig18_HTML.jpg)

**图 3-18.** 添加自定义日期字段

在那里，我们创建一个标签为`Date`（或你认为合适的任何其他标签）的文本字段，然后点击`Save`按钮。如果我们现在访问产品页面，会注意到一个新的“产品个性化”部分（图 3-19）。

![A431671_1_En_3_Fig19_HTML.jpg](img/A431671_1_En_3_Fig19_HTML.jpg)

**图 3-19.** 产品页面上的产品个性化

一旦我们为`datetimepicker`创建了容器，就需要在`product.tpl`头部添加所有必要 CSS 和 JS 文件的链接。为了完成此任务，我们将复制位于`/controllers/front`目录下的`ProductController.php`文件，并将其粘贴到`override/controllers/front`目录中。让我们编辑刚刚复制粘贴的`ProductController.php`文件中的`setMedia()`函数，如代码清单 3-4 所示。

```
public function setMedia()
{
parent::setMedia();
if (count($this->errors)) {
return ;
}
if (!$this->useMobileTheme()) {
$this->addCSS(_THEME_CSS_DIR_.'product.css');
$this->addCSS(_THEME_CSS_DIR_.'print.css', 'print');
$this->addJqueryPlugin(array('fancybox', 'idTabs', 'scrollTo', 'serialScroll', 'bxslider'));
$this->addJS(array(
_THEME_JS_DIR_.'tools.js',  // 兼容旧版主题 1.5
_THEME_JS_DIR_.'product.js'
));
} else {
$this->addJqueryPlugin(array('scrollTo', 'serialScroll'));
$this->addJS(array(
_THEME_JS_DIR_.'tools.js',  // 兼容旧版主题 1.5
_THEME_MOBILE_JS_DIR_.'product.js',
_THEME_MOBILE_JS_DIR_.'jquery.touch-gallery.js'
));
}
if (Configuration::get('PS_DISPLAY_JQZOOM') == 1) {
$this->addJqueryPlugin('jqzoom');
}
// 新增行，用于添加 CSS 和 JS 文件的链接。
$this->addCSS(array(_PS_JS_DIR_.'jquery/plugins/timepicker/jquery-ui-timepicker-addon.css'));
$this->addJqueryUI(array(
'ui.widget',
'ui.slider',
'ui.datepicker'
));
$this->addJS(array(
_PS_JS_DIR_.'jquery/plugins/timepicker/jquery-ui-timepicker-addon.js',
));
}
```
**代码清单 3-4.** 对`setMedia()`函数的修改

添加到函数中的最后几行代表了修改，并添加了 CSS 和 JS 文件的必要链接。

> **注意**  
> `addCSS()`和`addJS()`函数分别用于向页面头部添加 CSS 和 JS 文件。`addJqueryUI()`执行相同操作，但从`PS`包（`js/jquery/ui`）中的特定文件夹添加脚本。

尽管我们在`product.tpl`中为`datepicker`创建了一个容器，但该容器默认是一个`textarea` HTML 元素，而我们需要它是一个`input`元素。因此，我们删除代码清单 3-5 中所示的`textarea`元素。

```
{counter start=0 assign='customizationField'}
{foreach from=$customizationFields item='field' name='customizationFields'}
{if $field.type == 1}

{assign var='key' value='textFields_'|cat:$product->id|cat:'_'|cat:$field.id_customization_field}
{if !empty($field.name)}
{$field.name}
{/if}
{if $field.required}*{/if}

{strip}
{if isset($textFields.$key)}
{$textFields.$key|stripslashes}
{/if}
{/strip}

{counter}
{/if}
{/foreach}
```
**代码清单 3-5.** 属于`product.tpl`的代码片段

在其位置上，我们放入代码清单 3-6 中所示的`input`元素。

```
```
**代码清单 3-6.** 在`product.tpl`文件中替换`textarea`元素的`input`元素

请注意，我们在`input`中定义了`custom_datepicker`类；我们将在解决方案的最后一部分用到它，该部分包括编写用于激活`datepicker`的 JavaScript 代码。这段代码可以插入到代码清单 3-6 中列表元素`(</ul>)`的结束标签之后。（参见代码清单 3-7）。

```
$(document).ready( function() {
$('.custom_datepicker').datepicker({
prevText: '',
nextText: '',
dateFormat: 'yy-mm-dd',
firstDay:0,
currentText: 'Now',
closeText: 'Done',
constrainInput: true
});
});
```
**代码清单 3-7.** 激活`datepicker`的脚本

最后，我们可以通过点击之前添加的`input`元素来查看`datepicker`的实际效果，如图 3-20 所示。

![A431671_1_En_3_Fig20_HTML.jpg](img/A431671_1_En_3_Fig20_HTML.jpg)

**图 3-20.** 显示的`Datepicker`

如果你想包含一个`timepicker`，你所需要做的就是将脚本中的`datepicker`函数改为`datetimepicker`。（参见代码清单 3-8）

```
$('.custom_datepicker').datetimepicker({
```
**代码清单 3-8.** 将函数签名改为`datetimepicker`

现在生成的日历（图 3-21）将包含以小时和分钟指定的日期和时间。

![A431671_1_En_3_Fig21_HTML.jpg](img/A431671_1_En_3_Fig21_HTML.jpg)

**图 3-21.** 显示的`Datetimepicker`

`PS`中包含的`datepicker`有许多选项，允许您自定义该控件。在代码清单 3-7 中，我们可以看到其中一些选项。例如，`dateformat`选项让您可以指定日期的格式。`firstday`指示您希望显示为每周第一天的日期，其中星期日编号为 0。您可以在网址 [`https://jqueryui.com/datepicker`](https://jqueryui.com/datepicker) 探索这些选项，并根据您的需要调整`datepicker`。

> **注意**  
> 要保存自定义字段的值，您必须点击“产品个性化”部分底部的`Save`按钮。

## 3-5\. 点击“添加到购物车”按钮时保存自定义字段

### 问题

您希望在客户点击`Add to Cart`按钮时保存自定义字段值，而不是先执行保存的中间步骤。

### 解决方案

为了解决这个问题，我们需要修改多个`PS`文件，这些文件的代码代表了“添加到购物车”操作的一部分。我们需要修改的第一个文件是`themes/your_theme/js/modules/blockcart/ajax-cart.js`，这是一个 JavaScript 文件，它处理您与页面交互时看到的所有与 AJAX 购物车相关的机制。我们需要修改它以获取从前端（`product.tpl`）发送到后端的数据。第二步，我们需要修改`override/controllers/front/ProductController.php`文件，使其能够接收 AJAX 文件发送的数据并处理其处理；这是后端组件。



### 工作原理

首先，我们将在清单 3-9 的代码中添加几行内容。该代码位于 `ajax-cart.js` 文件中，大约在第 280 行附近。

```
// add a product in the cart via ajax
add : function(idProduct, idCombination, addedFromProductPage, callerElement, quantity, whishlist){
if (addedFromProductPage && !checkCustomizations())
{
if (contentOnly)
{
var productUrl = window.document.location.href + '';
var data = productUrl.replace('content_only=1', '');
window.parent.document.location.href = data;
return;
}
if (!!$.prototype.fancybox)
$.fancybox.open([
{
type: 'inline',
autoScale: true,
minHeight: 30,
content: '' + fieldRequired + ''
}
], {
padding: 0
});
else
alert(fieldRequired);
return;
}
清单 3-9.
处理将商品添加到购物车的函数片段
```

清单 3-9 中的代码行对应一个 JavaScript 函数，该函数在您单击“添加到购物车”按钮时执行，且仅在购物车模块配置中启用了 AJAX 模式时才生效。在第一个 `if` 语句之前，我们将插入清单 3-10 中所示的后续代码。

```
// Product Box Custom Form
$('#quantityBackup').val($('#quantity_wanted').val());
customAction = $('#customizationForm').attr('action');
$('body select[id^="group_"]').each(function() {
customAction = customAction.replace(new RegExp(this.id + '=\\d+'), this.id +'=' + this.value);
});
// ajax to product page with custom action
var customization_entries = $('#customizationForm').serialize();
$.ajax({
async:false,
type: 'POST',
data: customization_entries+ '&ajax=1',
dataType: 'json',
url: customAction,
success: function(data){
if(typeof(data.errors) !== 'undefined'){
alert('Error while saving customization data');
return;
}
}
})
清单 3-10.
待插入的代码
```

在这段代码的第一部分，我们捕获了自定义表单 `#customizationForm`（即包含我们自定义字段的表单）的 `action` 属性中定义的 URL，并将商品框中的每个字段的 id/值对作为其一部分添加进去。在第二部分，我们将包含 `customization_entries`（自定义表单的序列化数据）中定义的所有必要数据的 URL 提交给 `ProductController` 中的一个方法，以供进一步处理。现在，我们将清单 3-11 中的函数添加到位于 `ProductController.php` 文件中的 `ProductControllerCore` 类的重写方法中。

```
public function postProcess()
{
if (Tools::getValue('ajax') && Tools::isSubmit('submitCustomizedDatas'))
{
// If cart has not been saved, we need to do it so that customization fields can have an id_cart
// We check that the cookie exists first to avoid ghost carts
if (!$this->context->cart->id && isset($_COOKIE[$this->context->cookie->getName()]))
{
$this->context->cart->add();
$this->context->cookie->id_cart = (int)$this->context->cart->id ;
}
$this->pictureUpload();
$this->textRecord();
$this->formTargetFormat();
if($this->errors)
{
$error_list = implode('; ', $this->errors);
die(Tools::jsonEncode(array('errors' => $error_list)));
} else
die(Tools::jsonEncode(array('success' => true)));
}
}
清单 3-11.
待插入到 ProductControllerCore 类中的函数
```

内置方法 `postProcess()` 用于处理 PS 中的 POST 数据。我们首先检查提交的表单是否涉及正在保存的自定义表单；此检查通过验证表单是否通过 `submitCustomizedDatas` 按钮提交来完成。我们还检查它是否对应一个 AJAX 调用。外层 `if` 语句内的代码块正是 PS 在提交常规自定义表单时使用的代码，您可以在 `ProductController.php` 文件的 `initContent()` 方法中找到它。我们转到“摘要”页面，确认一切正常（图 3-22）。

![A431671_1_En_3_Fig22_HTML.jpg](img/A431671_1_En_3_Fig22_HTML.jpg)

图 3-22.

添加到商品描述中的自定义日期字段

在产品页面中定义一个日期并单击“保存”按钮后，我们将看到自定义字段被保存并添加到购物车中的商品描述中，至此本方案完成。

**注意：** 序列化是指将数据结构或对象编码为字符串或其他格式的过程，这些格式可以存储在文件中或通过网络连接传输，然后在相同或另一个环境中重新构建。

## 3-6. 更改 PS 主题的字体

### 问题

你想更改 PS 主题的字体。

### 解决方案

在网络世界中，字体通常通过 CSS 规则添加到网页中。要解决此问题，我们首先将对应于我们字体的文件复制到 `themes/your_theme/fonts/` 目录中。然后，我们使用 CSS 规则和第 2 章中介绍的 CSS 编辑模块将此字体链接到网站。

### 工作原理

在此案例中，我们将把 Corbel 字体添加到我们的网站。让我们首先将文件复制到目录 `themes/your_theme/fonts/` 中，如图 3-23 所示。

![A431671_1_En_3_Fig23_HTML.jpg](img/A431671_1_En_3_Fig23_HTML.jpg)

图 3-23.

Corbel 字体文件

现在我们已经将字体文件放置到位，只需将它们链接到我们的网站即可。为此，我们将进入后台，访问“模块和服务”部分，找到 CSS 编辑模块。然后，我们添加清单 3-12 中的代码行。结果如图 3-24 所示。

![A431671_1_En_3_Fig24_HTML.jpg](img/A431671_1_En_3_Fig24_HTML.jpg)

图 3-24.

顶部菜单中正在使用的 Corbel 字体

```
@font-face {
font-family: 'Corbel';
src: url("your_domain/themes/your_theme/fonts/CORBEL.TTF");
}
清单 3-12.
使用 CSS 规则添加的字体
```

在这个例子中，我们使用的是字体文件的绝对路径，但如果我们是在文件 `themes/your_theme/css/global.css` 中定义相同的规则，我们也可以使用相对路径。在这种情况下，URL 将变为 `url("../fonts/CORBEL.TTF")`。

## 3-7. 客户评价模块

### 问题

你想在主页中包含客户评价，并能够通过一个 PS 模块对其进行配置。

### 解决方案

为解决此问题，我们将创建一个包含所有评价功能的模块，即设置评价的姓名、文本和图片（图 3-25）。

![A431671_1_En_3_Fig25_HTML.jpg](img/A431671_1_En_3_Fig25_HTML.jpg)

图 3-25.

客户评价模块的文件

为了快速上手，我们将复制并粘贴我们在第 2 章中创建的 YouTube 模块，并将其文件夹名称更改为 `testimonials`，同时更改 `.tpl` 和 `.php` 文件的名称。



### 工作原理

让我们从 `testimonials.php` 文件开始，我们将在其中定义配置模块的不同方法。此外，我们还将定义一个名为 `testimonials` 的新钩子，并将其设置在主页上。在代码清单 3-13 中，我们可以看到 `Testimonials` 类及其构造函数的开头。

```
class Testimonials extends Module {
public function __construct()
{
$this->name = 'testimonials';
$this->tab = 'front_office_features';
$this->version = '1.0.0';
$this->author = 'Arnaldo Perez Castano';
$this->need_instance = 0;
$this->ps_versions_compliancy = array('min' => '1.6', 'max' => _PS_VERSION_);
$this->bootstrap = true;
parent::__construct();
$this->displayName = $this->l('Testimonials');
$this->description = $this->l('Display testimonials on homepage');
$this->confirmUninstall = $this->l('Are you sure you want to uninstall?');
}
Listing 3-13.
Constructor Testimonials Class
```

这个模块的构造函数基本上就是我们目前所见的——你的模块的详细信息。现在，为了向 PS 数据库注册并添加一个新钩子，我们将在类中引入 `install()` 和 `addHook()` 函数，如代码清单 3-14 所示。

```
public function install()
{
if (!parent::install() ||
!$this->registerHook('testimonials'))
return false;
return true;
}
public function uninstall()
{
if (!parent::uninstall())
return false;
return true;
}
protected function addHook()
{
// Checking the module does not exist
$exists = Db::getInstance()->getRow('
SELECT name
FROM '._DB_PREFIX_.'hook
WHERE name = "testimonials"
');
// If it does not exist
if (!$exists) {
$query = "INSERT INTO "._DB_PREFIX_."hook (`name`, `title`, `description`) VALUES ('testimonials', 'Testimonials', 'Hooks in the homepage');";
if(Db::getInstance()->Execute($query))
return true;
else
return false;
}
else return true;
}
Listing 3-14.
Adding and Registering the testimonials Hook
```

一旦我们安装好模块，新的 `testimonials` 钩子就会被添加到数据库中，现在该定义 `hookTestimonials()` 方法了。（代码清单 3-15）

```
public function hookTestimonials($params)
{
global $smarty;
// Set path to testimonials.css file
Tools::addCSS($this->_path.'testimonials.css', 'all');
$smarty->assign(
array(
'testimonial_1' => Configuration::get('testimonial_1'),
'testimonial_2' => Configuration::get('testimonial_2'),
'testimonial_3' => Configuration::get('testimonial_3'),
'name_1' => Configuration::get('name_1'),
'name_2' => Configuration::get('name_2'),
'name_3' => Configuration::get('name_3'),
'image_1' => Configuration::get('image_1'),
'image_2' => Configuration::get('image_2'),
'image_3' => Configuration::get('image_3'),
)
);
return $this->display(__FILE__, 'testimonials.tpl');
}
Listing 3-15.
Adding and Registering the testimonials Hook
```

我们再次使用 PS 的 Configuration 对象来保存与配置问题相关的变量。每个 Smarty 变量都指向一个特定的用户评价。因此，我们总共会有三个用户评价，全部设置在一行内，每个评价都包含姓名、评价内容和图片。

为了自定义这三个用户评价，我们将为模块添加一个“配置”链接。正如我们从第 2 章了解到的，这可以通过开发 `getContent()` 方法来实现。（代码清单 3-16）

```
public function getContent()
{
if (Tools::isSubmit('submit'))
{
Configuration::updateValue('testimonial_1', Tools::getValue('testimonial_1'));
Configuration::updateValue('testimonial_2', Tools::getValue('testimonial_2'));
Configuration::updateValue('testimonial_3', Tools::getValue('testimonial_3'));
Configuration::updateValue('name_1', Tools::getValue('name_1'));
Configuration::updateValue('name_2', Tools::getValue('name_2'));
Configuration::updateValue('name_3', Tools::getValue('name_3'));
$image_1 = $_FILES['image_1'];
$image_2 = $_FILES['image_2'];
$image_3 = $_FILES['image_3'];
$this->imageCheck($image_1);
$this->imageCheck($image_2);
$this->imageCheck($image_3);
Configuration::updateValue('image_1', $_FILES['image_1']['name']);
Configuration::updateValue('image_2', $_FILES['image_2']['name']);
Configuration ::updateValue('image_3', $_FILES['image_3']['name']);
}
$this->displayForm();
return $this->_html;
}
private function displayForm()
{
$this->_html .= '

'.$this->l('Testimonial #1').'

'.$this->l('Name #1').'

'.$this->l('Name #2').'

'.$this->l('Name #3').'

l('Save').'" class="button " />
';
}
Listing 3-16.
getContent() and displayForm() Methods
```

`displayForm()` 方法将包含点击“配置”链接后显示的表单。一旦提交此表单，`getContent()` 方法将使用 `Configuration` 对象保存每个姓名和评价文本，并将指定的图片保存到 PS 根目录的上传文件夹中。

**注意：** 用户评价模块的配置表单必须包含 `enctype="multipart/form-data"` 属性，以允许在提交数据时保存文件。`$_FILES` 变量包含所有提交的文件，可以通过索引进行访问。

保存图片的函数是 `imageCheck()`。（代码清单 3-17）

```
private function imageCheck($image)
{
//Check the image exists
if ($image['name'] != "" )
{
// Allowed image formats
$allowed = array('image/gif', 'image/jpeg', 'image/jpg', 'image/png');
// Verify the image has a valid format
if (in_array($image['type'], $allowed))
{
$path = '../upload/';
// Check the image does not exist already
if(!move_uploaded_file($image['tmp_name'], $path.$image['name']) )
{
$output .= $this->displayError( $path.$image['name'] );
return $output.$this->displayForm();
}
}
else
{
$output .= $this->displayError( $this->l('Invalid image format .') );
return $output.$this->displayForm();
}
}
}
Listing 3-17.
imageCheck() Method
```

在 `imageCheck()` 函数中，我们首先检查作为参数提供的图片对象是否为空。接着，我们检查图片格式是否为允许的格式之一（JPG、JPEG、PNG）。最后，我们将图片保存到上传文件夹，如果在之前的操作中出现问题，则会显示一条错误信息。

要让我们的用户评价模块可见，还需要最后一步。请记住，它是附加在我们创建的一个钩子上的，这个钩子并非 PS 原生钩子的一部分，因此我们需要为 `$HOOK_TESTIMONIALS` 变量定义一个位置。在我们的案例中，这个位置将是在主页上。因此，我们将编辑当前主题中的 `index.tpl` 文件，并添加 `{$HOOK_TESTIMONIALS}`。

还有另一项任务待完成；我们需要将 `$HOOK_TESTIMONIALS` 变量与钩子执行结果的值关联起来。这可以在 `IndexController.php` 文件中完成。我们将创建一个覆盖（将原始文件复制并粘贴到 `override/controllers/front/`）并编辑 `initContent()` 方法，如代码清单 3-18 所示。

```
public function initContent()
{
parent::initContent();
$this->addJS(_THEME_JS_DIR_.'index.js');
$this->context->smarty->assign(array('HOOK_HOME' => Hook::exec('displayHome'),
'HOOK_HOME_TAB' => Hook::exec('displayHomeTab'),
'HOOK_HOME_TAB_CONTENT' => Hook::exec('displayHomeTabContent'),
'HOOK_TESTIMONIALS' => Hook::exec('testimonials')
));
$this->setTemplate(_PS_THEME_DIR_.'index.tpl');
}
Listing 3-18.
Adding HOOK_TESTIMONIALS Smarty Variable
```

最后，让我们安装这个模块（图 3-26）。

![A431671_1_En_3_Fig26_HTML.jpg](img/A431671_1_En_3_Fig26_HTML.jpg)

图 3-26. 用户评价模块已安装

点击“配置”链接，开始定义一些用户评价，如图 3-27 所示。

![A431671_1_En_3_Fig27_HTML.jpg](img/A431671_1_En_3_Fig27_HTML.jpg)

图 3-27. 定义新的用户评价

点击“保存”按钮后，我们就能在我们定义了 `$HOOK_TESTIMONIALS` 变量的主页上看到结果（图 3-28）。

![A431671_1_En_3_Fig28_HTML.jpg](img/A431671_1_En_3_Fig28_HTML.jpg)

图 3-28. PS 主页上的用户评价

如果你对模板或 CSS 文件感到好奇，这些内容将在代码清单 3-19 中给出。

```

{$testimonial_1}

{$name_1}

{$testimonial_2}

{$name_2}

{$testimonial_3}

{$name_3}

Listing 3-19.
Contents of testimonials.tpl File
```

`testimonials.css` 文件将包含代码清单 3-20 中的代码行。

```
.testimonials blockquote {
background: #D9EFF2 none repeat scroll 0 0;
border: medium none;
color: #666;
display: block;
font-size: 14px;
line-height: 20px;
padding: 15px;
position: relative;
}
.testimonials blockquote::before {
width: 0;
height: 0;
right: 0;
bottom: 0;
content: " ";
display: block;
position: absolute;
border-bottom: 20px solid #fff;
border-right: 0 solid transparent;
border-left: 15px solid transparent;
border-left-style: inset; /*FF fixes*/
border-bottom-style: inset; /*FF fixes*/
}
.testimonials blockquote::after {
width: 0;
height: 0;
right: 0;
bottom: 0;
content: " ";
display: block;
position: absolute;
border-style: solid;
border-width: 20px 20px 0 0;
border-color: #0F83B9 transparent transparent transparent;
}
.testimonials .carousel-info img {
border: 1px solid #f5f5f5;
border-radius: 150px !important;
height: 75px;
padding: 3px;
width: 75px;
}
.testimonials .carousel-info {
overflow: hidden;
}
.testimonials .carousel-info img {
margin-right: 15px;
}
.testimonials .carousel-info span {
display: block;
}
.testimonials span.testimonials-name {
font-size: 15px;
font-weight: 500;
margin: 23px 0px 7px;
color: #012;
}
.testimonials span.testimonials-post {
color: #656565;
font-size: 12px;
}
Listing 3-20.
Contents of testimonials.css File
```

现在你已经拥有了创建用户评价模块所需的所有元素，你可以根据需要进行自定义，比如添加第四个用户评价，或者更改其布局或样式。



## 3-8. 根据产品类别在商品页显示标题

### 问题
您希望根据产品类别显示不同的标题文本。

### 解决方案
为解决此问题，我们将编辑显示产品标题的 `product.tpl` 文件，并添加必要的逻辑，以根据产品类别控制显示哪一种文本。

## 实现原理
在您当前主题的 `product.tpl` 文件中，找到类名为 `page-product-heading` 的 `div` HTML 元素，并按清单 3-21 所示编辑其内容。

```
{if $product->category == 'tours'}
{l s='TOUR DETAILS'}
{else}
{l s='DETAILS'}
{/if}

清单 3-21.
修改后的 product.tpl 文件片段
```

利用产品对象的 `category` 属性，我们可以得知当前产品的类别。因此，通过 Smarty 语言应用简单的 `if` 逻辑，我们可以根据前述属性的值显示不同的文本（图 3-29）。

![A431671_1_En_3_Fig29_HTML.jpg](img/A431671_1_En_3_Fig29_HTML.jpg)

图 3-29. 根据产品类别显示的产品标题文本

如果您有超过两个独立类别，可以在 Smarty 的 `if` 语句体内部（即 `{if}`...`{/if}` 之间）创建包含多个 `{elseif}` 子句的语句，以控制不同类别及其对应文本的逻辑。

## 3-9. 自定义电子邮件模板

### 问题
您希望自定义电子邮件模板以显示新数据。

### 解决方案
要自定义电子邮件模板，我们需要进入 PS 后台，依次导航至 `Localization->Translations`，如图 3-30 所示。

![A431671_1_En_3_Fig30_HTML.jpg](img/A431671_1_En_3_Fig30_HTML.jpg)

图 3-30. PS 后台的翻译页面

选择“电子邮件模板翻译”，然后选择当前主题和语言，点击“修改”按钮，将显示所有电子邮件模板的列表。

## 实现原理
进入电子邮件模板页面后，点击“核心邮件”，将显示最重要的模板列表，如图 3-31 所示。

![A431671_1_En_3_Fig31_HTML.jpg](img/A431671_1_En_3_Fig31_HTML.jpg)

图 3-31. 核心邮件

现在，如果我们点击账户链接并编辑 HTML 版本，我们会发现可以通过在编辑面板上右键单击来轻松更改文本、插入图片和链接，或添加和删除行列（图 3-32）。

![A431671_1_En_3_Fig32_HTML.jpg](img/A431671_1_En_3_Fig32_HTML.jpg)

图 3-32. 编辑电子邮件模板

每个用 `{text}` 括起来的文本都代表提供给电子邮件模板的变量。因此，`{email}`、`{passwd}` 和 `{shop_name}` 都是账户电子邮件模板的变量。

## 3-10. 为电子邮件模板添加新变量

### 问题
您希望为电子邮件模板添加新变量以显示额外信息。

### 解决方案
第一阶段，我们假设要为一个账户电子邮件模板添加一个新变量。之后，我们将关注如何为订单确认电子邮件模板添加一个新变量。为解决第一个案例，我们将编辑 `AuthController.php` 文件，因此首先将其复制到 `override/controllers/front` 文件夹。

## 实现原理
在 `AuthController.php` 文件的末尾，找到 `sendConfirmationMail()` 方法（清单 3-22）。

```
protected function sendConfirmationMail(Customer $customer)
{
if (!Configuration::get('PS_CUSTOMER_CREATION_EMAIL')) {
return true;
}
return Mail::Send(
$this->context->language->id,
'account',
Mail::l('Welcome!'),
array(
'{firstname}' => $customer->firstname,
'{lastname}' => $customer->lastname,
'{email}' => $customer->email,
'{passwd}' => Tools::getValue('passwd')),
$customer->email,
$customer->firstname.' '.$customer->lastname
);
}
清单 3-22.
客户注册后发送确认邮件的方法
```

`Mail` 类的 `Send()` 静态方法具有以下签名：

```
public static function Send($id_lang, $template, $subject, $template_vars, $to,
$to_name = null, $from = null, $from_name = null, $file_attachment = null, $mode_smtp = null,$template_path = _PS_MAIL_DIR_, $die = false, $id_shop = null, $bcc = null, $reply_to = null)
```

第二个参数表示要使用的模板；在此例中为“account”模板。只有前五个参数是必填的；第四个参数应为一个包含将要用于电子邮件模板的变量的数组。如果我们需要向模板添加客户公司字段，只需对清单 3-22 中的方法进行如下修改（清单 3-23）。

```
protected function sendConfirmationMail(Customer $customer)
{
if (!Configuration::get('PS_CUSTOMER_CREATION_EMAIL')) {
return true;
}
return Mail::Send(
$this->context->language->id,
'account',
Mail::l('Welcome!'),
array(
'{company}' => $customer->company,
'{firstname}' => $customer->firstname,
'{lastname}' => $customer->lastname,
'{email}' => $customer->email,
'{passwd}' => Tools::getValue('passwd')),
$customer->email,
$customer->firstname.' '.$customer->lastname
);
}
清单 3-23.
发送确认邮件的方法，添加客户公司作为新变量
```

该修改主要是在变量数组中添加了新的 `company` 变量。

现在，我们只需进入 PS 后台，依次导航至 `Localization->Translations`，然后编辑账户电子邮件模板以添加 `company` 变量（图 3-33）。

![A431671_1_En_3_Fig33_HTML.jpg](img/A431671_1_En_3_Fig33_HTML.jpg)

图 3-33. 向电子邮件模板添加公司变量

现在我们将关注本技巧的第二部分：为订单确认电子邮件添加一个新变量。

订单确认电子邮件通常由支付模块发出，大多数支付模块都派生自位于 PS 软件包中 classes 文件夹下的同名文件中的 `PaymentModule` 类。

如果打开 `PaymentModule.php`，我们会找到一个名为 `validateOrder()` 的方法，其签名如下：

```
public function validateOrder($id_cart, $id_order_state, $amount_paid, $payment_method = 'Unknown', $message = null, $extra_vars = array(), $currency_special = null, $dont_touch_amount = false, $secure_key = false, Shop $shop = null)
```

`$extra_vars` 变量是一个数组，您可以在其中指定可传递给“order”电子邮件模板的新变量。由于大多数支付模块都继承自 `PaymentModule` 类，因此该方法在所有此类模块中均可用。

向模板添加新变量的另一种方法是在 `validateOrder()` 函数中找到 `Mail::Send()` 函数，然后像我们之前那样添加额外数据，即将数据放入一个数组，然后将其指定为该函数的第四个参数。

## 3-11. 修改社交网络模块以添加 TripAdvisor 链接

### 问题
您希望修改社交链接模块，以便在页脚中添加您的 TripAdvisor 链接或任何其他社交账户链接。



### 解决方案

查看 PrestaShop 页脚右上角，可以看到一系列社交链接，这些链接将我们的网站与各类社交网络上的个人资料关联起来，如图 3-34 所示。

![A431671_1_En_3_Fig34_HTML.jpg](img/A431671_1_En_3_Fig34_HTML.jpg)

图 3-34. 社交链接

这些链接可以通过配置 PS 后台中的 `Social Networking` 模块进行设置（图 3-35）。

![A431671_1_En_3_Fig35_HTML.jpg](img/A431671_1_En_3_Fig35_HTML.jpg)

图 3-35. 社交网络模块

该模块的配置页面如图 3-36 所示。

![A431671_1_En_3_Fig36_HTML.jpg](img/A431671_1_En_3_Fig36_HTML.jpg)

图 3-36. 社交网络模块配置页面

可以看到，它允许我们为一些最流行的社交网络定义链接。注意，其中缺少了一些重要的平台，例如 TripAdvisor。因此，为了添加 TripAdvisor 的 URL 或任何其他社交网络的 URL（本方法可轻松推广），我们将编辑并自定义 `Social Networking` 模块。



### 工作原理

我们首先要确保 FontAwesome 字体包中包含 TripAdvisor 图标。实现这一目标最简单的方法是下载最新版本并替换当前包。在本例中，我们使用了 FontAwesome 4.7.0，并将其中的每个文件替换到 `themes/your_theme/fonts` 和 `themes/your_theme/css/font-awesome` 中对应的文件。

**注意：** 要更新 FontAwesome 字体包，你需要将主题中所有 `.eot`、`.svg`、`.ttf`、`.otf`、`.woff` 和 `.woff2` 文件替换为新包中的文件，同时还需要替换 `font-awesome.css` 文件。

现在一切就绪，可以开始编辑社交网络模块了。我们先从 `blocksocial.php` 文件入手，定位到它的 `install()` 方法。（列表 3-24）

```php
public function install()
{
return(parent::install()AND Configuration::updateValue('BLOCKSOCIAL_FACEBOOK', '') &&
Configuration::updateValue('BLOCKSOCIAL_TWITTER', '') &&
Configuration::updateValue('BLOCKSOCIAL_RSS', '') &&
Configuration::updateValue('BLOCKSOCIAL_YOUTUBE', '') &&
Configuration::updateValue('BLOCKSOCIAL_GOOGLE_PLUS', '')&&
Configuration::updateValue('BLOCKSOCIAL_PINTEREST', '') &&
Configuration::updateValue('BLOCKSOCIAL_VIMEO', '') &&
Configuration::updateValue('BLOCKSOCIAL_INSTAGRAM', '') &&
$this->registerHook('displayHeader') &&
$this->registerHook('displayFooter'));
}
列表 3-24. blocksocial.php 文件中的 Install() 方法
```

通过 `Configuration` 对象，各种配置变量被保存到数据库中。因此，我们需要添加一个 `TripAdvisor` 变量，以便在未来的配置以及重新安装模块时考虑此社交网络。让我们修改上述代码，增加一个新的 `BLOCKSOCIAL_TRIPADVISOR` 变量。（列表 3-25）

```php
public function install()
{
return (parent::install()AND                     Configuration::updateValue('BLOCKSOCIAL_FACEBOOK', '') &&
Configuration::updateValue('BLOCKSOCIAL_TWITTER', '') &&
Configuration::updateValue('BLOCKSOCIAL_RSS', '') &&
Configuration::updateValue('BLOCKSOCIAL_YOUTUBE', '') &&
Configuration::updateValue('BLOCKSOCIAL_GOOGLE_PLUS', '')&&
Configuration::updateValue('BLOCKSOCIAL_PINTEREST', '') &&
Configuration::updateValue('BLOCKSOCIAL_VIMEO', '') &&
Configuration::updateValue('BLOCKSOCIAL_INSTAGRAM', '') &&
Configuration::updateValue('BLOCKSOCIAL_TRIPADVISOR', '') &&
$this->registerHook('displayHeader') &&
$this->registerHook('displayFooter'));
}
列表 3-25. 添加 BLOCKSOCIAL_TRIPADVISOR 变量后的 Install() 方法
```

在 `uninstall()` 方法中，我们也需要添加一行来删除 `BLOCKSOCIAL_TRIPADVISOR` 配置变量。（列表 3-26）

```php
public function uninstall()
{
//Delete configuration
return (Configuration::deleteByName('BLOCKSOCIAL_FACEBOOK') AND
Configuration::deleteByName('BLOCKSOCIAL_TWITTER') AND
Configuration::deleteByName('BLOCKSOCIAL_RSS') AND
Configuration::deleteByName('BLOCKSOCIAL_YOUTUBE') AND
Configuration::deleteByName('BLOCKSOCIAL_GOOGLE_PLUS') AND
Configuration::deleteByName('BLOCKSOCIAL_PINTEREST') AND
Configuration::deleteByName('BLOCKSOCIAL_TRIPADVISOR') AND
Configuration::deleteByName('BLOCKSOCIAL_VIMEO') AND
Configuration::deleteByName('BLOCKSOCIAL_INSTAGRAM') AND
parent::uninstall());
}
列表 3-26. 添加删除 BLOCKSOCIAL_TRIPADVISOR 变量的行后的 Uninstall() 方法
```

接下来我们需要修改 `getContent()` 方法。请记住，该方法负责更新 PS 后台中显示的任何配置变量，因此当我们点击任何模块的“配置”按钮时，就会触发此方法。（列表 3-27）

```php
public function getContent()
{
// If we try to update the settings
$output = '';
if (Tools::isSubmit('submitModule'))
{
Configuration::updateValue('BLOCKSOCIAL_FACEBOOK', Tools::getValue('blocksocial_facebook', ''));
Configuration::updateValue('BLOCKSOCIAL_TWITTER', Tools::getValue('blocksocial_twitter', ''));
Configuration::updateValue('BLOCKSOCIAL_RSS', Tools::getValue('blocksocial_rss', ''));
Configuration::updateValue('BLOCKSOCIAL_YOUTUBE', Tools::getValue('blocksocial_youtube', ''));
Configuration::updateValue('BLOCKSOCIAL_GOOGLE_PLUS', Tools::getValue('blocksocial_google_plus', ''));
Configuration::updateValue('BLOCKSOCIAL_PINTEREST', Tools::getValue('blocksocial_pinterest', ''));
Configuration::updateValue('BLOCKSOCIAL_VIMEO', Tools::getValue('blocksocial_vimeo', ''));
Configuration::updateValue('BLOCKSOCIAL_INSTAGRAM', Tools::getValue('blocksocial_instagram', ''));
Configuration::updateValue('BLOCKSOCIAL_TRIPADVISOR', Tools::getValue('blocksocial_tripadvisor', ''));
$this->_clearCache('blocksocial.tpl');
Tools::redirectAdmin($this->context->link->getAdminLink('AdminModules').'&configure='.$this->name.'&tab_module='.$this->tab.'&conf=4&module_name='.$this->name);
}
return $output.$this->renderForm();
}
列表 3-27. 修改后的 getContent() 方法
```

我们还必须修改 `hookDisplayFooter()` 方法，以考虑新的 TripAdvisor 链接。该方法负责在页脚执行 `displayFooter` 钩子时以及在你的 `.tpl` 文件中渲染内容。（列表 3-28）

```php
public function hookDisplayFooter()
{
if (!$this->isCached('blocksocial.tpl', $this->getCacheId()))
$this->smarty->assign(array(
'facebook_url' => Configuration::get('BLOCKSOCIAL_FACEBOOK'),
'twitter_url' => Configuration::get('BLOCKSOCIAL_TWITTER'),
'rss_url' => Configuration::get('BLOCKSOCIAL_RSS'),
'youtube_url' => Configuration::get('BLOCKSOCIAL_YOUTUBE'),
'google_plus_url' => Configuration::get('BLOCKSOCIAL_GOOGLE_PLUS'),
'pinterest_url' => Configuration::get('BLOCKSOCIAL_PINTEREST'),
'vimeo_url' => Configuration::get('BLOCKSOCIAL_VIMEO'),
'instagram_url' => Configuration::get('BLOCKSOCIAL_INSTAGRAM'),                                                           'tripadvisor_url' => Configuration::get('BLOCKSOCIAL_TRIPADVISOR'),
));
return $this->display(__FILE__, 'blocksocial.tpl', $this->getCacheId());
}
列表 3-28. 修改后的 hookDisplayFooter() 方法
```

为了显示允许我们定义 TripAdvisor 账号 URL 的文本框，我们需要将该字段添加到模块配置页面的表单中；我们可以通过编辑 `renderForm()` 方法中的 `$fields_form` 变量来实现，如列表 3-29 所示。

```php
$fields_form = array(
'form' => array(
'legend' => array(
'title' => $this->l('设置'),
'icon' => 'icon-cogs'
),
'input' => array(
array(
'type' => 'text',
'label' => $this->l('Facebook 链接'),
'name' => 'blocksocial_facebook',
'desc' => $this->l('你的 Facebook 粉丝页面。'),
),
array(
'type' => 'text',
'label' => $this->l('Twitter 链接'),
'name' => 'blocksocial_twitter',
'desc' => $this->l('你的官方 Twitter 账号。'),
),
array(
'type' => 'text',
'label' => $this->l('RSS 链接'),
'name' => 'blocksocial_rss',
'desc' => $this->l('你选择的 RSS 订阅源（你的博客、商店等）。'),
),
array(
'type' => 'text',
'label' => $this->l('YouTube 链接'),
'name' => 'blocksocial_youtube',
'desc' => $this->l('你的官方 YouTube 账号。'),
),
array(
'type' => 'text',
'label' => $this->l('Google+ 链接:'),
'name' => 'blocksocial_google_plus',
'desc' => $this->l('你的官方 Google+ 页面。'),
),
array(
'type' => 'text',
'label' => $this->l('Pinterest 链接:'),
'name' => 'blocksocial_pinterest',
'desc' => $this->l('你的官方 Pinterest 账号。'),
),
array(
'type' => 'text',
'label' => $this->l('Vimeo 链接:'),
'name' => 'blocksocial_vimeo',
'desc' => $this->l('你的官方 Vimeo 账号。'),
),
array(
'type' => 'text',
'label' => $this->l('Instagram 链接:'),
'name' => 'blocksocial_instagram',
'desc' => $this->l('你的官方 Instagram 账号。'),
),
array(
'type' => 'text',
'label' => $this->l('TripAdvisor 链接:'),
'name' => 'blocksocial_tripadvisor',
'desc' => $this->l('你的官方 TripAdvisor 账号。'),
),
),
'submit' => array(
'title' => $this->l('保存'),
)
),
),
);
列表 3-29. 在 renderForm() 方法的 $fields_form 变量中添加 TripAdvisor 字段
```

最后，为了能够在配置页面看到我们之前为每个社交链接设置的值，我们编辑 `getConfigFieldsValues()` 方法，添加 TripAdvisor 引用。（列表 3-30）

```php
public function getConfigFieldsValues()
{
return array(
'blocksocial_facebook' => Tools::getValue('blocksocial_facebook ', Configuration::get('BLOCKSOCIAL_FACEBOOK')),
'blocksocial_twitter' => Tools::getValue('blocksocial_twitter', Configuration::get('BLOCKSOCIAL_TWITTER')),
'blocksocial_rss' => Tools::getValue('blocksocial_rss', Configuration::get('BLOCKSOCIAL_RSS')),
'blocksocial_youtube' => Tools::getValue('blocksocial_youtube', Configuration::get('BLOCKSOCIAL_YOUTUBE')),
'blocksocial_google_plus' => Tools::getValue('blocksocial_google_plus', Configuration::get('BLOCKSOCIAL_GOOGLE_PLUS')),
'blocksocial_pinterest' => Tools::getValue('blocksocial_pinterest', Configuration::get('BLOCKSOCIAL_PINTEREST')),
'blocksocial_vimeo' => Tools::getValue('blocksocial_vimeo', Configuration::get('BLOCKSOCIAL_VIMEO')),
'blocksocial_instagram' => Tools::getValue('blocksocial_instagram', Configuration::get('BLOCKSOCIAL_INSTAGRAM')),
'blocksocial_tripadvisor' => Tools::getValue('blocksocial_tripadvisor', Configuration::get('BLOCKSOCIAL_TRIPADVISOR')),
);
}
列表 3-30. 修改后的 getConfigFieldsValues() 方法
```

现在我们已经完整编辑了 `blocksocial.php` 文件，接下来修改模块的前端部分。进入 `themes/your_theme/modules/blocksocial` 目录，打开 `blocksocial.tpl` 文件。（列表 3-31）

```smarty
{l s='关注我们' mod='blocksocial'}

{if $facebook_url != ''}{l s='Facebook' mod='blocksocial'}{/if}
{if $twitter_url != ''}{l s='Twitter' mod='blocksocial'}{/if}
{if $rss_url != ''}{l s='RSS' mod='blocksocial'}{/if}
{if $youtube_url != ''}{l s='YouTube' mod='blocksocial'}{/if}
{if $google_plus_url != ''}{l s='Google+' mod='blocksocial'}{/if}
{if $pinterest_url != ''}{l s='Pinterest' mod='blocksocial'}{/if}
{if $vimeo_url != ''}{l s='Vimeo' mod='blocksocial'}{/if}
{if $instagram_url != ''}{l s='Instagram' mod='blocksocial'}{/if}
{if $tripadvisor_url != ''}{l s='TripAdvisor' mod='blocksocial'}{/if}

列表 3-31. 修改后主题的 blocksocial.tpl 文件
```

对在 `displayFooter` 钩子上渲染的 Smarty 模板进行的修改非常简单；我们只需在后台设置了 TripAdvisor URL 的情况下，添加最后一个 li HTML 元素即可。

还需要最后一步才能使新的 TripAdvisor 链接生效；我们需要定义一个 CSS 规则，从我们新上传的 FontAwesome 字体包中加载 TripAdvisor 图标。为此，我们将编辑位于 `themes/your_theme/css` 目录下的 `global.css` 文件，添加列表 3-32 中的规则。

```css
.footer-container #footer #social_block ul li.tripadvisor a:before {
content: "\f262"; }
列表 3-32. 显示 TripAdvisor 图标的 CSS 规则
```

完成所有编辑后，我们可以访问 PS 后台，找到社交网络模块，并添加我们的 TripAdvisor 链接，如图 3-37 所示。

![A431671_1_En_3_Fig37_HTML.jpg](img/A431671_1_En_3_Fig37_HTML.jpg)

**图 3-37.** 在社交网络模块的配置页面中定义 TripAdvisor 链接

最后，我们现在可以在页脚中看到 TripAdvisor 链接以及其他社交链接了（图 3-38）。

![A431671_1_En_3_Fig38_HTML.jpg](img/A431671_1_En_3_Fig38_HTML.jpg)

**图 3-38.** 页脚中的 TripAdvisor 链接

尽管我们修改了社交网络模块以支持 TripAdvisor 链接，但我们也可以通过更改添加到 `global.css` 文件中的 CSS 规则中描述的内容属性，对任何其他社交网络进行同样的操作。

**注意：** content 属性用于通过 `:before` 和 `:after` 伪元素插入生成的内容。在列表 3-32 中，content 包含 TripAdvisor 字形图标的代码。你可以尝试更改代码来寻找一些新图标。



## 3-12. 修改 MyAccount 底部模块以显示“兴趣链接”列表

### 问题

你希望在页脚的 MyAccount 模块中添加一个静态的“兴趣链接”列表，用于展示你的业务或网站的相关链接。

### 解决方案

为了解决这个问题，我们需要编辑 `modules/blockmyaccountfooter/` 目录下的 `blockmyaccountfooter.tpl` 文件，如图 3-39 所示。

![A431671_1_En_3_Fig39_HTML.jpg](img/A431671_1_En_3_Fig39_HTML.jpg)

图 3-39. 添加“兴趣链接”列表的位置

思路是将这个链接列表放置在 MyAccount 模块和 Contact Infos 模块之间，如图 3-39 所示。

### 工作原理

以下是位于 `themes/your_theme/modules/blockmyaccountfooter` 目录下的 `blockmyaccountfooter.tpl` 文件的内容。(列表 3-33)

```
getPageLink('my-account', true)|escape:'html':'UTF-8'}" title="{l s='Manage my customer account' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My account' mod='blockmyaccountfooter'}

getPageLink('history', true)|escape:'html':'UTF-8'}" title="{l s='My orders' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My orders' mod='blockmyaccountfooter'}
{if $returnAllowed}getPageLink('order-follow', true)|escape:'html':'UTF-8'}" title="{l s='My merchandise returns' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My merchandise returns' mod='blockmyaccountfooter'}{/if}
getPageLink('order-slip', true)|escape:'html':'UTF-8'}" title="{l s='My credit slips' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My credit slips' mod='blockmyaccountfooter'}
getPageLink('addresses', true)|escape:'html':'UTF-8'}" title="{l s='My addresses' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My addresses' mod='blockmyaccountfooter'}
getPageLink('identity', true)|escape:'html':'UTF-8'}" title="{l s='Manage my personal information' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My personal info' mod='blockmyaccountfooter'}
{if $voucherAllowed}getPageLink('discount', true)|escape:'html':'UTF-8'}" title="{l s='My vouchers' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My vouchers' mod='blockmyaccountfooter'}{/if}
{$HOOK_BLOCK_MY_ACCOUNT}
{if $is_logged}getPageLink('index')}?mylogout" title="{l s='Sign out' mod='blockmyaccountfooter'}" rel="nofollow">{l s='Sign out' mod='blockmyaccountfooter'}{/if}
```

列表 3-33. `themes/your_theme/modules/blockmyaccountfooter` 目录下的 Blockmyaccountfooter.tpl 文件

我们将复制并粘贴 `<section>` HTML 元素，并将其中的 `col-sm-4` 类更改为 `col-sm-2`，以便将 MyAccount 模块占据的空间平分为两个相等的部分。(列表 3-34)

```
getPageLink('my-account', true)|escape:'html':'UTF-8'}" title="{l s='Manage my customer account' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My account' mod='blockmyaccountfooter'}

getPageLink('history', true)|escape:'html':'UTF-8'}" title="{l s='My orders' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My orders' mod='blockmyaccountfooter'}
{if $returnAllowed}getPageLink('order-follow', true)|escape:'html':'UTF-8'}" title="{l s='My merchandise returns' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My merchandise returns' mod='blockmyaccountfooter'}{/if}
getPageLink('order-slip', true)|escape:'html':'UTF-8'}" title="{l s='My credit slips' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My credit slips' mod='blockmyaccountfooter'}
getPageLink('addresses', true)|escape:'html':'UTF-8'}" title="{l s='My addresses' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My addresses' mod='blockmyaccountfooter'}
getPageLink('identity', true)|escape:'html':'UTF-8'}" title="{l s='Manage my personal information' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My personal info' mod='blockmyaccountfooter'}
{if $voucherAllowed}getPageLink('discount', true)|escape:'html':'UTF-8'}" title="{l s='My vouchers' mod='blockmyaccountfooter'}" rel="nofollow">{l s='My vouchers' mod='blockmyaccountfooter'}{/if}
{$HOOK_BLOCK_MY_ACCOUNT}
{if $is_logged}getPageLink('index')}?mylogout" title="{l s='Sign out' mod='blockmyaccountfooter'}" rel="nofollow">{l s='Sign out' mod='blockmyaccountfooter'}{/if}

Links of Interest

Internations
Trip Advisor
```

列表 3-34. 修改后的 `themes/your_theme/modules/blockmyaccountfooter` 目录下的 Blockmyaccountfooter.tpl 文件

现在，我们可以在 MyAccount 列表旁边看到新的链接部分，如图 3-40 所示。

![A431671_1_En_3_Fig40_HTML.jpg](img/A431671_1_En_3_Fig40_HTML.jpg)

图 3-40. 页脚中显示的“兴趣链接”列表

总之，本方案中的修改仅包括通过添加新的部分并调整其大小来更改模板布局。一般来说，这是一种解决当前问题的非常初级的方法；一种更好、更优雅的解决方案是像我们在前面的方案中那样创建一个模块，该模块提供为每个兴趣链接设置 URL 的可能性。

## 3-13. 通过添加产品组合来生成产品属性

### 问题

你希望为产品定义一组属性。

### 解决方案

PrestaShop 中的产品属性是通过组合来定义的。要为你的某个产品定义属性，请访问 PS 后台，转到 `Catalog->Products`，选择一个产品进行编辑；之后你会在左侧面板上看到“组合”选项卡。

### 工作原理

如果我们有一个属性 `A`，其值为 A1、A2、A3，以及第二个属性 `B`，其值为 B1 和 B2，那么这些属性的所有组合将是 `A1-B1`、`A1-B2`、`A2-B1`、`A2-B2`、`A3-B1` 和 `A3-B2`。手动生成所有组合，尤其是当你有大量属性时，可能非常困难；因此，PS 提供了一个称为产品组合生成器的工具（图 3-41）。

![A431671_1_En_3_Fig41_HTML.jpg](img/A431671_1_En_3_Fig41_HTML.jpg)

图 3-41. 组合部分

要使用此工具，我们首先找到“组合”选项卡顶部的“产品组合生成器”链接并单击它。此操作将带我们进入图 3-42 所示的属性生成器。

![A431671_1_En_3_Fig42_HTML.jpg](img/A431671_1_En_3_Fig42_HTML.jpg)

图 3-42. 属性生成器

属性生成器允许我们在左侧面板中选择我们想要组合的属性值，并为这些值分配价格影响。例如，如果你有一个名为“引导服务”的属性，并关联了值“是”和“否”，你可能希望为“是”这个值分配 10 美元的价格增量影响。

最后，要生成组合，请单击底部的“生成这些组合”按钮；你的产品属性将显示在产品页面上。如果你定义了任何价格影响，你会看到产品价格根据所选属性值而变化。

## 3-14. 将属性关联到产品而不进行组合

### 问题

你希望将属性分配给产品，但无需将每个属性都作为组合的一部分进行分配。

### 解决方案

当你有大量属性时，为它们生成每一种可能的组合在计算时间上可能非常昂贵。在这种情况下，你可能无法生成所有可能的组合，并且每次尝试这样做时都可能出现超时或资源限制错误。可以对 PrestaShop 进行自定义以解决此问题，并创建仅将一个属性关联到一个产品的可能性。此自定义需要我们编辑位于 `themes/your_theme/js` 文件夹中的 `ajax-cart.js` 和 `product.js` 文件。



### 工作原理

假设我们有一个服装类商品，希望将其关联到即将创建的 `Model` 属性，该属性包含许多可选值。

首先，我们需要在 PS 后台按照路径 `Catalog->Product Attributes`（商品目录->产品属性）创建该属性及其值，然后点击右上角的"添加新属性"按钮（图 3-43）。

![A431671_1_En_3_Fig43_HTML.jpg](img/A431671_1_En_3_Fig43_HTML.jpg)

图 3-43. 添加 Model 属性

我们为此属性添加的值将仅为 A 和 B。现在，让我们进入该服装类商品的"组合"标签页，从 `Model` 属性中添加 A 值。点击"组合"区域右下角的"新建组合"按钮，然后选择 `Model` 属性。在弹出的对话框中，选择 A 值，点击"添加"，最后点击"保存并停留"完成操作（图 3-44）。

![A431671_1_En_3_Fig44_HTML.jpg](img/A431671_1_En_3_Fig44_HTML.jpg)

图 3-44. 将 Model 属性添加为单一属性组合

现在，我们就能在组合页面中看到列出的 `Model` 属性，如图 3-45 所示。

![A431671_1_En_3_Fig45_HTML.jpg](img/A431671_1_En_3_Fig45_HTML.jpg)

图 3-45. 已添加的 Model 属性

根据您使用的 PS 版本不同，此操作对产品页面的影响也会有所不同。在旧版本中，该属性看似会被接受，但将产品加入购物车后，"购物车摘要"页面不会显示该属性的值，因此最终它不会被接受。在新版本中，当您只有一个单一属性组合，或组合与其余属性组合不相关时，会显示一条包含以下文字的消息："此产品不存在此组合。请选择其他组合。"（图 3-46）。

![A431671_1_En_3_Fig46_HTML.jpg](img/A431671_1_En_3_Fig46_HTML.jpg)

图 3-46. 产品组合不存在时显示的消息

现在，是时候对我们的 PS 网站进行必要的修改了，以便任何"独立"组合都能被添加到产品中，并显示在"购物车摘要"中。我们将从编辑 `themes/your_theme/js/product.js` 文件开始。

为了避免出现"此产品不存在此组合。请选择其他组合。"的消息，我们将编辑 `product.js` 文件中的 `findCombinations()` 函数（清单 3-35）。

```
// search the combinations' case of attributes and update displaying of availability, prices, ecotax, and image
function findCombination()
{
$('#minimal_quantity_wanted_p').fadeOut();
if (typeof $('#minimal_quantity_label').text() === 'undefined' || $('#minimal_quantity_label').html() > 1)
$('#quantity_wanted').val(1);
//create a temporary 'choice' array containing the choices of the customer
var choice = [];
var radio_inputs = parseInt($('#attributes .checked > input[type=radio]').length);
if (radio_inputs)
radio_inputs = '#attributes .checked > input[type=radio]';
else
radio_inputs = '#attributes input[type=radio]:checked';
$('#attributes select, #attributes input[type=hidden], ' + radio_inputs).each(function(){
choice.push(parseInt($(this).val()));
});
Listing 3-35. First Lines of findCombinations() Method in product.js File
```

前面代码中的 `choice` 数组包含了客户在产品页面上选择的所有属性值。我们将跳过添加独立属性的值。这样就不会收到任何消息，并且"添加到购物车"按钮也会正常显示。修改内容如清单 3-36 所示。

```
$('#attributes select, #attributes input[type=hidden], ' + radio_inputs).each(function(){
if (!$(this).attr('model')) {
choice.push(parseInt($(this).val()));
}
});
Listing 3-36. Modified Fragment of findCombinations() Method in product.js File
```

现在，我们将创建一个自定义字段（也命名为 Model），用于存放从 `Model` 属性中选择的值。当客户点击"添加到购物车"按钮时，`Model` 属性的内容将被保存在 Model 自定义字段中。这样，它就会被保存并显示在"购物车摘要"中，这正是我们当前的目标。

最后，我们将编辑 `themes/your_theme/js/modules/blockcart/ajax-cart.js` 文件；在第 270 行附近找到清单 3-37 中的代码。

```
add : function(idProduct, idCombination, addedFromProductPage, callerElement, quantity, whishlist){
if (addedFromProductPage && !checkCustomizations())
{
if (contentOnly)
{
var productUrl = window.document.location.href + '';
var data = productUrl.replace('content_only=1', '');
window.parent.document.location.href = data;
return;
}
Listing 3-37. First Lines of Add Function in ajax-cart.js File
```

我们假设您已经阅读并实现了秘诀 3-5；这是本秘诀的先决条件，也是其代码的一部分。

对 `ajax-cart.js` 文件的修改如清单 3-38 所示。

```
// Getting value from model attribute in product box
var model = $("#group_4 option:selected").text();
// Getting value from model attribute in product box
$(".customization_block_input").val(model);
// Code for saving custom fields
// Product Box Custom Form
$('#quantityBackup').val($('#quantity_wanted').val());
customAction = $('#customizationForm').attr('action');
$('body select[id^="group_"]').each(function() {
customAction = customAction.replace(new RegExp(this.id + '=\\d+'), this.id +'=' + this.value);
});
// ajax to product page with custom action
var customization_entries = $('#customizationForm').serialize();
$.ajax({
async:false,
type: 'POST',
data: customization_entries+ '&ajax=1',
dataType: 'json',
url: customAction
})
if (addedFromProductPage && !checkCustomizations())
{
Listing 3-38. Modification to ajax-cart.js File
```

首先，我们获取模型属性的值。即 `$("#group_4 option:selected").text()` 这行代码。`#group_4` 是 PS 分配给该字段的 ID，可以通过检查页面元素轻松看到（在 Chrome 中按 Ctrl + Shift + I，在 Firefox 中按 Q）。其次，我们将该值赋给 Model 自定义字段；同样，`.customization_block_input` 这个类名可以通过现今大多数浏览器都包含的页面检查器看到。其余的代码用于保存自定义字段。

点击"添加到购物车"按钮后，我们现在将在"购物车摘要"中看到与产品关联的 `Model` 属性（图 3-47）。

![A431671_1_En_3_Fig47_HTML.jpg](img/A431671_1_En_3_Fig47_HTML.jpg)

图 3-47. 添加到产品并显示在购物车摘要中的 Model 属性

为了获得更好的视觉效果，您可以使用 CSS 编辑模块隐藏整个自定义表单。这样，客户就不会在产品页面上看到这个表单，整个过程对他们来说也会显得更简洁。

### 总结

在本章中，我们介绍了多种秘诀，让我们能够根据各种可能的需求来改造 PS 前端。我们创建了一个客户评价模块，并调整了页面布局和滑块，使其更现代、更精致。我们还自定义了电子邮件模板。在第 5 章中，我们将深入探讨 PS 中类和控制器这一有趣的话题。



