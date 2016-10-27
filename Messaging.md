## Overview
StraaS Messaging SDK provides a easy way to establish a Real-Time chatroom or message board![Alt text](https://camo.githubusercontent.com/78add1bbacd025250c0039a0a81278a4bd9c4fa0/687474703a2f2f63756c746f667468657061727479706172726f742e636f6d2f706172726f74732f66617374706172726f742e676966)

[`straas-messaging`](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging) only provides non-ui part of a chatroom, you can use [`straas-messaging-ui`](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging-UI) instead if you want to create a chatroom fast with default UI.

## Getting Started
This shows you how to establish a chatroom step by step

### Include
Add dependency on jCenter using Gradle.

X.X.X is your preferred version. For the version information, see 
[CHANGELOG](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md)
```
compile 'io.straas.android.sdk:straas-messaging:X.X.X'
```

### Credential
Fill up [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable messaging SDK.

### Connect to a chatroom

* Create ChatRoomManager and do initialization. This method will check if developer has passed [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential). You can get the initialization result from the listener callback.

```java
ChatRoomManager.initialize(new OnResultListener<ChatRoomManager, CredentialFailReason>() {
    @Override
    public void onSuccess(ChatRoomManager chatRoom) {
        // Keep your ChatRoomManager
    }

    @Override
    public void onFailure(CredentialFailReason error) {

    }
});
```

* To get in a chatroom, you can invoke connect(...) method and put. You have to put target channel in and [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity) in to represent the user who connects to the chatroom. You have to put [EventListener](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging#listen-events) in it to listen events, then you will be able to get the connection result(onConnected(...) or onConnectFailed(...)) from it.

```java
chatRoom.connect(chatroomName, identity, true, mEventListener);
```

### Get users/messages

* After getting in a chatroom, you can use getUsers(...) ,getMessages(...) or other methods to get the information required for setting up your UI.

```java
chatRoom.getUsers(1, 20, new OnResultListener<User[], MessagingError>() {
    @Override
    public void onSuccess(User[] result) {}

    @Override
    public void onFailure(MessagingError error) {}
});

chatRoom.getMessages(1, 20, new OnResultListener<Message[], MessagingError>() {
    @Override
    public void onSuccess(Message[] messages) {}

    @Override
    public void onFailure(MessagingError error) {}
});
```

### Block/revive users

* After getting in a chatroom, you can use blockUsers(...), reviveUsers(...) to block users to leave message or revive blocked users to normal members.

```java
chatRoom.blockUsers(users, new OnResultListener<Void, MessagingError>() {
    @Override
    public void onSuccess(Void result) {}

    @Override
    public void onFailure(MessagingError error) {}
});

chatRoom.reviveUsers(users, new OnResultListener<Void, MessagingError>() {
    @Override
    public void onSuccess(Void result) {}

    @Override
    public void onFailure(MessagingError error) {}
});
```

### Remove message

* After getting in a chatroom, you can use removeMessage(...) to remove a message.

```java
chatRoom.removeMessage(message, new OnResultListener<Void, MessagingError>() {
    @Override
    public void onSuccess(Void result) {}

    @Override
    public void onFailure(MessagingError error) {}
});
```

### Listen events
Create a EventListener to listen connection result and events sent from server. You have to set listener when you connect to a chatroom. For example, when onNewMessage(...) callback is invoked, you would get the real-time messages. For more detail about EventListener, you can read the API document.

### Disconnect
* If you want to leave the chatroom, remember to call disconnect(...) method to notify server you leaves.

```java
chatRoom.disconnect();
```

You can see [API document](https://straas.github.io/StraaS-android-sdk-sample/) for more details.