> [!NOTE]
> This page covers installing **BidmadSDK-iOS 7.1.1 or earlier** with CocoaPods. CocoaPods distribution stopped at 7.1.1; **from 7.2.0 BidmadSDK ships through Swift Package Manager only**. For 7.2.0 and later, see the [Installation Guide](https://github.com/bidmad/Bidmad-iOS/blob/main/README%5BEN%5D.md#bidmadsdk-installation-guide).

## CocoaPods Installation Guide (7.1.1 and earlier)

#### Development Environment
- Xcode minimum version of 26.0 required
- iOS Deployment Target : 14.0

#### Installation Guide
1. Add the following code inside the Podfile

> [!WARNING]
> Starting from 6.14.0, the `BidmadSDK/core` subspec has been removed. Use `pod "BidmadSDK", "version"` and add `BidmadGoogleGDPRAdapter` as a separate dependency.

```
# Please set the minimum iOS version here
platform :ios, "14.0"

target "BidmadSDKTest" do

  use_frameworks!
  pod "BidmadSDK", "7.1.1"
  pod "BidmadGoogleGDPRAdapter", "7.1.1"
  pod "OpenBiddingHelper", "7.1.1"
  pod "BidmadAdFitAdapter", "3.18.3.15.0"
  pod "BidmadAppLovinAdapter", "13.6.2.15.0"
  pod "BidmadFyberAdapter", "8.4.6.15.0"
  pod "BidmadGoogleAdManagerAdapter", "13.2.0.15.0"
  pod "BidmadGoogleAdMobAdapter", "13.2.0.15.0"
  pod "BidmadMobwithAdapter", "2.0.0.15.1"
  pod "BidmadORTBAdapter", "1.0.0.15.0"
  pod "BidmadPangleAdapter", "7.9.0.8.15.0"
  pod "BidmadPremiumAdsGoogleAdapter", "1.0.6.15.0"
  pod "BidmadTaboolaAdapter", "3.9.12.15.1"
  pod "BidmadTeadsAdapter", "6.1.0.15.0"
  pod "BidmadUnityAdsAdapter", "4.17.0.15.0"
  pod "BidmadVungleAdapter", "7.7.2.15.0"
  pod "BidmadPartners/AdMobBidding", "1.0.13"

end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      # Please set the minimum iOS version here
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '14.0'
    end
  end
end

```

  * From version 6.4.0 onwards, BidmadAdapterFNC, BidmadAdapterFC, and BidmadAdapterDynamic are not supported. Users who wish to update from version 6.3.X or below to version 6.4.0 or above should remove the dependencies for "BidmadAdapterFNC, BidmadAdapterFC, BidmadAdapterDynamic" and add the adapter by including the dependencies mentioned above.

2. Enter the following command in Terminal

```
pod install
```

App configuration, initialization and the ad interfaces are the same as in 7.2.0: see the interface guide in the [README](https://github.com/bidmad/Bidmad-iOS/blob/main/README%5BEN%5D.md#bidmadsdk-interface-guide).
