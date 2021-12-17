# v4.1.0.0 API Migration Guide 

In v4.1.0.0, OBH and SDK were integrated, and a new API was added for SDK operation after integration.<br>
The existing API has not been removed and can still be called, but please switch to the new API for normal operation in v4.1.0.0 and later versions.<br>
APIs that have been changed or removed from the new API can be checked in the table below, and for a detailed API list, please check [Reference](https://github.com/bidmad/Bidmad-iOS/wiki/README-ClassReference).

-------

<table>
<thead>
  <tr>
    <th colspan="2">4.0.1.1 or less</th>
    <th colspan="2">4.1.0.0 or later</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Class / Delegate Protocol</td>
    <td>Methods</td>
    <td>Class / Delegate Protocol</td>
    <td>Methods</td>
  </tr>
  <tr>
    <td rowspan="8">BIDMADBanner / <br>OpenBiddingBanner</td>
    <td>- (id)initWithParentViewController:(UIViewController) rootView:(UIView)</td>
    <td rowspan="8">BidmadBannerAd</td>
    <td>- (id)initWith:(UIViewController) containerView:(UIView) zoneID:(NSString)</td>
  </tr>
  <tr>
    <td>@property NSString zoneID</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property id&lt;BIDMADBannerDelegate&gt; delegate</td>
    <td>@property id &lt;BIDMADOpenBiddingBannerDelegate&gt; delegate</td>
  </tr>
  <tr>
    <td>- (void)requestBannerView</td>
    <td>- (void)load</td>
  </tr>
  <tr>
    <td>@property (nonatomic, assign) int refreshInterval</td>
    <td>- (void)setRefreshInterval:(NSInteger)</td>
  </tr>
  <tr>
    <td>- (void)hideView</td>
    <td>- (void)hide</td>
  </tr>
  <tr>
    <td>- (void)showView</td>
    <td>- (void)show</td>
  </tr>
  <tr>
    <td>- (void)removeAds</td>
    <td>- (void)remove</td>
  </tr>
  <tr>
    <td rowspan="5">BIDMADBannerDelegate</td>
    <td>- (void)BIDMADBannerClosed:(BIDMADBanner)</td>
    <td rowspan="5">BIDMADOpenBiddingBannerDelegate</td>
    <td>- (void)BIDMADOpenBiddingBannerClosed:(OpenBiddingBanner)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADBannerLoad:(BIDMADBanner)</td>
    <td>- (void)BIDMADOpenBiddingBannerLoad:(OpenBiddingBanner)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADBannerClick:(BIDMADBanner) </td>
    <td>- (void)BIDMADOpenBiddingBannerClick:(OpenBiddingBanner)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADBannerAllFail:(BIDMADBanner)</td>
    <td>- (void)BIDMADOpenBiddingBannerAllFail:(OpenBiddingBanner)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADBannerError:(BIDMADBanner) code:(NSString)</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td rowspan="8">BIDMADInterstitial /<br>OpenBiddingInterstitial</td>
    <td>- (id)init</td>
    <td rowspan="8">BidmadInterstitialAd</td>
    <td>- (id)initWith:(UIViewController) zoneID:(NSString)</td>
  </tr>
  <tr>
    <td>@property NSString zoneID</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property UIViewController parentViewController</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property id&lt;BIDMADInterstitialDelegate&gt; delegate</td>
    <td>@property id &lt;BIDMADOpenBiddingInterstitialDelegate&gt; delegate</td>
  </tr>
  <tr>
    <td>- (void)loadInterstitialView</td>
    <td>- (void)load</td>
  </tr>
  <tr>
    <td>- (void)showInterstitialView</td>
    <td>- (void)show</td>
  </tr>
  <tr>
    <td>- (void)removeInterstitialADS</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property BOOL isLoaded</td>
    <td>- (BOOL)isLoaded</td>
  </tr>
  <tr>
    <td rowspan="5">BIDMADInterstitialDelegate</td>
    <td>- (void)BIDMADInterstitialLoad:(BIDMADInterstitial)</td>
    <td rowspan="5">BIDMADOpenBiddingInterstitialDelegate</td>
    <td>- (void)BIDMADOpenBiddingInterstitialLoad:(OpenBiddingInterstitial)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADInterstitialShow:(BIDMADInterstitial)</td>
    <td>- (void)BIDMADOpenBiddingInterstitialShow:(OpenBiddingInterstitial)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADInterstitialClose:(BIDMADInterstitial)</td>
    <td>- (void)BIDMADOpenBiddingInterstitialClose:(OpenBiddingInterstitial)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADInterstitialAllFail:(BIDMADInterstitial)</td>
    <td>- (void)BIDMADOpenBiddingInterstitialAllFail:(OpenBiddingInterstitial)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADInterstitialError:(BIDMADInterstitial) code:(NSString)</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td rowspan="7">BIDMADRewardVideo /<br>OpenBiddingRewardVideo</td>
    <td>- (id)init</td>
    <td rowspan="7">BidmadRewardAd</td>
    <td>- (id)initWith:(UIViewController) zoneID:(NSString)</td>
  </tr>
  <tr>
    <td>@property NSString zoneID</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property UIViewController parentViewController</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property id&lt;BIDMADRewardVideoDelegate&gt; delegate</td>
    <td>@property id &lt;BIDMADOpenBiddingRewardVideoDelegate&gt; delegate</td>
  </tr>
  <tr>
    <td>@property BOOL isLoaded</td>
    <td>- (BOOL)isLoaded</td>
  </tr>
  <tr>
    <td>- (void)loadRewardVideo</td>
    <td>- (void)load</td>
  </tr>
  <tr>
    <td>- (void)showRewardVideo</td>
    <td>- (void)show</td>
  </tr>
  <tr>
    <td rowspan="7">BIDMADRewardVideoDelegate</td>
    <td>- (void)BIDMADRewardSkipped:(BIDMADRewardVideo) </td>
    <td rowspan="7">BIDMADOpenBiddingRewardVideoDelegate</td>
    <td>- (void)BIDMADOpenBiddingRewardSkipped:(OpenBiddingRewardVideo)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardVideoLoad:(BIDMADRewardVideo)</td>
    <td>- (void)BIDMADOpenBiddingRewardVideoLoad:(OpenBiddingRewardVideo)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardVideoShow:(BIDMADRewardVideo)</td>
    <td>- (void)BIDMADOpenBiddingRewardVideoShow:(OpenBiddingRewardVideo)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardVideoClick:(BIDMADRewardVideo)</td>
    <td>- (void)BIDMADOpenBiddingRewardVideoClick:(OpenBiddingRewardVideo)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardVideoClose:(BIDMADRewardVideo)</td>
    <td>- (void)BIDMADOpenBiddingRewardVideoClose:(OpenBiddingRewardVideo)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardVideoSucceed:(BIDMADRewardVideo)</td>
    <td>- (void)BIDMADOpenBiddingRewardVideoSucceed:(OpenBiddingRewardVideo)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardVideoAllFail:(BIDMADRewardVideo)</td>
    <td>- (void)BIDMADOpenBiddingRewardVideoAllFail:(OpenBiddingRewardVideo)</td>
  </tr>
  <tr>
    <td rowspan="7">BIDMADRewardInterstitial</td>
    <td>- (id)init</td>
    <td rowspan="7">BidmadRewardInterstitialAd</td>
    <td>- (id)initWith:(UIViewController) zoneID:(NSString)</td>
  </tr>
  <tr>
    <td>@property NSString zoneID</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property UIViewControllerparentViewController</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property id&lt;BIDMADRewardInterstitialDelegate&gt; delegate</td>
    <td>@property id &lt;OpenBiddingRewardInterstitialDelegate&gt; delegate</td>
  </tr>
  <tr>
    <td>@property BOOL isLoaded</td>
    <td>- (BOOL)isLoaded</td>
  </tr>
  <tr>
    <td>- (void) requestRewardInterstitial</td>
    <td>- (void)load</td>
  </tr>
  <tr>
    <td>- (void) showRewardInterstitialView</td>
    <td>- (void)show</td>
  </tr>
  <tr>
    <td rowspan="7">BIDMADRewardInterstitialDelegate</td>
    <td>- (void)BIDMADRewardInterstitialLoad:(BIDMADRewardInterstitial)</td>
    <td rowspan="7">OpenBiddingRewardInterstitialDelegate</td>
    <td>- (void)OpenBiddingRewardInterstitialLoad:(OpenBiddingRewardInterstitial)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardInterstitialShow:(BIDMADRewardInterstitial)</td>
    <td>- (void)OpenBiddingRewardInterstitialShow:(OpenBiddingRewardInterstitial)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardInterstitialClick:(BIDMADRewardInterstitial)</td>
    <td>- (void)OpenBiddingRewardInterstitialClick:(OpenBiddingRewardInterstitial)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardInterstitialClose:(BIDMADRewardInterstitial)</td>
    <td>- (void)OpenBiddingRewardInterstitialClose:(OpenBiddingRewardInterstitial)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardInterstitialSkipped:(BIDMADRewardInterstitial) </td>
    <td>- (void)OpenBiddingRewardInterstitialSkipped:(OpenBiddingRewardInterstitial)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardInterstitialSuccess:(BIDMADRewardInterstitial)</td>
    <td>- (void)OpenBiddingRewardInterstitialSuccess:(OpenBiddingRewardInterstitial)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADRewardInterstitialAllFail:(BIDMADRewardInterstitial)</td>
    <td>- (void)OpenBiddingRewardInterstitialAllFail:(OpenBiddingRewardInterstitial)</td>
  </tr>
  <tr>
    <td rowspan="8">BIDMADAppOpenAd</td>
    <td>- (id)init</td>
    <td rowspan="8">BidmadAppOpenAd</td>
    <td>- (id)initWith:(UIViewController) zoneID:(NSString)</td>
  </tr>
  <tr>
    <td>@property NSString zoneID</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property id&lt;BIDMADAppOpenAdDelegate&gt; delegate</td>
    <td>@property id &lt;OpenBiddingAppOpenAdDelegate&gt; delegate</td>
  </tr>
  <tr>
    <td>@property BOOL isLoaded</td>
    <td>- (BOOL)isLoaded</td>
  </tr>
  <tr>
    <td>- (void)requestAppOpenAd</td>
    <td>- (void)load</td>
  </tr>
  <tr>
    <td>- (void)showAppOpenAd</td>
    <td>- (void)show</td>
  </tr>
  <tr>
    <td>- (void)registerForAppOpenAdForZoneID: (NSString)</td>
    <td> Removed (Once BidmadAppOpenAd is Initialized, Automatically Registered)</td>
  </tr>
  <tr>
    <td>- (void)deregisterForAppOpenAd</td>
    <td>- (void)deregisterForAppOpenAd</td>
  </tr>
  <tr>
    <td rowspan="5">BIDMADAppOpenAdDelegate</td>
    <td>- (void)BIDMADAppOpenAdLoad:(BIDMADAppOpenAd)</td>
    <td rowspan="5">OpenBiddingAppOpenAdDelegate</td>
    <td>- (void)OpenBiddingAppOpenAdLoad:(OpenBiddingAppOpenAd)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADAppOpenAdShow:(BIDMADAppOpenAd)</td>
    <td>- (void)OpenBiddingAppOpenAdShow:(OpenBiddingAppOpenAd)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADAppOpenAdClick:(BIDMADAppOpenAd)</td>
    <td>- (void)OpenBiddingAppOpenAdClick:(OpenBiddingAppOpenAd)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADAppOpenAdClose:(BIDMADAppOpenAd)</td>
    <td>- (void)OpenBiddingAppOpenAdClose:(OpenBiddingAppOpenAd)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADAppOpenAdAllFail:(BIDMADAppOpenAd) code:(NSString)</td>
    <td>- (void)OpenBiddingAppOpenAdAllFail:(OpenBiddingAppOpenAd) code:(NSString)</td>
  </tr>
  <tr>
    <td rowspan="9">BIDMADOfferwall</td>
    <td>- (id)initWithZoneId:(NSString)</td>
    <td rowspan="9">BidmadOfferwallAd</td>
    <td>- (id)initWith:(UIViewController) zoneID:(NSString)</td>
  </tr>
  <tr>
    <td>@property UIViewController parentViewController</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property NSString zoneID</td>
    <td>Removed</td>
  </tr>
  <tr>
    <td>@property id&lt;BIDMADOfferwallDelegate&gt; delegate</td>
    <td>@property id &lt;BIDMADOfferwallDelegate&gt; delegate</td>
  </tr>
  <tr>
    <td>@property BOOL isLoaded</td>
    <td>- (BOOL)isLoaded</td>
  </tr>
  <tr>
    <td>- (void)loadOfferwall</td>
    <td>- (void)load</td>
  </tr>
  <tr>
    <td>- (void)showOfferwall</td>
    <td>- (void)show</td>
  </tr>
  <tr>
    <td>- (void)getCurrencyBalance</td>
    <td>- (void)getCurrencyWithCurrencyReceivalCompletion:(void (^)(BOOL, NSInteger))</td>
  </tr>
  <tr>
    <td>- (void)spendCurrency:(int)</td>
    <td>- (void)spendCurrency:(NSInteger) currencySpenditureCompletion:(void (^)(BOOL, NSInteger))</td>
  </tr>
  <tr>
    <td rowspan="4">BIDMADOfferwallDelegate</td>
    <td>- (void)BIDMADOfferwallGetCurrencyBalanceSuccess:(BIDMADOfferwall) currencyName:(NSString) balance:(int)</td>
    <td rowspan="4">BIDMADOfferwallDelegate</td>
    <td>Replaced (CompletionHandler from getCurrencymethod handles callback)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOfferwallGetCurrencyBalanceFail:(BIDMADOfferwall) error:(NSString)</td>
    <td>Replaced (CompletionHandler from getCurrencymethod handles callback)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOfferwallSpendCurrencySuccess:(BIDMADOfferwall) currencyName:(NSString) balance:(int)</td>
    <td>Replaced (CompletionHandler from spendCurrency method handles callback)</td>
  </tr>
  <tr>
    <td>- (void)BIDMADOfferwallSpendCurrencyFail:(BIDMADOfferwall) error:(NSString)</td>
    <td>Replaced (CompletionHandler from spendCurrency method handles callback)</td>
  </tr>
  <tr>
    <td rowspan="12">BIDMADSetting</td>
    <td>- (void)setAdvertiserTrackingEnabled:(BOOL)</td>
    <td rowspan="12">BidmadCommon</td>
    <td>+ (void)setAdvertiserTrackingEnabled:(BOOL)</td>
  </tr>
  <tr>
    <td>- (BOOL)getAdvertiserTrackingEnabled</td>
    <td>+ (BOOL)getAdvertiserTrackingEnabled</td>
  </tr>
  <tr>
    <td>- (void)reqAdTrackingAuthorizationWithCompletionHandler:(CompleteHandler)</td>
    <td>+ (void)reqAdTrackingAuthorizationWith:(void (^)(BidmadTrackingAuthorizationStatus))</td>
  </tr>
  <tr>
    <td>- (void)setIsChildDirectedAds: (BOOL)</td>
    <td>+ (void)setIsChildDirectedAds:(BOOL)</td>
  </tr>
  <tr>
    <td>- (void)setUserConsentStatusForCCPACompliance: (BOOL)</td>
    <td>+ (void)setUserConsentStatusForCCPACompliance:(BOOL)</td>
  </tr>
  <tr>
    <td>- (void)setIsDebug:(BOOL)</td>
    <td>+ (void)setIsDebug:(BOOL)</td>
  </tr>
  <tr>
    <td>- (BOOL)isDebug</td>
    <td>+ (BOOL)isDebug</td>
  </tr>
  <tr>
    <td>@property NSString version</td>
    <td>+ (NSString)bidmadVersion</td>
  </tr>
  <tr>
    <td>- (void)setTestDeviceId:(NSString)</td>
    <td>+ (void)setTestDeviceId:(NSString)</td>
  </tr>
  <tr>
    <td>- (NSString)testDeviceId</td>
    <td>+ (NSString)testDeviceId</td>
  </tr>
  <tr>
    <td>@property NSNumber isChildDirectedTreament</td>
    <td>+ (NSNumber)isChildDirectedTreament</td>
  </tr>
  <tr>
    <td>@property NSNumber  isUserConsentCCPA</td>
    <td>+ (NSNumber)isUserConsentCCPA</td>
  </tr>
</tbody>
</table>
