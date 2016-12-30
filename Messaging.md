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

* Create ChatRoomManager and do initialization. This method will check if developer has passed [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential). Then you can get the initialization result from the returned [Task](https://developers.google.com/android/guides/tasks).

```java
ChatroomManager.initialize().addOnSuccessListener(new OnSuccessListener<ChatroomManager>() {
    @Override
    public void onSuccess(ChatroomManager chatroomManager) {
       //Keep your ChatroomManager
    }
}).addOnFailureListener(new OnFailureListener() {
    @Override
    public void onFailure(@NonNull Exception e) {
       //initialization fails
    }
});
```

* To get in a chatroom, you can invoke [connect(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#connect-java.lang.String-io.straas.android.sdk.base.identity.Identity-int-). You could decide the target chatroom name, who connect to this chatroom, and the [flag](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging#connection-flag) about chatroom type.

```java
chatroomManager.connect(CHATROOM_NAME, MemberIdentity.ME, ChatroomManager.IS_PERSONAL_CHAT | ChatroomManager.WITH_DATA_CHANNEL)
    .addOnSuccessListener(new OnSuccessListener<Void>() {
        @Override
        public void onSuccess(Void aVoid) {
            //Connection success
        }
    }).addOnFailureListener(new OnFailureListener() {
        @Override
        public void onFailure(@NonNull Exception e) {
            //Connection failure
        }
    });
```

### Connection flag
There are two flags about connection.
* [`IS_PERSONAL_CHAT`](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#IS_PERSONAL_CHAT): Whether the target chatroom is a personal chatroom.
* [`WITH_DATA_CHANNEL`](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#WITH_DATA_CHANNEL): Whether you want to enable the data channel feature or not.

### Get users/messages

* After getting in a chatroom, you can use [getUsers(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#getUsers-int-int-), [getMessages(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#getMessages-io.straas.android.sdk.messaging.message.MessageRequest-) or other methods to get the information required for setting up your UI.

```java
MessageRequest request = new MessageRequest.Builder()
    .latestDate(System.currentTimeMillis())
    .page(1)
    .perPage(20)
    .build();
chatroomManager.getMessages(request).addOnCompleteListener(new OnCompleteListener<Message[]>() {
    @Override
    public void onComplete(@NonNull Task<Message[]> task) {
        if (task.isSuccessful()) {
            Message[] msgs = task.getResult();
        } else {
            Exception error = task.getException();
        }
    }
});
```

### Block/revive users

* After getting in a chatroom, you could use [blockUsers(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#blockUsers-java.util.List-), [reviveUsers(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#reviveUsers-java.util.List-) to change users [role](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/messaging/Role.html)

```java
chatroomManager.blockUsers(users).addOnCompleteListener(new OnCompleteListener<Void>() {
    @Override
    public void onComplete(@NonNull Task<Void> task) {
        if (task.isSuccessful()) {
            //success
        } else {
            //failure
        }
    }
});
```

### Remove message

* After getting in a chatroom, you can use removeMessage(...) to remove a message.

```java
chatroomManager.removeMessage(message).addOnCompleteListener(new OnCompleteListener<Void>() {
    @Override
    public void onComplete(@NonNull Task<Void> task) {
        if (task.isSuccessful()) {
            //success
        } else {
            //failure         
        }
    }
});
```

### Listen events
Create a [EventListener](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/messaging/interfaces/EventListener.html) and use it in [addEventListener(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/messaging/ChatroomManager.html#addEventListener-io.straas.android.sdk.messaging.interfaces.EventListener-) to listen events. For example, when onNewMessage(...) callback is invoked, you would get the real-time messages.

### Disconnect
* If you want to leave the chatroom, remember to call disconnect(...) method to notify server your leaving. You could get the result in [Listen events](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging#listen-events).

```java
chatroomManager.disconnect();
```

You could see [API document](https://straas.github.io/StraaS-android-sdk-sample/) for more details.