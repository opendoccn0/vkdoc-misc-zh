# 2. 模块开发

模块是 PrestaShop 允许我们修改或添加网站功能的方式。我们可以找到完成在线支付（Stripe、PayPal 等）的模块，增强或更改前端功能（如滑块和顶部菜单），或者彻底改变原始的 PS 理念，将其转变为一个预订网站、旅行社等。在 PrestaShop 首页上，您看到的大多数组件（滑块、搜索框、顶部菜单、热门商品列表等）都是可以自定义、启用或禁用的模块。

当您需要为 PS 网站添加某些功能时，通常有两种选择。您可以找到并购买提供所需功能的模块，也可以自己开发。在本章中，我们将介绍各种操作指南，帮助您完成以下任务：

- 创建一个显示在页眉处的 Hello World PS 模块
- 定位您的模块
- 移植您的模块
- 创建您自己的钩子
- 为您的模块添加配置链接
- 创建一个 YouTube 模块
- 在模块安装期间使用 SQL 查询配置您的 PS 站点
- 创建一个在订单确认后发送电子邮件通知的模块
- 为订单邮件通知添加更多信息
- 通过模块更改 CSS 样式

注意

如果您想要更改模块在 PS 站点上的外观，可以按照路径`theme_folder/modules/your_module`编辑与当前主题文件夹关联的 `.tpl` Smarty 文件。

## 2-1. 创建一个显示在页眉处的 Hello World PS 模块

### 问题

您想创建一个模块，在安装后于页眉处显示“Hello World”。

### 解决方案

所有模块都位于 PrestaShop 安装包根目录下名为 modules 的文件夹中。它们由各种文件组成，所有这些文件都包含在路径`modules/your_module_name`下的文件夹中，模块的所有文件都应位于此处。每个模块都必须包含以下三个文件：

1.  `config.xml`：缓存配置文件  
2.  `logo.png`（适用于 PS 1.5+）、`logo.jpg` 或 `logo.gif`（适用于 PS 1.4）：代表后台中模块的图标文件。如果模块同时适用于 1.4 和 1.5+ 版本，则必须包含 `logo.png` 和 `logo.gif`。尺寸应为 16x16 像素。  
3.  `your_module_name.php`：主要的 PHP 文件。它必须与模块文件夹的名称相同，并处理大部分处理过程。

`config` 文件在安装模块时由 PS 自动生成，因此您无需担心它。这样一来，在模块开发过程中，我们需要创建或包含的文件就只剩两个了。



### 工作原理

首先，在你的 PS 软件包根目录下的 `modules` 文件夹中创建一个 `helloworld` 文件夹。接着，创建主 PHP 文件（`helloworld.php`）和模块的图标（`logo.gif`），如图 2-1 所示。

![A431671_1_En_2_Fig1_HTML.jpg](img/A431671_1_En_2_Fig1_HTML.jpg)

图 2-1. `helloworld` 模块的文件

所有模块都以一个简单的常量测试开始，该测试用于验证作为 CMS 处理文件的 PrestaShop 是否存在（清单 2-1）；这可以防止恶意访问者直接加载它们并最终获取代码。

```
<?php
if(!defined('PS_VERSION_'))
exit;
清单 2-1.
检查 PS 常量
```

模块本身是一个继承自 `PS Module` 类的 `PHP` 类（清单 2-2）；名称必须采用驼峰式写法，并且必须与文件夹名称相同。通常，你的模块可以继承自 `Module` 类或它的任何专门子类（例如 `PaymentModule`、`ModuleGraph` 等）。

```
<?php
if(!defined('_PS_VERSION_'))
exit;
class HelloWorld extends Module {
}
清单 2-2.
声明模块的类
```

> **注意**  
> 模块的文件夹名称与模块名称相同，且不能包含空格——仅限字母数字字符、连字符和下划线（全部小写）。

现在是时候开始填充 `HelloWorld` 类了。我们首先创建构造函数（清单 2-3）。

```
class HelloWorld extends Module {
public function __construct()
{
$this->name = 'helloworld';
$this->tab = 'front_office_features';
$this->version = '1.0.0';
$this->author = 'Arnaldo Perez Castano';
$this->need_instance = 0;
$this->ps_versions_compliancy = array('min' => '1.6', 'max' => _PS_VERSION_);
$this->bootstrap = true;
parent::__construct();
$this->displayName = $this->l('Hello World');
$this->description = $this->l('Display Hello World text');
$this->confirmUninstall = $this->l('Are you sure you want to uninstall?');
if (!Configuration::get('HELLOWORLD_NAME'))
$this->warning = $this->l('No name provided');
}
}
清单 2-3.
类构造函数
```

在构造函数中，我们为 `Module` 类的几个属性定义值。

- `name`：必须与模块的文件夹名称相同，使用小写并遵循相同规则。
- `tab`：后台 -> 模块中会包含此模块的版块。由于我们正在创建一个前端模块，因此我们的版块是 `front_office_features`。
- `version`：模块版本，为字符串类型。
- `author`：模块作者，为字符串类型。
- `need_instance`：表示在后台显示“模块”页面时是否需要加载模块的类。值为 `0` 表示关闭；值为 `1` 表示开启。它通常为那些必须在“模块”页面显示警告消息的模块开启；无正当理由保持开启可能会导致加载“模块”页面时消耗更多时间。
- `ps_versions_compliancy`：指示与模块兼容的 PrestaShop 版本。
- `bootstrap`：指示模板文件是否与 PrestaShop 1.6 的 bootstrap 兼容。

现在，这个模块应该会出现在 PS 后台的“模块”页面中，如图 2-2 所示。我们通过调用父类的构造函数（`Module` 类）来继续开发过程。此调用必须在创建 `$this->name` 变量之后、调用翻译方法 `$this->l()` 之前进行。

![A431671_1_En_2_Fig2_HTML.jpg](img/A431671_1_En_2_Fig2_HTML.jpg)

图 2-2. 后台中的 `HelloWorld` 模块

调用父类构造函数后，我们设置一组字符串，这些字符串将用于消息或直接在 PrestaShop 中显示文本。

- `displayName`：在后台模块列表中显示的名称。
- `description`：模块的描述，显示在后台的模块列表中。
- `confirmUninstall`：卸载模块前出现的消息。

为了能够从模块列表中安装我们的模块，我们需要在与类构造函数相同的层级定义 `install()` 和 `uninstall()` 方法。通过这些布尔方法，我们可以决定管理员安装或卸载某个模块时会发生什么。我们现在保持简单，仅加入对父类 `install()` 和 `uninstall()` 方法的调用，并在前一种情况下将模块注册到 `top` 钩子（清单 2-4）。如果某一步失败，模块将无法安装。

```
public function install() {
if (!parent::install() ||
!$this->registerHook('top'))
return false;
return true;
}
public function uninstall() {
if (!parent::uninstall())
return false;
return true;
}
清单 2-4.
安装和卸载方法

```

我们将在本章中进一步了解 PS 钩子。目前，我们只需要知道，将模块挂载到钩子上相当于拥有一个通道，可以在特定时刻或位置（例如，在显示页眉（`top`）时、在加载左栏时、在主页中心等）向你的站点插入一些代码。

考虑到我们已经将模块附加到了 `top` 钩子上，我们只需定义模块启用时要执行的代码即可（清单 2-5）。

```
public function hookTop($params){
global $smarty;
return $this->display(__FILE__, 'helloworld.tpl');
}
清单 2-5.
Top 钩子方法
```

钩子方法的名称以 `hook` 前缀开头，后跟钩子本身的名称，此处为 `top`。PrestaShop 使用 Smarty 网络模板系统在 `.tpl` 文件中添加逻辑、循环和变量，这些文件最终会被渲染为 HTML 页面。为了与 Smarty 交互，我们定义了全局变量 `$smarty`。然后，`display()` 方法返回模板文件 `helloworld.tpl` 的内容，该文件代表了模块的可视化部分（清单 2-6）。

```
 Hello World 
 havanaclassicartour.com 

清单 2-6.
Helloworld.tpl Smarty 文件
```

现在，我们可以通过点击“安装”按钮来继续安装模块，如图 2-3 所示。

![A431671_1_En_2_Fig3_HTML.jpg](img/A431671_1_En_2_Fig3_HTML.jpg)

图 2-3. 安装模块的按钮

点击“安装”按钮后，会弹出一条警告消息，要求我们确认该模块是可信的。根据 PrestaShop 的规定，只有来自其官方市场（`addons.prestashop.com`）或合作伙伴市场的模块才是可信的。由于我们自己正在开发这个模块并知道它是可靠的，因此我们将点击“继续安装”按钮来完成模块的安装（图 2-4）。

![A431671_1_En_2_Fig4_HTML.jpg](img/A431671_1_En_2_Fig4_HTML.jpg)

图 2-4. 模块已安装

安装完成后，我们可以看到模块显示在页眉上，如图 2-5 所示。

![A431671_1_En_2_Fig5_HTML.jpg](img/A431671_1_En_2_Fig5_HTML.jpg)

图 2-5. 模块显示在页眉上

在这个方案中，我们学习了如何创建一个在页眉上显示“Hello World”文本的简单模块。模块使我们可以添加功能并配置 PS，而无需修改任何核心文件，从而使我们的商店更加灵活且易于扩展。

## 2-2. 模块的定位

### 问题

你想更改模块的显示位置或顺序。

### 解决方案

要更改模块的显示顺序，你需要访问 PS 后台，然后进入 `(模块和服务)->位置`。例如，让我们尝试将我们在上一个方案中刚刚创建的 Hello World 模块从一个位置移动到另一个位置。



### 工作原理

在 `Positions`（位置）页面中，我们在右侧的“Search for a hook”（搜索挂钩）文本框中输入“top”。请记住，这是我们挂载模块的挂钩。找到它后，将其向上拖动并置于 `Cart Block`（购物车区块）模块之下（图 2-6）。

![A431671_1_En_2_Fig6_HTML.jpg](img/A431671_1_En_2_Fig6_HTML.jpg)

图 2-6. 在 `Positions` 页面上定位 `Hello World` 模块

现在，重新加载你的 PS 首页，你会看到“Hello World”文本显示在另一个位置，如图 2-7 所示。

![A431671_1_En_2_Fig7_HTML.jpg](img/A431671_1_En_2_Fig7_HTML.jpg)

图 2-7. 改变位置后的模块

模块以线性形式排列，因此你可以想象它们排成一排，并由你的模块的前驱和后继来定义它在队列中的位置。在前面的例子中，我们将 `Hello World` 模块设置在 `Cart Block` 模块之后、`Top Horizontal Menu`（顶部横向菜单）之前。这正是它在头部区域的位置——位于 `Reservations`（预订）按钮（`Cart`）之后、`Top Menu`（顶部菜单）之前。

从视觉上看，`Cart Block` 似乎位于 `Hello World` 模块之后，但实际情况并非如此。`top` 挂钩中的模块虚拟队列起始于 Logo，接着是 `Contact/User Info`（联系/用户信息）模块、`Cart Block` 模块、`Hello World` 模块，最后是 `Top Menu Module`（顶部菜单模块）。

## 2-3. 移植你的模块

### 问题

你想要移植一个模块，将其挂载到另一个挂钩上。

### 解决方案

移植模块是一个将其从一个挂钩移动到另一个挂钩的过程。完成此任务需要先取消挂载你的模块，再将其挂载到新的挂钩上。

### 工作原理

首先，我们需要取消挂载要移植的模块（图 2-8）。这在后台管理界面中完成，路径为 `(Modules and services)->Positions`（模块和服务 -> 位置），然后搜索我们的模块并编辑对应的条目。

![A431671_1_En_2_Fig8_HTML.jpg](img/A431671_1_En_2_Fig8_HTML.jpg)

图 2-8. 取消挂载模块

取消挂载模块后，点击 `Positions` 页面右上角的 `Transplant`（移植）模块按钮，如图 2-9 所示。

![A431671_1_En_2_Fig9_HTML.jpg](img/A431671_1_En_2_Fig9_HTML.jpg)

图 2-9. `Transplant a module`（移植模块）按钮

在 `Transplant` 页面上，我们找到要移植的模块（图 2-10），本例中是 `Hello World`，并指定需要挂载到的挂钩。

![A431671_1_En_2_Fig10_HTML.jpg](img/A431671_1_En_2_Fig10_HTML.jpg)

图 2-10. 将 `Hello World` 模块移植到 `top` 挂钩

在此页面上，你还可以选择指定一个以逗号分隔的文件列表，在这些文件中禁止显示所选模块，如图 2-11 所示。

![A431671_1_En_2_Fig11_HTML.jpg](img/A431671_1_En_2_Fig11_HTML.jpg)

图 2-11. 指定不显示该模块的文件

点击 `Save`（保存）按钮后，我们将看到 `Hello World` 模块恢复到它所挂载的挂钩上，移植过程完成。

## 2-4. 创建你自己的挂钩

### 问题

你想要创建自己的挂钩，以便模块可以挂载到它上面。

### 解决方案

挂钩可分为两大类——可视化挂钩和动作挂钩。

当“挂载”到可视化挂钩时，你可以在模板中声明该挂钩的位置显示内容。例如，我们在 `Hello World` 模块中使用的 `top` 挂钩，与页面头部声明的变量 `$HOOK_TOP` 绑定，因此其可视化内容会显示在那里（清单 2-7）。

```
{if isset($HOOK_TOP)}
{$HOOK_TOP}
{/if}
```

清单 2-7. 声明了 `Top Hook` 的 `header.tpl` 模板文件片段

另一方面，动作挂钩仅在 PS 执行的特定时刻运行模块的代码。这类挂钩通常包含在控制器和类中，用于处理它们可能返回的任何数据。例如，`cart` 挂钩会在创建或更新购物车后立即在 `Cart.php` 类中执行，而 `authentication.php` 中的 `createAccount` 挂钩则在创建客户账户后立即被调用。



### 工作原理

`Module` 类中的 `hookExec()` 函数负责执行钩子，具体来说就是我们创建的 `hookNameofHook()` 函数。如果存在可视化钩子，那么一个名为 `$HOOK_NAMEOFHOOK` 的 Smarty 变量将包含其模板代码（见 2-8）；我们稍后会在 `.tpl` 文件中使用它来显示模块。

```
$this->context->smarty->assign(array('HOOK_NAMEOFTHEHOOK'=>Hook::exec('nameofthehook')));
代码清单 2-8. 分配 Smarty 变量 HOOK_NAMEOFTHEHOOK
```

现在，让我们开始开发一个钩子，它将允许我们在首页 `index.tpl` 中定义的位置显示模块。第一步是安装我们的新钩子。

安装过程将集成到 Hello World 模块中，它包括一个向 PS 数据库的钩子表（Hook Table）中添加一行数据的方法。执行此任务的方法是 `addHook()`，它继承自 `Module` 类（见 2-9）。

```
protected function addHook() {
// 检查模块是否已存在
$exists = Db::getInstance()->getRow('
SELECT name
FROM '._DB_PREFIX_.'hook
WHERE name = "homepage"
');
// 如果不存在
if (!$exists) {
$query = "INSERT INTO "._DB_PREFIX_."hook (`name`, `title`, `description`) VALUES ('homepage', 'HomePage', 'Hooks in the homepage');";
if(Db::getInstance()->Execute($query))
return true;
else
return false;
}
else return true;
}
代码清单 2-9. 将钩子添加到数据库的函数
```

该方法会检查是否已存在同名模块；如果不存在，则通过 SQL 查询中的插入语句将模块添加到数据库。

> **注意**
> 如果你已从之前的步骤中安装了 Hello World 模块，你需要先卸载它，然后重新安装，以便执行 `addHook()` 函数并在数据库中创建钩子。

现在我们需要定义当我们的新钩子被调用时将要执行的方法（见 2-10）。

```
public function hookHomePage($params)
{
global $smarty;
return $this->display(__FILE__, 'helloworld.tpl');
}
代码清单 2-10. 附加到新钩子的方法
```

然后我们需要重写位于 `controllers/front/` 目录下的 `IndexController`。我们修改 `initContent()` 方法，为其分配 Smarty 变量 `$HOOK_HOMEPAGE`（见 2-11）。

> **注意**
> 重写是 PS 将核心文件替换为放置在包根目录下 override 文件夹中另一个文件的过程。该文件的路径必须与原文件的结构完全相同。例如，`IndexController.php` 文件将被重写在 `override\controllers\front` 文件夹中。

```
public function initContent()
{
parent::initContent();
$this->addJS(_THEME_JS_DIR_.'index.js');
$this->context->smarty->assign(array('HOOK_HOME'=> Hook::exec('displayHome'),
'HOOK_HOME_TAB' => Hook::exec('displayHomeTab'),
'HOOK_HOME_TAB_CONTENT' => Hook::exec('displayHomeTabContent'),
'HOOK_HOMEPAGE' => Hook::exec('homepage'),
));
$this->setTemplate(_PS_THEME_DIR_.'index.tpl');
}
代码清单 2-11. 分配了 Smarty 变量的 initContent() 方法
```

最后，我们只需要在 `index.tpl` 模板文件中定义放置 Smarty 变量的位置。在我们的示例中，我们将其设置在页脚附近，如 2-12 所示。前端的结果如图 2-12 所示。

![A431671_1_En_2_Fig12_HTML.jpg](img/A431671_1_En_2_Fig12_HTML.jpg)

图 2-12. 模块绑定到首页的新钩子上

```
{$HOOK_HOMEPAGE}

{if isset($HOOK_HOME) && $HOOK_HOME|trim}

{$HOOK_HOME}

{/if}
代码清单 2-12. Index.tpl 模板文件
```

在本节中，我们展示了如何从头开始创建一个新钩子。请注意，也可以不需要中间模块，直接使用 `phpMyAdmin` 和 `addHook()` 函数中应用的 `INSERT` SQL 语句将钩子添加到数据库。

> **注意**
> 如果显示模块时遇到任何问题，请前往 `偏好设置（Preferences）->性能（Performance）` 并清除缓存；也可以尝试重新安装该模块。

## 2-5. 为模块添加配置链接

### 问题

你想为模块添加一个“配置（Configure）”链接，允许用户对其进行自定义。

### 解决方案

在某些时候，你可能已经在模块列表中每一行的右侧看到过“配置（Configure）”链接。如果你想为你的模块添加该链接，那么你需要在主类中实现 `getContent()` 方法。在本节中，我们将修改 Hello World 模块的代码，以便当用户在后台按下“配置（Configure）”链接时，可以自定义其显示的文本。



### 工作原理

首先，我们在 `HelloWorld` 类的构造函数中添加一个文本变量；我们将用它作为数据库中保存模块文本的字段名称（清单 2-13）。

```
public function __construct()
{
$this->name = 'helloworld';
$this->tab = 'front_office_features';
$this->version = '1.0.0';
$this->text = 'mod_text';
$this->author = 'Arnaldo Perez Castano';
$this->need_instance = 0;
$this->ps_versions_compliancy = array('min' => '1.6', 'max' => _PS_VERSION_);
$this->bootstrap = true;
parent::__construct();
$this->displayName = $this->l('Hello World');
$this->description = $this->l('Display Hello World text');
$this->confirmUninstall = $this->l('Are you sure you want to uninstall?');
}
```
*清单 2-13. 包含新文本变量的构造函数*

接下来，我们定义 `getContent()` 方法（清单 2-14）。

```
public function getContent()
{
if (Tools::isSubmit('submit'))
{
Configuration::updateValue($this->text, Tools::getValue('our_message'));
}
$this->displayForm();
return $this->_html;
}
```
*清单 2-14. `getContent()` 方法*

定义 `getContent()` 方法后，我们就能在模块列表中对应模块行的右侧看到“配置”链接（图 2-13）。

![A431671_1_En_2_Fig13_HTML.jpg](img/A431671_1_En_2_Fig13_HTML.jpg)

*图 2-13. 带有“配置”链接的模块*

当我们点击“配置”链接时，`getContent()` 方法是第一个被调用的方法。因此，它是更新通过配置页面表单提交的任何值的正确位置。这就是方法内部 `if` 语句的用途。检查是否提交了表单，如果是，则用我们稍后将展示的表单中名为 `our_message` 字段的值来更新数据库中的值。

`displayForm()` 方法如清单 2-15 所示。

```
private function displayForm()
{
$this->_html .= '

'.$this->l('Hello World Message').'

l('Update').'" class="button" />
';
}
```
*清单 2-15. `displayForm()` 方法*

如果我们现在点击“配置”链接，我们将被带到 Hello World 模块的配置页面，如图 2-14 所示。

![A431671_1_En_2_Fig14_HTML.jpg](img/A431671_1_En_2_Fig14_HTML.jpg)

*图 2-14. Hello World 模块的配置页面*

> **注意：** `Configuration` 对象是 PrestaShop 的原生对象，作为开发者和数据库之间的中间层。它与 `ps_configuration` 表交互，并通过使用不同方法在 PS 数据库中存储设置来简化模块设置管理，从而无需编写 SQL 查询。

要获取保存在模块配置页面中的值，我们需要通过 `hookTop` 方法使用 Smarty 变量将其链接到模板文件。修改如清单 2-16 所示。

```
public function hookTop($params)
{
global $smarty;
$smarty->assign(
array(
'msg' => Configuration::get($this->text.'_message'),
)
);
return $this->display(__FILE__, 'helloworld.tpl');
}
```
*清单 2-16. 对 `hookTop` 方法的修改*

我们还需要修改 `helloworld.tpl` 文件，以显示包含从数据库获取的值的 `$msg` Smarty 变量（清单 2-17）。

```
 {$msg} 
 havanaclassicartour.com 
```
*清单 2-17. 对 `helloworld.tpl` 文件的修改*

最后，我们通过保存文本“Hello Arnaldo, HDE and HCCT (Havana Classic Car Tour)”并验证它稍后是否显示在主页上来测试我们新的配置页面，如图 2-15 所示。

![A431671_1_En_2_Fig15_HTML.jpg](img/A431671_1_En_2_Fig15_HTML.jpg)

*图 2-15. Hello World 模块的配置页面*

> **注意：** `Configuration::get('variable')` 方法从数据库中检索由“variable”标识的值。`Configuration::updateValue('variable', $v)` 用 `$v` 的值更新一个已有的数据库变量。如果该变量不存在，则会以 `$v` 作为其值创建该变量。

## 2-6. 创建 YouTube 模块

### 问题

你想创建一个模块，允许你在主页上显示 YouTube 视频，并定义要显示哪个视频。

### 解决方案

如果你正在创业，那么你很可能会创建一个 YouTube 频道，其中包含与你的服务或产品相关的多个视频。创建这样一个频道并添加有助于让人们对你业务产生兴趣的视频是一种常见做法。要创建 YouTube 模块，我们将利用在前面的技巧中学到的一系列技能（创建模块、配置链接、自定义钩子）。



### 工作原理

为了简化开发流程，我们将复制刚刚创建的 `helloworld` 模块文件夹，并将其重命名为 `youtube`，通过将所有 `HelloWorld` 引用更改为 `YouTube`，将其转换为所需的模块。其文件结构应类似于图 2-16。

![A431671_1_En_2_Fig16_HTML.jpg](img/A431671_1_En_2_Fig16_HTML.jpg)

图 2-16. YouTube 模块的文件结构

主 `PHP` 类的代码如代码清单 2-18 所示。

```php
class YouTube extends Module {
public function __construct()
{
$this->name = 'youtube';
$this->tab = 'front_office_features';
$this->version = '1.0.0';
$this->author = 'Arnaldo Perez Castano';
$this->need_instance = 0;
$this->ps_versions_compliancy = array('min' => '1.6', 'max' => _PS_VERSION_);
$this->bootstrap = true;
parent::__construct();
$this->displayName = $this->l('YouTube');
$this->description = $this->l('Display YouTube videos');
$this->confirmUninstall = $this->l('Are you sure you want to uninstall?');
}
public function install()
{
if (!parent::install() ||
!$this->registerHook('homepage'))
return false;
return true;
}
public function uninstall()
{
if (!parent::uninstall())
return false;
return true;
}
public function hookHomePage($params)
{
global $smarty;
$smarty->assign(
array(
'link' => Configuration::get('youtube_link'),
)
);
return $this->display(__FILE__, 'youtube.tpl');
}
protected function addHook() {
// 检查模块是否存在
$exists = Db::getInstance()->getRow('
SELECT name
FROM '._DB_PREFIX_.'hook
WHERE name = "homepage"
');
// 如果不存在
if (!$exists) {
$query = "INSERT INTO "._DB_PREFIX_."hook (`name`, `title`, `description`) VALUES ('homepage', 'HomePage', 'Hooks in the homepage');";
if(Db::getInstance()->Execute($query))
return true;
else
return false;
}
else return true;
}
public function getContent()
{
if (Tools::isSubmit('submit'))
{
Configuration::updateValue('youtube_link', Tools::getValue('our_link'));
}
$this->displayForm();
return $this->_html;
}
private function displayForm()
{
$this->_html .= '

'.$this->l('YouTube video link').'

l('Save').'" class="button" />
';
}
}
```

代码清单 2-18. YouTube 模块主类

模板文件将添加一个 `iframe` HTML 标签，其中 `$link` Smarty 变量将用于设置我们 YouTube 视频的链接（代码清单 2-19）。

```smarty
 YouTube Video 
```

代码清单 2-19. YouTube 模块的模板文件

现在，我们可以通过点击“安装”按钮来继续安装我们的 YouTube 模块（图 2-17）。请记住，我们并没有明确提及有关我们模块所挂钩的主页钩子，但请注意，您需要定义将 `$HOMEPAGE` Smarty 钩子变量放在何处，以便将视觉内容链接到 PrestaShop。在我们的案例中，我们在 `index.tpl` 文件中靠近页脚的位置定义了此变量。

![A431671_1_En_2_Fig17_HTML.jpg](img/A431671_1_En_2_Fig17_HTML.jpg)

图 2-17. YouTube 模块已安装

我们在模块的配置页面中设置所需的链接，如图 2-18 所示。

![A431671_1_En_2_Fig18_HTML.jpg](img/A431671_1_En_2_Fig18_HTML.jpg)

图 2-18. 在配置页面中设置 YouTube 视频链接

最后，我们可以看到视频显示在主页上。

> **注意**：如果您的模块附加到了顶部钩子而非主页钩子，您始终可以使用技巧 2-3 对其进行移植，并将其移动到正确的位置。

## 2-7\. 在模块安装期间使用 SQL 查询配置 PS 站点

### 问题

您希望在模块安装过程中执行 SQL 查询。

### 解决方案

为实现此行为，我们将选择目前所见的任一模块，并修改其 `install()` 方法。我们还将向主 PHP 类中添加一个常量变量，用于引用包含所有查询的 `.sql` 文件。

### 工作原理

首先，我们通过简单地将以下代码行作为类属性添加来创建一个常量变量：

```php
const INSTALL_SQL_FILE = 'install.sql';
```

此变量将保存包含所有查询的 SQL 文件的名称；在本例中，文件名为 `install.sql`（图 2-19）。

![A431671_1_En_2_Fig19_HTML.jpg](img/A431671_1_En_2_Fig19_HTML.jpg)

图 2-19. SQL 文件必须与 Logo 位于同一层级

`install.sql` 文件包含一组由 PS 配置组成的查询。第一条语句创建一个名为“存款”的特定价格规则，第二条设置订单处理类型为“单页结账”，第三条设置注册流程为“仅创建账户”，第四条允许订购缺货产品，最后一条指示 PS 不显示产品数量（代码清单 2-20）。

```sql
INSERT INTO `DBNAME_`.`PREFIX_specific_price_rule` (`id_specific_price_rule`, `name`, `id_shop`, `id_currency`, `id_country`, `id_group`, `from_quantity`, `price`, `reduction`, `reduction_type`, `from`, `to`)
VALUES (NULL, 'Deposit', '1', '0', '0', '0', '1', -1.00, '50.00', 'percentage', '', '');
UPDATE `DBNAME_`.`PREFIX_configuration` SET `value` = '1' WHERE `PREFIX_configuration`.`name` = 'PS_ORDER_PROCESS_TYPE';
UPDATE `DBNAME_`.`PREFIX_configuration` SET `value` = '0' WHERE `PREFIX_configuration`.`name` = 'PS_REGISTRATION_PROCESS_TYPE';
UPDATE `DBNAME_`.`PREFIX_configuration` SET `value` = '1' WHERE `PREFIX_configuration`.`name` = 'PS_ORDER_OUT_OF_STOCK';
UPDATE `DBNAME_`.`PREFIX_configuration` SET `value` = '0' WHERE `PREFIX_configuration`.`name` = 'PS_DISPLAY_QTIES';
UPDATE `DBNAME_`.`PREFIX_configuration` SET `value` = '0' WHERE `PREFIX_configuration`.`name` = 'PS_CONDITIONS';
UPDATE `DBNAME_`.`PREFIX_configuration` SET `value` = '0' WHERE `PREFIX_configuration`.`name` = 'PS_SHIPPING_HANDLING';
```

代码清单 2-20. `install.sql` 文件中的配置查询

通过这种方式，我们可以配置 PS，而无需真正访问后台，只需浏览数据库并进行必要的更改即可；显然，后台操作更友好。

> **注意**：配置对象也可以用来配置您的 PrestaShop 站点。可以使用 `get` 方法访问变量，换句话说，`Configuration::get('PS_SHOP_EMAIL')` 会为您提供主要的联系邮箱地址。

最后，加载 `.sql` 文件并执行其中所有查询的 `install()` 方法如代码清单 2-21 所示。

```php
public function install()
{
if (!file_exists(dirname(__FILE__).'/'.self::INSTALL_SQL_FILE))
return false;
else if (!$sql = Tools::file_get_contents(dirname(__FILE__).'/'.self::INSTALL_SQL_FILE))
return false;
$sql = str_replace(array('PREFIX_',  'DBNAME_'), array(_DB_PREFIX_, _DB_NAME_), $sql);
$sql = preg_split("/;\s*[\r\n]+/", $sql);
foreach ($sql as $query) {
if ($query) {
if (!Db::getInstance()->execute(trim($query)))
return false;
}
}
if (!parent::install())
return false;
return true;
}
```

代码清单 2-21. `Install()` 方法

该方法首先检查 `install.sql` 文件是否存在于模块的根文件夹中；如果存在，则检查文件是否不为空，并将其内容放入 `$sql` 变量中。

文件中的每个 `PREFIX_` 或 `DBNAME_` 字符串在 `$sql` 变量中分别替换为 `_DB_PREFIX_` 和 `_DB_NAME_`。

> **注意**：`_DB_PREFIX_` 变量指的是 PS 数据库表前缀，通常是 `ps_`，而 `_DB_NAME_` 指的是 PS 数据库名称。这些值可以在 PS 包根目录下 config 文件夹中的 `settings.inc.php` 文件中定义。

我们使用字符 `("/;\s*[\r\n]+/")` 作为分隔符，将 `$sql` 字符串拆分为不同的子字符串。最后，执行每个查询，并在最后按照惯例调用父级的 install 方法。

## 2-8\. 用于在订单确认后发送电子邮件通知的模块



### 问题

你希望创建一个模块，能在订单确认时通过电子邮件通知你及其他相关人员。

### 解决方案

针对此问题，我们提供的解决方案是创建一个 `OrderEmail` 模块，通过添加合适的电子邮件地址作为收件人进行配置，并将其挂载到 `displayOrderConfirmation` 钩子上。

### 实现原理

首先，我们将复制本章中一直在创建的同一模块结构（图 2-20）。

![A431671_1_En_2_Fig20_HTML.jpg](img/A431671_1_En_2_Fig20_HTML.jpg)

图 2-20. 模块文件结构

类名及其构造函数如代码清单 2-22 所示。

```php
class OrderEmail extends Module {
public function __construct()
{
$this->name = 'orderemail';
$this->tab = 'emailing';
$this->version = '1.0.0';
$this->author = 'Arnaldo Perez Castano';
$this->need_instance = 0;
$this->ps_versions_compliancy = array('min' => '1.6', 'max' => _PS_VERSION_);
$this->bootstrap = true;
parent::__construct();
$this->displayName = $this->l('Order Email');
$this->description = $this->l('Send email notifications after order confirmation');
$this->confirmUninstall = $this->l('Are you sure you want to uninstall?');
}
}
```

代码清单 2-22. 类构造函数

请注意，在代码清单 2-22 中，我们将模块在后台归属的选项卡进行了更改；到目前为止我们一直使用前端功能，现在切换到了电子邮件发送。因此，该模块将显示在“电子邮件与短信”部分。

在 `install()` 方法中，我们现在注册到 `displayOrderConfirmation` 钩子（代码清单 2-23）。

```php
public function install()
{
if (!parent::install() ||
!$this->registerHook('displayOrderConfirmation'))
return false;
return true;
}
```

代码清单 2-23. 安装方法

为了配置我们的模块，我们实现了 `getContent()` 和 `displayForm()` 方法（代码清单 2-24）。

```php
public function getContent()
{
if (Tools::isSubmit('submit'))
{
Configuration::updateValue('emails', Tools::getValue('csv'));
}
$this->displayForm();
return $this->_html;
}
private function displayForm()
{
$this->_html .= '
<div>
<label>'.$this->l('Email addresses to send notification email').'</label>
<div class="margin-form">
<input type="text" name="csv" value="'.Configuration::get('emails').'" />
<input type="submit" name="submit" value="'.$this->l('Save').'" class="button" />
</div>
</div>';
}
```

代码清单 2-24. `getContent()` 和 `displayForm()` 方法

我们建议包含所有电子邮件地址的文本字段采用逗号分隔值（CSV）字符串类型（例如，`arnaldo.skywalker@gmail.com`、`michael@yahoo.com` 和 `luis@gmx.com`）。这样做可以使我们的模块更具通用性。为了保持简单，我们将假设仅通过后台提交一个电子邮件地址；更通用的实现作为练习留给读者（代码清单 2-25）。

```php
public function hookdisplayOrderConfirmation($params)
{
$email = Configuration::get('emails');
mail ($email , 'New Order' , 'HCCT order');
}
```

代码清单 2-25. `hookdisplayOrderConfirmation()` 方法

在最后一个方法中，我们获取保存在模块配置页面中的电子邮件地址，并使用 PHP 的 `mail` 函数向 `$email` 发送一条主题为“New Order”、内容为“HCCT order”的消息。

注意

> 如果你想要检查 PS 站点的电子邮件配置，请在后台依次进入`高级参数 -> 电子邮件`。在那里你可以向提供的地址发送一封测试邮件。

## 2-9. 向订单邮件通知添加更多信息

### 问题

你希望在订单确认后收到的电子邮件通知中添加更多信息（应付总额、客户名称）。

### 解决方案

在上一节中，我们学习了如何创建一个在订单确认时通知我们的模块。尽管这可能会派上用场，但通常你希望收到关于已确认订单的更多详细信息。提供更详细描述的解决方案在于 `hookdisplayOrderConfirmation()` 方法的 `$params` 输入变量。

### 实现原理

到目前为止，我们看到的钩子方法都没有关注它们所包含的输入变量。要了解这些变量的内容，我们需要查看定义该钩子的文件。

例如，`displayOrderConfirmation` 钩子定义在位于 `/controllers/front/` 的 `OrderConfirmationController.php` 文件中。在该文件的末尾，你可以找到代码清单 2-26 中的代码。

```php
/**
* Execute the hook displayOrderConfirmation
*/
public function displayOrderConfirmation()
{
if (Validate::isUnsignedId($this->id_order)) {
$params = array();
$order = new Order($this->id_order);
$currency = new Currency($order->id_currency);
if (Validate::isLoadedObject($order)) {
$params['total_to_pay'] = $order->getOrdersTotalPaid();
$params['currency'] = $currency->sign;
$params['objOrder'] = $order;
$params['currencyObj'] = $currency;
return Hook::exec('displayOrderConfirmation', $params);
}
}
return false;
}
```

代码清单 2-26. `OrderConfirmationController.php` 文件中的 `displayOrderConfirmation()` 方法

在该方法中，我们可以看到 `$params` 数组变量的内容被定义。例如，要获取应付总额，我们访问 `$params['total_to_pay']`；要获取货币符号，我们访问 `$params['currency']`。

这里涉及两个对象：`Order` 和 `Currency`；它们的类分别位于 `/classes/order` 和 `/classes/` 目录下。

我们对订单邮件模块（在上一节中创建）所做的唯一调整将在 `hookdisplayOrderConfirmation()` 方法中进行。如代码清单 2-27 所示，修改非常简单——只需更改消息正文，使其现在显示应付总额。

```php
public function hookdisplayOrderConfirmation($params)
{
$email = Configuration::get('emails');
mail ($email , 'New Order' , 'HCCT order Total: '.$params['total_to_pay']);
}
```

代码清单 2-27. 对 `displayOrderConfirmation()` 钩子的修改

注意

> 如果你需要向 `$params` 数组添加更多条目，请阅读 `Order` 和 `Currency` 类以发现它们的方法和属性，并通过进行适当的调用来整合它们。你还应该重写 `OrderConfirmationController.php` 文件以执行此修改。

## 2-10. 通过模块更改 CSS 样式

### 问题

你希望在不直接与 `.css` 文件交互的情况下，更改 PrestaShop 网站后台的 CSS 样式。

### 解决方案

针对此问题最简单的解决方案是安装 CSS 编辑模块，你可以通过以下链接找到它：[`https://dh42.com/wp-content/uploads/2015/05/cssmodule.zip`](https://dh42.com/wp-content/uploads/2015/05/cssmodule.zip)。安装（图 2-21）这个免费模块后，你就可以使用它来编辑 PS 站点的任何 CSS 样式。

![A431671_1_En_2_Fig21_HTML.jpg](img/A431671_1_En_2_Fig21_HTML.jpg)

图 2-21. 已安装的 CSS 编辑模块

### 实现原理

下载并安装模块后，点击“配置”链接，会出现一个文本区域，你可以在其中定义店铺的样式，如图 2-22 所示。

![A431671_1_En_2_Fig22_HTML.jpg](img/A431671_1_En_2_Fig22_HTML.jpg)

图 2-22. 编辑样式

点击“保存”按钮即完成样式定义过程。

注意

> 编辑 CSS 样式的另一种方法是编辑当前主题的 `css` 文件夹中的 `globe.css` 文件。



### 摘要

在本章中，我们介绍了几个关于创建、定位和移植模块的实践指南；我们描述了钩子的创建以及为模块创建配置页面的方法。我们还演示了如何创建像 YouTube 模块这样的单一模块。在下一章中，我们将探讨定制 PrestaShop 前端功能及提供更丰富用户界面的实践指南。

