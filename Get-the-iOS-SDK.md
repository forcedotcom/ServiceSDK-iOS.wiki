![Snap-ins banner](http://forcedotcom.github.io/ServiceSDK-iOS/images/ServiceCloudMobileBanner.png)

Latest SDK version number: `238.0.0`. For more details, check out the [release notes](https://github.com/forcedotcom/ServiceSDK-iOS/releases).

## SDK Installation Options

### Option 1. Use Swift Package Manager

To add the frameworks for the Service Chat feature using Swift Package Manager, add a package dependency to your app using the following public URL: `https://github.com/Salesforce-Async-Messaging/Swift-Package-ServiceChat`.

### Option 2. Download the XCFramework Files

- [XCFramework Files](https://s3.amazonaws.com/salesforcesos.com/ios/servicesdk/238.0.0/ServiceSDK-238.0.0.zip)

When using the XCFramework files, you'll still need to run the supplied  [`prepare-framework`](https://developer.salesforce.com/docs/atlas.en-us.noversion.service_sdk_ios.meta/service_sdk_ios/ios_prepare_for_appstore.htm) script to strip unneeded architectures from the library before submitting to the app store. The script can be found at this location: `$SRCROOT/ServiceCore.xcframework/ios-arm64/ServiceCore.framework/prepare-framework`.

### Option 3. Get the SDK Using CocoaPods

* [CocoaPods Install](https://developer.salesforce.com/docs/atlas.en-us.noversion.service_sdk_ios.meta/service_sdk_ios/ios_install_sdk_cocoapods.htm)

## Installation Instructions

Once you have the SDK, you can follow the [installation instructions](https://developer.salesforce.com/docs/atlas.en-us.noversion.service_sdk_ios.meta/service_sdk_ios/ios_sdk_install_overview.htm).