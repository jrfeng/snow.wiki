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