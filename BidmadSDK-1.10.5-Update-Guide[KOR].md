## (Android) BidmadSDK 1.10.5 업데이트 가이드

-------

1.10.5 버전에서 Adfit Network를 지원하게 됨에 따라 gradle 설정 부분에 변경이 발생하였습니다.<br>
1.10.5 버전으로 업데이트 하시는 고객님들께서는 아래의 절차에 따라 gradle 설정을 변경 부탁 드립니다.

--------

### **_Android Studio Project_**

1. build.gradle(Top level, project)의 allprojects 태그 안에 있는 maven repo 추가
   ```
   allprojects {
       repositories {
          ...
          maven { url 'http://devrepo.kakao.com:8088/nexus/content/groups/public/' } //Adift
       }
   }
   ```
2. build.gradle(Top level, project)의 dependencies 태그 안에 있는 gradle plugin의 버전이 3.5.4보다 낮은 경우 업데이트<br>
*Android 버전 사용자의 경우 업데이트가 필요하지 않습니다.
   ```
      classpath 'com.android.tools.build:gradle:3.5.4'
   ```
3. build.gradle(app level)에서 bidmadSDK version을 1.10.5로 변경
   ```
      implementation 'com.adop.sdk:bidmad-android:1.10.5' // android버전 사용자
      implementation 'com.adop.sdk:bidmad-androidx:1.10.5'// androidx버전 사용자
   ```