```
@protocol WMCustomDataDelegate <NSObject>

// 接收到自定义数据回调（Receive custom data callback）
- (void)devicePushData:(NSData *)data;

@end

@interface WMPeripheral : NSObject
...
/// 自定义数据（Custom Data）
@property (nonatomic, weak) id<WMCustomDataDelegate> customDataDelegate;
...
@end

// 使用示例
Use Case:

@interface ViewController ()<WMCustomDataDelegate>


@property (nonatomic, strong) WMPeripheral *watch;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    self.watch.customDataDelegate = self;
}
- (void)devicePushData:(NSData *)data {
    // The data source of data is the device-defined data 
}

@end
```