TextInput常用属性，使用下面的例子来解析:
```
<TextInput
  #ref react属性，用来获取元素
  ref='username'
  #提示信息
  placeholder='请输入手机号码'
  #默认获取焦点
  autoFocus={true}
  #输入信息居中
  textAlign='center'
  #输入信息占一行
  numberOfLines={1}
  #键盘弹出数字键盘
  keyboardType='numeric'
  #输入框透明
  underlineColorAndroid={'transparent'}
  #默认值，和onchangeText配套使用，不然onChangeText会出错
  value={this.state.username}
  #弹出的键盘覆盖后面的内容
  onFocus={() => {this.refs.username.focus()}}
  #获取输入的内容
  onChangeText={(text) => {this.fields.username = text}}
  #当点击键盘的完成时，讲焦点给予下一个组件
  onSubmitEditing={() => {this.refs.passwd.focus()}}
/>
```