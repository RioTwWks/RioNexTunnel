# secure_vpn_client — Dart / Flutter conventions

App code lives in this directory. Native plugin code lives in `../packages/v2ray_box/` (see its own `AGENTS.md`).

## Structure

- `lib/services/vpn_service.dart` — connect/disconnect orchestration
- `lib/utils/config_parser.dart` — subscription normalization, secure inbound injection
- `lib/utils/link_config_builder.dart` — share-link → JSON
- `lib/providers/vpn_providers.dart` — Riverpod; persist profiles in SharedPreferences

## Patterns

- Use `ConfigParserException` for config errors; `StateError` in `VpnService` for runtime failures.
- Engine switch: disconnect first (`VpnService.setEngine`).
- Subscription fetch **must** use engine-specific User-Agent in `ConfigParser.parseFromUrl`.

## Security (config & credentials)

`ConfigParser.validateSecure()` rejects: SOCKS on non-`127.0.0.1`, port `7890`, missing password auth.

Credential lifecycle:

1. `CredentialService.generate()` on connect.
2. `MethodChannel('secure_vpn/credentials').setSessionCredentials`.
3. Native sets env vars (Linux) or injects into config (Android).
4. `clearSessionCredentials` + `CredentialService.clear()` on disconnect.
5. `wipe_sensitive_files()` removes `active_config.json`.

## Subscriptions

Panels return **different bodies per User-Agent**. Never use the default Dart `http` UA.

| Engine | User-Agent | Response shape |
|--------|------------|----------------|
| xray | `v2rayNG/1.8.29` | JSON array of xray configs |
| singbox | `sing-box` | Base64 → newline-separated links |

Always send `Accept-Encoding: identity`.

Normalization pipeline: base64 decode → v2rayNG array (skip decoys) / single JSON / link list → select by `serverIndex`.

- Auto best server: `SubscriptionLatencyProbe` (core HTTP delay on Android/Linux; TCP RTT elsewhere).
- Auto engine: `EngineAutoSelector` (availability → subscription format → connect fallback). Manual preference disables fallback.
- Post-processing `injectSecureSocksInbound`: xray rewrites the `proxy` outbound tag and drops `api` rules; sing-box migrates legacy DNS; desktop `proxyOnly` strips all inbounds and adds secure SOCKS only.

## Tests required when touching

- `test/config_parser_test.dart` — injection, subscription, proxyOnly, DNS migration
- `test/security_test.dart` — no 7890, 127.0.0.1 bind
- `test/credential_service_test.dart` — credential generation
- `test/l10n_smoke_test.dart` — EN/RU ARB keys

## Style

- `dart format`; 80-char line length.
- Minimal diffs; no unrelated refactors.
- Full imports in snippets.
