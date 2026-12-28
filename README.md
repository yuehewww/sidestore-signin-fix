# SideStore & LiveContainer+SideStore sign-in fixes

Minimal, **zero-UI** patch repository and GitHub Actions workflow producing both:
- `SideStore.ipa` (standalone)
- `LiveContainer+SideStore.ipa` (bundled)

## Changes (no UI/copy edits, no local loopback edits)
- **`-20970`:** sends `capp: "Xcode"`, `X-Apple-Client-App-Name: Xcode`, and `X-Apple-I-Client-Bundle-Id: com.apple.dt.Xcode`.
- **`HTTP 503`:** defaults to `<Mac OS X;...>`, normalizes saved `<macOS;` overrides, and aligns `User-Agent`.
- **`-29004`:** clears `Keychain.identifier` with `adi.pb` on reset (without changing alert text), uses placeholder setup serial `C02000000000` when unset (auto-drops if refused), and runs silent background failover across fresh identities and Mac Anisette servers (stopping immediately on wrong password, `-20970`, `429`, rate limits, or cancel).
- **`401` / `-45063` / v1 fallback:** defaults `useOnDeviceAnisette` to `false` and removes silent `/v3/get_headers` → `/v1` fallback.

## Upstream commits pinned
- `LiveContainer/SideStore`: `6c257acf15ef95a47759aaf4ff73819d5305d03a`
- `SideStore/SideSign` (submodule): `752d1ef602aa792a432ffa1e71646dc1ecf7363c`
- `LiveContainer/LiveContainer`: `8db91242de6e8aba139bbb97dcd897dc7ea6294b`

## Credits & disclaimer
- Retry rules ported from [BariStore](https://github.com/barismd/BariStore) (MIT, see `LICENSE-BariStore`).
- Unofficial build; not affiliated with or supported by SideStore, LiveContainer, or BariStore.
- Do **not** submit AI-assisted PRs using these patches to `SideStore/SideStore` (respect its `AGENTS.md`).
- Switch back to official releases once upstream ships a fix.
