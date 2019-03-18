##### MVVM
> 既Mode-View-ViewMode的缩写，核心是数据驱动视图变化。区别于传统的jq编程。

##### vue等单页面应用及其优缺点
- 优点：
1. 分离前后端关注点，前端负责view，服务器接口提供数据，各司其职。
2. 改变路径不会刷新页面，局部刷新，访问快体验好

- 缺点
1. 首屏渲染会出现白屏
2. 对seo不友好
3. 这个不算缺点，通过服务器端渲染可以解释上面的2个问题

##### 生命周期
> 指的是vue 实例从创建到销毁的过程 

> 存在11个钩子：创建前/后、载入前/后、更新前/后、销毁前/后、激活/停止、错误捕获

##### 生命周期钩子函数的常见应用场景
- 创建前可用于loading效果
- 创建后取消loading，一些http请求也适合在这个阶段发出
- 载入后，元素已经挂载，可以访问dom
- 销毁前可作为离开的一些提示/确认

##### 指令的钩子函数
> 共5个：绑定(bind)/解绑(unbind)、插入(inserted)、更新(update)、组件更新(componentUpdated)

##### 常用的指令以及注意点
> v-html、v-text、v-for、v-if、v-show、v-on、v-model
- v-html 不用于用户输入的内容，可能引起XSS攻击。
- v-text 效果等同 {{}}
- v-for与v-if一起，v-for优先
- v-if、v-show v-show只是切换display属性，v-if会触发完整的生命周期钩子
- v-on 事件名后面可跟一些修饰符，对于原始的标签(div、span等)只支持原生的事件；对于组件，支持自定义事件。
- v-model 用于数据“双向”绑定，另外一条方向是通过事件来实现。有3个修饰符
    - lazy - 取代 input 监听 change 事件
    - number - 输入字符串转为有效的数字
    - trim - 输入首尾空格过滤

##### 事件修饰符
> 一些语法糖，搞清楚背后实现的原理很好记，总共11个 ，如下：
> stop、prevent、capture、self、once、(left/right/middle)、(keyCode、keyAlias)、**passive**
- stop 等同event.stopPropagation() 阻止事件传播
- prevent 等同 event.preventDefault() 阻止默认动作
- capture 等同 addEventListener中的第三个参数 是否定义未捕获阶段的事件
- self 只处理发生在自身上面的事件
- once 单次事件，有很多类似的实现，比如jq的one 相当于绑定->触发->解绑过程
- left/right/middle 鼠标点击事件 左/中/右键点击
- keyCode、keyAlias keyup等键盘事件监听具体的按键事件
- passive **不是很理解**

##### computed、watch、fn
> 有些功能利用3者都能实现一致的效果，但，存在些许差别
- computed具有缓存功能，只要依赖的属性不变，则会从缓存中取值
- watch跟computed放在一起比较有迷惑性，computed关注的是计算，watch则是执行一组操作(不一定是计算)。
  watch的正确使用姿势是，监听路由上的分页参数，新闻页面的新闻id变化等等
- fn这种方式应该不大会有人写吧。。非响应式，需要不停调用

##### $nextTick
> 开发过程中会出现，数据修改了页面未得到及时更新的情况。这是因为：

> Vue 异步执行 DOM 更新。只要观察到数据变化，Vue 将开启一个队列，并缓冲在同一事件循环中发生的所有数据改变。
> 你的这一次修改要到下一次循环中才会被执行。

##### vue中 key 值的作用
> key 的特殊属性主要用在 Vue 的虚拟 DOM 算法，在新旧 nodes 对比时辨识 VNodes。如果不使用 key，Vue 会使用一种最大限度减少动态元素并且尽可能的尝试修复/再利用相同类型元素的算法。使用 key，它会基于 key 的变化重新排列元素顺序，并且会移除 key 不存在的元素。
> 最常见的用例是结合 v-for：
```
<ul>
  <li v-for="item in items" :key="item.id">...</li>
</ul>
```
> 它也可以用于强制替换元素/组件而不是重复使用它。当你遇到如下场景时它可能会很有用：
- 完整地触发组件的生命周期钩子
- 触发过渡
```
<transition>
  <span :key="text">{{ text }}</span>
</transition>
```
> 当 text 发生改变时，<span> 会随时被更新，因此会触发过渡。

##### 为什么组件中data必须是函数
> 组件可能会被复用多次，如果是对象会被共享。使用函数可以保证每个实例可以维护一份被返回对象的独立的拷贝。

##### 组件通讯
- 父->子：props
- 子-父：自定义事件(emit)
- 兄弟: event bus
- 通用的vuex

##### keep-alive 组件的使用
> 启用了之后，会多出2个钩子函数可用 激活(activated)/停用(deactivated)，区别于创建(created)/销毁(destroyed)，主要是组件缓存。
> 一旦创建后，再次进入该组件只会调用激活钩子函数，而不是创建钩子函数。离开时，销毁钩子也不会被调用，取而代之的是停用的钩子函数。

##### 常用的过滤器
> 只能想到 日期格式化以及图片cdn。。

##### 双向绑定原理
> Vue数据双向绑定是通过数据劫持结合-订阅发布模式方式来实现的，语法主要有{{}}和v-model。
1. 首先用递归方法遍历data的所有属性值，利用es5的Object.defineProperty()给每个属性绑定getter和setter方法。
2. 针对每个属性，创建一个发布者，在对应属性发生变化时，发布消息通知每一个订阅者。订阅者在收到消息后，会立即执行自己对应的更新函数。
3. 订阅者在模板解析的过程中被定义，每遇到一个一个{{}}和v-model语句都可以理解为添加一个订阅者。
4. getter中收集订阅者，setter中发布消息。

> 下面的情况，存在一个发布者，3个订阅者(input+2个文本节点)，过程如下
1. 用户通过输入改变input的值，
2. 首先是触发message的setter
3. 接着，message发布者发布消息通知它的所有订阅者(message的值发生变化了)，参数是改变后的新值。
4. 紧接着2个文本节点都会受到消息，然后，执行各自的更新函数(更新节点值nodeValue)。
5. 整个过程：view -> viewmodel -> view

```
<input type="text" v-model="message" >
<p>{{message}}</p>
<p>{{message}}</p>

new Vue({
    message: 'hello'
});
```

##### diff算法实现
> 略

##### 关于vue的template编译的理解
> 简单来说就是利用正则将html抽象成AST语法树，AST语法树经过generate转化为render function字符串后返回虚拟DOM节点(Vnode)的过程
