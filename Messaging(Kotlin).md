# Overview

StraaS Messaging SDK provides an easy way to establish a Real-Time chatroom or message board!

# Getting Started

This will show you how to use messaging SDK in kotlin.

To use `straas-messaging-kt`, you will need to many execute [suspend functions](https://kotlinlang.org/docs/composing-suspending-functions.html#lazily-started-async), so you need a [CoroutineScope](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/coroutine-scope.html).  
In this page, we use [lifecyclescope](https://developer.android.com/topic/libraries/architecture/coroutines#lifecyclescope) as the CoroutineScope.

## Include
Add dependency of SDK `straas-messaging-kt` in gradle file.  
See [Using Straas Android SDK](https://github.com/Straas/Straas-android-sdk-sample#using-straas-android-sdk) for more information.

## Validation
Follow [this page](https://github.com/Straas/Straas-android-sdk-sample/wiki/Use-Straas-SDK) to enable Straas SDK.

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