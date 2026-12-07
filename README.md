# 词屿 WordIsle · Android 客户端（Kotlin + Jetpack Compose）

原生 Kotlin + Jetpack Compose 打造的词屿离线英语学习客户端，支持与 Windows PC 版词屿 v4.0 在同一局域网下**零云端、端到端 TLS 指纹加密**双向同步与**扫码一键迁移账号与词库**。

<!-- closed-source release page -->
> [!IMPORTANT]
> **本仓库是闭源（专有）软件的发布与下载页**，仅包含 README、许可协议与下载页（index.html），**不提供源代码，也不在任何公开渠道提供源码**。
> 仅许可免费下载与使用；禁止复制、修改、再分发及商业使用。条款见 [LICENSE](LICENSE)。

## 下载

最新版本 **v4.0.0-android**（2026-12-06）· [全部历史版本](https://github.com/1752370874-blip/wordisle-android/releases)

| 文件 | 大小 | 下载 |
| :-- | --: | :-- |
| `WordIsle-v4.0.0-android.apk` | 40.4 MB | [下载](https://github.com/1752370874-blip/wordisle-android/releases/download/v4.0.0-android/WordIsle-v4.0.0-android.apk) |

<sub>下载页：<https://1752370874-blip.github.io/wordisle-android/></sub>

---
## 核心特性

- **120Hz 液态玻璃动效**：内置晨曦琉璃 / 星夜极光双主题、二阶物理弹簧底部悬浮胶囊导航栏（`LiquidGlassBottomDock`）与风吹尘土消散 Canvas 粒子（`DustDissolveOverlay`）。
- **FSRS-4.5 零偏差对齐**：`FsrsScheduler.kt` 与 PC 端 `review-curve.js` 逐公式一致，附带 `FsrsGoldenVectorTest.kt` 黄金测试向量验证。
- **扫码一键迁移电脑账号与词库**：通过 CameraX + MLKit 扫描 PC 端设置页二维码，校验 SHA-256 证书指纹与 HMAC 配对码后，一键迁移加密账号资料、FSRS 学习进度、已选词书与自定义词库至本地 Room + SQLite FTS 索引库。
- **离线极速查词 & 双向无损合流**：基于 Room FTS 虚拟表毫秒查词；双端断网独立背词后，连回同一 Wi-Fi 通过 mDNS 自动发现或一键点击，完成 Op-Log 重放 + `daysByDevice` G-Counter 双向无损合并。


## 与电脑端联调步骤

1. 启动 Windows 版词屿（`WordIsle.exe`），登录账号。
2. 进入 **设置 → 手机局域网同步（Android）**，点击 **开启局域网同步**（首次弹出 Windows 防火墙提示时勾选“专用网络”放行）。
3. 打开手机端词屿 Android App → 底部「同步」→ 点击 **扫描电脑端同步二维码**，自动完成 TLS 指纹校验、配对与账号/词库一键迁移。
4. 后续在地铁或离线环境用手机背词，回到同一 Wi-Fi 后点击 **双向同步** 即可秒级无损合并回电脑。

---

## 许可

专有软件许可协议（EULA）：**仅许可免费下载与使用**，禁止复制、修改、再分发及商业使用。完整条款见 [LICENSE](LICENSE)。

© 2026 1752370874-blip（岁月在天河）。保留所有权利。
