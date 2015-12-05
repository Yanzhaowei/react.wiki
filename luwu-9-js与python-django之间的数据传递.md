日期传递：可以用时间戳来传递时间
js中转换如下：
```js
// 时间转为时间戳
var temp = new Date()
var tempstamp = temp.getTime()
// 时间戳转为时间
var dates = new Date(tempstamp);
```
