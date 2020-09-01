Android 音乐播放器框架，实现了常见的列表播放器功能。支持线控播放，自定义播放器（MediaPlayer, ExoPlayer），自定义通知栏控制器，自定义音频特效引擎，记录播放历史，播放器状态自动恢复。

## 项目简介

本项目共有 3 个模块：

* **`player`**：播放器核心功能
* **`exo`**：提供了一个基于 `ExoPlayer` 的 `MusicPlayer` 实现：`ExoMusicPlayer`
* **`ui`**：音乐播放 UI 器控件（尚未完成...）

## 定制播放器

可以通过以下 2 种方式来定制播放器的部分组件：

- 继承 `PlayerService.ComponentFactory`
- 继承 `PlayerService`

推荐使用第 1 种方法，耦合度更低。

### 1. 继承 PlayerService.ComponentFactory

[`PlayerService.ComponentFactory`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html) 是一个工厂类，可以通过继承并覆盖它的以下方法来自定义播放器的部分组件：

* [`createMusicPlayer(Context)`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#createMusicPlayer-android.content.Context-)：音乐播放器
* [`createNotificationView()`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#createNotificationView--)：通知栏控制器
* [`createAudioEffectManager()`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#createAudioEffectManager--)：音频特效引擎管理器
* [`createHistoryRecorder()`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#createHistoryRecorder--)：历史记录器
* [`isCached(MusicItem, SoundQuality)`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#isCached-snow.player.media.MusicItem-snow.player.SoundQuality-)：查询具有特定 `SoundQuality` 的 `MusicItem` 是否已缓存
* [`retrieveMusicItemUri(MusicItem, SoundQuality)`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#retrieveMusicItemUri-snow.player.media.MusicItem-snow.player.SoundQuality-)：获取歌曲的播放链接
* [`getCustomActions()`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#getCustomActions--)：添加自定义动作

**注意！覆盖后的方法需要使用 [`@Inject`](https://jrfeng.github.io/snow/snow/player/Inject.html) 注解进行标记否则会被忽略。**

另外，还可以覆盖 [`init(Context)`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#init-android.content.Context-) 方法来完成一些初始化工作（不需要使用 [`@Inject`](https://jrfeng.github.io/snow/snow/player/Inject.html) 注解进行标记）。

如果你打算播放来自网络的音乐，建议覆盖 [`isCached(MusicItem, SoundQuality)`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#isCached-snow.player.media.MusicItem-snow.player.SoundQuality-) 方法，该方法用于 判断具有特定 [`SoundQuality`](https://jrfeng.github.io/snow/snow/player/SoundQuality.html) 的 [`MusicItem`](https://jrfeng.github.io/snow/snow/player/media/MusicItem.html) 是否已缓存。该方法会在异步线程中执行，因此可 以在该方法中执行耗时操作，例如访问本地数据库。如果播放器仅用于播放本地音乐，则可以覆盖 [`isCached(MusicItem, SoundQuality)`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#isCached-snow.player.media.MusicItem-snow.player.SoundQuality-) 方法并直接返回 `true` 即可。

**详细步骤：**

1. 创建一个类并继承 [`PlayerService.ComponentFactory`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html) 类（该类必须提供一个无参构造方法）；
2. （可选）覆盖 [`init(Context)`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html#init-android.content.Context-) 方法以进行某些初始化操作；
3. 覆盖 [`PlayerService.ComponentFactory`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html) 的工厂方法，并使用 [`@Inject`](https://jrfeng.github.io/snow/snow/player/Inject.html) 注解进行标注；
4. 在 `AndroidManifest.xml` 文件中对你的 [`PlayerService.ComponentFactory`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html) 进行注册。

**例：**

```java
package snow.player.debug;
...

public class MyFactory extends PlayerService.ComponentFactory {
    ...

    @Override
    public void init(Context context) {
        // （可选）进行某些初始化操作
        // 如果没有任何需要执行的初始化操作，则可以不覆盖该方法
    }

    @Inject    // 使用 @Inject 注解对工厂方法进行标记，否则会被忽略
    @NonNull
    @Override
    public MusicPlayer createMusicPlayer(Context context) {
        return new ExoMusicPlayer(context, mediaSourceFactory);
    }
}
```

**在 `AndroidManifest.xml` 文件中对 [`PlayerService.ComponentFactory`](https://jrfeng.github.io/snow/snow/player/PlayerService.ComponentFactory.html) 进行注册：**

**注册方法**：在 `<service>` 标签中使用 `<meta-date>` 标签指定你的 `PlayerService.ComponentFactory` 的完整类名。其中，`<meta-date>` 标签的 `android:name` 属性的值为 `"component-factory"`，`android:value` 属性的值为你的 `PlayerService.ComponentFactory` 的完整类名。

**例：**

```xml
<service android:name="snow.player.PlayerService">
    ...
    <meta-data android:name="component-factory" android:value="@string/factory-name"/>
</service>
```

注：上例中 `android:value` 的值是 `"@string/factory-name"`，这是一个字符串资源， 该字符串资源的值是你的 `PlayerService.ComponentFactory` 的完整类名（例如：`"snow.player.debug.MyFactory"`）。

### 2. 继承 PlayerService

可以通过 [`PlayerService`](https://jrfeng.github.io/snow/snow/player/PlayerService.html) 并覆盖它的以下方法来自定义播放器的部分组件：

* [`onCreateMusicPlayer(Context)`](https://jrfeng.github.io/snow/snow/player/PlayerService.html#onCreateMusicPlayer-android.content.Context-)：音乐播放器
* [`onCreateNotificationView()`](https://jrfeng.github.io/snow/snow/player/PlayerService.html#onCreateNotificationView--)：通知栏控制器
* [`onCreateAudioEffectManager()`](https://jrfeng.github.io/snow/snow/player/PlayerService.html#onCreateAudioEffectManager--)：音频特效引擎管理器
* [`onCreateHistoryRecorder()`](https://jrfeng.github.io/snow/snow/player/PlayerService.html#onCreateHistoryRecorder--)：历史记录器
* [``]()