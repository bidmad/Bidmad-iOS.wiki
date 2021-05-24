# OpenBiddingHelper iOS
## A Wrapper Framework for Google AdMob Open Bidding

1. Introduction
    - OpenBiddingHelper should only be used for Open Bidding by Google AdMob
    - Please contact ADOP App Monetization team if you wish to use Google Open Bidding and OpenBiddingHelper. 

## OpenBiddingHelper Installation Guide

1. Development Environment
    - Xcode 12.0
    - BASE SDK : iOS
    - iOS Deployment Target : 11.0
2. Helper Installation Methods
    - **(Highly Recommended)** Installation through CocoaPods

        Add the following code in your project Podfile.

        ```
        platform :ios, "10.0"

        target "Runner" do
         use_frameworks!
         pod "OpenBiddingHelper", "1.2.2"
        ```

        Followed by entering the following command in Terminal.

        ```
        pod install
        ```

    - **(Not Recommeded)** Manual Framework Embedding Method
        1. Please add the framework and bundle into your project, just as the image below.

            ![BidmadSDK%20Interface%20Guide%200fab5e4337eb4ee291be98969dbc7a78/Screenshot_of_Xcode_(2021-05-12_3-10-19_PM).png](https://drive.google.com/uc?export=view&id=1t63jauRPErG2Nf5MUM_mcf1KFpp4ecC_)

        2. Add OpenBiddingHelper.framework to Embedded Binaries  
        3. Add "bidmad_asset.bundle" to Copy Bundle Resources under Build Phases tab
3. Build Settings 
    1. CocoaPods
        - Set 'Enable Bitcode' to No
    2. Manual Framework Import
        - Set 'Enable Bitcode' to No
        - Add -ObjC Flag to Other Linker Flag
        - Set 'Allow Non-Modular Includes In Framework Modules' to Yes
4. info.plist Setting

    ```
    ...
    <key>GADApplicationIdentifier</key> 
    <string>ca-app-pub-xxxxxxxxxxxxxxxx~xxxxxxxxxx</string>
    <key>SKAdNetworkItems</key>
    <array>
      <dict>
        <key>SKAdNetworkIdentifier</key>
        <string>xxxxxxxxxx.skadnetwork</string>
      </dict>
      <dict>
        <key>SKAdNetworkIdentifier</key>
        <string>xxxxxxxxxx.skadnetwork</string>
      </dict>
      ...
    </array>
    <key>NSUserTrackingUsageDescription</key>
    <string>This application uses personal info for ad targeting.</string>
    <key>NSAppTransportSecurity</key> 
    <dict>
      <key>NSAllowsArbitraryLoads</key> 
      <true/> 
    </dict>
    ...
    ```

## OpenBiddingHelper Interface Guide

### Banner Ad Load

<details markdown="1">
<summary>ObjC</summary>
<br>

```
@interface BannerViewController : UIViewController<BIDMADBannerDelegate>
...
@end
...
__weak IBOutlet UIView *bannerContainer;
...
@implementation BannerViewController

- (void)viewDidLoad {
    ...
    // "bannerSize"는 "banner_320_50" 고정값만 전달해주십시오
    banner = [[BIDMADBanner alloc] initWithParentViewController:self rootView:bannerContainer bannerSize:banner_320_50];
    [banner setZoneID:@"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"];
    [banner setDelegate:self];
    [banner setRefreshInterval:60];
    ...
}
...
- (IBAction)loadBanner:(id)sender {
    [banner requestBannerView]; // Request to load and view the banner
}
...
- (void)removeAds {
    [banner removeAds] // Remove Banner from UIView
}
```
</details>

<details markdown="1">
<summary>Swift</summary>
<br>

```
class ViewController: UIViewController, BIDMADOpenBiddingBannerDelegate {
    @IBOutlet weak var adContainer: UIView!
    var banner: OpenBiddingBanner!

    override func viewDidLoad() {
        super.viewDidLoad()
        
        banner = OpenBiddingBanner.init(parentViewController: self, rootView: adContainer, bannerSize: banner_320_50)
        banner.zoneID = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        banner.delegate = self
        banner.refreshInterval = 60
    }

    @IBAction func requestAd(_ sender: Any) {
        banner.requestView()
    }

    func removeAds() {
        banner.removeAds()
    }
    
    ...
}
```
</details>

### Banner Callback Implementations

<details markdown="1">
<summary>ObjC</summary>
<br>

```
- (void)BIDMADOpenBiddingAllFail:(OpenBiddingBanner *)core {
    NSLog(@"BIDMADOpenBiddingAllFail");
}

- (void)BIDMADOpenBiddingBannerClosed:(OpenBiddingBanner *)core {
    NSLog(@"BIDMADOpenBiddingBannerClosed");
}

-(void)BIDMADOpenBiddingBannerLoad:(OpenBiddingBanner *)core {
    NSLog(@"BIDMADOpenBiddingBannerLoad");
}
```
</details>

<details markdown="1">
<summary>Swift</summary>
<br>

```
func bidmadOpenBiddingBannerAllFail(_ core: OpenBiddingBanner!) {
    NSLog("BIDMADOpenBiddingAllFail")
}

func bidmadOpenBiddingBannerClosed(_ core: OpenBiddingBanner!) {
    NSLog("BIDMADOpenBiddingBannerClosed")
}

func bidmadOpenBiddingBannerLoad(_ core: OpenBiddingBanner!) {
    NSLog("BIDMADOpenBiddingBannerLoad")
}
```
</details>

### Interstitial Ad Load

<details markdown="1">
<summary>ObjC</summary>
<br>

```
@interface InterstitialViewController : UIViewController<BIDMADOpenBiddingInterstitialDelegate>
...
@end
...
@implementation InterstitialViewController
- (void)viewDidLoad {
    ...
    interstitial = [[OpenBiddingInterstitial alloc] init];
    [interstitial setParentViewController:self];
    [interstitial setZoneID:@"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"];
    [interstitial setDelegate:self];
}
...
-(void)loadAd {
    [interstitial loadInterstitialView];
   
}
...
-(void)showAd {
    if([interstitial isLoaded]){
        [interstitial showInterstitialView];
    }
}
```
</details>

<details markdown="1">
<summary>Swift</summary>
<br>

```
class ViewController: UIViewController, BIDMADOpenBiddingInterstitialDelegate {
    var interstitial: OpenBiddingInterstitial!

    override func viewDidLoad() {
        super.viewDidLoad()
        
        interstitial = OpenBiddingInterstitial.init()
        interstitial.zoneID = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        interstitial.delegate = self
        interstitial.parentViewController = self
    }

    @IBAction func loadAd(_ sender: Any) {
        interstitial.loadView()
    }
    
    func showAd() {
        if (interstitial.isLoaded) {
            interstitial.showView()
        }
    }

    ...
}
```
</details>

### Interstitial Callback Implementations

<details markdown="1">
<summary>ObjC</summary>
<br>

```
- (void)BIDMADOpenBiddingInterstitialClose:(OpenBiddingInterstitial *)core {
    NSLog(@"BIDMADOpenBiddingInterstitialClose");
}

- (void)BIDMADOpenBiddingInterstitialShow:(OpenBiddingInterstitial *)core {
    NSLog(@"BIDMADOpenBiddingInterstitialShow");
}

-(void)BIDMADOpenBiddingInterstitialLoad:(OpenBiddingInterstitial *)core {
    NSLog(@"BIDMADOpenBiddingInterstitialLoad");
}
- (void)BIDMADOpenBiddingInterstitialAllFail:(OpenBiddingInterstitial *)core {
    NSLog(@"BIDMADOpenBiddingInterstitialAllFail");
}
```
</details>

<details markdown="1">
<summary>Swift</summary>
<br>

```
func bidmadOpenBiddingInterstitialClose(_ core: OpenBiddingInterstitial!) {
    NSLog("BIDMADOpenBiddingInterstitialClose")
}

func bidmadOpenBiddingInterstitialShow(_ core: OpenBiddingInterstitial!) {
    NSLog("BIDMADOpenBiddingInterstitialShow")
}

func bidmadOpenBiddingInterstitialLoad(_ core: OpenBiddingInterstitial!) {
    NSLog("BIDMADOpenBiddingInterstitialLoad")
}

func bidmadOpenBiddingInterstitialAllFail(_ core: OpenBiddingInterstitial!) {
    NSLog("BIDMADOpenBiddingInterstitialAllFail")
}
```
</details>

### Reward Ad Load

<details markdown="1">
<summary>ObjC</summary>
<br>

```
@interface RewardViewController : UIViewController<BIDMADOpenBiddingRewardVideoDelegate>
...
@end
...
@implementation RewardViewController

- (void)viewDidLoad {
    ...
    reward = [[OpenBiddingRewardVideo alloc]init];
    [rewardVideo setZoneID:@"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"];
    [rewardVideo setParentViewController:self];
    [rewardVideo setDelegate:self];
}
...
-(void)loadReward {
    [reward loadRewardVideo];
}
   
...
-(void)showReward {
    if([reward isLoaded]){
        [reward showRewardVideo];
    }
}
```
</details>

<details markdown="1">
<summary>Swift</summary>
<br>

```
class ViewController: UIViewController, BIDMADOpenBiddingRewardVideoDelegate {
var reward: OpenBiddingRewardVideo!

    override func viewDidLoad() {
        super.viewDidLoad()
        
        reward = OpenBiddingRewardVideo.init()
        reward.zoneID = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        reward.delegate = self
        reward.parentViewController = self
    }

    @IBAction func loadAd(_ sender: Any) {
        reward.load()
    }

    func showAd() {
        if (reward.isLoaded) {
            reward.show()
        }
    }
}
```
</details>

### Reward Callback Implementations

<details markdown="1">
<summary>ObjC</summary>
<br>

```
- (void)BIDMADOpenBiddingRewardVideoLoad:(OpenBiddingRewardVideo *)core {
    NSLog(@"BIDMADOpenBiddingRewardVideoLoad");
}

- (void)BIDMADOpenBiddingRewardVideoAllFail:(OpenBiddingRewardVideo *)core {
    NSLog(@"BIDMADOpenBiddingRewardVideoAllFail");
}

- (void)BIDMADOpenBiddingRewardVideoShow:(OpenBiddingRewardVideo *)core {
    NSLog(@"BIDMADOpenBiddingRewardVideoShow");
}

- (void)BIDMADOpenBiddingRewardVideoClose:(OpenBiddingRewardVideo *)core {
    NSLog(@"BIDMADOpenBiddingRewardVideoClose");
}

- (void)BIDMADOpenBiddingRewardVideoSucceed:(OpenBiddingRewardVideo *)core {
    NSLog(@"BIDMADOpenBiddingRewardVideoSucceed");
}
```
</details>

<details markdown="1">
<summary>Swift</summary>
<br>

```
func bidmadOpenBiddingRewardVideoLoad(_ core: OpenBiddingRewardVideo!) {
    NSLog("BIDMADOpenBiddingRewardVideoLoad");
}

func bidmadOpenBiddingRewardVideoAllFail(_ core: OpenBiddingRewardVideo!) {
    NSLog("BIDMADOpenBiddingRewardVideoAllFail");
}

func bidmadOpenBiddingRewardVideoShow(_ core: OpenBiddingRewardVideo!) {
    NSLog("BIDMADOpenBiddingRewardVideoShow");
}

func bidmadOpenBiddingRewardVideoClose(_ core: OpenBiddingRewardVideo!) {
    NSLog("BIDMADOpenBiddingRewardVideoClose");
}

func bidmadOpenBiddingRewardVideoSucceed(_ core: OpenBiddingRewardVideo!) {
    NSLog("BIDMADOpenBiddingRewardVideoSucceed");
}
```
</details>
