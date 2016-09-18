If you want to integration with Interactive Media Ads, first include our extension for IMA in _build.gradle_:
```java
compile 'io.straas.android.sdk:extension-ima:+'
```

All you have to do is to write this line in java code:
```java
mStraasMediaCore.setImaHelper(ImaHelper.newInstance());
```

Then everything is done.

If you build your own player UI, the playback state of Ad is important (you may want to show different UI between normal content). When rolling with Ad, the [getActiveQueueItemId()](https://developer.android.com/reference/android/support/v4/media/session/PlaybackStateCompat.html#getActiveQueueItemId()) will be `StraasMediaCore.AD_PLAYBACK_ID`. `StraasPlayerView` in our sample code handle all playback states correctly.