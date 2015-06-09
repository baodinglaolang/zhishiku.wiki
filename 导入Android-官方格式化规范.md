Google对Android的编程规范在Code Style Guidelines for Contributors中做了描述，并在Android源码中release了import和Java的配置文件android.importorder与android-formatting.xml。本文分析这些配置文件在Eclipse环境下格式化Android编码规范都做了什么，在Java和XML文件中如何具体体现。
 
Android源码目录<android_src_root>/development/ide/eclipse/下有文件**android.importorder**和**android-formatting.xml**，可以在Eclipse中导入import次序及Java编码风格：

1)     打开Window > Preferences > Java > Code Style；

2)     在Organizer Imports中点击Imports，选择android.importorder导入；

3)     在Formatter中点击Imports，选择android-formatting.xml导入。

[android-formatting.xml](https://github.com/baodinglaolang/zhishiku/blob/res/Android%20%E4%BB%A3%E7%A0%81%E9%A3%8E%E6%A0%BC%E5%AF%BC%E5%85%A5%E6%96%87%E4%BB%B6/android-formatting.xml) 右键另存为

[android.importorder](https://github.com/baodinglaolang/zhishiku/blob/res/Android%20%E4%BB%A3%E7%A0%81%E9%A3%8E%E6%A0%BC%E5%AF%BC%E5%85%A5%E6%96%87%E4%BB%B6/android.importorder) 右键另存为


[具体详见原文](http://blog.csdn.net/thl789/article/details/8040603)