# Progress

## Completed (2026-12-16)
- [x] Full codebase & on-device audit -> `ft8cn/20261216_update.md`
- [x] P0: Fixed QRZ upload URL (`?KEY=` + UTF-8 encoding), HTTP timeouts & null checks in `ThirdPartyService.java`
- [x] P0: Fixed `CableSerialPort.java` port bounds (`<= portNum`), `prepare()` return, and `PendingIntent` package
- [x] P0: Fixed `MicRecorder.java` buffer/state/read validation & `release()`
- [x] P0: Fixed `LogHttpServer.java` `uriList[2]` bounds checks & masked `/CONFIG` secrets
- [x] P0/P1: Fixed `MainActivity.java` `IntentFilter`, `ContextCompat.RECEIVER_EXPORTED`, locale detection, and `WindowInsets`
- [x] P1: Fixed `FT8SignalListener.java` `a91List` race & single-thread executor; `MainViewModel.java` `GetQTHRunnable` race, `Handler(Looper.getMainLooper())`, and `BluetoothManager`
- [x] P1: Fixed `UtcTimer.java` `volatile` fields, NTP RTT offset/timeout/fallback; `Ft8Message.java` GMT formatting
- [x] P1/P2: Removed `assets/ConfigFragment.java` and `src/libs/*-{javadoc,sources}.jar`; upgraded Gradle `8.11.1`, AGP `8.7.3`, `targetSdk 35`, `guava:33.3.1-android`, `kotlin-bom:1.8.22`
- [x] UI: Fixed Settings `FloatView` overlap & clipped hints in `fragment_config.xml`
- [x] Hardware: Added AIOC (`0x1209:0x7388`) USB CDC-ACM support (`UsbId`, `CdcAcmSerialDriver`, `device_filter.xml`)
- [x] Docs: Updated `README.md` and created `memory-bank/`

## Backlog (P3)
- [ ] Rebuild `libft8cn.so` with 16 KB page alignment (requires C++ source)
- [ ] Replace `AsyncTask` in `DatabaseOpr`, `CallsignDatabase`, `CountDbOpr`
- [ ] Add `LogHttpServer` authentication & CSRF protection
- [ ] Modularize `DatabaseOpr` / `LogHttpServer` and add unit tests
