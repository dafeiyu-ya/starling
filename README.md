# Starling 中文汉化版（Android）

**Starling 中文汉化版**是基于 [Starling](https://github.com/starling-client/starling)（[Sunrise](https://github.com/sunrise-org/sunrise) —— 使用 Rust 原生重写的 *Minecraft: Java Edition 26.3* 的 Android 移植版）维护的全量简体中文化发行版与独立模组生态。

> 本项目并非 Minecraft 官方产品，未获 Mojang 或 Microsoft 批准或关联。APK 中不包含任何 Minecraft 游戏代码或资产，游玩需使用你合法拥有的 Minecraft: Java Edition 26.3 文件。

---

## 三仓库生态架构

本项目采用清晰解耦的三仓库架构（全部托管于 `dafeiyu-ya`）：

| 仓库 | 定位与职责 |
| --- | --- |
| **[dafeiyu-ya/starling](https://github.com/dafeiyu-ya/starling)**（本仓库） | **纯净汉化版客户端与启动器本体**：负责全量简体中文化、系统 CJK 字体回退、自有正式版签名 APK 自动构建与游戏内更新发布 |
| **[dafeiyu-ya/starling-mod-builds](https://github.com/dafeiyu-ya/starling-mod-builds)** | **专属云端原生模组编译服务**：基于 Cloudflare Workers + GitHub Actions（Compile v2），为本汉化版 APK 提供免费按需云端 `.smod` → `.so` 编译与缓存托管 |
| **[dafeiyu-ya/starling-mods](https://github.com/dafeiyu-ya/starling-mods)** | **独立模组源码与 `.smod` 发布库**：存放自研原生模组（如「粒子拼图投影仪」），独立打包 `.smod`，可自由分享给本汉化版及官方原版 Starling / 桌面端 Sunrise 玩家 |

---

## 本汉化版特性

1. **全链路简体中文化**
   - **Android 启动器（`ha_launcher`）全汉化**：首页、安装准备进度、实例管理、模组/光影/资源包目录、已安装内容、内置文件管理器、账号登录（Microsoft / Ely.by / 离线）、皮肤与披风工坊、外观主题与全部启动器设置页。
   - **启动器与触控 UI 中文字体回退**：为 [android_control_theme.rs](crates/sunrise-client/src/android_control_theme.rs) 接入 Android 系统 CJK 字体回退（优先 `NotoSansCJK-Regular.ttc` 简体字形，兼容国产 ROM 常见系统字体）并修复无空格中文自动断行边界。
   - **自定义触控编辑器与控制中心全汉化**：MCPE / GoyControl 设置、布局编辑器、属性检查器、按键绑定面板、预设管理与屏幕键盘。
   - **Android 原生诊断页与系统弹窗双语资源**：提供完整的 `values-zh-rCN/` 资源，覆盖启动恢复、诊断日志、权限申请、第三方构建服务器与文件导入提示。
   - **游戏内全量简体中文语言文件（1,850+ 条）**：完整覆盖 `starling-platform`、`sunrise-client`、内置 `JEI`、`sunrise-controllers`、`sunrise-inventory` 等全部内置模块。
2. **独立生态闭环**
   - 游戏内更新检测指向 `dafeiyu-ya/starling`；
   - 原生模组编译商店指向 `dafeiyu-ya/starling-mod-builds`；
   - 默认构建服务器地址由本仓库 [packaging/android/build-server.txt](packaging/android/build-server.txt) 动态下发，无需重新编译 APK 即可随时更新 Worker 域名。

---

## 下载与安装

1. 前往本仓库的 **[Releases](https://github.com/dafeiyu-ya/starling/releases)** 或最新绿色 **[Actions](https://github.com/dafeiyu-ya/starling/actions/workflows/android.yml)** 页面的 **Artifacts** 下载 `starling-*-arm64-v8a.apk`。
2. **首次安装提示**：本发行版使用独立正式版签名密钥（包名 `io.github.juanluci.starling`）。若手机已安装官方原版 Starling，请先卸载原版后再安装（共享目录 `Starling/` 下的存档、资源包与光影包不会丢失）；后续本仓库新版本均可直接覆盖更新。
3. **系统要求**：Android 8.0 及以上，64 位 ARM 设备（如需 `armeabi-v7a` / `x86` / `x86_64`，可在 Actions 手动触发勾选 `all_abis`），约 2 GB 可用存储空间。

---

## 云端自动编译（GitHub Actions）

本仓库通过 [.github/workflows/android.yml](.github/workflows/android.yml) 自动编译正式版签名 APK：

- **仓库 Secrets 要求**：`STARLING_KEYSTORE_BASE64`、`STARLING_KEY_ALIAS`、`STARLING_STORE_PASSWORD`、`STARLING_KEY_PASSWORD`。
- **触发方式**：
  - 推送至 `starling` / `main` 分支：默认编译 `arm64-v8a` 正式版签名 APK 并上传 Artifact；
  - 推送 `v*` 标签（如 `v0.9.4-cn`）：自动编译并发布正式 GitHub Release（含 `StarlingVisuals.zip`）；
  - 手动点击 **Run workflow**：支持勾选 `all_abis` 一次性编出全部 4 种架构，或勾选 `preview_build` 构建共存测试版。

---

## 许可与致谢

本项目基于 [Starling](https://github.com/starling-client/starling)（由 JuanLuci 与 Vasysik 共同创立）与 [Sunrise](https://github.com/sunrise-org/sunrise)（基于 Ludovic Marie 的 Horizon）构建，遵循原有 [PolyForm Shield + Sunrise Additional Terms](LICENSE) 及 [MIT](LICENSES/MIT-Horizon.txt) 开源协议。详见 [LICENSING.md](LICENSING.md) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
