The `exo` module provides an implementation of [`MusicPlayer`](https://jrfeng.github.io/snow-doc/snow/player/media/MusicPlayer.html) based on [`ExoPlayer`](https://github.com/google/ExoPlayer): **`ExoMusicPlayer`**.

Add dependency: [![](https://jitpack.io/v/jrfeng/snow.svg)](https://jitpack.io/#jrfeng/snow)

> **`Note`**: `exo` module require `minSdkVersion 21`, if you need to support `API 16`， please use `exo-api16` module instead.

```java
dependencies {
    // require minSdkVersion 21
    implementation 'com.github.jrfeng.snow:exo:1.2'

    // For API 16:
    // implementation 'com.github.jrfeng.snow:exo-api16:1.2'
}
```



Enable Java 8:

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
public ExoMusicPlayer(@NonNull Context context, @NonNull Uri uri)

public ExoMusicPlayer(@NonNull Context context, @NonNull MediaItem mediaItem)

public ExoMusicPlayer(@NonNull Context context, @NonNull MediaSourceFactory mediaSourceFactory, @NonNull Uri uri)
```

**Note**: The `exo` module only adds dependencies on ExoPlayer's `exoplayer-core` and `extension-okhttp` modules. If you want to use other functions of `ExoPlayer`, you need to add dependencies on the corresponding modules yourself. For details, please check the [`ExoPlayer Doc`](https://exoplayer.dev/hello-world.html).

## Apply ExoMusicPlayer

The custom `MusicPlayer` needs to be applied by inheriting [`PlayerService`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html) and overriding its [`onCreateMusicPlayer(Context, MusicItem, Uri)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateMusicPlayer-android.content.Context-snow.player.audio.MusicItem-android.net.Uri-) method.

```java
@PersistenId("MyPlayerService")
public MyPlayerService extends PlayerService {
    ...

    @NonNull
    @Override
    protected MusicPlayer onCreateMusicPlayer(@NonNull Context context, @NonNull MusicItem musicItem, @NonNull Uri uri) {
        return new ExoMusicPlayer(context, uri);
    }
}
```

More details, see [**Custom PlayerService**](https://github.com/jrfeng/snow/wiki/%5BEN%5D-3.Custom-PlayerService).

## Common Problem

### HTTP 302 error

By default, ExoPlayer does not allow cross-protocol redirection, such as `http -> https` or `https -> http`.

If you need to enable cross-protocol redirection, you can refer to the following code:

```java
DefaultHttpDataSourceFactory httpDataSourceFactory =
                new DefaultHttpDataSourceFactory(
                        Util.getUserAgent(context, context.getPackageName()),
                        null,
                        DefaultHttpDataSource.DEFAULT_CONNECT_TIMEOUT_MILLIS,
                        DefaultHttpDataSource.DEFAULT_READ_TIMEOUT_MILLIS,
                        true/*allow cross-protocol redirection*/);

DefaultDataSourceFactory dataSourceFactory = 
                new DefaultDataSourceFactory(context, httpDataSourceFactory);
```

### HTTPS handshake failed

> The `exo` require `minSdkVersion 21`, So there’s no need to worry about this issue.

This is because below API level 20 do not enable `TLS v1.2` by default. Solution: [`https://github.com/square/okhttp/issues/2372#issuecomment-244807676`](https://github.com/square/okhttp/issues/2372#issuecomment-244807676)

Based on this solution, the `exo-api16` module provides an **`OkHttpUtil`**. Just use your `OkHttpClient.Builder` instance invoke the static method `OkHttpUtil.enableTls12OnPreLollipop(OkHttpClient.Builder builder)`.

**Example:**

```java
OkHttpClient.Builder builder = new OkHttpClient.Builder();

OkHttpUtil.enableTls12OnPreLollipop(builder);
```

---

**End**