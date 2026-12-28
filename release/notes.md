Unofficial builds of **SideStore** (`SideStore.ipa`) and **LiveContainer + SideStore** (`LiveContainer+SideStore.ipa`) with minimal, zero-UI sign-in defect fixes.

### Fixes included
- **`-20970` (Xcode app identity):** adds `capp: "Xcode"`, `X-Apple-Client-App-Name: Xcode`, and `X-Apple-I-Client-Bundle-Id: com.apple.dt.Xcode` on GrandSlam auth requests (`init` / `complete`).
- **`HTTP 503`:** changes default `Client Info` from `<macOS;...>` to `<Mac OS X;...>`, normalizes legacy cached `<macOS;` overrides, and sends matching `User-Agent`.
- **`-29004` (`possible environment mismatch`):** clears `identifier` together with `adi.pb` when resetting sign-in data (logic from PR `#1841`, no UI copy change), sends placeholder setup serial `C02000000000` only during new-identity provisioning when unset (drops it after 2 refusals or setup 4xx), and silently retries with fresh identities / healthy Mac Anisette servers while ignoring stale custom `Device Identifier` on retry attempts.
- **`401` / `-45063` / session drop:** changes `useOnDeviceAnisette` default from `true` to `false` and removes silent fallback from `/v3/get_headers` to legacy `/v1`.
- **Account safety:** stops immediately on wrong password, `-20970`, `429`, `-22411`, `-21668`, `-20102`, or cancellation.

### Deliberately unchanged
- Zero UI changes: no added/removed buttons, no edited alerts or copy.
- No local loopback / `EMProxy` / `WireGuard` changes.

### Before installing
- Unofficial community patch build; not supported by SideStore, LiveContainer, or BariStore teams.
- Both IPAs are built by GitHub Actions directly from the pinned upstream commits in `.github/workflows/build.yml` and the diffs in `patches/`.
- Verify downloads against `SHA256SUMS.txt`. Switch back to official releases once upstream fixes land.
