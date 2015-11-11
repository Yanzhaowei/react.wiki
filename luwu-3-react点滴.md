## 1. [编程规范](https://github.com/airbnb/javascript/blob/master/react/README.md)
## 2. reaction 运行流程
* 准备
    * 1. npm3.3.12
    * 2. babel相关
    * 3. browsersync
```shell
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
