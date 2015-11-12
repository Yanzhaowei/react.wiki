
##交互属性

表单组件支持几个受用户交互影响的属性：

    value，用于 <input>、<textarea> 组件。
    checked，用于类型为 checkbox 或者 radio 的 <input> 组件。
    selected，用于 <option> 组件。

在 HTML 中，<textarea> 的值通过子节点设置；在 React 中则应该使用 value 代替。

表单组件可以通过 onChange 回调函数来监听组件变化。当用户做出以下交互时，onChange 执行并通过浏览器做出响应：

    <input> 或 <textarea> 的 value 发生变化时。
    <input> 的 checked 状态改变时。
    <option> 的 selected 状态改变时。

和所有 DOM 事件一样，所有的 HTML 原生组件都支持 onChange 属性，而且可以用来监听冒泡的 change 事件。

-----


react语法 

 React.render() 实例化根组件，启动框架，注入标记到原始的 DOM 元素中，作为第二个参数提供。 

 每一个组件都根据自己的 props 渲染了自己一次。props 是不可变的：它们从父节点传递过来，被父节点“拥有”。 

 state可改变，this.state 是组件私有的，可以通过调用 this.setState() 来改变它。当状态更新之后，组件重新渲染自己。 

 一个限制: React 组件只能渲染单个根节点。如果你想要返回多个节点，它们必须被包含在同一个节点里。 

 如果需要在手机或平板等触摸设备上使用 React，需要调用 React.initializeTouchEvents(true); 启用触摸事件处理。 

 常用的模式是创建多个只负责渲染数据的无状态（stateless）组件，在它们的上层创建一个有状态（stateful）组件并把它的状态通过 props 传给子级。这个有状态的组件封装了所有用户的交互逻辑，而这些无状态组件则负责声明式地渲染数据。 

 子组件状态管理，多数情况下，可以通过隐藏组件而不是删除它们 

