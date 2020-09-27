You can customize [`PlayerService`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html) by extends `PlayerService` and overriding the following methods:

* `onCreateMusicPlayer(Context, MusicItem, Uri)`: Custom [`MusicPlayer`](https://jrfeng.github.io/snow-doc/snow/player/audio/MusicPlayer.html)
* `onCreateNotificationView()`: Custom [`NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html)
* `onCreateAudioEffectManager()`: Custom [`AudioEffectManager`](https://jrfeng.github.io/snow-doc/snow/player/effect/AudioEffectManager.html)
* `onCreateHistoryRecorder()`: Custom [`HistoryRecorder`](https://jrfeng.github.io/snow-doc/snow/player/HistoryRecorder.html)
* `isCached(MusicItem, SoundQuality)`: Query whether the `MusicItem` with `SoundQuality` is cached
* `onRetrieveMusicItemUri(MusicItem, SoundQuality)`: Get URL of `MusicItem` with `SoundQuality`
* `onHeadsetHookClicked(int clickCount)`: Custom Headset clicked
* `onCreateMediaSessionCallback()`: Custom [`PlayerService.MediaSessionCallback`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaSessionCallback.html) (`MediaSessionCompat.Callback`)

