**Contents:**

* [**Add dependency**](#Add-dependency)
* [**Simple demo**](#Simple-demo)
* [**Connect**](#Connect)
* [**Control the player**](#Control-the-player)
* [**Configure player**](#Configure-player)
* [**Observe player status**](#Observe-player-status)
* [**PlayerViewModel**](#PlayerViewModel)
* [**Get player status**](#Get-player-status)
* [**Disconnect**](#Disconnect)
* [**Shutdown**](#Shutdown)
* [**Forbid seek**](#Forbid-seek)

## Add dependency

1. Make sure you have the jitpack repositories included in the `build.gradle` file in the root of your project.

```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

2. Add a dependency in the `build.gradle` file of your app module.

```gradle
dependencies {
    implementation 'com.github.jrfeng.snow:player:0.1.7'
}
```

3. Request permission.

```xml
<!-- for start foreground service -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />

<!-- for play in the background -->
<uses-permission android:name="android.permission.WAKE_LOCK" />

<!-- for play local music -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>

<!-- for play network music -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

**Note: Android 6.0 (API level 23) need request `android.permission.READ_EXTERNAL_STORAGE` permission at runtime.**

4. Config PlayerService.

```xml
<service android:name="snow.player.PlayerService">
    <intent-filter>
        <action android:name="android.media.browse.MediaBrowserService" />
        <action android:name="android.intent.action.MEDIA_BUTTON" />
    </intent-filter>
</service>

<receiver android:name="androidx.media.session.MediaButtonReceiver" >
    <intent-filter>
        <action android:name="android.intent.action.MEDIA_BUTTON" />
    </intent-filter>
</receiver>
```

## Simple demo

1. Connect to `PlayerService`.

```java
// create a PlayerClient instance
PlayerClient playerClient = PlayerClient.newInstance(context, PlayerService.class);

// connect to PlayerService
playerClient.connect(new PlayerClient.OnConnectCallback() {
    @Override
    public void onConnected(boolean success) {
        // DEBUG
        Log.d("App", "connect: " + success);
    }
});
```

3. Create a Playlist.

```java
private Playlist createPlaylist() {
    MusicItem song1 = new MusicItem.Builder()
            .setTitle("逍遥叹")
            .setArtist("胡歌")
            .setDuration(313520)
            .setUri("http://music.163.com/song/media/outer/url?id=4875306")
            .setIconUri("http://p1.music.126.net/4tTN8CnR7wG4E1cauIPCvQ==/109951163240682406.jpg")
            .build();

    MusicItem song2 = new MusicItem.Builder()
            .setTitle("终于明白")
            .setArtist("动力火车")
            .setDuration(267786)
            .setUri("http://music.163.com/song/media/outer/url?id=4875305")
            .build();

    MusicItem song3 = new MusicItem.Builder()
            .setTitle("千年泪")
            .setArtist("Tank")
            .setDuration(260946)
            .setUri("http://music.163.com/song/media/outer/url?id=150371")
            .setIconUri("http://p2.music.126.net/0543F-ln2Apdiopez_jbsA==/109951163244853571.jpg")
            .build();

    MusicItem song4 = new MusicItem.Builder()
            .setTitle("此生不换")
            .setArtist("青鸟飞鱼")
            .setDuration(265000)
            .setUri("http://music.163.com/song/media/outer/url?id=25638340")
            .setIconUri("http://p2.music.126.net/UyDVlWWgOn8p8U8uQ_I1xQ==/7934075907687518.jpg")
            .build();

    return new Playlist.Builder()
            .append(song1)
            .append(song2)
            .append(song3)
            .append(song4)
            .build();
}
```

4. Set playlist and start playing music.

```java
// create a Playlist instance.
Playlist playlist = createPlaylist();

// set playlist and start playing music
playerClient.setPlaylist(playlist, true);
```

## Connect

[`PlayerClient`](https://jrfeng.github.io/snow-doc/snow/player/PlayerClient.html) is the client of player，[`PlayerService`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.html) is the server of player. Before using `PlayerClient`, you need to establish a connection with `PlayerService`.

Of course, before using `PlayerClient` to connect to the `PlayerService`, you need to create a `PlayerClient` instance.You can use the static method [`PlayerClient.newInstance(Context, Class<? extends PlayerService>)`](https://jrfeng.github.io/snow-doc/snow/player/PlayerClient.html#newInstance-android.content.Context-java.lang.Class-) to create a `PlayerClient` instance.

```java
public static PlayerClient newInstance(
        Context context,                                // Context object, cannot be null
        Class<? extends PlayerService> playerService    // The Class object of the PlayerService that the PlayerClient will connect to, cannot be null
```

The first parameter is a `Context` object, which cannot be null. The second parameter is a `Class` object, which is the Class object of the `PlayerService` that the `PlayerClient` will connect to, and cannot be null either.

After creating the `PlayerClient` instance, you can call its following methods to establish a connection with `PlayerService`:

* `connect()`
* `connect(PlayerClient.OnConnectCallback callback)`

The second `connect` method can receive a parameter of type `PlayerClient.OnConnectCallback`, which is a callback interface that will be called when the connection is successful or failed. If you need to know the connection result, you can use this method.

When the `connect()` method is called, if the `PlayerService` has not been started or has been shutdown, the `PlayerService` will be started and then a connection is established with it.

**Example:**

```java
PlayerClient playerClient = PlayerClient.newInstance(this, PlayerService.class);

playerClient.connect(new PlayerClient.OnConnectCallback() {
    @Override
    public void onConnected(boolean success) {
        // DEBUG
        Log.d("DEBUG", "connect result: " + success);
    }
});
```

In addition, you can also use the [`isConnected()`](https://jrfeng.github.io/snow-doc/snow/player/PlayerClient.html#isConnected--) of `PlayerClient` to check the connection result. If the connection is successful, the method will return `true`. If there is no connection, the connection fails, or the connection is disconnected, the method will return `false`.

## Control the player

After the connection is successful, you can call the `PlayerClient` method to control the player:

* `setPlaylist(Playlist playlist)`: set up a new playlist.
* `setPlaylist(Playlist playlist, boolean play)`: set up a new playlist and decide whether to start playing from the first music of the playlist.
* `setPlaylist(Playlist playlist, int position, boolean play)`: set up a new playlist, specify the `position` of the song to be played at the same time, and decide whether to start playing from the `position` music of the playlist
* `play()`
* `pause()`
* `playPause()`
* `playPause(int position)`: play/pause the music at the `position` in the list. if the item is playing now, then will pause, otherwise will play this item.
* `stop()`
* `seekTo(int progress)`
* `skipToPrevious()`
* `skipToNext()`
* `fastForward()`
* `rewind()`
* `setNextPlay(MusicItem musicItem)`: set the next play of current play position.

**Note: Do not set up a playlist that is too large (it is recommended to be less than 1000), because it will take longer to transfer a playlist that is too large.**

For more methods, Check the [API Doc](https://jrfeng.github.io/snow-doc/snow/player/PlayerClient.html)

## Configure player

The following methods of `PlayerClient` can be called to configure the player:

* `setPlayMode(PlayMode playMode)`: set the play mode (3 modes in total: sequential, loop, shuffle).
* `setOnlyWifiNetwork(boolean onlyWifiNetwork)`: set whether to only allow music to be played on WiFi network (default value is `false`).
* `setSoundQuality(SoundQuality soundQuality)`: set the preferred sound quality of the player.
* `setAudioEffectEnabled(boolean enabled)`: set whether to enable audio special effects (such as: equalizer, the default value is false).
* `setAudioEffectConfig(android.os.Bundle config)`: modify the configuration of audio effects.

**Note: "Only Wi-Fi Network", "Sound quality" and "Audio effects" functions require developers to use [`PlayerService.ComponentFactory`](https://jrfeng.github.io/snow-doc/snow/player/PlayerService.ComponentFactory.html) to cooperate with them. For details, Check the [Custom Player Components](https://github.com/jrfeng/snow/wiki/2.%E8%87%AA%E5%AE%9A%E4%B9%89%E6%92%AD%E6%94%BE%E5%99%A8%E7%BB%84%E4%BB%B6)**

Regarding the audio effects engine, this library will provide an Android native audio effects engine implementation (not completed yet...).

## Observe player status

TODO

## PlayerViewModel

TODO

## Get player status

TODO

## Disconnect

TODO

## Shutdown

TODO

## Forbid seek

TODO