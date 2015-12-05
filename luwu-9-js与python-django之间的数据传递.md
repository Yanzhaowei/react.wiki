### 日期传递：
建议用时间戳来传递时间
js中的时间格式化可以参考[js格式化时间小结](http://www.jb51.net/article/57034.htm)， js中转换的代码如下：
```js
// 时间转为时间戳
var temp = new Date()
var tempstamp = temp.getTime()
// 时间戳转为时间
var dates = new Date(tempstamp);
```
python中的时间格式转化可以参考[python中的datetime模块](http://my.oschina.net/935572630/blog/397557)，python中的转化代码如下
```python
# 时间转化为时间戳
import time
from datetime import datetime
a = datetime.now()
b = time.mktime(a.timetuple())
# 时间戳转化为datetime
from datetime import datetime
datetime.utcfromtimestamp(timestamp)

