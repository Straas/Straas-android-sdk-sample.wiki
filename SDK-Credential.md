# Overview
StraaS Credential implements authentication of developer. Only after passing the validation, developer can start using services in StraaS SDK.

# Getting Started
This shows you how to initialize StraaS Credential module.

## Get client id
Generate key hashes of your APK and [app package name](https://developer.android.com/studio/build/application-id.html) (starting from [v0.7.0](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/CHANGELOG.md#version-070)) then contact [StraaS.io](https://straas.io/) to get a client id.

### Generate key hashes
First, prepare certificate of your own APK. You could generate certificate by yourself or use the default certificate[`debug.keystore`](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/debug.keystore) in root project. 

Read the information of certificate in [Android official guide](https://developer.android.com/studio/publish/app-signing.html)

Then, create key hashes(signature) of your certificate's private key. Please note that the key must be the same as the one that your android app is signed with. You can generate key hashes(signature) by the following command.

```bash
keytool -exportcert -alias <alias name> -keystore <keystore file> | openssl sha1 -hex
````

And then you will get a string like the following one.

(stdin)= 6d2eb151363ed0a10c53df11b7631e7b2e213b30

The string 6d2eb151363ed0a10c53df11b7631e7b2e213b30 (which does not includes "(stdin)= ") is your Android certificate key hashes(signature).

### Enable key hashes
Please contact [StraaS.io](https://straas.io/) for enabling this key hashes.

Then, you will get a `client id`.

## Set StraaS client ID
### Version `0.6.0` or later
Set `straas_client_id` key-value pair with [manifestPlaceholders](http://google.github.io/android-gradle-dsl/current/com.android.build.gradle.internal.dsl.ProductFlavor.html#com.android.build.gradle.internal.dsl.ProductFlavor:manifestPlaceholders) property:
```
manifestPlaceholders = [straas_client_id: "$your_client_id"]
```
The value `$your_client_id` could copied from [[client_id|SDK-Credential#get-client-id]]

*Note:* Because [manifestPlaceholders](http://google.github.io/android-gradle-dsl/current/com.android.build.gradle.internal.dsl.ProductFlavor.html#com.android.build.gradle.internal.dsl.ProductFlavor:manifestPlaceholders) is a Map, if you have multiple key-value pairs in your application, make sure append them like this:
```
manifestPlaceholders = [straas_client_id: "$your_client_id", keyA:"valueA", keyB:"valueB", ...]
```

### Version `0.3.0 ~ 0.5.x` 
Copy [[client_id|SDK-Credential#get-client-id]] into [`gradle.properties`](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/gradle.properties#L11) at project root:
```
your_debug_client_id=xxxxx
your_release_client_id=xxxxx
```
These value will finally be read in [resValue](http://google.github.io/android-gradle-dsl/current/com.android.build.gradle.internal.dsl.ProductFlavor.html#com.android.build.gradle.internal.dsl.ProductFlavor:resValue(java.lang.String, java.lang.String, java.lang.String)) by [`build.gralde`](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/build.gradle#L36) in sample.

If you don't want to set this value by [`gradle.properties`](https://github.com/StraaS/StraaS-android-sdk-sample/blob/master/gradle.properties#L11), you could set resValue `client_id` immediately as well.

### Before Version `0.3.0`
1. Open your `strings.xml` file. Example path: /app/src/main/res/values/strings.xml.
2. Add a new string with the name _**client_id**_ and value as your StraaS _<**client_id**>_.
3. Add a meta-data element to the application element:
```xml
<application android:label="@string/app_name" ...>
    ...
    <meta-data android:name="io.straas.sdk.ApplicationId" android:value="@string/client_id"/>
    ...
</application>
```