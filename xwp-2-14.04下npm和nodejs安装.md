## 1.安装nodejs，到官网下载，v4.2.2版本

https://nodejs.org/en/

## 2.解压

`tar zxvf node-v4.2.2-linux-x64.tar.gz`

解压后所在路径

/home/xwp/Downloads/node-v4.2.2-linux-x64

## 3.设置到环境变量中

`sudo vi /etc/profile`

文件末尾添加

<pre><code>
export NODE_HOME=/home/xwp/Downloads/node-v4.2.2-linux-x64
export PATH=$PATH:$NODE_HOME/bin
export NODE_PATH=$NODE_HOME/lib/node_modules
</code></pre>

## 4.使环境变量生效

`source /etc/profile`

## 5.检测版本

    xwp@X61s:~/Downloads/node-v4.2.2-linux-x64$ node -v
    v4.2.2
    xwp@X61s:~/Downloads/node-v4.2.2-linux-x64$ npm -v
    3.3.12

