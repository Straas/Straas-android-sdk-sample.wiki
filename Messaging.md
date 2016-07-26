## Overview
StraaS Messaging SDK provides a easy way to establish a Real-Time chat room or message board![](http://cultofthepartyparrot.com/parrots/fastparrot.gif)


## Getting Started
This shows you how to establish a chat room step by step

### Prepared
First of all, you have to initialize [Credential](https://github.com/StraaS/android-sdk-sample/wiki/Credential) module to enable messaging SDK.

### Connect to a chat room
* Create StraasChatRoom and do initialization to verify your identity in the chat room. You can get the initialization result from the listener callback.

```java
StraasChatRoom chatRoom = new StraasChatRoom();

chatroom.initialize(new ResultListener<StraasChatRoom, InitializationFailedReason>() {
	@Override
    public void onError(Error error) { }

	@Override
    public void onGetResult(StraasChatRoom chatRoom) { }
});
```
* To get in a chat room you have gotten chatId, you have to invoke connect(...) method in StraasChatRoom. You have to put [Identity](https://github.com/StraaS/android-sdk-sample/wiki/Identity) in and you can also put [EventLister](https://github.com/StraaS/android-sdk-sample/wiki/Messaging#listen-events) to enable it.

```java
chatRoom.connect(chatId, identity, eventListener, new ResultListener<Void, Error>() {
	@Override
    public void onError(Error error) {}

    	@Override
    public void onGetResult(Void void) { }
})
```


### Get users/messages

* After getting in a chat room, you can ues getUsers(...) ,getMessages(...) or other methods to get the information required for setting up your UI.

```java
chatRoom.getUsers(200, new ResultListener<User[], Error>() {
	@Override
    public void onError(Error error) {}

	@Override
    public void onGetResult(User[] users) { }
});

chatRoom.getMessages(100, new ResultListener<Message[], Error>() {
	@Override
    public void onError(Error error) {}

	@Override
    public void onGetResult(Message[] messages) { }
});
```

### Listen events
 Create a EventListener to listen events sent from server. It's required in connect(...) method introduced in [last step](https://github.com/StraaS/android-sdk-sample/wiki/Messaging#connect-a-chat-room). After onConnected(...) callback is invoked, it means you are able to receive other events in this listener. For example, when onNewMessage(...) callback is invoked, you would get the newest message. For more detail about Eventlistener, you can read the API document.

```java
EventListener eventListener = new EventListener() {
	@Override
    public void onConnected(User user) { }

	@Override
    public void onDisconnected() { }

	@Override
    public void onNewMessage(String message) { }

	@Override
    public void onMessageRemoved(String messageId) { }

	@Override
    public void onUserAdded(User user) { }

	@Override
    public void onUserRemoved(String label, Status status) { }

	@Override
    public void onUserUpdated(User user) { }

	@Override
    public void onChatRoomModeChange(ChatRoomMode newMode) { }

	@Override
    public void userCount(int memberCount, int guestCount) { }
}
```

### Disconnect
* If you want to leave the chat room, remember to call disconnect(...) method to notify server you leaves.

```java
chatRoom.disconnect(new ResultListener<Void, Error>() {
	@Override
    public void onError(Error error) {}

	@Override
    public void onGetResult(Void result) { }
});
```

You can see API documents for more details.