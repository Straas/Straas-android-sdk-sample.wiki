## Overview
StraaS Messaging UI SDK provides a widget to establish a chatroom ui.

[`straas-messaging-ui`](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging-UI) provides a default UI for a chatroom, you can use non-ui SDK [`straas-messaging`](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging) instead if you want to customize your chatroom view.

## Getting Started
This shows you how to establish a chatroom ui step by step.

### Include
Add dependency on jCenter using Gradle.

X.X.X is your preferred version. For the version information, see 
[CHANGELOG](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md)
```
compile 'io.straas.android.sdk:straas-messaging-ui:X.X.X'
```

### Credential
Fill up [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable `straas-messaging-ui` SDK.

### Create a chatroom UI

#### Before 0.4.0

Chatroom UI SDK provides `ChatroomView` widget to establish a chatroom ui.

* First, define `ChatroomView` widget in activity layout. (e.g.: activity_main.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <io.straas.android.sdk.messaging.ui.ChatroomView
        android:id="@+id/chatroom"
        android:background="@android:color/white"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"/>

</RelativeLayout>
```

* How to modify `ChatroomView` background color

You can modify attribute `android:background` to change `ChatroomView` background color.

```java
android:background="@android:color/white"
```

* Next, find `ChatroomView` view from activity.

```java
@Override
protected void onCreate(@Nullable Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    
    setContentView(R.layout.activity_main);

    ChatroomView chatroom = (ChatroomView) findViewById(R.id.chatroom);
    
    ...
    
}
```

#### Since 0.4.0, we divide chatroom UI into ChatroomOutputView & ChatroomInputView

ChatroomOutputView provides messages list presenting, while ChatroomInputView provides user interface related to inputing, e.g. type & send message.


```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
                android:layout_width="match_parent"
                android:layout_height="match_parent">

    <io.straas.android.sdk.messaging.ui.ChatroomOutputView
        android:id="@+id/chat_room"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_above="@android:id/inputArea"/>

    <io.straas.android.sdk.messaging.ui.ChatroomInputView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:id="@android:id/inputArea"/>

</RelativeLayout>
```

### Connect to a chatroom

#### Before v0.4.0 

* After getting `ChatroomView` in activity, you can invoke `connect(...)` to start receiving messages, `ChatroomView` adds new messages automatically. `ChatroomView` also provides `getChatRoomManager()` to return [ChatRoomManager](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging).

```java
String targetChannel = "test_chatroom"
Identity identity = new Identity("Put JWT here");
chatroom.connect(targetChannel, identity);
```

#### v0.4.0 and later 

* To activate `ChatroomInputView` from `ChatroomOutputView`, after getting `ChatroomOutputView` in activity, you can invoke `connect(...)` to start receiving messages, and `ChatroomOutputView` also provides `getChatRoomManager()` to return [ChatRoomManager](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging).
After getting the `chatroomManager`, you can call `chatroomInputView.setChatroomManager(chatroomManager)` to activate the `ChatroomInputView`.

* Besides previous `connect(...)` function to connect to a chatroom (we keep this interface for backward compatibility). **Since 0.4.0**, you can also init a `chatroomManager` (the [detail of chatroomManager](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Messaging)) then call `chatroomOutputView.setChatroomManager(chatroomManager)` & `chatroomInputView.setChatroomManager(chatroomManager)` for connecting to a chatroom.

* To enable default `Sticker Panel`, FragmentActivity is required.

```java
// Please add maven repo for showing sticker panel 
maven { url "https://raw.github.com/laenger/maven-releases/master/releases" }
```

You should inject target channel and [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity) in `connect(...)`

* targetChannel：It means users connect to this channel.
* [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity)：You should get JWT to create [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity)

### Listen events
Chatroom UI SDK provides listeners to learn chatroom status. 

* `CredentialAuthorizeListener`：When credential do authorization, this listener tell success or failure.

```java
chatroom.setCredentialAuthorizeListener(new CredentialAuthorizeListener() {
    @Override
    public void onSuccess(ChatRoomManager chatRoomManager) {}
     
    @Override
    public void onFailure(CredentialFailReason credentialFailReason) {}
});
```

* `SendMessageListener`： When message sends, this listener tells success or failure.

```java
chatroom.setSendMessageListener(new OnResultListener<Void, MessagingError>() {
    @Override
    public void onSuccess(Void aVoid) {}

    @Override
    public void onFailure(MessagingError messagingError) {}
});
```

* `EventListener`：This listener tell about chatroom status.

```java
chatroom.setEventListener(new EventListener() {
    @Override
    public void onConnected() {}

    @Override
    public void onConnectFailed(MessagingError messagingError) {}

    @Override
    public void onError(MessagingError messagingError) {}

    ...

});
``` 

More details about callback in listeners, please refer [API document](https://straas.github.io/StraaS-android-sdk-sample/).

### Disconnect
* If you want to leave the chatroom, remember to call `disconnect()` method to notify server you leaves.

```java
chatroom.disconnect();
```

## Style
* If you want to set the style of `ChatroomView`, you can create a style as the name `ChatroomTheme` to set attributes. **Remember to override all of this attributes if you create this style.**
For example:
```xml
    <style name="ChatroomTheme">
        <item name="backgroundColor">@android:color/white</item>
        <item name="msgAuthorColor">@android:color/black</item>
        <item name="msgTextColor">#8b000000</item>
        <item name="msgDividerColor">#EBEBEB</item>
        <item name="msgRelativeTimeColor">#808080</item>
        <item name="textSize">14sp</item>
        <item name="bottomBarColor">#EFEFEF</item>
        <item name="inputHintColor">#808080</item>
        <item name="sendButtonColor">?attr/colorPrimary</item>
        <item name="showAvatar">false</item>
    </style>
```
`backgroundColor` will influence the color of `background`.

`msgAuthorColor` will influence the color of `message author name`.

`msgTextColor` will influence the color of `message text`.

`msgDividerColor` will influence the color of `message divider`.

`msgRelativeTimeColor` will influence the color of `message relative time`.

`textSize` will influence the size of `message author name` and `message text`.

`bottomBarColor` will influence the color of `bottom bar`.

`inputHintColor` will influence the color of `input hint text`.

`sendButtonColor` will influence the color of `send button` and `input EditText bottom line`.

`showAvatar` will influence the visibility of the avatar. (since 0.4.0)

* For the attributes not listed above, we use mostly the system default value to configure the UI. Here are some examples: 
  * If you want to modify the input text color, you can modify `?attr/editTextColor` or `?android:attr/textColorPrimary` by adding a new theme and with pre-assigned `android:editTextColor`. You can also check [Android official reference](https://plus.google.com/+AndroidDevelopers/posts/JXHKyhsWHAH) and [our example](https://gist.github.com/ItsRay/ac43d65b1b67cdc27320a9d263274350).
