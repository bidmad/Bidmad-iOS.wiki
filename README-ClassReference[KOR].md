## Class Reference for BidmadSDK-iOS [KR]

### BidmadBannerAd
- 배너 광고 클래스

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;BIDMADOpenBiddingBannerDelegate&gt; delegate</td>
    <td>배너 광고 Delegate 프로퍼티</td>
  </tr>
  <tr>
    <td>- (id)initWith:(UIViewController *) containerView:(UIView *) zoneID:(NSString *)</td>
    <td>배너 광고 초기화 메서드</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>배너 광고 로드 메서드</td>
  </tr>
  <tr>
    <td>- (void)setRefreshInterval:(NSInteger)</td>
    <td>배너 광고 새로고침 시간 설정 메서드</td>
  </tr>
  <tr>
    <td>- (void)hide</td>
    <td>배너 광고 숨기기 메서드</td>
  </tr>
  <tr>
    <td>- (void)show</td>
    <td>배너 광고 표시 메서드 (숨겼을 때)</td>
  </tr>
  <tr>
    <td>- (void)remove</td>
    <td>배너 광고 제거 메서드</td>
  </tr>
</tbody>
</table>

### BIDMADOpenBiddingBannerDelegate
- 배너 광고 콜백

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)onLoadAd:(OpenBiddingBanner *) info:(BidmadInfo *)</td>
    <td>로드되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onClickAd:(OpenBiddingBanner*) info:(BidmadInfo *)</td>
    <td>클릭되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onLoadFailAd:(OpenBiddingBanner *) error:(NSError *)</td>
    <td>오류가 발생하면 이 메서드가 호출됩니다</td>
  </tr>
</tbody>
</table>

### BidmadInterstitialAd
- 전면 광고 클래스 

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;BIDMADOpenBiddingInterstitialDelegate&gt; delegate</td>
    <td>전면 광고 Delegate 프로퍼티</td>
  </tr>
  <tr>
    <td>- (id)initWith:(UIViewController *) zoneID:(NSString *)</td>
    <td>전면 광고 초기화 메서드</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>전면 광고 로드 메서드</td>
  </tr>
  <tr>
    <td>- (void)show</td>
    <td>전면 광고 표시 메서드</td>
  </tr>
  <tr>
    <td>@property BOOL isAutoReload;</td>
    <td>자동으로 광고를 다시로드하려면 true로 설정하십시오 (광고가 표시되면 다른 광고가 자동으로 로드됨). 자동으로 다시로드하지 않으려면 false로 설정하십시오</td>
  </tr>
  <tr>
    <td>- (BOOL)isLoaded</td>
    <td>전면 광고가 로드되었는지 확인합니다</td>
  </tr>
</tbody>
</table>

### BIDMADOpenBiddingInterstitialDelegate
- 전면 광고 콜백 

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)onLoadAd:(OpenBiddingInterstitial *) info:(BidmadInfo *)</td>
    <td>로드되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onShowAd:(OpenBiddingInterstitial *) info:(BidmadInfo *)</td>
    <td>표시되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onCloseAd:(OpenBiddingInterstitial *) info:(BidmadInfo *)</td>
    <td>닫히면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onLoadFailAd:(OpenBiddingInterstitial *) error:(NSError *)</td>
    <td>실패하면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onClickAd:(OpenBiddingInterstitial *) info:(BidmadInfo *)</td>
    <td>클릭되면 이 메서드가 호출됩니다</td>
  </tr>
</tbody>
</table>

### BidmadRewardAd
- 보상형 광고 클래스

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;BIDMADOpenBiddingRewardVideoDelegate&gt; delegate</td>
    <td>보상형 광고 Delegate 프로퍼티</td>
  </tr>
  <tr>
    <td>- (id)initWith:(UIViewController *) zoneID:(NSString *)</td>
    <td>보상형 광고 초기화 메서드</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>보상형 광고 로드 메서드</td>
  </tr>
  <tr>
    <td>- (void)show</td>
    <td>보상형 광고 표시 메서드</td>
  </tr>
  <tr>
    <td>@property BOOL isAutoReload;</td>
    <td>자동으로 광고를 다시로드하려면 true로 설정하십시오 (광고가 표시되면 다른 광고가 자동으로 로드됨). 자동으로 다시로드하지 않으려면 false로 설정하십시오</td>
  </tr>
  <tr>
    <td>- (BOOL)isLoaded</td>
    <td>보상형 광고가 로드되었는지 확인합니다</td>
  </tr>
</tbody>
</table>

### BIDMADOpenBiddingRewardVideoDelegate
- 보상형 광고 콜백

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)onSkipAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>건너뛰면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onLoadAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>로드되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onShowAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>표시되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onClickAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>클릭되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onCloseAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>닫히면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onCompleteAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>시청 성공 시 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onLoadFailAd:(OpenBiddingRewardVideo *) error:(NSError *)</td>
    <td>실패하면 이 메서드가 호출됩니다</td>
  </tr>
</tbody>
</table>

### BidmadFullscreenAd
- 전면 광고와 보상형 광고를 하나의 클래스로 사용할 수 있는 전체화면 광고 클래스 (v7.1.0 이상)

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;BidmadFullscreenAdDelegate&gt; delegate</td>
    <td>전체화면 광고 Delegate 프로퍼티</td>
  </tr>
  <tr>
    <td>- (id)initWithZoneID:(NSString *)</td>
    <td>전체화면 광고 초기화 메서드</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>전체화면 광고 로드 메서드</td>
  </tr>
  <tr>
    <td>- (void)showOn:(UIViewController *)</td>
    <td>전체화면 광고 표시 메서드</td>
  </tr>
  <tr>
    <td>@property BOOL isAutoReload;</td>
    <td>자동으로 광고를 다시로드하려면 true로 설정하십시오 (광고가 표시되면 다른 광고가 자동으로 로드됨). 자동으로 다시로드하지 않으려면 false로 설정하십시오</td>
  </tr>
</tbody>
</table>

### BidmadFullscreenAdDelegate
- 전체화면 광고 콜백

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)bidmadFullscreenLoadWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>로드되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenLoadFailWithAd:(BidmadFullscreenAd *) error:(NSError *)</td>
    <td>로드에 실패하면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenShowWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>표시되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenShowFailWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *) error:(NSError *)</td>
    <td>표시에 실패하면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenClickWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>클릭되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenSkipWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>건너뛰면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenCompleteWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>시청 성공 시 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenCloseWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>닫히면 이 메서드가 호출됩니다</td>
  </tr>
</tbody>
</table>

### BidmadAppOpenAd
- BidmadAppOpenAd 클래스

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;OpenBiddingAppOpenAdDelegate&gt; delegate</td>
    <td>AppOpen 광고 Delegate 프로퍼티</td>
  </tr>
  <tr>
    <td>- (id)initWith:(UIViewController *) zoneID:(NSString *)</td>
    <td>AppOpen 광고 초기화 메서드</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>AppOpen 광고 로드 메서드</td>
  </tr>
  <tr>
    <td>- (void)show</td>
    <td>AppOpen 광고 표시 메서드</td>
  </tr>
  <tr>
    <td>- (void)deregisterForAppOpenAd</td>
    <td>AppOpen 광고의 자동로드 해제 메서드</td>
  </tr>
  <tr>
    <td>- (BOOL)isLoaded</td>
    <td>AppOpen 광고가 로드되었는지 확인합니다</td>
  </tr>
</tbody>
</table>

### OpenBiddingAppOpenAdDelegate
- AppOpen 광고 콜백

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)onLoadAd:(OpenBiddingAppOpenAd *) info:(BidmadInfo *)</td>
    <td>로드되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onShowAd:(OpenBiddingAppOpenAd *) info:(BidmadInfo *)</td>
    <td>표시되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onClickAd:(OpenBiddingAppOpenAd *) info:(BidmadInfo *)</td>
    <td>클릭되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onCloseAd:(OpenBiddingAppOpenAd *) info:(BidmadInfo *)</td>
    <td>닫히면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onLoadFailAd:(OpenBiddingAppOpenAd *) error:(NSError *)</td>
    <td>실패하면 이 메서드가 호출됩니다</td>
  </tr>
</tbody>
</table>

### BidmadCommon
- BidmadCommon 클래스

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>+ (void)setAdvertiserTrackingEnabled:(BOOL)</td>
    <td>페이스북 광고 네트워크를 위한 광고주 추적 설정</td>
  </tr>
  <tr>
    <td>+ (BOOL)getAdvertiserTrackingEnabled</td>
    <td>광고주 추적 설정</td>
  </tr>
  <tr>
    <td>+ (void)reqAdTrackingAuthorizationWith:(void (^)(BidmadTrackingAuthorizationStatus))</td>
    <td>앱 추적 투명성 팝업 요청 및 표시</td>
  </tr>
  <tr>
    <td>+ (void)setIsChildDirectedAds:(BOOL)</td>
    <td>아동 사용 여부 설정 (COPPA 규정 준수)</td>
  </tr>
  <tr>
    <td>+ (void)setUserConsentStatusForCCPACompliance:(BOOL)</td>
    <td>CCPA 규정을 위한 동의 설정</td>
  </tr>
  <tr>
    <td>+ (void)setIsDebug:(BOOL)</td>
    <td>디버그 로그 노출 여부 설정</td>
  </tr>
  <tr>
    <td>+ (BOOL)isDebug</td>
    <td>디버그 로그 노출 여부 확인</td>
  </tr>
  <tr>
    <td>+ (NSString *)bidmadVersion</td>
    <td>bidmad 버전</td>
  </tr>
  <tr>
    <td>+ (void)setTestDeviceId:(NSString *)</td>
    <td>Google 광고 네트워크를 위한 테스트 디바이스 ID 설정</td>
  </tr>
  <tr>
    <td>+ (NSString *)testDeviceId</td>
    <td>테스트 디바이스 ID</td>
  </tr>
  <tr>
    <td>+ (NSNumber *)isChildDirectedTreament</td>
    <td>아동 지향 광고 설정 프로퍼티</td>
  </tr>
  <tr>
    <td>+ (NSNumber *)isUserConsentCCPA</td>
    <td>CCPA 동의 프로퍼티</td>
  </tr>
  <tr>
    <td>+ (void)initializeSdk</td>
    <td>BidmadSDK에서 지원하는 광고 네트워크 초기화</td>
  </tr>
  <tr>
    <td>+ (void)setCuid:(NSString *)</td>
    <td>서버 측 콜백을 위한 CUID 문자열 설정</td>
  </tr>
  <tr>
    <td>+ (void)setUseServerSideCallback:(BOOL)</td>
    <td>서버 측 콜백을 사용할지 여부 설정</td>
  </tr>
</tbody>
</table>

### BidmadNativeAd
- 네이티브 광고 클래스

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (id)initWithZoneID:(NSString *)zoneID</td>
    <td>네이티브 광고 초기화 메서드</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>네이티브 광고 로드 메서드</td>
  </tr>
  <tr>
    <td>- (void)setRootViewController:(UIViewController *) adView:(BIDMADNativeAdView *)</td>
    <td>광고를 보기 전에 뷰 컨트롤러와 광고 뷰를 설정</td>
  </tr>
  <tr>
    <td>- (void)removeAdView:(BIDMADNativeAdView *)</td>
    <td>셀이 테이블 뷰에서 사라지기 전에 광고를 광고 뷰에서 제거</td>
  </tr>
  <tr>
    <td>+ (BIDMADNativeAdView *)findAdViewFromSuperview:(UIView *)superview</td>
    <td>컨테이너 뷰에서 광고 뷰를 찾기</td>
  </tr>
  <tr>
    <td>@property id &lt;BidmadNativeAdDelegate&gt; delegate</td>
    <td>네이티브 광고 Delegate 프로퍼티</td>
  </tr>
  <tr>
    <td>@property (readonly) BOOL isLoaded</td>
    <td>광고가 로드되었는지 확인</td>
  </tr>
  <tr>
    <td>@property (nonatomic, strong) NSString *zoneID</td>
    <td>네이티브 광고와 연결된 존 ID</td>
  </tr>
</tbody>
</table>

### BidmadNativeAdDelegate
- 네이티브 광고 콜백

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)onLoadAd:(BidmadNativeAd *)bidmadAd info:(BidmadInfo *)</td>
    <td>로드되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onClickAd:(BidmadNativeAd *)bidmadAd info:(BidmadInfo *)</td>
    <td>클릭되면 이 메서드가 호출됩니다</td>
  </tr>
  <tr>
    <td>- (void)onLoadFailAd:(BidmadNativeAd *) error:(NSError *)</td>
    <td>오류 발생 시 이 메서드가 호출됩니다</td>
  </tr>
</tbody>
</table>

### BidmadAdFreeInformation
- 이 클래스는 광고를 표시하거나 숨겨야 할 때 사용자에게 알려주는 이벤트를 제공합니다.

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>+ (BidmadAdFreeInformationStatus)status</td>
    <td>광고 무료 상태의 현재 상태</td>
  </tr>
  <tr>
    <td>+ (void)setDelegate:(id&lt;BidmadAdFreeInformationDelegate&gt;)</td>
    <td>콜백이 제공될 Delegate 설정. 상태 변경 시 콜백이 제공됩니다</td>
  </tr>
</tbody>
</table>

### BidmadAdFreeInformationDelegate
- 이 Delegate는 광고 무료 상태의 변경 사항을 알려주기 위해 설정됩니다.

<table>
<thead>
  <tr>
    <th>메서드</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)didAdFreeInformationStatusChange:(BidmadAdFreeInformationStatus)</td>
    <td>상태가 변경되면 이 메서드가 호출됩니다</td>
  </tr>
</tbody>
</table>

### BidmadAdFreeInformationStatus
- 이것은 광고가 차단되어야 하는지 (표시되지 않음) 아니면 통과되어야 하는지 (표시됨) 상태를 나타내는 열거형 구조체입니다.

<table>
<thead>
  <tr>
    <th>Case</th>
    <th>설명</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>BidmadAdFreeInformationStatusPassed</td>
    <td>사용자에게 광고를 표시해야 합니다</td>
  </tr>
  <tr>
    <td>BidmadAdFreeInformationStatusBlocked</td>
    <td>사용자에게 광고를 표시하지 않아야 합니다</td>
  </tr>
</tbody>
</table>
