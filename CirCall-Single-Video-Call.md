# Overview
StraaS CirCall SDK provides a easy way to establish a video conferencing to StraaS CirCall service!


## Flow

The figure below shows the overall CirCall sample app usage flow: ![CirCall SDK flow](https://github.com/jasonchuang/pngs/blob/master/circall_sdk_flow.png)

1. [CircallManager.initialize](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#initialize--): call this to get a CircallManager instance.
1. [CircallManager.prepareForCameraCapture](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#prepareForCameraCapture-io.straas.android.sdk.circall.CircallConfig-io.straas.android.sdk.circall.CircallPlayerView-io.straas.android.sdk.circall.CircallPlayConfig-): prepare  local media if you have permission granted.
1. [CircallManager.connect](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#connect-io.straas.android.sdk.circall.CircallToken-): connect to a CirCall room.
1. [CircallManager.publishWithCameraCapture](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#publishWithCameraCapture-io.straas.android.sdk.circall.CircallPublishConfig-): publish your local media stream to the CirCall room.
1. [CircallManager.subscribe](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#subscribe-io.straas.android.sdk.circall.CircallStream-) & [CircallStream.setRenderer](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html#setRenderer-io.straas.android.sdk.circall.CircallPlayerView-io.straas.android.sdk.circall.CircallPlayConfig-): subscribe and setRenderer upon [onStreamAdded](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamAdded-io.straas.android.sdk.circall.CircallStream-) and [onStreamSubscribed](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamSubscribed-io.straas.android.sdk.circall.CircallStream-) respectively to view remote subscribed stream.


# Build CirCall demo app
You can use this command to build a demo app of our sample.
```shell
# ./gradlew :circallDemo:assembleDebug
```

# Getting Started
This shows you how to start step by step.  
You could read [javadoc](https://straas.github.io/StraaS-android-sdk-sample/) for more detail about the codes this page mentions below.  

## Include
Add dependency on jCenter using Gradle.

X.X.X is your preferred version, CirCall Android SDK starting from StraaS SDK version [0.10.6](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md#version-0100). For the version information, see 
[CHANGELOG](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md)
```
compile 'io.straas.android.sdk:straas-circall:X.X.X'
```

## Credential
Fulfill [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable StraaS CirCall SDK.

## Initialize  CircallManager

CircallManager is the main class to use CirCall service. You can use it to connect to a room, publish and subscribe streams, and start and stop recording for a specific stream with a specified [CirCall token](https://github.com/StraaS/StraaS-circall/wiki/CirCall-Token). To get a CircallManager, you should call [CircallManager#initialize](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#initialize--). You will get a CircallManager if task succeeds.

```java
CircallManager.initialize().addOnSuccessListener(task -> {
    // Keep your CircallManager
    mCircallManager = task.getResult();
}).addOnFailureListener(task -> {
    // Error handle
});
```


## Prepare

Before invoking [prepareForCameraCapture](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#prepareForCameraCapture-io.straas.android.sdk.circall.CircallConfig-io.straas.android.sdk.circall.CircallPlayerView-io.straas.android.sdk.circall.CircallPlayConfig-), you have to get permission of [camera](https://developer.android.com/reference/android/Manifest.permission.html#CAMERA) and [microphone](https://developer.android.com/reference/android/Manifest.permission.html#RECORD_AUDIO) for CircallManager prepare.  

Then, you can use [prepareForCameraCapture](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#prepareForCameraCapture-io.straas.android.sdk.circall.CircallConfig-io.straas.android.sdk.circall.CircallPlayerView-io.straas.android.sdk.circall.CircallPlayConfig-) to initialize local device media by the given configuration.


```java
CircallConfig config = new CircallConfig()
                .camera(CircallConfig.CAMERA_FRONT)
                .videoResolution(1280, 720)
                .build();

mCircallManager.prepareForCameraCapture(config, playerView, playConfig).addOnSuccessListener(task -> {
    // Keep your local CircallStream
    mLocalCircallStream = task.getResult();
    ...
}).addOnFailureListener(task -> {
    // Error handling
});
```
* [circallConfig](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallConfig.html) allows you to specify configuration for your local media.
* [playerView](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallPlayerView.html) is a TextureView wrapper class where you want to preview on. After `prepare` succeeds, you will get a CircallStream for getting stream ID, setRenderer, getting current video frame, etc, please refer the [CircallStream](#Circallstream) section for more details.
* [playConfig](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallPlayConfig.html) allows you to specify scaling mode for your playerview.


## Set listener
You can use [addEventListener](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#addEventListener-io.straas.android.sdk.circall.interfaces.EventListener-) to add listener about [error](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onError-java.lang.Exception-) and other room related events, see the [Events](#events) section for more details.


## Connect to a room
After [prepare](#prepare) succeeds, you will be able to connect to a room.
Then, you can interactive with other people in the same room.

* Use [connect](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#connect-io.straas.android.sdk.circall.CircallToken-) to connect to room with your [CirCall token](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallToken.html).

```
CircallToken token = new CircallToken("<token>");
mCircallManager.connect(token).addOnCompleteListener(task -> {
    if (task.isSuccessful()) {
        // Success
    } else {
        // Error handle
    }
});
```

## Publish

If you are in a room already, you can use [publishWithCameraCapture](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#publishWithCameraCapture-io.straas.android.sdk.circall.CircallPublishConfig-) to publish the local stream.  
* We use [Data Binding Library](https://developer.android.com/topic/libraries/data-binding/) for CirCall samples:

```
mCircallManager.publishWithCameraCapture(getPublishConfig()).addOnCompleteListener(task -> {
    // Update UI accordingly
    mBinding.setState(STATE_CONNECTED);
    mBinding.setShowActionButtons(true);
});
```
## Subscribe

After [publish](#publish) succeeds, it means you are publishing the local stream to the room.  
Then, everyone in the same room can [subscribe](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#subscribe-io.straas.android.sdk.circall.CircallStream-) the stream when receiving [onStreamAdded](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamAdded-io.straas.android.sdk.circall.CircallStream-):

```java
@Override
public void onStreamAdded(CircallStream stream) {
    if (mCircallManager != null && stream != null) {
        mCircallManager.subscribe(stream);
    }
}
```

## Render video

Moreover, you can add this video stream into your UI after you subscribe a stream successfully. 

### Versions `0.10.8` or later
* Use `CircallPlayerView#setCircallStream(...)` for render this video of stream on a [CircallPlayerView](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallPlayerView) after you receive [CircallStream](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html) in [onStreamSubscribed](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamSubscribed-io.straas.android.sdk.circall.CircallStream-):
```java
@Override
public void onStreamSubscribed(CircallStream stream) {
    circallPlayerView.setCircallStream(stream);
}
```
* Besides, you can set some configuration to [CircallPlayerView](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallPlayerView) such as how it renders video:
```java
circallPlayerView.setScalingMode(CircallPlayerView.ASPECT_FIT);
```

### Before version `0.10.8`
* Use [CircallStream#setRenderer](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html#setRenderer-io.straas.android.sdk.circall.CircallPlayerView-io.straas.android.sdk.circall.CircallPlayConfig-) after you receive [CircallStream](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html) in [onStreamSubscribed](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamSubscribed-io.straas.android.sdk.circall.CircallStream-):
```java
@Override
public void onStreamSubscribed(CircallStream stream) {
    stream.setRenderer(mBinding.fullscreenVideoView, new CircallPlayConfig.Builder().build());
}
```


## Disconnect / destroy CirCallManager

Call [disconnect](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#disconnect--) when you want to leave the room.  
But before you disconnect, remember to call [unsubscribe](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#unsubscribe-io.straas.android.sdk.circall.CircallStream-) for all [CircallStreams](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html) you are subscribing and [unpublish](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#unpublish--) if you are publishing.

* Unsubscribe
```java
mCircallManager.unsubscribe(mSubscribedCircallStream);
```

* Unpublish
```java
mCircallManager.unpublish();
```

* Disconnect
```java
mCircallManager.disconnect();
```

* If you don't use [CircallManager](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html) any more, call [CircallManager#destroy](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#destroy--);
```java
mCircallManager.destroy();
```

## Events

The following list shows what events you are able to receive in a room.  
You could read [Set listener](#set-listener) to know how to register events.

 * [onStreamAdded](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamAdded-io.straas.android.sdk.circall.CircallStream-): Received when other people publish a stream to the room. You could subscribe the CircallStream if you want.
 * [onStreamPublished](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamPublished-io.straas.android.sdk.circall.CircallStream-): Received when your [publishing](#publish) succeeds and and the CircallStream is ready for subscribing.
 * [onStreamSubscribed](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamSubscribed-io.straas.android.sdk.circall.CircallStream-): Received when your [subscription](#subscribe) succeeds. It means you can add this video streaming into your UI.
 * [onStreamUpdated](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamUpdated-io.straas.android.sdk.circall.CircallStream-): Received when the information of a remote stream is updated.
 * [onStreamRemoved](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onStreamRemoved-io.straas.android.sdk.circall.CircallStream-): Received when someone unpublishes a remote stream from the room. It means you can't receive this remote stream anymore.
 * [onError](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onError-java.lang.Exception-): Received when an error happens. The error could be one of NetworkException, PublishStreamException or SubscribeStreamException. Visit [CircallException](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/exception/CircallException.html) for more details.

You can refer to [EventListener docs](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html) for more details.


## CircallStream

* Local [CircallStream](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html) can be obtained by [CircallManager#prepareForCameraCapture](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#prepareForCameraCapture-io.straas.android.sdk.circall.CircallConfig-io.straas.android.sdk.circall.CircallPlayerView-io.straas.android.sdk.circall.CircallPlayConfig-). You could keep this instance for camera or microphone related operations like [toggleCamera](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html#toggleCamera--) or [toggleMic](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html#toggleMic--).

* Remote [CircallStream](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html) can be obtained from [EventListener](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html), you can keep it for operations like [setRender](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallStream.html#setRenderer-io.straas.android.sdk.circall.CircallPlayerView-io.straas.android.sdk.circall.CircallPlayConfig-) or do other handling depends on the invoked callback.


## Configs

We provide three configs for different purposes:

* [CircallConfig](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallConfig.html) allows you to specify configs for preparing local streams , it determines including front/back camera and targeting camera video size, etc.
* [CircallPlayConfig](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallPlayConfig.html) allows you to specify configs for rendering(playing) local or remote streams, it determines [how video stream scaled](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallPlayConfig.SCALING_MODE.html) on your renderer view, etc.
* [CircallPublishConfig](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallPublishConfig.html) allows you to specify configs for publishing the local streams, it determines max video and audio bitrate, etc.


## Error handling

* All async operations of StraaS Android CirCall SDK return [google gms task](https://developers.google.com/android/reference/com/google/android/gms/tasks/Task). When an error occurs, task  will be returned with an [Exception](https://developers.google.com/android/reference/com/google/android/gms/tasks/Task.html#getException()). Please check [Circall.exception](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/exception/package-summary.html) to do error handling.

* As for the [onError](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onError-java.lang.Exception-) events you receive from EventListener, you could visit [CircallException](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/exception/CircallException.html) for error handling.

## API document

You can refer to [API document](https://straas.github.io/StraaS-android-sdk-sample/) for more details.