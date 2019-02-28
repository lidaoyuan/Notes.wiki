```
- (void)initButton:(UIButton*)btn {
    float  spacing = 10; // 图片和文字的上下间距
    CGSize imageSize = btn.imageView.frame.size;
    CGSize titleSize = btn.titleLabel.frame.size;
    CGSize textSize = [btn.titleLabel.text sizeWithAttributes:@{NSFontAttributeName : btn.titleLabel.font}];
    CGSize frameSize = CGSizeMake(ceilf(textSize.width), ceilf(textSize.height));
    if (titleSize.width + 0.5 < frameSize.width) {
        titleSize.width = frameSize.width;
    }
    CGFloat totalHeight = (imageSize.height + titleSize.height + spacing);
    btn.imageEdgeInsets = UIEdgeInsetsMake(- (totalHeight - imageSize.height), 0.0, 0.0, - titleSize.width);
    btn.titleEdgeInsets = UIEdgeInsetsMake(0, - imageSize.width, - (totalHeight - titleSize.height), 0);
    
}
```
这个方法应当在图片以及文字内容设置好，并且按钮尺寸已知的情况下才能正常使用。如果使用 Masonry 进行布局，这个方法也不能完成图片在上，文字在下的需求。


```
@interface UIButton (EdgeInsets)

/**
 图片在左，标题在右
 */
- (void)setIconInLeft;

/**
 图片在右，标题在左
 */
- (void)setIconInRight;

/**
 图片在上，标题在下
 */
- (void)setIconInTop;

/**
 图片在下，标题在上
 */
- (void)setIconInBottom;

/**
 图片在左，标题在右
 @param Spacing 自定义间距
 */
- (void)setIconInLeftWithSpacing:(CGFloat)Spacing;

/**
 图片在右，标题在左

 @param Spacing 自定义间距
 */
- (void)setIconInRightWithSpacing:(CGFloat)Spacing;

/**
 图片在上，标题在下

 @param Spacing 自定义间距
 */
- (void)setIconInTopWithSpacing:(CGFloat)Spacing;

/**
 图片在下，标题在上

 @param Spacing 自定义间距
 */
- (void)setIconInBottomWithSpacing:(CGFloat)Spacing;
@end

```

```
@implementation UIButton (EdgeInsets)

- (void)setIconInLeft {
    [self setIconInLeftWithSpacing:0];
}

- (void)setIconInRight {
    [self setIconInRightWithSpacing:0];
}

- (void)setIconInTop {
    [self setIconInTopWithSpacing:0];
}

- (void)setIconInBottom {
    [self setIconInBottomWithSpacing:0];
}

- (void)setIconInLeftWithSpacing:(CGFloat)Spacing {
    self.titleEdgeInsets = (UIEdgeInsets){
        .top    = 0,
        .left   = Spacing,
        .bottom = 0,
        .right  = -Spacing,
    };
    
    self.imageEdgeInsets = (UIEdgeInsets){
        .top    = 0,
        .left   = -Spacing,
        .bottom = 0,
        .right  = Spacing,
    };
}

- (void)setIconInRightWithSpacing:(CGFloat)Spacing {
    CGFloat img_W = self.imageView.frame.size.width;
    CGFloat tit_W = self.titleLabel.frame.size.width;
    
    self.titleEdgeInsets = (UIEdgeInsets){
        .top    = 0,
        .left   = - (img_W + Spacing / 2),
        .bottom = 0,
        .right  =   (img_W + Spacing / 2),
    };
    
    self.imageEdgeInsets = (UIEdgeInsets){
        .top    = 0,
        .left   =   (tit_W + Spacing / 2),
        .bottom = 0,
        .right  = - (tit_W + Spacing / 2),
    };
}

- (void)setIconInTopWithSpacing:(CGFloat)Spacing {
    CGFloat img_W = self.imageView.frame.size.width;
    CGFloat img_H = self.imageView.frame.size.height;
    CGFloat tit_W = self.titleLabel.frame.size.width;
    CGFloat tit_H = self.titleLabel.frame.size.height;
    
    self.titleEdgeInsets = (UIEdgeInsets){
        .top    =   (tit_H / 2 + Spacing / 2),
        .left   = - (img_W / 2),
        .bottom = - (tit_H / 2 + Spacing / 2),
        .right  =   (img_W / 2),
    };
    
    self.imageEdgeInsets = (UIEdgeInsets){
        .top    = - (img_H / 2 + Spacing / 2),
        .left   =   (tit_W / 2),
        .bottom =   (img_H / 2 + Spacing / 2),
        .right  = - (tit_W / 2),
    };
}

- (void)setIconInBottomWithSpacing:(CGFloat)Spacing {
    CGFloat img_W = self.imageView.frame.size.width;
    CGFloat img_H = self.imageView.frame.size.height;
    CGFloat tit_W = self.titleLabel.frame.size.width;
    CGFloat tit_H = self.titleLabel.frame.size.height;
    
    self.titleEdgeInsets = (UIEdgeInsets){
        .top    = - (tit_H / 2 + Spacing / 2),
        .left   = - (img_W / 2),
        .bottom =   (tit_H / 2 + Spacing / 2),
        .right  =   (img_W / 2),
    };
    
    self.imageEdgeInsets = (UIEdgeInsets){
        .top    =   (img_H / 2 + Spacing / 2),
        .left   =   (tit_W / 2),
        .bottom = - (img_H / 2 + Spacing / 2),
        .right  = - (tit_W / 2),
    };
}
@end
```
