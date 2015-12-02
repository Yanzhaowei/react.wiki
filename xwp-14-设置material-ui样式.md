## 去掉tabs切换时下面的红色下划线

修改node-modules里,material-ui/lib/tabs/tabs.js文件，删除：
```
React.createElement(
        'div',
        { style: { width: inkBarContainerWidth } },
        inkBar
      ),

```

但是不建议这么做，还是通过修改初始化时候的一些props达到效果为佳

```
<Tabs 
    tabItemContainerStyle={{bottom:0, position:'absolute', zIndex:10}}
    inkBarStyle={{width:0}}
>
```