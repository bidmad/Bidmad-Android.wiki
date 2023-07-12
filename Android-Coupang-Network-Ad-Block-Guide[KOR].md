# 광고 차단 인터페이스 가이드 (AOS)

&nbsp;이 가이드는 광고 차단 상태 정보 인터페이스의 사용 방법을 제공합니다. 사용자가 쿠팡 광고를 클릭하면 설정된 시간 동안 광고 차단 상태로 변경되며, BidmadSDK는 해당 상태 정보를 SDK 사용자에게 전달하기 위해 상태 프로퍼티(status)와 콜백(AdFreeEventListener)을 제공합니다. BidmadSDK는 광고를 차단하지 않으며, 광고 차단 기능은 SDK 사용자가 직접 구현해야 합니다.<br>
&nbsp;광고 차단 설정을 원하신다면 TechLabs 플랫폼 사업부 운영팀에게 문의하세요.

## 광고 차단 구현

### 광고 차단 여부 확인

아래와 같이 콜백을 받기 전, 광고 차단 여부에 대한 상태를 다음 인터페이스로 확인가능합니다.

```java
AdFreeInformation adFreeInformation = AdFreeInformation.getInstance();
if(adFreeInformation.getAdFreeStatus()){
    //광고 차단 상태

}else {
    //광고 미 차단 상태
}
```

### 콜백 구현

광고 차단 상태가 변경될 때 콜백을 받으려면 리스너를 세팅해야 합니다.

```java
adFreeInformation.setOnAdFreeListener(new AdFreeInformation.AdFreeEventListener() {
    @Override
    public void onAdStatus(boolean isFree) {
        //광고 차단 상태 isFree를 전달 받습니다.
    }
}
```