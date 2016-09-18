## Overview
In order to let `StraasMediaCore` renders the video and ad, you have to implement [UiContainer](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.UiContainer.html). Thanksfully, we provides `StraasPlayerView` widget in sample project which is open source for developers to establish a player more quickly.![Alt text](https://camo.githubusercontent.com/78add1bbacd025250c0039a0a81278a4bd9c4fa0/687474703a2f2f63756c746f667468657061727479706172726f742e636f6d2f706172726f74732f66617374706172726f742e676966)


## Getting Started
This shows you how to use `StraasPlayerView` step by step.

### Prepared
Be sure to have a [[connected StraasMediaCore|Media-Core#connect-to-the-service]]

### Create a player ui

* First, define `StraasPlayerView` widget in activity layout. (ex: activity_main.xml)

```java
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:id="@+id/root"
    android:orientation="vertical">

    <com.ikala.android.straas.widget.StraasPlayerView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:id="@+id/straas" />

</LinearLayout>
```

* Next, find `StraasPlayerView` view from activity.

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    StraasPlayerView straasPlayerView = (StraasPlayerView) findViewById(R.id.straas);
    straasPlayerView.initialize(this);

}
```

After `findViewById` to set straasPlayerView, you have to invoke `initialize(...)` to generate default ui for player.

### Give to us
The final step, which is the most important, is to place into `StraasMediaCore`. 

You could achieve it either in the constructor:
```java
new StraasMediaCore(mStraasPlayerView, Identity.GUEST, mCallback);
```

or later using `mStraasMediaCore.setUiContainer(playerView)`

### Control media
Follow the [[Control playbacks|Interact-with-Video#control-playbacks]]

### Custom UI (CUSTOM_COLUMN)
StraasPlayerView provides some APIs for developers to custom UI. Before introducing APIs, learn about `CUSTOM_COLUMN` is required. There are 4 types of `CUSTOM_COLUMN` for developer to use.

![Alt text](https://raw.githubusercontent.com/StraaS/StraaS-android-sdk-sample/master/images/custom_column.png)

1. CUSTOM_COLUMN_TOP_RIGHT
2. CUSTOM_COLUMN_BOTTOM_LEFT
3. CUSTOM_COLUMN_BOTTOM_RIGHT1
4. CUSTOM_COLUMN_BOTTOM_RIGHT2

### How to use CUSTOM_COLUMN APIs
By invoking APIs you can set custom view or icon to specific position.

* `removeViewAllCustomColumn()`：Remove all `CUSTOM_COLUMN` from StrassPlayerView.

```java
straasPlayerView.removeViewAllCustomColumn();
```

* `setCustomViewToColumn(@NonNull View customView, @CustomColumnPosition int position)`：Set custom view at specific CUSTOM_COLUMN.

```java
straasPlayerView.setCustomViewToColumn("Your custom view", CUSTOM_COLUMN_TOP_RIGHT);
```

* `removeViewFromCustomColumn(@CustomColumnPosition int position)`：Remove view from specific CUSTOM_COLUMN.

```java
straasPlayerView.removeViewFromCustomColumn(CUSTOM_COLUMN_TOP_RIGHT);
```

* `setLogo(@DrawableRes int resId, @CustomColumnPosition int position)`：Set a logo drawable res id at specific CUSTOM_COLUMN.

```java
straasPlayerView.setLogo("your drawable res id", CUSTOM_COLUMN_TOP_RIGHT);
```

* `setSwitchQualityViewPosition(@CustomColumnPosition int position)`：Set a default switch quality icon at specific CUSTOM_COLUMN.

```java
straasPlayerView.setSwitchQualityViewPosition(CUSTOM_COLUMN_TOP_RIGHT);
```

The switch quality view set to top right position, shows as below image.

![Alt text](https://raw.githubusercontent.com/StraaS/StraaS-android-sdk-sample/master/images/switch_quality.png)
