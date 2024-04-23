# Guide for Privacy Manifest & Privacy Survey [KR]

__\*\* 언리얼 엔진 유저의 경우 [Guide for Privacy Manifest (Unreal Only)](https://github.com/bidmad/Bidmad-Unreal/wiki/Guide-for-Privacy-Manifest-(Unreal-Only)-%5BKR%5D#개인정보-보호-매니페스트-생성-및-앱에-파일-삽입하기)를 따라한 뒤, 아래 [앱 배포 및 개인정보 라벨 생성](https://github.com/bidmad/Bidmad-iOS/wiki/Guide-for-Privacy-Manifest-&-Privacy-Survey-%5BKR%5D#앱-배포-및-개인정보-라벨-생성) 섹션을 진행해주세요. \*\*__

5월 1일부터 Apple은 App Store 사용자가 개인 정보 보호 디테일을 더 잘 이해할 수 있도록 앱의 개인정보 보호 매니페스트 적용을 강제할 예정입니다. 참고: [App Store 제출에 대한 개인정보 보호 업데이트](https://developer.apple.com/news/?id=3d8a9yyh)

따라서 앱에 적절한 개인정보 보호 매니페스트 파일을 포함하지 않으면, 앱스토어에서 제출한 앱의 업데이트 및 배포를 거부할 수 있습니다.

개인정보 보호 매니페스트 파일이 정적 프레임워크에는 적용되지 않기 때문에, 매니페스트 파일을 수동으로 적용하는 방법을 사용자에게 안내드립니다.

다음 개인정보 보호 매니페스트 가이드는 저희 BidmadSDK 및 관련 광고 네트워크 SDK에 대한 데이터 사용 및 API 사용을 커버합니다. 그러나 제출하실 앱은 사용하시는 API 및 타사 라이브러리 사용에 따라 추가적인 설명이 필요할 수 있습니다. 추가적인 설명이 필요한지 확인하시려면, Apple의 가이드를 참조해 주세요: [Describing use of required reason api](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api)

#### 개인정보 보호 매니페스트 생성 및 앱에 파일 삽입하기

1. Xcode에서 새 파일을 만들고 앱에 App Privacy 파일을 추가하세요.

![Create_PrivacyManifest](https://i.imgur.com/aTgEcq4.png)

2. App Privacy 파일이 타겟 앱을 대상으로 하도록 설정하세요.

![Setting_up_target_for_app](https://i.imgur.com/43mSkCR.png)

3. 다음은 App Privacy 파일을 위한 템플릿입니다. BidmadSDK 및 관련 광고 네트워크에서는 다음 API의 사용을 요구합니다.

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

#### 앱 배포 및 개인정보 라벨 생성

1. 앱의 아카이브 버전을 생성하기 위해, archive 버튼을 클릭하세요.

![Archive_Button_Click](https://i.imgur.com/Slqk7t4.png)

2. Xcode의 Archives 창에서 아카이브 형태의 앱이 표시되면, 해당 아카이브 파일을 마우스 오른쪽 버튼으로 클릭하고 "Generate Privacy Report"를 클릭하세요.

![Generate_Privacy_Report_Click](https://i.imgur.com/4yC0G6a.png)

3. 개인정보 보고서가 생성되면, 아래와 같이 PDF를 볼 수 있습니다.

![Show_Generated_Privacy_Report](https://i.imgur.com/xjPDLl5.png)

4. 이제 아카이브된 앱을 배포하고, 앱스토어 커넥트 웹사이트에서 개인정보 설문 양식을 작성하세요. 설문을 작성하는 데 필요한 모든 정보는 개인정보 보고서 PDF에 제공됩니다. 단, 저희 SDK가 요구하는 것 이외에 추가적인 개인정보 데이터, 추적(Tracking) 또는 사용자 연결 데이터(User-linked data)가 필요한 경우, 앱 설문에 모든 추가 사항을 입력하세요.

![Privacy_Survey_Input_based_on_Generated_Privacy_Report](https://i.imgur.com/JB3s9y5.png)

5. 앱 개인정보 설문을 마친 후, 최종 결과는 다음과 같을 수 있습니다. 그러나, 앱이 추가 개인정보 데이터, 추적(Tracking), 또는 사용자 연결 정보(User-linked data)를 수집하는 경우, 해당 기준도 앱 개인정보 설문에 반영되어야 합니다.

![Final_Result_of_Privacy_Survey_may_look_like_this](https://i.imgur.com/Wj8hY6v.png)
