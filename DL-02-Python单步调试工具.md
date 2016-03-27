python也有类似于gdb的调试工具

```python
import pdb

print 'hello world'
pdb.set_trace() # 相当于手动加断点
print '我在断点之后'
```

常用操作
- [x] l 查看当前断点所在代码块
- [x] n 执行下一条
- [x] h 查看帮助
- [x] q 退出调试
- [x] c 让函数正常运行，直到遇到下个断点
.....

http://blog.csdn.net/redhat7890/article/details/5703617

