# Native Ad Layout Setting Guide

To compose Native Ad layout using BidmadSDK, the following 9 components are required.<br>

- mediaView_common : Image views referenced by some networks
- mediaView : Image views commonly referenced by networks
- img_icon_common : Icon views referenced by some networks
- img_icon : Icon views commonly referenced by networks
- txt_body : Text view for body
- txt_title : Text view for title
- adCallToActionButton : Button view for running action
- adChoicesContatiner : Corresponds to Facebook's AdChoices icon
- img_icon_privacy : View for privacy icon

Among the above 9 components, [mediaView_common / mediaView] and [img_icon_common / img_icon] must be configured in one layout.<br>

Below is the Native Ad Layout attached to the Sample.<br>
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

Finally, by creating a container layout in the view where the actual Native Ad will be exposed, the layout configuration is completed.<br>
#### *activity_native(Sample)
```java
...
<com.adop.sdk.nativead.CustomNativeAdLayout
    android:id="@+id/native_ad_container"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"/>
...
```

Set the configured Native Ad Layout and Container through BaseNativeAd.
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