# Overview

Straas Messaging SDK provides an easy way to establish a Real-Time chatroom or message board!

# Getting Started

This will show you how to use messaging SDK in kotlin.

To use `straas-messaging-kt`, you will need to many execute [suspend functions](https://kotlinlang.org/docs/composing-suspending-functions.html#lazily-started-async), so you need a [CoroutineScope](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/coroutine-scope.html).  
In this page, we use [lifecyclescope](https://developer.android.com/topic/libraries/architecture/coroutines#lifecyclescope) as the CoroutineScope.

## Include
Add dependency of SDK `straas-messaging-kt` in gradle file.  
See [Add Straas Android SDK](https://github.com/Straas/Straas-android-sdk-sample/wiki/Using-Straas-Android-SDK#add-straas-android-sdk) for more information.

## Enable Straas SDK
Follow [Enable Straas SDK](https://github.com/Straas/Straas-android-sdk-sample/wiki/Enable-Straas-SDK) to enable Straas SDK.

## Using ChatroomManager
Now, you can start to do operation about a chatroom by ChatroomMnager, which is the main component of ChatroomMnager.  

### Create ChatroomManager
We need to create one first.

- Use straasCore.createChatroomManager to create a ChatroomManager:
```kotlin
val chatroomManager = StraasCore.getInstance(context).createChatroomManager(StraasMember.GUEST)
```

### Connect to a chatroom
All the functions of a ChatroomManager can only be executed when you are in a chatroom, so we need to connect to a chatroom first.  
```kotlin
lifecycleScope.launch {
    val chatroomName = "your chatroom name"
    chatroomManager.connect(chatroomName)
}
```
After success, you are in a chatroom now.

### Get users
You can **getUsers(...)** to get users in a chatroom.

```kotlin
lifecycleScope.launch {
    chatroomManager.getUsers(UserType.ONLINE_USER)
}
```

### Get messages
You can **getMessages(...)** to get messages in a chatroom.
```kotlin
lifecycleScope.launch {
    chatroomManager.getMessages(MsgReqParams(perPage = 20, page = 1))
}
```

To get the next page:
```kotlin
lifecycleScope.launch {
    chatroomManager.getMessages(MsgReqParams(perPage = 20, page = 2))
}
```

### Block/revive users
You can use **blockUsers(...)**, **reviveUsers(...)** to change users **role** as a [member](https://github.com/Straas/Straas-android-sdk-sample/wiki/Straas-Member) with required permissions.  
About user permission in a chatroom, see [Roles of messaging service](https://github.com/Straas/Straas-web-document/wiki/Messaging-Service-Concept#roles-of-messaging-service) for more information.

```kotlin
lifecycleScope.launch {
    val label = 2 // label of user to block
    chatroomManager.blockUsers(listOf(label))
}
```

### Remove message
You can use **removeMessage(...)** to remove a message.
```kotlin
lifecycleScope.launch {
    val mnessage = // get from API like ChatroomManager.getMessages(...)
    chatroomManager.removeMessage(mnessage)
}
```

### Listen events
You can get events of a chatroom to get the real-time change or information about this chatroom.
```kotlin
lifecycleScope.launch {
    chatroomManager.events.collect { event -> 
        when (event) {
            is Event.AggregatedDataAdded -> TODO()
            is Event.ChatModeChanged -> TODO()
            is Event.ConnectError -> TODO()
            Event.Connected -> TODO()
            Event.Disconnected -> TODO()
            is Event.InputIntervalChanged -> TODO()
            is Event.MessageAdded -> TODO()
            Event.MessageFlushed -> TODO()
            is Event.MessageRemoved -> TODO()
            is Event.MetadataUpdated -> TODO()
            is Event.PinnedMessageUpdated -> TODO()
            is Event.RawDataAdded -> TODO()
            is Event.UserCount -> TODO()
            is Event.UserJoined -> TODO()
            is Event.UserLeft -> TODO()
            is Event.UserUpdated -> TODO()
        }
    }
}
```

To handle new messages in the chatroom:
```kotlin
lifecycleScope.launch {
    chatroomManager.events.collect { event ->
        when (event) {
            is Event.MessageAdded -> {
                val newMessage = event.message
                // handle new message
            }
        }
    }
}
```

Some properties in event can also be collected independently:
```kotlin
lifecycleScope.launch {
    chatroomManager.chatMode.collect { chatMode ->
        // handle new ChatMode
    }
}
```

### Interact with aggregated data
Aggregated data is another type of text which would be aggregated by Straas server.  
See [data channel](https://github.com/Straas/Straas-web-document/wiki/Messaging-Service-Concept#data-channel-web-ios-android) for more information.

You can use sendAggregatedData to send any text you want to aggregate.
```kotlin
lifecycleScope.launch {
    chatroomManager.sendAggregatedData("like")
}
```

Then, use event to receive text and count of the added aggregated data.
```kotlin
viewModelScope.launch {
    chatroomManager.events.collect {
        if (it is AggregatedDataAdded) {
            for ((key, value) in it.addedAggregatedData) {
                Log.d(TAG, "new aggregated data: key=$key, value = $value")
            }
        }
    }
}
```

Or just get the total aggregated
```kotlin
for ((key, value) in chatroomManager.totalAggregatedData) {
    Log.d(TAG, "total aggregated data: key=$key, value = $value")
}
```

### Error handle
For all the suspend functions, you can catch it to get a Exception if something went wrong.  
The Exception could be **BannedWordException**, [CancellationException](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.coroutines.cancellation/-cancellation-exception/), etc.
```
lifecycleScope.launch {
    val chatroomName = "your chatroom name"
    try {
        chatroomManager.connect(chatroomName)
    } catch (e: Exception) {
        // handle exception
    }
}
```


You can get the error when you disconnect from the chatroom unexpectedly.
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

### Disconnect
If you want to leave the chatroom, remember to call **disconnect(...)** method to let the Straas server know you're leaving.
```kotlin
chatroomManager.disconnect()
```

### Other functions
There are still more functions of ChatroomManager, see **API document** for more information.

# Sample

We have a module `SampleMessagingKt` for demonstrating how to use messaging-kt SDK, you can check it in this repository.