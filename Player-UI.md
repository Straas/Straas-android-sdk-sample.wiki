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

* `play()`：To resume a stream. You have to [play](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Player-UI#play-a-media) and set video id first.

* `pause()`：To pause a stream.

* `stop()`：To stop a stream.

* `seekTo(long position)`：To seek position from a [stream](https://lh3.googleusercontent.com/M1cnuWdZ47654mp7vP3Sf-xUw71bkHM1xdufVULH0SfYwF5DqD0Ye-8412OPr3FiI67XyrRPa-ekZdx4H_B-4lv2w2jnTCYy7W46QDVR8gMnzQZusPL98JjQ1UF84BfEk-zQkQNkp_HyP0f9T7k0blrZtiM_nbB1yaXIlhxvcFU9iFHDvEbof3wScQQ-_cpvWrRAkWxAKk31gtqAUOVh3Ug4Yfv2koflqQ4cMW7p4M_OWqSry2KKq2Jchscj1fTw3q2kLN8w2Z8ZGp55EOZkD4lMp814icAF5Xk6Dtmjxwx559FjuegJRzxjbMDzL0HApCnDG0yHnkJOnXo-JKaKQ34hTHTTHychub-GxqtjRUDe3tAfYXqcG64OOEzGCFci4W2eQedx0JHmSkKpwUGWDTmDTC9hATCyN5e_HARw1JU2r3r7Mtw8kMX0v8rJf7dzY-wr4fZ5Bd4LcgfHCbobJ019LB7KLeB4cee67exvVxC1LIWZnSIOUj7_fvbGOsgvukthuOWGtVlKKOfRBalpDxvBNtuet96RJ3e_-a6OpKBpEpsmGA88OJZ2DrsoqwDULT9zx85f1FUgdgJWpDB6qVTXq0x4jaUcwxTd6a5JgzBhZFt1=w906-h504-no).