# Overview

StraaS Messaging SDK provides an easy way to establish a Real-Time chatroom or message board!

# Getting Started

This will show you how to use messaging SDK in kotlin.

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
You need to connect to a chatroom to do operations about a chatroom like sending message or get users list of a chatroom.  
```kotlin
lifecycleScope.launch {
    val chatroomName = "your chatroom name"
    chatroomManager.connect(chatroomName)
}
```