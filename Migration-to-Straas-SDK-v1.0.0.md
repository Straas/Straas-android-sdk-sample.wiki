# Overview

In Straas SDK 1.0.0, we add 3 SDK: `core`, `straas-media-core-kt`, and `straas-messaging-kt`

- `core` is a replacement of SDK `authentication`  
- `straas-media-core-kt` is a new version `media-core` SDK.
- `straas-messaging-kt` is a new version `messaging` SDK.

We implemented these SDKs in kotlin so developers can use many kotlin API like [StateFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/), [SharedFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/index.html), [Suspending functions](https://www.google.com/search?q=kotlin+suspend+function&rlz=1C5CHFA_enTW931TW931&oq=kotlin+suspend&aqs=chrome.1.69i57j0i512l6j69i60.2299j0j4&sourceid=chrome&ie=UTF-8), etc. to make your code cleaner.  
Besides, we change many interfaces and implement some of them in suspending function to make them more friendly.  
Now, we are going to introduce how to migrate to new version SDK.

## Core

`core` is a replacement of SDK `authentication`, there are some changes:


### Validation

In core, we change the way to do [validation](https://github.com/Straas/Straas-android-sdk-sample/wiki/Use-Straas-SDK#Validation).  
If you are going to use `straas-media-core-kt` and/or `straas-messaging-kt`, please take a look at [validation](https://github.com/Straas/Straas-android-sdk-sample/wiki/Use-Straas-SDK#Validation) to do the validation.  
If you didn't call `Credential.validate()` by yourself and you won't use `straas-media-core-kt` or `straas-messaging-kt`, you don't have to do any change.


### Identity to StraasMember

Now, we use **StraasMember** to replace **Identity**.  
The usage are the same, see **StraasMember** for more information.

### Exception

- [NetworkException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/base/credential/CredentialFailException.NetworkException.html) -> **NetworkException**
- [ServerException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/base/credential/CredentialFailException.ServerException.html) -> **ServerException**
- [WrongInformationException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/base/credential/CredentialFailException.WrongInformationException.html) -> **WrongInformationException**


## media-core-kt

`straas-media-core-kt` is a whole new version of `straas-media-core` written in kotlin.  
We don't use [StraasMediaCore](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html) or [MediaBrowser](https://developer.android.com/reference/android/media/browse/MediaBrowser) as the interface in this version.  
Instead, we design our own interface for better flexibility.

### Here are some mapping for old functions to new functions:

- [COMMAND_DISABLE_AUDIO](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#COMMAND_DISABLE_AUDIO) -> **StraasPlayer.audioDisabled**
- [COMMAND_SET_LOCATION](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#COMMAND_SET_LOCATION) -> **StraasPlayer.location**
- [COMMAND_SET_PLAYBACK_SPEED](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#COMMAND_SET_PLAYBACK_SPEED) -> **StraasPlayer.playbackSpeed**
- [COMMAND_GET_VIDEO_FORMATS](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#COMMAND_GET_VIDEO_FORMATS) -> **StraasPlayer.getVideoFormats**
- [COMMAND_SET_FORMAT_INDEX](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#COMMAND_SET_FORMAT_INDEX) -> **StraasPlayer.setVideoFormatIndex**
- [COMMAND_PLAY_AT_LIVE_EDGE](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#COMMAND_PLAY_AT_LIVE_EDGE) -> **StraasPlayer.playAtLiveEdge**
- [COMMAND_PLAYER_RETRY](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#COMMAND_PLAYER_RETRY) -> **StraasPlayer.retry**
- [EXTRA_TEXT_TRACKS_INFO](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#EXTRA_TEXT_TRACKS_INFO) -> **VideoInfo.textTracks**
- [LIVE_BROADCAST_STATE_V2](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/VideoCustomMetadata.html#LIVE_BROADCAST_STATE_V2) -> **StraasPlayer.liveBroadcastStateV2**
- [LIVE_BROADCAST_START_TIME](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/VideoCustomMetadata.html#LIVE_BROADCAST_START_TIME) -> **StraasPlayer.liveBroadcastStartTimeMs**
- [LIVE_STATISTICS_CCU](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/VideoCustomMetadata.html#LIVE_STATISTICS_CCU) -> **StraasPlayer.liveStatisticCcu**
- [LIVE_STATISTICS_HIT_COUNT](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/VideoCustomMetadata.html#LIVE_STATISTICS_HIT_COUNT) -> **StraasPlayer.liveStatisticHitCount**
- [PLAY_OPTION_SEEK_TIME](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#PLAY_OPTION_SEEK_TIME) -> **PlayOptions.seekTime**
- [PLAY_OPTION_HLS_LIVE_SYNC_INTERVAL_COUNT](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#PLAY_OPTION_HLS_LIVE_SYNC_INTERVAL_COUNT) -> **PlayOptions.hlsLiveSyncIntervalCount**
- [PLAY_OPTION_LIVE_LOW_LATENCY](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#PLAY_OPTION_LIVE_LOW_LATENCY) -> **PlayOptions.liveLowLatency**
- [StraasMediaCore#setPlaneProjectionMode(...)](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#setPlaneProjectionMode-int-) -> **StraasPlayer.videoScalingMode**
   - We rename all of them and remove [PLANE_PROJECTION_MODE_FIT](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#PLANE_PROJECTION_MODE_FIT), but we demonstrate how to fulfill this mode in sample.
- [LiveEventListener](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/LiveEventListener.html) -> **LiveEventListener**
- [CancelledException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.CancelledException.html) -> [CancellationException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.coroutines.cancellation/-cancellation-exception/)
   - We use kotlin original instead.
- [DataDeserializationException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.DataDeserializationException.html) -> **DataSerializationException**
- [DataDeserializationException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.DataDeserializationException.html) -> **DataSerializationException**
- [InternalException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.InternalException.html) -> **DataSerializationException**
- [InvalidLiveIdException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.InvalidLiveIdException.html) -> **RequestRejectedException**
- [NetworkException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.NetworkException.html) -> **NetworkException**
- [NotFoundException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.NotFoundException.html) -> **NotFoundException**
- [PermissionDenialException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.PermissionDeniedException.html) -> **PermissionDenialException**
- [RequestRejectedException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.RequestRejectedException.html) -> **RequestRejectedException**
- [ServerException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.ServerException.html) -> **ServerException**
- [SocketConnectionException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.SocketConnectionException.html) -> **SocketConnectionException**
- [TooManyRequestException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.TooManyRequestException.html) -> **TooManyRequestException**
- [UnauthorizedException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.UnauthorizedException.html) -> **UnauthorizedException**
- [UnavailableException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.UnavailableException.html) -> **UnavailableException**
- [UnprocessableEntityException](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/MediaException.UnprocessableEntityException.html) -> **UnprocessableEntityException**


### Functions to be removed
- [COMMAND_FOREGROUND](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#COMMAND_FOREGROUND)
   - We remove it from SDK and demonstrated it in sample.
- [DRM](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#DRM_LICENSE_URL)
- [ImaHelper](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/ImaHelper.html)
- The unit of duration was changed to second.
- We don't support external url now.
- We don't support 360 media content now.
- BroadcastStateV2 will change to NULL if errors happen.

### Implementation improvement

There are still many internal improvement of the implementation for better user experience, this might change the way SDK works.

### Document

- There are still some functions change. To know how to use them, please read [MediaCore(Kotlin)](https://github.com/Straas/Straas-android-sdk-sample/wiki/MediaCore(Kotlin)).


## messaging-kt

`straas-messaging-kt` is a new version of `straas-messaging` written in kotlin.  
We keep most of the functions, but change the interfaces to make it more friendly for kotlin developers.  
So, you can benefit from it by using kotlin APIs.

### Suspend function
Many functions are implemented in suspend function, so you can control it by CoroutineScope and make your code cleaner.  
For example:
```kotlin
lifecycleScope.launch {
    val chatroomName = "your chatroom name"
    try {
        chatroomManager.connect(chatroomName)
    } catch (e: Exception) {
        // handle exception
    }
}
```

### Using Flow
We use the [Flow API](https://developer.android.com/kotlin/flow) in the SDK.  You can use it to make your code cleaner.  
For example:  
- Get user count by StateFlow
```kotlin
val userCount = chatroomManager.userCount.value
// handle user count
```
- Observe the change of user count by StateFlow
```kotlin
lifecycleScope.launch {
    chatroomManager.userCount.collect { userCount -> 
        // handle the change of user count
    }
}
```

- Besides, we use SharedFlow to implement Event listener, so you can use collect to observe new events:
```kotlin
lifecycleScope.launch {
    chatroomManager.events.collect { event ->
        if (event is Event.ConnectError) {
            val exception = event.error
            // handle connect error
        }
    }
}
```
- Some properties in event can also be collected independently
```kotlin
lifecycleScope.launch {
    chatroomManager.chatMode.collect { chatMode ->
        // handle new ChatMode
    }
}
```

### Behavior changes

- [EventListener.onChatWriteModeChanged()](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/messaging/interfaces/EventListener.html#onChatWriteModeChanged-io.straas.android.sdk.messaging.ChatMode-) -> **Event.ChatModeChanged**
- [MessageRequest](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/messaging/message/MessageRequest.html) -> **MsgReqParams**
- [getAggregatedData](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#getAggregatedData-io.straas.android.sdk.messaging.message.MessageRequest-) -> **getAggregatedDataHistory**
- Add detail messages in **ServerException**
- Adjust the message in **NotFoundException**
- IllegalStateException when execute [updateNickName](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#updateNickname-java.lang.String-) -> wrap it with **RequestRejectedException**
- Remove unused Role: [GLOBAL_MANAGER](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/messaging/Role.html#GLOBAL_MANAGER) and [MASTER](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/messaging/Role.html#MASTER)
- [updateUserRole](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#updateUserRole-io.straas.android.sdk.messaging.User-io.straas.android.sdk.messaging.Role-) receive users label now.
- There are still many little interface changes to make `straas-messaging-kt` kotlin friendly. 

### Implementation improvement

There are still many internal improvement of the implementation for better user experience, this might change the way SDK works.

### Document

- To know more about how to use `straas-messaging-kt`, please read [Messaging(Kotlin)](https://github.com/Straas/Straas-android-sdk-sample/wiki/Messaging(Kotlin)).
