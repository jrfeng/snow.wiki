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

## Connect

## Control the player

## Configure player

## Observe player status

## PlayerViewModel

## Get player status

## Disconnect

## Shutdown

## Forbid seek