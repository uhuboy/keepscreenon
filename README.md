# Keep Screen On

## Usage
```java
Java/Kotlin: 
Window().addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
```
## Limitations
- FLAG_KEEP_SCREEN_ON only works while the activity is in the foreground. Once the app goes to the background (Home button, app switch), Android turns the screen off as usual.
- Keeping the screen on from a background app is heavily restricted. The older SCREEN_BRIGHT_WAKE_LOCK is deprecated, drains battery, and requires WAKE_LOCK permission plus a foreground service with a notification (and a declared foregroundServiceType on Android 14+). It is not recommended for public apps.
- Partial wake locks keep the CPU awake, not the screen.
- Background execution limits (Doze / App Standby) can block or delay background work on modern Android.
- Device-specific battery optimizations (Xiaomi, Huawei, Samsung) may kill background services unless the user adds an exemption.
- Kiosk solutions (Screen pinning, Fully Kiosk Browser, Device Owner + LockTask) require either user setup or device-owner provisioning; they are intended for dedicated displays, not general apps.
- Keeping the screen on increases battery drain and screen burn-in risk on OLED panels.
- The Developer option "Stay awake while charging" only applies while the device is plugged in.
- On Android, no ordinary app can force the screen on indefinitely without the user's awareness; the system notification/status must remain visible.
