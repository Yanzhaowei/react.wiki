1. 数据格式
```python
x = {para:['a', 'b', 'c']}
```
2. data中的设置
data: $.param(x)
3. django中接收的数据
request.POST是django定义的 QueryDict对象，如果直接去request.POST.get('x')则获得的是'c',
若要取得所有数据，则需要用request.POST.getlist('x')
