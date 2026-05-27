# React 组件的定义与使用

## 组件的定义

在React框架中，组件是构建用户界面的基本单元。`React`组件可以是函数或类。

### 函数式组件

函数式组件是接收`Props`作为参数，并返回`React`元素的函数。

### 类组件

类组件是继承自`React.Component`的类，需要实现`render`方法。

## 示例

函数式组件示例：接收`Props`并返回`JSX`。

```javascript
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

类组件示例：在`constructor`中初始化`state`。

```javascript
class Welcome extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }
  
  render() {
    return <div>{this.state.count}</div>;
  }
}
```

组件可以通过`React.createElement`函数创建，该函数接受组件类型、`Props`和子元素。例如：

```javascript
const element = React.createElement(
  Welcome,
  { name: "World" },
  null
);
```

在函数式组件中，可以使用`Hooks`（如`useState`）来管理状态和副作用。例如，`useState`钩子可以在函数式组件中添加状态。

对于类组件，`state`和`Props`是主要的数据来源。`context`提供了一种在组件树中传递数据的方式，无需逐层传递`Props`。

组件可以接收子元素，这些子元素会作为`children`属性传递给组件。例如，在函数式组件中，`props.children`可以访问子元素。