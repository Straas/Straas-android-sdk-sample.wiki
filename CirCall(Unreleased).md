# Overview
StraaS CirCall SDK provides a easy way to establish a video conferencing to StraaS CirCall service!


# Getting Started
This shows you how to start a CirCall video calling step by step.
You could read [javadoc](https://straas.github.io/StraaS-android-sdk-sample/) for more detail about the code this page mentions below.  

## Include
Add dependency on jCenter using Gradle.

X.X.X is your preferred version. For the version information, see 
[CHANGELOG](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md)
```
compile 'io.straas.android.sdk:straas-circall:X.X.X'
```

## Permission

Before using CircallManager, you have to get permission of [camera](https://developer.android.com/reference/android/Manifest.permission.html#CAMERA) and [microphone](https://developer.android.com/reference/android/Manifest.permission.html#RECORD_AUDIO) for CircallManager.

## Credential
Fulfill [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to enable StraaS CirCall SDK.

## Initialize  CircallManager

* CircallManager is the main manager to use CirCall service. It can be used to connect to a room by provided CirCall token, publish and subscribe streams, start and stop recording of a specific stream, etc. To get a CircallManager, you should call [CircallManager.initialize(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#initialize). You will get a CircallManager if task succeeds.

```java
CircallManager.initialize(MemberIdentity.ME).addOnSuccessListener(new OnSuccessListener<CircallManager>() {
    @Override
    public void onSuccess(CircallManager CircallManager) {
        // Keep your CircallManager
    }
}).addOnFailureListener(new OnFailureListener() {
    @Override
    public void onFailure(@NonNull Exception e) {
        // handle error
    }
});
```

## Prepare

* After getting a [CircallManager](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html), you can use [prepare(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#prepare-io.straas.android.sdk.CirCall.StreamConfig-android.view.TextureView-) to put local media configuration in CircallManager and then initialize them.

```java
CircallConfig config = new CircallConfig()
                .camera(CircallConfig.CAMERA_FRONT)
                .videoResolution(1280, 720)
                .build();

mCircallManager.prepare(config, playerView, playConfig).addOnSuccessListener(task -> {
        // Keep your local CircallStream
        mLocalCircallStream = task.getResult();
        ...
}).addOnFailureListener(task -> {
        // Handle error
    }
});
```
* playerView is a TextureView wrapper class where you want to preview on. After `prepare(...)` succeeds, you will get a CircallStream to get/set camera and microphone.
* playConfig allows you to specify scaling mode for your playerview.


## Set listener
You can use [addEventListener(...)](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#addEventListener-io.straas.android.sdk.circall.interfaces.EventListener-) to add listener about [error](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/interfaces/EventListener.html#onError-java.lang.Exception-java.lang.String-) and room events, see [EventListener implementation](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CirCall/src/main/java/io/straas/android/sdk/circall/demo/camera/MainActivity.java#L321) for more details.

## Start CirCall
After [prepare](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Circall#prepare) succeeds, you will be able to start CirCall by the two steps below

* Use [connect](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#connect) to connect to room.

```
mCircallManager.connect(token).continueWithTask(task -> {
    if (!task.isSuccessful()) {
    Log.e(TAG, "join fails: " + task.getException());
    return Tasks.forException(task.getException());
}
```

* Then use [publish](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#publish) to start publishing your stream to room.

```
if (mCircallManager != null && mCircallManager.getCircallState() == CircallManager.STATE_CONNECTED) {
    mCircallManager.publish(getPublishConfig()).addOnCompleteListener(task -> {
    mBinding.setState(STATE_CONNECTED);
    mBinding.setShowActionButtons(true);
    });
}
```

After the operation succeeds, it means you are connected with StraaS CirCall room and publishing your local stream to everyone in the same room.

## Stop / destroy CirCall

* To stop CircallManager, you can call [disconnect()](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/circall/CircallManager.html#disconnect) to disconnect from CirCall room and continue to preview. 

```java
mCircallManager.disconnect().addOnCompleteListener(task -> {
    if (task.isSuccessful()) {
        // success handling
    } else {  
       // error handling
    }
});
```
* To destroy CircallManager, you can call [destroy()](https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/CirCall/CircallManager.html#destroy) to stop CirCall and previewing. 

```java
mCircallManager.destroy().addOnCompleteListener(task -> {
    // Handle result
});
```

## Multiple video conferencing

You can see [API document](https://straas.github.io/StraaS-android-sdk-sample/) for more details.