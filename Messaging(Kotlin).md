# Overview

StraaS Messaging SDK provides a easy way to establish a Real-Time chatroom or message board!

This page will show you how to use messaging SDK in kotlin.

# Getting Started
This shows you how to use Messaging SDK step by step

## Include
Add dependency using Gradle.  
Add SDK `straas-messaging-kt` first.  
See [Using Straas Android SDK](https://github.com/Straas/Straas-android-sdk-sample#using-straas-android-sdk) for more information.


## Create ChatroomManager

- Use straasCore.createChatroomManager to create a ChatroomManager:
```kotlin
val chatroomManager = StraasCore.getInstance(context).createChatroomManager(StraasMember.GUEST)
```


## Functions of StraasPlayer

StraasPlayer can play Straas media as a player.

You will need to execute [suspend functions](https://kotlinlang.org/docs/composing-suspending-functions.html#lazily-started-async), so you need a [CoroutineScope](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/coroutine-scope.html). In this page, we use [lifecyclescope](https://developer.android.com/topic/libraries/architecture/coroutines#lifecyclescope) as the CoroutineScope.

- Attach Surface

Before we start playing a Straas media, we need to notify StraasPlayer which [Surface](https://developer.android.com/reference/android/view/Surface) to render.

In this example, we use SurfaceView for the View to render.
``` kotlin
val surfaceView = //get your SurfaceView
surfaceView.holder.addCallback(object : SurfaceHolder.Callback {
    override fun surfaceCreated(holder: SurfaceHolder) {
        straasPlayer.attachSurface(holder.surface)
    }

    override fun surfaceChanged(holder: SurfaceHolder, format: Int, width: Int, height: Int) {
        straasPlayer.attachSurface(holder.surface)
    }

    override fun surfaceDestroyed(holder: SurfaceHolder) {
        straasPlayer.attachSurface(null)
    }
})
surfaceView.holder.surface?.let {
    if (it.isValid) {
        straasPlayer.attachSurface(it)
    }
}
```


## Play Straas media

StraasPlayer can play PlayItems, i.e. LivePlayItem, VideoPlayItem, and PlaylistPlayItem.

- Play Video

To player a video, we need to get a VideoPlayItem by MediaApiManager first, see [fetching video information](https://github.com/Straas/Straas-android-sdk-sample/wiki/Fetch-Straas-media-information#fetching-video-information-by-mediaapimanager) for more information.
``` kotlin
lifecycleScope.launch {
    val videoPlayItem = try {
        mediaApiManager.getVideo(id)
    } catch (e: Exception) {
        //handle exception
    }
    straasPlayer.play(videoPlayItem)
}
```

- Play live event
``` kotlin
lifecycleScope.launch {
    val livePlayItem = try {
        mediaApiManager.getLive(liveId)
    } catch (e: Exception) {
        //handle exception
    }
    straasPlayer.play(livePlayItem)
}
```
When you start to play a live event. You can observe properties change of a live event like **liveBroadcastStateV2**, **liveBroadcastStartTimeMs**, **liveStatisticCcu**, and **liveStatisticHitCount** via [StateFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/).

```kotlin
lifecycleScope.launch {
    straasPlayer.liveBroadcastStateV2.collect { broadcastStateV2 ->
        //handle new liveBroadcastStateV2
    }
}
```



- Play playlist items

You need to create PlaylistPlayItem by passing playlistItems.  
``` kotlin
lifecycleScope.launch {
    val listData = try {
        mMediaApiManager.getPlaylistItems(id)
    } catch (e: Exception) {
        //handle exception
    }
    mStraasPlayer.play(PlaylistPlayItem(listData.items))
}
```

If you want to play more playlist items, you can passing more **PlaylistItems** to **PlaylistPlayItem**.  
Then, you can use **skipToNext**, **skipToPrevious**, and **skipToQueueItem** to play target playlist item in the PlaylistPlayItem.

Note. You can know the current playlist queue information by **queueItems** and **queueItemsIndex**

## Observe playback state change

You can get the playback state or observe the change of it by **StraasPlayer.playbackState** in [StateFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/).


``` kotlin
val currentPlaybaskState = straasPlayer.playbackState.value
// handle current playback state
```

``` kotlin
lifecycleScope.launch {
    straasPlayer.playbackState.collect { playbackState ->
        // handle new playback state
    }
}
```

## Error handle

StraasPlayer broadcast error by **event.OnError** in [SharedFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/index.html)

``` kotlin
lifecycleScope.launch {
    straasPlayer.event.collect { event ->
        if (event is io.straas.android.sdk.media.model.Event.OnError) {
            val exception = event.exception
            // handle exception
        }
    }
}
```

## Other functions of StraasPlayer

There are many functions in StraasPlayer.  
Here are some examples:

- **playbackSpeed**: To set or get the playback state.
- **textTrack**: To get the text track, so you can show them on UI.
- **getCurrentPosition**: Get the current playback position.
- ...

There are still some functions in StraasPlayer, you can read the **API document** for more information.