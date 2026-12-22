# Rokid Compass HUD

[![Buy Me a Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/goofoo)


> **🔵 Connectivity Update — May 2025**
> The glasses connection has been migrated from **raw TCP sockets** to
> **Bluetooth via the Rokid AI glasses SDK** (`pod 'RokidSDK' ~> 1.10.2`).
> No Wi-Fi port forwarding is needed. See **SDK Setup** below.

Streams a live compass heading to Rokid AR glasses in real time — always visible in the corner.

```
iPhone (magnetometer) ──Bluetooth/RokidSDK──▶ Rokid Glasses
```

## What the glasses see

Three display formats to choose from:

| Format | Example |
|--------|---------|
| **Full** | `↑ N  007°` |
| **Compact** | `↑ N` |
| **Minimal** | `N` |

The glasses receive a new JSON packet every time your heading changes by the configured threshold (default: 1°).

## Wire protocol (Bluetooth/RokidSDK)

```json
{"type":"compass", "text":"↑ N  007°"}
{"type":"compass", "text":"↗ NE  047°"}
{"type":"compass", "text":"→ E  091°"}
{"type":"status",  "text":"Rokid Compass connected — heading data streaming via Bluetooth/RokidSDK"}
```

## SDK Setup

The glasses now connect over **Bluetooth via the Rokid AI glasses SDK** — no Wi-Fi port or TCP server needed.

The only thing left for each app is filling in the three credential constants (`kAppKey`, `kAppSecret`, `kAccessKey`) from [account.rokid.com/#/setting/prove](https://account.rokid.com/#/setting/prove), then running `pod install`.

1. **Get credentials** at <https://account.rokid.com/#/setting/prove> and paste them into the glasses Swift file:
   ```swift
   private let kAppKey    = "YOUR_APP_KEY"
   private let kAppSecret = "YOUR_APP_SECRET"
   private let kAccessKey = "YOUR_ACCESS_KEY"
   ```

2. **Install CocoaPods dependencies** from the repo root:
   ```bash
   pod install
   open *.xcworkspace   # always open the .xcworkspace, not .xcodeproj
   ```

3. *(Glasses now connect automatically over Bluetooth — no TCP port needed.)*

## Setup

1. Open `RokidCompass.xcworkspace` in Xcode 15+ (after running `pod install`) 15+
2. Set your team in Signing & Capabilities
3. Build and run on iPhone (iOS 17+)
4. Grant **location** permission when prompted (needed for true-north heading)
5. *(Glasses now connect automatically over Bluetooth — no TCP port needed.)*
6. The heading starts streaming immediately — appears on glasses in real time

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Format | Full | `↑ N  007°` / `↑ N` / `N` |
| Update threshold | 1° | Only broadcasts when heading changes by this many degrees |
| Broadcast | On | Pause/resume streaming to glasses |

## Calibration

If the reading seems off, wave the phone in a figure-8 motion a few times — iOS will show a calibration screen automatically.

Uses `CLLocationManager.startUpdatingHeading()` with **true north** (requires location permission for magnetic declination correction). Falls back to magnetic north if location is unavailable.

## Cardinal directions

16-point compass rose: N · NNE · NE · ENE · E · ESE · SE · SSE · S · SSW · SW · WSW · W · WNW · NW · NNW

## Requirements

- iOS 17.0+
- Xcode 15+
- iPhone with magnetometer (all modern iPhones)
- Location permission (for true-north correction)
- Rokid AI glasses (paired via Bluetooth — no Wi-Fi needed)
