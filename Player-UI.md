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
        android:id="@+id/straas">
    </com.ikala.android.straas.widget.StraasPlayerView>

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

* `play(String channelId, long startPosition)`：To start playing a stream by a video id, and it plays from a specific position.

* `play(String channelId)`：To start playing a stream by a channel id.

* `play()`：To resume playing a stream. You have to set video id from above one of APIs, or it shows error message.

* `pause()`：To pause playing a stream.

* `stop()`：To stop playing a stream.

* `seekTo(long position)`：To seek position from a stream.