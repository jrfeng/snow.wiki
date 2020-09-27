The `exo` module provides an implementation of [`MusicPlayer`](https://jrfeng.github.io/snow-doc/snow/player/media/MusicPlayer.html) based on [`ExoPlayer`](https://github.com/google/ExoPlayer): **`ExoMusicPlayer`**.

Add a dependency on the `exo` module:

```java
dependencies {
    implementation 'com.github.jrfeng.snow:exo:0.1.17'
}
```

Enable Java 8 support:

```java
android {
    ...

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}
```

**The constructor of `ExoMusicPlayer`:**

```java
public ExoMusicPlayer(@NonNull Context context, @NonNull MediaSourceFactory mediaSourceFactory, @NonNull Uri uri)
```

More details, see [**Custom PlayerService**](https://github.com/jrfeng/snow/wiki/%5BEN%5D-2.Custom-PlayerService)

**Note: The `exo` module only adds dependencies on ExoPlayer's `exoplayer-core` and `extension-okhttp` modules. If you need to use other functions of `ExoPlayer`, you need to add dependencies on the corresponding modules yourself. For details, please check the [`ExoPlayer Doc`](https://exoplayer.dev/hello-world.html).**

