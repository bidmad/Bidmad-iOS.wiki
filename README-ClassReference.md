## Class Reference for BidmadSDK-iOS

### BidmadBannerAd
- Banner Ad Class

<table>
<thead>
  <tr>
    <th>Function </th>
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
    <td>- (void)setCUID:(NSString *)</td>
    <td>Banner Ad Set CUID Method</td>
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
    <th>Function </th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)BIDMADOpenBiddingBannerLoad:(OpenBiddingBanner *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingBannerClick:(OpenBiddingBanner *)</td>
    <td>If Clicked, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingBannerAllFail:(OpenBiddingBanner *)</td>
    <td>If Error, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingBannerClosed:(OpenBiddingBanner *)</td>
    <td>If Closed, this method gets called</td>
  </tr>
</tbody>
</table>

###  BidmadInterstitialAd
-  Interstitial Ad Class 

<table>
<thead>
  <tr>
    <th>Function </th>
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
    <td>- (void)setCUID:(NSString *)</td>
    <td>Interstitial Ad Set CUID Method</td>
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
    <th>Function </th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)BIDMADOpenBiddingInterstitialLoad:(OpenBiddingInterstitial *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingInterstitialShow:(OpenBiddingInterstitial *)</td>
    <td>If shown, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingInterstitialClose:(OpenBiddingInterstitial *)</td>
    <td>If closed, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingInterstitialAllFail:(OpenBiddingInterstitial *)</td>
    <td>If failed, this method gets called</td>
  </tr>
</tbody>
</table>

###  BidmadRewardAd
- Reward Ad Class 

<table>
<thead>
  <tr>
    <th>Function </th>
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
    <td>- (void)setCUID:(NSString *)</td>
    <td>Reward Ad Set CUID Method</td>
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
    <th>Function </th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)BIDMADOpenBiddingRewardSkipped:(OpenBiddingRewardVideo *)</td>
    <td>If skipped, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingRewardVideoLoad:(OpenBiddingRewardVideo *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingRewardVideoShow:(OpenBiddingRewardVideo *)</td>
    <td>If shown, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingRewardVideoClick:(OpenBiddingRewardVideo *)</td>
    <td>If Clicked, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingRewardVideoClose:(OpenBiddingRewardVideo *)</td>
    <td>If closed, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingRewardVideoSucceed:(OpenBiddingRewardVideo *)</td>
    <td>If watching success, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOpenBiddingRewardVideoAllFail:(OpenBiddingRewardVideo *)</td>
    <td>If failed, this method gets called</td>
  </tr>
</tbody>
</table>

###  RewardInterstitialAd
- RewardInterstitial Ad Class

<table>
<thead>
  <tr>
    <th>Function </th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;OpenBiddingRewardInterstitialDelegate&gt; delegate</td>
    <td>RewardInterstitial Ad Delegate Property</td>
  </tr>
  <tr>
    <td>- (id)initWith:(UIViewController *) zoneID:(NSString *)</td>
    <td>RewardInterstitial Ad Init Method</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>RewardInterstitial Ad Load Method </td>
  </tr>
  <tr>
    <td>- (void)show</td>
    <td>RewardInterstitial Ad Show Method</td>
  </tr>
  <tr>
    <td>- (void)setCUID:(NSString *)</td>
    <td>RewardInterstitial Ad Set CUID Method</td>
  </tr>
  <tr>
    <td>@property BOOL isAutoReload;</td>
    <td>Set true for auto-reload ad (when ad is shown, another ad is loaded automatically). Set false for NO auto reload</td>
  </tr>
  <tr>
    <td>- (BOOL)isLoaded</td>
    <td>Check if the RewardInterstitial Ad is loaded</td>
  </tr>
</tbody>
</table> 

###  OpenBiddingRewardInterstitialDelegate
- RewardInterstitial Ad Callbacks

<table>
<thead>
  <tr>
    <th>Function </th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)OpenBiddingRewardInterstitialLoad:(OpenBiddingRewardInterstitial *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)OpenBiddingRewardInterstitialShow:(OpenBiddingRewardInterstitial *)</td>
    <td>If shown, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)OpenBiddingRewardInterstitialClick:(OpenBiddingRewardInterstitial *)</td>
    <td>If Clicked, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)OpenBiddingRewardInterstitialClose:(OpenBiddingRewardInterstitial *)</td>
    <td>If closed, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)OpenBiddingRewardInterstitialSkipped:(OpenBiddingRewardInterstitial *)</td>
    <td>If skipped, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)OpenBiddingRewardInterstitialSuccess:(OpenBiddingRewardInterstitial *)</td>
    <td>If watching success, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)OpenBiddingRewardInterstitialAllFail:(OpenBiddingRewardInterstitial *)</td>
    <td>If failed, this method gets called</td>
  </tr>
</tbody>
</table>

###  BidmadOfferwallAd
- Offerwall Ad Class

<table>
<thead>
  <tr>
    <th>Function </th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>@property id &lt;BIDMADOfferwallDelegate&gt; delegate</td>
    <td>Offerwall Ad Delegate Property</td>
  </tr>
  <tr>
    <td>- (id)initWith:(UIViewController *) zoneID:(NSString *)</td>
    <td>Offerwall Ad Init Method</td>
  </tr>
  <tr>
    <td>- (void)load</td>
    <td>Offerwall Ad Load Method </td>
  </tr>
  <tr>
    <td>- (void)show</td>
    <td>Offerwall Ad Show Method</td>
  </tr>
  <tr>
    <td>- (void)setCUID:(NSString *)</td>
    <td>Offerwall Ad Set CUID Method</td>
  </tr>
  <tr>
    <td>- (BOOL)isLoaded</td>
    <td>Check if the Offerwall Ad is loaded</td>
  </tr>
  <tr>
    <td>- (void)getCurrencyWithCurrencyReceivalCompletion:(void (^)(BOOL, NSInteger))</td>
    <td>Get Currency from Offerwall Ad and call the escaping closure</td>
  </tr>
  <tr>
    <td>- (void)spendCurrency:(NSInteger) currencySpenditureCompletion:(void (^)(BOOL, NSInteger))</td>
    <td>Spend Currency from Offerwall Ad and call the escaping closure</td>
  </tr>
</tbody>
</table>

###  BIDMADOfferwallDelegate
-  Offerwall Callbacks 

<table>
<thead>
  <tr>
    <th>Function </th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)BIDMADOfferwallLoadAd:(BIDMADOfferwall *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOfferwallShowAd:(BIDMADOfferwall *)</td>
    <td>If shown, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOfferwallCloseAd:(BIDMADOfferwall *)</td>
    <td>If closed, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOfferwallFailedAd:(BIDMADOfferwall *)</td>
    <td>If failed, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOfferwallInitSuccess:(BIDMADOfferwall *)</td>
    <td>If initialization for Offerwall Ad success, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOfferwallInitFail:(BIDMADOfferwall *) error:(NSString *)</td>
    <td>If initialization for Offerwall Ad failed, this method gets called</td>
  </tr>
</tbody>
</table>

###  BidmadAppOpenAd
-  BidmadAppOpenAd Class 

<table>
<thead>
  <tr>
    <th>Function </th>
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
    <td>- (void)setCUID:(NSString *)</td>
    <td>AppOpen Ad Set CUID Method</td>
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
    <th>Function </th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>- (void)OpenBiddingAppOpenAdLoad:(OpenBiddingAppOpenAd *)</td>
    <td>If loaded, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)OpenBiddingAppOpenAdShow:(OpenBiddingAppOpenAd *)</td>
    <td>If shown, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)OpenBiddingAppOpenAdClick:(OpenBiddingAppOpenAd *)</td>
    <td>If Clicked, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)OpenBiddingAppOpenAdClose:(OpenBiddingAppOpenAd *)</td>
    <td>If closed, this method gets called</td>
  </tr>
  <tr>
    <td>- (void)OpenBiddingAppOpenAdAllFail:(OpenBiddingAppOpenAd *) code:(NSString *)</td>
    <td>If failed, this method gets called</td>
  </tr>
</tbody>
</table>

### BidmadCommon
- BidmadCommon Class

<table>
<thead>
  <tr>
    <th>Function </th>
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
    <td>+ (NSNumber * _Nullable)isChildDirectedTreament</td>
    <td>Get Property of Child directed ad setting</td>
  </tr>
  <tr>
    <td>+ (NSNumber * _Nullable)isUserConsentCCPA</td>
    <td>Get Property of CCPA Consent</td>
  </tr>
  <tr>
    <td>+ (void)initializeSdk</td>
    <td>Initialize Ad Networks supported by BidmadSDK</td>
  </tr>
</tbody>
</table>