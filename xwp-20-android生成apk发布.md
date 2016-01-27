基本上可以参照官方教程里的例子做。有一处路径不一致的地方需要注意。

设置gradle变量
     把my-release-key.keystore文件放到你工程中的android/app文件夹下。
     编辑project/android/gradle.properties，添加如下的代码（注意官网给出的路径不对）

     MYAPP_RELEASE_STORE_FILE=my-release-key.keystore
     MYAPP_RELEASE_KEY_ALIAS=my-key-alias
     MYAPP_RELEASE_STORE_PASSWORD=*****
     MYAPP_RELEASE_KEY_PASSWORD=*****

参照官网翻译帖子。

     http://reactnative.cn/docs/signed-apk-android.html#content