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

이후, 해당 XIB를 사용해 BIDMADNativeAdView 인스턴스 생성해, [Native Ad Guide](https://github.com/bidmad/Bidmad-iOS/wiki/_new#native-ad-광고-로드-및-콜백-구현) 를 참고해 네이티브 광고 구현을 하십시오. <br>