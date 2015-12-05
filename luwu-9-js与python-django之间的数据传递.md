日期传递：可以用时间戳来传递时间
js中的时间格式化可以参考[js格式化时间小结](http://www.jb51.net/article/57034.htm)， js中转换的代码如下：
```js
// 时间转为时间戳
var temp = new Date()
var tempstamp = temp.getTime()
// 时间戳转为时间
var dates = new Date(tempstamp);
```
