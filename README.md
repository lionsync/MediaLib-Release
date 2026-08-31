# 🎬 MediaLib Release Hub

> **MediaLib Enterprise 官方多端客户端、服务端与安装包分发中心**

MediaLib 是一款专为影音发烧友打造的企业级个人/家庭影视媒体库系统。
支持 **115 官方云盘开放平台 OAuth 授权**、**关系型虚拟文件系统 (Relational VFS)**、**Windows 虚拟盘符无感挂载 (WinFsp)**、**纯净影视刮削 (NFO)**、**BDINFO 蓝光原盘免探针高规格音视频轨道解析** 以及 **全端原生应用矩阵**。

---

## 📱 多端客户端与服务端下载矩阵

所有最新版本安装包与客户端均可直接在此仓库的 [Releases 页面](https://github.com/zhangqingxi/MediaLib-Release/releases) 下载。

| 客户端平台 | 适用设备 | 文件名规范 | 说明 |
| :--- | :--- | :--- | :--- |
| **Android 手机版** | 安卓手机、折叠屏、平板 | `medialib-{ver}-mobile.apk` | 专为移动端触控优化，内置 ExoPlayer 硬解播放器，支持竖屏沉浸式海报墙 |
| **Android TV 电视版** | 智能电视、电视盒子、投影仪 | `medialib-{ver}-tv.apk` | 专为大屏与遥控器打造，2D 空间几何方向键焦点交互，4K HDR 原画直出 |
| **Windows 安装包** | Windows 10/11 x64 | `medialib-{ver}-windows-x86_64-setup.exe` | 双击一键安装向导，自动注册 WinSW 后台守护服务与开机自启 |
| **Windows 便携包** | Windows 10/11 x64 | `medialib-{ver}-windows-x86_64.zip` | 免安装便携包与在线一键热升级压缩包 |
| **Linux 独立服务包** | Linux amd64 (Ubuntu/Debian/CentOS) | `medialib-{ver}-linux-x86_64.tar.gz` | Linux 生产部署包，包含后端核心、WebUI 与 systemd 服务单元 |
| **Docker 容器** | 全平台容器环境 | `ghcr.io/zhangqingxi/medialib` | 一键 Docker Compose 部署 |

---

## ⚡ 国内高速 CDN 镜像加速下载

如果在国内网络环境下下载 GitHub Release 较慢，可使用以下国内 CDN 加速节点：

- **极速镜像 1**：`https://ghfast.top/https://github.com/zhangqingxi/MediaLib-Release/releases/download/{tag}/{file}`
- **极速镜像 2**：`https://ghproxy.net/https://github.com/zhangqingxi/MediaLib-Release/releases/download/{tag}/{file}`
- **极速镜像 3**：`https://gh.ddlc.top/https://github.com/zhangqingxi/MediaLib-Release/releases/download/{tag}/{file}`

---

## 🌟 核心功能一览

1. **115 开放平台安全流控**：
   - 官方 OAuth 扫码授权，AccessToken 自动续期与用户画像即时同步；
   - 内置防封令牌桶与并发流控调度。
2. **关系型虚拟文件系统 (Relational VFS)**：
   - Windows 原生本地盘符映射（如 `G:\` 盘），Infuse / PotPlayer / Kodi 直接无感秒播。
3. **蓝光原盘原生免探针解析 (BDINFO)**：
   - 原生抽取 CLPI / MPLS 二进制音视频流，无缝支持 Dolby Vision、HDR10+、TrueHD Atmos、DTS-HD MA、LPCM 等。
4. **在线一键热升级**：
   - 原地原子热重命名与平滑热重载，多端即时检测与自动升级。

---

## 📄 开源与协议

Copyright (c) 2026 MediaLib Team. All rights reserved.
