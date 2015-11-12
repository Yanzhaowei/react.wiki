## 1.安装package管理工具

```python
import urllib.request,os; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); open(os.path.join(ipp, pf), 'wb').write(urllib.request.urlopen( 'http://sublime.wbond.net/' + pf.replace(' ','%20')).read())
```
## 2.调出installpackage界面

    ctrl + shift + p
    install package

## 3.常用工具包

    AdvancedNewFile
    Djaneiro
    Emmet
    Git
    Side Bar
    HTML/CSS/JS Prettify
    Python PEP8 Autoformat
    SublimeCodeIntel
    ColorPicker
    OmniMarkupPreviewer

## 4.常用包使用说明

### AdvancedNewFile
可以创建文件，也可以连目录和文件都创建
    win+alt+n
### Djaneiro
django一些语法快速补齐功能，参考如下
    https://packagecontrol.io/packages/Djaneiro
### Emmet
快速缩写html,tab补齐

    html:5    补齐html
    p.foo     补齐class
    p#foo     补齐id
    >         子元素符号，表示嵌套的元素
    +         同级标签符号
    ^         可以使该符号前的标签提升一行

更多参考：http://www.iteye.com/news/27580

### Git
集成git
    ctrl+shift+p
    输入git 

### Side Bar

### HTML/CSS/JS Prettify
### Python PEP8 Autoformat
### SublimeCodeIntel
### ColorPicker
### OmniMarkupPreviewer




