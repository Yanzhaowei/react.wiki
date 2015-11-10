采用下面的命令可以直接安装([详情参见](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions))<br>
* nodejs:
```shell
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs
```
注：这里直接用apt-get也可以安装nodejs 4.2.2
* 可选的build工具 (编译和安装native addon前需要）
```shell
sudo apt-get install --yes build-essential
```
注： Debian的"nodejs-legacy" 安装包可以防止nodejs与node冲突
