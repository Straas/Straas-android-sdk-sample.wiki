# Overview
StraaS Streaming SDK provides `screencast` feature to stream your screen contents into StraaS!

# Getting Started
This shows you how to start a screencast streaming step by step. You should read [Streaming](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Streaming) first for the basic knowledge of StraaS Streaming SDK or [javadoc](https://straas.github.io/Straas-android-sdk-sample/) for more detail about the code this page mentions below.

## Include
Add dependency on jCenter using Gradle.

X.X.X is your preferred version, the screencast feature is bundled with StraaS Streaming SDK starting from version [0.8.0](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md#version-080) and **only support for Android Lollipop 5.0 devices above**.
```
compile 'io.straas.android.sdk:straas-streaming:X.X.X'
```

## Permission
* Before using screencast streaming, you have to get the permission of [microphone](https://developer.android.com/reference/android/Manifest.permission.html#RECORD_AUDIO), [screen capture](https://developer.android.com/reference/android/media/projection/MediaProjectionManager.html#createScreenCaptureIntent()) and [system overlay]( https://developer.android.com/reference/android/provider/Settings.html#ACTION_MANAGE_OVERLAY_PERMISSION)(only for Android M above).

* Get the permission of screen capture
```java
@TargetApi(Build.VERSION_CODES.LOLLIPOP)
public void startScreenCapture(View view) {
    startActivityForResult(mMediaProjectionManager.createScreenCaptureIntent(), REQUEST_MEDIA_PROJECTION);
}

@Override
public void onActivityResult(int requestCode, int resultCode, Intent data) {
    if (requestCode == REQUEST_MEDIA_PROJECTION && resultCode == Activity.RESULT_OK) {
        // resultCode and data are used to generate media projection
        mResultCode = resultCode;
        mResultData = data;
        ...
    }
}
```

* Get the permission of system overlay
```java
@TargetApi(Build.VERSION_CODES.M)
private void requestOverlayPermission() {
    Intent intent = new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
            Uri.parse("package:" + getPackageName()));
    startActivityForResult(intent, REQUEST_OVERLAY_PERMISSION);
}

@Override
public void onActivityResult(int requestCode, int resultCode, Intent data) {    
    } else if (requestCode == REQUEST_OVERLAY_PERMISSION && resultCode == Activity.RESULT_OK) {
        // overlay permission granted, can check with Settings.canDrawOverlays
        ...
    }
}
```

## Credential
See [Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Streaming#credential)

## Validate

* To get a [StreamManager](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html), you should call [StreamManager.initialize(...)](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#initialize-io.straas.android.sdk.base.identity.Identity-android.os.Bundle-) with identity and screencast config bundle. This method will check if developer has passed [StraaS SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) and then start our `ScreencastService` to connect to your declared class implements [`ScreencastSession`](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/screencast/ScreencastSession.html) interface.


```java
private void startScreenStreaming() {
    ...
    Bundle bundle = new Bundle();
    ...
    // bundle extras will redirect to your declared class implements ScreencastSession
    bundle.putString(EXTRA_LIVE_EVENT_TITLE, mEditTitle.getText().toString());
    bundle.putInt(EXTRA_LIVE_VIDEO_QUALITY, mVideoQuality);
    StreamManager.initialize(MemberIdentity.ME, bundle);
}
```


* You will get a StreamManager from the [`onStreamManagerInitComplete`](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/screencast/ScreencastSession.html#onStreamManagerInitComplete-com.google.android.gms.tasks.Task-) callback inside your class implements the [`ScreencastSession`](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Screencast-Streaming#screencastsession) interface if validation succeeds.


```java
@Override
public void onStreamManagerInitComplete(@NonNull Task<StreamManager> task) {
    if (!task.isSuccessful()) {
        ...
    }

    // Valid StreamManager from onStreamManagerInitComplete callback
    mStreamManager = task.getResult();
    ...
}
```

## ScreencastSession
StraaS Streaming SDK has a foreground screencast [service](https://developer.android.com/reference/android/app/Service.html), which coordinates all the overlay's interactions. Your app must implement the [`ScreencastSession`](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Screencast-Streaming#screencastsession) interface to supply [Notification](https://developer.android.com/reference/android/app/Notification.html) needed to initialize the foreground service and receive [Context](https://developer.android.com/reference/android/content/Context.html) and [StreamManager](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.htm) from callback later.
[`ScreencastSession`]((https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Screencast-Streaming#screencastsession)) is lazily initialized when the onSessionCreate is called and then ready to manage overlay UI. And the valid StreamManager inside ScreencastSession is ready when the onStreamManagerInitComplete callback is invoked and it's used to perform various streaming operations.

The figure below shows the interaction between your streaming app and screencast streaming:
![screencast architecture](https://github.com/jasonchuang/pngs/blob/master/screencast_architecture.png)

And the code below shows the override functions for ScreencastSession interfaces:
```java
class MyScreencastSession implements ScreencastSession {
    @Override
    public void onSessionCreate(Context context, SessionListener listener, Bundle bundle) {
        // context for this session and bundle for screencast stream config
    }
    @Override
    public void onStreamManagerInitComplete(@NonNull Task<StreamManager> task) {
        if (!task.isSuccessful()) {
            ...
        }

        // Valid StreamManager from onStreamManagerInitComplete callback
        mStreamManager = task.getResult();
        showOverlay();
        prepare();
    }
    @Override
    public NotificationChannel getNotificationChannel() {
        if (!Utils.isAndroidOreoOrAbove()) {
            return null;
        }

        NotificationChannel channel = new NotificationChannel(
                mContext.getString(R.string.screencast_notification_channel_id),
                mContext.getString(R.string.screencast_notification_channel_name),
                IMPORTANCE_LOW);
        channel.setDescription(mContext.getString(R.string.screencast_notification_channel_description));
        return channel;
    }
    @Override
    public Notification getNotification() {
        String title = mContext.getString(R.string.screencast_service_title);
        String subtitle = mContext.getString(R.string.screencast_service_subtitle);

        Notification.Builder builder = new Notification.Builder(mContext)
                .setSmallIcon(R.drawable.straas_icon_white_24px)
                .setContentTitle(title)
                .setContentText(subtitle)
                .setAutoCancel(true);
        if (Utils.isAndroidOreoOrAbove()) {
            builder.setChannelId(mContext.getString(R.string.screencast_notification_channel_id));
        }
        return builder.build();
    }
}
```

You **MUST declare the fully qualified name of the implemented ScreencastSession as a metadata field** in `AndroidManifest.xml` file of your streaming app.

```java
<application>
    ...
    <meta-data
        android:name="io.straas.android.sdk.streaming.SCREENCAST_SESSION_CLASS_NAME"
        android:value="io.straas.android.sdk.streaming.demo.screencast.MyScreencastSession" />
</application>
```


## Prepare

* After getting a [StreamManager](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html), you can use [prepare(...)](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/streaming/StreamManager.html#prepare-io.straas.android.sdk.streaming.ScreencastStreamConfig-) to put `ScreencastStreamConfig`  configuration in StreamManager and initialize.
* The parameters of ScreencastStreamConfig can be derived from the bundle extras in `onSessionCreate` callback.

```java
ScreencastStreamConfig config = new ScreencastStreamConfig.Builder()
        .mediaProjection(mMediaProjection)
        .videoResolution(size.getWidth(), size.getHeight())
        .densityDpi(displayMetrics.densityDpi)
        .build();
			
mStreamManager.prepare(config).addOnSuccessListener(new OnSuccessListener<Void>() {
    @Override
    public void onSuccess(Void void) {
        // Prepare succeeds, ready to use mStreamManager
    }
    }).addOnFailureListener(new OnFailureListener() {
    @Override
    public void onFailure(@NonNull Exception e) {
        //Handle error
    }
});
```

## Start streaming
* See [Start streaming](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Streaming#start-streaming)

## Stop streaming / destroy

* See [Stop streaming / destroy](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/Streaming#stop-streaming--destroy)

## Overlay UI
[`ControlOverlayLayout`](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/Streaming/src/main/java/io/straas/android/sdk/streaming/demo/screencast/ControlOverlayLayout.java) and [`CameraOverlayLayout`](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/Streaming/src/main/java/io/straas/android/sdk/streaming/demo/screencast/CameraOverlayLayout.java) provides a sample overlay UI for screencast session to interact with user and display camera preview. You can customize your overlay view inside [`ScreencastSession`](https://github.com/StraaS/StraaS-android-sdk-sample/blob/screencast2/Streaming/src/main/java/io/straas/android/sdk/streaming/demo/screencast/MyScreencastSession.java) with the [addView](https://developer.android.com/reference/android/view/ViewManager.html#addView(android.view.View,%20android.view.ViewGroup.LayoutParams)) and [removeView](https://developer.android.com/reference/android/view/ViewManager.html#removeView(android.view.View)) by WindowManager.


```java
private void showOverlay() {
    ...
    mWindowManager.addView(mControlOverlayLayout, mControlOverlayLayout.getParams());        
    mWindowManager.addView(mCameraOverlayLayout, mCameraOverlayLayout.getParams());
}

private void removeOverlay() {
    if (mControlOverlayLayout != null) {
        mWindowManager.removeView(mControlOverlayLayout);
    }
    if (mCameraOverlayLayout != null) {
        mWindowManager.removeView(mCameraOverlayLayout);
    }
    ...
}
```

[mediabrowserservice]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserServiceCompat.html>
   [mediabrowser]: <https://developer.android.com/reference/android/support/v4/media/MediaBrowserCompat.html>
[medium]: <https://medium.com/google-developers/mediabrowserservicecompat-and-the-modern-media-playback-app-7959a5196d90>