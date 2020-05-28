# Overview
StraaS Streaming SDK provides a easy way to establish a Real-Time streaming to StraaS!

# Getting Started
This shows you how to start a streaming step by step.
You could read [javadoc](https://straas.github.io/Straas-android-sdk-sample/) for more detail about the code this page mentions below.  

## Include
Add dependency on jCenter using Gradle.

X.X.X is your preferred version. For the version information, see 
[CHANGELOG](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md)
```
compile 'io.straas.android.sdk:straas-streaming:X.X.X'
```

## Permission

Before using StreamManager, you have to get permission of [camera](https://developer.android.com/reference/android/Manifest.permission.html#CAMERA) and [microphone](https://developer.android.com/reference/android/Manifest.permission.html#RECORD_AUDIO) for StreamManager.

## Credential
Fulfill [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable StraaS Streaming SDK.

## Validate

* To get a StreamManager, you should call [StreamManager.initialize(...)](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#initialize-io.straas.android.sdk.base.identity.Identity-). This method will check if developer has passed [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential). You will get a StreamManager if validation succeeds.
* You have to put the [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity) in. Then, any methods you call from the StreamManager you get will be done by this [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity). 

```java
StreamManager.initialize(MemberIdentity.ME).addOnSuccessListener(new OnSuccessListener<StreamManager>() {
    @Override
    public void onSuccess(StreamManager streamManager) {
        //Keep your StreamManager
    }
}).addOnFailureListener(new OnFailureListener() {
    @Override
    public void onFailure(@NonNull Exception e) {
        //handle error
    }
});
```

## Prepare

* After getting a [StreamManager](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html), you can use [prepare(...)](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#prepare-io.straas.android.sdk.streaming.StreamConfig-android.view.TextureView-) to put configuration in StreamManager and initialize.

```java
StreamConfig config = new StreamConfig()
                .setCamera(StreamConfig.CAMERA_FRONT)
                .setFitAllCamera(true);
mStreamManager.prepare(config, mTextureView).addOnSuccessListener(new OnSuccessListener<CameraController>() {
    @Override
    public void onSuccess(CameraController cameraController) {
        //Keep your CameraController
    }
}).addOnFailureListener(new OnFailureListener() {
    @Override
    public void onFailure(@NonNull Exception e) {
        //Handle error
    }
});
```
* mTextureView is a TextureView where you want to preview on. After `prepare(...)` succeeds, you will get a CameraController to get/set camera and flash state.

## Set listener
You can use [addEventListener(...)](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#addEventListener-io.straas.android.sdk.streaming.interfaces.EventListener-) to add listener about [error](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/interfaces/EventListener.html#onError-java.lang.Exception-java.lang.String-) and [stream statistics update](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/interfaces/EventListener.html#onStreamStatsReportUpdate-io.straas.android.sdk.streaming.StreamStatsReport-), see [EventListener implementation](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/Streaming/src/main/java/io/straas/android/sdk/streaming/demo/camera/MainActivity.java#L321) for more details.

## Start streaming
After [prepare](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Stream#prepare) succeeds, you will be able to start streaming by the two steps below
* Use [createLiveEvent](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#createLiveEvent-io.straas.android.sdk.streaming.LiveEventConfig-) to create a live event.

```java
String title = "live event title";
String synopsis = "live event synopsis";
LiveEventConfig config = new LiveEventConfig.Builder()
        .title(title)
        .synopsis(synopsis)
        .build();
mStreamManager.createLiveEvent(config)
        .addOnSuccessListener(new OnSuccessListener<String>() {
        @Override
        public void onSuccess(String liveId) {
            // Keep live event id
        }})
```

* Then use [startStreaming](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#startStreaming-java.lang.String-) to start streaming by live event id.
```
//Live event id you got in last step
String liveId;
mStreamManager.startStreaming(liveId)
        .addOnSuccessListener(new OnSuccessListener<String>() {
    @Override
    public void onSuccess(String liveId) {
        //Change UI
    }
}).addOnFailureListener(new OnFailureListener() {
    @Override
    public void onFailure(@NonNull Exception e) {
        //Error handling
    }
});
```
After the operation succeeds, it means you are streaming to StraaS as the identity you provided previously.

## Stop streaming / destroy

* To stop streaming, you can call [stopStreaming()](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#stopStreaming--) to stop streaming and continue to preview. After this, you could set the previous live event to ENDED by [cleanLiveEvent](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#cleanLiveEvent-java.lang.String-) if you want.

```java
mStreamManager.stopStreaming().addOnCompleteListener(new OnCompleteListener<Void>() {
    @Override
    public void onComplete(@NonNull Task<Void> task) {
        if (task.isSuccessful()) {
            mStreamManager.cleanLiveEvent(mLiveId).addOnSuccessListener(new OnSuccessListener<Void>() {
                @Override
                public void onSuccess(Void aVoid) {
                    mLiveId = null;
                }
            });
        } else {
            //Error handling
        }
    }
});
```
* To destroy StreamManager, you can call [destroy()](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#destroy--) to stop streaming and previewing. 

```java
mStreamManager.destroy().addOnCompleteListener(new OnCompleteListener<Void>() {
    @Override
    public void onComplete(@NonNull Task<Void> task) {
        //Handle result
    }
});
```

## Filter

StraaS Streaming SDK provides a method for setting filter for video streaming.  
We will introduce how to set a filter below. 

* Before starting, you should study [OpenGLES](https://www.khronos.org/opengles/) first.

* You can implement [BaseImageFilter](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/BaseImageFilter.html) and override methods in it to create a filter you want. Here is an [example](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/Streaming/src/main/java/io/straas/android/sdk/streaming/demo/filter/GrayImageFilter.java).

* Use [StreamingManager.setFilter(...)](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#setFilter-io.straas.android.sdk.streaming.BaseImageFilter-) and put the BaseImageFilter in.

## Get StreamStatsReport

* To get [StreamStatsReport](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamStatsReport.html), you can call [getStreamStatsReport()](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#getStreamStatsReport--) to retrieve the current *stream statistics* such as **bitrate and fps** from StreamStatsReport. You could use [Handler](https://developer.android.com/reference/android/os/Handler.html) to update streaming statistics periodically if you want.
* Alternatively, you could use [addEventListener()](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#addEventListener-io.straas.android.sdk.streaming.interfaces.EventListener-) to subscribe _onStreamStatsReportUpdate_ event and listen to the update of stream statistics report automatically, see [Set listener](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Streaming#set-listener) for more details.

```java
private static final int EVENT_UPDATE_STREAMING_STATS = 101;

private final Handler mMainThreadHandler = new Handler(Looper.getMainLooper()) {
    public void handleMessage(Message msg) {
        switch(msg.what) {
            case EVENT_UPDATE_STREAMING_STATS:
                StreamStatsReport stats = mStreamManager.getStreamStatsReport();
                Log.d(TAG, "EVENT_UPDATE_STREAMING_STATS bitrate: " + stats.getBitrate());
                Log.d(TAG, "EVENT_UPDATE_STREAMING_STATS fps: " + stats.getFps());

                if (mStreamManager.getStreamState() != StreamManager.STATE_IDLE) {
                    mMainThreadHandler.removeMessages(EVENT_UPDATE_STREAMING_STATS);
                    mMainThreadHandler.sendEmptyMessageDelayed(EVENT_UPDATE_STREAMING_STATS, 1000);
                }
                break;
        }
    }
};
```

You can see [API document](https://straas.github.io/Straas-android-sdk-sample/) for more details.