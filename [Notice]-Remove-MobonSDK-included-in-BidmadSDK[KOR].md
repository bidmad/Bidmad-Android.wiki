## BidmadSDK에 포함된 MobonSDK 제거

-------

MobonSDK에서 구글 플레이 스토어 정책 위반사항이 확인되었습니다.<br>
이는 io.github.mobon:mobonSDK 1.0.0.18 이하 버전(2021/7/19 배포)에서 발생하는 이슈로 확인하였습니다.

BidmadSDK는 1.14.0 이하의 버전에서 io.github.mobon:mobonSDK 1.0.0.18 이하의 mobonSDK가 dependency로 설정되어 있습니다.<br>
해당 이슈를 해결하기 위해 아래 가이드에 따라 **SDK 업데이트 또는 SDK 버전을 유지하고 Dependency 제거** 바랍니다.

--------

### **_현재 사용하는 버전에서 MobonSDK Dependency 제거_**

1. build.gradle : app의 dependencies에서 BidmadSDK에서 dependency exclude

- bidmad-androidx 1.14.0 미만의 버전을 사용 시
```
    implementation ('com.adop.sdk:bidmad-androidx:1.xx.x'){
       exclude group: "com.mobon.sdk", module: "com.mobon.sdk"
    }
```

   

- bidmad-androidx 1.14.0 버전 사용 시
```
    implementation ('com.adop.sdk:bidmad-androidx:1.14.0'){
       exclude group: "io.github.mobon", module: "mobonSDK"
    }
```

2. Android Studio의 Proejct창에서 External Libraries에서 [com.mobon.sdk:com.mobon.sdk] 또는 [io.github.mobon:mobonSDK]가 정상적으로 제거 되었는지 확인.

----

### **_Bidmad 1.14.1 이상 버전 적용_**

[가이드](https://github.com/bidmad/Bidmad-Android/wiki/BidmadSDK-1.14.1-Update-Guide%5BKOR%5D)를 따라 버전 업데이트를 부탁 드립니다.

![ㅇㅇㅇ](https://drive.google.com/uc?id=1BV9PI7tauffzg_4Nivz7VojJ2CsKqI2z)
https://drive.google.com/open?id=1WnNM42a81mTEDyQFlFVyhwoWWZP_JoCx
https://drive.google.com/uc?id=1WnNM42a81mTEDyQFlFVyhwoWWZP_JoCx
https://drive.google.com/uc?id=1BV9PI7tauffzg_4Nivz7VojJ2CsKqI2z

