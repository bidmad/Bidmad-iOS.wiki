# Native Ad Migration to 6.0.0
---
보다 광범위한 광고 네트워크를 지원하기 위해 버전 6.0 이상부터 BidmadSDK 는 이제 BIDMADNativeAdView 를 포함하는 "BIDMADNativeAdViewContainer" 를 필요로 합니다 (Container 는 AdView 를 감싸는 Superview 의 역할을 합니다).
따라서 BidmadSDK 5.3.0 이하에서 BidmadSDK 6.x 로 마이그레이션하는 경우 아래 단계를 따르십시오:

1. 원래 Native Ad XIB 설정은 다음 이미지와 같습니다.

![How the Native Ad XIB used to look](https://i.imgur.com/oYUGijK.png)

2. 뷰의 최상위 구조에 새 UIView를 배치하십시오.

![A new UIView should be positioned on the very top view](https://i.imgur.com/iAVSAbP.png)

3. 새로 생성된 UIView 에 "BIDMADNativeAdViewContainer"로 Custom Class Name 을 세팅하십시오.

![The newly created UIView must now have the custom class name of BIDMADNativeAdViewContainer](https://i.imgur.com/w1hhpSf.png)

4. Native Ad View(BIDMADNativeAdView) 를 Native Ad View Container (BIDMADNativeAdContainer) 안에 배치합니다.

![The BIDMADNativeAd now should be repositioned inside the container](https://i.imgur.com/7ANHQea.png)

5. Native Ad View 의 leading, trailing, top, bottom 앵커가 Superview 와 맞춰질 수 있도록 Constraint 세팅하십시오.

![NativeAdView is required to be constrained as the image shows](https://i.imgur.com/5GezWSm.png)

6. Native Ad View Container 의 leading, trailing, top, bottom 앵커가 Superview 와 맞춰질 수 있도록 Constraint 세팅하십시오.

![NativeAdViewContainer also is required to be constrained as the image shows](https://i.imgur.com/eVcZOZ6.png)

7. BidmadSDK 6.0 버전부터, 아래 7-1, 7-2, 7-3 섹션에서 설명된 것처럼 [BidmadNativeAd findAdViewFromSuperview:] 메서드를 사용해 BIDMADNativeAdView 를 접근할 수 있습니다.

7-1. App Bundle 내 nib 파일로 UIView 를 로드할 경우, 다음과 같이 BIDMADNativeAdView 를 가져올 수 있도록 수정하십시오.

```objective-c

// load UIView with the nib named "NativeAd" 
UIView *topView = [NSBundle.mainBundle loadNibNamed:@"NativeAd" owner:nil options:nil].firstObject;

// Get Ad View from inside the view loaded from nib "NativeAd"
BIDMADNativeAdView *adView = [BidmadNativeAd findAdViewFromSuperview:topView];

// Set the ad view with the loaded ad 
[bidmadAd setRootViewController:self adView:adView];

```

7-2. TableView 혹은 CollectionView 에서 View 를 세팅할 경우, 다음과 같이 BIDMADNativeAdView 를 가져올 수 있도록 수정하십시오.

Objective-C
```objective-c

// Table View
- (void)tableView:(UITableView *)tableView willDisplayCell:(UITableViewCell *)cell forRowAtIndexPath:(NSIndexPath *)indexPath {
    BIDMADNativeAdView *adView = [BidmadNativeAd findAdViewFromSuperview:cell];
    [self.ads[indexPath.row] setRootViewController:self adView:adView];
}

// Collection View
- (void)collectionView:(UICollectionView *)collectionView willDisplayCell:(UICollectionViewCell *)cell forItemAtIndexPath:(NSIndexPath *)indexPath {
    BIDMADNativeAdView *adView = [BidmadNativeAd findAdViewFromSuperview:cell];
    [self.ads[indexPath.row] setRootViewController:self adView:adView];
}

```

Swift
```swift

func tableView(_ tableView: UITableView, willDisplay cell: UITableViewCell, forRowAt indexPath: IndexPath) {
    let adView = BidmadNativeAd.findView(fromSuperview: cell)!
    ads[indexPath.row].setRootViewController(self, adView: adView)
}

func collectionView(_ collectionView: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt indexPath: IndexPath) {
    let adView = BidmadNativeAd.findView(fromSuperview: cell)!
    ads[indexPath.row].setRootViewController(self, adView: adView)
}

```

7-3. TableView 혹은 CollectionView 에서 Cell 을 재활용할 경우, didEndDisplayingCell Delegate Method 에서 다음과 같이 광고 제거 코드를 추가하십시오.

Objective-C
```objective-c

- (void)tableView:(UITableView *)tableView didEndDisplayingCell:(UITableViewCell *)cell forRowAtIndexPath:(NSIndexPath *)indexPath {
    BIDMADNativeAdView *adView = [BidmadNativeAd findAdViewFromSuperview:cell];
    [self.ads[indexPath.row] removeAdView:adView];
}

- (void)collectionView:(UICollectionView *)collectionView didEndDisplayingCell:(UICollectionViewCell *)cell forItemAtIndexPath:(NSIndexPath *)indexPath {
    BIDMADNativeAdView *adView = [BidmadNativeAd findAdViewFromSuperview:cell];
    [self.ads[indexPath.row] removeAdView:adView];
}

```

Swift
```swift

func tableView(_ tableView: UITableView, didEndDisplaying cell: UITableViewCell, forRowAt indexPath: IndexPath) {
    let adView = BidmadNativeAd.findView(fromSuperview: cell)!
    ads[indexPath.row].remove(adView)
}

func collectionView(_ collectionView: UICollectionView, didEndDisplaying cell: UICollectionViewCell, forItemAt indexPath: IndexPath) {
    let adView = BidmadNativeAd.findView(fromSuperview: cell)!
    ads.remove(adView)
}

```
