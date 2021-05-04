Because of the [sunset of JCenter](https://jfrog.com/blog/into-the-sunset-bintray-jcenter-gocenter-and-chartcenter/), we can't use JCenter as the maven repository for Straas Android SDK anymore. Therefore, SDK from `0.20.1` will be available on another maven repository.  
Developers need to add the repositories in the `build.gradle` file in the root of their project to use Straas Android SDK from version `0.20.1`:
```gradle
allprojects {
    repositories {
        google()
        jcenter()
        maven { url "https://raw.githubusercontent.com/Straas/Straas-android-sdk-releases/main" }
    }
}
```
Some libraries Straas Android uses like [ExoPlayer](https://github.com/google/ExoPlayer) are still available on JCenter. As a result, the repository `jcenter()` is still necessary. But we will migrate to the new maven repository before they are not available on JCenter.


**2021/5/4 update: version 0.19.0 is available on this repository now**