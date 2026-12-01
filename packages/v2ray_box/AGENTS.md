# v2ray_box — native plugin conventions

Local fork of the v2ray_box plugin. Provides the `v2ray_box` and `secure_vpn/credentials` method channels and spawns the core binaries on desktop.

## Platform parity (critical)

The method channel contract is defined in `lib/v2ray_box_method_channel.dart` and `lib/v2ray_box_platform_interface.dart`. **Any change to a method channel must be implemented on all platforms:**

- `windows/` — C++ (`v2ray_box_plugin.cpp`)
- `linux/` — C++ (`v2ray_box_plugin.cc`)
- `macos/` — Swift (`Classes/V2rayBoxPlugin.swift`)
- `ios/` — Swift (`Classes/V2rayBoxPlugin.swift`, `PacketTunnel/`)
- `android/` — Kotlin (`V2rayBoxPlugin.kt`)

## Careful areas

- **`kill_switch`** and **`system_proxy`** are stateful and implemented per-platform (`windows/system_proxy.cpp`, `linux/system_proxy.cc`, `linux/kill_switch.cc`, Swift `killSwitchMode`). Changes must preserve parity and clean-up-on-disconnect behavior.
- `lib/v2ray_box_method_channel.dart` — the Dart side of the channel; keep method names/args in sync with every platform.

## Desktop plugin

Key files (Linux/Windows):
- `desktop_core.{cc,h}` / `desktop_core.{cpp,h}` — `FindBinary`, `Start`/`Stop`, geo asset copy, stderr capture
- `system_proxy.{cc,cpp,h}` — GNOME GSettings (Linux) / registry + WinINet (Windows)
- `kill_switch.{cc,h}` — firewall rules (Linux)

Binary discovery order:

1. Env `V2RAY_BOX_XRAY_PATH` / `V2RAY_BOX_SINGBOX_PATH`
2. `{exe_dir}/lib/resources/{xray,sing-box}` ← Flutter bundle layout
3. `~/.local/share/v2ray_box/cores/`

Runtime dirs (Linux): work `~/.local/share/v2ray_box/`; config `profiles/active_config.json`; geo `assets/{geoip,geosite}.dat`.

## After changes

Rebuild — hot reload does **not** apply to native code:

```bash
cd secure_vpn_client && flutter run -d linux
```

## Error reporting

`Start()` returns stderr text on failure; the plugin maps it to a `START_ERROR` PlatformException.
