# AppOpen and NativeAd Migration Guide for 6.4.0
---

## AppOpenAd
- The Show method of the AppOpen ad type has changed starting from version 7.0 and higher. When calling the Show method in an AppOpen ad, change it as follows:

```objective-c
#pragma mark ** Existing code **
BidmadAppOpenAd *appOpenAd;
[appOpenAd show];

#pragma mark ** New interface **
BidmadAppOpenAd *appOpenAd;
// When calling the Show method, passing UIViewController is required.
[appOpenAd showOnViewController:self];
```

## NativeAd
- Starting from version 7.0, BidmadSDK no longer supports advertiserViewCustom, starRatingViewCustom, priceViewCustom, and storeViewCustom native layouts. Accordingly, please remove advertiserViewCustom, starRatingViewCustom, priceViewCustom, and storeViewCustom from the NativeAd layout XIB file.
![Remove_unsupported_layout](https://i.imgur.com/WlUMnjW.png)
