## Remove MobonSDK included in BidmadSDK

-------

It has been confirmed that the Mobon SDK contains a violation of the Google Play Store policy.<br>
This has been confirmed as an issue occurring in io.github.mobon:mobonSDK 1.0.0.18 or lower version (2021/7/19 distribution).

In BidmadSDK version 1.14.0 or lower, io.github.mobon:mobonSDK 1.0.0.18 or lower mobonSDK is set as a dependency.<br>
To resolve the issue, please follow the guide below to **Update the SDK or keep the SDK version and remove the Dependency**.

--------

### **_Remove MobonSDK Dependency from your current version_**

exclude dependency from BidmadSDK in app's dependencies

1. When using bidmad-androidx version less than 1.14.0
```
    implementation ('com.adop.sdk:bidmad-androidx:1.xx.x'){
       exclude group: "com.mobon.sdk", module: "com.mobon.sdk"
    }
```

   

2. When using bidmad-androidx version 1.14.0
```
    implementation ('com.adop.sdk:bidmad-androidx:1.14.0'){
       exclude group: "io.github.mobon", module: "mobonSDK"
    }
```

----

### **_Bidmad 1.14.1 or higher version applied_**
Please follow the [guide](https://github.com/bidmad/Bidmad-Android/wiki/BidmadSDK-1.14.1-Update-Guide%5BENG%5D) to update the version.




