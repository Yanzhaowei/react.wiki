1.ubuntu14.04安装依赖软件

```
sudo apt-get install libxslt-dev libxml2-dev libssl-dev libffi-dev python-dev build-essential autoconf libtool pkg-config

sudo apt-get install mysql-server mysql-client
```

2.pip安装

pip install -r package.list

```
cffi==1.3.0
cryptography==1.0.2
Django==1.7.8
djangorestframework==3.1.3
enum34==1.0.4
httplib2==0.9.1
idna==2.0
ipaddress==1.0.14
ipdb==0.8.1
ipython==3.2.0
lxml==3.4.4
MultipartPostHandler==0.1.0
MySQL-python==1.2.3b1
ndg-httpsclient==0.4.0
Pillow==2.8.2
poster==0.8.1
pyasn1==0.1.9
pycparser==2.14
pymssql==2.1.1
pyOpenSSL==0.15.1
requests==2.7.0
simplejson==3.8.1
six==1.10.0
uWSGI==2.0.11.1
wechat-sdk==0.5.8
wheel==0.24.0
xmltodict==0.9.2
```

3.创建数据表
```
create database xxxxxx DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
```
