# Overview

Straas MediaCore SDK provides functions to interact with Straas media like get video information or play a live event.

# Getting Started

This will show you how to use MediaCore SDK in kotlin.

To use `straas-media-core-kt`, you will need to many execute [suspend functions](https://kotlinlang.org/docs/composing-suspending-functions.html#lazily-started-async), so you need a [CoroutineScope](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/coroutine-scope.html).  
In our example, we use [lifecyclescope](https://developer.android.com/topic/libraries/architecture/coroutines#lifecyclescope) as the CoroutineScope.

## Include
Add dependency of SDK `straas-media-core-kt` in gradle file.  
See [Add Straas Android SDK](https://github.com/Straas/Straas-android-sdk-sample/wiki/Using-Straas-Android-SDK#add-straas-android-sdk) for more information.

## Enable Straas SDK
Follow [Enable Straas SDK](https://github.com/Straas/Straas-android-sdk-sample/wiki/Enable-Straas-SDK) to enable Straas SDK.

## Using MediaCore
These are main components of `straas-media-core-kt`, please see each pages for more information:
- **MediaApiManager**: Get media information
- **StraasPlayer**: Player for Straas media
- **LiveEventListener**: Observer of live event broadcast state and other properties
