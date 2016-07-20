[MediaBrowserServiceCompat][mediabrowserservice] is our core to offer all playback functionality and videos information.

We strongly recommend you read [MediaBrowserServiceCompat and the modern media playback app][medium]
by Ian Lake first.
It is a royal road to understand how [MediaBrowserServiceCompat][mediabrowserservice]
and [MediaBrowserCompat][mediabrowser] system work together, how to easy browsing all exciting contents, and how to control everywhere either from bluetooth or UI-side.

## Connect to the Service

As you can see, the first step will be to create a [MediaBrowserCompat][mediabrowser] then connect to our `StraasIOService`, which extends [MediaBrowserServiceCompat][mediabrowserservice]. Thankfully, there is a helper class `StraasIOClient` getting things done:

```java
private StraasIOClient mStraasIOClient;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    // The usual setContentView, etc
    // Now create the MediaBrowserCompat using StraasIOClient class
    mStraasIOClient = new StraasIOClient(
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
            });
    // Now we could get the MediaBrowserCompat, it's time to connect!        
    mStraasIOClient.getMediaBrowser().connect();
}

@Override
protected void onDestroy() {
    super.onDestroy();
    // Don't forget to disconnect to say good-bye!
    mStraasIOClient.getMediaBrowser().disconnect();
}
```

## Sounds cool, and then?

So far, we’ve been focusing on the bare minimum needed to get the connection working. After that, you could do two things:

* Browsing 
 * Browse media content offered by our `StraasIOService`[(MediaBrowserServiceCompat)][mediabrowserservice].
* Using [MediaControllerCompat][mediacontroller] 
 * Control playbacks.
 * Get playback information by polling vales or register callback to keep UI synced with Service.

These subjects are covered in detail in other chapters.


   [medium]: <https://medium.com/google-developers/mediabrowserservicecompat-and-the-modern-media-playback-app-7959a5196d90>
   [mediabrowserservice]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserServiceCompat.html>
   [mediabrowser]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html>
   [mediacontroller]: <https://developer.android.com/reference/android/support/v4/media/session/MediaControllerCompat.html>
