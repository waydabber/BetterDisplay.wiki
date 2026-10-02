> [!IMPORTANT]
> This **legacy wiki article** is no longer maintained, may contain outdated information and will be phased out.
>
> For current information on this topic, please read the **[Free and Pro features](https://betterdisplay.pro/guide/licensing/free-and-pro-features/)** article in the **BetterDisplay Guide**.

---

This page compares prominent features of [BetterDisplay](https://betterdisplay.pro), [MonitorControl](https://github.com/MonitorControl/MonitorControl), and [m1ddc](https://github.com/waydabber/m1ddc). MonitorControl and m1ddc are free, open-source tools to which BetterDisplay’s developer, [@waydabber](https://github.com/waydabber), also contributes.

The comparison focuses on built-in capabilities rather than every configuration or workflow possible through external tools. BetterDisplay entries describe version 5 unless otherwise noted.

## Feature Comparison

- :free: — Available without Pro, including after the trial ends.
- :moneybag: — Requires Pro after the trial ends.
- — — No equivalent built-in feature listed.
- **NEW** — Introduced or substantially expanded in BetterDisplay 5.

Availability depends on the Mac, macOS version, display, and connection. Free use of BetterDisplay is subject to its [license terms](https://github.com/waydabber/BetterDisplay/discussions/739), including the conditions for non-business use.

| Feature | [BetterDisplay](https://betterdisplay.pro) | [MonitorControl](https://github.com/MonitorControl/MonitorControl) | [m1ddc](https://github.com/waydabber/m1ddc) |
| --- | :-: | :-: | :-: |
| **NEW — Expanded compositor filters: sharpening, geometry, and advanced color adjustments** | :moneybag: | — | — |
| **NEW — Custom 3D LUTs for displays and PIP/stream filters** | :moneybag: | — | — |
| **NEW — PIP/stream capture of selected windows or window groups** | :moneybag: | — | — |
| **NEW — Target frame-rate controls for PIP and streaming** | :moneybag: | — | — |
| **NEW — Compositor rendering for Video Filter Windows** | :moneybag: | — | — |
| **NEW — HDMI-CEC TV control, including CLI access** | :free: | — | — |
| **NEW — Built-in console with CLI access and optional app logs** | :free: | — | — |
| **NEW — Per-display actions for connection, disconnection, sleep, and wake events** | :free: | — | — |
| **NEW — Expanded display information and diagnostic reports** | :free: | — | — |
| **NEW — Per-display ambient light readings on supported hardware** | :free: | — | — |
| **NEW — Visual display arrangement with on-screen guides** | :free: [1] | — | — |
| **NEW — Optional sidebar layout and menu bar right-click actions** | :free: | — | — |
| **NEW — Refined OSD styling and Traditional OSD option** | :free: | — | — |
| **NEW — Expanded filter syncing and manual group UI scale matching** | :moneybag: | — | — |
| **NEW — Experimental cursor exclusion from stream target displays** | :moneybag: | — | — |
| Graphical user interface | :free: | :free: | — |
| Multiple brightness-control methods | :free: | :free: | — |
| Color-table XDR/HDR brightness upscaling on Apple Silicon | :moneybag: | — | — |
| Metal XDR/HDR brightness upscaling on Apple Silicon and Intel | :moneybag: | — | — |
| Direct XDR brightness upscaling on supported Apple Silicon configurations | :moneybag: | — | — |
| Native brightness and volume keys | :free: | :free: | — |
| Basic custom keyboard shortcuts | :free: | :free: | — |
| Advanced custom keyboard shortcuts | :moneybag: | — | — |
| Native or custom on-screen displays, depending on macOS version | :free: | :free: | — |
| Brightness output in nits on the OSD | :moneybag: | — | — |
| Software dimming through color tables | :free: | :free: | — |
| Software dimming through overlays | :free: | :free: | — |
| Combined hardware and software dimming | :free: | :free: | — |
| Dimming to black | :free: | :free: | — |
| LG webOS TV control | :free: | — | — |
| Samsung Tizen TV control | :free: | — | — |
| Philips Android TV control | :free: | — | — |
| Yamaha AVR control | :free: | — | — |
| DDC control on supported Apple Silicon connections | :free: | :free: | :free: |
| DDC control on supported Intel connections | :free: | :free: | — |
| DDC through built-in HDMI on M1 Macs and the entry-level M2 Mac mini | :free: | — | — |
| DDC through the 2018 Intel Mac mini’s built-in HDMI port | :free: | — | — |
| DDC brightness control | :free: | :free: | :free: |
| DDC contrast control | :free: | :free: | :free: |
| DDC volume control | :free: | :free: | :free: |
| DDC color-channel gain control | :free: | — | :free: |
| DDC input switching | :free: | — | :free: |
| DDC input customization | :free: | — | — |
| DDC power control | :free: | — | :free: |
| DDC capability detection and automatic configuration | :free: | — | — |
| DisplayLink DDC and color control, where supported | :free: | — | — |
| Standard control integration through scripts, URLs, and notifications | :free: | — | — |
| User-defined custom integration and DDC controls | :moneybag: | — | — |
| Custom scaled-resolution editing | :free: | — | — |
| Flexible HiDPI scaling | :moneybag: | — | — |
| Display connection and disconnection | :moneybag: | — | — |
| Night Shift support for TVs | :free: | — | — |
| Display name overrides | :free: | — | — |
| Native and default resolution overrides | :free: | — | — |
| Virtual screen creation | :free: | — | — |
| Virtual screen association with displays | :free: | — | — |
| Custom virtual screen configurations | :moneybag: | — | — |
| HDR and high-refresh-rate virtual screens on compatible Macs | :moneybag: | — | — |
| Display mode selector | :free: | — | — |
| Refresh rate selector | :free: | — | — |
| Additional and NTSC refresh rates on supported Apple Silicon configurations | :free: | — | — |
| Color mode selection on supported Apple Silicon configurations | :free: | — | — |
| Resolution slider | :free: | — | — |
| Picture-in-picture for physical displays and virtual screens | :moneybag: | — | — |
| Video Filter Windows and full-screen video filters | :moneybag: | — | — |
| Full-screen local streaming | :moneybag: | — | — |
| PIP/stream stretching and positioning | :moneybag: | — | — |
| PIP/stream rotation and portrait Sidecar | :moneybag: | — | — |
| PIP/stream cropping | :moneybag: | — | — |
| Teleprompter mode through stream flipping | :moneybag: | — | — |
| Mirroring configuration and protection | :moneybag: | — | — |
| Software contrast adjustment | :free: | — | — |
| Advanced software color adjustments | :moneybag: | — | — |
| Software color temperature control | :moneybag: | — | — |
| HDR extra-brightness calibration | :moneybag: | — | — |
| Brightness upscaling for compatible third-party HDR displays | :moneybag: | — | — |
| Display configuration protection | :moneybag: | — | — |
| EDID retrieval and export | :free: | — | — |
| EDID overrides on Apple Silicon and Intel | :moneybag: | — | — |
| Color profile and XDR preset selection | :free: | — | — |
| Automatic color profile switching between SDR and HDR | :moneybag: | — | — |
| Forced HDR switching for supported display modes | :moneybag: | — | — |
| Command-line interface | :free: [2] | — | :free: |
| Prevent system sleep while a specified display is connected | :moneybag: | — | — |
| macOS Shortcuts integration through App Intents | :free: [2] | — | — |
| HTTP and custom URL scheme integration | :free: [2] | — | — |
| External HUD and notch-app integration | :free: | — | — |
| Custom display groups | :moneybag: | — | — |
| Basic brightness syncing | :free: | :free: | — |
| Advanced brightness and image-adjustment syncing | :moneybag: | — | — |
| Normalized brightness syncing in nits | :moneybag: | — | — |
| Resolution syncing and UI scale matching | :moneybag: | — | — |
| Adaptive layout protection and advanced layout management | :moneybag: | — | — |
| Open source | — | ✅ | ✅ |

### Notes

1. Visual display arrangement is free. Some advanced grid-snap options require Pro, as do adaptive layout protection and other advanced layout-management features.
2. The CLI, console, HTTP interface, custom URL scheme, and macOS Shortcuts integration are free to access. Operations that control Pro features still require Pro.
3. HDMI-CEC control requires a compatible Apple Silicon Mac, HDMI connection, and CEC-capable device. DDC support also depends on the display and connection; some docks and adapters do not pass DDC commands.
4. The diagnostic reports added in v5 include EDID, DPCD, DSC, HDMI-CEC, and Apple brightness reports, along with display information export. Available data varies by hardware.
5. Native XDR brightness upscaling for macOS 26.2 and earlier is a legacy Pro feature available in compatible older BetterDisplay versions. It is not included in BetterDisplay 5, which requires macOS 26.3 or later.
6. BetterDisplay 5 also expands localization to 38 language and regional variants, including right-to-left interface support for Arabic, Hebrew, and Persian.

## Trying Free Mode During the Pro Trial

The 14-day trial includes all Pro features. To see how BetterDisplay behaves without Pro:

1. Open **Settings** using the gear icon in the app menu.
2. Go to **Application > Advanced Settings & Privacy**.
3. Turn off **Licensing & Pro Features**.

This disables license management and limits the app to free features. Turn the option back on to restore license management and any available trial or activated Pro access.

[Learn more about getting a Pro license](https://github.com/waydabber/BetterDisplay/wiki/Getting-a-Pro-License)