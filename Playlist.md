Playlist combines [[browsing|Browse items]] and [[playing|Interact with video]].

Below is an sample demonstrating how to play the first video in playlist and skip to the next.
```java
mStraasMediaCore.getMediaBrowser().subscribe("your playlist ID", new SubscriptionCallback() {
    @Override
    public void onChildrenLoaded(@NonNull String parentId, List<MediaItem> children) {
        // play first video in playlist
        getSupportMediaController().getTransportControls().playFromMediaId(children.get(0).getMediaId(), null);
        // skip to the next
        getSupportMediaController().getTransportControls().skipToNext();
    }
});
```