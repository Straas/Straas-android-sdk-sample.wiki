## Overview
StraaS Chatroom UI SDK provides a widget to establish a chat room ui


## Getting Started
This shows you how to establish a chat room ui step by step

### Prepared
* you have to fill up [Straas SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable messaging SDK.

* import the Chatroom UI SDK by setting build.gradle.

```java
compile 'io.straas.android.sdk:straas-messaging-ui:+'
```

### Create a chat room ui
Chatroom UI SDK provides `ChatroomView` widget to establish a chat room ui.

* First, define `ChatroomView` widget in activity layout. (ex: activity_main.xml)

```java
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <io.straas.android.sdk.messaging.ui.ChatroomView
        android:id="@+id/chatroom"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content">
    </io.straas.android.sdk.messaging.ui.ChatroomView>

</RelativeLayout>
```

* Second, find `ChatroomView` view from activity.<br/>

```java
@Override
protected void onCreate(@Nullable Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    
    setContentView(R.layout.activity_main);

    ChatroomView chatroom = (ChatroomView) findViewById(R.id.chatroom);
    
    ...
    
}
```

### Connect to a chat room

* After getting `ChatroomView` in activity, you can invoke `connectChatroom(...)` to start receiving messages, `ChatroomView` adds new messages automatically. `ChatroomView` also provides `getChatRoomManager()` to return [ChatRoomManager](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging) for learning more chat room information.

```java
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        setContentView(R.layout.activity_main);

        ChatroomView chatroom = (ChatroomView) findViewById(R.id.chatroom);

        String targetChannel = "chaRay0809"
        Identity identity = new Identity("Put your JWT");
        
        chatroom.connectChatroom(targetChannel, identity);
        
        ...

    }
```

You should inject target channel and [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity) to `connectChatroom(...)`

* targetChannel：It means users connect to this channel.
* [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity)：You should get JWT to create [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity)

### Listen events
Chatroom UI SDK provides listeners to learn chat room status. 

* `CredentialAuthorizeListener`：When credential do authorization, this listener tell success or failure.

```java
chatroom.setCredentialAuthorizeListener(new CredentialAuthorizeListener() {
    @Override
    public void onSuccess(ChatRoomManager chatRoomManager) {}
     
    @Override
    public void onFailure(CredentialFailReason credentialFailReason) {}
});
```

* `SendMessageListener`： When message send, this listener tell success or failure.

```java
chatroom.setSendMessageListener(new SendMessageListener() {
    @Override
    public void onSuccess(Void aVoid) {}

    @Override
    public void onFailure(MessagingError messagingError) {}
});
```

* `ChatroomStatusListener`：This listener tell about chat room status.

```java
chatroom.setChatroomStatusListener(new ChatroomStatusListener() {
    @Override
    public void onConnected() {}

    @Override
    public void onConnectFailed(MessagingError messagingError) {}

    @Override
    public void onError(MessagingError messagingError) {}

    @Override
    public void onDisconnected() {}

    @Override
    public void onChatWriteModeChanged(ChatMode chatMode) {}

    @Override
    public void onInputIntervalChanged(int i) {}

    @Override
    public void onMessageAdded(Message message) {}

    @Override
    public void onMessageRemoved(String s) {}

    @Override
    public void onMessageFlushed() {}

    @Override
    public void onUserJoined(User[] users) {}

    @Override
    public void onUserUpdated(User[] users) {}

    @Override
    public void onUserLeft(Integer[] integers) {}

    @Override
    public void userCount(int i, int i1) {}
});
``` 

More details about callback in listeners, please refer API document.

### Disconnect
* If you want to leave the chat room, remember to call `disconnect()` method to notify server you leaves.

```java
chatroom.disconnect();
```