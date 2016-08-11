## Overview
StraaS Messaging SDK provides a easy way to establish a Real-Time chat room or message board![](http://cultofthepartyparrot.com/parrots/fastparrot.gif)


## Getting Started
This shows you how to establish a chat room step by step

### Prepared
First of all, you have to [fill up our SDK credential](https://github.com/StraaS/android-sdk-sample/wiki/Credential) to enable messaging SDK.

### Connect to a chat room
* Create ChatRoomManager and do initialization. This method will check if developer has passed [credential](https://github.com/StraaS/android-sdk-sample/wiki/Credential). You can get the initialization result from the listener callback.

```java
ChatRoomManager.initialize(new ResultListener<ChatRoomManager, InitializationFailedReason>() {
	@Override
    public void onFailure(InitializationFailedReason reason) { }

	@Override
    public void onSuccess(ChatRoomManager chatRoom) {
        // Keep your ChatRoomManager
    }
});
```
* To get in a chat room, you can invoke connect(...) method and put. You have to put target channel in and [Identity](https://github.com/StraaS/android-sdk-sample/wiki/Identity) in to represent the user connecting to the chat room. You have to put EventListener in it to listen events, then you will able to get the connection result(onConnected(...) or onError(...)) from it.

```java
chatRoom.connect(channel, identity, true, mEventListener);
```

### Get users/messages

* After getting in a chat room, you can ues getUsers(...) ,getMessages(...) or other methods to get the information required for setting up your UI.

```java
chatRoom.getUsers(40, new ResultListener<User[], Error>() {
	@Override
    public void onFailure(Error error) { }

	@Override
    public void onSuccess(User[] users) { }
});

chatRoom.getMessages(40, new ResultListener<Message[], Error>() {
	@Override
    public void onFailure(Error error) { }

	@Override
    public void onSuccess(Message[] messages) { }
});
```

### Listen events
Create a EventListener to listen events sent from server. You have to set listener when you connect to a chat room. After onConnected(...) callback is invoked, it means you are able to receive other events in this listener. For example, when onNewMessage(...) callback is invoked, you would get the real-time messages. For more detail about Eventlistener, you can read the API document.

```java
chatRoom.setListener(eventListener);
```

### Disconnect
* If you want to leave the chat room, remember to call disconnect(...) method to notify server you leaves.

```java
chatRoom.disconnect();
```

You can see API documents for more details.