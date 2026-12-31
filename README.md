

# HOW-TO: Emancipator Connector+

A step-by-step guide to setting up and using the **Emancipator Connector+** app — a Windows desktop application that connects the Rapsodo MLM2 Pro launch monitor to GSPro (and the broader sim ecosystem) for shot data, camera feeds, putting, and swing replay.

---

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Setup — Wired vs WiFi](#2-setup--wired-vs-wifi)
3. [Launching the App](#3-launching-the-app)
4. [Signing In (Authentication)](#4-signing-in-authentication)
5. [Device Connection Flow](#5-device-connection-flow)
6. [The Camera Feeds UI](#6-the-camera-feeds-ui)
7. [GSPro Integration](#7-gspro-integration)
8. [Putting](#8-putting)
9. [Shot History](#9-shot-history)
10. [Replay & Impact Vision](#10-replay--impact-vision)
11. [Settings](#11-settings)
12. [Plugins](#12-plugins)
13. [Keyboard Shortcuts](#13-keyboard-shortcuts)
14. [Useful Launch Options](#14-useful-launch-options)
15. [Troubleshooting](#15-troubleshooting)
16. [License Files Reference](#license-files-reference)

---

## 1. Prerequisites

Before running the app, make sure these are installed on your Windows 10 (build 19041+) or Windows 11 machine:


| Component                           | Required?   | Install                                                                                                                         |
| ----------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **.NET 8 Desktop Runtime (x64)**    | Yes         | [Download](https://dotnet.microsoft.com/download/dotnet/8.0)                                                                    |
| **Microsoft Edge WebView2 Runtime** | Yes         | [Download](https://go.microsoft.com/fwlink/p/?LinkId=2124703)                                                                   |
| **VC++ Redistributable (x64)**      | Yes         | [Download](https://aka.ms/vs/17/release/vc_redist.x64.exe)                                                                      |
| **go2rtc.exe**                      | Yes         | Bundled in `PreReqs\`. Required for live camera WebRTC video.                                                                   |
| **ffmpeg.exe**                      | Recommended | Fetched by `build\fetch-ffmpeg.ps1` or `winget install Gyan.FFmpeg`. Required for Impact Vision clips and HEVC swing transcode. |


**.NET 8 Desktop Runtime must already be installed** — without it the app never starts, so the in-app checker cannot run. Windows then shows a dialog asking you to install .NET (install the **Desktop Runtime** x64 build, not only the ASP.NET or SDK package).

Once .NET is present, the app checks WebView2 / VC++ / bundled tools on startup. Missing **required** components block the app with a diagnostic message; missing **recommended** components produce warnings but allow the app to run with reduced functionality.

### Bundled prerequisites

The `PreReqs\` folder next to the app executable contains:

- **go2rtc.exe** — RTSP-to-WebRTC gateway for live Shot Vision camera feed.
- **ffmpeg.exe** — used for Impact Vision clip building and HEVC-to-H.264 transcoding

**You must allow these apps to access your private network otherwise the MLM2Pro streaming will not work.**

---

## 2. Setup — Wired vs WiFi

The MLM2 Pro communicates with the app over both **Bluetooth Low Energy (BLE)** and a **network connection** (WiFi or wired Ethernet). The BLE link handles initial device discovery, pairing, encryption key exchange, and authentication. The network link carries the high-bandwidth data: video streams and replay file transfers.

### WiFi (default — device hotspot)

This is the most common setup. The device creates its own WiFi access point:

1. **Power on** the MLM2 Pro and wait for it to become discoverable.
2. **Disconnect** the MLM2 from the Rapsodo phone app if connected (the device can only pair with one host at a time).
3. Launch the app. It scans for the device over TCP first (saved IP, LAN scan, wired `192.168.36.1`, hotspot `192.168.35.1`).
4. **Firmware 6.0.9 boots with WiFi off**, so the device may not answer any TCP scan. When that happens the startup splash offers **Enable WiFi via Bluetooth**: tick the checkbox and choose **Just Once** (this launch only) or **Always** (saved; later launches enable WiFi automatically whenever a scan fails). The app then scans BLE for `MLM2-<serial>`, connects via `deviceManagerServer`, switches the device to AP mode, and joins the hotspot from this PC automatically (falling back to a "join this SSID" splash wait if Windows blocks the automatic join).
5. Once your PC is connected to the device's network, the app continues automatically to finish creating the session. The hotspot password is `embeddedrocks` if you need to join manually.

### Local Network (home / router WiFi)

Instead of joining the device hotspot every time, you can put the MLM2 on the same local WiFi as your PC (same path as the official Rapsodo app / firmware):

1. Connect once normally so the Bluetooth address is saved.
2. Ensure this PC is already on your home/club WiFi (the same LAN the device will join). Stay on that network during setup — do not join the device hotspot.
3. Open **Settings → Device Network**, choose **Local Network**, refresh the WiFi list (device `ScanNetworks` over Bluetooth when a BLE session is ready; otherwise this PC’s WiFi list), select the SSID, enter the password, and click **Connect device to this network**.
4. Connect tears down the ZMQ session (Rapsodo `safeRHostDisconnection`), reconnects Bluetooth Auth:1, then provisions over BLE: `ConnectNetwork` (SSID + encrypted password) → Client mode (`ChangeDevConnection` / `switchwifi.sh cli`). It saves the LAN IP from `ClientIpAddress`, then reconnects ZMQ and restores the session.
5. Keep **Local Network** selected. Later startups always use Bluetooth (skip-Bluetooth is Hotspot-only) to read the device LAN IP from `ClientIpAddress`, then connect ZMQ on that address.

---

### Wired (USB Ethernet)

If the MLM2 Pro is connected to your PC via a USB-Ethernet adapter:

1. The app probes for a wired link before relying on WiFi.
2. Once your PC is connected to the device's network, the app continues automatically to finish creating the session.

**Wired connections are faster and more stable** for camera feeds and replay downloads. If you have the option, wired is recommended.

## 3. Launching the App

### Normal launch (full device connection)

Double-click `EmancipatorConnectorPlus.App.exe` or run from a terminal:

```powershell
.\EmancipatorConnectorPlus.App.exe
```

This starts the full flow: EULA (if needed), license check, sign-in, BLE scan, device connect, WiFi/wired, session, camera UI.

If no app license is found, the splash shows **Join Discord for a license** and the invite may open automatically so you can request one: [https://discord.gg/8caSGjSy4z](https://discord.gg/8caSGjSy4z).

## 4. Signing In (Authentication)

The app requires a **Rapsodo account** with an active MLM2PRO Premium Membership. Emancipator does not ask for your email, password, or a pasted token. It reads the login JWT from the Rapsodo device manager after `deviceManagerServer` is running (`Auth.FindAccessToken`).

Sign in with the **Rapsodo PC app** before launching Emancipator, or when the startup splash asks you to:

1. Open the Rapsodo PC app and sign in.
2. Return to the Emancipator splash and choose **Retry**.

If the device manager has no Rapsodo session, Emancipator stops `deviceManagerServer.exe` so the Rapsodo PC app can sign in. Close Rapsodo Golf after signing in, then choose **Retry**. Emancipator will not start its server while `RapsodoGolf.exe` is still running, because that process keeps its own device manager alive. Quit leaves startup.

After a token is returned, Emancipator checks it against your Rapsodo profile and requires an active Premium membership. A membership problem is shown on the splash with the same Retry and Quit buttons. The login JWT is not saved in harness settings.

---

## 5. Device Connection

After signing in, the app goes through a multi-step connection sequence. The startup splash shows progress at each stage.  Once the MLM2Pro session is ready, the main UI will show with your various feeds and ready for shot processing.


### Reconnecting later

If Bluetooth or the network session drops, the status strip connection indicator turns **red** and a **Reconnect to Device** button appears. Click it or press **Alt+R** to disconnect, rescan BLE, and rebuild the session (splash is shown again during reconnect).

---

## 6. The Camera Feeds UI

The main window titled **"Emancipator Connector+"** has several panels. Title-bar chrome shows **MLM2Pro · Camera feeds** plus the connected device serial when available.

### Title Bar

- **MLM2Pro** branding and connected device serial number.
- **Plugins** — opens the plugins drawer when plugins are loaded.
- **Ko-fi** — opens [ko-fi.com/emancipatorconnector](https://ko-fi.com/emancipatorconnector) to support development.
- **Settings** — opens the combined Settings dialog.
- Window controls (minimize, maximize, close).

### Status Strip

A bar below the title showing real-time device status:

- **Live Feed status** — current camera stream info (resolution, FPS, RTSP URL).
- **Reconnect to Device** — shown when the link needs a full rescan (also **Alt+R**).
- **Putting indicator** — shown when a putting camera is configured; green = ball locked, red = not ready.
- **GSPro indicator** — connected/disconnected status with a Connect button (hidden when auto-reconnect is on).
- **Club / handedness badges** — appear when GSPro is linked (selected club and RH/LH).
- **Battery indicator** — battery percentage and charging status.
- **Connection link** — wired or WiFi icon; turns red if BLE or ZMQ drops.

# Video Panels

## Live Feeds 
The UI provides multiple live feed camera options:

**Shot** — live feed from the MLM2's camera
   - **Tilt gauge** — visual indicator of device tilt angle (level, too forward, leaning back).
  - **Alignment Overlay** (Guides)
    - Click the Guides checkbox to display the alignment guide boxes from the device:
      - **Ball box** — rectangle around the expected ball position.
      - **Club box** — narrower rectangle for the club face.

**Pose** — optional local webcam for recording your setup/swing from a side angle. Saves a short pre-impact clip per shot.

**Front** — optional second local webcam for a front-on view.

## Replay 

**Shot** - replay of your shot from the MLM2Pro device's camera after a shot.  This plays back the downloaded swing MP4 at adjustable speed (0.10x to 1.0x) with impact frame and shot tracer overlay.

**Pose** — replay from the Pose camera

**Front** — replay from the Front camera

**Impact** - after a shot, plays the Impact vision high-speed portrait video of ball impact


Replay panels (Shot / Pose / Front / Impact) can be **popped out** into separate windows and **Dock**ed back.



### Shot Data

When a shot is detected, the UI displays:

- **Ball speed** (mph)
- **Launch angle** (degrees)
- **Launch direction** (degrees)
- **Spin rate** (rpm) and spin axis
- **Carry** (yards) — prefers GSPro simulated carry (badged) when available
- **Club speed**
- **Attack Angle**
 - **Club Path**

---

## 7. GSPro Integration

The app connects to GSPro's to send shot data in real time.  Make sure to add Angle of Attack and Club Path tiles in GSPro

### Connecting to GSPro

1. Start **GSPro** first and make sure it is ready — or enable **Start GSPro automatically** in Settings (set a path to `gspro.exe` if auto-detect fails).
3. The app performs a handshake, identifies itself as an "MLM2Pro" launch monitor, and starts sending heartbeats.
4. When linked, club and handedness badges appear in the status strip.

### Custom GSPro IP and auto options

In **Settings > General**:

- **IP Address** — simulator host (leave blank for localhost).
- **Retry connection automatically** — reconnects in the background and hides the Connect button when enabled.

GSPro-specific options (**GSPro path**, **Start GSPro automatically at app startup**, replay-plugin install, mirror impact replay, voice commands) live in the separate **GSPro** group in Settings > General, which is only shown when GSPro is detected on this machine.

### Sending shot data

After each shot, ball data (speed, launch angle, spin, etc.) and club data (club speed, attack angle, club path) are automatically forwarded to GSPro. The status strip shows the connection state, and you can replay the last shot to GSPro from shot history.

Close **GSPConnect.exe** if it is running — Emancipator Connector+ acts as the connector and will conflict with running OpenAPI connector or Rapsodo connectors. Emancipator attempts to detect and if it does, it will wait until the GSPro connector is closed.

Close **Rapsodo Golf** (`RapsodoGolf.exe`) as well. It starts its own device manager and cannot run at the same time as Emancipator. The camera UI stays on a waiting dialog until that process exits.

---

## 8. Putting

The app includes camera-based putt detection using a local webcam.  If you have used the Sprinkbok connector in the past, this should look fairly familiar.

### Setting up putting

1. Open **Settings** (title bar button or from the UI).
2. Go to the **Putting** tab.
3. Select your putting camera from the dropdown (USB webcam pointed at the putting surface).
4. Configure detection parameters:
  - **Ball color** — select the ball color preset or define custom HSV ranges.
  - **Detection region** — set the X/Y boundaries for the putting detection zone.
  - **Ball radius**, **darkness**, **flip** options, resolution, and FPS overrides.
5. Use the live preview to verify the camera can see and lock onto the ball. A waiting dialog appears while the camera is initializing.
6. Click **OK** to save.

The putting status chips in the main UI stay hidden until a putting camera is set and connected.

### Getting high putting FPS

For USB webcams, high frame rates need **MJPEG + DirectShow** (same as cam-putting-py):

- Keep **MJPEG** enabled (default).
- Set capture **width/height** (e.g. 640×480) and **FPS override** (60 or 120) if the camera needs an explicit mode.
- Use **Camera properties** to shorten exposure / disable auto-exposure when the sensor is capped by a long shutter.
- After arming, the console logs negotiated stream props (`FourCC`, resolution, FPS) and reports tracking FPS every few seconds. Confirm FourCC is `MJPG` — `YUY2` usually means ~15–30fps.
- In Settings > Putting, the status line shows Actual FPS (test mode) plus negotiated `FourCC`/resolution. If width/height/FPS overrides are left at 0, the app requests 640×480 @ 60 with MJPEG.

### How putting works

- The putting camera continuously monitors the configured region for a ball.
- When the ball is detected and stable, the **putting indicator** turns green ("ball locked").
- When the ball moves (a putt is struck), the app calculates ball speed, launch direction, and spin.
- The putt data is automatically sent to GSPro as ball data.
- Putts are saved to shot history (configurable in Settings > General > "Save putts to shot history").

---

## 9. Shot History

The app maintains session-based shot history:

- A **session shots** strip keeps this round's hits ready to revisit.
- The **History** drawer lists shots with ball parameters, club data, timestamps, and links to replay media (swing MP4, impact clip, pose/front webcam recordings).
- Click a shot to **select** it — the shot data panel updates to show that shot's metrics.
- Double-click or use **Load** to replay media in the video panels.
- **Replay to GSPro** — resend a historical shot to GSPro.
- **Delete** — remove a shot from history (optionally deletes associated media files).
- **Save…** — export history (or this session) to a zip archive.
- **Load…** — import a previously saved history zip.
- **Clear** — clear history from the drawer.
- History is stored in `%AppData%\EmancipatorConnectorPlus\shot-history.json`.

---

## 10. Replay & Impact Vision

### Automatic replay (after each shot)

After every shot, the device produces:

1. **Swing MP4** — a 40fps video from Camera 0 (`MLMFileReady` event). The app downloads it automatically.
2. **RIFF zip** — a bundle of high-speed impact camera frames and metadata (`MLMRiffReady` event). The app downloads the zip, extracts numbered PNGs, and builds a portrait Impact Vision clip via FFmpeg.

Both are displayed in the corresponding video panels automatically. Use the panel **pop-out** controls if you want Shot / Pose / Front / Impact in separate windows.

### Manual replay loading

- **Load Shot Archive…** — press **L** or use the UI button to open a `.zip` RIFF / shot archive. The app builds the Impact Vision clip and will also play companion pose/front webms saved next to the zip when present.

### Playback speed

Swing replay speed can be adjusted: 0.10x, 0.25x, 0.50x, 0.75x, or 1.0x. Use the speed selector in the swing panel. Enable **Tracer** on the replay when you want the ball-flight overlay.


## 11. Settings

Open via the **Settings** button in the title bar. The settings dialog has **three** tabs:

### General Tab

**Simulator Connection** (generic — not tied to any one simulator app)

- **Connector** — Direct (port 9050), OpenAPI connector, or Pureplay Connect (port 9760).
- **IP Address** — simulator host (leave blank for localhost).
- **Retry connection automatically**

**GSPro** (only shown when GSPro is installed/detected on this machine)

- **GSPro path** — path to `gspro.exe` (browse or leave blank to auto-detect).
- **Start GSPro automatically at app startup**
- **Install replay plugin…** — installs BepInEx + the EmancipatorReplay plugin into GSPro.
- **Mirror impact replay into GSPro** — show the impact replay inside the GSPro UI.
- Voice commands sent to GSPro.

**Shot History**

- **Save putts to shot history**

**Storage & Maintenance**

- **Replay data folder** — where RIFF data and replay videos are stored (default under `%TEMP%\rdclib-replays`).
- **Auto-purge older than N days** — `0` disables automatic cleanup.
- **Run Purge Now…** — delete old replay data immediately.

### Webcams Tab

Pose / Front capture quality:

- **Codec** — VP8 (lighter CPU) or VP9 (better compression).
- **Bitrate** — 2.5–10 Mbps (default 8).
- **Resolution** — 720p or 1080p.

Higher bitrate / VP9 / 1080p look sharper but use more CPU.

### Putting Tab

- **Camera selection** — choose which webcam to use for putt detection.
- **Ball color** — preset or custom HSV range for ball detection.
- **Detection region** — X1, X2, Y1, Y2 boundaries.
- **Ball radius**, darkness threshold, flip image/view, MJPEG mode, PS4 camera support.
- **Resolution** — frame width/height and processing width/height.
- **FPS override** — manually set camera FPS if auto-detection is wrong.
- **Live preview** — see the camera feed with detection overlay in real time while adjusting settings.

Settings are persisted to `%AppData%\EmancipatorConnectorPlus\harness-settings.json`.

---

## 12. Plugins

Plugins load by default from a `Plugins\` folder next to the app when assemblies are present. The title-bar **Plugins** button opens the plugins drawer (also available as a pop-out).

**Putting Simulator** is implemented as a plugin and shipped with the application

See `docs/PLUGINS.md` for writing and packaging plugins.

---

## 13. Keyboard Shortcuts

These shortcuts work while the camera UI window is focused:


| Key                | Action                                              |
| ------------------ | --------------------------------------------------- |
| **A**              | Rearm the device (wakes from sleep if needed)       |
| **G**              | Reconnect to GSPro                                  |
| **Alt+R**          | Reconnect to device (full BLE rescan + new session) |


---

## 14. Troubleshooting

### "No MLM2 devices found"

- Make sure the MLM2 Pro is powered on and discoverable over Bluetooth.
- Disconnect the device from the Rapsodo phone app first.
- Ensure Bluetooth is enabled on your PC.

### WiFi join fails or times out

- After the app displays the SSID and password, manually join that WiFi network from your Windows network settings.
- The app polls until the device's network is reachable (WiFi host **192.168.35.1**). If it times out, check that your PC is actually connected to the device's WiFi and hasn't auto-switched back to your home network.
- Consider using a **wired** connection (USB-Ethernet adapter at **192.168.36.1**) for reliability.

### "WebView2 Runtime is not installed"

- Download and install from [https://go.microsoft.com/fwlink/p/?LinkId=2124703](https://go.microsoft.com/fwlink/p/?LinkId=2124703).

### "OpenCv native library failed to load"

- Install the [VC++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe).

### GSPro won't connect

- Make sure GSPro is running and ready before pressing G (or enable auto-start in Settings).
- If a custom IP is set in Settings, verify it is correct (or clear it for localhost).
- Close any other GSPro connector (**GSPConnect**) that may be holding the port — the app shows a waiting dialog until it exits.

### Connection dropped / reconnect needed

- Status strip turns red and **Reconnect to Device** appears when BLE or ZMQ is lost.
- Press **Alt+R** or click Reconnect to run a full rescan and new session.

### No live camera feed

- Ensure `go2rtc.exe` is present in the `PreReqs\` folder.
- The live feed requires the device to be in an active MLM2Pro session.
- Make sure that go2rtc.exe and ffmpeg.exe have been allowed access to your private network.

### Impact Vision clips not building

- Ensure `ffmpeg.exe` is in the `PreReqs\` folder or on your PATH.

### Putting camera not detecting ball

- Open Settings > Putting and verify the correct camera is selected.
- Adjust the ball color preset or custom HSV range for your lighting conditions.

### Putting FPS is low (~20–30)

- Confirm **MJPEG** is on and the console shows FourCC `MJPG` after the putting camera arms.
- Set frame width/height and FPS override to a high-rate mode your camera supports (often 640×480 @ 60/120).
- Open Camera properties and use a short exposure; long auto-exposure can cap sensor FPS even with MJPEG.

### App license issues

- The `emancipator-license.json` file must be in the app folder, a parent package folder, or `%AppData%\EmancipatorConnectorPlus\`.
- The license is bound to a specific email and MLM2 serial number. The device serial must match.
- Sign into a Rapsodo account in the app. The device must already be on the network. There is no separate device license file.
- Check the license expiry date. Expired licenses require a new one — join Discord if you need a replacement: [https://discord.gg/8caSGjSy4z](https://discord.gg/8caSGjSy4z).

### App flashes / exits immediately (no window)

- Usually **.NET 8 Desktop Runtime (x64)** is missing. Install from [https://dotnet.microsoft.com/download/dotnet/8.0](https://dotnet.microsoft.com/download/dotnet/8.0) (Desktop Runtime, not SDK-only).
- Current builds show a Windows dialog for this; older console builds only flashed and logged under Event Viewer → Windows Logs → Application.

### Crash on startup

- Check `app\startup-crash.log` for details.




