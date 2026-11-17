# LX Music Mobile (移动增强版)

基于 React Native 与 TypeScript 开发的 Android 音乐播放器客户端。本项目为原作者 **lyswhut (落雪无痕)** 开源项目 [lx-music-mobile](https://github.com/lyswhut/lx-music-mobile) 的增强分支 (Fork)，在完整保留官方移动端丝滑动画、纯粹无广告交互与强大播放内核的基础上，新增了跨设备听歌统计、按设备分桶的 CRDT 实时同步以及免登录私有云音乐分享单页等核心功能。

---

## 🌟 致敬原作者与开源致谢

本项目首先向原作者 **[lyswhut](https://github.com/lyswhut)** 致以崇高的敬意与感谢！原作者独立设计并开发了落雪音乐桌面端与移动端体系，以卓越的代码工程质量和纯粹的用户体验树立了开源典范。

- **原作者 GitHub**：[lyswhut](https://github.com/lyswhut)
- **上游官方仓库**：[lx-music-mobile](https://github.com/lyswhut/lx-music-mobile)
- **自定义音源推荐**：[lx-music-source (六音自定义音源)](https://github.com/pdone/lx-music-source)
- **官方使用文档**：[LX Music Document](https://lyswhut.github.io/lx-music-doc/)
- **常见问题解答**：[移动端 FAQ](https://lyswhut.github.io/lx-music-doc/mobile/faq)

本项目严格遵循开源社区规范与 Apache-2.0 开源协议，所有二次开发改动均公开透明，仅供技术研究、学习与个人交流使用。

---

## 🎧 落雪全家桶 (LX Music Suite) 生态架构

本项目是“落雪全家桶”生态的移动端主力。全家桶由“双端客户端 + 双端服务端”构成完整的跨平台协同闭环：

```text
               ┌───────────────────────────────┐
               │    落雪全家桶 (LX Music Suite)   │
               └───────────────┬───────────────┘
                               │
       ┌───────────────────────┴───────────────────────┐
       ▼                                               ▼
┌──────────────┐                               ┌──────────────┐
│  客户端集群   │                               │  服务端中枢   │
└──────┬───────┘                               └──────┬───────┘
       │                                               │
       ├─► LX Music Mobile (移动端，本仓库)              ├─► LX Music Sync Server (多端数据同步服务)
       │   - 平台：Android (React Native)              │   - 协议：WebSocket 双向实时同步
       │   - 特性：后台长效保活、设备分桶、一键私有分享    │   - 功能：歌单/黑名单同步 + CRDT 听歌统计
       │                                               │
       └─► LX Music Desktop (桌面端客户端)               └─► LX Music Share Server (私有云音乐分享服务)
           - 平台：Windows / macOS / Linux             │   - 架构：FastAPI + APlayer + Nginx 206
           - 特性：大屏听歌统计、沉浸歌词、多端聚合       │   - 功能：单曲转存、沉浸单页、留言板、TTL 自动清理
```

1. **LX Music Mobile (移动端客户端，本仓库)**：
   - 基于 React Native 深度优化，针对 Android 提供优秀的锁屏控制、通知栏媒体控制与后台播放保活。
   - 深度集成状态型 CRDT 听歌统计，即使手机离线听歌，联网后也能与桌面端无冲突自动合并播放次数。
   - 歌曲菜单提供“分享歌曲”专属浮窗（`ShareModal`），支持自主选择过期时间，一键生成专属试听单页短链。
2. **LX Music Desktop (桌面端客户端)**：
   - 基于 Electron + Vue 3 开发，跨平台覆盖 Windows、macOS 与 Linux。
   - 与移动端无缝互通，支持同款听歌统计看板、跨端 CRDT 聚合求和与私有云分享交互。
3. **LX Music Sync Server (多端数据同步服务)**：
   - 基于 Node.js 与 WebSocket 开发的高性能同步中枢。
   - 负责实时双向同步用户的歌单、收藏、歌曲列表与 Dislike 黑名单。
   - 本套生态深度扩展了按设备分桶的状态型 CRDT 听歌统计数据结构，多端并发写入永不丢失。
4. **LX Music Share Server (私有云音乐分享服务)**：
   - 基于 Python FastAPI + APlayer 打造的轻量级分享后端（**本仓库 `server/` 目录下已内置完整开箱即用源码**）。
   - 手机端或电脑端发起分享时，服务端自动异步转存音频流、专辑封面与 LRC 歌词，生成适配移动端与微信浏览器的高颜值 Web 详情页。
   - Web 单页包含 220px 沉浸式多行歌词滚动、微信浮窗指引与免登录听友即时留言板。
   - 提供 1天、3天、7天、30天与永久（TTL）自动物理清理机制，守护云服务器存储空间。

---

## 🛠️ 落雪服务端保姆级部署教程

同步服务和可选的私有云分享服务独立部署。Docker、Node、systemd、Nginx 和客户端连接步骤见 [服务端部署指南](docs/SERVER-SETUP.md)。

### 一、部署 LX Music Sync Server (数据同步服务)

[展开步骤](docs/SERVER-SETUP.md#一部署-lx-music-sync-server-数据同步服务)。

#### 方式 1：Docker 一键部署 (推荐)

[展开步骤](docs/SERVER-SETUP.md#方式-1docker-一键部署-推荐)。

#### 方式 2：Node.js 源码直接运行

[展开步骤](docs/SERVER-SETUP.md#方式-2nodejs-源码直接运行)。

#### 配置 Nginx 反向代理与 SSL (必看)

[展开步骤](docs/SERVER-SETUP.md#配置-nginx-反向代理与-ssl-必看)。

#### 手机端连接配置步骤

[展开步骤](docs/SERVER-SETUP.md#手机端连接配置步骤)。

### 二、部署 LX Music Share Server (私有云音乐分享服务)

[展开步骤](docs/SERVER-SETUP.md#二部署-lx-music-share-server-私有云音乐分享服务)。

#### 1. 环境准备与服务安装

[展开步骤](docs/SERVER-SETUP.md#1-环境准备与服务安装)。

#### 2. Systemd 守护进程运行

[展开步骤](docs/SERVER-SETUP.md#2-systemd-守护进程运行)。

#### 3. Nginx 反向代理配置 (关键：Range 206 静态直出)

[展开步骤](docs/SERVER-SETUP.md#3-nginx-反向代理配置-关键range-206-静态直出)。

#### 手机端配置与使用

[展开步骤](docs/SERVER-SETUP.md#手机端配置与使用)。

## 📱 移动端本地开发与构建

### 运行环境
- Node.js 18+
- npm 8.5.2+
- JDK 17
- Android SDK (API 33 / 34，配置好 `ANDROID_HOME` 与平台工具)

### 本地调试与启动

```bash
# 安装依赖
npm ci

# 启动 Metro 打包服务
npm start

# 在另一个终端中启动 Android 调试编译 (连接真机或启动模拟器)
npm run dev
```

### 代码质量门禁检查

```bash
# 代码风格校验
npm run lint

# TypeScript 编译校验
npx tsc --noEmit

# 验证 Android JS Bundle 打包无语法报错
npm run bundle-android
```

### 构建 APK 安装包

```bash
# 打包调试版本 Debug APK
npm run pack:android:debug

# 打包正式发布版本 Release APK
npm run pack:android
```
编译生成的 APK 位于 `android/app/build/outputs/apk/` 目录下。

---

## 📂 用户数据与隐私边界

- 本地歌单、配置选项、听歌统计、Cookie、自定义音源接口和同步连接码均保存在 Android 应用私有沙箱中（AsyncStorage）。
- 不搜集任何用户设备隐私信息，不包含任何第三方跟踪或广告统计 SDK。
- 测试或排查问题时，请勿将私有同步连接码或私有分享服务器凭据提交至公共 Git 仓库中。

---

## 📄 许可协议与免责声明

1. 本项目基于 [Apache License 2.0](LICENSE) 协议开源。
2. 本项目不提供、不储存任何受版权保护的音频或媒体资源。播放与分享功能所用音频直链均由用户本地配置的自定义规则或接口解析生成，内容的合法性与版权归属由相应原始来源及使用者自行承担，请自觉尊重版权并支持正版音乐。
3. 本项目为开源爱好者技术研究、架构演进与个人学习产物，严禁用于任何商业牟利、广告推广或违法违规场景。使用本项目即表示您已阅读并完全同意上述声明与上游软件条款。
