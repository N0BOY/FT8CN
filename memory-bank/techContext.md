# Tech Context

- **Build System:** Gradle `8.11.1`, AGP `8.7.3`, `compileSdk 35`, `targetSdk 35`, `minSdk 23`.
- **Java / SDK:** Built with JDK 21 (`sourceCompatibility`/`targetCompatibility` `1.8`). Android SDK at `F:\Users\peter\AppData\Local` (`ft8cn/local.properties`, git-ignored).
- **Key Dependencies:**
  - AndroidX (`appcompat:1.6.1`, `material:1.8.0`, `constraintlayout:2.1.4`, `lifecycle:2.5.1`, `navigation:2.5.3`)
  - `org.jetbrains.kotlin:kotlin-bom:1.8.22` (resolves `kotlin-stdlib-jdk7/jdk8` duplicate class conflicts)
  - `com.google.android.gms:play-services-maps:18.1.0`
  - `com.google.guava:guava:33.3.1-android`
  - Local libs in `app/src/libs/`: `MPAndroidChartv_3.1.0.jar`, `commons-net-3.6.jar`, `nanohttpd-2.2.0.jar`, `osmdroid-android-6.1.14.aar`.
- **Native Libraries:** Prebuilt `libft8cn.so` in `app/libs/{arm64-v8a,armeabi-v7a,x86,x86_64}/` (`app/src/main/cpp` source is not in the repo). Note: `arm64-v8a/libft8cn.so` is not 16 KB ELF page-aligned (triggers Android 16 compatibility dialog).
- **Supported USB Adapters:** Standard FTDI/CP210x/PL2303/CH34x/ST-CDC/ICOM/Xiegu + **AIOC** (`0x1209:0x7388`, decimal `4617:29576`, CDC-ACM DTR PTT with `DTR=1, RTS=0`, 12 kHz USB audio).
