## Log Location

**(Coming soon)**

You can log the location information for usage analysis by [setting the location](
https://straas.github.io/StraaS-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#COMMAND_SET_LOCATION).  
Example:
```
// Get location from the device
Location location = ....;
// Get your mediaController for StraaS player
MediaControllerCompat mediaController = ...;

// Pack location in a bundle
Bundle bundle = new Bundle();
bundle.putParcelable(StraasMediaCore.KEY_LOCATION, location);
// Set the location
mediaController.getTransportControls().sendCustomAction(StraasMediaCore.COMMAND_SET_LOCATION, bundle);
```