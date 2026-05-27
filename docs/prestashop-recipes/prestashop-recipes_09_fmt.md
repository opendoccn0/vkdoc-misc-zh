# 8. 维护

在 PrestaShop 网站的开发、定制或扩展阶段，你可能需要创建新产品或对你已发布的部分产品进行修改。

在本章中，我们将探讨各种技巧，向您展示如何恰当地修改你的网站或进行维护。你将学习以下内容：
*   如何将 PS 设置为维护模式
*   如何编辑维护模式下显示的文本
*   如何编辑维护模式下显示的图像

**注意**：每当需要编辑你的 PS 网站时，你都应该进入维护模式，让你的商店部分页面不可访问。

## 8-1. 将 PS 设置为维护模式

### 问题

你想将 PrestaShop 设置为维护模式。

### 解决方案

为了解决此问题，我们将进入 PS 后台，然后导航至`偏好设置->维护`，如图 8-1 所示。

![A431671_1_En_8_Fig1_HTML.jpg](img/A431671_1_En_8_Fig1_HTML.jpg)

**图 8-1.** 维护页面

这个页面非常简单。它只包含一个启用商店的开关按钮、一个维护 IP 文本字段和一个添加我的 IP 按钮。

### 工作原理

要激活我们商店的维护模式，我们需要进入“维护”页面，将“启用商店”开关切换到“否”。一旦停用，我们可以点击“添加我的 IP”按钮，以允许我们的 IP 地址访问网站。或者，我们也可以在“维护 IP”文本字段中添加任意数量的 IP 地址，地址之间用逗号分隔（图 8-2）。

![A431671_1_En_8_Fig2_HTML.jpg](img/A431671_1_En_8_Fig2_HTML.jpg)

**图 8-2.** 维护页面

点击右下角的“保存”按钮后，我们可以访问我们的网站，并验证维护模式是否已成功激活，如图 8-3 所示。

![A431671_1_En_8_Fig3_HTML.jpg](img/A431671_1_En_8_Fig3_HTML.jpg)

**图 8-3.** 访问网站时显示的维护模板

注意图片位于中央框之外。在接下来的技巧中，我们将演示如何编辑、调整和修改图 8-3 中显示的维护模板。

## 8-2. 编辑维护模式下显示的文本

### 问题

你想编辑维护模板，显示不同的文本。

### 解决方案

要解决此问题，我们必须按照路径`themes/your_theme/maintenance.tpl`找到维护模板文件。

### 工作原理

打开`maintenance.tpl`文件并进行编辑；其代码非常简单（列表 [8-1]）。

```
{$meta_title|escape:'html':'UTF-8'}
{if isset($meta_description)}

{/if}
{if isset($meta_keywords)}

{/if}

{$HOOK_MAINTENANCE}

{l s='We\'ll be back soon.'}
{l s='We are currently updating our shop and will be back really soon.'}

{l s='Thanks for your patience.'}

Listing 8-1.
Code of maintenance.tpl File
```

如果你想显示不同的文本，只需编辑 ID 为“message”的 `div` HTML 元素，如列表 [8-1] 所示。列表 [8-2] 显示了修改结果。

```
{l s='We\'ll be back soon'}
{l s='We are currently updating Havana Classic Car Tour and we will be back really soon.'}

{l s='Thank you!!'}

Listing 8-2.
Modificationof maintenance.tpl Message
```

现在，如图 [8-4] 所示，当以维护模式访问网站时，我们将能够看到此修改的结果。

![A431671_1_En_8_Fig4_HTML.jpg](img/A431671_1_En_8_Fig4_HTML.jpg)

**图 8-4.** `maintenance.tpl` 文件中的新文本

在下一个技巧中，我们将了解如何更改维护页面上显示的图像。

## 8-3\. 编辑维护模式下显示的图像

### 问题

你想要编辑维护模板并调整或更改显示的图像。

### 解决方案

为了解决这个问题，我们将再次编辑`themes/your_theme/maintenance.tpl`文件。

### 工作原理

回到图 [8-3] 中显示的维护图像，我们可以看到它没有正确居中，并且其尺寸超出了包含它的框的框架。我们现在将调整其大小，使其适合包含它的框。在`maintenance.tpl`文件中找到以下 `div` HTML 元素，如列表 [8-3] 所示。

```
Listing 8-3.
Fragment of maintenance.tpl File Where img HTML Element Is Declared
```

按列表 [8-4] 所示修改之前的代码。

```
Listing 8-4.
Fragment of maintenance.tpl File Where img HTML Element Is Declared Modified
```

完成此编辑后，图像应能正确适应框内，并适应不同的分辨率，如图 [8-5] 所示。

![A431671_1_En_8_Fig5_HTML.jpg](img/A431671_1_En_8_Fig5_HTML.jpg)

**图 8-5.** `maintenance.tpl` 文件中的图像大小调整

当然，理想的情况是拥有如列表 [8-5] 所示的 `width` 和 `height` 属性。

```
Listing 8-5.
Width and Height Attributes of img HTML Tag
```

如果你按列表 [8-5] 所示设置了这些图像属性，那么图像在任何分辨率下都将正确适应框内。

### 总结

在本章中，我们研究了三个技巧，这些技巧使我们能够正确处理商店的维护系统。在整本书中，我们提供了许多技巧，这些技巧为我们提供了易于遵循的指南，帮助我们自定义这个强大内容管理系统所提供的许多优秀功能。

**索引 A**

`addCSS()` 函数

`addJS()` 函数

添加到购物车按钮

**属性**

日期属性

事件

产品模块开发

无组合产品

**B**

到期余额支付

到期余额值

`$balance_due` 变量

计算

`getOrderTotal()` 方法

`getProductPrice()` 函数

语句

余额

预订产品

预订系统

定金支付

旅游网站

**C**

证书签名请求 (CSR)

证书颁发机构

类和控制器

组合

虚拟产品

问题

解决方案

工作原理

字段

产品

问题

解决方案

工作原理

新字段

产品页面

问题

解决方案

工作原理

订单确认邮件

问题

解决方案

工作原理

订单总额

问题

解决方案

工作原理

产品类别和功能

问题

解决方案

工作原理

产品编辑页面 (PS 后台)

问题

解决方案

使用模块

工作原理

产品价格

问题

解决方案

工作原理

产品名称和数量

问题

解决方案

工作原理

逗号分隔值 (CSV)

内容管理系统 (CMS)

**D**

数据库管理系统 (DBMS)

定金列

定金支付

预订产品和服务

显示到期余额值

`shopping-cart.tpl` 文件

文本元素

百分比/货币单位

加到期余额

预订系统

`Cart` 类

`getOrderTotal()` 方法

价格折扣

产品编辑页面 PS

价格折扣系统

定金值

数字签名 (DS)

显示定金支付

`displayForm()` 方法

域名

**E**

电子邮件

邮件模板

新变量

问题

解决方案

工作原理

基于事件的系统

属性语言

PrestaShop

**F**

文件系统模块，重构

目录摘要

“Form-group” `div` 元素代码

**G**

`getContent()` 方法

**H**

超文本传输安全协议 (HTTPS)

**I, J, K, L**

`imageCheck()` 方法

**M, N**

模型-视图-控制器 (MVC)

模块开发

属性

后台

类构造函数

类声明

配置构造函数

`displayForm()` 方法

`getContent()` 方法

Hello World

`hookTop` 方法

CSS 样式

电子邮件通知

类构造函数

`displayOrderConfirmation` 钩子

文件结构

`getContent()` 和 `displayForm()` 方法

`hookdisplayOrderConfirmation()` 方法

`install` 方法

文件

`Helloworld.tpl` Smarty 文件

钩子

分配 Smarty 变量

## O

面向对象编程 (OOP) 范式

在线支付

开放系统互连 (OSI)

## P, Q

`PrestaShop (PS)` 更改商店域名

数据库备份

导出

恢复/导入

禁用配送

哈瓦那经典汽车之旅商店

HDE 组

完全创建

HDE 商店组

安装

后台

CMS

数据库创建命令

数据库创建，phpMyAdmin

数据库详情

FTP 客户端 `FileZilla`

GoDaddy 的机制

主机服务

MySQL 控制台

phpMyAdmin 主页面板

步骤

系统配置

`.zip` 文件

`localhost`

本地服务器功能

MySQL

PHP 框架

WAMP

守护程序图标

WAMP 主页

WAMP 服务器设置

网络基础设施

维护模式

图像显示

文本显示

迁移

多商店区域

多商店树

phpMyAdmin

`physical_uri`

销售服务、产品

`shops` 表

商店域名

`themes` 表

参见主题, `PrestaShop`

变量

虚拟 URL

网站

产品行

`product.tpl` 文件

公钥密码学

公钥加密 (PKE)

## R

`robots.txt` 文件

## S

搜索引擎优化 (SEO)

分类

友好的、漂亮的 URL

高质量内容

营销纪律

`meta_title`

链接数量

模式

PS 站点

响应式主题

序列化

`shopping-cart-product-line.tpl` 文件

站点地图

社交网络链接

SSL 证书

创建

守护程序面板，WAMP

DS 金融机构

OpenSSL 控制台

密码移除

密码请求

PKE

私钥和公钥

PS

取消注释

WAMP

## T

评价模块, PS

问题

解决方案

工作原理

主题, `PrestaShop`

更改字体

问题

解决方案

工作原理

创建

问题

解决方案

工作原理

自定义字段

问题

解决方案

工作原理

日期时间选择器

产品页面

问题

解决方案

工作原理

邮件模板

新变量

问题

解决方案

工作原理

页眉文本

取决于产品类别

问题

解决方案

工作原理

首页，欢迎文本

问题

解决方案

工作原理

全宽图像滑块

问题

解决方案

工作原理

MyAccount 页脚模块

问题

解决方案

工作原理

产品属性

问题

解决方案

工作原理

无组合产品

问题

解决方案

工作原理

社交链接模块

问题

解决方案

工作原理

评价模块

问题

解决方案

工作原理

门票

总到期余额

总定金行

TripAdvisor 链接，添加

双钥密码学

## U

无限门票销售

## V

购物车摘要变量

## W, X

PS 首页欢迎文本

## Y, Z

YouTube 模块