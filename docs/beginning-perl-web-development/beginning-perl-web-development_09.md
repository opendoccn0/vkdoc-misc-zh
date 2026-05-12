# 应直接复制而非处理的文件规则  
`copy = \.png$`  
`copy = \.gif$`  

关于前两个选项 `verbose` 和 `recurse`，我一直认为，在熟悉后台运行情况之前，获取更多信息会很有帮助。`recurse` 选项指示处理器在源目录树中查找子目录，以处理更多文件。这是一个非常实用的选项，尤其适用于拥有多个文件及图片目录的中大型网站。

`ignore` 选项用于设置一些不会从源目录复制到目标目录的文件类型。说到复制，`copy` 选项则指定了应被复制的文件类型。本例中包含两种图片格式。如果你有需要从源目录复制到目标输出目录的图片（或其他）文件，可以将其添加到另一行 `copy` 选项中，并注意使用正则表达式。

如果你需要使用页眉和页脚，可以通过 `pre_process` 和 `post_process` 配置选项来指定预处理器和后处理器：

`pre_process = header.tt`

完整的配置文件 `project.cfg` 如代码清单 12-8 所示。请将此文件放置在 `webproject` 目录中。

##### 代码清单 12-8. 示例项目配置文件

```
src = /home/youruser/webproject/source
dest = /home/youruser/webproject/output
lib = /home/youruser/webproject/lib
verbose recurse
ignore = \b(CVS|RCS)\b
ignore = ^#
copy = \.png$
copy = \.gif$
pre_process = header.tt
post_process = footer.tt
```

#### 构建网站

现在，你已经创建了目录结构和配置文件，接下来需要创建几个将通过模板工具包（Template Toolkit）处理的网页。本节中创建的页面将使用上一节所示的配置文件，以及分别指向 `header.tt` 和 `footer.tt` 的 `pre_process` 和 `post_process` 选项。请将本项目的模板文件放置在之前创建的 `webproject/source` 目录中。将 `header.tt` 和 `footer.tt` 文件放置在 `webproject/lib` 目录中。

`lib/header.tt` 文件的内容如下：

```
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html
lang="en-US" xml:lang="en-US"><head>
<title>[% template.title %]</title>
</head><body>
```

请注意，加粗的代码行会将 META 变量 `template.title` 插入到输出中。网站中的每个页面都有自己的标题。标题的值存储在每个页面本身中。因此，由于页眉文件是预处理的，在处理页眉时，标题变量尚不可用。这正是 META 指令发挥作用的地方。正如你将在实际页面中看到的，标题变量将通过 META 指令进行定义。但这意味着标题变量必须以 `template` 这个特殊变量作为前缀。

`lib/footer.tt` 文件包含以下内容：

```
[% USE date(format = '%Y') -%]
<p>Copyright (c) [% date.format %] Steve Suehring</p>
</body></html>
```

在页脚中，使用了日期插件。对于版权声明，只需要年份信息，因此日期格式设置为此格式。

最后，创建实际页面。该页面存储在源目录中，本例中名为 `index.html`。`source/index.html` 文件包含以下内容：

```
[% META title = "Home Page" -%]
<p>
Welcome to the home page
</p>
```

显然，本例中的页面非常简单。但请注意，页面的标题是通过 META 指令定义的，这样预处理后的 `header.tt` 文件就能获取到该标题。

创建完这三个文件后，就可以运行 `ttree` 了。你应该具备以下目录和文件布局：

-   目录：`/home/youruser/webproject`
-   文件：`/home/youruser/webproject/project.cfg`
-   目录：`/home/youruser/webproject/output`
-   目录：`/home/youruser/webproject/source`
-   文件：`/home/youruser/webproject/source/index.html`
-   目录：`/home/youruser/webproject/lib`
-   文件：`/home/youruser/webproject/lib/header.tt`
-   文件：`/home/youruser/webproject/lib/footer.tt`

在 `webproject` 目录中，运行 `ttree` 并指向你的配置文件：

`ttree -f project.cfg`

输出如下：

```
ttree 2.78 (Template Toolkit version 2.14)
Source: /home/suehring/webproject/source
Destination: /home/suehring/webproject/output
Include Path: [ /home/suehring/webproject/lib ]
Ignore: [ \b(CVS|RCS)\b, ^#, \b(CVS|RCS)\b, ^# ]
Copy: [ \.png$, \.gif$, \.png$, \.gif$ ]
Accept: [ ]
Suffix: [ ]
  + index.html
```

如果遇到问题，请确保路径正确，并且文件已放置在正确的位置。

现在，`output/index.html` 的内容将如下所示：

```
<!DOCTYPE html
PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html
lang="en-US" xml:lang="en-US"><head>
<title>Home Page</title>
</head><body>
<p>
Welcome to the home page
</p>
<p>Copyright (c) 2005 Steve Suehring</p>
</body></html>
```

请注意，这三个文件已被合并，在页眉中调用但在页面内定义的标题已被正确填充，日期也已正确放置在页脚中。

构建第二个及后续页面会更加容易，因为你已经具备了处理项目模板的基础架构。例如，你可以使用 CGI 插件创建如下所示的 Web 表单：

```
[% META title = "Order Form" -%]
[% USE localcgi = CGI -%]
[% localcgi.start_form(action => 'order.cgi');
   localcgi.textfield(name => 'username'
                     size => '25');
   localcgi.p;
   localcgi.submit(name => 'submit_user');
%]
```

该文件名为 `order.html`，位于源目录中。同时放置 `index.html` 和 `order.html` 文件后，运行 `ttree` 将产生以下输出：

```
ttree 2.78 (Template Toolkit version 2.14)
Source: /home/suehring/webproject/source
Destination: /home/suehring/webproject/output
Include Path: [ /home/suehring/webproject/lib ]
Ignore: [ \b(CVS|RCS)\b, ^#, \b(CVS|RCS)\b, ^# ]
Copy: [ \.png$, \.gif$, \.png$, \.gif$ ]
Accept: [ ]
Suffix: [ ]
  + order.html
  - index.html (not modified)
```

请注意，这次 `index.html` 文件未被 `ttree` 处理，因为它自上次运行 `ttree` 以来没有被修改过。你可以在 `ttree` 命令中添加 `-a` 选项，或者在项目的配置文件中添加 `all` 选项来改变这一行为。

#### 安全注意事项

在大多数情况下，如果你只是使用模板工具包（Template Toolkit）来管理网站，例如通过保持页眉和页脚等公共文本，那么安全方面基本无需过多担忧。然而，正如本章所述，模板工具包非常强大。这种强大功能也带来了可能导致安全问题的操作。

其中一个问题是，通过模板泄露未经授权的信息。将数据库名称、用户名和密码等内容存储在模板文件中，可能导致潜在攻击者发现这些信息。如果通过模板工具包使用 CGI 处理等高级选项，则必须确保输入数据得到适当清理。同样，如果模板工具包仅用于生成这些页面，而不是处理输入，那么风险基本上可以忽略。

### 总结

模板工具包无与伦比的强大功能和灵活性使其成为管理任何规模网站的绝佳选择。在本章中，你学习了如何通过定义静态和动态变量、使用循环和条件语句以及大量插件，使得模板工具包也能让复杂网站的管理变得相当轻松。



