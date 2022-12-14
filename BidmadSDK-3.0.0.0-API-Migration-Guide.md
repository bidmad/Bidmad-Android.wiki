
# v3.0.0.0 API Migration Guide 

v3.0.0.0에서는 OfferWall과 RewardInterstitial 광고 타입 지원이 중단됩니다.<br>
기존 API는 제거되지 않았으며 여전히 호출이 가능하지만, v3.0.0.0 이후 버전에서의 정상동작을 위해 신규 API로 전환 바랍니다.<br>
신규 API에서 변경되거나 제거된 API는 아래 표에서 확인하실 수 있으며, 상세 API 목록은 [Reference](https://github.com/bidmad/Bidmad-Android#3-Class-Reference)를 확인 바랍니다.

-------

<table>
  <thead>
    <tr style="background-color: #A6A6A6;">
      <th width="25%">Legacy Class</th>
      <th width="25%">Method</th>
      <th width="25%">3.0.0.0 Class</th>
      <th width="25%">Method</th>
    </tr>
  </thead>
  <tbody>
      <td>ad.helper.openbidding.adview.BidmadOfferwallAd</td> 
      <td>-</td>
      <td> Removed </td>
      <td> - </td>
    </tr>
    <tr>
      <td>ad.helper.openbidding.rewardinterstitial.BidmadRewardInterstitialAd</td> 
      <td> - </td> 
      <td> Removed </td>
      <td> - </td>
    </tr>
    <tr>
      <td rowspan = 2 >ad.helper.openbidding.adview.BidmadBannerAd</td> 
      <td>setCUID(String)</td> 
      <td rowspan = 2 >ad.helper.openbidding.adview.BidmadBannerAd</td>
      <td rowspan = 2 >Removed</td>
    </tr>
    <tr>
      <td>setChildDirected(boolean)</td> 
    </tr>
    <tr>
      <td rowspan = 3 >ad.helper.openbidding.interstitial.BidmadInterstitialAd</td> 
      <td>setCUID(String)</td> 
      <td rowspan = 3 >ad.helper.openbidding.interstitial.BidmadInterstitialAd</td>
      <td rowspan = 3 >Removed</td>
    </tr>
    <tr>
      <td>setChildDirected(boolean)</td> 
    </tr>
     <tr>
     <td>setMute(boolean)</td> 
    </tr>
    <tr>
    <tr>
      <td rowspan = 3 >ad.helper.openbidding.reward.BidmadRewardAd</td> 
      <td>setCUID(String)</td> 
      <td rowspan = 3 >ad.helper.openbidding.reward.BidmadRewardAd</td>
      <td rowspan = 3 >Removed</td>
    </tr>
    <tr>
      <td>setChildDirected(boolean)</td> 
    </tr>
     <tr>
     <td>setMute(booelan)</td> 
    </tr>
    <tr>
      <td rowspan = 3 >ad.helper.openbidding.nativead.BidmadNativeAd</td> 
      <td>setCUID(String)</td> 
      <td rowspan = 3 >ad.helper.openbidding.nativead.BidmadNativeAd</td>
      <td rowspan = 3 >Removed</td>
    </tr>
    <tr>
      <td>setChildDirected(boolean)</td> 
    </tr>
     <tr>
     <td>setMute(boolean)</td> 
    </tr>
    <tr>
      <td rowspan = 2 >ad.helper.openbidding.appopen.BidmadAppOpenAd</td> 
      <td>setCUID(String)</td> 
      <td rowspan = 2 >ad.helper.openbidding.appopen.BidmadAppOpenAd</td>
      <td rowspan = 2 >Removed</td>
    </tr>
    <tr>
      <td>setChildDirected(boolean)</td> 
    </tr>
    <tr>
      <td rowspan = 9>com.adop.sdk.AdOption</td> 
      <td>setOrientation(int)</td> 
      <td rowspan = 9>com.adop.sdk.AdOption</td>
      <td rowspan = 2>Removed</td>
    </tr>
    <tr>
      <td>getOrientation()</td> 
    </tr>
    <tr>
      <td>setDirect(boolean)</td> 
      <td>setChildDirected(String)</td>
    </tr>
    <tr>
      <td>isDirect()</td> 
      <td>isChildDirected()</td>
    </tr>
    <tr>
      <td>setMute(boolean)</td> 
      <td>setUseMute(boolean)</td>
    </tr>
    <tr>
      <td>isMute()</td> 
      <td>isUseMute()</td>
    </tr>
    <tr>
      <td>setUseServerSideCallback(boolean)</td> 
      <td> - </td>
    </tr>
    <tr>
      <td>getUseServerSideCallback(boolean)</td> 
      <td> - </td>
    </tr>
    <tr>
      <td>isChangedUser(booelan)</td> 
      <td> - </td>
    </tr>
  </tbody>
</table>