# Overview

This page shows how to fetch Straas media information in kotlin.

You can use MediaApiManager to fetch Straas media information.

If you haven't read [MediaCore(Kotlin)](https://github.com/Straas/Straas-android-sdk-sample/wiki/MediaCore(Kotlin)), please read it first.

## Create MediaApiManager

- Use straasCore.createMediaApiManager to create a MediaApiManager first:
```kotlin
val mediaApiManager = StraasCore.getInstance(context).createMediaApiManager(StraasMember.GUEST)
```

## Fetching video information by MediaApiManager

All of these requests are implemented in [suspend function](https://kotlinlang.org/docs/composing-suspending-functions.html#lazily-started-async), so you need to execute these functions in a [CoroutineScope](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/coroutine-scope.html).  We use [lifecyclescope](https://developer.android.com/topic/libraries/architecture/coroutines#lifecyclescope) as an example in this page.

### Get Live event information
``` kotlin
lifecycleScope.launch {
    try {
        val liveInfo = mediaApiManager.getLive(liveEventId)
    } catch (e: Exception) {
        // handle exception
    }
}
```

### Get listing information

- Get public live event list
```kotlin
lifecycleScope.launch {
    val listData = mMediaApiManager.getLiveList()
}
```

We won't load all the live event once because there are too many live events. You can use getLiveListByPageUrl with the pageUrl in last page to get the next page.

Note. ListData.nextPageUrl may be null if there is no next page.
```kotlin
lifecycleScope.launch {
    listData.nextPageUrl?.let { pageUrl ->
        mMediaApiManager.getLiveListByPageUrl(pageUrl)   
    }?: kotlin.run { 
        // handle no next page url
    }
}
```

- Get VOD of live event

You can also get the VOD of live event by MediaApiManager.getVideoListOfLive:
```kotlin
lifecycleScope.launch {
    val listData = mMediaApiManager.getVideoListOfLive(liveId)
}
```