# Guide for Privacy Manifest & Privacy Survey [EN]

__\*\* For Unreal Engine users, please follow the [Guide for Privacy Manifest (Unreal Only)](https://github.com/bidmad/Bidmad-Unreal/wiki/Guide-for-Privacy-Manifest-(Unreal-Only)-%5BEN%5D#embedding-the-privacy-manifest-file-to-your-app) and skip to [App distribution & privacy label generation](https://github.com/bidmad/Bidmad-iOS/wiki/Guide-for-Privacy-Manifest-&-Privacy-Survey-%5BEN%5D#app-distribution--privacy-label-generation) section below. \*\*__

Beginning of May 1, Apple will be enforcing developers to integrate Privacy Manifest into their applications to allow better understanding of privacy specifics by the App Store users. [Privacy updates for App Store submissions](https://developer.apple.com/news/?id=3d8a9yyh)

And in doing so, if you do not embed a correct privacy manifest file into your app, AppStore will reject your application with an email, detailing what APIs used in your app require the description of reasons for usage.

Because the privacy manifest file does not apply to static frameworks, the following instruction on how to apply the manifest file manually is provided. 

And, in terms of our BidmadSDK & dependent Ad Network SDKs, the following privacy manifest guide will cover the data usage & API usage. However, your application may require additional description. So, please refer to the Apple's guide to further check if your application requires any additional descriptions: [Describing use of required reason API](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api)

#### Creating privacy manifest & embedding the file to your app

1. Click new file in Xcode and add App Privacy file to your app.

![Create_PrivacyManifest](https://i.imgur.com/aTgEcq4.png)

2. Make sure that your App Privacy file targets your app.

![Setting_up_target_for_app](https://i.imgur.com/43mSkCR.png)

3. This is our template for App Privacy file. BidmadSDK and dependent ad networks require the use of the following APIs.

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>NSPrivacyAccessedAPITypes</key>
	<array>
		<dict>
			<key>NSPrivacyAccessedAPIType</key>
			<string>NSPrivacyAccessedAPICategorySystemBootTime</string>
			<key>NSPrivacyAccessedAPITypeReasons</key>
			<array>
				<string>35F9.1</string>
			</array>
		</dict>
		<dict>
			<key>NSPrivacyAccessedAPIType</key>
			<string>NSPrivacyAccessedAPICategoryFileTimestamp</string>
			<key>NSPrivacyAccessedAPITypeReasons</key>
			<array>
				<string>C617.1</string>
			</array>
		</dict>
		<dict>
			<key>NSPrivacyAccessedAPIType</key>
			<string>NSPrivacyAccessedAPICategoryUserDefaults</string>
			<key>NSPrivacyAccessedAPITypeReasons</key>
			<array>
				<string>CA92.1</string>
			</array>
		</dict>
		<dict>
			<key>NSPrivacyAccessedAPIType</key>
			<string>NSPrivacyAccessedAPICategoryDiskSpace</string>
			<key>NSPrivacyAccessedAPITypeReasons</key>
			<array>
				<string>E174.1</string>
				<string>7D9E.1</string>
			</array>
		</dict>
	</array>
</dict>
</plist>
```

![Enter_in_privacy_categories_and_reasons](https://i.imgur.com/iFySsXZ.png)
![Privacy_categories_and_reasons_in_Plist_format](https://i.imgur.com/pz0hILJ.png)

#### App distribution & privacy label generation

1. Click on archive button to create the archived version of your app.

![Archive_Button_Click](https://i.imgur.com/Slqk7t4.png)

2. Once your archived app product is displayed in Archives window of Xcode, right-click on your targetted archive and click "Generate Privacy Report."

![Generate_Privacy_Report_Click](https://i.imgur.com/4yC0G6a.png)

3. Once the privacy report is generated, you will be able to see a PDF as below.

![Show_Generated_Privacy_Report](https://i.imgur.com/xjPDLl5.png)

4. Now, distribute your archived app, and go to the appstore connect website and fill out the privacy survey form. All information required to fill out the form is provided in the privacy report PDF. Note that if your app requires additional personal data, tracking, or user-linking other than what we require, please input all the additional criteria into your app survey.

![Privacy_Survey_Input_based_on_Generated_Privacy_Report](https://i.imgur.com/JB3s9y5.png)

5. After you are done with app privacy survey, the final result may look like as follows. However, if your app collects additional data, tracking, or user-linking, those criteria must also be reflected in your app privacy survey.

![Final_Result_of_Privacy_Survey_may_look_like_this](https://i.imgur.com/Wj8hY6v.png)
