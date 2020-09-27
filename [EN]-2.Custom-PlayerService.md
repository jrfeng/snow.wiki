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

8. `onCreateMediaSessionCallback`: If you want to customize `MediaSessionCompat.Callback`, you can override this method. The return type of this method is [`PlayerService.MediaSessionCallback`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaSessionCallback.html), which is a subtype of `MediaSessionCompat.Callback`. You should to use `super.xxx` invoke the method of `PlayerService.MediaSessionCallback`, otherwise some functions of `PlayerService` will not working.