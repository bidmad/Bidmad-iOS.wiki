## CUID Setting

CUID is a unique user identifier set by the app owner.<br>
Pass your CUID to Bidmad for better data accuracy and targeting.

-------

### Precautions when sending CUID

To protect the privacy of app users, configure CUIDs to exclude information that can directly identify users.<br>
You must not include email address, name, phone number, or Social Security number.

Also, it is recommended to use hashing of SHA256 or higher when configuring the CUID to be sent to Bidmad.

-------

### Development

Configure the CUID before calling the load function and set it through the setCUID function.<br>
setCUID is provided in each ad type class. For details, check [Reference](https://github.com/bidmad/Bidmad-iOS/wiki/README-ClassReference).

- Example

```
    BidmadRewardAd rewardAd = [[BidmadRewardAd alloc] initWith:self zoneID:zoneID];

    ...

    [rewardAd setCUID:@"YOUR ENCRYPTED ID"];

    [rewardAd load];
```

-------

### For BidmadSDK v5.0.0 or higher

From v5.0.0, CUID setting interface "setCUID:(NSString *)" has been moved to BidmadCommon class.<br>
Please refer to the following example for setting CUID.

- Example

```
    [BidmadCommon setCuid:@"<#Your CUID#>"];
``` 
