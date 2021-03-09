可以通过继承以下类来创建一个自定义的 Notification：

* [`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html)
* [`PlayerService.MediaNotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html)

其中，[`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) 是个抽象类，它是通知栏控制器的基类。[`PlayerService.MediaNotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html) 继承并实现了 [`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) 类，并提供了一个基于 [`NotificationCompat.MediaStyle`](https://developer.android.google.cn/reference/androidx/media/app/NotificationCompat.MediaStyle?hl=en) 样式的通知栏控制器。

**提示**：关于 [`NotificationCompat.MediaStyle`](https://developer.android.google.cn/reference/androidx/media/app/NotificationCompat.MediaStyle?hl=en) 样式，请参考 Android 官方文档：[使用媒体控件创建通知](https://developer.android.google.cn/training/notify-user/expanded?hl=zh-cn#media-style)。

## 继承 PlayerService.MediaNotificationView

可以覆盖 [`PlayerService.MediaNotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html) 的以下方法对其进行自定义：

* [`getSmallIconId()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html#getSmallIconId--)：返回自定义的 `smallIcon` 的资源 `ID`
* [`onBuildMediaStyle(NotificationCompat.MediaStyle)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html#onBuildMediaStyle-androidx.media.app.NotificationCompat.MediaStyle-)
：对 [`NotificationCompat.MediaStyle`](https://developer.android.google.cn/reference/androidx/media/app/NotificationCompat.MediaStyle?hl=en) 进行配置。
* [`onBuildNotification(NotificationCompat.Builder)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html#onBuildNotification-androidx.core.app.NotificationCompat.Builder-)：对 [`NotificationCompat.Builder`](https://developer.android.google.cn/reference/androidx/core/app/NotificationCompat.Builder?hl=en) 进行配置。

**例：**

```java
public class MyMediaNotificationView extends PlayerService.MediaNotificationView {
    ...
    
    @NonNull
    @Override
    protected Bitmap getDefaultIcon() {
        return mMyDefaultIcon;
    }

    @Override
    protected int getSmallIconId() {
        return R.drawable.my_small_icon_id;
    }

    @Override
    protected void onBuildMediaStyle(NotificationCompat.MediaStyle mediaStyle) {
        // 下面这行代码是可选的
        super.onBuildMediaStyle(mediaStyle);

        // 配置 NotificationCompat.MediaStyle
    }

    @Override
    protected void onBuildNotification(androidx.core.app.NotificationCompat.Builder builder) {
        // 下面这行代码是可选的
        super.onBuildNotification(builder);

        // 配置 NotificationCompat.Builder
    }
}
```

关于 [`NotificationCompat.MediaStyle`](https://developer.android.google.cn/reference/androidx/media/app/NotificationCompat.MediaStyle?hl=en) 的更多内容，请参考请参考 Android 官方文档：[使用媒体控件创建通知](https://developer.android.google.cn/training/notify-user/expanded?hl=zh-cn#media-style)

## 继承 PlayerService.NotificationView

[`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) 是个抽象类，子类需要实现以下抽象方法：

* [`onCreateNotification()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#onCreateNotification--)：返回一个 [`Notification`](https://developer.android.google.cn/reference/android/app/Notification) 对象，不能为 `null`。该 [`Notification`](https://developer.android.google.cn/reference/android/app/Notification) 对象会作为播放器的通知栏控制器显式在通知栏中。
* [`getNotificationId()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#getNotificationId--)：返回 `Notification` 的 `id`。

**例：**

```java
public class MyCustomNotificationView extends PlayerService.NotificationView {
    // ...

    @Override
    public Notification onCreateNotification() {
        // return a Notification instance
    }

    @Override
    public int getNotificationId() {
        return 1;
    }
}
```

**注意！使用 [`NotificationCompat.Builder`](https://developer.android.google.cn/reference/androidx/core/app/NotificationCompat.Builder) 创建 [`Notification`](https://developer.android.google.cn/reference/android/app/Notification) 对象时，其 `channelId` 应该设置为 [`PlayerService.NotificationView.CHANNEL_ID`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#CHANNEL_ID)。**

**例：**

```java
NotificationCompat.Builder builder = new NotificationCompat.Builder(getContext(), PlayerService.NotificationView.CHANNEL_ID);
```

## 添加 Notification 动作

可以使用 [`buildCustomAction(String actionName, PlayerService.CustomAction customAction)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#buildCustomAction-java.lang.String-snow.player.PlayerService.CustomAction-) 方法创建一个要与 `Notification` 动作进行关联的 `PendingIntent` 对象。

**例：**

```java
public static class MediaNotificationView extends NotificationView {
    private static final String ACTION_SKIP_TO_PREVIOUS = "SKIP_TO_PREVIOUS";
    private static final String ACTION_PLAY_PAUSE = "PLAY_PAUSE";
    private static final String ACTION_SKIP_TO_NEXT = "SKIP_TO_NEXT";

    private PendingIntent mSkipToPrevious;
    private PendingIntent mPlayPause;
    private PendingIntent mSkipToNext;

    @Override
    protected void onInit(Context context) {
        // 创建 “上一曲” PendingIntent
        mSkipToPrevious = buildCustomAction(ACTION_SKIP_TO_PREVIOUS, new CustomAction() {
                @Override
                public void doAction(@NonNull Player player, @Nullable Bundle extras) {
                    player.skipToPrevious();
                }
            });

        // 创建 “播放/暂停” PendingIntent
        mPlayPause = buildCustomAction(ACTION_PLAY_PAUSE, new CustomAction() {
            @Override
            public void doAction(@NonNull Player player, @Nullable Bundle extras) {
                player.playPause();
            }
        });

        // 创建 “下一曲” PendingIntent
        mSkipToNext = buildCustomAction(ACTION_SKIP_TO_NEXT, new CustomAction() {
            @Override
            public void doAction(@NonNull Player player, @Nullable Bundle extras) {
                player.skipToNext();
            }
        });
    }

    ...

    protected void onBuildNotification(NotificationCompat.Builder builder) {
        // 添加 “上一曲” 动作
        builder.addAction(R.drawable.snow_ic_skip_previous, "skip_to_previous", mSkipToPrevious);

        // 添加 “播放/暂停” 动作
        if (isPlayingState()) {
            builder.addAction(R.drawable.snow_ic_pause, "pause", mPlayPause);
        } else {
            builder.addAction(R.drawable.snow_ic_play, "play", mPlayPause);
        }

        // 添加 “下一曲” 动作
        builder.addAction(R.drawable.snow_ic_skip_next, "skip_to_next", mSkipToNext);
    }
}
```

## 应用自定义通知栏控制器

通过覆盖 [`PlayerService`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html) 的 [`onCreateNotificationView()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateNotificationView--) 方法来应用自定义的通知栏控制器。

**例：**

```java
@PersistenId("MyPlayerService")
public MyPlayerService extends PlayerService {
    ...
    
    @Nullable
    @Override
    protected NotificationView onCreateNotificationView() {
        return new MyCustomNotificationView();
    }
}
```

## 加载 Icon 

[`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) 实现了 Icon 加载功能。你可以对其进行配置，或者实现你自己的 Icon 加载逻辑。

可以调用以下方法配置 Icon 加载功能：

* [`setIconSize(int size)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setIconSize-int-)：设置 Icon 的大小（默认为 `96dp`）。这会对 Icon 进行等比缩放，以节约内存。
* [`setIconSize(int width, int height)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setIconSize-int-int-)：分别设置 Icon 的宽和高。
* [`setDefaultIcon(Bitmap)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setDefaultIcon-android.graphics.Bitmap-)：设置通知的默认图标，该图标会在图片加载失败时展示。

可以覆盖 [`onInit(Context)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#onInit-android.content.Context-) 方法，并在该方法中完成以上设置。

### 自定义 Icon 加载

可以覆盖 `NotificationView` 的 [`onCreateBetterIconLoader(Context context)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#onCreateBetterIconLoader-android.content.Context-) 方法并返回一个自定义的 [`BetterIconLoader`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.BetterIconLoader.html) 来自定义 Icon 加载功能。

```java
// 自定义 BetterIconLoader
public class MyBetterIconLoader implements PlayerService.NotificationView.BetterIconLoader {
    @Override
    public void loadIcon(@NonNull MusicItem musicItem, int width, int height, @NonNull AsyncResult<Bitmap> result) {
        // ...加载图片
        // 该方法会在异步线程中执行
        // 当图片加载成功时，应该调用 result 参数的 onSuccess(Bitmap) 方法返回它
        // 当图片加载过程中发生错误，应该调用 result 参数的 onError(Throwable) 方法发出错误通知
    }
}

// 使用自定义的 BetterIconLoader
public class MyNotificationView extends PlayerService.MediaNotificationView {
    ...

    @NonNull
    @Override
    protected BetterIconLoader onCreateBetterIconLoader(@NonNull Context context) {
        return new MyBetterIconLoader();
    }
}
```

图片加载失败时将使用默认图片。可以使用 [`setDefaultIcon(Bitmap)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setDefaultIcon-android.graphics.Bitmap-) 方法设置默认图片。

## 隐藏通知栏控制器

如果你不需要在通知栏中显示通知栏控制器，可以覆盖 `PlayerService` 的 `onCreateNotificationView()` 方法并返回 `null` 即可。

**例：**

```java
@PersistenId("MyPlayerService")
public class MyPlayerService extends PlayerService{
    ...
    
    @Nullable
    @Override
    public NotificationView onCreateNotificationView() {
        // 返回 null 会隐藏通知栏控制器
        return null;
    }
}
```

---

**End**