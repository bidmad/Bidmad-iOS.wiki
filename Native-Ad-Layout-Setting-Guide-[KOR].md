# Native Ad Layout Setting Guide
---
BidmadSDK Native Ad 는 레이아웃을 구성을 위해 다음과 같은 요소를 제공하고 있습니다. 

- mediaViewCustom : 네트워크에서 받은 광고 이미지를 출력할 뷰
- iconViewCustom : 네트워크에서 받은 광고 아이콘을 출력할 뷰
- bodyViewCustom : 본문 노출을 위한 텍스트 뷰
- headlineViewCustom : 타이틀 노출을 위한 텍스트 뷰
- callToActionViewCustom : 액션 수행을 위한 버튼 뷰
- advertiserViewCustom : 광고주 이름을 노출하기 위한 Label 뷰
- starRatingViewCustom : 앱 설치 광고일 경우, 평점을 노출하기 위한 뷰
- priceViewCustom : 가격에 대한 노출을 위한 Label 뷰
- storeViewCustom : 앱스토어 이름 노출을 위한 Label 뷰

아래는 Sample에 첨부된 Native Ad Layout 중 XIB 파일 중, BIDMADNativeAdView 클래스 및 Outlet 설정에 대한 부분입니다.

1. 광고를 노출시킬 뷰 요소 상단 Parent View 를 "BIDMADNativeAdView" 클래스로 설정합니다.
![Layout_Guide_1](https://i.imgur.com/32ciAsN.png)

2. 광고를 노출시킬 뷰들을 BIDMADNativeAdView 내부 Outlet Property 와 연결시킵니다.
![Layout_Guide_2](https://i.imgur.com/triKu4B.png)

이후, 해당 XIB를 사용해 BIDMADNativeAdView 인스턴스 생성 및 BIDMADNativeAd 인스턴스 로드 이후, <br>
아래 예시와 같이 BidmadNativeAdLoader 클래스 메서드 "setupFor: viewController: adView:" 를 사용해 <br> 생성한 BIDMADNativeAdView, BIDMADNativeAd, ViewController 를 등록합니다.

```
BIDMADNativeAd *adData = loadedAdData;
BIDMADNativeAdView *adView = NSBundle.mainBundle().loadNibNamed("NativeAd", owner: self, topLevelObjects: nil);

// 먼저 XIB 파일을 통해 가져온 BIDMADNativeAdView 와 로드된 BIDMADNativeAd 를 등록
[BidmadNativeAdLoader setupFor:adData viewController:self adView:adView];   

// 이후 BIDMADNativeAd 인스턴스 내부 광고 데이터를 가져와 UI 세팅
if (adData.headline != nil) {
    [adView.headlineViewCustom setText:adData.headline];
} else {
    [adView.headlineViewCustom setHidden:YES];
}

if (adData.body != nil) {
    [adView.bodyViewCustom setText:adData.body];
} else {
    [adView.bodyViewCustom setHidden:YES];
}

if (adData.callToAction != nil) {
    [adView.callToActionViewCustom setTitle:adData.callToAction forState:UIControlStateNormal];
} else {
    [adView.callToActionViewCustom setHidden:YES];
}

if (adData.icon != nil) {
    [adView.iconViewCustom setImage:adData.icon];
} else {
    [adView.iconViewCustom setHidden:YES];
}

if (adData.starRating != nil) {
    [adView.starRatingViewCustom performSelector:@selector(setText:) withObject:[NSString stringWithFormat:@"%@ ⭐️", adData.starRating]];
} else {
    [adView.starRatingViewCustom setHidden:YES];
}

if (adData.store != nil) {
    [adView.storeViewCustom setText:adData.store];
} else {
    [adView.storeViewCustom setHidden:YES];
}

if (adData.price != nil) {
    [adView.priceViewCustom setText:adData.price];
} else {
    [adView.priceViewCustom setHidden:YES];
}

if (adData.advertiser != nil) {
    [adView.advertiserViewCustom setText:adData.advertiser];
} else {
    [adView.advertiserViewCustom setHidden:YES];
} 
```