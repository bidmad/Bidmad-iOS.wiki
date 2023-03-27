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

1. In the Xcode tab, select New → File<br>

    ![Image1](https://i.imgur.com/uWBGdi3.png)

2. Select iOS → User Interface → Empty<br>

    ![Image2](https://i.imgur.com/6FYsbox.png)

3. Please specify the desired file name and click on the "Create" button. <br>

    ![Image3](https://i.imgur.com/OuxDigU.png)
    
4. Setup the view structure to as follows:

    ![AdditionalImage1](https://i.imgur.com/Bt8jOqD.png)
    
5. In the "Identity Inspector" of the Inspector Area, set the Custom Class of the View inside the top view to "BIDMADNativeAdViewContainer"

    ![AdditionalImage2](https://i.imgur.com/3uBMbLE.png)
    
6. Set the constraints around the view as follows:

    ![AdditionalImage3](https://i.imgur.com/KGBxLJe.png)
    
7. In the "Identity Inspector" of the Inspector Area, set the Custom Class of the View inside the top view to "BIDMADNativeAdView"

    ![AdditionalImage4](https://i.imgur.com/3D8O761.png)
    
8. Set the constraints around the view as follows:

    ![AdditionalImage5](https://i.imgur.com/QlcxzjL.png)

9. Using the set View as a basis, configure the UI.<br>

    ![Image6](https://i.imgur.com/PHniKoR.png)

10. In the "Navigation Area", right-click on the XIB file containing the set UI, and then click on "Open As" and "Source Code".<br>

    ![Image7](https://i.imgur.com/xvKyIif.png)

11. In the XIB file source code, find the View with the value of "BIDMADNativeAdView" as a custom class.<br>

    ![Image8](https://i.imgur.com/DsOtjMH.png)

12. Copy and paste the **connections code block** below into the code block corresponding to the BIDMADNativeAdView class.<br>

    ![Image9](https://i.imgur.com/h8863zy.jpg)

    **connections code block (please copy and paste)**

    ```
    <connections>
        <!--IBOutlet Settings-->
        
    </connections>
    ```

13. Inside the connections code block under "IBOutlet Settings" copy and paste the code below according to the native ad UI elements you are using.<br>
    For example, if you want to use the "headlineViewCustom" (title) view, copy and paste the code line whose property value is "headlineViewCustom" among the items below.<br>
    <br>
    **Example GIF (If the animation is not playing, please open the gif in new tab to force playing)**<br>
    ![Image10](https://i.imgur.com/vu5heR9.gif)
    
    **Lines of code that should be placed inside the connections code block**
    ```
    <outlet property="advertiserViewCustom" destination="<#advertiserViewID#>" id="ADV-VW-CT1"/>
    <outlet property="bodyViewCustom" destination="<#bodyViewID#>" id="ADV-VW-CT2"/>
    <outlet property="callToActionViewCustom" destination="<#callToActionViewID#>" id="ADV-VW-CT3"/>
    <outlet property="headlineViewCustom" destination="<#headlineViewID#>" id="ADV-VW-CT4"/>
    <outlet property="iconViewCustom" destination="<#iconViewID#>" id="ADV-VW-CT5"/>
    <outlet property="mediaViewCustom" destination="<#mediaViewID#>" id="ADV-VW-CT6"/>
    <outlet property="priceViewCustom" destination="<#priceViewID#>" id="ADV-VW-CT7"/>
    <outlet property="starRatingViewCustom" destination="<#starRatingViewID#>" id="ADV-VW-CT8"/>
    <outlet property="storeViewCustom" destination="<#storeViewID#>" id="ADV-VW-CT9"/>
    ```

14. Then search for the View ID and paste the ID into into the gray box on the right side of "destination=". The View ID can be identified through the "id=" value as shown in the image below.<br>

    ![Image11](https://i.imgur.com/QlZwql0.png)

15. If you press "CMD + S" to save, XIB design for Native advertisement is completed.<br>

