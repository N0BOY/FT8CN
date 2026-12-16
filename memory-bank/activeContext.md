# Active Context

- **Last Updated:** 2026-12-16
- **Test Device:** Xiaomi Mi 9T (`davinci`, Android 16 / SDK 36) connected via Wireless ADB (`adb-7cc6692f-uM6sHW (2)._adb-tls-connect._tcp`).
- **Current Build Status:** `.\gradlew.bat assembleDebug` passes (`BUILD SUCCESSFUL`). Debug APK is installed on the Mi 9T.
- **Recent Work:**
  - Full code audit documented in `ft8cn/20261216_update.md`.
  - Implemented P0, P1, and P2 fixes (QRZ/Cloudlog, `CableSerialPort`, `MicRecorder`, `LogHttpServer`, `FT8SignalListener`, `MainViewModel`, `UtcTimer`, `Ft8Message`, Gradle/AGP/SDK 35, Android 14+ receiver/PendingIntent/Bluetooth/WindowInsets, Settings UI padding/ellipsize).
  - Added AIOC (`0x1209:0x7388`) USB CDC-ACM + DTR PTT support and verified install on Mi 9T.
- **Known Remaining Items:**
  - Prebuilt `libft8cn.so` lacks 16 KB ELF alignment (requires C++ source + NDK r27+ rebuild).
  - `Alarm switch` row `ALC On` toggle sits close to `(i)` button in `fragment_config.xml` after adding `paddingEnd="38dp"`.
  - Long-term P3 refactoring: migrate `AsyncTask` (`DatabaseOpr`, `CallsignDatabase`, `CountDbOpr`) to `ExecutorService`, modularize `DatabaseOpr`/`LogHttpServer`, add unit tests.
