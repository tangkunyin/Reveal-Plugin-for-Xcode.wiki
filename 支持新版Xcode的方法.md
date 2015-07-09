### 1、查看 DVTPlugInCompatibilityUUIDs 
    tail -f /var/log/system.log
    当启动xcode时，如果没有加载插件，日志就会报错，此时记录 DVTPlugInCompatibilityUUIDs

### 2、根据第一步记录的 DVTPlugInCompatibilityUUIDs ，打开插件项目，加入到plist文件中。运行并重启，在之后就可以用了。

