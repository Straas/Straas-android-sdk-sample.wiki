[**MediaBrowserServiceCompat**][mediabrowserservice] is our core to offer all playback functionality and videos information.

**We strongly recommend you read [this article][medium]
by Ian Lake first.**
It is a royal road to understand how [MediaBrowserServiceCompat][mediabrowserservice]
and [MediaBrowserCompat][mediabrowser] system work together, how to easy browsing all exciting contents, and how to control everywhere either from bluetooth or UI-side.

## Connect to the Service

As you can see, the first step will be to create a [MediaBrowserCompat][mediabrowser] then connect to our `StraasMediaService`, which extends [MediaBrowserServiceCompat][mediabrowserservice]. Thankfully, there is a helper class `StraasMediaCore` getting things done:

```java
private StraasMediaCore mMediaCore;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    // The usual setContentView, etc
    // Now create the MediaBrowserCompat using StraasMediaCore class
    mMediaCore = new StraasMediaCore(
            // A Context which has to be FragmentActivity, to allow you to use
            // getSupportMediaController() anywhere after successful connecting to MediaBrowserServiceCompat
            this,
            // Pass a connection callback so that we could tell you whether connection is successful or not
            new MediaBrowserCompat.ConnectionCallback() {
                @Override
                public void onConnected() {
                    // Now you could use getSupportMediaController() anywhere!
                    // e.g. getSupportMediaController().getTransportControls().playFromMediaId("5aCtv82p", null);
                }

                @Override
                public void onConnectionFailed() {
                    // Forgot to fill up SDK credential?
                }
            });
    // Now we could get the MediaBrowserCompat, it's time to connect!        
    mMediaCore.getMediaBrowser().connect();
}

@Override
protected void onDestroy() {
    super.onDestroy();
    // Don't forget to disconnect to say good-bye!
    mMediaCore.getMediaBrowser().disconnect();
}
```

## StraasMediaCore API

StraasMediaCore is basically a MediaBrowserCompat generator, it helps you to set the right params we need such as the Service name, SDK credential, player view, user identity, etc. Some of them are optional.

* _`setUiContainer`_ 

  Means that where the video & ad render to, `StraasPlayerView` implement the `UiContainer` interface, you could just put it in this API, then it would show video & ad with default player UI. If you want to your own UI, use `StraasPlayerView` API or implement the `UiContainer`.

* _`setImaHelper`_ 

  Only if you need [Interactive Media Ads(IMA) intergration](https://github.com/StraaS/android-sdk-sample/wiki/Ad-Integration).

* _`setIdentity`_

  You have to put [Identity](https://github.com/StraaS/android-sdk-sample/wiki/Identity) in to represent the user, or he/she will be guest.

  Set different Identity after connected to StraasMediaService will cause whole service data **reset**, including the playback currently playing.

## Next steps

So far, we’ve been focusing on the bare minimum needed to get the connection working. After that, you could do two things:

* Browsing 
 * Browse media content offered by our `StraasMediaService`[(MediaBrowserServiceCompat)][mediabrowserservice].
* Using [MediaControllerCompat][mediacontroller] 
 * Control playbacks.
 * Get playback information by polling vales or register callback to keep UI synced with Service.

These subjects are covered in detail in other chapters.


   [medium]: <https://medium.com/google-developers/mediabrowserservicecompat-and-the-modern-media-playback-app-7959a5196d90>
   [mediabrowserservice]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserServiceCompat.html>
   [mediabrowser]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html>
   [mediacontroller]: <https://developer.android.com/reference/android/support/v4/media/session/MediaControllerCompat.html>
