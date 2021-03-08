You can create a custom `Notification` by extends the following types:

* [`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html)
* [`PlayerService.MediaNotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html)

[`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) is an abstract class, which is the base class of the all `NotificationView`. [`PlayerService.MediaNotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html) extends and implements the [`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html), and provides a `Notification` based on the [`NotificationCompat.MediaStyle`](https://developer.android.google.cn/reference/androidx/media/app/NotificationCompat.MediaStyle?hl=en) style.

**Tips**: About [`NotificationCompat.MediaStyle`](https://developer.android.google.cn/reference/androidx/media/app/NotificationCompat.MediaStyle?hl=en), see android guide: [**Create a notification with media controls**](https://developer.android.com/training/notify-user/expanded#media-style)

## Extends PlayerService.MediaNotificationView

You can override the following methods of [`PlayerService.MediaNotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html) to customize it:

* [`getSmallIconId()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.MediaNotificationView.html#getSmallIconId--): Returns the resource ID of the custom smallIcon.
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
        // The following line is optional
        super.onBuildMediaStyle(mediaStyle);

        // Config NotificationCompat.MediaStyle
    }

    @Override
    protected void onBuildNotification(androidx.core.app.NotificationCompat.Builder builder) {
        // The following line is optional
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

## Add Notification Action

You can use [`buildCustomAction(String actionName, PlayerService.CustomAction customAction)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#buildCustomAction-java.lang.String-snow.player.PlayerService.CustomAction-) to create a `PendingIntent` instance, and associate it to a `Notification` action.

**Example:**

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
        // build skip to previous PendingIntent
        mSkipToPrevious = buildCustomAction(ACTION_SKIP_TO_PREVIOUS, new CustomAction() {
                @Override
                public void doAction(@NonNull Player player, @Nullable Bundle extras) {
                    player.skipToPrevious();
                }
            });

        // build play pause PendingIntent
        mPlayPause = buildCustomAction(ACTION_PLAY_PAUSE, new CustomAction() {
            @Override
            public void doAction(@NonNull Player player, @Nullable Bundle extras) {
                player.playPause();
            }
        });

        // build skip to next PendingIntent
        mSkipToNext = buildCustomAction(ACTION_SKIP_TO_NEXT, new CustomAction() {
            @Override
            public void doAction(@NonNull Player player, @Nullable Bundle extras) {
                player.skipToNext();
            }
        });
    }

    ...

    protected void onBuildNotification(NotificationCompat.Builder builder) {
        // add skipToPrevious action
        builder.addAction(R.drawable.snow_ic_skip_previous, "skip_to_previous", mSkipToPrevious);

        // add playPause action
        if (isPlayingState()) {
            builder.addAction(R.drawable.snow_ic_pause, "pause", mPlayPause);
        } else {
            builder.addAction(R.drawable.snow_ic_play, "play", mPlayPause);
        }

        // add skipToNext action
        builder.addAction(R.drawable.snow_ic_skip_next, "skip_to_next", mSkipToNext);
    }
}
```

## Load Icon

[`PlayerService.NotificationView`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html) support icon loading, and you can configure it or implement your own icon loading logic.

You can use the following methods to configure icon loading function:

* [`setIconSize(int size)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setIconSize-int-): Set the size of the icon (default: `96dp`). This will scale the icon proportionally to save memory.
* [`setIconSize(int width, int height)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setIconSize-int-int-): Set the width and height of the Icon.
* [`setDefaultIcon(Bitmap)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setDefaultIcon-android.graphics.Bitmap-): Set a default icon. The default icon will be displayed when icon loading fails.

You can override [`onInit(Context)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#onInit-android.content.Context-), and configure these parameters in this method.

### Custom Icon Loader

You can override the [`onCreateBetterIconLoader(Context context)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#onCreateBetterIconLoader-android.content.Context-) and return a [`BetterIconLoader`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.BetterIconLoader.html) instance to implement your own icon loading logic.

```java
// Create a custom icon loader
public class MyBetterIconLoader implements PlayerService.NotificationView.BetterIconLoader {
    @Override
    public void loadIcon(@NonNull MusicItem musicItem, int width, int height, @NonNull AsyncResult<Bitmap> result) {
        // ...loading icon
        // This method is executed in an asynchronous thread
        // When the icon is loaded successfully, the onSuccess(Bitmap) of the result parameter should be called to return it
        // When an error occurs during image loading, the onError(Throwable) of the result parameter should be called
    }
}

// Use custom icon loader
public class MyNotificationView extends PlayerService.MediaNotificationView {
    ...

    @NonNull
    @Override
    protected BetterIconLoader onCreateBetterIconLoader(@NonNull Context context) {
        return new MyBetterIconLoader();
    }
}
```

The default icon will be used when the icon fails to load. You can invoke the [`setDefaultIcon(Bitmap)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.NotificationView.html#setDefaultIcon-android.graphics.Bitmap-) to set the default icon.

## Apply NotificationView

The custom `NotificationView` needs to be applied by inheriting [`PlayerService`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html) and overriding its [`onCreateNotificationView()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html#onCreateNotificationView--) method.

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

More details, see [**Custom PlayerService**](https://github.com/jrfeng/snow/wiki/%5BEN%5D-2.Custom-PlayerService).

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