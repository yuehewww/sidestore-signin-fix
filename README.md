# SideStore & LiveContainer+SideStore Sign-In Fixes

**[English](#english) · [简体中文](#简体中文)** · [Releases / 下载页面](https://github.com/yuehewww/sidestore-signin-fix/releases/latest) · [YouTube 频道（小白工具间）](https://www.youtube.com/channel/UCfG7oJEPhSaCRJMT2YPGt6g)

---

## English

Minimal, **zero-UI** patch repository and GitHub Actions workflow producing both:
- `SideStore.ipa` (standalone)
- `LiveContainer+SideStore.ipa` (bundled)

Download prebuilt IPAs from [Releases](https://github.com/yuehewww/sidestore-signin-fix/releases/latest) (verify with `SHA256SUMS.txt`), or fork this repository and run **Actions → Build SideStore and LiveContainer+SideStore**.

### Changes (no UI/copy edits, no local loopback edits)
- **`-20970`:** sends `capp: "Xcode"`, `X-Apple-Client-App-Name: Xcode`, and `X-Apple-I-Client-Bundle-Id: com.apple.dt.Xcode` on GrandSlam auth requests (`init` / `complete`).
- **`HTTP 503`:** defaults to `<Mac OS X;...>`, normalizes saved `<macOS;` overrides, and aligns `User-Agent`.
- **`-29004`:** clears `Keychain.identifier` with `adi.pb` on reset (without changing alert text), uses placeholder setup serial `C02000000000` when unset (auto-drops after 2 refusals or setup 4xx), ignores stale custom `Device Identifier` on retry attempts, and runs silent background failover across fresh identities and Mac Anisette servers (stopping immediately on wrong password, `-20970`, `429`, rate limits, or cancel).
- **`401` / `-45063` / v1 fallback:** defaults `useOnDeviceAnisette` to `false` and removes silent `/v3/get_headers` → `/v1` fallback.

### Upstream commits pinned
- `LiveContainer/SideStore`: `6c257acf15ef95a47759aaf4ff73819d5305d03a`
- `SideStore/SideSign` (submodule): `752d1ef602aa792a432ffa1e71646dc1ecf7363c`
- `LiveContainer/LiveContainer`: `8db91242de6e8aba139bbb97dcd897dc7ea6294b`

### Tutorials & updates
- YouTube Channel (**小白工具间**): https://www.youtube.com/channel/UCfG7oJEPhSaCRJMT2YPGt6g

### Credits & disclaimer
- Retry rules ported from [BariStore](https://github.com/barismd/BariStore) (MIT, see `LICENSE-BariStore`).
- Unofficial build; not affiliated with or supported by SideStore, LiveContainer, or BariStore.
- Do **not** submit AI-assisted PRs using these patches to `SideStore/SideStore` (respect its `AGENTS.md`).
- Switch back to official releases once upstream ships a fix.

---

## 简体中文

极简、**零界面改动**的补丁仓库与 GitHub Actions 自动编译工作流，同时构建并发布以下两个安装包：
- `SideStore.ipa`（独立版）
- `LiveContainer+SideStore.ipa`（二合一组合版）

可前往 [Releases 下载页](https://github.com/yuehewww/sidestore-signin-fix/releases/latest) 直接下载（建议用 `SHA256SUMS.txt` 核对校验码），也可以自行 Fork 本仓库，在 **Actions → Build SideStore and LiveContainer+SideStore** 云端构建。

### 修复内容（不增删按钮、不改文案/弹窗、不动本地回环）
- **`-20970`：** 在 GrandSlam 登录请求（`init` / `complete`）中按 Xcode 规范补齐 `capp: "Xcode"`、`X-Apple-Client-App-Name: Xcode` 和 `X-Apple-I-Client-Bundle-Id: com.apple.dt.Xcode`。
- **`HTTP 503`：** 默认 `Client Info` 改为带空格的 `<Mac OS X;...>`，自动修正旧缓存里的 `<macOS;`，并对齐 `User-Agent`。
- **`-29004`：** 重置时同步清空 `Keychain.identifier` 和 `adi.pb`（不改弹窗文案）；新建身份且未手填序列号时临时发送占位序列号 `C02000000000`（被拒 2 次或 setup 报 4xx 自动退回）；后台静默换新 UUID 与健康 Mac Anisette 节点重试（重试时忽略旧的自定义 `Device Identifier`），遇到真密码错误、`-20970`、`429` 限流或取消时立刻停止。
- **`401` / `-45063` / 旧版回退：** 默认将 `useOnDeviceAnisette` 设为 `false`，并移除 `/v3/get_headers` 失败后静默回退到旧版 `/v1` 的逻辑。

### 锁定的上游 commit
- `LiveContainer/SideStore`：`6c257acf15ef95a47759aaf4ff73819d5305d03a`
- `SideStore/SideSign`（子模块）：`752d1ef602aa792a432ffa1e71646dc1ecf7363c`
- `LiveContainer/LiveContainer`：`8db91242de6e8aba139bbb97dcd897dc7ea6294b`

### 视频教程与频道
- YouTube 频道（**小白工具间**）：https://www.youtube.com/channel/UCfG7oJEPhSaCRJMT2YPGt6g

### 致谢与免责声明
- 后台重试规则移植自 [BariStore](https://github.com/barismd/BariStore)（MIT 许可，见 `LICENSE-BariStore`）。
- 非官方临时构建，与 SideStore、LiveContainer、BariStore 官方团队无关，也不受其支持。
- 请**不要**拿这些补丁去给 `SideStore/SideStore` 提交 AI 辅助的 PR（请尊重其 `AGENTS.md` 规范）。
- 官方合并修复发版后，请及时切回官方版本。
