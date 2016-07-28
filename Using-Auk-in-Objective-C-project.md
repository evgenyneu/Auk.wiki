This is how to use Auk in Objective-C apps.

1. Add [AukObjCBridge.swift](https://github.com/evgenyneu/Auk/blob/master/Demo/AukObjCBridge.swift) to your project and extend it to suit your needs.
1. Import swift code in your Objective-C file: `#import "YOUR_PRODUCT_MODULE_NAME-Swift.h"`
1. Use Auk from Objective-C code:

```ObjC
- (void)viewDidLoad {
    [super viewDidLoad];
 
    [AukObjCBridge setupWithScrollView: self.scrollView];
    [AukObjCBridge showWithUrl: @"https://bit.ly/auk_image" inScrollView: self.scrollView];
    [AukObjCBridge showWithUrl: @"https://bit.ly/moa_image" inScrollView: self.scrollView];
}
```