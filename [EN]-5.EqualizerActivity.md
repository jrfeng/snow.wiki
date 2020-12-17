EqualizerActivity Preview:

![EqualizerActivity Preview](https://github.com/jrfeng/snow/blob/master/picture/screenshot-equalizer_en.png)

Add dependency:

```gradle
dependencies {
    implementation 'com.github.jrfeng.snow:ui:1.0'
}
```

The `ui` module provides an `EqualizerActivity` to configure the audio effects of the player.

**Register `EqualizerActivity` on your `AndroidManifest.xml` file:**

```xml
<activity
        android:name="snow.player.ui.equalizer.EqualizerActivity"
        android:launchMode="singleTask"
        android:screenOrientation="portrait"
        android:theme="@style/EqualizerTheme" />
```

The `EqualizerActivity` provides the following 3 kinds of Android audio effects:

* [**`Equalizer`**](https://developer.android.com/reference/android/media/audiofx/Equalizer)
* [**`BassBoost`**](https://developer.android.com/reference/android/media/audiofx/BassBoost)
* [**`Virtualizer`**](https://developer.android.com/reference/android/media/audiofx/Virtualizer)

To use audio effects, you need to override the [`onCreateAudioEffectManager()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateAudioEffectManager--) method of `PlayerService` and return an `AndroidAudioEffectManager` instance. 

**Example:**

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

**Start `EqualizerActivity`:**

```java
EqualizerActivity.start(context, playerServiceClazz);
```

**Note! You must use the static method `EqualizerActivity.start(Context, Class<? extends PlayerService>)` to start `EqualizerActivity` instead of using `Context#startActivity()`.**

---

**End**