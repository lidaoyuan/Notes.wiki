```
#import <Foundation/Foundation.h>
#import <UIKit/UIKit.h>

NS_ASSUME_NONNULL_BEGIN

@interface ScanImageORCode : NSObject

/**
 获取图片二维码信息

 @param image 需要扫描的图片
 @return 扫描结果
 */
+ (NSString * _Nullable)messageInImage:(UIImage *)image;
@end

NS_ASSUME_NONNULL_END
```

```
#import "ScanImageORCode.h"
#import <CoreImage/CoreImage.h>
@implementation ScanImageORCode

+ (NSString *)messageInImage:(UIImage *)image {
    // 创建一个探测器
    CIDetector *detecor = [CIDetector detectorOfType:CIDetectorTypeQRCode context:nil options:@{CIDetectorAccuracy : CIDetectorAccuracyHigh}];
    // 图片信息
    NSString *message = nil;
    // 上下文
    CIContext *context = [CIContext contextWithOptions:nil];
    CIImage *superImage = [CIImage imageWithCGImage:image.CGImage];
    
    CIFilter *lighten = [CIFilter filterWithName:@"CIColorControls"];
    [lighten setValue:superImage forKey:kCIInputImageKey];
    
    CIImage *resultImage = [lighten valueForKey:kCIOutputImageKey];
    CGImageRef cgImage = [context createCGImage:resultImage fromRect:[superImage extent]];
    
    NSArray *features = [detecor featuresInImage:[CIImage imageWithCGImage:cgImage]];
    if (features.count > 0) {
        CIQRCodeFeature *feature =features.firstObject;
        message = feature.messageString;
    }
    
    CGImageRelease(cgImage);
    return message;
}
@end
```