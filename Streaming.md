## Overview
StraaS Messaging SDK provides a easy way to establish a Real-Time streaming to StraaS!

## Getting Started
This shows you how to start a streaming step by step.
You could read [javadoc](https://straas.github.io/StraaS-android-sdk-sample/) for more detail about the code this page mentions below.  

### Include
Add dependency on jCenter using Gradle.

X.X.X is your preferred version. For the version information, see 
[CHANGELOG](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md)
```
compile 'io.straas.android.sdk:straas-streaming:X.X.X'
```

### Permission

* Before using StreamManager, you have to get permission of [camera](https://developer.android.com/reference/android/Manifest.permission.html#CAMERA) and [microphone](https://developer.android.com/reference/android/Manifest.permission.html#RECORD_AUDIO) for StreamManager.

### Credential
Fill up [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable StraaS stream SDK.

### Validate

* To get a StreamManager, you should call `StreamManager.validate(...)`. This method will check if developer has passed [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential). You will get a StreamManager if validation successes.

```java
StreamManager.validate(new OnResultListener<StreamManager, CredentialFailReason>() {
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

* After getting a StreamManager, you can use `prepare(...)` to put configuration in StreamManager and initialize.

```java
StreamConfig config = new StreamConfig();
config.setOutputSize(480, 480);
config.setCamera(StreamConfig.CAMERA_FRONT);
mStreamManager.prepare(config, mTextureView, new OnResultListener<CameraController, PrepareError>() {
    @Override
    public void onSuccess(CameraController result) {
        // Keep your CameraController
    }

    @Override
    public void onFailure(PrepareError error) {

    }
});
```
mTextureView is a TextureView where you want to preview on. After `prepare(...)` successes, you will get a CameraController to get/set camera and flash state.

### Set listener
You can use `addEventListener(...)` or `connect(...)` to set listener about connecting events.
```java
mStreamManager.addEventListener(mEventListener);
```
or
```java
mStreamManager.startStreaming(identity, title, synopsis, isListed, reuseEvent, mEventListener);
```

### Start streaming
After [prepare](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Stream#prepare) success, you will be able to call `startSteaming(...)` to start your stream.

```java
Identity identity = new Identity("broadcaster's member token");
String title = "live event title";
String synposis = "live event synopsis";
boolean isListed = true;
boolean reuseEvent = true;
mStreamManager.startStreaming(identity, title, synopsis, isListed, reuseEvent, mEventListener);
```
You will get the `startStreaming(...)` result by EventListener set by you. After the operation successes, it means you are streaming to StraaS as the identity you provided in this method.

### Stop streaming / destroy

* To stop streaming, you can call `stopStreaming()` to stop streaming and continue to preview.

```java
mStreamManager.stopStreaming();
```
* To destroy StreamManager, you can call `destroy()` to stop streaming and previewing. 

```java
mStreamManager.destroy();
```

### Filter

StraaS Streaming SDK provides a method for setting filter for video streaming.  
We will introduce how to set a filter below. 

* Before starting, you should study [OpenGLES](https://www.khronos.org/opengles/) first.

* You can implement BaseImageFilter and override methods in it to create a filter you want. Here is an [example](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/Streaming/src/main/java/io/straas/android/sdk/streaming/demo/filter/GrayImageFilter.java).

* Use StreamingManager.setFilter(...) and put the BaseImageFilter in.

You can see [API document](https://straas.github.io/StraaS-android-sdk-sample/) for more details.