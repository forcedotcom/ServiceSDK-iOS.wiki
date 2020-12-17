![Snap-ins banner](http://forcedotcom.github.io/ServiceSDK-iOS/images/ServiceCloudMobileBanner.png)

Latest SDK version number: `224.0.2`. For more details, check out the [release notes](https://github.com/forcedotcom/ServiceSDK-iOS/releases).

## Download Options

You can get the latest version of the SDK by downloading the SDK framework files or by using [CocoaPods](https://cocoapods.org/).

### Option 1. Download the XCFramework Files

- [XCFramework Files](https://s3.amazonaws.com/salesforcesos.com/ios/servicesdk/224.0.2/XCFramework/ServiceSDK-224.0.2.xcframework.dmg)

When using the XCFramework files, you'll still need to run the supplied  [`prepare-framework`](https://developer.salesforce.com/docs/atlas.en-us.noversion.service_sdk_ios.meta/service_sdk_ios/ios_prepare_for_appstore.htm) script to strip unneeded architectures from the library before submitting to the app store. The script can be found at this location: `$SRCROOT/ServiceCore.xcframework/ios-arm64_armv7/ServiceCore.framework/prepare-framework`.

### Option 2. Download the Standard Framework Files

- [Standard Framework Files](https://dfc-data-production.s3.amazonaws.com/files/service_sdk_ios/224.0.2/ServiceSDK-224.0.2.zip)

> :warning: The standard framework files don't work with Xcode 12.3 and later. If you are using Xcode 12.3, use the XCFramework files.

### Option 3. Get the SDK Using CocoaPods

* [CocoaPods Install](https://developer.salesforce.com/docs/atlas.en-us.noversion.service_sdk_ios.meta/service_sdk_ios/ios_install_sdk_cocoapods.htm)

> :warning: This CocoaPods installation doesn't currently work with Xcode 12.3 and later. If you are using Xcode 12.3, use the XCFramework files.

## Installation Instructions

Once you have the SDK, you can follow the [installation instructions](https://developer.salesforce.com/docs/atlas.en-us.noversion.service_sdk_ios.meta/service_sdk_ios/ios_sdk_install_overview.htm).