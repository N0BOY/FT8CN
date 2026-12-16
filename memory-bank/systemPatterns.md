# System Patterns & Architecture

- **Core Lifecycle:** `MainActivity` hosts `BottomNavigationView` + `NavHostFragment` and `MainViewModel` (shared across fragments; note static singleton pattern still exists in `MainViewModel.getInstance`).
- **FT8 Timing & Engine:**
  - `UtcTimer` drives 15-second FT8 slot boundaries and NTP sync (`time.windows.com`, fallback `pool.ntp.org` via `NTPUDPClient` with RTT offset).
  - `HamRecorder` + `MicRecorder` capture 12 kHz mono `ENCODING_PCM_FLOAT` audio.
  - `FT8SignalListener` decodes audio on a single-thread `ExecutorService` via JNI (`libft8cn.so`), using a per-run `A91List` for deep-decode signal subtraction.
  - `FT8TransmitSignal` manages QSO state machine and `AudioTrack` TX audio generation.
- **Rig & Connector Layer:**
  - `BaseRig` subclasses (`IcomRig`, `Yaesu*`, `Kenwood*`, `XieGu*`, `Flex*`, `TrUSDXRig`, etc.) communicate over `BaseRigConnector` implementations (`CableConnector`/`CableSerialPort`, `BluetoothRigConnector`, `IComWifiConnector`, `FlexConnector`, `X6100Connector`).
  - USB serial probing uses `UsbSerialProber` (`CdcAcmSerialDriver`, `Cp21xxSerialDriver`, `FtdiSerialDriver`, `ProlificSerialDriver`, `Ch34xSerialDriver`) + `res/xml/device_filter.xml`.
- **Persistence & Sync:**
  - `DatabaseOpr` (`SQLiteOpenHelper` v15, `data.db`) stores `config`, `QSLTable`, `QslCallsigns`, `SWLMessages`, `SWLQSOTable`, `dxccList`, `ituList`, `cqzoneList`, `CallsignQTH`, `followCallsigns`.
  - `LogHttpServer` (NanoHTTPD on port `7050`) serves web log UI/ADIF export; `/CONFIG` masks `key`/`pass`/`token`/`secret` values.
  - `ThirdPartyService` uploads ADIF QSOs to Cloudlog and QRZ.
