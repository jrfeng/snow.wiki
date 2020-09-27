You can create a custom `Notification` by extends the following types:

* [`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html)
* [`PlayerService.MediaNotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html)

[`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) is an abstract class, which is the base class of the `NotificationView`. [`PlayerService.MediaNotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html) extends and implements the [`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) type, and provides a `Notification` based on the [`NotificationCompat.MediaStyle`](https://developer.android.google.cn/reference/androidx/media/app/NotificationCompat.MediaStyle?hl=en) style.

About [`NotificationCompat.MediaStyle`](https://developer.android.google.cn/reference/androidx/media/app/NotificationCompat.MediaStyle?hl=en), See [**Create a notification with media controls**](https://developer.android.com/training/notify-user/expanded#media-style)

## Extends PlayerService.MediaNotificationView

You can override the following methods of [`PlayerService.MediaNotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html) to customize it:

* [`getSmallIconId()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html#getSmallIconId--): Returns the resource ID of the custom smallIcon.
* [`getDefaultIcon()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html#getDefaultIcon--): Returns the default icon of the `Notification` (will be the default `LargeIcon` for the `Notification`).
* [`onBuildMediaStyle(NotificationCompat.MediaStyle)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html#onBuildMediaStyle-androidx.media.app.NotificationCompat.MediaStyle-): Config [`NotificationCompat.MediaStyle`](https://developer.android.google.cn/reference/androidx/media/app/NotificationCompat.MediaStyle?hl=en)
* [`onBuildNotification(NotificationCompat.Builder)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html#onBuildNotification-androidx.core.app.NotificationCompat.Builder-): Config [`NotificationCompat.Builder`](https://developer.android.google.cn/reference/androidx/core/app/NotificationCompat.Builder?hl=en)

**Example:**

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
        // This is optional
        super.onBuildMediaStyle(mediaStyle);

        // Config NotificationCompat.MediaStyle
    }

    @Override
    protected void onBuildNotification(androidx.core.app.NotificationCompat.Builder builder) {
        // This is optional
        super.onBuildNotification(builder);

        // Config NotificationCompat.Builder
    }
}
```

## Extends PlayerService.NotificationView

[`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) is an abstract class, and subclasses need to implement the following abstract methods:

* [`onCreateNotification()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#onCreateNotification--): return a [`Notification`](https://developer.android.google.cn/reference/android/app/Notification) instance, not null.
* [`getNotificationId()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#getNotificationId--): Return the id of the `Notification`.

**Example:**

```java
public class MyCustomNotificationView extends PlayerService.NotificationView {
    // ...

    @Override
    public Notification onCreateNotification() {
        // return a Notification instance, not null
    }

    @Override
    public int getNotificationId() {
        // return the id of Notification
        return 1;
    }
}
```

**Note: When using [`NotificationCompat.Builder`](https://developer.android.google.cn/reference/androidx/core/app/NotificationCompat.Builder) to create a  [`Notification`](https://developer.android.google.cn/reference/android/app/Notification) instance, its `channelId` should be set to [`PlayerService.NotificationView.CHANNEL_ID`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#CHANNEL_ID).**

**Example:**

```java
NotificationCompat.Builder builder = new NotificationCompat.Builder(getContext(), PlayerService.NotificationView.CHANNEL_ID);
```

## Add Custom Action

There are two ways to add custom actions:

* Use static method: [`MediaButtonReceiver.buildMediaButtonPendingIntent(Context context, long action)`](https://developer.android.google.cn/reference/androidx/media/session/MediaButtonReceiver#buildMediaButtonPendingIntent(android.content.Context,%20long))
* Use [`NotificationView#addCustomAction(String, PlayerService.CustomAction)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#addCustomAction-java.lang.String-snow.player.PlayerService.CustomAction-) and [`NotificationView#getCustomActionPendingIntent(String)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#getCustomActionPendingIntent-java.lang.String-)

**Example 1:**

```java
public class MyMediaNotificationView extends PlayerService.MediaNotificationView {
    ...

    @Override
    protected void onBuildNotification(androidx.core.app.NotificationCompat.Builder builder) {
        // Create PendingIntent objects
        PendingIntent skipToPrevious = MediaButtonReceiver.buildMediaButtonPendingIntent(getContext(), PlaybackStateCompat.ACTION_SKIP_TO_PREVIOUS);
        PendingIntent playPause = MediaButtonReceiver.buildMediaButtonPendingIntent(getContext(), PlaybackStateCompat.ACTION_PLAY_PAUSE);
        PendingIntent skipToNext = MediaButtonReceiver.buildMediaButtonPendingIntent(getContext(), PlaybackStateCompat.ACTION_SKIP_TO_NEXT);

        // add notification actions
        builder.addAction(R.drawable.snow_ic_skip_previous, "skip_to_previous", skipToPrevious);

        if (isPlayingState()) {
            builder.addAction(R.drawable.snow_ic_pause, "pause", playPause);
        } else {
            builder.addAction(R.drawable.snow_ic_play, "play", playPause);
        }

        builder.addAction(R.drawable.snow_ic_skip_next, "skip_to_next", skipToNext);
    }
}
```

**Example 2:**

```java
public class MyMediaNotificationView extends PlayerService.MediaNotificationView {
    private static final String ACTION_SKIP_TO_PREVIOUS = "snow.player.action.SKIP_TO_PREVIOUS";
    private static final String ACTION_PLAY_PAUSE = "snow.player.action.PLAY_PAUSE";
    private static final String ACTION_SKIP_TO_NEXT = "snow.player.action.SKIP_TO_NEXT";

    ...

    @Override
    protected void onBuildNotification(androidx.core.app.NotificationCompat.Builder builder) {
        addCustomAction(ACTION_SKIP_TO_PREVIOUS, new CustomAction() {
            @Override
            public void doAction(@NonNull Player player, @Nullable Bundle extras) {
                player.skipToPrevious();
            }
        });

        addCustomAction(ACTION_PLAY_PAUSE, new CustomAction() {
            @Override
            public void doAction(@NonNull Player player, @Nullable Bundle extras) {
                player.playPause();
            }
        };

        addCustomAction(ACTION_SKIP_TO_NEXT, new CustomAction() {
            @Override
            public void doAction(@NonNull Player player, @Nullable Bundle extras) {
                player.skipToNext();
            }
        };

        // Create PendingIntent objects
        PendingIntent skipToPrevious = getCustomActionPendingIntent(ACTION_SKIP_TO_PREVIOUS);
        PendingIntent playPause = getCustomActionPendingIntent(ACTION_PLAY_PAUSE);
        PendingIntent skipToNext = getCustomActionPendingIntent(ACTION_SKIP_TO_NEXT);

        // add notification actions
        builder.addAction(R.drawable.snow_ic_skip_previous, "skip_to_previous", skipToPrevious);

        if (isPlayingState()) {
            builder.addAction(R.drawable.snow_ic_pause, "pause", playPause);
        } else {
            builder.addAction(R.drawable.snow_ic_play, "play", playPause);
        }

        builder.addAction(R.drawable.snow_ic_skip_next, "skip_to_next", skipToNext);
    }
}
```

## Load Icon

[`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) supports Icon loading function. You can configure it or implement your own Icon loading logic.

You can call the following methods to configure Icon loading function:

* [`setIconSize(int size)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setIconSize-int-): Set the size of the Icon (default: `96dp). This will scale the Icon proportionally to save memory.
* [`setIconSize(int width, int height)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setIconSize-int-int-): Set the width and height of the Icon.
* [`setIconCornerRadius(int radius)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setIconCornerRadius-int-): Set the corner radius of Icon (default: `0`)
* [`setIconCornerRadius(int topLeft, int topRight, int bottomRight, int bottomLeft)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setIconCornerRadius-int-int-int-int-): Set the fillet radius of the 4 corners of Icon respectively.

You can override the [`onInit(Context)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#onInit-android.content.Context-) method, and configure Icon loading in this method.

### Custom Icon Load

You can override the [`reloadIcon()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#reloadIcon--) method to implement your own Icon loading logic.

**The key point of override `reloadIcon()`:**

* After the Icon is loaded successfully, you need to call the [`setIcon(Bitmap)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setIcon-android.graphics.Bitmap-) to replace the old Icon loaded last time;
* After calling the `setIcon(Bitmap)` method, a `Notification` update will be triggered, and the newly loaded Icon can be applied in this update;
* You can use the [`getIcon()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#getIcon--) to get the icon loaded last time;
* If you have some resources that need to be released, you can override the [`onRelease()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#onRelease--) method, which will be called when the Service is destroyed.

## Apply NotificationView

The custom `NotificationView` needs to be applied by inheriting [`PlayerService`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html) and overriding its [`onCreateNotificationView()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateNotificationView--) method, see [**Custom PlayerService**](https://github.com/jrfeng/snow/wiki/%5BEN%5D-2.Custom-PlayerService).

```java
public class MyCustomPlayerService extends PlayerService {
    ...
    
    @Nullable
    @Override
    public NotificationView onCreateNotificationView() {
        // Return a instance of your custom NotificationView
        return MyCustomNotificationView();
    }
}
```

## Hide Notification

If you want hide `Notification`, just override `onCreateNotificationView()` and return `null`:

```java
public class MyCustomPlayerService extends PlayerService{
    ...
    
    @Nullable
    @Override
    public NotificationView onCreateNotificationView() {
        // return null will hide Notification
        return null;
    }
}
```

---

**End**