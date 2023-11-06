# UNIWatchMate
UNIWatchMate智能手表的接口框架，负责与手表设备通信等功能的封装，向上提供给App操作智能手表的相关接口，向下可以对接其他手表的SDK。

# 安装
1. 以 `pod` 方式引入三方库时，由于 `SJWatchLib` 引用了 `RXSwift`，在 `Debug` 模式运行 demo 时会崩溃。请参照 demo 中的 `Podfile`，需要添加如下代码：
```
    post_install do |installer|
      installer.pods_project.targets.each do |target|
        target.build_configurations.each do |config|
          if config.name == "Debug"
            config.build_settings['SWIFT_ACTIVE_COMPILATION_CONDITIONS'] = []
          end
        end
      end
    end
 ```
 2. `opencv2.framework` 需要从 opencv 官网下载，建议支持版本为 3.4.13 及以上。  
   下载地址:  
     - https://opencv.org/releases/  
     - https://frame-public.oss-cn-beijing.aliyuncs.com/shenju/opencv2.framework/opencv2.framework.zip  
 3. demo和framework均不支持模拟器，请使用手机调试
 4. 主要framework相关说明
  - UNIWatchMate.framework：接口层api，应用调用的是此接口层
  - SJWatchLib.framework：绅聚设备对UNIWatchMate.framework接口层的实现
  - h264encoder.framework：用于拍照视频预览时的视频编码
 5. Sample里面没有展示的功能，都是不可用状态

# 注意事项
1. 以 `pod` 方式引入三方库时，由于 `SJWatchLib` 引用了 `RXSwift`，在 `Debug` 模式运行 demo 时会崩溃。请参照 demo 中的 `Podfile`，需要添加如下代码：
```
    post_install do |installer|
      installer.pods_project.targets.each do |target|
        target.build_configurations.each do |config|
          if config.name == "Debug"
            config.build_settings['SWIFT_ACTIVE_COMPILATION_CONDITIONS'] = []
          end
        end
      end
    end
 ```
 2. `opencv2.framework` 需要从 opencv 官网下载，建议支持版本为 3.4.13 及以上。  
   下载地址:  
     - https://opencv.org/releases/  
     - https://frame-public.oss-cn-beijing.aliyuncs.com/shenju/opencv2.framework/opencv2.framework.zip  
 3. demo和framework均不支持模拟器，请使用手机调试
 4. 主要framework相关说明
  - UNIWatchMate.framework：接口层api，应用调用的是此接口层
  - SJWatchLib.framework：绅聚设备对UNIWatchMate.framework接口层的实现
  - h264encoder.framework：用于拍照视频预览时的视频编码
 5. Sample里面没有展示的功能，都是不可用状态

