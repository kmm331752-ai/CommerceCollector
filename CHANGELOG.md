## v1.0.0 — Global Bilingual Milestone, 18-Shot Gallery & Packaged E2E Closeout (2026-12-31)

> **Installer**: `CommerceCollector-Setup-1.0.0-x64.exe` (`511,903,381` bytes · 488.2 MB)  
> **SHA-256**: `0DE96827E4874EAE6E6704E46ABF680D13835EE026E6039D0152E1FBB6302021`

### What Changed / 本次更新解析
- **100% Pure English UI Mode (`en-US`)**: Cleared the last remaining residual Chinese UI strings across Product Library filters & pagination, Asset Library card badges/actions/table columns, Workflow Hub export controls, URL Collection status bar, AI provider selector, and Settings Advanced Hot Backup / Hot-Folder sections.
- **3 New Real Bilingual Feature Showcases (18-Shot Gallery)**: Added real Windows captures for the **Sourcing Profit & Margin Calculator + Supplier MOQ Tiers**, **Multi-Workspace Project Manager**, and **AI Vision Auto-Tagging & Visual Search Indexing** across the website and all 5 READMEs.
- **Pillow 14 Compatibility & Expanded Packaged E2E**: Replaced deprecated `Image.getdata()` with `get_flattened_data()` (zero pytest warnings) and expanded the packaged Windows Electron + `engine.exe` E2E test suite to verify Profit Calculator, Multi-Workspace lifecycle, and AI Vision Auto-Tagging end-to-end.

---

# 更新日志与版本更新解析 / Changelog & Update Breakdown

> **每次版本更新规则**：每个版本都会在此记录「**更新解析（本次更新了什么 / 解决了什么痛点 / 升级注意事项）**」，并在 GitHub Releases 同步发布，方便用户快速了解改动。GitHub Releases 自动仅保留**最近 5 个正式发布版本**（更早版本会自动归档清理，历史变更说明仍可在本文档查阅）。  
> **Release Policy**: Every release includes a structured **What Changed** breakdown covering new features, bug/security fixes, UX improvements, and SHA-256 verification. GitHub Releases automatically retains only the **5 most recent published releases**.

---

## [v0.9.0] — 2026-12-30

### 本次更新解析（更新了什么）
- **选品利润计算器 & 采购对比表导出（Excel / PDF）**：内置 **Amazon FBA / TikTok Shop / Shopify DTC / 淘宝天猫 / 拼多多** 佣金与物流费率模板，自动联动 1688 成本、供应商多阶梯报价（MOQ）、多币种汇率，实时计算单件净利、毛利率、ROI、保本售价与最大可承受广告费，并支持在商品详情或商品库一键导出带样式的 **Excel（含利润对比+供应商报价双 Sheet）** 或 **PDF 采购决策汇报**。
- **多工作空间 / 项目分库无感切换**：顶部栏新增项目资料库切换器与管理弹窗，支持按店铺、客户或品类创建多个相互独立的本地资料库（独立 SQLite 数据库、缩略图缓存与备份），一键无感切换并自动重注 DPAPI 加密凭据，原有默认主资料库 100% 保持原封不动。
- **图片视觉自动打标与自然语言检索**：素材工作流新增「一键视觉打标」，优先调用已配置的多模态视觉大模型，未配置 API Key 时无缝使用 100% 离线本地视觉分析器（自动识别白底棚拍/暗调质感/生活场景、暖冷色调、极简/高饱和风格、1:1/竖版/横版构图与细节复杂度），写入标签与 `[Vision]` 视觉摘要（保留人工批注），让无文字商品图与灵感图立刻支持「以文搜图」与标签秒筛。

#### 安装包校验（SHA-256）
- **安装包**：`CommerceCollector-Setup-0.9.0-x64.exe`（511,900,313 bytes，约 488.2 MB）
- **SHA-256**：`91CCF7064B931C439ED42E92ED0183B0FD871B88ACF49D4EB3AFD99ED7B12D20`

### English Summary (What Changed in v0.9.0)
- **Sourcing Profit & Margin Calculator + Purchase Comparison Export (Excel / PDF)**: Built-in Amazon FBA, TikTok Shop, Shopify DTC, Taobao/Tmall & PDD fee templates linked to 1688 unit cost, supplier MOQ quote tiers, and FX conversion — computes net profit, margin %, ROI, break-even price & max CPA, and exports executive `.xlsx` or `.pdf` reports in 1 click.
- **Multi-Workspace / Project Profile Switcher**: Create and switch isolated local SQLite workspaces per store, client, or category from the top bar with independent caches & backups (default workspace stays 100% untouched).
- **AI Vision Auto-Tagging & Visual Search Indexing**: Hybrid multimodal Vision LLM + fast 100% offline local visual analyzer indexing scene, style, tone, composition & surface tags directly into Tag Filters and Text Search.
- **SHA-256**: `91CCF7064B931C439ED42E92ED0183B0FD871B88ACF49D4EB3AFD99ED7B12D20`

---

## [v0.8.1] — 2026-12-30

### 本次更新解析（更新了什么）
- **安装包深度瘦身（`572.5 MB → 488.15 MB`，直降 84.4 MB，零功能删减）**：
  - 切换至官方 `GyanD/codexffmpeg` `ffmpeg-9.1-essentials_build`（`105.5 MB` + `105.3 MB` 替代重复打包的 231 MB × 2 完整静态包），解压体积立省 **251.6 MB**，视频批处理、自动去气口、人声分离、封面抽帧与动图导出 100% 保持一致；
  - 清理 `app.asar` 中 5,645 个无用前端开发依赖（`37.78 MB → 1.87 MB`，体积缩减 **95%**）；
  - 裁剪 Electron / Chromium 无用语言包与未使用的更新辅助程序、清理引擎非运行期 `.pdb`/`.lib`/`.d.ts`，并开启 NSIS `compression: "maximum"` 固实 LZMA 压缩，解压占用由 `1,918 MB` 降至 `1,532 MB`（省 **385.8 MB**）。
- **桌面端 100% 核心工作区双语收官（中文 / English）**：全面覆盖平台采集、本地导入、运行队列、素材库主界面与筛选栏、工作流中心、极速审片灯箱、商品详情、画册导入弹窗、AI 任务中心与设置页（通用/存储）。
- **打包态 OCR / 抠图引擎复核**：实机验证打包态内嵌 `rapidocr`、`onnxruntime`、`ffmpeg 9.1-essentials`、`yt-dlp`、`sqlite-vec` 与防篡改完整性校验全部就绪。

#### 安装包校验（SHA-256）
- **安装包**：`CommerceCollector-Setup-0.8.1-x64.exe`（511,865,546 bytes，约 488.15 MB）
- **SHA-256**：`0FC2E368DAB3A625AA80B571EBA89C7E18907FF94EB13D2F5428415B5F2B8A0C`

### English Summary (What Changed in v0.8.1)
- **Major Installer Slimming (`572.5 MB → 488.15 MB`, -84.4 MB, Zero Feature Loss)**: Switched to official FFmpeg 9.1 Essentials (`105.5 MB` + `105.3 MB`), trimmed `app.asar` by 95% (`37.78 MB → 1.87 MB`), stripped unused Chromium/Electron locale packs and updater helpers, and enabled solid LZMA maximum compression (saving 385.8 MB unpacked on disk).
- **Complete Desktop Bilingual UI (`en-US` / `zh-CN`)**: Extended native English coverage across Platform Collection, Local Import, Task Queue, Asset Library, Creative Workflow Hub, Fast Review Lightbox, Product Detail, Catalog Import, AI Task Center, and Settings.
- **Verified Packaged OCR & Cutout Runtime**: Confirmed bundled `rapidocr`, `onnxruntime`, `ffmpeg 9.1-essentials`, `yt-dlp`, `sqlite-vec`, and Electron Fuses integrity checks pass packaged E2E (`16.8s`).
- **SHA-256**: `0FC2E368DAB3A625AA80B571EBA89C7E18907FF94EB13D2F5428415B5F2B8A0C`

---

## [v0.8.0] — 2026-12-30

### 本次更新解析（更新了什么）
- **选品看板视图（Kanban）**：商品资料库新增 `列表 / 网格 / 看板` 三态切换，支持按「未评估 → 考虑中 → 入选候选 → 已选定 → 已排除」拖拽或下拉一键推进选品进度。
- **批量重命名规则引擎 & 目录模板导出**：素材工作流支持按 `{sku}_{index:02d}_{color}_{tier}` 规则与 `{platform}/{sku}` 子目录模板实时预览、安全防冲突复制导出。
- **全库健康体检与安全空间清理中心**：在「设置 → 存储」新增一键全库体检，统计失效原文件记录、SHA-256 重复副本可释放空间、缩略图缓存（`cache/thumbs`）与 SQLite 体积，支持显式确认后安全分项清理与 `VACUUM` 压缩（绝不删除唯一原文件）。
- **应用内价格波动告警中心 & 短视频口播脚本生成器**：首页与设置页直显未读涨跌告警并支持一键已读；商品详情新增「生成短视频脚本」弹窗，一键生成 30s/45s/60s 黄金钩子、分镜表与核心卖点卡（离线也可用内置结构化模板）。
- **双语覆盖深化 & 11 项工具快捷安装命令**：扩展首页、商品库、命令面板、工具向导与内置 6 章路径气泡教程的 `zh-CN / en-US` 双语支持；11 项可选工具新增官方下载直链 + 一键复制安装命令（`winget` / `pip`）。

#### 安装包校验（SHA-256）
- **安装包**：`CommerceCollector-Setup-0.8.0-x64.exe`（600,360,711 bytes，约 572.5 MB）
- **SHA-256**：`D697A0C179CD7069625A801CDE05D7B5F3861A2FA1B549E6BF7ECE77F8A4A884`

### English Summary (What Changed in v0.8.0)
- **Product Sourcing Kanban Board**: Drag-and-drop or quick-move products across Unreviewed → Considering → Shortlisted → Selected → Rejected inside Product Library.
- **Batch Rename & Structured Folder Export Engine**: Live preview and safe copy-export using `{sku}_{index:02d}_{color}_{tier}` and `{platform}/{sku}` templates.
- **Library Health Audit & Safe Cleanup Center**: Inspect missing files, duplicate reclaimable space, WebP thumbnail cache, and DB bloat with safe opt-in cleanup + SQLite `VACUUM`.
- **In-App Price Change Alerts & 1-Click Short-Video Script Generator**: Unread price drop/rise feed in Overview & Settings, plus talking-head scripts, storyboards, and selling-point cards in Product Detail.
- **Bilingual Polish & 11-Tool Install Commands**: Expanded `en-US` / `zh-CN` coverage, copyable `winget`/`pip` commands in the 11-Tool Wizard, and upgraded in-app path-chip tutorial.
- **SHA-256**: `D697A0C179CD7069625A801CDE05D7B5F3861A2FA1B549E6BF7ECE77F8A4A884`

---

## [v0.7.1] — 2026-12-29

### 本次更新解析（更新了什么）
- **软件内置教程全面升级（6 章交互式详细图文手册）**：替换原先简略卡片，全新内置 6 大实战章节（3 分钟上手、多平台采集与无 Cookie 剪藏/RSS、供应商 PDF 画册无损抽图、5 万级素材库与 Pro Studio 精修交付、本地只读 MCP 接入 Claude/Cursor 与 11 项工具探测向导、应用内准自动更新与热备份），支持一键直达对应功能页面、快捷键速查与 MCP JSON 一键复制。
- **官网落地页新增 5 语言详细图文教程专区**：官网新增 `#tutorial` 互动教程板块（支持 English / 简体中文 / Русский / العربية / Italiano），配备真实 Windows 实机截图灯箱与软件内「官网教程」直达链接。
- **GitHub Releases 自动 5 版本保留机制**：上线自动化工作流（`Keep Only Latest 5 Releases`），每次发版自动仅保留最近 5 个正式版本并清理更早的历史包与标签，让下载页保持清爽明确。
- **完整继承 `v0.7.0` 全部核心能力**：应用内准自动更新（下载 + SHA-256 校验 + 一键拉起覆盖安装）、4 层防逆向与完整性保护（Electron Fuses + 启动期 SHA-256 校验）、`sqlite-vec` 全库以图搜图、PSD/HEIC 原生支持、Pro Studio 工具箱、视觉白板与本地只读 MCP Server。

#### 安装包校验（SHA-256）
- **安装包**：`CommerceCollector-Setup-0.7.1-x64.exe`（600,335,442 bytes，约 572.5 MB）
- **SHA-256**：`1DA485ABA7BF5F653D6BD4C78E907B8FBADCFC51786163DB32E1B74CAFC61931`

### English Summary (What Changed in v0.7.1)
- **Upgraded 6-Chapter Interactive In-App Tutorial**: Replaces the minimal cards with a full 6-chapter walkthrough covering Quick Start, Multi-Platform Collection & Clipper, Lossless Supplier PDF Extraction, 50K+ Asset Hub & Pro Studio, Local Read-Only MCP (`Claude`/`Cursor`) + 11-Tool Wizard, and In-App Updates / Hot Backup—complete with one-click deep page jumps and copyable MCP JSON.
- **Official Website 5-Language Illustrated Tutorial (`#tutorial`)**: Added a dedicated interactive 6-chapter tutorial section on the landing page with clickable real Windows screenshots across EN / ZH / RU / AR / IT.
- **Automated 5-Release Retention Policy**: GitHub Actions automatically retains only the 5 most recent published releases and prunes older installers & tags.
- **SHA-256**: `1DA485ABA7BF5F653D6BD4C78E907B8FBADCFC51786163DB32E1B74CAFC61931`

---

## [v0.7.0] — 2026-12-29

### 本次更新解析（更新了什么）

#### 1. 核心新能力（Pro Studio 创意生态 · 视觉索引 · 准自动更新）
- **应用内一键检查更新 + 下载 + SHA-256 校验 + 拉起覆盖安装（准自动更新）**：
  - 在「设置 → 高级」直连 GitHub Releases，支持应用内流式下载安装包并显示实时进度条、Windows PE 二进制校验与 SHA-256 实时比对，校验通过后一键拉起 NSIS 覆盖安装并自动退出当前程序（原有本地数据库与设置 100% 完整保留），并原生兼容本机 TUN Fake-IP 代理环境。
- **全库持久化视觉索引（`sqlite-vec`）+ Photoshop `.psd` & iPhone `.heic`/`.heif` 全链路原生支持**：
  - 全库以图搜图将特征签名持久化至 SQLite，支持大库秒搜与一键重建索引；`.psd` / `.heic` / `.heif` 可直接生成缩略图、全图预览、参与以图搜图、主色提取、抠图与白板排版。
- **Pro Studio 图像 / 视频二创工具箱**：
  - **涂抹去水印 / 去杂物**：素材详情新增画笔蒙版弹窗，配置本地 `IOPaint (LaMa)` 时调用 AI 消除，未安装时内置 OpenCV Telea 即刻生效并保留母子衍生谱系；
  - **口播视频自动去气口**：支持外接 `auto-editor` CLI 或内置 FFmpeg `silencedetect` 兜底，一键导出剪映 / DaVinci / Premiere 通用 `FCPXML 1.9` 时间线或直出 `MP4`；
  - **人声 / BGM 音轨分离**：支持外接 `demucs` CLI 或内置 FFmpeg 声道滤除兜底，独立导出人声与伴奏 `.wav`；
  - **下一代抠图权重支持**：优先识别 `birefnet-general.onnx` / `rmbg-2.0.onnx`（1024×1024）高精度抠图。
- **自由拖拽「选品视觉白板 / 情绪板」**：
  - 素材库新增 2D 自由排版白板，支持素材卡片与便签拖拽整理、SQLite 持久化保存与高清 PNG 一键导出。
- **本地只读 MCP Server（连接 Claude / Cursor）**：
  - 在现有 `127.0.0.1` 剪藏桥接上新增 Bearer Token 鉴权的 `POST /mcp` JSON-RPC 2.0 端点，暴露 5 个严格只读查询工具（`search_products` / `get_product_detail` / `search_assets` / `list_suppliers` / `get_library_stats`），设置页可一键复制 MCP 配置 JSON，零写入、零磁盘路径泄露。
- **顶部官方快捷入口 + 11 项工具配置向导 + 剪藏扩展一键打包 + 桌面端中/英双语切换**：
  - 顶部导航栏新增「官网」「教程」「更新日志」「联系开发者（内置微信二维码与邮箱）」快捷入口；
  - 工具向导升级为 11 项一键检测与定位（新增 `auto-editor`、`demucs` 及 `IOPaint` 本地服务配置）；支持 Chrome/Edge 剪藏扩展一键导出目录或 ZIP，以及中/英双语界面即时切换。

#### 2. 安全加固与稳定性提升
- **多层防篡改与运行时加固**：启用 Electron Fuses 二进制熔断（禁用 `ELECTRON_RUN_AS_NODE` / `NODE_OPTIONS` / `--inspect` 挂载，开启 `EmbeddedAsarIntegrityValidation` 与 `OnlyLoadAppFromAsar`）、启动期 `app.asar` / `engine.exe` / `base_library.zip` 三重 SHA-256 完整性校验、生产包去除 SourceMap 与禁用 DevTools、PyInstaller `--optimize 2` 字节码裁剪及打包生产态 RPC 堆栈脱敏。
- **安全边界收紧**：`IOPaint` 地址严格限定本机回环并禁止 3xx SSRF 跳转；MCP 服务强制本机 `Host` 头防 DNS 重绑定与错误脱敏；无音轨视频前置友好提示 `video_has_no_audio_track`。

#### 3. 安装包校验（SHA-256）
- **安装包**：`CommerceCollector-Setup-0.7.0-x64.exe`（600,328,685 bytes，约 572.5 MB）
- **SHA-256**：`7ECDEE28A967155A3B339B5E8E400FF87668F8F8E1C2041EACD683AEB4B720C2`

### English Summary (What Changed in v0.7.0)
- **In-App Quasi-Auto-Updater**: Check GitHub Releases inside Settings, stream-download the installer with live progress & PE/SHA-256 verification, and launch one-click overwrite upgrade cleanly (zero data loss, TUN proxy friendly for official GitHub hosts).
- **Persisted Visual Search (`sqlite-vec`) + Native PSD / HEIC Support**: Full-library reverse image search persisted in SQLite; native thumbnail, preview, color palette, cutout, moodboard, and search support for `.psd`, `.heic`, and `.heif`.
- **Pro Studio Suite & Visual Moodboard**: Brush watermark removal (`IOPaint LaMa` / built-in OpenCV Telea with asset lineage), talking-head silence cutter (`auto-editor` / FFmpeg `FCPXML 1.9` & MP4), vocal/BGM stem separator (`demucs` / FFmpeg), `BiRefNet`/`RMBG-2.0` ONNX recognition, optional `Docling` parser, and drag-and-drop Visual Moodboard with Hi-Res PNG export.
- **Local Read-Only MCP Server & Bilingual Polish**: Authenticated `127.0.0.1` `POST /mcp` JSON-RPC 2.0 endpoint (5 read-only catalog/asset/supplier tools, one-click Copy MCP Config for Claude/Cursor), 11-tool setup wizard, Chrome/Edge Clipper packager, zh-CN / en-US UI switcher, and topbar Website / Guide / Changelog / Contact Developer shortcuts.
- **Binary Hardening**: Electron Fuses (`RunAsNode=false`, `EmbeddedAsarIntegrityValidation=true`, `OnlyLoadAppFromAsar=true`), startup SHA-256 integrity manifest check, stripped production sourcemaps & DevTools, and PyInstaller `-OO` with stripped RPC tracebacks.
- **SHA-256**: `7ECDEE28A967155A3B339B5E8E400FF87668F8F8E1C2041EACD683AEB4B720C2`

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
