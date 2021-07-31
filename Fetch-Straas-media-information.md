# Overview

This page shows how to fetch Straas media information in kotlin.

You can user MediaApiManager to fetch Straas media information.

### Create MediaApiManager

- Use straasCore.createMediaApiManager to create a MediaApiManager first:
```kotlin
val mediaApiManager = StraasCore.getInstance(context).createMediaApiManager(StraasMember.GUEST)
```

### Fetching video information by MediaApiManager

All of these requests are implemented in [suspend function](https://kotlinlang.org/docs/composing-suspending-functions.html#lazily-started-async), so you need to execute these functions in a [CoroutineScope](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/coroutine-scope.html).  We use [lifecyclescope](https://developer.android.com/topic/libraries/architecture/coroutines#lifecyclescope) as an example in this page.

- Get Live event information
``` kotlin
lifecycleScope.launch {
    try {
        val liveInfo = mediaApiManager.getLive(liveEventId)
    } catch (e: Exception) {
        // handle exception
    }
}
```

- Get listing information

