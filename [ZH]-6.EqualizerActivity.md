EqualizerActivity 预览图:

![EqualizerActivity Preview](https://github.com/jrfeng/snow/blob/master/picture/screenshot-equalizer_zh.png)

添加对 `ui` 模块的依赖：[![](https://jitpack.io/v/jrfeng/snow.svg)](https://jitpack.io/#jrfeng/snow)

```gradle
dependencies {
    implementation 'com.github.jrfeng.snow:ui:1.0.4'
}
```

`ui` 模块提供了一个 `EqualizerActivity` 与一个 `AndroidAudioEffectManager` 类型，两者配合实现音频特效功能。其中，`EqualizerActivity` 用于为用户提供一个编辑音频特效的 UI 界面，`AndroidAudioEffectManager` 则用于保证在退出 `EqualizerActivity` 以及切换歌曲后音频特效依然有效。

`EqualizerActivity` 提供了以下 `3` 种 `Android` 音频特效：

* [**`Equalizer`**](https://developer.android.google.cn/reference/android/media/audiofx/Equalizer)
* [**`BassBoost`**](https://developer.android.google.cn/reference/android/media/audiofx/BassBoost)
* [**`Virtualizer`**](https://developer.android.google.cn/reference/android/media/audiofx/Virtualizer)

## 开始使用

**首先，需要在你的 `AndroidManifest.xml` 文件中注册 `EqualizerActivity`：**

```xml
<activity
    android:name="snow.player.ui.equalizer.EqualizerActivity"
    android:launchMode="singleTask"
    android:screenOrientation="portrait"
    android:theme="@style/EqualizerTheme" />
```

**然后，需要覆盖 `PlayerService` 的 [`onCreateAudioEffectManager()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateAudioEffectManager--) 方法，并返回一个 `AndroidAudioEffectManager` 对象。**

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

## 启动 `EqualizerActivity`

**需要使用静态方法 `EqualizerActivity.start(Context, Class<? extends PlayerService>)` 启动 `EqualizerActivity`，而不是使用 `Context#startActivity()`。**

**例：**

```java
EqualizerActivity.start(context, MyPlayerService.class);
```

---

**End**