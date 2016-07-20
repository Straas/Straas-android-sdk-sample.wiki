After [[connect|https://github.com/StraaS/android-sdk-sample/wiki/MediaBrowserServiceCompat#connect-to-the-service]] to `StraasIOService`[(MediaBrowserServiceCompat)][mediabrowserservice] via `StraasIOClient`, we could use [getSupportMediaController()](https://developer.android.com/reference/android/support/v4/app/FragmentActivity.html#getSupportMediaController()) anywhere within this FragmentActivity (including Fragment, View, etc.).

## The power of MediaControllerCompat

With [MediaControllerCompat][mediacontroller], we could do two things:
 * Control playbacks.
 * Get playback information by polling vales or register callback to keep UI synced with Service.

### Control playbacks
Currently we support two starting point to play medias. Use [_playFromMediaId()_](https://developer.android.com/reference/android/support/v4/media/session/MediaControllerCompat.TransportControls.html#prepareFromMediaId(java.lang.String, android.os.Bundle)) to play all your contents served by StraaS and [_playFromUri()_](https://developer.android.com/reference/android/support/v4/media/session/MediaControllerCompat.TransportControls.html#prepareFromUri(android.net.Uri, android.os.Bundle)) to play any video link outside StraaS (e.g. [HLS samples](https://developer.apple.com/streaming/examples/)).

```java
getSupportMediaController().getTransportControls()
     .playFromMediaId("5aCtv82p", null);

getSupportMediaController().getTransportControls()
     .playFromMediaId(mMediaItem.getMediaId(), null);

getSupportMediaController().getTransportControls()
     .playFromUri(Uri.parse(
          "https://devimages.apple.com.edgekey.net/streaming/examples/" + 
          "bipbop_4x3/bipbop_4x3_variant.m3u8"), null);
```

Other common actions just work like a charm such as _play()_, _pause()_, _stop()_, _seekTo()_, _adjustVolume()_, etc.


   [mediabrowserservice]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserServiceCompat.html>
   [mediabrowser]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html>
   [mediacontroller]: <https://developer.android.com/reference/android/support/v4/media/session/MediaControllerCompat.html>