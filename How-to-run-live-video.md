After getting [sample code](https://github.com/StraaS/StraaS-android-sdk-sample), you should modify some parameters in `MediaCore` project, and run this project.

### Set up LIVE_VIDEO_ID
In `MediaCore` project, please modify `LIVE_VIDEO_ID` in `OperationActivity.java`, you can get video id from [StraaS CMS](https://cms.straas.io). When you create a live video from [StraaS CMS](https://cms.straas.io), the url link shows the video id.

For example, the video id of link `https://cms.straas.io/#/lives/uM5tScVP/produce` is `uM5tScVP`

Next, please put video id in LIVE_VIDEO_ID
```java
public static final String LIVE_VIDEO_ID = "uM5tScVP";
```

### Set up IDENTITY
In `MediaCore` project, please modify `IDENTITY` in `OperationActivity.java`, you can refer [User Identity](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/User-Identity) to learn how to get identity.

```java
public static final Identity IDENTITY = new Identity("Put in your JWT");
```

### Set up signingConfigs at build.gradle in MediaCore

```java
signingConfigs {
    debug {
        storeFile file("../release.keystore")
        storePassword "put your store password"
        keyAlias "put your password"
        keyPassword "put your key password"
    }
    release {
        storeFile file("../release.keystore")
        storePassword
        keyAlias
        keyPassword
    }
}
```

### Set client_id in gradle.properties
If you want to run on debug mode, please uncomment `your_debug_client_id` in `gradle.properties` at root project and fill up `your_debug_client_id`. 

For more details about client_id, please refer [SDK Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential).