##### React初体验
> 不爽
- 这是啥？为什么html跟js混合在了一起，甚至还夹杂了css？
- 不能直接更新状态，必须调用setState方法
- 组件生命周期钩子函数名字(虽然，字面含义看得懂)
- 没有api文档？
- 类的方法默认不会绑定 this，难道在构造函数里边每个方法都绑定一次？！！
```
constructor(props) {
    ...
    this.handleClick = this.handleClick.bind(this);
  }
```
- 事件对象传参还要跟着写法来
```
<button onClick={(e) => this.deleteRow(id, e)}>Delete Row</button>
<button onClick={this.deleteRow.bind(this, id)}>Delete Row</button>
```
- 需要围绕render来写ui，有点拼字符串的感觉
- 受控组件：一个状态一个处理函数，不累死才怪

> 不错
- 组件用class类来实现，组件实例既类实例。
- 状态在构造函数中初始化，所有的操作围绕状态进行。
- 所有的状态都保存在实例的state属性中，this指向含义明显。
- 单向数据流
- 组件生命周期相对简单
- 组合优于继承

##### 生命周期 - 2个阶段：1渲染 2等待更新
- componentWillMount
> 组件初始化时调用
- componentDidMount
> 组件渲染之后调用
- componentWillUnmount
> 组件将要卸载时调用
- componentWillReceiveProps
> 组件接受新的props时调用
- componentWillUpdate
> 组件更新前调用
- componentDidUpdate
> 组件更新完成后调用