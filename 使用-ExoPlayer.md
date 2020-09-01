`exo` 模块提供了一个基于 [`ExoPlayer`](https://github.com/google/ExoPlayer) 的 [`MusicPlayer`](https://jrfeng.github.io/snow/snow/player/media/MusicPlayer.html) 实现：**`ExoMusicPlayer`**。

添加对 `exo` 模块的依赖：[![](https://jitpack.io/v/jrfeng/snow.svg)](https://jitpack.io/#jrfeng/snow)

```gradle
dependencies {
    implementation 'com.github.jrfeng.snow:exo:1.0-alpha4'
}
```

**`ExoMusicPlayer` 的构造方法：**

```java
public ExoMusicPlayer(@NonNull Context context, @NonNull MediaSourceFactory mediaSourceFactory)
```

可以看到，要创建一个 `ExoMusicPlayer` 对象，需要提供一个 `MediaSourceFactory`，这需要开发者对 [`ExoPlayer`](https://github.com/google/ExoPlayer) 有一定的了解。

**注意！`exo` 模块仅添加了对 `ExoPlayer` 的 `exoplayer-core` 模块的依赖，如您需要使用 `ExoPlayer` 的其他功能，需要自行添加对应模块的依赖，请参考 [`ExoPlayer` 官方文档](https://exoplayer.dev/hello-world.html)。**

---

**End**