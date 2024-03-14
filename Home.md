# UNIWatchMate
Interface framework of UNIWatchMate smartwatch, responsible for encapsulating functions such as communication with watch devices, providing related interfaces for App operations on smartwatches upward, and can interface with other watches' SDK downward.

# Installation
1. When importing third-party libraries via `pod`, since `SJWatchLib` references `RXSwift`, running the demo in `Debug` mode will crash. Please refer to the `Podfile` in the demo, and add the following code:
```objective-c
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
2. `opencv2.framework` needs to be downloaded from the official opencv website, recommended version is 3.4.13 or above.
   Download links:
     - https://opencv.org/releases/
     - https://frame-public.oss-cn-beijing.aliyuncs.com/shenju/opencv2.framework/opencv2.framework.zip

# Precautions
1. Neither the demo nor the framework supports simulators, please use a mobile phone for debugging.
2. Main framework-related instructions.
   - UNIWatchMate.framework: Interface layer API, this is the interface layer called by the application.
   - SJWatchLib.framework: Gentlemen's aggregation device implementation of the UNIWatchMate.framework interface layer.
   - h264encoder.framework: Used for video encoding during photo and video preview.
3. Features not shown in the Sample are in an unavailable state.
