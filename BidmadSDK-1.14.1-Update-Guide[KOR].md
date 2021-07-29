## (Android) BidmadSDK 1.14.1 업데이트 가이드

------- 
1.14.0 버전 변경 사항 <br>-신규 광고 타입 RewardInterstitial / AppOpen 추가<br>-신규 네트워크 추가 Pangle

1.14.1 버전 변경 사항 <br>-Mobon SDK 제거<br>-버그 수정<br>

**1.14.0 버전 이하에 포함된 MobonSDK에는 구글 Play Store 정책 위반 사항이 포함**되어 있으므로 아래 가이드에 따라 1.14.1 이상 버전을 적용 바랍니다.<br>

--------

### **_Android Studio Project_**

1. Build.gradle : App Level 파일 내 allprojects > repositories 태그에 아래 코드 추가<br>
   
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
3. BidmadSDK 버전 업데이트
   1) build.gradle : app의 dependencies에서 bidmadSDK 버전을 1.14.1으로 변경

   ```
       implementation 'com.adop.sdk:bidmad-androidx:1.14.1'  //Androidx 사용자
   ```

