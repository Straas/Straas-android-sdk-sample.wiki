# Overview

**LiveEventListener** can observing the change of properties related with a live event.

If you haven't read [MediaCore(Kotlin)](https://github.com/Straas/Straas-android-sdk-sample/wiki/MediaCore(Kotlin)), please read it first.

## Create LiveEventListener

- Use straasCore.createLiveEventListener to create a LiveEventListener:
```kotlin
val liveEventListener = StraasCore.getInstance(context).createLiveEventListener(StraasMember.GUEST)
```

## Start

Start and pass specified live event id to start observing this properties
```kotlin
lifecycleScope.launch {
    liveEventListener.start(liveId)
}
```

## Observing properties

After start, you can start to get or observe properties in LiveEventListener
```kotlin
val broadcastStateV2 = liveEventListener.broadcastStateV2.value
// handle broadcastStateV2
```

``` kotlin
lifecycleScope.launch {
    liveEventListener.broadcastStateV2.collect { broadcastStateV2 -> 
        // handle new broadcastStateV2
    }
}
```

## Stop

If you don't need to observe these properties anymore, remember to call **stop** to disconnect from server and save the resources.
``` kotlin
liveEventListener.stop()
```


