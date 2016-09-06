Below is an sample demonstrating some of the features of StraaS SDK media core. It will try to play the first content with rolling [Interactive Media Ads (IMA)](https://developers.google.com/interactive-media-ads/) in your StraaS management system. 

**Be sure to [fill up our SDK credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) first.**

```java
private MediaBrowserCompat mMediaBrowser;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    StraasPlayerView straasPlayerView = (StraasPlayerView) findViewById(R.id.straas);
    straasPlayerView.initialize(this);     
    mMediaBrowser = new StraasMediaCore(this,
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
