# Project 2: Menu, Notification and Background Music App

## Project Structure

```
MusicNotifyApp/
├── app/src/main/
│   ├── java/com/example/musicnotifyapp/
│   │   ├── MainActivity.java
│   │   └── MusicService.java
│   ├── res/
│   │   ├── layout/
│   │   │   └── activity_main.xml
│   │   ├── menu/
│   │   │   └── main_menu.xml
│   │   └── raw/
│   │       └── background_music.mp3   ← place your mp3 here
│   └── AndroidManifest.xml
```

---

## 1. AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.musicnotifyapp">

    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

    <application
        android:allowBackup="true"
        android:label="Music Notify"
        android:theme="@style/Theme.AppCompat.Light.DarkActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!-- Background music service -->
        <service
            android:name=".MusicService"
            android:foregroundServiceType="mediaPlayback"
            android:exported="false" />

    </application>
</manifest>
```

---

## 2. res/menu/main_menu.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">

    <item
        android:id="@+id/menu_start_music"
        android:title="🎵 Start Music"
        android:showAsAction="never" />

    <item
        android:id="@+id/menu_pause_music"
        android:title="⏸ Pause Music"
        android:showAsAction="never" />

    <item
        android:id="@+id/menu_stop_music"
        android:title="⏹ Stop Music"
        android:showAsAction="never" />

    <item
        android:id="@+id/menu_show_notification"
        android:title="🔔 Show Notification"
        android:showAsAction="never" />

</menu>
```

---

## 3. res/layout/activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="32dp"
    android:background="#0D0D0D">

    <!-- Pulsing music icon -->
    <TextView
        android:id="@+id/tvMusicIcon"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="🎵"
        android:textSize="80sp"
        android:layout_marginBottom="20dp" />

    <!-- App title -->
    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Background Music Player"
        android:textSize="22sp"
        android:textStyle="bold"
        android:textColor="#FF6B35"
        android:layout_marginBottom="8dp" />

    <!-- Status label -->
    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Status: Idle"
        android:textSize="16sp"
        android:textColor="#CCCCCC"
        android:layout_marginBottom="40dp" />

    <!-- Control Buttons -->
    <Button
        android:id="@+id/btnStart"
        android:layout_width="220dp"
        android:layout_height="wrap_content"
        android:text="▶  Start Music"
        android:layout_marginBottom="12dp"
        android:backgroundTint="#FF6B35"
        android:textColor="#FFFFFF" />

    <Button
        android:id="@+id/btnPause"
        android:layout_width="220dp"
        android:layout_height="wrap_content"
        android:text="⏸  Pause / Resume"
        android:layout_marginBottom="12dp"
        android:backgroundTint="#1E3A5F"
        android:textColor="#FFFFFF" />

    <Button
        android:id="@+id/btnStop"
        android:layout_width="220dp"
        android:layout_height="wrap_content"
        android:text="⏹  Stop Music"
        android:layout_marginBottom="24dp"
        android:backgroundTint="#8B0000"
        android:textColor="#FFFFFF" />

    <Button
        android:id="@+id/btnNotify"
        android:layout_width="220dp"
        android:layout_height="wrap_content"
        android:text="🔔  Show Notification"
        android:backgroundTint="#4A235A"
        android:textColor="#FFFFFF" />

</LinearLayout>
```

---

## 4. MusicService.java

```java
package com.example.musicnotifyapp;

import android.app.Notification;
import android.app.NotificationChannel;
import android.app.NotificationManager;
import android.app.PendingIntent;
import android.app.Service;
import android.content.Intent;
import android.media.MediaPlayer;
import android.os.Build;
import android.os.IBinder;
import androidx.annotation.Nullable;
import androidx.core.app.NotificationCompat;

public class MusicService extends Service {

    // ── Intent Actions ──────────────────────────────────────────────────────
    public static final String ACTION_PLAY   = "ACTION_PLAY";
    public static final String ACTION_PAUSE  = "ACTION_PAUSE";
    public static final String ACTION_STOP   = "ACTION_STOP";

    // ── Notification channel ────────────────────────────────────────────────
    public static final String CHANNEL_ID   = "music_channel";
    public static final int    NOTIF_ID     = 1;

    private MediaPlayer mediaPlayer;
    private boolean     isPaused = false;

    // ── Service lifecycle ───────────────────────────────────────────────────
    @Override
    public void onCreate() {
        super.onCreate();
        createNotificationChannel();
        mediaPlayer = MediaPlayer.create(this, R.raw.background_music);
        mediaPlayer.setLooping(true);  // loop background music
    }

    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        if (intent == null) return START_NOT_STICKY;

        String action = intent.getAction();
        if (action == null) return START_NOT_STICKY;

        switch (action) {
            case ACTION_PLAY:
                playMusic();
                break;
            case ACTION_PAUSE:
                pauseOrResumeMusic();
                break;
            case ACTION_STOP:
                stopMusic();
                break;
        }
        return START_STICKY;
    }

    // ── Music Controls ──────────────────────────────────────────────────────
    private void playMusic() {
        if (mediaPlayer != null && !mediaPlayer.isPlaying()) {
            mediaPlayer.start();
            isPaused = false;
            startForeground(NOTIF_ID, buildNotification("🎵 Music is playing"));
        }
    }

    private void pauseOrResumeMusic() {
        if (mediaPlayer == null) return;

        if (mediaPlayer.isPlaying()) {
            mediaPlayer.pause();
            isPaused = true;
            updateNotification("⏸ Music paused");
        } else if (isPaused) {
            mediaPlayer.start();
            isPaused = false;
            updateNotification("🎵 Music resumed");
        }
    }

    private void stopMusic() {
        if (mediaPlayer != null) {
            mediaPlayer.stop();
            try { mediaPlayer.prepare(); } catch (Exception ignored) {}
        }
        stopForeground(true);
        stopSelf();
    }

    // ── Notification Helpers ────────────────────────────────────────────────
    private void createNotificationChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            NotificationChannel channel = new NotificationChannel(
                    CHANNEL_ID,
                    "Music Playback",
                    NotificationManager.IMPORTANCE_LOW);
            channel.setDescription("Background music playback");
            NotificationManager manager = getSystemService(NotificationManager.class);
            if (manager != null) manager.createNotificationChannel(channel);
        }
    }

    private Notification buildNotification(String text) {
        Intent stopIntent = new Intent(this, MusicService.class);
        stopIntent.setAction(ACTION_STOP);
        PendingIntent stopPI = PendingIntent.getService(this, 0, stopIntent,
                PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);

        return new NotificationCompat.Builder(this, CHANNEL_ID)
                .setContentTitle("Music Notify App")
                .setContentText(text)
                .setSmallIcon(android.R.drawable.ic_media_play)
                .addAction(android.R.drawable.ic_delete, "Stop", stopPI)
                .setPriority(NotificationCompat.PRIORITY_LOW)
                .build();
    }

    private void updateNotification(String text) {
        NotificationManager manager =
                (NotificationManager) getSystemService(NOTIFICATION_SERVICE);
        if (manager != null)
            manager.notify(NOTIF_ID, buildNotification(text));
    }

    @Override
    public void onDestroy() {
        if (mediaPlayer != null) {
            mediaPlayer.release();
            mediaPlayer = null;
        }
        super.onDestroy();
    }

    @Nullable
    @Override
    public IBinder onBind(Intent intent) { return null; }
}
```

---

## 5. MainActivity.java

```java
package com.example.musicnotifyapp;

import android.app.NotificationChannel;
import android.app.NotificationManager;
import android.app.PendingIntent;
import android.content.Intent;
import android.os.Build;
import android.os.Bundle;
import android.view.Menu;
import android.view.MenuItem;
import android.widget.Button;
import android.widget.TextView;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.NotificationCompat;
import androidx.core.app.NotificationManagerCompat;

public class MainActivity extends AppCompatActivity {

    private static final String CHANNEL_ALERT = "alert_channel";
    private static final int    ALERT_NOTIF   = 42;

    private TextView tvStatus;
    private String   currentState = "Idle";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvStatus = findViewById(R.id.tvStatus);
        createAlertChannel();

        Button btnStart  = findViewById(R.id.btnStart);
        Button btnPause  = findViewById(R.id.btnPause);
        Button btnStop   = findViewById(R.id.btnStop);
        Button btnNotify = findViewById(R.id.btnNotify);

        btnStart.setOnClickListener(v  -> startMusic());
        btnPause.setOnClickListener(v  -> pauseMusic());
        btnStop.setOnClickListener(v   -> stopMusic());
        btnNotify.setOnClickListener(v -> showCustomNotification());
    }

    // ── Options Menu ─────────────────────────────────────────────────────────
    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.main_menu, menu);
        return true;
    }

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        int id = item.getItemId();
        if      (id == R.id.menu_start_music)        startMusic();
        else if (id == R.id.menu_pause_music)        pauseMusic();
        else if (id == R.id.menu_stop_music)         stopMusic();
        else if (id == R.id.menu_show_notification)  showCustomNotification();
        else return super.onOptionsItemSelected(item);
        return true;
    }

    // ── Music Control Helpers ────────────────────────────────────────────────
    private void startMusic() {
        sendServiceAction(MusicService.ACTION_PLAY);
        updateStatus("▶ Playing");
        showAlertNotification("🎵 Music Started", "Background music is now playing.");
    }

    private void pauseMusic() {
        sendServiceAction(MusicService.ACTION_PAUSE);
        if (currentState.equals("▶ Playing")) {
            updateStatus("⏸ Paused");
        } else {
            updateStatus("▶ Resumed");
        }
    }

    private void stopMusic() {
        sendServiceAction(MusicService.ACTION_STOP);
        updateStatus("⏹ Stopped");
        showAlertNotification("⏹ Music Stopped", "Background music has been stopped.");
    }

    private void sendServiceAction(String action) {
        Intent intent = new Intent(this, MusicService.class);
        intent.setAction(action);
        startService(intent);
    }

    private void updateStatus(String state) {
        currentState = state;
        tvStatus.setText("Status: " + state);
    }

    // ── Custom Notification ──────────────────────────────────────────────────
    private void showCustomNotification() {
        Intent openAppIntent = new Intent(this, MainActivity.class);
        PendingIntent pi = PendingIntent.getActivity(this, 0, openAppIntent,
                PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);

        NotificationCompat.Builder builder = new NotificationCompat.Builder(this, CHANNEL_ALERT)
                .setSmallIcon(android.R.drawable.ic_dialog_info)
                .setContentTitle("Music Notify App")
                .setContentText("Tap to return to the app. State: " + currentState)
                .setPriority(NotificationCompat.PRIORITY_DEFAULT)
                .setContentIntent(pi)
                .setAutoCancel(true);

        NotificationManagerCompat manager = NotificationManagerCompat.from(this);
        try {
            manager.notify(ALERT_NOTIF, builder.build());
        } catch (SecurityException e) {
            Toast.makeText(this, "Notification permission required", Toast.LENGTH_SHORT).show();
        }
    }

    private void showAlertNotification(String title, String body) {
        NotificationCompat.Builder builder = new NotificationCompat.Builder(this, CHANNEL_ALERT)
                .setSmallIcon(android.R.drawable.ic_media_play)
                .setContentTitle(title)
                .setContentText(body)
                .setPriority(NotificationCompat.PRIORITY_HIGH)
                .setAutoCancel(true);

        NotificationManagerCompat manager = NotificationManagerCompat.from(this);
        try {
            manager.notify((int) System.currentTimeMillis(), builder.build());
        } catch (SecurityException ignored) {}
    }

    private void createAlertChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            NotificationChannel ch = new NotificationChannel(
                    CHANNEL_ALERT, "Alerts", NotificationManager.IMPORTANCE_DEFAULT);
            ch.setDescription("User action alerts");
            NotificationManager mgr = getSystemService(NotificationManager.class);
            if (mgr != null) mgr.createNotificationChannel(ch);
        }
    }
}
```

---

## 6. app/build.gradle

```groovy
android {
    compileSdk 34
    defaultConfig {
        applicationId "com.example.musicnotifyapp"
        minSdk 21
        targetSdk 34
    }
}

dependencies {
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.9.0'
    implementation 'androidx.core:core:1.12.0'
}
```

---

## Key Features Summary

| Feature | Implementation |
|---|---|
| Options Menu | `onCreateOptionsMenu` + `onOptionsItemSelected` |
| Background Music | `MusicService extends Service` with `startForeground` |
| Play / Pause / Resume | `MediaPlayer` state machine with `isPaused` flag |
| Foreground Notification | Persistent notification with "Stop" action button |
| Alert Notifications | `NotificationCompat.Builder` on music start/stop |
| Looping | `mediaPlayer.setLooping(true)` |

---

## How to Run

1. Place `background_music.mp3` inside `res/raw/`
2. On Android 13+ (API 33+), grant **POST_NOTIFICATIONS** permission at runtime
3. Start the app → use menu or buttons to control music
4. Music keeps playing even when app is in background
