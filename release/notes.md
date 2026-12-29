**[English](#english) · [简体中文](#简体中文)** · YouTube: [小白工具间](https://www.youtube.com/channel/UCfG7oJEPhSaCRJMT2YPGt6g)

---

## English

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
- Video tutorials & updates: [小白工具间 (YouTube)](https://www.youtube.com/channel/UCfG7oJEPhSaCRJMT2YPGt6g)

---

## 简体中文

非官方的 **SideStore** 独立版（`SideStore.ipa`）与 **LiveContainer + SideStore** 二合一版（`LiveContainer+SideStore.ipa`）构建，仅包含极简、零界面改动的登录缺陷修复。

### 包含修复
- **`-20970`（Xcode 客户端身份）：** 在 GrandSlam 登录请求（`init` / `complete`）中补齐 `capp: "Xcode"`、`X-Apple-Client-App-Name: Xcode`、`X-Apple-I-Client-Bundle-Id: com.apple.dt.Xcode`。
- **`HTTP 503`：** 默认 `Client Info` 由 `<macOS;...>` 改为带空格的 `<Mac OS X;...>`，自动修正旧缓存 `<macOS;`，并对齐 `User-Agent`。
- **`-29004`（`possible environment mismatch`）：** 重置登录数据时同步清空 `identifier` 与 `adi.pb`（仅取 PR `#1841` 逻辑，不改弹窗文案）；新建身份且未手填序列号时临时发送占位序列号 `C02000000000`（被拒 2 次或 setup 报 4xx 自动退回）；后台静默换新身份与健康 Mac Anisette 节点重试（重试时忽略旧自定义 `Device Identifier`）。
- **`401` / `-45063` / 掉登录：** 将 `useOnDeviceAnisette` 默认值从 `true` 改为 `false`，并移除 `/v3/get_headers` 失败后静默回退旧版 `/v1` 的逻辑。
- **防锁号保护：** 遇到真密码错误、`-20970`、`429`、`-22411`、`-21668`、`-20102` 或取消时立刻停止重试。

### 明确未改动
- 零 UI 改动：未增删任何按钮，未修改弹窗或界面文案。
- 未改动任何本地回环 / `EMProxy` / `WireGuard` 功能。

### 安装前提醒
- 非官方临时补丁构建，与 SideStore、LiveContainer、BariStore 官方团队无关，也不受其支持。
- 两个 IPA 均由 GitHub Actions 直接从 `.github/workflows/build.yml` 锁定的上游 commit 和 `patches/` 补丁编译产出。
- 下载后请用 `SHA256SUMS.txt` 核对校验码；官方合并发版后请及时切回官方版本。
- 视频教程与更新：[小白工具间（YouTube 频道）](https://www.youtube.com/channel/UCfG7oJEPhSaCRJMT2YPGt6g)
