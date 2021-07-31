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

- Play a video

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

