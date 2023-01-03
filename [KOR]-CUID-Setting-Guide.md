## CUID Setting

CUID는 앱 보유사에 의해 설정된 고유한 사용자 식별자를 말합니다.<br>
데이터 정확도와 타겟팅을 향상하기 위해 CUID를 Bidmad로 전달하세요.

-------

### CUID 전송 시 주의 사항

앱 사용자의 개인정보를 보호하기 위해 사용자를 직접 식별 가능한 정보를 제외하고 CUID를 구성하세요.<br>
이메일 주소, 이름, 전화번호, 주민등록번호 등을 포함하지 않아야 합니다.

또한, Bidmad에 전송할 CUID 구성 시 SHA256이상의 해싱을 사용하는 것을 권장합니다.

-------

### 구현

CUID를 load 함수를 호출하기 전에 구성하여 setCUID 함수를 통해 설정하세요.<br>
setCUID는 각 광고 타입별 Class에서 제공됩니다. 자세한 것은 [Reference](https://github.com/bidmad/Bidmad-iOS/wiki/README-ClassReference)를 확인 하세요.

- 예시

```
    BidmadRewardAd rewardAd = [[BidmadRewardAd alloc] initWith:self zoneID:zoneID];

    ...

    [rewardAd setCUID:@"YOUR ENCRYPTED ID"];

    [rewardAd load];
```

-------

### BidmadSDK v5.0.0 이상 버전 사용의 경우

v5.0.0부터 CUID 설정 인터페이스 "setCUID:(NSString *)"가 BidmadCommon 클래스로 이동되었습니다.<br>
CUID 설정은 다음 예를 참조하십시오.

- 예시

```
     [BidmadCommon setCuid:@"<#Your CUID#>"];
```
