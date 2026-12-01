# RioNexTunnel

RIO — Reliable Internet Overlay. Flutter VPN client using Xray-core and sing-box with dynamic SOCKS5 authentication.

## Repository layout

```
RioNexTunnel/
├── secure_vpn_client/          # Flutter app (run flutter commands from here)
│   ├── lib/
│   │   ├── services/           # VpnService, CredentialService, panel
│   │   ├── utils/              # ConfigParser, LinkConfigBuilder, crypto
│   │   ├── models/             # Profile, VpnEngine, Credentials
│   │   ├── providers/          # Riverpod state
│   │   ├── screens/            # Home, Config, Settings
│   │   ├── widgets/
│   │   └── l10n/               # app_en.arb, app_ru.arb
│   ├── test/                   # unit + widget tests
│   ├── integration_test/
│   └── linux/runner/resources/ # xray, sing-box, geoip.dat, geosite.dat (gitignored)
├── packages/v2ray_box/         # local fork — platform channels + native cores
│   ├── lib/                    # v2ray_box_method_channel.dart, platform interface
│   ├── linux/ windows/         # desktop plugin (proxy mode, C++)
│   ├── macos/ ios/             # Swift + PacketTunnel
│   └── android/
├── scripts/                    # fetch_cores.sh, security_probe.sh, sync_v2ray_box.sh, signing, release
├── docs/                       # bilingual docs: en/, ru/
│   └── agent/                  # architecture, troubleshooting, workflows, tasks
└── extensions/                 # secure-vpn-proxy-auth browser extension
```

## Golden rules (never break)

1. **SOCKS5 always requires auth** on `127.0.0.1` only — never `0.0.0.0`, never unauthenticated port `7890`.
2. **Credentials are per-session** — generate on connect, wipe on disconnect; never log or persist.
3. **Desktop = proxy mode**, not full TUN VPN (Linux/Windows/macOS use `VpnMode.proxy`). On Linux, **Connected** routes browser traffic via authenticated HTTP proxy (`127.0.0.1:1081`); install the browser extension (`extensions/secure-vpn-proxy-auth/`) for auto proxy-auth.
4. **Do not commit core binaries or signing keys.** Core binaries and geo assets are fetched via `scripts/fetch_cores.sh` into `secure_vpn_client/linux/runner/resources/` (gitignored). Never commit `android/key.properties`, `*.jks`, `*.key`, `.env`, or `credentials.json`.
5. **Edit the local fork** at `packages/v2ray_box/`, not pub.dev cache or `build/` symlinks.

## Security requirements

- No open SOCKS5 proxy on localhost without authentication.
- Per-session random username/password for SOCKS5 (dynamic credentials).
- Never hardcode or log credentials.
- Destroy credentials after VPN stop.
- All local proxy listeners bind to `127.0.0.1` and require authentication.
- Split tunneling only with proper isolation (no bypass via localhost scanning).

## Architecture

- Core engines: Xray-core and sing-box, switchable at runtime.
- Flutter UI communicates with native engines via platform channels (v2ray_box).
- Desktop (Linux/Windows/macOS) runs in proxy mode; mobile (Android/iOS) in TUN/VPN mode.
- Optional RioNexGate panel integration is additive and opt-in.

## Coding guidelines

- Follow the effective Dart style guide (80-char lines).
- State management: Riverpod.
- Write unit tests for credential generation and validation.
- Document platform-specific code.

## AI assistance preferences

- Provide code snippets with full imports.
- Highlight security implications when explaining.
- Prefer solutions using the `v2ray_box` plugin as the baseline.
- For Xray/sing-box config JSON, include an `inbounds` section with `auth: "password"` and dynamic credentials.
- For native integration, pass credentials from Dart to the core via stdin or environment variables.

## Known vulnerability context

March 2026: widespread vulnerability in Hiddify, v2rayNG, Happ, etc. due to an unauthenticated local SOCKS5 proxy (port 7890). Any app could read the real IP and configs. This project must stay immune: never listen on `0.0.0.0`, always require auth, rotate credentials per session.

## Primary code paths

| Flow | Entry | Notes |
|------|-------|-------|
| Connect | `VpnService.connect()` | `resolveProfileConfig` → `injectSecureSocksInbound` → `connectWithJson` |
| Subscription | `ConfigParser.parseFromUrl()` | engine-specific User-Agent |
| Config link | `LinkConfigBuilder.buildFromLink()` | `vless://`, `trojan://`, etc. |
| Credentials | `CredentialService` + channel `secure_vpn/credentials` | native side reads env vars on Linux |
| Desktop core | `packages/v2ray_box/linux|windows/desktop_core.*` | spawns xray/sing-box subprocess |

## Localization sync

User-facing strings live in `secure_vpn_client/lib/l10n/app_en.arb` (template) and `app_ru.arb`. Keep keys in sync across both files. Regenerate with `scripts/gen_l10n_arb.py` and verify both locales with `secure_vpn_client/test/l10n_smoke_test.dart`.

## Common commands

```bash
# From repo root
./scripts/fetch_cores.sh          # download xray/sing-box + geo assets

# From secure_vpn_client/
flutter pub get
flutter analyze
flutter test
flutter run -d linux              # full restart after native plugin changes
flutter build linux --debug
```

## When changing…

| Area | Also update | Verify |
|------|-------------|--------|
| Config injection | `test/config_parser_test.dart`, `test/security_test.dart` | `flutter test` |
| Native plugin | rebuild app (not hot reload) | connect matrix |
| v2ray_box fork | `scripts/sync_v2ray_box.sh` if syncing upstream | platform smoke test |
| Subscription parsing | `test/config_parser_test.dart` | real subscription URL + config link |
| User-facing strings | `app_en.arb` + `app_ru.arb` | `gen_l10n_arb.py` + `l10n_smoke_test.dart` |

## Platform status

| Platform | Mode | Status |
|----------|------|--------|
| Linux | Proxy or VPN (TUN) | Proxy verified; VPN needs `CAP_NET_ADMIN` |
| Android | VPN | implemented; device test |
| iOS | VPN | implemented; device test |
| Windows | Proxy or VPN (TUN) | Proxy implemented; VPN needs Administrator |
| macOS | Proxy or VPN (TUN) | Proxy + browser helper; VPN needs elevated privileges |

## Related docs

- `docs/agent/architecture.md` — components and data flow
- `docs/agent/troubleshooting.md` — fixed bugs and diagnostic patterns
- `docs/agent/workflows.md` — build, test, debug checklists
- `docs/agent/tasks.md` — completed work + backlog
- `docs/README.md` — bilingual user docs index (`docs/en/`, `docs/ru/`)
- `secure_vpn_client/AGENTS.md` — Dart/Flutter conventions
- `packages/v2ray_box/AGENTS.md` — native plugin conventions
