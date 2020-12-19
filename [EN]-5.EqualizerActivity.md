EqualizerActivity Preview:

![EqualizerActivity Preview](https://github.com/jrfeng/snow/blob/master/picture/screenshot-equalizer_en.png)

Add dependency: [![](https://jitpack.io/v/jrfeng/snow.svg)](https://jitpack.io/#jrfeng/snow)

```gradle
dependencies {
    implementation 'com.github.jrfeng.snow:ui:1.0.1'
}
```

The ui module provides an **`EqualizerActivity`** and an **`AndroidAudioEffectManager`** type, which cooperate to implement audio effects.  `EqualizerActivity` is used to provide users with a UI interface for editing audio effects, and `AndroidAudioEffectManager` is used to ensure that audio effects are still valid after exiting `EqualizerActivity` and switching songs.

The `EqualizerActivity` provides the following 3 kinds of Android audio effects:

* [**`Equalizer`**](https://developer.android.com/reference/android/media/audiofx/Equalizer)
* [**`BassBoost`**](https://developer.android.com/reference/android/media/audiofx/BassBoost)
* [**`Virtualizer`**](https://developer.android.com/reference/android/media/audiofx/Virtualizer)

## Getting Start

**Step 1. Register `EqualizerActivity` on your `AndroidManifest.xml` file:**

```xml
<activity
    android:name="snow.player.ui.equalizer.EqualizerActivity"
    android:launchMode="singleTask"
    android:screenOrientation="portrait"
    android:theme="@style/EqualizerTheme" />
```

**Step 2. Override the [`onCreateAudioEffectManager()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateAudioEffectManager--) method of `PlayerService` and return an `AndroidAudioEffectManager` instance.**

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

## Start `EqualizerActivity`

**You need use the static method `EqualizerActivity.start(Context, Class<? extends PlayerService>)` to start `EqualizerActivity` instead of using `Context#startActivity()`.**

**Example:**

```java
EqualizerActivity.start(context, MyPlayerService.class);
```

---

**End**