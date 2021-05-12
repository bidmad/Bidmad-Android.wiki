# Native Ad Layout Setting Guide

BidmadSDK를 이용하여 Native Ad 레이아웃을 구성하려면 아래 9가지 구성 요소가 필요합니다.<br>

- mediaView_common : 일부 네트워크에서 참조하는 이미지 뷰
- mediaView : 일반적으로 네트워크에서 참조하는 이미지 뷰
- img_icon_common : 일부 네트워크에서 참조하는 아이콘 뷰
- img_icon : 일반적으로 네트워크에서 참조하는 아이콘 뷰
- txt_body : 본문 노출을 위한 텍스트 뷰
- txt_title : 타이틀 노출을 위한 텍스트 뷰
- adCallToActionButton : 액션 수행을 위한 버튼 뷰
- adChoicesContatiner : 페이스북의 AdChoices 아이콘에 대응
- img_icon_privacy : 개인정보 아이콘 노출을 위한 뷰

위 9가지 구성요소 중에서도 [mediaView_common / mediaView], [img_icon_common / img_icon]은 하나의 레이아웃 안에 구성해야합니다.<br>

아래는 Sample에 첨부된 Native Ad Layout 입니다.<br>
#### *newslist_native_item_ad(Sample)
```java
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:background="#ffffff">

    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">


        <FrameLayout
            android:id="@+id/imageGroup"
            android:layout_alignParentTop="true"
            android:layout_width="match_parent"
            android:layout_height="200dp"
            android:layout_centerVertical="true">

            <com.adop.sdk.nativead.CustomNativeImageView
                android:id="@+id/mediaView"
                android:layout_width="match_parent"
                android:layout_height="match_parent"/>

            <ImageView
                android:layout_alignParentTop="true"
                android:id="@+id/mediaView_common"
                android:layout_width="match_parent"
                android:layout_height="match_parent"/>

        </FrameLayout>

        <RelativeLayout
            android:layout_width="match_parent"
            android:layout_height="70dp"
            android:layout_below="@id/imageGroup">
            <FrameLayout
                android:id="@+id/iconGroup"
                android:layout_width="55dp"
                android:layout_height="55dp"
                android:layout_centerVertical="true"
                android:layout_marginLeft="10dp"
                android:layout_marginRight="10dp">
                <com.adop.sdk.nativead.CustomNativeIconView
                    android:id="@+id/img_icon"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent"/>
                <ImageView
                    android:id="@+id/img_icon_common"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent"/>


            </FrameLayout>
            <Button
                android:id="@+id/adCallToActionButton"
                android:layout_width="50dp"
                android:layout_height="wrap_content"
                android:layout_alignParentRight="true"
                android:layout_centerVertical="true"
                android:background="@drawable/activity_btn"
                android:layout_marginRight="10dp"
                android:clickable="false"
                android:text=""
                android:textColor="@android:color/white"
                android:textSize="11dp"/>

            <ImageView
                android:visibility="gone"
                android:id="@+id/img_icon_privacy"
                android:layout_width="40dp"
                android:layout_height="40dp"
                android:padding="10dp"
                android:layout_alignParentRight="true"
                android:layout_alignParentEnd="true"
                android:layout_alignParentTop="true"/>

            <TextView
                android:id="@+id/txt_title"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_toLeftOf="@id/adCallToActionButton"
                android:layout_toRightOf="@id/iconGroup"
                android:ellipsize="end"
                android:maxLines="1"
                android:layout_marginTop="10dp"
                android:textColor="#000000"
                android:textSize="15dp"
                android:textStyle="bold" />

            <TextView
                android:id="@+id/txt_body"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_below="@id/txt_title"
                android:layout_toLeftOf="@id/adCallToActionButton"
                android:layout_toRightOf="@id/iconGroup"
                android:ellipsize="end"
                android:maxLines="2"
                android:textColor="#777777"
                android:textSize="12dp" />


        </RelativeLayout>

    </RelativeLayout>
    <LinearLayout
        android:id="@+id/adChoicesContainer"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal">

    </LinearLayout>

</FrameLayout>
```

마지막으로 실제 Native Ad가 노출될 View에 Container Layout을 생성하는 것으로 Layout 구성은 작업은 완료 됩니다.<br>
#### *activity_native(Sample)
```java
...
<com.adop.sdk.nativead.CustomNativeAdLayout
    android:id="@+id/native_ad_container"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
...
```


구성한 Native Ad Layout과 Container를 BaseNativeAd를 통해 세팅하세요.
```java
...
layoutNative = findViewById(R.id.native_ad_container);
nativeAd.setNativeAdContainer(layoutNative, R.layout.newslist_native_item_ad);

nativeAd.registerViewForInteraction(
        R.id.mediaView_common,
        R.id.mediaView,
        R.id.img_icon_common,
        R.id.img_icon,
        R.id.txt_body,
        R.id.txt_title,
        R.id.adCallToActionButton,
        R.id.adChoicesContainer,
        R.id.img_icon_privacy);
...
```