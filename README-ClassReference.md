## Class Reference for BidmadSDK-iOS

### BidmadBannerAd
- Banner Ad Class

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;BIDMADOpenBiddingBannerDelegate&gt; delegate</td>
    <td>Banner Ad Delegate Property</td>
  </tr>
  <tr>
    <td>- (id)initWith:(UIViewController *) containerView:(UIView *) zoneID:(NSString *)</td>
    <td>Banner Ad Init Method</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>Banner Ad Load Method </td>
  </tr>
  <tr>
    <td>- (void)setRefreshInterval:(NSInteger)</td>
    <td>Banner Ad Refresh Time Setting Method</td>
  </tr>
  <tr>
    <td>- (void)hide</td>
    <td>Banner Ad Hiding Method</td>
  </tr>
  <tr>
    <td>- (void)show</td>
    <td>Banner Ad Showing Method (When Hidden)</td>
  </tr>
  <tr>
    <td>- (void)remove</td>
    <td>Banner Ad Removal Method</td>
  </tr>
</tbody>
</table>

### BIDMADOpenBiddingBannerDelegate
- Banner Ad Callback

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)onLoadAd:(OpenBiddingBanner *) info:(BidmadInfo *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onClickAd:(OpenBiddingBanner*) info:(BidmadInfo *)</td>
    <td>If Clicked, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onLoadFailAd:(OpenBiddingBanner *) error:(NSError *)</td>
    <td>If Error, this method gets called</td>
  </tr>
</tbody>
</table>

###  BidmadInterstitialAd
-  Interstitial Ad Class 

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;BIDMADOpenBiddingInterstitialDelegate&gt; delegate</td>
    <td>Interstitial Ad Delegate Property</td>
  </tr>
  <tr>
    <td>- (id)initWith:(UIViewController *) zoneID:(NSString *)</td>
    <td>Interstitial Ad Init Method</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>Interstitial Ad Load Method </td>
  </tr>
  <tr>
    <td>- (void)show</td>
    <td>Interstitial Ad Show Method</td>
  </tr>
  <tr>
    <td>@property BOOL isAutoReload;</td>
    <td>Set true for auto-reload ad (when ad is shown, another ad is loaded automatically). Set false for NO auto reload</td>
  </tr>
  <tr>
    <td>- (BOOL)isLoaded</td>
    <td>Check if the Interstitial Ad is loaded</td>
  </tr>
</tbody>
</table>

###  BIDMADOpenBiddingInterstitialDelegate
-  Interstitial Callbacks 

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)onLoadAd:(OpenBiddingInterstitial *) info:(BidmadInfo *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onShowAd:(OpenBiddingInterstitial *) info:(BidmadInfo *)</td>
    <td>If shown, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onCloseAd:(OpenBiddingInterstitial *) info:(BidmadInfo *)</td>
    <td>If closed, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onLoadFailAd:(OpenBiddingInterstitial *) error:(NSError *)</td>
    <td>If failed, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onClickAd:(OpenBiddingInterstitial *) info:(BidmadInfo *)</td>
    <td>If clicked, this mehtod gets called</td>
  </tr>
</tbody>
</table>

###  BidmadRewardAd
- Reward Ad Class 

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;BIDMADOpenBiddingRewardVideoDelegate&gt; delegate</td>
    <td>Reward Ad Delegate Property</td>
  </tr>
  <tr>
    <td>- (id)initWith:(UIViewController *) zoneID:(NSString *)</td>
    <td>Reward Ad Init Method</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>Reward Ad Load Method </td>
  </tr>
  <tr>
    <td>- (void)show</td>
    <td>Reward Ad Show Method</td>
  </tr>
  <tr>
    <td>@property BOOL isAutoReload;</td>
    <td>Set true for auto-reload ad (when ad is shown, another ad is loaded automatically). Set false for NO auto reload</td>
  </tr>
  <tr>
    <td>- (BOOL)isLoaded</td>
    <td>Check if the Reward Ad is loaded</td>
  </tr>
</tbody>
</table>

###  BIDMADOpenBiddingRewardVideoDelegate
-  Reward Callbacks 

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)onSkipAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>If skipped, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onLoadAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onShowAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>If shown, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onClickAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>If Clicked, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onCloseAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>If closed, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onCompleteAd:(OpenBiddingRewardVideo *) info:(BidmadInfo *)</td>
    <td>If watching success, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onLoadFailAd:(OpenBiddingRewardVideo *) error:(NSError *)</td>
    <td>If failed, this method gets called</td>
  </tr>
</tbody>
</table>

###  BidmadFullscreenAd
-  Fullscreen Ad Class handling both interstitial and rewarded ads (v7.1.0 or higher)

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;BidmadFullscreenAdDelegate&gt; delegate</td>
    <td>Fullscreen Ad Delegate Property</td>
  </tr>
  <tr>
    <td>- (id)initWithZoneID:(NSString *)</td>
    <td>Fullscreen Ad Init Method</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>Fullscreen Ad Load Method</td>
  </tr>
  <tr>
    <td>- (void)showOn:(UIViewController *)</td>
    <td>Fullscreen Ad Show Method</td>
  </tr>
  <tr>
    <td>@property BOOL isAutoReload;</td>
    <td>Set true for auto-reload ad (when ad is shown, another ad is loaded automatically). Set false for NO auto reload</td>
  </tr>
</tbody>
</table>

###  BidmadFullscreenAdDelegate
-  Fullscreen Ad Callbacks

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)bidmadFullscreenLoadWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenLoadFailWithAd:(BidmadFullscreenAd *) error:(NSError *)</td>
    <td>If failed to load, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenShowWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>If shown, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenShowFailWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *) error:(NSError *)</td>
    <td>If failed to show, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenClickWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>If clicked, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenSkipWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>If skipped, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenCompleteWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>If watching success, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)bidmadFullscreenCloseWithAd:(BidmadFullscreenAd *) info:(BidmadInfo *)</td>
    <td>If closed, this method gets called</td>
  </tr>
</tbody>
</table>

###  BidmadAppOpenAd
-  BidmadAppOpenAd Class 

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;OpenBiddingAppOpenAdDelegate&gt; delegate</td>
    <td>AppOpen Ad Delegate Property</td>
  </tr>
  <tr>
    <td>- (id)initWith:(UIViewController *) zoneID:(NSString *)</td>
    <td>AppOpen Ad Init Method</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>AppOpen Ad Load Method </td>
  </tr>
  <tr>
    <td>- (void)show</td>
    <td>AppOpen Ad Show Method</td>
  </tr>
  <tr>
    <td>- (void)deregisterForAppOpenAd</td>
    <td>AppOpen Ad Deregister from Auto Loading</td>
  </tr>
  <tr>
    <td>- (BOOL)isLoaded</td>
    <td>Check if the AppOpen Ad is loaded</td>
  </tr>
</tbody>
</table>

###  OpenBiddingAppOpenAdDelegate
-  AppOpen Ad Callbacks 

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)onLoadAd:(OpenBiddingAppOpenAd *) info:(BidmadInfo *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onShowAd:(OpenBiddingAppOpenAd *) info:(BidmadInfo *)</td>
    <td>If shown, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onClickAd:(OpenBiddingAppOpenAd *) info:(BidmadInfo *)</td>
    <td>If Clicked, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onCloseAd:(OpenBiddingAppOpenAd *) info:(BidmadInfo *)</td>
    <td>If closed, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onLoadFailAd:(OpenBiddingAppOpenAd *) error:(NSError *)</td>
    <td>If failed, this method gets called</td>
  </tr>
</tbody>
</table>

### BidmadCommon
- BidmadCommon Class

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>+ (void)setAdvertiserTrackingEnabled:(BOOL)</td>
    <td>Advertiser Tracking Setting for Facebook Ad Network</td>
  </tr>
  <tr>
    <td>+ (BOOL)getAdvertiserTrackingEnabled</td>
    <td>Get Advertiser Tracking Setting</td>
  </tr>
  <tr>
    <td>+ (void)reqAdTrackingAuthorizationWith:(void (^)(BidmadTrackingAuthorizationStatus))</td>
    <td>Request and Show App Tracking Transparency Popup</td>
  </tr>
  <tr>
    <td>+ (void)setIsChildDirectedAds:(BOOL)</td>
    <td>Set if child is using for COPPA Compliance</td>
  </tr>
  <tr>
    <td>+ (void)setUserConsentStatusForCCPACompliance:(BOOL)</td>
    <td>Set consent for CCPA Compliance</td>
  </tr>
  <tr>
    <td>+ (void)setIsDebug:(BOOL)</td>
    <td>Expose debug logs</td>
  </tr>
  <tr>
    <td>+ (BOOL)isDebug</td>
    <td>Get if Debug logs are exposed</td>
  </tr>
  <tr>
    <td>+ (NSString *)bidmadVersion</td>
    <td>Get the bidmad version</td>
  </tr>
  <tr>
    <td>+ (void)setTestDeviceId:(NSString *)</td>
    <td>Set Test Device ID for Google Ad Networks</td>
  </tr>
  <tr>
    <td>+ (NSString *)testDeviceId</td>
    <td>Get Test Device ID</td>
  </tr>
  <tr>
    <td>+ (NSNumber *)isChildDirectedTreament</td>
    <td>Get Property of Child directed ad setting</td>
  </tr>
  <tr>
    <td>+ (NSNumber *)isUserConsentCCPA</td>
    <td>Get Property of CCPA Consent</td>
  </tr>
  <tr>
    <td>+ (void)initializeSdk</td>
    <td>Initialize Ad Networks supported by BidmadSDK</td>
  </tr>
  <tr>
    <td>+ (void)setCuid:(NSString *)</td>
    <td>Set the CUID string for server side callback</td>
  </tr>
  <tr>
    <td>+ (void)setUseServerSideCallback:(BOOL)</td>
    <td>Set whether server side callback should be used</td>
  </tr>
</tbody>
</table>

### BidmadNativeAd
- Native Ad Class

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (id)initWithZoneID:(NSString *)zoneID</td>
    <td>Native Ad Init Method</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>Native Ad Load Method</td>
  </tr>
  <tr>
    <td>- (void)setRootViewController:(UIViewController *) adView:(BIDMADNativeAdView *)</td>
    <td>Setting the view controller and ad view before viewing the ad</td>
  </tr>
  <tr>
    <td>- (void)removeAdView:(BIDMADNativeAdView *)</td>
    <td>Removing the ad from ad view before the cell disappears from table view</td>
  </tr>
  <tr>
    <td>+ (BIDMADNativeAdView *)findAdViewFromSuperview:(UIView *)superview</td>
    <td>find the ad view from the container view</td>
  </tr>
  <tr>
    <td>@property id &lt;BidmadNativeAdDelegate&gt; delegate</td>
    <td>Native Ad Delegate Property</td>
  </tr>
  <tr>
    <td>@property (readonly) BOOL isLoaded</td>
    <td>Check if the ad is loaded</td>
  </tr>
  <tr>
    <td>@property (nonatomic, strong) NSString *zoneID</td>
    <td>Get the zone id associated with the native ad</td>
  </tr>
</tbody>
</table>

### BidmadNativeAdDelegate
- Native Ad Callback

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)onLoadAd:(BidmadNativeAd *)bidmadAd</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onClickAd:(BidmadNativeAd *)bidmadAd</td>
    <td>If Clicked, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)onLoadFailAd:(BidmadNativeAd *) error:(NSError *)</td>
    <td>If Error, this method gets called</td>
  </tr>
</tbody>
</table>

### BidmadAdFreeInformation
- This class provides events to let user know when to show or hide advertisements

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>+ (BidmadAdFreeInformationStatus)status</td>
    <td>the current status of ad free</td>
  </tr>
  <tr>
    <td>+ (void)setDelegate:(id&lt;BidmadAdFreeInformationDelegate&gt;)</td>
    <td>setting the delegate where callback will be given to. The callback will be given when the status changes</td>
  </tr>
</tbody>
</table>

### BidmadAdFreeInformationDelegate
- This delegate is set to let the app know changes in ad free status 

<table>
<thead>
  <tr>
    <th>Function</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)didAdFreeInformationStatusChange:(BidmadAdFreeInformationStatus)</td>
    <td>When the status changes, this function gets called</td>
  </tr>
</tbody>
</table>

### BidmadAdFreeInformationStatus
- This is an enum structurue that shows status whether the advertisement should be blocked (not shown) or passed (shown).

<table>
<thead>
  <tr>
    <th>Case</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>BidmadAdFreeInformationStatusPassed</td>
    <td>Advertisement should be shown to the user of your app</td>
  </tr>
  <tr>
    <td>BidmadAdFreeInformationStatusBlocked</td>
    <td>Advertisement should not be shown to the user of your app</td>
  </tr>
</tbody>
</table>
