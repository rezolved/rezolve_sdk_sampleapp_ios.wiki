## Requirements[](#requirements)
The minimum supported iOS version currently is **iOS 12** which is available in more than 98% of devices in circulation globally. The target IDE for interacting with the SDK is **Xcode 12** onwards.

- [x] macOS 11.x (or later)
- [x] Xcode 12.x with Swift 5.x (or later)
- [x] Latest version of CocoaPods

## Get API access[](#get-api-access)
In order to gain access Rezolve's services, you will need to fill-in and submit our request form which can be found here:

[Request a personalised API Key](https://docs.rezolve.com/docs/ios/license.html)

## Open Source SDK Sample app[](#open-source-sdk-sample-app)
The most convenient way to get started with **SDK integration** is to get familiar with our **SDK Sample app** hosted right here on **GitHub**. This is a complete Xcode project that produces a working application, showcasing the majority of the features described in this documentation.

> :information_source: Remember to fill-in your API details in the file `Config.swift` before attempting to compile and run the SDK Sample app.

## SDK Setup[](#sdk-setup)
The **Rezolve Inside™ SDK** is distributed through [CocoaPods](https://cocoapods.org/about). In order to proceed with installing the SDK, as a prerequisite, first install the latest version of CocoaPods:

`sudo gem install cocoapods`

Now, you are ready to include the SDK in the `Podfile` of your own project. Keep in mind that `Sample` is just a placeholder, and should be substituted by your own App Target name:

```js
platform :ios, '12.0'

use_modular_headers!

target 'Sample' do
  pod 'RezolveSDK'
end
```

Don’t forget to use the `.xcworkspace` file to open your project in Xcode, instead of the `.xcodeproj` file, from here on out. As a final step, in order to download the actual SDK binary locally, please execute the following in terminal:

`pod install`

> :information_source: We encourage you to update your workspace with every new release of RezolveSDK by using `pod update RezolveSDK`.
