## Overview
StraaS Messaging SDK provides a easy way to establish a Real-Time streaming to StraaS!

## Getting Started
This shows you how to start a streaming step by step

### Include
Add dependency on jCenter using Gradle.

X.X.X is your preferred version. For the version information, see 
[CHANGELOG](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md)
```
compile 'io.straas.android.sdk:straas-stream:X.X.X'
```

### Credential
Fill up [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable StraaS stream SDK.

### Initialization

* Create StreamManager and do initialization. This method will check if developer has passed [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential). You will get a StreamManager if initialization successes.

```java
StreamManager.initialize(new OnResultListener<StreamManager, CredentialFailReason>() {
    @Override
    public void onSuccess(StreamManager streamManager) {
        // Keep your StreamManager
    }

    @Override
    public void onFailure(CredentialFailReason error) {

    }
});
```

### Prepare

* After getting a StreamManager, you can use prepare

```java
```

### Start streaming

```java
```

### Stop streaming / destroy

* After getting in a chatroom, you can use removeMessage(...) to remove a message.

```java
chatRoom.removeMessage(message, new OnResultListener<Void, MessagingError>() {
    @Override
    public void onSuccess(Void result) {}

    @Override
    public void onFailure(MessagingError error) {}
});
```

You can see [API document](https://straas.github.io/StraaS-android-sdk-sample/) for more details.