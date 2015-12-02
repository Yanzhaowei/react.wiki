## 去掉tabs切换时下面的红色下划线

修改node-modules里,material-ui/lib/tabs/tabs.js文件，删除：
```
React.createElement(
        'div',
        { style: { width: inkBarContainerWidth } },
        inkBar
      ),

```