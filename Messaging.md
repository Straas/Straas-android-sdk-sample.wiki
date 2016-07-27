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
* To get in a chat room you have gotten chatId, you can invoke connect(...) method. You have to put [Identity](https://github.com/StraaS/android-sdk-sample/wiki/Identity) in to represent the user connecting the chat room.

```java
chatRoom.connect(chatId, identity, new ResultListener<ChatRoomInfo, Error>() {
	@Override
    public void onFailure(Error error) { }

    	@Override
    public void onSuccess(ChatRoomInfo info) { }
});
```


### Get users/messages

* After getting in a chat room, you can ues getUsers(...) ,getMessages(...) or other methods to get the information required for setting up your UI.

```java
chatRoom.getUsers(200, new ResultListener<User[], Error>() {
	@Override
    public void onFailure(Error error) { }

	@Override
    public void onSuccess(User[] users) { }
});

chatRoom.getMessages(100, new ResultListener<Message[], Error>() {
	@Override
    public void onFailure(Error error) { }

	@Override
    public void onSuccess(Message[] messages) { }
});
```

### Listen events
Create a EventListener to listen events sent from server. You can use setListener(...) method to set listener to ChatRoomManager. After onConnected(...) callback is invoked, it means you are able to receive other events in this listener. For example, when onNewMessage(...) callback is invoked, you would get the newest message. For more detail about Eventlistener, you can read the API document.

```java
chatRoom.setListener(eventListener);
```

### Disconnect
* If you want to leave the chat room, remember to call disconnect(...) method to notify server you leaves.

```java
chatRoom.disconnect(new ResultListener<Void, Error>() {
	@Override
    public void onFailure(Error error) { }

	@Override
    public void onSuccess(Void result) { }
});
```

You can see API documents for more details.