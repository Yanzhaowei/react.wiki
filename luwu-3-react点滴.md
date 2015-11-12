目录：
1. [[编程规范]](# num1)
## 1. [[编程规范]](https://github.com/airbnb/javascript/blob/master/react/README.md) ]<a name="num1"></a>
## 2. reaction 运行流程
* 准备
    * npm3.3.12
    * babel相关 v6.1.4
        1. [Babel-现在开始使用 ES6](http://www.cnblogs.com/whitewolf/p/4357916.html)
    * browsersync
    * [下载react](http://facebook.github.io/react/downloads.html)，将六个js文件放到build文件夹中
    * [react的补充工具](https://github.com/facebook/react/wiki/Complementary-Tools)
```shell
     # 安装npm
     npm install -g babel-cli
     npm install -g browserify
     npm install -g babelify babel-preset-react babel-preset-es2015
     # babel编译
     babel --presets es2015,react src/main.js -o lib/main.js
     babel --presets es2015,react src/ -d lib/
     # 安装browsersync
     sudo npm install -g browser-sync
     # browser-sync运行
     browser-sync start --server --files "*.*"
```
* 测试（[官方网站](https://facebook.github.io/react/))
