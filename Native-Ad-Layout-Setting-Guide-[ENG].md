# Native Ad Layout Setting Guide
---
BidmadSDK Native Ad provides the following elements for configuring the layout: 

- mediaViewCustom : View to output advertising images received from the network
- iconViewCustom : View to print advertising icons received from the network
- bodyViewCustom : Text view for body exposure
- HeadlineViewCustom: Text View for Title Exposure
- callToActionViewCustom : Button view for performing button action
- advertiserViewCustom : Label view to expose advertiser name
- starRatingViewCustom : For app installation ads, view to expose ratings
- priceViewCustom: Label view for exposure to price
- storeViewCustom : Label view for exposing app store names

Below is the part of the XIB file of the Native Ad Layout attached to the sample, about the BIDMAD NativeAdView class and the outlet settings.

1. Set the Parent View to the "BIDMADNativeAdView" class at the top of the view element to expose the advertisement.
![Layout_Guide_1](https://i.imgur.com/32ciAsN.png)

2. Associate the views to expose the advertisement with the BIDMADNativeAdView internal outlet property.
![Layout_Guide_2](https://i.imgur.com/triKu4B.png)

Then, use the appropriate XIB to create a BIDMADNativeAdView instance and use the [Native Ad Guide] (https://github.com/bidmad/Bidmad-iOS/wiki/_new#native-ad- Advertising-Load-and-Callback-Implementation) to implement native advertising. <br>