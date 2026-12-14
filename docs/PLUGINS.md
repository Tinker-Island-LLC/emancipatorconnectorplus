# Emancipator Connector+ Plugins

Third-party plugins are in-process .NET 8 assemblies loaded from a fixed `Plugins` folder next to the app. The host loads plugins at every startup; the **Plugins** title-bar button appears when at least one loaded plugin registers a UI panel.

The public ABI is **`EmancipatorConnectorPlus.PluginContracts` only**. Plugins are **subscribe-only** for device data: they receive Emancipator DTOs for Bluetooth, ZMQ, and putting-camera events, and cannot send device commands.

| Namespace | Purpose |
|-----------|---------|
| `EmancipatorConnectorPlus.PluginContracts` | Entry point, context, bus, UI, enums |
| `EmancipatorConnectorPlus.PluginContracts.Messages` | Event DTOs |

---

## Quick start

1. Create a class library targeting `net8.0`.
2. Reference **only** `EmancipatorConnectorPlus.PluginContracts` (do not reference Core or App). Set `<Private>false</Private>` so the contracts DLL is not copied beside your plugin (the host already provides it).
3. Implement `IEmancipatorPlugin` with a **public parameterless constructor**.
4. In `Initialize`, subscribe via `context.Messages` and optionally register UI via `context.Ui`.
5. Build and copy your DLL (plus any private dependencies) to:

```text
<AppDir>/Plugins/<YourPluginFolder>/<YourPlugin>.dll
<AppDir>/Plugins/<YourPluginFolder>/ui/          ← optional HTML/JS/CSS
```

6. Run the app — plugins in `Plugins/` are discovered and loaded automatically.

Optional per-plugin data folder (created by the host from your plugin `Id`):

```text
<AppDir>/Plugins/<plugin-id>/data/
```

### Project file

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="..\..\PluginContracts\PluginContracts.csproj">
      <Private>false</Private>
    </ProjectReference>
  </ItemGroup>
</Project>
```

### Minimal plugin

```csharp
using EmancipatorConnectorPlus.PluginContracts;
using EmancipatorConnectorPlus.PluginContracts.Messages;

public sealed class MyPlugin : IEmancipatorPlugin
{
    private IPluginContext? _context;
    private readonly List<IDisposable> _subscriptions = [];

    public string Id => "com.example.myplugin";
    public string Name => "My Plugin";
    public string Version => "1.0.0";

    public void Initialize(IPluginContext context)
    {
        _context = context;
        _subscriptions.Add(context.Messages.SubscribeShot(shot =>
        {
            context.Log.Info($"Ball {shot.BallSpeedMph:F1} mph, carry {shot.CarryYards:F0} yd");
        }));

        context.Ui.RegisterPanel(new PluginUiPanel
        {
            PanelId = "main",
            Title = "My panel",
            AllowWindow = true,
        });
    }

    public void Shutdown()
    {
        foreach (var sub in _subscriptions)
            sub.Dispose();
        _subscriptions.Clear();
        _context = null;
    }
}
```

Samples:

- [`Samples/SamplePlugin`](../Samples/SamplePlugin) — logging + drawer UI + `PluginDataDirectory`
- [`Samples/PuttingSimulatorPlugin`](../Samples/PuttingSimulatorPlugin) — putt/lock events + window UI messaging

---

## Loading & layout

| Rule | Detail |
|------|--------|
| Loading | Always on at startup — no CLI flag required. |
| Root | `<AppDir>/Plugins/` only (no arbitrary paths). |
| Discovery | Each **subfolder** under `Plugins/` is scanned for `*.dll` (top-level only). Loose DLLs directly in `Plugins/` are also accepted. |
| Entry type | Concrete `IEmancipatorPlugin` with a public parameterless constructor. If multiple types exist in one assembly, the first is used and a warning is logged. |
| Shared contracts | The host loads `EmancipatorConnectorPlus.PluginContracts` from its own context so interface identity matches. Do not ship a private copy of the contracts DLL. |
| Dependencies | Private NuGet/deps go next to your plugin DLL in the same folder; the collectible load context resolves them there. |
| Data directory | `Plugins/<sanitized-Id>/data/` — exposed as `IPluginContext.PluginDataDirectory`. |

---

## PluginContracts API

### `IEmancipatorPlugin`

Entry point. Implementations must provide a public parameterless constructor.

| Member | Description |
|--------|-------------|
| `string Id` | Stable unique id (reverse-DNS recommended). Used for the data directory folder name. |
| `string Name` | Human-readable display name. |
| `string Version` | Version string (e.g. `"1.0.0"`). |
| `void Initialize(IPluginContext context)` | Called once after load. Subscribe and register UI here. **Do not block indefinitely.** |
| `void Shutdown()` | Called on host shutdown / unload. Dispose subscriptions and release resources. |

### `IPluginContext`

Host services for one plugin instance. Subscribe-only for device data — no command APIs.

| Member | Type | Description |
|--------|------|-------------|
| `Messages` | `IPluginMessageBus` | Typed subscriptions for BLE / ZMQ / putting events. |
| `Log` | `IPluginLogger` | Logger; messages are prefixed with the plugin id. |
| `PluginDataDirectory` | `string` | Writable path `Plugins/{Id}/data` (created if missing). |
| `Ui` | `IPluginUiRegistry` | Register HTML/JS/CSS panels from the plugin `ui/` folder. |
| `UiMessages` | `IPluginUiMessenger` | Push/receive JSON with open **window** panels. |

### `IPluginLogger`

| Method | Level |
|--------|-------|
| `Info(string)` | Information |
| `Warn(string)` | Warning |
| `Error(string)` | Error |

### `IPluginMessageBus`

Handlers run on the host’s device-event threads. Keep work short or offload to your own threads. Each `Subscribe*` returns `IDisposable` — dispose in `Shutdown` (or earlier) to unsubscribe.

Exceptions in handlers are caught and logged; one bad plugin should not crash the host.

| Method | Message type |
|--------|----------------|
| `SubscribeShot` | `EmancipatorShotMessage` |
| `SubscribeClubData` | `EmancipatorClubDataMessage` |
| `SubscribeShotTriggered` | `EmancipatorShotTriggeredMessage` |
| `SubscribeBattery` | `EmancipatorBatteryMessage` |
| `SubscribeCameraStreamStarted` | `EmancipatorCameraStreamStartedMessage` |
| `SubscribeCameraStreamStopped` | `EmancipatorCameraStreamStoppedMessage` |
| `SubscribeHittingArea` | `EmancipatorHittingAreaMessage` |
| `SubscribeReplayReady` | `EmancipatorReplayReadyMessage` |
| `SubscribeReplayBundleReady` | `EmancipatorReplayBundleReadyMessage` |
| `SubscribeDeviceEvent` | `EmancipatorDeviceEventMessage` |
| `SubscribeSessionChanged` | `EmancipatorSessionChangedMessage` |
| `SubscribePutt` | `EmancipatorPuttMessage` |
| `SubscribePuttingLock` | `EmancipatorPuttingLockMessage` |

### UI types

#### `IPluginUiRegistry`

```csharp
void RegisterPanel(PluginUiPanel panel); // call only during Initialize
```

#### `PluginUiPanel`

| Property | Default | Description |
|----------|---------|-------------|
| `PanelId` | (required) | Stable id unique within the plugin (e.g. `"main"`). |
| `Title` | (required) | Title in drawer / window chrome. |
| `EntryHtml` | `"index.html"` | HTML entry relative to the plugin `ui/` folder. |
| `DefaultOpenMode` | `Drawer` | Initial presentation. |
| `AllowWindow` | `false` | When true, host offers “Open in window” even if default is drawer. |
| `WindowWidth` / `WindowHeight` | `null` | Preferred window client size when opened as a window. |

#### `PluginUiOpenMode`

| Value | Behavior |
|-------|----------|
| `Drawer` | Side drawer with an iframe — does not shrink the camera grid. |
| `Window` | Separate WebView2 window. Required for live `PostToPanel` updates. |

#### `IPluginUiMessenger`

Bridge between C# and open HTML **window** panels. Drawer iframes do **not** receive `PostToPanel`.

| Method | Description |
|--------|-------------|
| `PostToPanel(panelId, message)` | Posts a JSON-serializable object into an open panel WebView. |
| `SetWebMessageHandler(panelId, handler)` | Receives raw JSON from `chrome.webview.postMessage`. |
| `SetPanelReadyHandler(panelId, handler)` | Fired when the panel window finishes navigating (safe to send `hostReady`, etc.). |

---

## HTML / JS / CSS UI

The host owns chrome. Plugin pages are served from the local Web UI server at:

```text
http://127.0.0.1:<port>/plugins/<plugin-id>/…
```

from the folder next to your DLL: `ui/`.

Register during `Initialize`:

```csharp
context.Ui.RegisterPanel(new PluginUiPanel
{
    PanelId = "main",
    Title = "My panel",
    EntryHtml = "index.html",
    DefaultOpenMode = PluginUiOpenMode.Drawer,
    AllowWindow = true,
    WindowWidth = 720,
    WindowHeight = 560,
});
```

The main UI shows a **Plugins** title-bar button when any panel is registered. Plugin CSS is isolated in the iframe / window so it cannot restyle the camera layout.

### Window messaging (JS)

```javascript
// Host → page
window.chrome.webview.addEventListener("message", (event) => {
  const msg = event.data; // already an object when posted from C#
  if (msg?.type === "hostReady") { /* … */ }
});

// Page → host (string JSON)
window.chrome.webview.postMessage(JSON.stringify({ type: "listGreens" }));
```

Host side:

```csharp
context.UiMessages.SetPanelReadyHandler("main", () =>
    context.UiMessages.PostToPanel("main", new { type = "hostReady" }));

context.UiMessages.SetWebMessageHandler("main", json =>
{
    // parse json; respond with PostToPanel
});
```

For live event UIs (shots, putts), use `PluginUiOpenMode.Window` — see the Putting Simulator sample.

---

## Message catalog

Every message inherits `EmancipatorPluginMessage`:

| Field | Type | Description |
|-------|------|-------------|
| `Source` | `MessageSource` | `Bluetooth`, `Zmq`, or `Putting` |
| `TimestampUtc` | `DateTimeOffset` | UTC time the host published the message |

### Units

Device wire formats may use m/s. Emancipator maps speeds to **mph** before publishing to plugins (same normalization used for GSPro and the UI).

| Quantity | Unit |
|----------|------|
| Ball / club speed | **mph** |
| Carry / apex / roll | **yards** |
| Angles (launch, path, AoA, HLA, …) | **degrees** |
| Spin | **rpm** (putting `TotalSpin` uses the same units GSPro expects) |

### `EmancipatorShotMessage` — `SubscribeShot`

Ball-flight / shot metrics.

| Group | Properties |
|-------|------------|
| Quality | `IsFullParameters` (true for full ZMQ ShotParameters), `ValidShotParams`, `ValidClubParams`, `ValidSpinParams`, `OriginLabel` |
| Ball | `BallSpeedMph`, `LaunchAngleDeg`, `LaunchDirectionDeg`, `CarryYards`, `SideCarryYards`, `CarryTotalYards`, `RollingYards`, `DescentAngleDeg`, `SideAngleDeg`, `ApexYards` |
| Club (embedded) | `ClubType`, `AttackAngleDeg`, `ClubAoADeg`, `ClubPathDeg`, `ClubSpeedMph` |
| Spin | `BackSpinRpm`, `SideSpinRpm`, `SpinAxisDeg`, `SpinRateRpm` |
| Trace | `TracePolyCoeffsBackSpin`, `TracePolyCoeffsUv`, `TracePolyCoeffsXyz`, `TraceLastIndex`, `TraceLastTime`, `Finished` |

### `EmancipatorClubDataMessage` — `SubscribeClubData`

| Property | Notes |
|----------|-------|
| `IsFullParameters` | Full ZMQ ClubDataParameters vs compact notification |
| `ValidClubParams` | |
| `AttackAngleDeg`, `ClubPathDeg`, `ClubSpeedMph` | |
| `ClubDataEstType`, `ClubDataNumGsObs`, `ClubDataProjError` | Estimation metadata |
| `OriginLabel` | Optional wire-channel label |

### `EmancipatorShotTriggeredMessage` — `SubscribeShotTriggered`

Earliest post-impact signal (ZMQ ShotTriggered). Base fields only (`Source`, `TimestampUtc`).

### `EmancipatorBatteryMessage` — `SubscribeBattery`

| Property | Type |
|----------|------|
| `Percentage` | `int` |
| `IsCharging` | `bool` |

### `EmancipatorCameraStreamStartedMessage` / `Stopped`

**Started:** `CameraId`, `Url` (RTSP), `Width`, `Height`, `Fps`  
**Stopped:** `CameraId`

### `EmancipatorHittingAreaMessage` — `SubscribeHittingArea`

Alignment / hitting-area geometry: optional `AlignmentX1`/`X2`, rectangle corners `Rx*`/`Ry*`, ground-space `GsRx*`/`GsRy*`, and `TiltAngleStatus` / `TiltAngleStatusScore`.

### `EmancipatorReplayReadyMessage` — `SubscribeReplayReady`

Local swing/impact replay after download:

| Property | Description |
|----------|-------------|
| `LocalFilePath` | Path on disk (MP4) |
| `DeviceFilePath` | Device-side path |
| `Fps`, `ShotFrame` | Timing |
| `ImpactClipPath`, `ImpactTimeSeconds` | Optional impact clip |

### `EmancipatorReplayBundleReadyMessage` — `SubscribeReplayBundleReady`

RIFF zip replay bundle: `LocalFilePath`, `DeviceFilePath`.

### `EmancipatorDeviceEventMessage` — `SubscribeDeviceEvent`

Catch-all envelope. Prefer typed subscriptions when available; use this for forward-compatible unknown events.

| Property | Description |
|----------|-------------|
| `EventName` | |
| `EventId`, `EventNumber` | |
| `DataJson` | Optional raw JSON fragment; may be null |

### `EmancipatorSessionChangedMessage` — `SubscribeSessionChanged`

| Property | Description |
|----------|-------------|
| `State` | `SessionState`: `Connected`, `Disconnected`, `Armed`, `Disarmed` |
| `EventName`, `EventId` | Underlying device event |

### `EmancipatorPuttMessage` — `SubscribePutt`

OpenCV putting-camera putt (`Source` is typically `Putting`):

| Property | Unit |
|----------|------|
| `BallSpeedMph` | mph |
| `LaunchDirectionDegrees` | degrees (HLA) |
| `TotalSpin` | GSPro-compatible spin units |
| `DistanceMm` | mm |
| `TimeElapsedSeconds` | seconds |

### `EmancipatorPuttingLockMessage` — `SubscribePuttingLock`

| Property | Description |
|----------|-------------|
| `Locked` | Ball lock in the yellow start zone |

---

## Enums & well-known ids

### `MessageSource`

`Bluetooth` | `Zmq` | `Putting`

### `SessionState`

`Connected` | `Disconnected` | `Armed` | `Disarmed`

### `WellKnownPlugins`

Stable ids for first-party plugins shipped with Emancipator:

| Constant | Value |
|----------|-------|
| `PuttingSimulatorId` | `com.tinkerisland.emancipator.putting-simulator` |
| `PuttingSimulatorPanelId` | `simulator` |

Third-party plugins should use their own reverse-DNS ids and must not collide with these.

---

## Lifecycle checklist

1. Host discovers DLL → creates plugin via parameterless ctor.
2. Host builds `IPluginContext` (bus, logger, data dir, UI registry/messenger).
3. `Initialize(context)` — subscribe, `RegisterPanel`, set UI message handlers.
4. Events flow on device threads → your handlers.
5. `Shutdown()` — dispose subscriptions, flush files, clear state.

---

## Security / boundaries

- Plugins share the app process. Keep handlers short; offload heavy work.
- Do not reference or call into Core/App internals — **PluginContracts only**.
- No device command APIs on `IPluginContext`.
- UI pages are static assets + optional host messages; they cannot invoke device commands.
- Load path is fixed under `Plugins/`; arbitrary paths are not supported.
