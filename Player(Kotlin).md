# Overview

This page shows how to play Straas media in kotlin.

You can use StraasPlayer to play Straas media.

## Create StraasPlayer

- Use straasCore.createStraasPlayer to create a StraasPlayer:
```kotlin
val straasPlayer = StraasCore.getInstance(context).createStraasPlayer(context, StraasMember.GUEST)
```

## Functions of StraasPlayer

StraasPlayer can play Straas media as a player.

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
