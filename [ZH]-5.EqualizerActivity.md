EqualizerActivity 预览图:

![EqualizerActivity Preview](https://github.com/jrfeng/snow/blob/master/picture/screenshot-equalizer_zh.png)

添加对 `ui` 模块的依赖：

```gradle
dependencies {
    implementation 'com.github.jrfeng.snow:ui:1.0'
}
```

`ui` 模块提供了一个 `EqualizerActivity`，用于配置播放器的音频特效。

**在你的 `AndroidManifest.xml` 文件中注册 `EqualizerActivity`：**

```xml
<activity
    android:name="snow.player.ui.equalizer.EqualizerActivity"
    android:launchMode="singleTask"
    android:screenOrientation="portrait"
    android:theme="@style/EqualizerTheme" />
```

`EqualizerActivity` 提供了以下 `3` 种 `Android` 原生音频特效：

* [**`Equalizer`**](https://developer.android.google.cn/reference/android/media/audiofx/Equalizer)
* [**`BassBoost`**](https://developer.android.google.cn/reference/android/media/audiofx/BassBoost)
* [**`Virtualizer`**](https://developer.android.google.cn/reference/android/media/audiofx/Virtualizer)

要使用该音频特效，需要覆盖 `PlayerService` 的 [`onCreateAudioEffectManager()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateAudioEffectManager--) 方法，并返回一个 `AndroidAudioEffectManager` 对象。`AndroidAudioEffectManager` 类用于与  `EqualizerActivity` 配合使用，共同实现音频特效功能。

**例：**

```java
public class MyPlayerService extends PlayerService {
    ...
    @Nullable
    @Override
    protected AudioEffectManager onCreateAudioEffectManager() {
        return new AndroidAudioEffectManager();
    }
}
```

**启动 `EqualizerActivity`：**

```java
EqualizerActivity.start(context, playerServiceClazz);
```

**注意！必须使用静态方法 `EqualizerActivity.start(Context, Class<? extends PlayerService>)` 启动 `EqualizerActivity`，而不是直接使用 `Context#startActivity()`。**

---

**End**