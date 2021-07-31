# Overview

In Straas SDK 1.0.0, we add 3 SDK: `core`, `straas-media-core-kt`, and `straas-messaging-kt`

- `core` is a replacement of SDK `authentication`  
- `straas-media-core-kt` is a new version `media-core` SDK.
- `straas-messaging-kt` is a new version `messaging` SDK.

We implemented these SDKs in kotlin so developers can use many kotlin API like [StateFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/), [SharedFlow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-shared-flow/index.html), [Suspending functions](https://www.google.com/search?q=kotlin+suspend+function&rlz=1C5CHFA_enTW931TW931&oq=kotlin+suspend&aqs=chrome.1.69i57j0i512l6j69i60.2299j0j4&sourceid=chrome&ie=UTF-8), etc. to make your code cleaner.  
Besides, we change many interfaces and implement some of them in suspending function to make them more friendly.  
Now, we are going to introduce how to migrate to new version SDK.

## Core

In core, we implement how to make 