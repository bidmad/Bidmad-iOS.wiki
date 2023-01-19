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

The following guide introduces you to setting the XIB and connecting your XIB file to BIDMADNativeAdView.<br>

In the Xcode tab, select New → File<br>

![Image1](https://i.imgur.com/uWBGdi3.png)

Select iOS → User Interface → Empty<br>

![Image2](https://i.imgur.com/6FYsbox.png)

Please specify the desired file name and click on the "Create" button. <br>

![Image3](https://i.imgur.com/OuxDigU.png)

After selecting the "+" button, double-click on the "View" after searching for "UIView"<br>

![Image4](https://i.imgur.com/4RohbHd.png)

In the "Identity Inspector" of the Inspector Area, set the Custom Class to "BIDMADNativeAdView".<br>

![Image5](https://i.imgur.com/DH5Dm5N.png)

Using the set View as a basis, configure the UI.<br>

![Image6](https://i.imgur.com/7dBlYeB.png)

In the "Navigation Area", right-click on the XIB file containing the set UI, and then click on "Open As" and "Source Code".<br>

![Image7](https://i.imgur.com/xvKyIif.png)

In the XIB file source code, find the View with the value of "BIDMADNativeAdView" as a custom class.<br>

![Image8](https://i.imgur.com/DsOtjMH.png)

Copy and paste the **connections block** from below into your code block corresponding to the BIDMADNativeAdView class.<br>

![Image9](https://i.imgur.com/I5HaNuh.png)

  **Connections Block (Copy and Paste the following items)**<br>

  ```
  <connections>
      <outlet property="advertiserViewCustom" destination="<#advertiserViewID#>" id="ADV-VW-CT1"/>
      <outlet property="bodyViewCustom" destination="<#bodyViewID#>" id="ADV-VW-CT2"/>
      <outlet property="callToActionViewCustom" destination="<#callToActionViewID#>" id="ADV-VW-CT3"/>
      <outlet property="headlineViewCustom" destination="<#headlineViewID#>" id="ADV-VW-CT4"/>
      <outlet property="iconViewCustom" destination="<#iconViewID#>" id="ADV-VW-CT5"/>
      <outlet property="mediaViewCustom" destination="<#mediaViewID#>" id="ADV-VW-CT6"/>
      <outlet property="priceViewCustom" destination="<#priceViewID#>" id="ADV-VW-CT7"/>
      <outlet property="starRatingViewCustom" destination="<#starRatingViewID#>" id="ADV-VW-CT8"/>
      <outlet property="storeViewCustom" destination="<#storeViewID#>" id="ADV-VW-CT9"/>
  </connections>
  ```

After that, retrieve the View ID and paste it on the right side of "destination=", in the gray box. The View ID can be identified through the value of "id=" as shown in the image below.<br>

![Image10](https://i.imgur.com/QlZwql0.png)

Delete unnecessary elements in the "connections". In the example below, the "Store View", "Star Rating View", "Price View", and "Advertising View" are not needed, so they are deleted as an example.<br>

![Image11](https://i.imgur.com/WOOGyiw.gif)

Press "CMD + S" to save, and the XIB design for your Native Ad is complete.<br>
