# UNIWatchMate
Interface framework of UNIWatchMate smartwatch, responsible for encapsulating functions such as communication with watch devices, providing related interfaces for App operations on smartwatches upward, and can interface with other watches' SDK downward.

#### The sdk needs to work with xcode15.3

# Installation
1. When importing third-party libraries via `pod`, since `SJWatchLib` references `RXSwift`, running the demo in `Debug` mode will crash. Please refer to the `Podfile` in the demo, and add the following code:
```objective-c
   post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '12.0'
      config.build_settings['BUILD_LIBRARY_FOR_DISTRIBUTION'] = 'YES'
      if config.name == "Debug"
        config.build_settings['SWIFT_ACTIVE_COMPILATION_CONDITIONS'] = []
      end
    end
  end
end
```


# Precautions
1. Neither the demo nor the framework supports simulators, please use a mobile phone for debugging.
2. Main framework-related instructions.
   - UNIWatchMate.framework: Interface layer API, this is the interface layer called by the application.
   - SJWatchLib.framework: Gentlemen's aggregation device implementation of the UNIWatchMate.framework interface layer.
   - h264encoder.framework: Used for video encoding during photo and video preview.
3. Features not shown in the Sample are in an unavailable state.
