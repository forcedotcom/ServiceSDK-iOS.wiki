If you’d like to take advantage of the dark mode support in iOS 13 when using the Service SDK, you can simply [customize the SDK colors](http://forcedotcom.github.io/ServiceSDK-iOS/releases/api/220.1/color-branding.html) using dynamic `UIColor` values.

Here's an example in Swift:

```swift
let lightColor = // your custom light color
let darkColor = // your custom dark color

var dynamicColor: UIColor {

    // If you support earlier versions, then check
    // the version before providing dynamic colors…
    if #available(iOS 13.0, *) {

        return UIColor {
            (traitCollection: UITraitCollection) -> UIColor in
                switch traitCollection.userInterfaceStyle {
                case .dark:
                    return darkColor
                default:
                    return lightColor
                }
        }
    } else {
        // For older versions, just return the standard color
        return lightColor
    }
}
```

And in Objective-C:

```objc
UIColor *lightColor = // your custom light color;
UIColor *darkColor = // your custom dark color;

UIColor *dynamicColor = nil;
if (@available(iOS 13.0, *)) {
    dynamicColor = 
      [UIColor colorWithDynamicProvider:^UIColor * _Nonnull(UITraitCollection * _Nonnull traitCollection) {
        UIColor *resolvedColor = light;
        switch (traitCollection.userInterfaceStyle) {
            case UIUserInterfaceStyleDark: {
                 resolvedColor = darkColor;
                 break;
             }
             default: {
                 resolvedColor = lightColor;
                 break;
             }
         }
         return resolvedColor;
    }];
} else {
    dynamicColor = lightColor;
}
```

Pass this dynamic color object to the `SCAppearanceConfiguration` object just as you would any other color. For example:

```swift
// Create appearance configuration instance
let appearance = SCAppearanceConfiguration()

// Customize color tokens using dynamic colors
appearance.setColor(dynamicColor, forName: .brandPrimary)
// ... customize other colors

// Save configuration instance
ServiceCloud.shared().appearanceConfiguration = appearance
```