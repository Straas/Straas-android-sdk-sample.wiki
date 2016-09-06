After [[connect|https://github.com/StraaS/android-sdk-sample/wiki/Core#connect-to-the-service]] to `StraasMediaService`[(MediaBrowserServiceCompat)][mediabrowserservice] via `StraasMediaCore`, we could use the [MediaBrowserCompat][mediabrowser] to browse [list](https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html#subscribe(java.lang.String, android.support.v4.media.MediaBrowserCompat.SubscriptionCallback)) (pure list or playlist) or [single item](https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html#getItem(java.lang.String, android.support.v4.media.MediaBrowserCompat.ItemCallback)) in your StraaS management system.

For the browsing basic you could read [this article][medium] by Ian Lake. 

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

If there is a page token at the last item, use this as the next `parentId` to [subscribe](https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html#subscribe(java.lang.String, android.support.v4.media.MediaBrowserCompat.SubscriptionCallback)), and you will get the next page, if the page token is empty means that you are reaching at the end of the list.


[mediabrowserservice]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserServiceCompat.html>
   [mediabrowser]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html>
[medium]: <https://medium.com/google-developers/mediabrowserservicecompat-and-the-modern-media-playback-app-7959a5196d90>