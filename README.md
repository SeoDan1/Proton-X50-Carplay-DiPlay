# Proton X50 (ATLAS OS) CarPlay Integration — Technical Findings

This repository documents the reverse-engineering findings, Bluetooth/SPP probe results, and architectural constraints for running Apple CarPlay on the **Malaysian Proton X50** infotainment head unit (**ECARX E01 / ACO Tech ATLAS OS**, MediaTek **MT6735**, **Android 5.1 / API 22**).

---

## Executive Summary

1. **Wired CarPlay (USB OTG) Works Natively via Custom DiPlay:** Wired mode negotiates iAP2/NCM directly over the front console USB OTG port, bypassing the proprietary Bluetooth stack entirely while preserving native steering-wheel media controls.
2. **Pure-APK Wireless CarPlay Is Blocked on Unrooted Stock Firmware:** While the Java AIDL layer (`com.nforetek.bt` / `NfServiceSpp`) is exported and callable by unprivileged apps, the underlying root daemon (`/system/bin/gocsdk`) lacks an `AT#` command handler for 128-bit iAP2 UUID discovery (`00000000-deca-fade-deca-deafdecacafe`).
3. **Steering-Wheel Media Keys Require Native Middleware Integration:** Hardware media buttons route from the MCU over UART (`RPCUART` / `RpcService`) through `ConnectService` rather than standard Android `KeyEvent`s, meaning generic third-party dongle apps (e.g., AutoKit) will not respond to steering-wheel track controls without a custom bridge.
4. **Media Keys Enabled:** In the latest APK, by integrating SYOK App's behavior towards Media Keys, it has been tested to work in the car.

---

## Head Unit Architecture Overview

| Layer / Component | Implementation on Proton X50 (Malaysian Spec) | Impact on CarPlay |
| :--- | :--- | :--- |
| **SoC & OS** | MediaTek MT6735, Android 5.1 (API 22), 32-bit `armeabi-v7a`, SELinux `Disabled` | Requires API 19–22 compatible builds with `armeabi-v7a` native libraries. |
| **Privilege Model** | `adbd` runs as `uid=2000(shell)`; no `su` binary available to user apps | Apps cannot stop, replace, or binary-patch `/system/bin/gocsdk` (`uid=0`) at runtime. |
| **Native BT Daemon** | `/system/bin/gocsdk` (Goodocom / Neusoft BCHS build, `2,845,764` bytes) | Drives Bluetooth UART (`/dev/goc_stpbt`) directly; bypasses Android's `com.android.bluetooth`. |
| **Android BT Bridge** | `com.nforetek.bt` (`Bluetooth-GocBtAPI.apk`) & `com.malaysia.btservice` | Wraps `GocsdkService` in nForeTek AIDL interfaces; stores local BT MAC in `Settings.Secure` (`neu_bluetooth_address`). |
| **Steering-Wheel Keys** | Vehicle MCU $\rightarrow$ `RPCUART` / `RpcService` $\rightarrow$ `ConnectService` | Physical Next/Prev/Play-Pause buttons do not emit standard Android `KeyEvent`s unless bridged. |
| **USB OTG Port** | Front lower console USB data port | Supports direct USB iAP2/NCM transport for Wired CarPlay. |

---

## Wireless CarPlay Investigation (`SppProbe` & `gocsdk` Analysis)

To test whether Wireless CarPlay could bootstrap on unrooted stock firmware without China-market `ExtraUtilsService` hooks, a standalone probe (`com.diplay.sppprobe`) was built and executed against `com.nforetek.bt.service.NfServiceSpp`.

### 1. AIDL Layer (`Bluetooth-GocBtAPI.apk`) — Working
* `NfServiceSpp` is exported in `AndroidManifest.xml` with no custom signature permissions.
* Binding via `Intent("com.nforetek.bt.service.NfServiceSpp").setPackage("com.nforetek.bt")`, registering `INfCallbackSpp`, and querying `STATE_READY` (`110`) succeeded.
* `CommandSppImp` exposes `RegRfcommUuid()` (`AT#SR`) and `reqSppConnectbyUuid()` (`AT#SP<addr><uuid>`), and opens the abstract UNIX domain socket `@goc_spp` (`LocalSocketAddress.Namespace.RESERVED`).

### 2. Native Daemon Layer (`/system/bin/gocsdk`) — Blocked
Live `logcat` capture and binary string/symbol analysis of `/system/bin/gocsdk` proved that the daemon rejects 128-bit iAP2 UUID connections:
* **`AT#SR` Rejected:** Calling `RegRfcommUuid` writes `AT#SR00000000decafadedecadeafdecacafe` to `/dev/goc_serial`, which `gocsdk` rejects with:
  ```text
  E/goc ( 1446): The CMD Is Not Find (AT#SR00000000decafadedecadeafdecacafe)
  ```
* **`AT#SP` Ignores 128-Bit UUID:** Calling `reqSppConnectbyUuid` writes `AT#SP<12-char-MAC><32-char-UUID>`, triggering `ON_CONNECT_SPP` (`cmSdcRfcSearchReqHandler` — standard 16-bit `0x1101` SPP search) instead of `cmSdcUuid128RfcSearchReqHandler`. Because iOS only exposes CarPlay over the 128-bit iAP2 UUID, the RFCOMM handshake stalls at state `110` and never reaches `140` (`STATE_CONNECTED`).
* **Unreachable 128-Bit Handler:** Binary inspection of `gocsdk`'s `on_at_command` dispatcher confirmed that while CSR BCHS's `cmSdcUuid128RfcSearchReqHandler` is linked into the binary, only `ON_CONNECT_SPP` (`AT#SP`), `ON_DISCONNECT_SPP` (`AT#SH`), `ON_INQUIRY_SPP_STATUS` (`AT#SY`), and `SPP_SEND_DATA` (`AT#SG`) are wired to `AT#` commands.

---

## Comparison of CarPlay Approaches on the Proton X50

| Approach | Wireless? | Steering-Wheel Media Keys? | Root / Firmware Flash Required? | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Custom Wired DiPlay APK** *(Recommended)* | No (USB OTG) | **Yes** | No | Best reliability, zero video latency, simultaneous charging, and full steering-wheel button support. |
| **Pure-APK Wireless DiPlay (Stock Firmware)** | **Blocked** | Yes | No | Blocked by stock `/system/bin/gocsdk` rejecting `AT#SR` and ignoring 128-bit iAP2 UUIDs. |
| **Patched `gocsdk` + Wireless DiPlay** | Yes | Yes | **Yes** | Requires replacing `/system/bin/gocsdk` via MediaTek SP Flash Tool / recovery (high brick risk without full dump). |
| **AutoKit USB Dongle (e.g., CPC200-CCPA)** | Yes | **No** | No | Dongle handles BT/Wi-Fi internally, but AutoKit does not bridge X50 `RPCUART` steering-wheel keys. |
| **Wired-to-Wireless Adapter (e.g., Mini Ultra)** | **No** | N/A | No | Requires factory OEM wired CarPlay, which the Proton X50 does not have. |
| **Generic USB Bluetooth Dongle** | **No** | N/A | No | Kernel lacks `btusb.ko` drivers and Android's native Bluetooth stack is disabled. |

---

## Recommended Configuration & Tuning (Wired DiPlay)

* **Audio Buffer:** Keep **Music Buffer** set to **`500 ms`**. Increasing it to `1000 ms` causes audio driver blocking and stuttering on MT6735 ECARX hardware.
* **Audio Routing:** Use **Car Bluetooth Route** (or standard USB audio channel) with the head unit's native Bluetooth connected for seamless HFP phone call and microphone handling.
* **USB Power:** High-draw devices (such as iPhone Pro Max models) may trigger USB disconnect loops on the stock port unless connected through a powered USB hub or short, high-quality data cable.
