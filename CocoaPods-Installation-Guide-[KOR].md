> [!NOTE]
> 이 문서는 **BidmadSDK-iOS 7.1.1 이하**를 CocoaPods 로 설치하는 방법입니다. CocoaPods 배포는 7.1.1 에서 중단되었으며, **7.2.0 부터는 Swift Package Manager 로만 배포**됩니다. 7.2.0 이상은 [설치 가이드](https://github.com/bidmad/Bidmad-iOS#bidmadsdk-installation-guide) 를 참고하십시오.

## CocoaPods 설치 가이드 (7.1.1 이하)

#### 개발 환경
- Xcode 최소 사양 26.0
- iOS Deployment Target : 14.0

#### SDK 설치 방법
1. Podfile 내부에 다음 코드 추가

> [!WARNING]
> 6.14.0 부터 `BidmadSDK/core` 서브스펙이 제거되었습니다. `pod "BidmadSDK", "version"` 형태로 선언하시고, 별도로 `BidmadGoogleGDPRAdapter` 의존성을 추가해주십시오.

```
# 사용하시는 최소 iOS 버전을 아래 라인에 기입해주세요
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
      # 사용하시는 최소 iOS 버전을 아래 라인에 기입해주세요
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '14.0'
    end
  end
end

```

  * 6.4.0 이상 버전부터 BidmadAdapterFNC, BidmadAdapterFC, BidmadAdapterDynamic 을 지원하지 않습니다. 6.3.X 이하 버전에서 6.4.0 이상 버전으로 업데이트를 원하시는 사용자는 "BidmadAdapterFNC, BidmadAdapterFC, BidmadAdapterDynamic" 의존성을 제거하고, 위에 기재된 의존성을 추가해 어댑터를 추가해주세요.

2. Terminal에서 다음 커맨드 입력

```
pod install
```

설치 이후의 앱 구성, 초기화 및 광고 연동 방법은 7.2.0 과 동일합니다. [README](https://github.com/bidmad/Bidmad-iOS#bidmadsdk-interface-guide) 의 인터페이스 가이드를 참고하십시오.
