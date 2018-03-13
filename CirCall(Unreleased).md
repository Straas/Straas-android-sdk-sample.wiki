# Overview
StraaS CirCall SDK provides a easy way to establish a video conferencing to StraaS!


# Getting Started
This shows you how to start a CirCall step by step.
You could read [javadoc](https://straas.github.io/StraaS-android-sdk-sample/) for more detail about the code this page mentions below.  

## Include
Add dependency on jCenter using Gradle.

X.X.X is your preferred version. For the version information, see 
[CHANGELOG](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md)
```
compile 'io.straas.android.sdk:straas-CirCall:X.X.X'
```

## Permission

Before using CircallManager, you have to get permission of [camera](https://developer.android.com/reference/android/Manifest.permission.html#CAMERA) and [microphone](https://developer.android.com/reference/android/Manifest.permission.html#RECORD_AUDIO) for CircallManager.

## Credential
Fulfill [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable StraaS CirCall SDK.

## Validate

* To get a CircallManager, you should call [CircallManager.initialize(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#initialize-io.straas.android.sdk.base.identity.Identity-). This method will check if developer has passed [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential). You will get a CircallManager if validation succeeds.
* You have to put the [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity) in. Then, any methods you call from the CircallManager you get will be done by this [Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity). 

```java
CircallManager.initialize(MemberIdentity.ME).addOnSuccessListener(new OnSuccessListener<CircallManager>() {
    @Override
    public void onSuccess(CircallManager CircallManager) {
        //Keep your CircallManager
    }
}).addOnFailureListener(new OnFailureListener() {
    @Override
    public void onFailure(@NonNull Exception e) {
        //handle error
    }
});
```

## Prepare

* After getting a [CircallManager](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html), you can use [prepare(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#prepare-io.straas.android.sdk.CirCall.StreamConfig-android.view.TextureView-) to put configuration in CircallManager and initialize.

```java
StreamConfig config = new StreamConfig()
                .setCamera(StreamConfig.CAMERA_FRONT)
                .setFitAllCamera(true);
mCircallManager.prepare(config, mTextureView).addOnSuccessListener(new OnSuccessListener<CameraController>() {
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
You can use [addEventListener(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#addEventListener-io.straas.android.sdk.CirCall.interfaces.EventListener-) to add listener about [error](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/interfaces/EventListener.html#onError-java.lang.Exception-java.lang.String-) and [stream statistics update](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/interfaces/EventListener.html#onStreamStatsReportUpdate-io.straas.android.sdk.CirCall.StreamStatsReport-), see [EventListener implementation](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CirCall/src/main/java/io/straas/android/sdk/CirCall/demo/camera/MainActivity.java#L321) for more details.

## Start CirCall
After [prepare](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Stream#prepare) succeeds, you will be able to start CirCall by the two steps below
* Use [createLiveEvent](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#createLiveEvent-io.straas.android.sdk.CirCall.LiveEventConfig-) to create a live event.

```java
String title = "live event title";
String synopsis = "live event synopsis";
LiveEventConfig config = new LiveEventConfig.Builder()
        .title(title)
        .synopsis(synopsis)
        .build();
mCircallManager.createLiveEvent(config)
        .addOnSuccessListener(new OnSuccessListener<String>() {
        @Override
        public void onSuccess(String liveId) {
            // Keep live event id
        }})
```

* Then use [startCirCall](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#startCirCall-java.lang.String-) to start CirCall by live event id.
```
//Live event id you got in last step
String liveId;
mCircallManager.startCirCall(liveId)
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
After the operation succeeds, it means you are CirCall to StraaS as the identity you provided previously.

## Stop CirCall / destroy

* To stop CirCall, you can call [stopCirCall()](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#stopCirCall--) to stop CirCall and continue to preview. After this, you could set the previous live event to ENDED by [cleanLiveEvent](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#cleanLiveEvent-java.lang.String-) if you want.

```java
mCircallManager.stopCirCall().addOnCompleteListener(new OnCompleteListener<Void>() {
    @Override
    public void onComplete(@NonNull Task<Void> task) {
        if (task.isSuccessful()) {
            mCircallManager.cleanLiveEvent(mLiveId).addOnSuccessListener(new OnSuccessListener<Void>() {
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
* To destroy CircallManager, you can call [destroy()](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#destroy--) to stop CirCall and previewing. 

```java
mCircallManager.destroy().addOnCompleteListener(new OnCompleteListener<Void>() {
    @Override
    public void onComplete(@NonNull Task<Void> task) {
        //Handle result
    }
});
```

## Filter

StraaS CirCall SDK provides a method for setting filter for video CirCall.  
We will introduce how to set a filter below. 

* Before starting, you should study [OpenGLES](https://www.khronos.org/opengles/) first.

* You can implement [BaseImageFilter](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/BaseImageFilter.html) and override methods in it to create a filter you want. Here is an [example](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CirCall/src/main/java/io/straas/android/sdk/CirCall/demo/filter/GrayImageFilter.java).

* Use [CirCallManager.setFilter(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#setFilter-io.straas.android.sdk.CirCall.BaseImageFilter-) and put the BaseImageFilter in.

## Get StreamStatsReport

* To get [StreamStatsReport](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/StreamStatsReport.html), you can call [getStreamStatsReport()](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#getStreamStatsReport--) to retrieve the current *stream statistics* such as **bitrate and fps** from StreamStatsReport. You could use [Handler](https://developer.android.com/reference/android/os/Handler.html) to update CirCall statistics periodically if you want.
* Alternatively, you could use [addEventListener()](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#addEventListener-io.straas.android.sdk.CirCall.interfaces.EventListener-) to subscribe _onStreamStatsReportUpdate_ event and listen to the update of stream statistics report automatically, see [Set listener](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/CirCall#set-listener) for more details.

```java
private static final int EVENT_UPDATE_CirCall_STATS = 101;

private final Handler mMainThreadHandler = new Handler(Looper.getMainLooper()) {
    public void handleMessage(Message msg) {
        switch(msg.what) {
            case EVENT_UPDATE_CirCall_STATS:
                StreamStatsReport stats = mCircallManager.getStreamStatsReport();
                Log.d(TAG, "EVENT_UPDATE_CirCall_STATS bitrate: " + stats.getBitrate());
                Log.d(TAG, "EVENT_UPDATE_CirCall_STATS fps: " + stats.getFps());

                if (mCircallManager.getStreamState() != CircallManager.STATE_IDLE) {
                    mMainThreadHandler.removeMessages(EVENT_UPDATE_CirCall_STATS);
                    mMainThreadHandler.sendEmptyMessageDelayed(EVENT_UPDATE_CirCall_STATS, 1000);
                }
                break;
        }
    }
};
```

You can see [API document](https://straas.github.io/StraaS-android-sdk-sample/) for more details.￿