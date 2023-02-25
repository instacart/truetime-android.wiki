## Installation

We use [JitPack](https://jitpack.io) to host the library.

[![](https://jitpack.io/v/instacart/truetime-android.svg)](https://jitpack.io/#instacart/truetime-android)

Add this to your application's `build.gradle` file:

```groovy
repositories {
    maven {
        url "https://jitpack.io"
    }
}

dependencies {
    // ...
    implementation 'com.github.instacart:truetime-android:<release-version>'
}
```

## Usage


In your application class start the TrueTime sync-er like so:

```kt
// App.kt
class App : Application() {

    val trueTime = TrueTimeImpl()

    override fun onCreate() {
        super.onCreate()
        trueTime.sync()
    }
}
```
Once TrueTime gets a fix with an NTP time server, you can simply use:

```kt
(application as App).trueTime.now()
```

Btw don't do ↑, inject TrueTime into your app and then just call `trueTime.now()`