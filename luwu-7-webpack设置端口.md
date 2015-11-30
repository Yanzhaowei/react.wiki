关于webpack设置端口的探讨见[github issue 80](https://github.com/webpack/webpack-dev-server/issues/80)和[源码设置](https://github.com/webpack/webpack-dev-server/commit/b276463e0d949bbadec8e08b39ea18b66aebc77f) <br />
如果需要其他参数的信息可以查看webpack-dev-server.js文件<br />


***
### 1. package.json文件
```js
"scripts": {
    "build": "webpack",
    "dev": "webpack-dev-server --host 0.0.0.0  --port 8080 --devtool eval --progress --colors --hot --content-base build",
    "deploy": "NODE_ENV=production webpack -p --config webpack.production.config.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  }
```

### 2. webpack-config.js文件
```js
bundle: [
    'webpack/hot/dev-server',
    'webpack-dev-server/client?http://0.0.0.0:8080',
    path.resolve(__dirname, 'app/app.js'),
    ]
  },
```