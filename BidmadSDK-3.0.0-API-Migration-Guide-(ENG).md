
# v3.0.0 API Migration Guide 

vOfferWall and RewardInterstitial ad types are deprecated in v3.0.0.<br>
APIs that have been changed or removed from the new API can be checked in the table below, and for a detailed API list, please check [Reference](https://github.com/bidmad/Bidmad-Android/blob/master/README-EN.md#3-Class-Reference)

-------

<table>
  <thead>
    <tr style="background-color: #A6A6A6;">
      <th width="25%">Legacy Class</th>
      <th width="25%">Method</th>
      <th width="25%">3.0.0 Class</th>
      <th width="25%">Method</th>
    </tr>
  </thead>
  <tbody>
   <tr>
      <td>Common</td> 
      <td>initializeSdk(Activity)</td>
      <td>Common</td>
      <td>Move to BidmadCommon</td>
    </tr>
    <tr>
      <td>BidmadCommon</td> 
      <td> - </td>
      <td>BidmadCommon</td>
      <td>initializeSdk(Activity, String) / initializeSdk(Activity)</td>
    </tr>
    <tr>
      <td rowspan = 2>AdViewListener</td> 
      <td>onLoadAd(String)</td>
      <td rowspan = 2>AdViewListener</td>
      <td>onLoadAd()</td>
    </tr>
    <tr>
      <td>onFailedAd()</td>
      <td>onLoadFailAd(BMAdError)</td>
    </tr>
    <tr>
      <td rowspan = 2>AppOpenListener</td> 
      <td>onFailedAd()</td>
      <td rowspan = 2>AppOpenListener</td>
      <td>onLoadFailAd(BMAdError)</td>
    </tr>
    <tr>
      <td>onExpired()</td>
      <td>onExpireAd()</td>
    </tr>
    <tr>
      <td >NativeListener</td> 
      <td>onFailedAd()</td>
      <td >NativeListener</td>
      <td>onLoadFailAd(BMAdError)</td>
    </tr>
    <tr>
      <td rowspan = 7>RewardListener</td> 
      <td>onFailedAd()</td>
      <td rowspan = 7>RewardListener</td>
      <td>onLoadFailAd(BMAdError)</td>
    </tr>
	<tr>
      <td>onShowAd(String)</td>
      <td>onShowAd()</td>
    </tr>
	<tr>
      <td>onCompleteAd(String)</td>
      <td>onCompleteAd()</td>
    </tr>
	<tr>
      <td>onOpenAd(String)</td>
      <td>Removed</td>
    </tr>
	<tr>
      <td>onCloseAd(String)</td>
      <td>onCloseAd()</td>
    </tr>
	<tr>
      <td>onClickAd(String)</td>
      <td>onClickAd()</td>
    </tr>
	<tr>
      <td>onSkippedAd(String)</td>
      <td>onSkipAd()</td>
    </tr>
    <tr>
      <td >InterstitialListener</td> 
      <td>onFailedAd()</td>
      <td >InterstitialListener</td>
      <td>onLoadFailAd(BMAdError)</td>
    </tr>
	<tr>
      <td>BidmadOfferwallAd</td> 
      <td>-</td>
      <td> Removed </td>
      <td> - </td>
    </tr>
    <tr>
      <td>BidmadRewardInterstitialAd</td> 
      <td> - </td> 
      <td> Removed </td>
      <td> - </td>
    </tr>
    <tr>
      <td rowspan = 2 >BidmadBannerAd</td> 
      <td>setCUID(String)</td> 
      <td rowspan = 2 >BidmadBannerAd</td>
      <td rowspan = 2 >Move to AdOption</td>
    </tr>
    <tr>
      <td>setChildDirected(boolean)</td> 
    </tr>
    <tr>
      <td rowspan = 3 >BidmadInterstitialAd</td> 
      <td>setCUID(String)</td> 
      <td rowspan = 3 >BidmadInterstitialAd</td>
      <td rowspan = 3 >Move to AdOption</td>
    </tr>
    <tr>
      <td>setChildDirected(boolean)</td> 
    </tr>
     <tr>
     <td>setMute(boolean)</td> 
    </tr>
    <tr>
    <tr>
      <td rowspan = 3 >BidmadRewardAd</td> 
      <td>setCUID(String)</td> 
      <td rowspan = 3 >BidmadRewardAd</td>
      <td rowspan = 3 >Move to AdOption</td>
    </tr>
    <tr>
      <td>setChildDirected(boolean)</td> 
    </tr>
     <tr>
     <td>setMute(booelan)</td> 
    </tr>
    <tr>
      <td rowspan = 3 >BidmadNativeAd</td> 
      <td>setCUID(String)</td> 
      <td rowspan = 3 >BidmadNativeAd</td>
      <td rowspan = 3 >Move to AdOption</td>
    </tr>
    <tr>
      <td>setChildDirected(boolean)</td> 
    </tr>
     <tr>
     <td>setMute(boolean)</td> 
    </tr>
    <tr>
      <td rowspan = 2 >BidmadAppOpenAd</td> 
      <td>setCUID(String)</td> 
      <td rowspan = 2 >BidmadAppOpenAd</td>
      <td rowspan = 2 >Move to AdOption</td>
    </tr>
    <tr>
      <td>setChildDirected(boolean)</td> 
    </tr>
    <tr>
      <td rowspan = 10>AdOption</td> 
      <td>setOrientation(int)</td> 
      <td rowspan = 10>AdOption</td>
      <td rowspan = 2>Removed</td>
    </tr>
    <tr>
      <td>getOrientation()</td> 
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
      <td> - </td> 
      <td>setCuid(String)</td>
    </tr>
     <tr>
      <td> - </td> 
      <td>getCuid()</td>
    </tr>
     <tr>
      <td> - </td> 
      <td>setChildDirected(String)</td>
    </tr>
    <tr>
      <td> - </td> 
      <td>isChildDirected()</td>
    </tr>
    <tr>
      <td> - </td> 
      <td>setUseServerSideCallback(boolean)</td>
    </tr>
    <tr>
      <td> - </td> 
      <td>getUseServerSideCallback(boolean)</td>
    </tr>
  </tbody>
</table>
