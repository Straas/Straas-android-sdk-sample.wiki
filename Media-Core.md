[**MediaBrowserServiceCompat**][mediabrowserservice] is our core to offer all playback functionality and videos information.

**We strongly recommend you read [this article][medium]
by Ian Lake first.**
It is a royal road to understand how [MediaBrowserServiceCompat][mediabrowserservice]
and [MediaBrowserCompat][mediabrowser] system work together, how to easy browsing all exciting contents, and how to control everywhere either from bluetooth or UI-side.

## Connect to the Service

**Be sure to [[fill up our SDK credential|SDK-Credential]] first.**

As you can see in the Medium article, the first step generally will be to create a [MediaBrowserCompat][mediabrowser] then connect to our `StraasMediaService`, which extends [MediaBrowserServiceCompat][mediabrowserservice]. Thankfully, there is a helper class `StraasMediaCore` getting things done:

```java
private StraasMediaCore mMediaCore;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    // The usual setContentView, etc
    // Now create the MediaBrowserCompat using StraasMediaCore class
    mMediaCore = new StraasMediaCore(
            // The user who represents in the StraaS MediaBrowserServiceCompat
            Identity.GUEST,
            // Pass a connection callback so that we could tell you whether connection is successful or not
            new MediaBrowserCompat.ConnectionCallback() {
                @Override
                public void onConnected() {
                    // If you are using FragmentActivity
                    setSupportMediaController(mMediaCore.getMediaController());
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
protected void onStop() {
    super.onStop();
    if (getSupportMediaController() != null) {
        if (isFinishing()) {
            // If you want to destroy the Activity as well as the MediaBrowserServiceCompat,
            // you have to stop all playback actions.
            getSupportMediaController().getTransportControls().stop();
        } else {
            getSupportMediaController().getTransportControls().pause();
        }
    }
}

@Override
protected void onDestroy() {
    super.onDestroy();
    // Don't forget to disconnect to say good-bye!
    mMediaCore.getMediaBrowser().disconnect();
}
```

## StraasMediaCore API

StraasMediaCore is basically a MediaBrowserCompat generator, it helps you to set the right parameters we need such as the Service name, SDK credential, player view, user identity, etc.

More info please checkout [javadoc](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html).

## Next steps

So far, we’ve been focusing on the bare minimum needed to get the connection working. After that, you could do two things:

* [[Browsing|Browse-items]] 
 * Browse media content offered by our `StraasMediaService`[(MediaBrowserServiceCompat)][mediabrowserservice].
* Using [MediaControllerCompat][mediacontroller] 
 * [[Control playbacks|Interact-with-Video#control-playbacks]].
 * Get playback information by [[polling vales or register callback|Interact-with-Video#get-playback-information]] to keep UI synced with Service.

There is one more thing, we prepare a [[sample player view|Player-UI]] for you!

These subjects are covered in detail in other chapters.


   [medium]: <https://medium.com/google-developers/mediabrowserservicecompat-and-the-modern-media-playback-app-7959a5196d90>
   [mediabrowserservice]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserServiceCompat.html>
   [mediabrowser]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html>
   [mediacontroller]: <https://developer.android.com/reference/android/support/v4/media/session/MediaControllerCompat.html>
