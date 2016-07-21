<img src="https://event.livehouse.in/straas.io/admintool/images/logo.svg" width="300">


This wiki is your guide to use StraaS Android SDK.


Below is an sample demonstrating some of the features of Android SDK. It will try to play the first content with rolling [Interactive Media Ads (IMA)](https://developers.google.com/interactive-media-ads/) in your StraaS management system. This wiki together with the javadoc, explains how each part of the Android SDK works.

```java
private MediaBrowserCompat mMediaBrowser;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    StraasPlayerView straasPlayerView = (StraasPlayerView) findViewById(R.id.straas);
    straasPlayerView.initialize(this);
    mMediaBrowser = new StraasIOClient(this,
            new MediaBrowserCompat.ConnectionCallback() {
                @Override
                public void onConnected() {
                    mMediaBrowser.subscribe(mediaBrowser.getRoot(),
                            new SubscriptionCallback() {
                                @Override
                                public void onChildrenLoaded(@NonNull String parentId,
                                                             List<MediaItem> children) {
                                    MediaItem item = children.get(0);
                                    if (item != null && item.isPlayable()) {
                                        getSupportMediaController().getTransportControls()
                                                .playFromMediaId(item.getMediaId(), null);
                                    }
                                }
                            });
                }
            })
            .setUiContainer(straasPlayerView)
            .setImaHelper(new ImaHelper())
            .getMediaBrowser();
    mMediaBrowser.connect();
}

@Override
protected void onStop() {
    super.onStop();
    if (getSupportMediaController() != null) {
        getSupportMediaController().getTransportControls().pause();
    }
}

@Override
protected void onDestroy() {
    super.onDestroy();
    mMediaBrowser.disconnect();
}
```

