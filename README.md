# 🎬 MediaLib Release Hub

> **MediaLib 私人 4K 蓝光影院生态官方分发中心**
>
> 聚合发布 **MediaLib 服务端（Docker 多架构版）** 与 **MediaLib-Player 跨平台蓝光播放器（PC / Android TV / 芝杜盒子 / 手机）**

MediaLib 是一套面向家庭影音发烧友与 NAS 用户打造的 **服务端 + 多端原生播放器** 一体化私有影院方案：

- **服务端 · MediaLib Server（Docker 多架构）**：部署于 NAS / Linux 服务器，提供 115 官方开放平台防风控 VFS、动态 STRM 媒体库、BDINFO 原盘轨道透视、三段式解耦海报墙、影视专属 AI 智能体、WebUI 管理后台与 HTTP REST / WebDAV / gRPC / SMB 多协议协同。
- **客户端 · MediaLib-Player（自研 C++20 跨平台内核）**：面向 **Windows PC、Android TV、芝杜（Zidoo）蓝光盒子、Android 手机** 提供四套完全独立适配的影院 UI 与统一的 **蓝光原盘（BD-J / HDMV）/ DVD 全菜单、杜比视界（Dolby Vision）及次世代音频源码透传** 播放体验。

---

## 📦 全平台版本与下载矩阵

所有最新安装包与校验文件均统一发布于本仓库 [Releases 页面](https://github.com/zhangqingxi/MediaLib-Release/releases)。

### 1. 服务端：MediaLib Server（Docker 多架构版）

| 部署形态 | 支持架构 | 镜像 / 获取方式 | 适用设备 |
| :--- | :--- | :--- | :--- |
| **Docker 多架构镜像** | `linux/amd64` + `linux/arm64` | `ghcr.io/zhangqingxi/medialib:latest` | 群晖 Synology、威联通 QNAP、飞牛 fnOS、绿联 UGOS、极空间、Unraid、PVE、树莓派及各类 Linux 服务器 |

- 一键编排模板：直接下载本仓库根目录 [`docker-compose.yml`](./docker-compose.yml) 启动。
- 版本标签规范：`ghcr.io/zhangqingxi/medialib:v{ver}`、`latest`、`release`。

---

### 2. 客户端：MediaLib-Player 多端蓝光影院播放器

| 终端平台 | 支持架构 | 发布包文件名 | 核心特性与专属适配 |
| :--- | :--- | :--- | :--- |
| **Windows PC（x64 / amd64）** | `x86_64`（amd64） | `MediaLib-Player-{ver}-windows-x64-portable.zip` | 绿色解压即用；桌面独立外壳、D3D11VA 硬解、DirectComposition 10-bit HDR / 杜比视界 P7 FEL 合成、WASAPI 独占源码透传（TrueHD Atmos / DTS-HD MA）、内置 JRE 17 蓝光原盘全菜单、WebUI 一键拉起直播 |
| **Windows PC（ARM64）** | `arm64` | `MediaLib-Player-{ver}-windows-arm64-portable.zip` | 原生 ARM64 绿色便携版（按需发布；常规版本在 Windows 11 ARM64 上亦可通过系统 Prism 流畅运行 x64 便携版） |
| **Android TV 电视端** | `arm64-v8a` + `armeabi-v7a` | `MediaLib-Player-{ver}-android-universal.apk` | 独立 10 英尺遥控器影院外壳；统一 `1280×720` 逻辑画布、MiniLED 零泛光锐利白框焦点、AudioTrack HDMI/ARC/eARC 源码透传、大屏二维码 / 6 位 PIN 码秒级配对 |
| **芝杜（Zidoo）盒子端** | `armeabi-v7a` + `arm64-v8a` | `MediaLib-Player-{ver}-android-universal.apk` | 完整兼容 32 位与 64 位芝杜固件（Z9X PRO / 8K S928X-K / RTD1619BPD 等）；内嵌双架构 OpenJDK 17 BD-J 运行时，支持 **自研蓝光内核** 与 **芝杜原生播放器** 双引擎切换 |
| **Android 手机端** | `arm64-v8a` + `armeabi-v7a` | `MediaLib-Player-{ver}-android-universal.apk` | 独立竖屏单手触控影院外壳；播控自动横屏 + 可折叠光盘触控方向键、扬声器防误透传与立体声规范降混、**内置「扫一扫」直接给电视/芝杜盒子授权**、兼容 Android 8–17 与 16KB 页对齐 |

> **为什么 Android TV、芝杜盒子、Android 手机共用同一份 Universal APK？**
> - 单份通用 APK 已内置 `arm64-v8a` 与 `armeabi-v7a` 双架构原生播放内核及两套精简 OpenJDK 17 运行时（**纯内置、零外置依赖**），避免用户反复区分盒子是 32 位还是 64 位固件。
> - 安装启动后自动探测设备形态（手机 / Android TV / 芝杜盒子），加载完全独立隔离的三套专属 UI 与交互逻辑，互不混用。

---

## 🚀 服务端 Docker 快速部署（NAS 推荐）

1. 下载本仓库根目录的 [`docker-compose.yml`](./docker-compose.yml) 到 NAS 任意目录（如 `/volume1/docker/medialib`）。
2. 按需修改 `MEDIALIB_PLAY_HOST` 为你的 NAS 局域网地址（例如 `http://192.168.1.100:8360`），然后启动：

```bash
docker compose pull
docker compose up -d
```

3. 浏览器打开 `http://<NAS-IP>:8360` 进入 WebUI 管理后台，完成 115 授权、STRM 目录配置与刮削。

### 端口规划一览

| 端口 | 协议 | 用途说明 |
| :--- | :--- | :--- |
| `8360` | HTTP / WS | WebUI 海报墙、管理控制台、REST API 与 `/api/stream` 高速串流 |
| `8361` | HTTP | 独立 WebDAV 服务（兼容第三方客户端） |
| `8362` | gRPC | MediaLib-Player 四端底层双向协议与播放进度实时同步 |
| `8445` | TCP | 独立 SMB 共享导出服务（便于芝杜/局域网挂载） |
| `18088` | UDP | 局域网播放器自动发现广播 |

---

## 📱 四端播放器极速连接与授权

1. **Windows PC 桌面端**：解压便携包后运行 `medialib_player.exe`，自动发现局域网 MediaLib 服务（或在 PC 浏览器 WebUI 点击播放直拉桌面端起播）。
2. **Android TV / 芝杜盒子端**：安装 `MediaLib-Player-{ver}-android-universal.apk`，首页进入「扫码配对登录」，屏幕展示大号二维码与 6 位 PIN 码。
3. **Android 手机端**：安装同一份 APK，登录服务端后点击顶栏 **「扫一扫」** 对准电视/盒子二维码一键确认，大屏 2 秒内自动登录并持久化缓存；后续重启免密直进海报墙。

---

## ⚡ 国内高速镜像加速下载

如在大陆网络环境下直接下载 GitHub Release 较慢，可将官方下载链接替换为以下镜像格式：

- **镜像节点 1**：`https://ghfast.top/https://github.com/zhangqingxi/MediaLib-Release/releases/download/{tag}/{file}`
- **镜像节点 2**：`https://ghproxy.net/https://github.com/zhangqingxi/MediaLib-Release/releases/download/{tag}/{file}`
- **镜像节点 3**：`https://gh.ddlc.top/https://github.com/zhangqingxi/MediaLib-Release/releases/download/{tag}/{file}`

---

## 🔐 安装包完整性与签名校验

每次正式 Release 均自动附带 `SHA256SUMS.txt` 校验清单。Android 官方正式版 APK 统一使用 MediaLib 专属发布证书签名，安装或升级前可通过 `apksigner` 核对证书指纹：

- **Android Release 证书 SHA-256 指纹**：
  `A4:DF:34:49:70:45:F2:42:24:16:FB:F8:98:67:AA:1D:BD:A1:BC:78:3C:F7:CF:53:19:6F:73:45:B4:25:7C:8A`

---

## 🌟 核心技术亮点

1. **115 高码率 4K 蓝光原盘流畅串流**：
   - 服务端防风控令牌桶 + 播放器双区 HTTP Range 缓存与 `<= 2` 严格并发窗口，支持 Seek 抢占刹车与无扩展名 `.strm` 原盘魔数直识。
2. **全平台原生蓝光 / DVD 交互菜单**：
   - 自研 C++20 播放内核深度集成二开加固版 `libbluray` / `libdvdnav`，Android 端 APK 纯内置 OpenJDK 17（无需系统 JVM），完整支持 HDMV 与 BD-J 双平面动态交互菜单与弹出菜单。
3. **影院级画质与次世代全景声**：
   - 支持 Dolby Vision（Profile 5 / 7 FEL & MEL / 8）、HDR10 / HDR10+ 动态亮度映射；PC 端 WASAPI 独占与 TV/盒子端 AudioTrack HDMI/ARC/eARC 源码透传（TrueHD Atmos / DTS-HD MA / AC-3 / E-AC-3），手机端自动规范降混。
4. **原生影院专区与多版本优先体验**：
   - 四端内置杜比视界、杜比全景声、4K UHD、蓝光原盘 BD、3D 立体、DVD 典藏专区与精选合集，详情页按最高规格自动置顶默认片源并展示导演、演职员与完整音轨字幕明细。

---

## 📄 版权声明

Copyright (c) 2026 MediaLib Team. All rights reserved.
