# Overview
StraaS Credential implements authentication of developer. Only after passing the validation, developer can start using services in StraaS SDK.

# Getting Started
This shows you how to initialize StraaS Credential module.

## Create Android certificate
First, you have to create key hashes of your certificate's private key. Please note that the key must be the same as the one that your android app is signed with. You can generate key hashes by the following command.

```bash
keytool -exportcert -alias <alias name> -keystore <keystore file> | openssl sha1 -hex
````

And then you will get a string like the following one.

(stdin)= 6d2eb151363ed0a10c53df11b7631e7b2e213b30

The string 6d2eb151363ed0a10c53df11b7631e7b2e213b30 (which does not includes "(stdin)= ") is your Android certificate.

## Paste Android certificate in StraaS CMS
1. Sign in [StraaS CMS](https://github.com/StraaS/android-sdk-sample/wiki/Credential/).
2. Open StraaS CMS Dashboard
3. Paste your Android certificate in the Android certificate field.

## Add StraaS App ID
1. Open your `strings.xml` file. Example path: /app/src/main/res/values/strings.xml.
2. Add a new string with the name _**straas_app_id**_ and value as your StraaS App ID.
3. Add a meta-data element to the application element:
```xml
<application android:label="@string/app_name" ...>
    ...
    <meta-data android:name="io.straas.sdk.ApplicationId" android:value="@string/straas_app_id"/>
    ...
</application>
```

## Initialize StraaS SDK 
This action **MUST** be called before using any of the service module, the behavior of StraaS SDK functions are
undetermined if this function is not called.
```java
StraasSdk.initialize(new ResultListener<Void, Error>() {
    @Override
    public void onError(CredentialFailReason reason) {}

        @Override
    public void onGetResult(Void void) { }
});

```


