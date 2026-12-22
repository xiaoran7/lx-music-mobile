# lx-music-mobile change log

旧条目保留日期、标题与核心改动。完整原文：`git show cca2cdb8564a:CHANGELOG.md`。

## 文档维护

- 独立同步与分享部署说明，修正 Release APK 命令为 `npm run pack:android`。

## 2026-11-06 — v1.9.3 被手机安全中心判为高风险应用：误报归因留档

- **现象**：安装 `lx-music-mobile-v1.9.3-arm64-v8a.apk` 后，手机安全中心弹出"Risk details"页：应用名 `LX Music`，标注 `Malicious app`、`Risk level: High`、`Risk name: potential risks`，正文为"This app is a dangerous program that may cause information leaks and financial loss. Uninstalling it is recommended."，并默认给出 `Uninstall app` 按钮。
- **结论**：判定为启发式误报，非实际恶意代码。依据为下表的包内容比对，而非主观推断。
- **比对方法**：从 GitHub 官方 release 下载 `lx-music-mobile-v1.9.2-arm64-v8a.apk`，MD5 `275b291a048b895d7fc736ad6e36b4b1` 与上游公布值一致，确认取到的是原包；与本仓 v1.9.3 产物做清单、权限、签名、JS bundle 四层比对。
- **四层比对结果**：

  | 检查项 | 上游官方 v1.9.2 | 本仓 v1.9.3 |
  | --- | --- | --- |
  | 包名 | `cn.toside.music.mobile` | 完全相同 |
  | 权限清单 | 11 项 | 11 项，逐条相同，无新增 |
  | `minSdk` / `targetSdk` / `compileSdk` | 21 / 29 / 36 | 21 / 29 / 36 |
  | `application-debuggable` | 无 | 无（release 构建） |
  | 签名主体 | `CN=lyswhut, OU=lx-music-mobile, O=lx-music, C=CHN` | `CN=Tanner, OU=Dev, O=Tangwg, C=CN` |
  | 证书 SHA-256 | `fd5593a94f7fe705034a1c6e3313e04b9a135ad5579c4e9586b36eb230e6a491` | `765dee4a03db0abd63626d777573dff4910be305fa4db359286368d0b8c29df6` |

- **JS bundle 域名差集**：仅本仓多出 `gh-proxy.com`、`ghproxy.net`（`src/utils/version.js` 的更新下载镜像），仅官方多出 `cdn.stsky.cn`、`pubsongscdn.tx.kugou.com`、`gcore.jsdelivr.net`、`gitee.com`、`registry.npmjs.org`、`registry.npmmirror.com`（上游旧源与构建期地址）。bundle 中未出现 `DexClassLoader`、`System.loadLibrary`、`Runtime.getRuntime`、`exec(` 等动态加载或命令执行特征。
- **误报触发点归因**（按影响权重排序）：
  1. **自签证书 + 侧载**：v1.9.3 是首次使用自建 keystore（2026-11-05 新建），证书指纹不在厂商信任库中，与上游 `CN=lyswhut` 完全无关，叠加非应用商店分发，是启发式引擎的典型高危模式；
  2. **敏感权限组合**：`REQUEST_INSTALL_PACKAGES`（应用内更新安装）+ `SYSTEM_ALERT_WINDOW`（悬浮窗）+ `WRITE_EXTERNAL_STORAGE` 同时存在；这三项与官方包一致，属继承上游，但组合本身在风控评分中权重高；
  3. **`targetSdk=29`**：Android 10 以上按 legacy 权限模型处理，存储权限装机即授予、无运行时弹窗，进一步抬分；
  4. **关键词命中**：`LX Music` 在国内风控库中存在大量第三方魔改与加广告样本，应用名本身已带历史噪声。
- **判定依据补充**：报出的 `Risk name` 是泛化模板 `potential risks`，不是具体家族名（如 `Trojan.AndroidOS.*`）；对照本仓源码、`build.gradle` 的 release 签名配置（`signingConfigs.release` 生效、`minifyEnabled=true`）与上述四层比对，无载荷注入、无动态 dex 加载、无权限扩张。
- **未验证项（据实标注）**：本次未通过 adb 拉取手机上实际安装的包做逐字节比对（当时无设备连接），因此"手机上的包与本仓 `Deliverables/lx-music-mobile/` 产物完全一致"是基于分发路径的合理假设，未经哈希级证实。若再次排查，应先 `adb shell pm path cn.toside.music.mobile` + 拉取 base.apk 计算 SHA-256 后与下表核对。
- **v1.9.3 各 ABI 产物 SHA-256**（供日后核对）：

  | 产物 | SHA-256 |
  | --- | --- |
  | `lx-music-mobile-v1.9.3-arm64-v8a.apk` | `ec78533ff79edc0f28b30288adffc552e5c507118b8b64d12c492007112d7ebb` |
  | `lx-music-mobile-v1.9.3-armeabi-v7a.apk` | `e3c0a20c84008b5043507793211c0501e46a7d1491e49bf723141d9b0ef800be` |
  | `lx-music-mobile-v1.9.3-universal.apk` | `6298907566d028fe22e308703595b5d76aed16e63d129fe648e3d709dc9ffd39` |
  | `lx-music-mobile-v1.9.3-x86.apk` | `a660e050e43dcb815f1382084ef4e7de4e9c210f20a3d90c4878cf51282f5d94` |
  | `lx-music-mobile-v1.9.3-x86_64.apk` | `6efebf41a2bd5a3ed76997273839dbec35cffe5714778e4f8626b44fe964fd24` |

- **处置方式**：确认来源为本仓 `Deliverables/lx-music-mobile/` 后，在安全中心手动放行或加入白名单，不执行卸载。若需消除提示，可向厂商安全中心提交误报申诉（附包名、证书 SHA-256、本仓地址）；侧载路径下首次安装提示基本无法完全规避。
- **后续注意**：签名已于 v1.9.3 固定，后续版本沿用同一 keystore，可逐步积累指纹信誉；切勿再次更换签名，否则不仅触发覆盖安装失败，还会重置厂商侧的信誉积累。

## 2026-11-05 — 建立正式发布签名（v1.9.3）

- **背景**：全历史扫描确认本仓从 v1.9.1 到 v1.9.2 一直沿用 `android/app/debug.keystore`（`androiddebugkey`）出包，从未建立正式发布 keystore；此前的 `LX Music Mobile` 安装包签名主体为 `CN=Android Debug`，无法作为稳定的长期发布身份。
- **变更**：新建 `android/keystores/lx-music-mobile-release.jks`（RSA 4096 / SHA384withRSA / 有效期 10000 天，主体 `CN=Tanner, OU=Dev, O=Tangwg, C=CN`），`android/keystore.properties` 指向该 keystore，`android/app/build.gradle` 的 release 签名配置读取之。
- **产物**：`Deliverables/lx-music-mobile/lx-music-mobile-v1.9.3-*.apk`，`apksigner` 校验证书 SHA-256 `765dee4a...`，`aapt2` 校验 `versionName=1.9.3 / versionCode=80003`。
- **兼容性**：软件包名不变但签名证书变更，Android 拒绝覆盖安装，首次安装须先卸载 v1.9.2 及更早版本（应用内歌单与设置会丢失，请先导出备份）。
- **凭据归档**：keystore 与 `keystore.properties` 已列入 `.gitignore`（`android/keystores/`、`*.jks`、`keystore.properties`），加密备份与恢复说明存于 `Backups/keystore-lx-music-mobile-20261105/`（不入仓）。
- **路径陷阱留档**：`keystore.properties` 的 `storeFile` 相对 `android/app/` 解析，必须写 `../keystores/lx-music-mobile-release.jks`；写成 `keystores/...` 会触发 `Keystore file ... not found for signing config 'release'`。

## 2026-11-05 — 支持酷狗概念版歌单链接导入

- **背景**：上游长期未支持酷狗概念版（Kugou Lite）歌单。[desktop#776](https://github.com/lyswhut/lx-music-desktop/issues/776)、[desktop#1735](https://github.com/lyswhut/lx-music-desktop/issues/1735)、[desktop#2401](https://github.com/lyswhut/lx-music-desktop/issues/2401) 均 open；移动端 [#409](https://github.com/lyswhut/lx-music-mobile/issues/409) 已在 2023-12-25 被作者以"目前还没有支持酷狗概念版歌单导入"关闭。
- **根因定位**：概念版分享短链 `t1.kugou.com/xxxx` 302 后的 `activity.kugou.com/share/.../index.html?...&global_specialid=collection_3_xxx_0_0` 中，`global_specialid` 是唯一可用的歌单标识，但 `getUserListDetail` 的路由分支只识别 `global_collection_id`、`chain=`、`gcid_`、`.html`，仅命中 `.html` 后进入 `getUserListDetail3`，正则从 `.../index.html` 提取出 `"index"` 当作 chain 请求 `m.kugou.com/schain/transfer`，服务端返回 `errcode 33000`，最终报"歌单加载失败"。
- **修复**：在 `src/utils/musicSdk/kg/songList.js` 的 `getUserListDetail` 中新增两级识别——
  1. 链接本身带 `global_specialid=collection_` 时（概念版长链），直接转 `getUserListDetail2`；
  2. 跟随 302 后 `resp.url` 含 `global_specialid=collection_` 时（短链），同样直转。
  - 复用上游已有的 `getUserListDetail2`，其使用的 `special/info_v2` 与 `special/song_v2` 接口本就接受 `collection_3_...` 形式的 id，接口层无需改动。
- **验证**：以真实 `songList.js` 源码 + Node `fetch` shim 搭建验证台实测，三种链接形态（概念版短链 ×2、概念版长链）均正确路由至 `getUserListDetail2` 并解析出对应 `collection_3_...` id；`info_v2` 返回 `errcode 0 / songcount 192`，`song_v2` 返回 `errcode 0 / 186 首`。当时把 `errcode 20028` 误判为 IP 级限流，真正原因见下方"追加修复"。

### 追加修复：酷狗接口 Referer 风控

- **现象**：概念版歌单能正确路由到 `getUserListDetail2`，但取歌步骤恒定返回 `{"errcode":20028,"error":"您操作太频繁了，请稍后再试"}`。更换出口 IP 后同样失败，排除 IP 级限流。
- **定位**：同一 URL、同一台机器、同一份签名，仅替换 `Referer` 头即可复现与解除——`https://m3ws.kugou.com/share/index.php` 触发风控，`https://www.kugou.com/` 或省略均正常。`info_v2` 不受影响，仅 `song_v2` 被拦，故表现为"歌单能识别、取歌必失败"。该 `Referer` 为上游沿用多年的旧值。
- **修复**：`src/utils/musicSdk/kg/songList.js` 中 5 处 `Referer: 'https://m3ws.kugou.com/share/index.php'` 统一替换为 `'https://www.kugou.com/'`。
- **端到端验证**（独立出口 `us-zenix99`，加载本仓真实源码）：概念版短链 → 歌单《陈鹏喜欢的音乐》185 首；另一短链 → 歌单《微醺》7 首。

## 2026-10-18 — 补齐 Gitea Actions CI 工作流与修复 ESLint 代码规范

- **CI 门禁补齐与 Gitea 适配**：新增 `.gitea/workflows/ci.yml`，在自建 Gitea Actions (`us-zenix` Linux 容器) 环境下执行标准 Node.js 20 ESLint 静态代码检查与 React Native Metro 打包验证（`npm run build-test`），消除非发布推送时对未配置的签名 Keystore 秘钥（`app/: Is a directory`）与 GitHub Release 外部凭据的破坏性依赖。
- **ESLint 代码规范与类型断言修复**：
  - 修复 `OnlineList/index.tsx` 与 `MusicList/index.tsx` 中无用的 `handleShare` 导入；
  - 移除 `core/music/utils.ts` 中无意义的 `as any` 类型断言；
  - 修正 `utils/tools.ts` 中 `export { shareText }` 置于 import 语句之间的导入顺序违规，升级空值合并运算与安全的 string 类型判断；
  - 移除 `utils/version.js` 中未使用的 `author` 导入，消除 `utils/common.ts` 多余空行；全量 `npm run lint` 0 警告 0 报错通过。

## 2026-10-11 — 默认关闭音频硬件卸载（Audio Offload）并实现平滑迁移，根治新系统播放无限缓冲

- **根治 Android 14+ / 新机型播放死循环卡死**：排查并修复在较新 Android 系统（如 vivo OriginOS、小米澎湃OS）下歌曲能正常解析却卡在 `00:00` 无限缓冲（"缓冲中..."）的严重缺陷。底层原因是 ExoPlayer 默认开启了硬件音频卸载（`AUDIO_OUTPUT_FLAG_COMPRESS_OFFLOAD`），部分机型 AudioFlinger HAL 驱动报错 `AudioTrack write failed: -6 (DEAD_OBJECT)`，导致播放器陷入可恢复渲染死循环。
- **默认配置与平滑升级适配**：在 `defaultSetting.ts` 中将 `player.isEnableAudioOffload` 默认值调整为 `false`，升级配置版本至 `2.1`；并在 `setting.ts` 中增设版本平滑迁移逻辑，旧版用户升级时自动将该项纠正为关闭，无需用户手动进设置排查。
- **多语言与交互文案优化**：全面更新简体中文、繁体中文与英文多语言文案，明确“音频硬件卸载”的技术原理与新系统兼容风险，优化设置组件内部代码逻辑。

## 2026-10-08 — 配置 GitHub Linguist 语言统计过滤

- **代码语言统计净化**：配置 `.gitattributes`，将辅助性质的 `server/` 服务端模块、历史残留 `ios/` 目录以及内置资源标记为 `linguist-vendored`，过滤掉 Python、HTML 与 Objective-C 杂项，聚焦 React Native / TypeScript / Java 核心开发语言展示。

## 2026-10-08 — README 增加自定义音源推荐链接

- **README 文档补充**：在 README “致敬原作者与开源致谢”模块中新增六音自定义音源仓库推荐链接（`https://github.com/pdone/lx-music-source`），便于用户快速配置音源解析脚本。

## 2026-10-08 — 优化分享歌曲复制链接格式

- **分享剪贴板内容优化**：在 `ShareModal.tsx` 与 `src/utils/tools.ts` 中将分享复制逻辑从单纯 URL 升级为标准“歌名+歌手+链接”格式（`歌名 - 歌手\n分享链接`），与系统分享保持体验一致。

## 2026-10-08 — 软件更新体验与下载通道全面重构

- **国内多轨镜像加速下载**：重构 `src/utils/version.js`，APK 下载链路引入 `ghproxy.net` 与 `gh-proxy.com` 高可用镜像通道，首选镜像代理加速并在网络波动时自动回退官方源，彻底根治国内直连 GitHub 下载慢或卡死中断的问题。
- **更新弹窗增设逃生通道**：在 `src/navigation/components/VersionModal.tsx` 中新增【🌐 浏览器高速下载】与【📋 复制直链】快捷按钮。当应用内下载受阻或失败时，用户可一键调用系统浏览器多线程接管下载或复制加速直链，避免被卡死在弹窗中。

## 2026-10-07 — 重构关于页面与软件更新通道

- 关于页面升级：致敬首创原作者 lyswhut 并保留官方文档指引，全面引入“落雪全家桶 (LX Music Suite)”生态矩阵（Desktop / Mobile / Sync Server / Share Server）组件架构与本分支开源主页。
- 软件更新通道升级：将 `utils/version.js` 的版本检测与 APK 下载地址切换至本分支 `xiaoran7/lx-music-mobile`，清理上游失效的第三方镜像源，并在 `core/version.ts` 中恢复完整版本比对与更新提示链路。

## 2026-10-07 — 重构开源发布文档与生产环境配置脱敏

- 重构 `README.md`：致敬原作者 lyswhut，系统梳理“落雪全家桶”（Desktop、Mobile、Sync Server、Share Server）生态架构与移动端特色。
- 编写落雪全家桶双服务端保姆级部署指南：包含 Sync Server（Docker/Node.js/Nginx WebSocket）与 Share Server（FastAPI/Systemd/Nginx Range 206）完整配置，并说明本仓 `server/` 目录内置服务端源码。
- 生产环境配置脱敏：剔除所有私有域名与服务器信息，将默认分享地址与占位符规范为通用示例。
- 完善未配置分享服务时的友好交互提示与多语言词条（`share_custom_server_no_url`）。
- 服务端配置文件通用化：将 `server/music-tannerlab-cn.conf` 重命名为 `server/nginx-music-share.conf` 并将域名标准化为 `music.example.com`。

## 2026-10-07 — 私有云音乐分享系统与 Web 播放服务端落地

- 彻底根治播放按钮上移与中间空白问题：将音量微调浮层完全改为 `position: absolute` 悬浮气泡，彻底脱离常规文档流，平时不占任何垂直像素高度；将控制按钮外边距收敛紧凑，消灭底栏上方的无谓空隙；同时将正方形封面尺寸饱满提升至 `min(84vw, 42vh)`（最大 340px），充实填补视窗中心，整体排版比例回归黄金协调。
- 新增原生音量调节系统与状态记忆：进度条下方配备独立纤细胶囊音量条，支持手指滑动拖拽、点击与静音切换，实现播放器内部增益音量与手机物理音量的双重叠加控制，并自动本地记住用户偏好音量。

## 2026-10-07 — 跨端架构与同步协议文档独立收敛

- 引入 `docs/ARCHITECTURE.md`：解耦并独立收敛按设备分桶的 CRDT 听歌统计数据结构、核心合并规则与 WebSocket 握手协议，实现本仓单项目闭环自洽维护。

## 2026-10-06 — 初始化 AOCI 认知架构与主分支对齐

- 合并 `feat/statistics-sync` 到本地 `master` 主分支，完成分支收敛。
- 初始化 AOCI-CODE 全局认知架构基线与 PreToolUse Hook 守护拦截。
- 配置 `.gitattributes` 与宿主机配置忽略规则（`.mcp.json`、`.claude/settings.json`）。

## 2026-10-06 — 上游 v1.9.1 合并升级

- 合并官方最新 `v1.9.1`（包含 QRC 纯 JS 解密、tx 搜索及推荐歌单修复、kg/mg 歌词图片修复、歌曲菜单清理缓存等）。
- 完整保留本 fork 的听歌统计系统、按设备分桶 CRDT 跨端同步与统计备份恢复能力。

## 2026-09-26 — 文档核对与精简

- 核对 package 脚本、运行入口及协议文档，统一本仓规则，保留上游 FAQ 与发布历史。

## 2026-09-26 — 单项目 Agent 入口

- 规则、长期偏好和相关排障经验迁入本项目，agent 不再依赖父目录共享文档。

All notable changes to this project will be documented in this file.

Project versioning adheres to [Semantic Versioning](http://semver.org/).
Commit convention is based on [Conventional Commits](http://conventionalcommits.org).
Change log format is based on [Keep a Changelog](http://keepachangelog.com/).

## [Unreleased]

- GitHub Actions 依赖固定到完整提交 SHA，保留版本注释，便于核对更新。

### Added

- Added listening statistics collection, device-bucket CRDT synchronization and statistics-aware backup/restore for this fork.

### Changed

- Replaced the upstream-only README with a fork entrypoint covering local startup, static checks, Android/device evidence, statistics compatibility, repository/remotes and retained license restrictions (2026-09-09 documentation governance).
- Synchronized current release configuration and local repository metadata.
- Disabled automatic update checks in the private fork; upstream release entries below remain historical context.

## [1.9.1](https://github.com/lyswhut/lx-music-mobile/compare/v1.9.0...v1.9.1) - 2026-09-19

### 优化

- 优化 tx 推荐歌单列表

### 修复

- 修复打开某些 kg 歌单时歌曲丢失的问题

## [1.9.0](https://github.com/lyswhut/lx-music-mobile/compare/v1.8.4...v1.9.0) - 2026-09-12

### 新增

- 歌曲菜单新增 “清理缓存” 按钮，可用于清理 URL 缓存，当某首歌获取到了错误的歌曲链接时，可以使用该功能清理与其关联的歌曲URL缓存

### 优化

- 优化自动换源歌曲匹配机制

### 修复

- 修复 kg 搜索结果显示问题
- 修复某些 tx 歌单打开失败的问题 (@ght-000)
- 修复 mg 图片、歌词获取
- 修复 tx 歌单翻页问题 (#1107, @jtcai)
- 修复 tx 歌曲搜索失败的问题（@ikun0014）

## [1.8.4](https://github.com/lyswhut/lx-music-mobile/compare/v1.8.3...v1.8.4) - 2026-05-01

我们很高兴地宣布新项目 Any Listen 的桌面版已发布，目前已支持列表跟随本地文件自动更新、加载并播放WebDAV上的歌曲等功能，更多功能仍在积极开发中，桌面版与Web版将同步更新。
对于有播放本地音乐或播放服务器上音乐需求的人可以试试，若遇到任何问题可以发 issue 反馈。

### 修复

- 修复蓝牙歌词显示问题（#1042）

## [1.8.3](https://github.com/lyswhut/lx-music-mobile/compare/v1.8.2...v1.8.3) - 2026-05-01

我们很高兴地宣布新项目 Any Listen 的桌面版已发布，目前已支持列表跟随本地文件自动更新、加载并播放WebDAV上的歌曲等功能，更多功能仍在积极开发中，桌面版与Web版将同步更新。
对于有播放本地音乐或播放服务器上音乐需求的人可以试试，若遇到任何问题可以发 issue 反馈。

### 新增

- 添加了一个 显示完整蓝牙歌词 的选项，启用后会将完整歌词设置到媒体信息中，在某些场景中可用于显示完整歌词

### 优化

- 优化歌单内歌曲搜索结果排序

### 修复

- 修复可忽略的错误没有正确处理的问题
- 修复 tx 搜索结果显示异常的问题

## [1.8.2](https://github.com/lyswhut/lx-music-mobile/compare/v1.8.1...v1.8.2) - 2026-03-28

### 修复

- 修复在某些设备上出现切歌崩溃的问题 (#971)
- 修复tx在偶现搜索失败的问题 (#994, @ikun0014)

## [1.8.1](https://github.com/lyswhut/lx-music-mobile/compare/v1.8.0...v1.8.1) - 2026-02-16

我们很高兴地宣布新项目 Any Listen 的桌面版已发布，目前已支持列表跟随本地文件自动更新、加载并播放WebDAV上的歌曲等功能，更多功能仍在积极开发中，桌面版与Web版将同步更新。
对于有播放本地音乐或播放服务器上音乐需求的人可以试试，若遇到任何问题可以发 issue 反馈。

### 优化

- 启动APP时将最后播放的歌曲信息初始化到播放器（显示到系统通知栏，可用媒体键控制播放）
- 优化图片组件性能
- 优化版本检查提示，使用 toast 显示未知版本信息（#946）

### 修复

- 修复在某些Android设备上字体显示异常的问题（#926, #718）

## [1.8.0](https://github.com/lyswhut/lx-music-mobile/compare/v1.7.1...v1.8.0) - 2025-11-29

我们很高兴地宣布新项目 Any Listen 的桌面版已发布，目前已支持列表跟随本地文件自动更新、加载并播放WebDAV上的歌曲等功能，更多功能仍在积极开发中，桌面版与Web版将同步更新。
对于有播放本地音乐或播放服务器上音乐需求的人可以试试，若遇到任何问题可以发 issue 反馈。

### 新增

- 新增「设置 → 基本设置 → 允许通过底栏进度条调整播放进度」设置（#778）
   *默认为原来的启用状态，若你觉得在进入播放详情页时会误触调整进度，则可以将其关闭*
- 新增 Any Listen 歌词标签数据读取与播放
- 编辑本地歌曲的标签信息时，添加 Any Listen 歌词标签数据生成（用于支持已下载歌曲的歌词在桌面版逐字播放）

### 优化

- 设置-备份与恢复 导入列表数据时，增加二次确认提示（#809）

### 修复

- 修复切歌时，偶现歌词不播放的问题
- 修复TX源搜索失败 (@Folltoshe)
- 修复MG源歌单加载失败（#913）
- 修复MG源评论加载失败（#914）

### 其他

- 更新 Media3 到 v1.8.0

## [1.7.1](https://github.com/lyswhut/lx-music-mobile/compare/v1.7.0...v1.7.1) - 2025-05-01

### 修复

- 修复 tx 歌单搜索名字、描述出现乱码的问题
- 修复解析某些本地歌词文件时出现乱码的问题（#694）
- 修复 Android 5.1 下添加本地歌曲时报错的问题（#730）
- 修复 kw 歌单详情出现打开失败的问题
- 修复 kg 热门评论无法获取的问题
- 修复 kg 歌单打开失败的问题（thanks @Folltoshe）

### 优化

- 优化软件文案编排（#701, #703, @3gf8jv4dv）

### 变更

- 我的列表-歌曲菜单中的 歌曲换源 功能从之前的类似软连接的形式改成替换歌曲的形式，也就是说，现在该功能相当于快速在线搜索歌曲，确认换源后将自动将原来的歌曲删除再将选择的歌曲插入被删除歌曲的位置。

### 其他

- 更新项目文档（@3gf8jv4dv）

## [1.7.0](https://github.com/lyswhut/lx-music-mobile/compare/v1.6.0...v1.7.0) - 2025-01-27

- 新增蓝牙歌词支持，可以通过「设置 → 播放设置 → 显示蓝牙歌词」启用（#615）
- 新增繁体中文语言（#659, @3gf8jv4dv）

## [1.6.0](https://github.com/lyswhut/lx-music-mobile/compare/v1.5.0...v1.6.0) - 2024-08-24

### 新增

- 新增 我的列表-歌曲右击菜单-歌曲换源 功能，换源后下次再播放该列表的该歌曲时将优先尝试播放所选源的歌曲，该功能允许你手动指定来源以解决自动换源失败或者换源不准确的问题
- 新增 Scheme URL 调用支持，调用传参格式与PC端一致，详情看文档说明： https://lyswhut.github.io/lx-music-doc/mobile/scheme-url

## [1.5.0](https://github.com/lyswhut/lx-music-mobile/compare/v1.4.2...v1.5.0) - 2024-08-03

我们发布了关于 LX Music 项目发展调整与新项目计划的说明，
详情看： https://github.com/lyswhut/lx-music-desktop/issues/1912

### 新增

- 新增重复歌曲列表，可以方便移除我的列表中的重复歌曲，此列表会列出目标列表里歌曲名相同的歌曲，可在“我的列表”里的列表名菜单中使用（注：该功能与PC端的区别是可以点击歌曲名多选删除）
- 新增打开当前歌曲详情页菜单，可以在歌曲菜单中使用

### 修复

- 修复潜在桌面歌词导致的崩溃问题

### 其他

- 更新 React native 到 v0.73.9
- 更新 exoplayer 到 v1.4.0

## [1.4.2](https://github.com/lyswhut/lx-music-mobile/compare/v1.4.1...v1.4.2) - 2024-06-01

我们发布了关于 LX Music 项目发展调整与新项目计划的说明，
详情看： https://github.com/lyswhut/lx-music-desktop/issues/1912

### 修复

- 修复数据存储管理在移除数据时可能出现移除失败的问题

## [1.4.1](https://github.com/lyswhut/lx-music-mobile/compare/v1.4.0...v1.4.1) - 2024-06-01

我们发布了关于 LX Music 项目发展调整与新项目计划的说明，
详情看： https://github.com/lyswhut/lx-music-desktop/issues/1912

### 修复

- 修复播放详情页歌词滚动问题（#518）

## [1.4.0](https://github.com/lyswhut/lx-music-mobile/compare/v1.3.0...v1.4.0) - 2024-06-01

我们发布了关于 LX Music 项目发展调整与新项目计划的说明，
详情看： https://github.com/lyswhut/lx-music-desktop/issues/1912

### 新增

- 新增 设置-基本设置-启动后打开播放详情界面 设置，默认关闭（#502 @mingcc7）

### 修复

- 修复重复的数据初始化调用
- 修复导入歌单时可能会导致歌单数据存储异常的问题（#500）

### 变更

- 设置-播放设置-优先播放320k音质选项改为“优先播放的音质”，允许选择更高优先播放的音质，如果歌曲及音源支持的话（#487）

### 其他

- 更新 React native 到 v0.73.8

## [1.3.0](https://github.com/lyswhut/lx-music-mobile/compare/v1.2.0...v1.3.0) - 2024-04-14

### 新增

- 新增棕色主题“泥牛入海”
- 新增设置-基本设置-总是保留状态栏高度设置，如果在你的设备上出现软件可交互内容与状态栏内容显示重叠的情况，可以启用该设置以始终为系统状态栏保留空间
- 新增在线自定义源导入功能，允许通过http/https链接导入自定义源

### 优化

- 不再丢弃kg源逐行歌词（@helloplhm-qwq）
- 支持kw源排行榜显示大小（revert @Folltoshe #1460）
- 优化本地歌曲换源匹配机制

### 修复

- 修复mg歌词在某些情况下获取失败的问题
- 修复mg歌单搜索（@helloplhm-qwq）
- 修复kg最新评论无法获取的问题（@helloplhm-qwq）

### 其他

- 更新 React native 到 v0.73.6

## [1.2.0](https://github.com/lyswhut/lx-music-mobile/compare/v1.1.1...v1.2.0) - 2024-02-01

- 新增自定义源（实验性功能），调用方式与PC端一致，但需要注意的是，移动端自定义源的环境与PC端不同，某些环境API不可用，详情看自定义说明文档
- 新增长按收藏列表名自动跳转列表顶部的功能

## [1.1.1](https://github.com/lyswhut/lx-music-mobile/compare/v1.1.0...v1.1.1) - 2023-09-28

落雪提前祝大家中秋快乐~🥮😘！

### 优化

- 通过歌曲菜单添加不喜欢歌曲时需要二次确认防止手抖
- 减慢歌词详情页歌词滚动速度
- 更改应用窗口大小获取方式，尝试解决在某些设备上的背景、弹出菜单显示问题
- 优化同步功能错误消息提示，因同步服务版本不匹配导致的连接失败现在将区分提示

### 修复

- 修复横屏状态下的歌词滚动位置计算问题
- 修复切歌时歌词激活行的重置问题
- 修复更新翻译歌词、罗马音歌词设置后需重启应用才生效的问题，现在更新设置后会立即生效

### 其他

- 更新 React native 到 v0.72.5

## [1.1.0](https://github.com/lyswhut/lx-music-mobile/compare/v1.0.6...v1.1.0) - 2023-09-09

- 新增列表设置-是否显示歌曲专辑名，默认关闭
- 新增列表设置-是否显示歌曲时长，默认开启

## [1.0.6](https://github.com/lyswhut/lx-music-mobile/compare/v1.0.5...v1.0.6) - 2023-05-01

### 修复

- 修复wy歌单分类切换无效的问题

## [1.0.5](https://github.com/lyswhut/lx-music-mobile/compare/v1.0.4...v1.0.5) - 2023-05-01

### 优化

- 增加kg歌单歌曲flac24bit显示（@helloplhm-qwq）
- 增加tx源热门评论图片显示（@Folltoshe）
- 支持wy热门评论翻页
- 微调排行榜列表宽度及字体大小

### 修复

- 修复wy我喜欢列表使用token的方式导入，现在移动端可以使用token的方式导入我喜欢列表的音乐了，这意味着从PC端同步过来的歌单也可以在移动端上更新
- 修复在线列表的多选问题
- 修复mg搜索不显示时长的问题（@Folltoshe）
- 修复mg评论加载失败的问题（@Folltoshe）
- 修复在Android 5.1下报错的问题
- 修复对存在错误时间标签的歌词的解析
- 修复聚合搜索时未显示源名称的问题
- 修复更改音源的列表歌曲颜色的实时更新问题

### 其他

- 更新kg、tx、wy等平台排行榜列表
- 更新react native到v0.71.7

## [1.0.4](https://github.com/lyswhut/lx-music-mobile/compare/v1.0.3...v1.0.4) - 2023-04-01

### 新增

- 隐藏黑色主题背景设置，默认关闭，可以去设置-主题设置更改

### 优化

- 添加歌单分类、排行榜激活指示器
- 调整设置界面竖屏下的UI布局

### 修复

- 修复歌单排序列表滚动重置问题
- 修复搜索提示列表的显示时机问题
- 就放tx源歌词获取失败的问题
- 修复将播放速率调整为0.6后，再次打开设置面板将会导致app崩溃的问题
- 修复播放详情页设置面板当前音量显示格式问题

### 其他

- 升级 React Native 到 v0.71.5

## [1.0.3](https://github.com/lyswhut/lx-music-mobile/compare/v1.0.2...v1.0.3) - 2023-03-26

### 修复

- 修复歌单详情页内歌曲最多只加载30首的问题

## [1.0.2](https://github.com/lyswhut/lx-music-mobile/compare/v1.0.1...v1.0.2) - 2023-03-26

### 优化

- 竖屏下的首页允许滑动切换页面（恢复v0.x.x的切页操作）
- 优化更新语言、主题设置时的流畅度

### 其他

- 启用新架构

## [1.0.1](https://github.com/lyswhut/lx-music-mobile/compare/v1.0.0...v1.0.1) - 2023-03-26

### 修复

- 修复在线列表翻页问题

## [1.0.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.15.5...v1.0.0) - 2023-03-26

- 同步功能，该功能不支持与PC端v2.2.0之前的版本使用
- 新增聚合搜索，注：由于这个方式需要对各个源的结果进行排序，所以需要以“歌曲名 歌手”的顺序输入（例如：突然的自我 伍佰），否则排序后的结果可能不是你想要的

## [0.15.5](https://github.com/lyswhut/lx-music-mobile/compare/v0.15.4...v0.15.5) - 2023-01-02

### 修复

- 修复导入PC端v2列表文件歌曲信息转换丢失的问题
- 修复上面问题导致的tx源评论加载失败的问题

## [0.15.4](https://github.com/lyswhut/lx-music-mobile/compare/v0.15.3...v0.15.4) - 2022-12-10

### 修复

- 修复播放详情页歌词翻译、罗马音歌词匹配问题

## [0.15.3](https://github.com/lyswhut/lx-music-mobile/compare/v0.15.2...v0.15.3) - 2022-12-10

### 修复

- 修复鸿蒙系统下的崩溃问题

## [0.15.2](https://github.com/lyswhut/lx-music-mobile/compare/v0.15.1...v0.15.2) - 2022-12-10

### 修复

- 修复潜在的歌词解析导致应用崩溃问题

## [0.15.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.15.0...v0.15.1) - 2022-12-10

### 修复

- 修复某些歌曲的桌面歌词翻译或罗马音没有显示的问题
- 修复kg某些歌单链接无法打开的问题

## [0.15.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.14.3...v0.15.0) - 2022-11-20

### 新增

- 支持导入PC端v2版本的列表数据
- 添加kg源罗马音歌词的支持
- 支持打开波点音乐歌单（需在酷我源打开）

### 修复

- 支持单行多时间标签歌词解析，修复某些歌词会出现时间标签的问题
- 修复某些类型的kg歌单无法导入的问题
- 修复异常歌单、歌曲数据导致的崩溃问题（#157）

### 其他

- 升级react-native到 v0.68.5

## [0.14.3](https://github.com/lyswhut/lx-music-mobile/compare/v0.14.2...v0.14.3) - 2022-09-03

### 修复

- 修复因音源的域名到期导致的音源失效的问题

## [0.14.2](https://github.com/lyswhut/lx-music-mobile/compare/v0.14.1...v0.14.2) - 2022-08-18

### 优化

- 为tx、kw源添加 Flac 24bit 音质显示，注：由于之前没有记录此音质，所以之前收藏的歌曲信息中不包含它

### 修复

- 修复排行榜在旋转屏幕后，选中的榜单被重置回第一个的问题
- 修复企鹅音乐搜索失效的问题

## [0.14.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.14.0...v0.14.1) - 2022-07-09

### 优化

- 添加“弹出键盘时自动隐藏播放栏”设置，默认启用（原来的行为），若在某些设备上播放栏无法显示时则可以关闭此设置
- 优化切歌时桌面歌词的切换动画显示
- 暂停播放时自动隐藏桌面歌词
- 在我的列表-列表名左侧添加了一个图标，以表示此处可以点击切换列表

### 修复

- 修复tx源搜索失效的问题

## [0.14.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.13.0...v0.14.0) - 2022-06-17

### 新增

- 新增设置-桌面歌词-单行歌词设置，默认关闭，启用后只显示一行歌词，超出窗口宽度自动滚动到末尾
- 新增设置-桌面歌词-显示歌词切换动画，默认启用，如果你觉得切换动画影响视觉可以将其关闭
- 新增设置-基本设置-启动后自动播放音乐，默认关闭

### 优化

- 支持mg源的歌词翻译（之前添加的歌曲需要去设置清空缓存才会刷新歌词）
- 添加歌曲列表更新操作的二次确认
- 添加导入文件错误时的指引提示

### 修复

- 修复桌面歌词转繁体设置不立即生效的问题
- 修复搜索、歌单、排行榜列表可能在切换新内容后出现上次列表内容的残留问题（#118）
- 修复在某些系统上播放音乐会导致应用崩溃的问题（#129）
- 修复停止播放后的播放器状态清理问题

### 文档

移动版文档已迁移到：<https://lyswhut.github.io/lx-music-doc/mobile>

## [0.13.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.12.0...v0.13.0) - 2022-05-22

- 新增设置-播放设置-显示歌词罗马音，默认关闭，注：目前只有网易源能获取到罗马音歌词（得益于 Binaryify/NeteaseCloudMusicApi/pull/1523），如果你知道其他源的歌词罗马音获取方式，欢迎PR或开issue交流！
- 新增黑、白桌面歌词主题

## [0.12.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.11.1...v0.12.0) - 2022-04-16

- 为搜索、歌单、排行榜的歌曲菜单添加分享“分享歌曲”按钮
- 新增设置-基本设置-分享设置，它用于控制歌曲菜单的分享行为，默认使用系统分享

## [0.11.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.11.0...v0.11.1) - 2022-03-20

### 修复

- 修复播放栏在某些设备不显示的问题

## [0.11.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.10.3...v0.11.0) - 2022-03-19

### 新增

- 新增“点击列表里的歌曲时自动切换到当前列表播放”设置，此功能仅对歌单、排行榜有效，默认关闭
- 添加试听接口，这是测试接口、临时接口都不可用时最后的选择...

### 优化

- 过滤tx源某些不支持播放的歌曲，解决播放此类内容会导致意外的问题
- 备份与恢复兼容单个列表文件的导入
- 添加通知权限的检查提醒，点击“不再提示”后，将会在设置-清空缓存后才会恢复提示

### 修复

- 修复Android 12下的桌面歌词锁定后还是无法在应用外点击歌词后面下面的内容的问题

### 其他

- 升级React native到v0.67.4

## [0.10.3](https://github.com/lyswhut/lx-music-mobile/compare/v0.10.2...v0.10.3) - 2022-01-28

### 优化

- 优化kw源英文与翻译歌词的匹配

### 修复

- 修复桌面歌词播放器会导致应用崩溃的问题

## [0.10.2](https://github.com/lyswhut/lx-music-mobile/compare/v0.10.1...v0.10.2) - 2022-01-22

### 修复

- 修复某些系统下的虚拟导航栏会导致播放栏隐藏的问题（react-native v0.67.x导致的）

### 其他

- 降级react-native到 v0.66.4

## [0.10.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.10.0...v0.10.1) - 2022-01-22

### 优化

- 优化通知栏的更新机制，尝试修复魅族的通知栏图片不显示的问题
- 我的列表-列表名的右击菜单更新已收藏的在线列表时，将始终重新加载，不再使用缓存，解决在原平台更新歌单后，在LX点击更新可能看到的还是在原平台更新前的歌单的问题

### 修复

- 修复tx源无搜索结果的问题
- 修复小米等设备下面的手势提示线背景颜色为黑色的问题

### 其他

- 升级React native到v0.67.1

## [0.10.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.9.2...v0.10.0) - 2021-12-30

### 新增

- 同步功能新增对列表位置调整的支持（需v1.15.3以上的PC端版本才支持）
- 新增播放详情页歌词字体大小调整设置，可在详情页右上角的按钮进行调整
- 新增同步服务地址历史列表功能
- 横屏播放详情页新增评论入口
- 我的列表歌曲三个点的菜单新增复制歌曲名

### 优化

- 修改对播放模块的调用，杜绝应用显示正在播放的歌曲与实际播放歌曲不一致的问题（这是播放模块歌曲队列与应用内歌曲队列在某些情况下出现不一致时导致的）
- 支持PC端同步功能添加对列表顺序调整的控制，确保手动调整位置后的列表与不同的电脑同步时，列表位置不会被还原
- 调整横屏下的导航栏、播放详情页布局，提高屏幕空间利用率并使其更易操作
- 调整歌单类别、我的列表弹出层界面
- 播放栏移除上一曲按钮，将多出来的空间加给播放、下一曲按钮
- 现在点击、长按播放栏歌曲标题也可以进入详情页、定位当前播放歌曲了

### 修复

- 修复kw源某些歌曲的歌词提取异常的问题

### 其他

- 升级react-native到v0.66.4

## [0.9.2](https://github.com/lyswhut/lx-music-mobile/compare/v0.9.1...v0.9.2) - 2021-11-28

### 优化

- 添加应用初始化出错时的错误捕获输出
- 优化歌词自动换源机制

### 修复

- 修复因kw源歌词接口停用导致该源歌词获取失败的问题

### 其他

- 更新react-native到v0.66.3
- 更新Exoplayer到v2.16.0

## [0.9.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.9.0...v0.9.1) - 2021-10-23

### 修复

- 修复删除列表时会导致应用崩溃的问题
- 修复原生代码导致的错误日志记录

## [0.9.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.8.3...v0.9.0) - 2021-10-22

### 新增

- 新增歌曲评论显示，可在播放详情页进入。（与PC端一样，目前仅支持显示部分评论）
- 新增播放、收藏整个排行榜功能，可长按排行榜名字后在弹出的菜单中操作
- 新增单个列表导入/导出功能，可以方便分享歌曲列表，可在点击“我的列表”里的列表名右侧的按钮后弹出的菜单中使用
- 新增删除列表前的确认弹窗，防止误删列表

### 优化

- 添加更多同步功能的日志记录

### 修复

- 修复kg源的歌单链接无法打开的问题
- 修复同一首歌的URL、歌词等同时需要换源时的处理问题
- 修复在排行榜页面无法时无法通过点击我的列表图标切换到我的列表的问题

### 其他

- 更新react-native到v0.66.1

## [0.8.3](https://github.com/lyswhut/lx-music-mobile/compare/v0.8.2...v0.8.3) - 2021-10-07

### 修复

- 修复我的列表搜索无法搜索小括号、中括号等字符，并会导致应用崩溃的问题
- 修复使用同步功能同步完成后，列表没有被保存，导致下次再连接同步时被同步新增的歌曲被移除的问题（此问题由v0.8.2的存储切片改造引入的）

### 其他

- 更新React native到v0.66.0

## [0.8.2](https://github.com/lyswhut/lx-music-mobile/compare/v0.8.1...v0.8.2) - 2021-10-02

### 优化

- 缓冲进度条颜色
- 优化数据存储，若需要存储的数据过大时会将数据切片后存储，现在存储大列表不会导致列表丢失了

### 修复

- 修复随机播放模式下在同列表切其他歌曲不会清空已播放列表的问题
- 修复歌曲播放出错时的URL刷新问题

## [0.8.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.8.0...v0.8.1) - 2021-09-16

### 优化

- 添加更多错误信息的记录

### 修复

- 修复潜在的获取缓存大小报错问题
- 修复mg排行榜无法加载的问题
- 修复列表导出失败时的提示信息缺失翻译的问题
- 修复 Android 11 导入列表时，不显示备份文件的问题
- 修复其他应用播放声音时，软件临时暂停播放后通知栏的状态仍显示正在播放的问题

## [0.8.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.7.1...v0.8.0) - 2021-09-06

### 新增

- 添加对通知栏歌曲进度条的支持

### 修复

- 修复某些情况下桌面歌词会导致APP崩溃的问题
- 修复从电脑浏览器复制的企鹅歌单链接无法打开的问题

### 其他

- 升级React native到v0.65.1
- 升级播放模块`react-native-track-player`到v2版本，优化通知栏歌曲信息显示逻辑

## [0.7.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.7.0...v0.7.1) - 2021-08-23

### 修复

- 修复无法从歌单界面打开网易歌单详情的问题

## [0.7.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.6.2...v0.7.0) - 2021-08-22

如果你喜欢并经常使用洛雪音乐，并想要第一时间尝鲜洛雪的新功能，可以加入测试企鹅群768786588，
注意：测试版的功可能会不稳定，打算潜水的勿加。

### 新增

- 新增横屏状态下的播放详情页
- 新增橙、粉、灰主题色
- 新增桌面歌词的字体大小、透明度设置
- 新增我的列表内歌曲搜索定位功能

### 调整

- 为了与搜索、歌单操作栏位置统一，现将我的列表-收藏的列表操作栏由底部挪到顶部

### 修复

- 修复tx源的歌词无法显示的问题
- 修复随机播放模式下使用稍后播放功能会导致歌曲单曲循环的问题
- 修复某些情况下桌面歌词会导致APP崩溃的问题

## [0.6.2](https://github.com/lyswhut/lx-music-mobile/compare/v0.6.1...v0.6.2) - 2021-08-11

### 优化

- 优化设置界面的输入框输入机制，现在只要键盘收起即可自动保存输入的内容
- 添加在启用桌面歌词时对悬浮层权限的检查，这应该可以修复某些设备上点击启用桌面歌词时不显示无权限弹窗也不显示桌面歌词的情况

### 变更

- 不再自动聚焦定时退出、调整位置弹窗内的输入框，这应该可以修复某些设备无法在这两个地方弹出键盘的问题

### 修复

- 修复启用桌面歌词时的权限提示弹窗会导致应用报错的问题
- 修复我的列表无法更新从收藏的排行榜的问题

## [0.6.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.6.0...v0.6.1) - 2021-08-08

### 修复

- 修复随机播放下无法切歌的问题

## [0.6.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.5.3...v0.6.0) - 2021-08-08

### 新增

- 新增局域网同步功能（实验性，首次使用前建议先备份一次列表），此功能需要配合PC端使用，移动端与PC端处在同一个局域网（路由器的网络）下时，可以多端实时同步歌曲列表，使用问题请看"常见问题"。
- 新增桌面歌词

### 优化

- 优化退出应用的机制，现在在需要退出应用的场景将会完全退出应用

### 修复

- 修复某些情况下出现恢复播放信息失败的问题
- 修复删除列表中正在播放的歌曲时会自动跳到第一首的问题
- 修复因其他应用需要播放声音而暂停播放音乐时歌词不会暂停播放导致恢复播放后歌词与播放进度不一致的问题

## [0.5.3](https://github.com/lyswhut/lx-music-mobile/compare/v0.5.2...v0.5.3) - 2021-07-23

### 修复

- 修复歌曲缓存失效的问题

## [0.5.2](https://github.com/lyswhut/lx-music-mobile/compare/v0.5.1...v0.5.2) - 2021-07-22

### 优化

- 优化mg源打开歌单的链接兼容

### 修复

- 修复单曲循环播放时循环次数为偶数时歌词不重新播放的问题
- 添加针对进入歌词界面时某些情况下会弹出`scrollToIndex out of range: requested index ...`崩溃错误弹窗的处理
- 修复导入kg歌单最多只能加载100、500首歌曲的问题。注：现在可以加载1000+首歌曲的歌单，但出于未知原因会导致部分歌曲无法加载（可能是无版权导致的），目前酷狗码仍然最多只能加载500首歌

## [0.5.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.5.0...v0.5.1) - 2021-07-05

### 优化

- 添加切换播放模式时的文字提示
- 优化单首歌曲的添加弹窗操作，当选择当前歌曲已存在目标列表时（列表名灰色显示），会将当前歌曲从目标列表移除，否则将当前歌曲添加到目标列表，添加在弹窗内对歌曲的添加、移动、删除操作时的文字提示

### 修复

- 修复mg源搜索失效的问题

### 移除

- 因wy源的歌单列表已没有“最新”排序的选项，所以现跟随移除wy源歌单列表按“最新”排序的按钮

## [0.5.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.4.2...v0.5.0) - 2021-06-13

### 新增

- 新增“其他应用播放声音时，自动暂停播放”设置，默认开启
- 新增“添加歌曲到列表时的位置”设置，可选项为列表的“顶部”与“底部”
- 新增“显示歌词翻译设置”，默认关闭

### 变更

- 添加歌曲到列表时从原来的底部改为顶部，若想要恢复原来的行为则可以去更改“添加歌曲到列表时的位置”设置项

## [0.4.2](https://github.com/lyswhut/lx-music-mobile/compare/v0.4.1...v0.4.2) - 2021-06-06

### 优化

- 优化wy源歌单导入匹配，现在存在链接外的其他字符也可以打开歌单了

### 修复

- 修复定时播放开启歌曲播放完毕再停止时，若倒计时已结束会导致无法播放歌曲的问题
- 修复打开歌单失败时会导致应用崩溃的问题
- 修复打开kw歌单失败时会无限重试的问题
- 尝试修复弹出菜单、列表位置不正确的问题
- 修复打开kg源歌单链接失败的问题
- 尝试修复有时候进入播放详情歌词界面时会导致应用UI被冻结的问题
- 修复有时候进入播放详情页时歌曲封面大小显示不正确的问题

## [0.4.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.4.0...v0.4.1) - 2021-05-30

### 修复

- 修复定时播放开启歌曲播放完毕再停止时，若倒计时已结束会导致无法播放歌曲的问题

## [0.4.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.3.3...v0.4.0) - 2021-05-30

### 新增

- 新增我的列表中已收藏的在线列表的更新功能。注意：这将会覆盖本地的目标列表，歌曲将被替换成最新的在线列表（与PC端的同步一样）
- 歌曲添加、移动弹窗新增创建新列表功能
- 新增定时退出播放

### 优化

- 优化应用布局对手机系统字体大小的适配
- 调整歌单详情页，现在在歌单详情页按手机上的返回键将会返回歌单列表，而不是直接退出APP
- 优化进入播放详情页、歌单详情页的动画效果

### 修复

- 尝试修复某些情况下进播放详情歌词界面时报错的问题

## [0.3.3](https://github.com/lyswhut/lx-music-mobile/compare/v0.3.2...v0.3.3) - 2021-05-25

### 修复

- 尝试修复软件启动时恢复上一次播放的歌曲可能导致软件崩溃的问题
- 尝试修复播放详情页歌词导致UI冻结的问题
- 修复企鹅音乐搜索歌曲没有结果的问题

### 其他

- 整合日志记录
- 更新 exoPlayer 到 2.14.0

## [0.3.2](https://github.com/lyswhut/lx-music-mobile/compare/v0.3.1...v0.3.2) - 2021-05-23

### 修复

- 修复手机分享的wy歌单、某些tx、kg歌单无法打开的问题
- 修复打开空的歌单时，点击播放全部会导致应用崩溃的问题
- 修复企鹅音乐搜索歌曲没有结果的问题

## [0.3.1](https://github.com/lyswhut/lx-music-mobile/compare/v0.3.0...v0.3.1) - 2021-05-22

### 修复

- 修复进入播放详情歌词界面后的屏幕常亮不会被取消的问题

## [0.3.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.2.0...v0.3.0) - 2021-05-22

### 新增

- 新增通过歌单链接打开歌单的功能

### 优化

- 切换到播放详情歌词界面时将阻止屏幕息屏

### 修复

- 修复一个导致崩溃日志写入文件前会导致APP崩溃的莫名其妙问题

## [0.2.0](https://github.com/lyswhut/lx-music-mobile/compare/v0.1.7...v0.2.0) - 2021-05-21

### 新增

- 新增竖屏下的播放详情页

## [0.1.7](https://github.com/lyswhut/lx-music-mobile/compare/v0.1.6...v0.1.7) - 2021-05-20

### 优化

- 修改歌单导入流程，添加对歌单导入错误的捕获

### 修复

- 修复在系统暗主题下，应用内文字输入框的字体会变成白色的问题

## [0.1.6](https://github.com/lyswhut/lx-music-mobile/compare/v0.1.5...v0.1.6) - 2021-05-18

### 优化

- 改进软件错误处理，添加对软件崩溃的错误日志记录，可在设置-其他查看错误日志历史。注：清理缓存时日志也将会被清理

### 修复

- 修复显示版本更新弹窗会导致应用崩溃的问题

## [0.1.5](https://github.com/lyswhut/lx-music-mobile/compare/v0.1.4...v0.1.5) - 2021-05-18

### 修复

- 修复修复协议弹窗可以被绕过的问题
- 修复从在线列表使用稍后播放功能播放歌曲时，歌曲封面不显示的问题
- 修复正在播放“稍后播放”的歌曲时，对“稍后播放”前播放的列表进行添加、删除操作会导致切歌的问题

## [0.1.4](https://github.com/lyswhut/lx-music-mobile/compare/v0.1.3...v0.1.4) - 2021-05-16

### 修复

- 修复获取在线列表时快速切换会导致APP闪退的问题

## [0.1.3](https://github.com/lyswhut/lx-music-mobile/compare/v0.1.2...v0.1.3) - 2021-05-16

### 优化

- 添加导入提示，兼容从PC端“全部数据”类型的备份文件中导入歌单
- 添加全局异常错误捕获，现在一般情况下APP崩溃前会弹窗提示错误信息。

## [0.1.2](https://github.com/lyswhut/lx-music-mobile/compare/v0.1.1...v0.1.2) - 2021-05-16

### 优化

- 在搜索、歌单、排行榜列表多选音乐后点菜单中的播放将会把已选的歌曲添加到试听列表播放

### 修复

- 修复播放模块没拉取最新代码导致播放器存在无法从通知栏停止等问题

## [0.1.1] - 2021-05-15

- v0.1.1版本发布 🎊 🎉
