After [[connect|https://github.com/StraaS/android-sdk-sample/wiki/Core#connect-to-the-service]] to `StraasMediaService`[(MediaBrowserServiceCompat)][mediabrowserservice] via `StraasMediaCore`, we could use the [MediaBrowserCompat][mediabrowser] to browse [list](https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html#subscribe(java.lang.String%2C%20android.support.v4.media.MediaBrowserCompat.SubscriptionCallback)) (pure list or playlist) or [single item](https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html#getItem(java.lang.String%2C%20android.support.v4.media.MediaBrowserCompat.ItemCallback)) in your StraaS management system.

For the browsing basic you could read [this article][medium] by Ian Lake.

## Options

There are many options you could use to get the customized list. Just put the key value pair to the options of [subscribe(...)](https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html#subscribe(java.lang.String%2C%20android.os.Bundle%2C%20android.support.v4.media.MediaBrowserCompat.SubscriptionCallback)).  
These are the available options.
* [SUBSCRIBE_CHILDREN_OPTIONS_OWNER_MEMBER_ID](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#SUBSCRIBE_CHILDREN_OPTIONS_OWNER_MEMBER_ID)
* [SUBSCRIBE_CHILDREN_OPTIONS_SORT](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#SUBSCRIBE_CHILDREN_OPTIONS_SORT)

The following code is the example to get the list of live events belonging to category id **17** and **18**.(coming soon)
```java
Bundle bundle = new Bundle();
bundle.putString(StraasMediaCore.SUBSCRIBE_CHILDREN_OPTIONS_CATEGORY_IDS, "17,18");
mStraasMediaCore.getMediaBrowser().subscribe(PARENT_ID_LIVES, bundle,
    new MediaBrowserCompat.SubscriptionCallback() {
        @Override
        public void onChildrenLoaded(@NonNull String parentId, @NonNull List<MediaItem> children, Bundle options) {
            mStraasMediaCore.getMediaBrowser().unsubscribe(PARENT_ID_LIVES);
            for (MediaItem mediaItem : children) {
                Log.d(TAG, "ID: " + mediaItem.getMediaId() +
                        ", title:" + mediaItem.getDescription().getTitle());
            }
        }
});
```


## Pagination 

StraaS management system support [pagination mechanism](https://developer.github.com/guides/traversing-with-pagination/). It means that you could navigate through the pages continuously without counting the current page number and total page number. Easy infinitely scrolling!

```java
@Override
public void onChildrenLoaded(@NonNull String parentId, List<MediaItem> children) {
    // add to adapter etc.
    String pageToken = Utils.extractPageToken(children);
}
```

What exactly the `extractPageToken()` does is under below, we put a page token at the last _MediaItem_ you subscribed.
```java
public static String extractPageToken(@NonNull List<MediaItem> items) {
    return items.get(items.size() - 1)
            .getDescription().getExtras().getString(StraasMediaCore.KEY_PAGE_TOKEN);
}
```

If there is a page token at the last item, use this as the next `parentId` to [subscribe](https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html#subscribe(java.lang.String%2C%20android.support.v4.media.MediaBrowserCompat.SubscriptionCallback)), and you will get the next page, if the page token is empty means that you are reaching at the end of the list.

## Interact with MediaItem
After you got a list of MediaItem from a `parentId`, e.g. MediaBrowser root, playlist ID. If it is [playable](https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.MediaItem.html#isPlayable()), You could use its [MediaId](https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.MediaItem.html#getMediaId()) to play the media. 

```java
mStraasMediaCore.getMediaBrowser().subscribe("your playlist ID", new SubscriptionCallback() {
    @Override
    public void onChildrenLoaded(@NonNull String parentId, List<MediaItem> children) {
        MediaItem item = children.get(0);
        if (item != null && item.isPlayable()) {
            // play first video in playlist
            getSupportMediaController().getTransportControls().playFromMediaId(item.getMediaId(), null);
            // skip to the next
            getSupportMediaController().getTransportControls().skipToNext();
        }
    }
});
```
If the `parentId` is a playlist. It will auto play the next media when current media is end.


## Interact with live details from MediaItem
After you got a live id, you could use it to query more live details such as [COVER_URL](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/media/VideoCustomMetadata.html#COVER_URL) from the description extras of MediaItem to get the image url shown in the StraaS web player when the live streaming is off air. COVER_URL could be uploaded from the **live info page** in [StraaS CMS](https://cms.straas.io).

```java
mStraasMediaCore.getMediaBrowser().getItem(StraasMediaCore.LIVE_ID_PREFIX + "your live id", new MediaBrowserCompat.ItemCallback() {
    @Override
    public void onItemLoaded(MediaBrowserCompat.MediaItem item) {
        if (item == null) {
            return;
        }

        String coverUrl = item.getDescription().getExtras().getString(VideoCustomMetadata.COVER_URL);
    }
});
```

[mediabrowserservice]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserServiceCompat.html>
   [mediabrowser]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html>
[medium]: <https://medium.com/google-developers/mediabrowserservicecompat-and-the-modern-media-playback-app-7959a5196d90>