# Native Ad Migration to 6.0.0
---
In order to support more wide range of ad networks, from version 6.0 or above, BidmadSDK now includes "BIDMADNativeAdViewContainer" which contains BIDMADNativeAdView (Container cotains the actual adview).
For that reason, if you are migrating from BidmadSDK 5.3.0 or lower to BidmadSDK 6.x, please follow the steps below:    

1. The original Native Ad XIB setting might look like the following image.

![How the Native Ad XIB used to look](https://i.imgur.com/oYUGijK.png)

2. You must now place the new UIView from the top structure of your view.

![A new UIView should be positioned on the very top view](https://i.imgur.com/iAVSAbP.png)

3. The newly created UIView must have the custom class name of "BIDMADNativeAdViewContainer"

![The newly created UIView must now have the custom class name of BIDMADNativeAdViewContainer](https://i.imgur.com/w1hhpSf.png)

4. Place your native ad view (BIDMADNativeAdView) inside the container (BIDMADNativeAdContainer)

![The BIDMADNativeAd now should be repositioned inside the container](https://i.imgur.com/7ANHQea.png)

5. Constrain the ad view so that its leading, trailing, top, and bottom anchors are matched to its superview. 

![NativeAdView is required to be constrained as the image shows](https://i.imgur.com/5GezWSm.png)

6. Constrain the container so that its leading, trailing, top, and bottom anchors are matched to its superview.

![NativeAdViewContainer also is required to be constrained as the image shows](https://i.imgur.com/eVcZOZ6.png)

7. Starting with BidmadSDK version 6.0, you can access BIDMADNativeAdView using the [BidmadNativeAd findAdViewFromSuperview:] method, as described in sections 7-1, 7-2, and 7-3 below.

7-1. When loading UIView with the nib file in your App Bundle, modify your code to access BIDMADNativeAdView as follows.

```objective-c

// load UIView with the nib named "NativeAd" 
UIView *topView = [NSBundle.mainBundle loadNibNamed:@"NativeAd" owner:nil options:nil].firstObject;

// Get Ad View from inside the view loaded from nib "NativeAd"
BIDMADNativeAdView *adView = [BidmadNativeAd findAdViewFromSuperview:topView];

// Set the ad view with the loaded ad 
[bidmadAd setRootViewController:self adView:adView];

```

7-2. When setting View in TableView or CollectionView, modify it so that BIDMADNativeAdView can be accessed as follows.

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

7-3. When reusing Cell in TableView or CollectionView, add the ad removal code in didEndDisplayingCell Delegate Method as follows.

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
