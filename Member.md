# Overview
This represents an end user known by Straas server.

If you want to distinguish users, you can put Straas member token in. Use two steps below to get Straas member token.
 * [Create a Straas member](https://github.com/Straas/web-document/wiki/Register-a-member-avatar-in-Straas#create-a-new-member)
 * [Create Straas member token](https://github.com/Straas/Straas-web-document/wiki/Authentication#get-a-member-token)

Then, create the object represents straas end user in SDK:

### Version 1.0.0 or later

```kotlin
val JWT = "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjEsImV4cCI6MTQ2NzM0OTMyOX0.5tVqlHFU5ZooFlgNWyNTz5ZfVLV8veDjYqBtGb3HnAI"
val member = StraasMember(JWT)
```
* If the user is a guest, use `StraasMember.GUEST`;


### Before Version 1.0.0

```java
String JWT = "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhcHBfaWQiOjEsImV4cCI6MTQ2NzM0OTMyOX0.5tVqlHFU5ZooFlgNWyNTz5ZfVLV8veDjYqBtGb3HnAI";
Identity identity = new Identity(JWT);
```
* If the user is a guest, use `Identity.GUEST`;