# AppOpen and NativeAd Migration Guide for 6.4.0
---

## AppOpenAd
- 버전 7.0 이상부터 AppOpen 광고 타입의 Show 메서드가 변경되었습니다. AppOpen 광고 내 Show 메서드 호출 시 다음과 같이 변경해주세요:

```objective-c
#pragma mark ** 기존 코드 **
BidmadAppOpenAd *appOpenAd;
[appOpenAd show];

#pragma mark ** 새로운 인터페이스 **
BidmadAppOpenAd *appOpenAd;
// Show 메서드 호출 시, UIViewController 전달이 필요합니다.
[appOpenAd showOnViewController:self];
```

## NativeAd
- 버전 7.0 이상부터 BidmadSDK는 advertiserViewCustom, starRatingViewCustom, priceViewCustom, storeViewCustom 네이티브 레이아웃 지원을 중단하게 되었습니다. 이에 따라, 구현하신 NativeAd 레이아웃 XIB 파일 내 advertiserViewCustom, starRatingViewCustom, priceViewCustom, storeViewCustom를 제거해주세요.
![Remove_unsupported_layout](https://i.imgur.com/WlUMnjW.png)
