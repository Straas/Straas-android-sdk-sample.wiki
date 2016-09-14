After getting [sample code](https://github.com/StraaS/StraaS-android-sdk-sample), you should modify some parameters in `MediaCore` project, and run this project.

### Set up `LIVE_VIDEO_ID`
In `MediaCore` project, please modify `LIVE_VIDEO_ID` in `OperationActivity.java`, you can get video id from [StraaS CMS](https://cms.straas.io). When you create a live video from [StraaS CMS](https://cms.straas.io), the url link shows the video id (ex: https://cms.straas.io/#/lives/uM5tScVP/produce)

Next, please put video id in `LIVE_VIDEO_ID`
```java
public static final String LIVE_VIDEO_ID = "uM5tScVP";
```

### Set `client_id` in `gradle.properties`
You can refer [SDK-Credential](https://github.com/StraaS/StraaS-android-sdk-sample/wiki/SDK-Credential) to learn how to get client_id. If you want to run on debug mode, please uncomment `your_debug_client_id` in `gradle.properties` at root project and fill up `your_debug_client_id`. 

For more details, please refer `README.md` in [sample code](https://github.com/StraaS/StraaS-android-sdk-sample).