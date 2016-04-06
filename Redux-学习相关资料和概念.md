# Redux官方中文网：  http://camsong.github.io/redux-in-chinese/docs/basics/UsageWithReact.html

# 入门级别的Helloworld 理解action store Reducer  https://segmentfault.com/a/1190000004355491?_ea=661485。可以再回去看看官网的讲解

# 深入理解Redux也可以不敲代码,看图学习Redux ：  https://github.com/jasonslyvia/a-cartoon-intro-to-redux-cn
  * store代码的热更新（与flux的区别）
    #一句话就是：分而治之，将当前state 和 更新的实现分开。
  * 在flux中dispatch(action)状态被直接改写，做到撤销（callback）功能比较麻烦.在Redux中是将不同状态版本保存在不同对象中，建立指向不同对象的指针就可以轻松回到指定状态版本。（与flux版本是浅拷贝和深拷贝的区别）

# Redux 相关的概念和更新
  * Action creators 
    # action creator 与在Flux中action creators不同的是，在Redux中不会直接把action 传递给dipatcher(),而是返回一个格式化好的js对象
  * store 
    # 在Redux的store中集成了dispatcher()和保存保存状态的功能，本质就是一个状态树，至少是树形结构，根store存储应用的所有状态，然后根据action进行判断，层级的调用reducer处理相关的action行为，最终更新view。
  # reducer
    # 更新状态的规则。 当 store 需要知道一个 action 触发后状态需要怎么改变时，他会去询问 reducer。根 reducer 会根据状态对象的键（key）将整个状态树进行拆分，然后将拆分后的每一块子状态传到知道该怎么对这块状态进行响应的子 reducer 那里处理。  Redux 的核心思想之一就是不直接修改整个应用的状态树，而是将状态树的每一部分进行拷贝并修改拷贝后的部分，然后将这些部分重新组合成一颗新的状态树。 子reducers 会把他们创建的副本传回给根 reducer，而根 reducer 会把这些副本组合起来形成一颗新的状态树。最后根 reducer 将新的状态树传回给 store，store 再将新的状态树设为最终的状态。

