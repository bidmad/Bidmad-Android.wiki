## (Android) BidmadSDK 1.14.1 Update Guide

-------
1.14.0 Changes. <br>-Add new adType RewardInterstitial / AppOpen <br>-Add new network Pangle

1.14.1 Changes. <br>-Delete Mobon SDK <br>-bugs fix<br>

**MobonSDK included in version 1.14.0 or lower contains violations of Google Play Store policy**, so please follow the guide below to apply version 1.14.1 or higher.<br>

--------

### **_Android Studio Project_**

1. Add the following code to allprojects> repositories tag in Build.gradle:App Level file

   ```
        mavenCentral()
        maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' } //Adift
        maven {
            url "s3://repo.cauly.net/releases"
            credentials(AwsCredentials) {
                accessKey "AKIAWRZUK5MFKYVSUOLB"
                secretKey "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"
            }
        } //Cauly
        maven { url "https://bidmad-sdk.s3.amazonaws.com/" } //bidmad
        maven { url "https://sdk.tapjoy.com/" } //Tapjoy
        maven { url "https://artifact.bytedance.com/repository/pangle"} //Pangle
        maven { url "https://jitpack.io" } //adpie
   ```

2. BidmadSDK Version Update
   Change the bidmadSDK version to 1.14.1 in build.gradle:app dependencies tag

   ```
       implementation 'com.adop.sdk:bidmad-androidx:1.14.1'  //Androidx
   ```
