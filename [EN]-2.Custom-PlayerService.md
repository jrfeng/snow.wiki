You can customize [`PlayerService`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html) by extends `PlayerService` and overriding the following methods:

* `onCreateMusicPlayer(Context, MusicItem, Uri)`: Custom [`MusicPlayer`](https://jrfeng.github.io/snow-doc/snow/player/audio/MusicPlayer.html)
* `onCreateNotificationView()`: Custom [`NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html)
* `onCreateAudioEffectManager()`: Custom [`AudioEffectManager`](https://jrfeng.github.io/snow-doc/snow/player/effect/AudioEffectManager.html)
* `onCreateHistoryRecorder()`: Custom [`HistoryRecorder`](https://jrfeng.github.io/snow-doc/snow/player/HistoryRecorder.html)
* `isCached(MusicItem, SoundQuality)`: Query whether the `MusicItem` with a specified `SoundQuality` is cached
* `onRetrieveMusicItemUri(MusicItem, SoundQuality)`: Get URL of `MusicItem` with a specified `SoundQuality`
* `onHeadsetHookClicked(int clickCount)`: Custom Headset clicked
* `onCreateMediaSessionCallback()`: Custom [`PlayerService.MediaSessionCallback`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaSessionCallback.html) (`MediaSessionCompat.Callback`)

**Methods Description:**

1. `onCreateMusicPlayer`: If the default [`MediaMusicPlayer`](https://jrfeng.github.io/snow-doc/snow/player/audio/MediaMusicPlayer.html) cannot meet your needs, you can override this method and provide an alternative [`MusicPlayer`](https://jrfeng.github.io/snow-doc/snow/player/audio/MusicPlayer.html) (for example: `ExoMusicPlayer`, see: [Using ExoPlayer](https://github.com/jrfeng/snow/wiki/%5BEN%5D-4.Use-ExoPlayer)).

2. `onCreateNotificationView`: If you are not satisfied with the player's default `Notification`, you can override this method and provide another [`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) (see: [Custom Notification](https://github.com/jrfeng/snow/wiki/%5BEN%5D-3.Custom-Notification)).

3. `onCreateAudioEffectManager`: If your player needs to support audio effects, you can override this method and return an [`AudioEffectManager`](https://jrfeng.github.io/snow-doc/snow/player/effect/AudioEffectManager.html), which is used to manage and synchronize the configuration of audio effects (see: [`PlayerClient#setAudioEffectConfig(Bundle)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerClient.html#setAudioEffectConfig-android.os.Bundle-)).

4. `onCreateHistoryRecorder`: If you need to record the playback history of the player, you can override this method and return a [`HistoryRecorder`](https://jrfeng.github.io/snow-doc/snow/player/HistoryRecorder.html).

5. `isCached`: This method is used to determine whether the `MusicItem` with a specific `SoundQuality` has been cached. If you plan to play music from the Internet and you want to support the **"Only WiFi Network"**, then you must override this method, because the **"Only WiFi Network"** requires this method to determine whether the song is cached. This method will be executed in an asynchronous thread, so you can perform time-consuming operations in this method, such as access database.

6. `onRetrieveMusicItemUri`: If your player want to support different sound quality, you can override this method to return the corresponding sound quality playback URL of the song according to different [`SoundQuality`](https://jrfeng.github.io/snow-doc/snow/player/SoundQuality.html) enumeration values.

7. `onHeadsetHookClicked`: This method will be called when the headset is clicked. You can override this method to customize the click behavior of the headset.

8. `onCreateMediaSessionCallback`: If you want to customize `MediaSessionCompat.Callback`, you can override this method. The return type of this method is [`PlayerService.MediaSessionCallback`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaSessionCallback.html), which is a subtype of `MediaSessionCompat.Callback`. You must to use `super.xxx` invoke the method of `PlayerService.MediaSessionCallback`, otherwise some functions of `PlayerService` will not working.

**Example:**

```java
public class MyCustomPlayerService extends PlayerService {
    private ProgressiveMediaSource.Factory mProgressiveMediaSourceFactory;
    private HlsMediaSource.Factory mHlsMediaSourceFactory;

    @Override
    public void onCreate() {
        super.onCreate();

        OkHttpClient.Builder builder = new OkHttpClient.Builder()
                .followRedirects(true)
                .followSslRedirects(true)
                .retryOnConnectionFailure(true)
                .connectTimeout(10, TimeUnit.SECONDS)
                .writeTimeout(20, TimeUnit.SECONDS)
                .readTimeout(20, TimeUnit.SECONDS);

        OkHttpUtil.enableTls12OnPreLollipop(builder, true);

        OkHttpDataSourceFactory httpDataSourceFactory =
                new OkHttpDataSourceFactory(builder.build(), Util.getUserAgent(this, this.getPackageName()));

        DefaultDataSourceFactory dataSourceFactory = new DefaultDataSourceFactory(
                this, httpDataSourceFactory);

        mProgressiveMediaSourceFactory = new ProgressiveMediaSource.Factory(dataSourceFactory);
        mHlsMediaSourceFactory = new HlsMediaSource.Factory(dataSourceFactory);
    }

    // Use other MusicPlayer
    @NonNull
    @Override
    protected MusicPlayer onCreateMusicPlayer(@NonNull Context context, @NonNull MusicItem musicItem, @NonNull Uri uri) {
        String path = uri.getLastPathSegment();

        if (path != null && path.endsWith(".m3u8")) {
            return new ExoMusicPlayer(context, mHlsMediaSourceFactory, uri);
        }

        return new ExoMusicPlayer(context, mProgressiveMediaSourceFactory, uri);
    }
}
```

**Then, you need to replace the `android:name` of the `<service>` with your own `PlayerService` in `AndroidManifest.xml`:**

```xml
<service android:name=".MyCustomPlayerService">
    ...
</service>
```

**And when creating `PlayerClient`, you also need to use your own `PlayerService`:**

```java
PlayerClient playerClient = PlayerClient.newInstance(context, MyCustomPlayerService.class/*Your own PlayerService*/);
```

## Custom Action

### Add custom action

You can add custom actions using the [`addCustomAction(String, PlayerService.CustomAction)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#addCustomAction-java.lang.String-snow.player.PlayerService.CustomAction-) method:

```java
addCustomAction(
        String action,                             // A string conforming to Android's Action naming rules, not null
        PlayerService.CustomAction customAction    // The task to be executed when action is triggered, not null
)
```

The `action` parameter is a string that conforms to Android's Action naming rules (such as `"snow.player.debug.action.HELLO"`); `customAction` is the task to be executed when the action is triggered (both parameters cannot be null).

```java
// the name of custom action
public static final String ACTION_HELLO = "snow.player.debug.action.HELLO";

...

// add a custom action
addCustomAction(ACTION_HELLO, new PlayerService.CustomAction() {
    @Override
    public void doAction(Player player, Bundle extras) {
        // ...
    }
});
```

### Trigger a custom action

There are two ways to trigger a custom action:

* Triggered by the `startService()`. This requires creating an `Intent` object to start your `PlayerService` and setting its Action to the action string of a custom action, and then use this `Intent` instance to start your `PlayerService`. If you need have some extras, you can put them into the `Intent` instance.
* Triggered by `MediaControllerCompat.TransportControls#sendCustomAction (String action, Bundle args)`

**Example 1:**

```java
// Create an Intent instance to start your PlayerService
Intent intent = new Intent(context, PlayerService.class/*Or any subclass of PlayerService*/);

// Set the Action of Intent to the action string of the custom action
intent.setAction(ACTION_HELLO);

// Use this Intent instance invoke startService()
context.startService(intent);
```

`PlayerService` will check the action of the Intent in the `onStartCommand`. If it is a registered custom action, its `PlayerService.CustomAction` will be execute.

**Example 2:**

```java
// Get a MediaControllerCompat.TransportControls instance by PlayerClient
MediaControllerCompat.TransportControls controls = playerClient.getMediaController().getTransportControls();

// Extras
Bundle extras = new Bundle();

// Trigger custom action 
controls.sendCustomAction(ACTION_HELLO, extras);
```

---

# End