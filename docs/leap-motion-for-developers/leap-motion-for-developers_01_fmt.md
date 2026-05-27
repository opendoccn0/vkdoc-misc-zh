# 面向开发者的 Leap Motion

阿布舍克·南迪

![A434794_1_En_BookFrontmatter_Figa_HTML.png](img/A434794_1_En_BookFrontmatter_Figa_HTML.png)

作者在本书中引用的所有源代码或其他补充材料均可供读者在[`www.apress.com`](http://www.apress.com)获取。有关如何找到本书源代码的详细信息，请访问[`www.apress.com/source-code/`](http://www.apress.com/source-code/)。读者也可以在 SpringerLink 上每章的“补充材料”部分访问源代码。

ISBN 978-1-4842-2549-3  
e-ISBN 978-1-4842-2550-9  
DOI 10.1007/978-1-4842-2550-9  
美国国会图书馆控制号：2016961313

© 阿布舍克·南迪 2016

本作品受版权保护。出版者保留所有权利，包括全部或部分材料的翻译、重印、插图复用、朗诵、广播、微缩胶片或其他任何物理形式的复制、信息存储与检索的传输、电子改编、计算机软件，或目前已知或今后开发的任何类似或不同方法的权利。

本书中可能出现商标名称、标识和图像。对于出现的每个商标名称、标识或图像，我们并不使用商标符号，而仅以编辑方式使用这些名称、标识和图像，以维护商标所有者的权益，无意侵犯其商标权。本出版物中使用的商品名称、商标、服务标志及类似术语，即使未被明确标识，也不应被视为对其是否受专有权利保护的立场表达。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能存在的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或默示的保证。

本书采用无酸纸印刷

本书通过 Springer Science+Business Media New York 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。`Apress Media, LLC` 是一家加利福尼亚有限责任公司，其唯一成员（所有者）是 `Springer Science + Business Media Finance Inc (SSBM Finance Inc)`。`SSBM Finance Inc` 是一家特拉华州公司。

谨以此书献给我的父母。

## 致谢

致我的母亲、父亲、兄弟，以及合著者黛巴什里·昌达。致整个英特尔软件创新者团队、英特尔黑队、微软 MVP 社区。特别感谢鲍勃·达菲，他为我指明了为英特尔做贡献的道路；感谢乌贾瓦尔·库马尔、阿布舍克·纳拉因、我的朋友苏拉夫·拉霍蒂，以及我的另一位创新者同行鲁帕姆·达斯；同时感谢 Platino 公司首席执行官皮奇·伊卡萨·佩伦和 Black Gate Games 公司首席执行官约翰·古尔德。

> ——阿布舍克·南迪

致我非常钦佩的皮奇·伊卡萨·佩伦。我喜欢她在游戏开发者社区中声名鹊起的方式，并愿意追随她的脚步。

> ——黛巴什里·昌达

## 目录

1.  第 1 章：Leap Motion 简介

2.  Leap Motion 基础

3.  轴功能

4.  Leap Motion 的运动追踪能力

5.  帧

6.  手部模型

7.  手指与工具模型

8.  手势

9.  Leap Motion 类型

10. 小结

11. 第 2 章：设置 Leap Motion

12. 下载 Leap Motion SDK

13. 安装 Leap Motion SDK

14. Leap Motion 控制面板

15. 软件日志

16. 诊断可视化工具

17. 校准工具

18. Leap Motion 应用主页

19. 小结

20. 第 3 章：为 Python 设置 Leap Motion

21. Leap Motion 与 Python

22. 安装 Python 2.7

23. 未找到 Python 的问题

24. 为 Leap Motion 设置 Python

25. 设置 Sublime Text 编辑器

26. 开始编码

27. 编写一个基本的 Leap Motion 程序

28. 从 Leap Motion 设备获取数值

29. 小结

30. 第 4 章：Leap Motion 与 Java

31. Java 简述

32. Eclipse IDE 与 Leap Motion 入门

33. 安装 Eclipse

34. 配置 Eclipse

35. 在 Eclipse 中开始编码

36. 小结

37. 第 5 章：Unity 与 Leap Motion 入门

38. Unity 游戏引擎

39. 下载 Unity

40. Unity 入门

41. Google Cardboard 与 Leap Motion 集成

42. 小结

43. 第 6 章：Leap Motion 与 Processing

44. Processing 简介

45. 环境

46. 第一个 Processing 应用

47. 库

48. Leap Motion 与 Processing 集成

49. 导出应用

50. 小结

51. 第 7 章：Leap Motion 与 Unreal Engine 4

52. Unreal Engine 4.13

53. 创建项目

54. 启动新项目

55. 默认 Pawn 类

56. 小结

57. 第 8 章：更多关于 Unreal Engine 4 与 Leap Motion 的内容

58. 扩展项目

59. 小结

60. 第 9 章：为 JavaScript 设置 Leap Motion

61. JavaScript 与 Leap Motion 传感器

62. CSS 可视化工具

63. 使用 ThreeJS

64. Windows 10 UWP 与 Leap Motion 控制器

65. 小结

66. 索引

67. 内容概览

68. 关于作者

69. 关于技术审校者

70. 致谢

71. 第 1 章：Leap Motion 简介

72. 第 2 章：设置 Leap Motion

73. 第 3 章：为 Python 设置 Leap Motion

74. 第 4 章：Leap Motion 与 Java

75. 第 5 章：Unity 与 Leap Motion 入门

76. 第 6 章：Leap Motion 与 Processing

77. 第 7 章：Leap Motion 与 Unreal Engine 4

78. 第 8 章：更多关于 Unreal Engine 4 与 Leap Motion 的内容

79. 第 9 章：为 JavaScript 设置 Leap Motion

80. 索引

### 关于作者与关于技术审校者

- 关于作者

- 关于技术审校者