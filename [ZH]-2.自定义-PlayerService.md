可以通过继承 [`PlayerService`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html) 并覆盖它的以下方法来自定义 `PlayerService` 的部分功能：

* [`onCreateMusicPlayer(Context, MusicItem, Uri)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateMusicPlayer-android.content.Context-snow.player.audio.MusicItem-android.net.Uri-)：自定义音乐播放器
* [`onCreateNotificationView()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateNotificationView--)：自定义通知栏控制器
* [`onCreateAudioEffectManager()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateAudioEffectManager--)：自定义音频特效引擎管理器
* [`onCreateHistoryRecorder()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateHistoryRecorder--)：自定义历史记录器
* [`isCached(MusicItem, SoundQuality)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#isCached-snow.player.media.MusicItem-snow.player.SoundQuality-)：查询具有特定 `SoundQuality` 的 `MusicItem` 是否已缓存
* [`onRetrieveMusicItemUri(MusicItem, SoundQuality)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onRetrieveMusicItemUri-snow.player.media.MusicItem-snow.player.SoundQuality-)：获取歌曲的播放链接
* [`onHeadsetHookClicked(int clickCount)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onHeadsetHookClicked-int-)：自定义耳机按钮的点击行为
* [`onCreateMediaSessionCallback()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateMediaSessionCallback--)：自定义 `MediaSessionCompat.Callback`

方法说明：

1. `onCreateMusicPlayer`：如果默认的 [`MediaMusicPlayer`](https://jrfeng.github.io/snow-doc/snow/player/audio/MediaMusicPlayer.html) 不能满足你的需求，则可以覆盖该方法并提供一个其他的 [`MusicPlayer`](https://jrfeng.github.io/snow-doc/snow/player/audio/MusicPlayer.html) 实现（例如：`ExoMusicPlayer`，参见：[使用 ExoPlayer](https://github.com/jrfeng/snow/wiki/4.%E4%BD%BF%E7%94%A8-ExoPlayer)）。

2. `onCreateNotificationView`：如果你对播放器默认的通知栏控制器不满意，则可以覆盖该方法并提供一个其他的 [`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) 实现（参见：[自定义 Notification](https://github.com/jrfeng/snow/wiki/%5BZH%5D-3.%E8%87%AA%E5%AE%9A%E4%B9%89-Notification)）。

3. `onCreateAudioEffectManager`：如果你的播放器需要支持音频特效，则可以覆盖该方法，并返回一个 [`AudioEffectManager`](https://jrfeng.github.io/snow-doc/snow/player/effect/AudioEffectManager.html) 实现，该实现用于管理和同步音频特效的配置（另请参加：[`PlayerClient#setAudioEffectConfig(Bundle)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerClient.html#setAudioEffectConfig-android.os.Bundle-)）。

4. `onCreateHistoryRecorder`：如果你需要记录播放器的播放历史，则可以覆盖该方法并返回一个 [`HistoryRecorder`](https://jrfeng.github.io/snow-doc/snow/player/HistoryRecorder.html) 实现。

5. `isCached`：该方法用于判断具有特定 [`SoundQuality`](https://jrfeng.github.io/snow-doc/snow/player/SoundQuality.html) 的 [`MusicItem`](https://jrfeng.github.io/snow-doc/snow/player/audio/MusicItem.html) 是否已缓存。如果你打算播放来自网络的音乐，并且打算支持 **“仅 Wifi 网络播放”** 功能，那么请务必覆盖该方法，因为 **“仅 Wifi 网络播放”** 功能需要使用该方法来判断歌曲是否已缓存。该方法会在异步线程中执行，因此可以在该方法中执行耗时操作，例如访问本地数据库。

6. `onRetrieveMusicItemUri`：如果你的播放器需要支持不同的音质，则可以覆盖该方法来根据不同的 [`SoundQuality`](https://jrfeng.github.io/snow-doc/snow/player/SoundQuality.html) 枚举值返回歌曲对应音质的播放链接。

7. `onHeadsetHookClicked`：该方法会在耳机按钮被点击时调用，你可以覆盖该方法来自定义耳机按钮的点击行为（线控播放）。

8. `onCreateMediaSessionCallback`：如果你需要对 `MediaSessionCompat.Callback` 进行自定义，则可以覆盖该方法。该方法的返回值类型为 [`PlayerService.MediaSessionCallback`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaSessionCallback.html)，它是 `MediaSessionCompat.Callback` 的子类型。建议在覆盖 `PlayerService.MediaSessionCallback` 的方法时使用 `super.xxx` 回调超类对应的方法，否则本项目的部分功能将无法正常使用。

**例：**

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

    // 自定义音乐播放器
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

**然后，需要在 `AndroidManifest.xml` 中将 `<service>` 标签的 `android:name` 属性替换为你自己的 `PlayerService`。**

**例：**

```xml
<service android:name=".MyCustomPlayerService">
    ...
</service>
```

**并且在创建 `PlayerClient` 时，同样需要使用你自己的 `PlayerService`。**

**例：**

```java
PlayerClient playerClient = PlayerClient.newInstance(context, MyCustomPlayerService.class/*使用你自己的 PlayerService*/);
```

## 自定义动作

### 添加自定义动作

可以使用 [`addCustomAction(String, PlayerService.CustomAction)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#addCustomAction-java.lang.String-snow.player.PlayerService.CustomAction-) 方法添加自定义动作：

```java
addCustomAction(
        String action,                             // 一个符合 Android 的 Action 命名规则的字符串，不能为 null
        PlayerService.CustomAction customAction    // action 被触发时要执行的动作，不能为 null
)
```

其中，`action` 参数是一个符合 `Android` 的 `Action` 命名规则的字符串（如 `"snow.player.debug.action.HELLO"`）；`customAction` 是在 `action` 被触发时要执行的动作（这两个参数都不能为 `null`）。

**例：**

```java
// 自定义动作的 action 字符串
public static final String ACTION_HELLO = "snow.player.debug.action.HELLO";

...

// 添加一个自定义动作
addCustomAction(ACTION_HELLO, new PlayerService.CustomAction() {
    @Override
    public void doAction(Player player, Bundle extras) {
        // ...
    }
});
```

### 触发自定义动作

共有 2 种触发自定义动作的方法：

* 第 1 种：通过 `startService()` 方法触发。这需要创建一个用来启动你的 `PlayerService` 的 `Intent` 对象，并将其 `Action` 设置为自定义动作的 `action` 字符串，然后使用这个 `Intent` 对象启动你的 `PlayerService` 即可。如果由需要携带的额外参数，直接放入 `Intent` 对象中即可。
* 第 2 种：通过调用 `MediaControllerCompat.TransportControls` 的 `sendCustomAction (String action, Bundle args)` 触发。

**例 1：**

```java
// 创建一个用来启动你的 PlayerService 的 Intent 对象
Intent intent = new Intent(context, PlayerService.class/*或者是 PlayerService 的任意一个子类*/);

// 并将其 Action 设置为自定义动作的 action 字符串
intent.setAction(ACTION_HELLO);

// 使用这个 Intent 启动 Service。这将触发 action 字符串对应的自定义动作
context.startService(intent);
```

`PlayerService` 会在 `onStartCommand` 方法中检查 `Intent` 对象的 `action`，如果是一个已注册的 `action`，则会立即执行其对应的 `PlayerService.CustomAction` 动作。

**例 2：**

```java
// 通过 PlayerClient 对象获取到一个 MediaControllerCompat.TransportControls 对象
MediaControllerCompat.TransportControls controls = playerClient.getMediaController().getTransportControls();

// 要携带的额外参数
Bundle extras = new Bundle();

// 触发自定义动作
controls.sendCustomAction(ACTION_HELLO, extras);
```

---

**End**