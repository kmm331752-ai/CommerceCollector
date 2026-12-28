# 更新日志与版本更新解析 / Changelog & Update Breakdown

> **每次版本更新规则**：每个版本都会在此记录「**更新解析（本次更新了什么 / 解决了什么痛点 / 升级注意事项）**」，并在 GitHub Releases 同步发布，方便用户快速了解改动。  
> **Release Policy**: Every release includes a structured **What Changed** breakdown covering new features, bug/security fixes, UX improvements, and SHA-256 verification.

---

## [v0.5.6-preview.20261228.2] — 2026-12-28

### 本次更新解析（更新了什么）

#### 1. 问题修复（高 DPI 界面显示缺陷）
- **修复画册导入预览表格在 150% / 200% 高 DPI 缩放下的数值截断**：
  - 此前在 150% / 200% 系统缩放下，「供应商画册批量建档」预览行中的起订量列宽较窄（`70px`），导致未聚焦状态下实际起订量 `200` 仅可见 `20`（虽数据库写入正确，但容易造成人工核对采购数量误判）。
  - 本版已将画册预览表列宽调整为 **货号 `120px`、单价 `120px`（输入框最小 `100px`）、币种 `84px`、起订量 `112px`（输入框最小 `94px`）**，收紧单元格与输入框左右内边距并启用等宽数字（`tabular-nums`）。
  - 实机 150%（`1280×720`）与 200%（`960×540`）高 DPI 复验：`35`、`200`、`1289.75`、`10000` 均无需点击即可完整清晰辨识，页面零横向溢出。
- **修复开发测试脚本路径兼容性**：桌面端 IPC 校验单测改为基于脚本位置解析路径，在任意工作目录运行均可稳定通过。

#### 2. 安装包校验（SHA-256）
- **安装包**：`CommerceCollector-Setup-0.5.6-preview-x64.exe`（598,656,227 bytes）
- **SHA-256**：`CE81B0A499AACF1D4D8A29F16742A81CC36256534E732754C7B55411BF7EB8CA`

### English Summary (What Changed)
- **Fixed High-DPI Numeric Truncation**: Widened the supplier catalog preview table columns (SKU `120px`, Price `120px`, Currency `84px`, MOQ `112px`) with compact padding and `tabular-nums` so unfocused values like `200`, `10000`, `35`, and `1289.75` render completely at both 150% and 200% Windows DPI scaling with zero clipping.
- **SHA-256**: `CE81B0A499AACF1D4D8A29F16742A81CC36256534E732754C7B55411BF7EB8CA`

---

## [v0.5.6-preview.20261228] — 2026-12-28

### 本次更新解析（中文 · What Changed）

#### 1. 新增了什么功能？
- **供应商画册升级为一级入口 + 原图无损抽取**：
  - 在「商品资料库」顶栏和「本地导入」页直接新增画册导入入口，导入供应商发来的 **PDF / Word (`.docx`) / PPT (`.pptx`) / Excel** 画册即可自动识别商品清单与报价并批量建档。
  - 集成 `pypdf` 与 Office 媒体提取，可一键**无损抽出画册内嵌高清商品原图**并自动 SHA-256 去重、过滤小图标、打「画册原图」标签入素材库。
- **浏览器剪藏入库全局直达提示条**：
  - 通过 Chrome/Edge 剪藏扩展发送页面或分组高清原图后，桌面端立即在右下角弹出非阻塞提示条，显示收到的标题与图片数量，一键直达「查看任务队列」或「去素材库审片」。
- **RSS / Atom / RSSHub 订阅源自动追更**：
  - 在「设置 → 下载工具」新增订阅源管理卡片，支持订阅设计灵感源、竞品动态或 RSSHub 链接，自动抽取高清配图（并升级国内 CDN 原图）、SHA-256 去重并打标签入库。
- **AI 2× / 4× 画质超分放大（可选外接 Real-ESRGAN + 高精兜底）**：
  - 支持在「素材库 → 工作流 → 加工」中对选中图片执行 2×/4× 超分放大；配置 `realesrgan-ncnn-vulkan` 时调用 GPU 超分，未安装时自动回退 Pillow Lanczos + 锐化兜底，结果自动挂入母子衍生血缘。
- **网页正文深度去噪**：
  - 集成 `trafilatura`，将商品页与参考网页转为供 AI 分析的干净 Markdown，自动剔除导航、广告与页脚噪声。
- **创意工作流中枢与国内采集增强（累计合入）**：
  - 新增嵌套/智能动态集合、1–5 星审片评级、快速审片灯箱、视频批处理（静音/提音轨/压缩/封面/GIF）、情绪板与详情长图拼图、电商平台直通包、剪映/PR `FCPXML` 时间线导出、Eagle / Notion 导出、离线 HTML 交付画廊、工作流预设；
  - 新增国内 9 大 CDN 原图无损升级、按需外接 `BBDown` / `lux` / `N_m3u8DL-RE` / `aria2c`、外接直播录制热目录监听，以及 SQLite 在线热备份与 320px WebP 缩略图缓存。

#### 2. 修复了哪些关键问题与安全隐患？
- **修复长视频拖动播放失败**：自定义本地素材协议从一次性读入改为支持 HTTP `206 Partial Content` 流式字节分段响应，实测 17 分钟视频加载并拖动至 80% 耗时约 160 ms。
- **收紧安全与隐私边界**：
  - AI 超分 IPC 回执改用白名单投影，不再向前端界面暴露本机磁盘绝对路径；
  - 声明式外部插件清单严格校验布尔类型（拒绝字符串 `"false"` 误开本地权限），并将本地桥接媒体下载与重定向严格限定在已配置同源地址；
  - 统一更新源检查、浏览器剪藏桥接与后端采集引擎的公网 IPv4/IPv6 与 DNS 校验，拦截 IPv4-mapped IPv6 回环（如 `::ffff:7f00:1`）、基准测试网段 `198.18.0.0/15`、混合 DNS 与空 DNS 结果。
- **深色模式与老库升级打磨**：修复深色主题标签对比度与工作流下拉框宽度；运行任务页改为 9 列紧凑默认布局；实测从旧版 v0.5.6 数据库无损升级并完整保留既有商品与素材绑定。

#### 3. 安装包校验与注意事项
- **安装包**：`CommerceCollector-Setup-0.5.6-preview-x64.exe`（598,656,108 bytes）
- **SHA-256**：`61321C505EFC2CEF742EBEC726130B9B0148CF70FD39A6FED0153FE23302AB27`
- **说明**：预览版尚未附加商业代码签名证书（Windows SmartScreen 提示属正常现象）；外部可选 CLI 工具（`gallery-dl`、`BBDown`、`lux`、`N_m3u8DL-RE`、`aria2c`、`realesrgan-ncnn-vulkan`）按需自行安装配置。

---

### English Summary (What Changed)

- **New**: First-class supplier catalog import (`PDF/DOCX/PPTX/XLSX`) + `pypdf`/Office lossless embedded image extraction; global browser clipper arrival banner; `trafilatura` HTML boilerplate removal; `feedparser` RSS/Atom/RSSHub auto-sync; optional `realesrgan-ncnn-vulkan` 2×/4× AI upscaling (with Lanczos fallback & asset lineage); full creative workflow hub (smart collections, ratings, video batch, collages, FCPXML/Eagle/Notion/offline HTML gallery exports, SQLite hot backup).
- **Fixed**: HTTP `206` byte-range streaming for instant long-video seeking (~160 ms on 17-min video); path redaction on upscale IPC responses; strict boolean validation on plugin manifests + origin-scoped local bridge downloads; unified public IPv4/IPv6 & fail-closed DNS SSRF checks across update check, clipper bridge, and engine; Dark Mode contrast & compact table polish; verified lossless upgrade from legacy v0.5.6 databases.
- **SHA-256**: `61321C505EFC2CEF742EBEC726130B9B0148CF70FD39A6FED0153FE23302AB27`

---

### 后续版本更新解析模板（维护规范）

每次发布新版本时，按以下结构追加新章节并同步至 GitHub Release Notes：
1. **新增功能（Added）**：面向用户说明新入口与使用场景；
2. **问题修复与安全改进（Fixed & Security）**：说明修复的具体症状与边界；
3. **界面与性能优化（Improved）**：说明交互变化或实测提速数据；
4. **安装包校验与升级提示（Checksum & Upgrade Notes）**：附完整文件名、字节数与 `SHA-256`。
