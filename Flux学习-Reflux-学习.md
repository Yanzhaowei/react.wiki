# Flux原理：
     1.Flux基于单向数据流，主要三个主要部分：dispatcher（调度者）store view .主要的单向流动如图：
    
        Action --> Dispatcher --> Store --> View.

      stores: 用来存储应用的数据； 
      actions: 新的数据通过Action流入Dispatcher， 当actions被调用时，注入在stores中的回调函数dispatcher做出相应动作，将actions数据传入到stores中,stores根据actions的类型做出相应动作。这样保证了数据的单向性。
      详细流程：   
      Action可以通过action creator产生并被提供给dispatcher，但多数情况下action是通过用户与views的交互产生。dispatcher接收到action并执行那些已经注册的回调，向所有stores分发action。通过注册的回调，store响应那些与他们所保存的状态有关的action。然后store会触发一个 change 事件，来提醒controller-views数据已经发生了改变。Controller-views监听这些事件并重新从store中获取数据。这些controller-views调用他们自己的setState()方法，重新渲染自身以及组件树上的所有后代组件。

     2.
       * Dispatcher,本质就是存储回调函数的注册表，就是向stores分发actions的机器，每个store通过各自注册的回调函数处理处理相应动作。
       * store在dispatcher中注册，并提供相应的回调。回调会接收action并把它当成自己的一个参数。当action被触发，回调函数会使用switch语句来解析action中的type参数，并在合适的type下提供钩子来执行内部方法。这就允许action通过dispatcher来响应store中的state更新。store更新完成之后，会向应用中广播一个change事件，views可以选择响应事件来重新获取新的数据并更新。
       * dispatcher提供了一个可以允许我们向store中触发分发的方法，我们称之为action。它包含了一个数据的payload。action生成被包含进一个语义化的辅助方法中，来发送action到dispatcher。

# Reflux：
     根据flux创建的单向数据流的类库。主要有actions和stores组成。
     
       Action---> Stores ---> View Components
     流程：   
         例如，当组件list新增item时，会调用actions的某个方法（如addItem(data)）,并将新的数据当参数传递进去，通过事件机制，数据会传递到stroes中，stores可以向服务器发起请求，并更新数据数据库。数据更新成功后，还是通过事件机制传递的组件list当中，并更新ui。整个过程的对接是通过事件驱动的



# Flux 和Reflux 的区别和联系
     ## 相同点：
         1.都是单向数据流
         2.有actions 和stores 
     ## 不同点：
         1. Reflux通过内部扩展actions的行为，移除了flux的dispatcher概念。
         2. Reflux通过监听actions行为，无需进行冗余的switch判断
         3. Reflux中stores可以相互监听，可以进行进一步的数据聚合操作，如map/reduce
         
# 详细参考资料：    1. https://segmentfault.com/a/1190000002793786?utm_source=tuicool
                   2. http://www.jcodecraeer.com/a/javascript/2015/0311/2581.html
                   3. http://www.reactjs.cn/react/docs/thinking-in-react.html
