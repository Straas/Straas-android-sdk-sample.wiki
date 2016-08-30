## Overview
StraaS sample app provides `StraasPlayerView` widget which is open source for developers to establish a player more quickly.


## Getting Started
This shows you how to use `StraasPlayerView` step by step.

### Prepared
1. You have to fill up [Straas SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable messaging SDK.

2. You have to get media id. Please refer [Media browser and playback](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Media-browser-and-playback) to learn more.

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

* Second, find `StraasPlayerView` view from activity.

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    StraasPlayerView straasPlayerView = (StraasPlayerView) findViewById(R.id.straas);
    straasPlayerView.initialize(this);

    straasPlayerView.play("your media id");
}
```

After `findViewById` to set straasPlayerView, you have to invoke `initialize(...)` to generate default ui for player.

### Play a media

```java
straasPlayerView.play("your media id");
```
or
```java
straasPlayerView.play("your media id", "Start position millisecond");
```

### Control media
StraasPlayerView provides APIs to control media.

* `play()`：To resume a stream. You have to [play](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Player-UI#play-a-media) and set video id first.

* `pause()`：To pause a stream.

* `stop()`：To stop a stream.

* `seekTo(long position)`：To seek position from a stream.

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
