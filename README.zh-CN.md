<p align="center">
  <a href="./README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="./README.ru.md">Русский</a> ·
  <a href="./README.ar.md">العربية</a> ·
  <a href="./README.it.md">Italiano</a>
</p>

<h1 align="center">CommerceCollector（商品采集与分析助手）</h1>

<p align="center">
  <strong>本地优先的电商选品 · 多平台素材采集 · 创意批处理 · AI 决策 Windows 桌面工作台</strong><br/>
  <sub>官方 Windows 安装包发布页 · 版本更新解析与用户反馈社区</sub>
</p>

<p align="center">
  <a href="https://github.com/kmm331752-ai/CommerceCollector/releases/latest"><img src="https://img.shields.io/badge/立即下载-Windows%20x64%20安装包-2EA44F?style=for-the-badge" alt="Download"/></a>
  <a href="./CHANGELOG.md"><img src="https://img.shields.io/badge/更新解析-CHANGELOG-6f42c1?style=for-the-badge" alt="Changelog"/></a>
  <a href="#联系开发者与建议反馈"><img src="https://img.shields.io/badge/联系开发者-Email%20%2F%20微信-0078D6?style=for-the-badge" alt="Contact"/></a>
</p>

![工作台总览](./screenshots/01-overview.png)

---

## 核心功能实机一览

### 1. 多平台链接采集 & 自动路由识别
支持 **1688 / 淘宝 / 天猫 / 拼多多 / 独立站（Schema.org）/ B站 / 小红书 / 社媒视频** 自动识别、批量建单、断点续传与域名限速。
![平台链接采集](./screenshots/02-url-collection.png)

---

### 2. 本地导入 · 热目录监听 · 画册直通入口
支持本地文件/文件夹预检入库、**1688 官方助手（Excel+ZIP）**、外接直播录制热目录自动收图，以及一键画册建档。
![本地导入](./screenshots/03-local-import.png)

---

### 3. 商品资料库（网格 / 列表双视图 · 表格导入 · 查重合并）
集中管理商品、SKU、价格区间、收藏/评分与 AI 状态；内置 **CSV/XLSX/XLS 表格导入**、同款查重安全合并与多格式导出。
![商品资料库网格视图](./screenshots/04-product-library-grid.png)

---

### 4. 供应商画册批量建档 & PDF / Office 原图无损抽取
直接解析供应商 **PDF / DOCX / PPTX / XLSX** 报价画册，人工核对单价/起订量后一键批量建档，并用 `pypdf` **无损抽出高清原图**（SHA-256 去重）。
![画册批量建档与报价预览](./screenshots/05-catalog-import-preview.png)

---

### 5. 供应商 CRM · 样品状态 · 风险标记与报价历史
统一管理供应商联系方式、起订量（MOQ）、打样进度、风险分级、多币种报价及商品价格历史追踪。
![供应商档案管理](./screenshots/06-suppliers-crm.png)

---

### 6. 高速本地素材库（主色板搜图 · 多维筛选 · 极速审片）
内置 **320px WebP 缩略图缓存**与 **HTTP 206 流式视频拖动**（17 分钟视频 160 ms 跳转），支持按色系/画质/星级筛选、嵌套与智能集合、OCR 识字与 `Space` 极速审片。
![素材库网格视图](./screenshots/07-asset-library-grid.png)

---

### 7. 创意批量加工（视频批处理 · 情绪板拼图 · AI 2×/4× 超分）
内置 **FFmpeg 视频批处理**（静音 B-roll / 提 MP3·WAV / 压缩 MP4 / 抽封面 / GIF）、**情绪板与详情长图拼图**、**抠白底/透明底**、**批量规范化（裁切/清 EXIF/水印）** 及 **AI 2×/4× 超分放大**（Real-ESRGAN / Lanczos 兜底 + 血缘追踪）。
![创意加工与 AI 超分面板](./screenshots/08-workflow-process.png)

---

### 8. 一键交付导出（电商直通包 · 剪映 FCPXML · Eagle · 离线画廊）
一键打包 **淘宝/小红书/Amazon 平台直通包**、**剪映/PR `FCPXML` 时间线**、**Eagle / Notion 资产包** 与 **双击即看的离线 HTML 交付画廊**。
![下游导出与平台直通包](./screenshots/09-workflow-export.png)

---

### 9. AI 选品分析中心（多模型 · 标准分析 · 评分对比）
支持 **DeepSeek / OpenAI 兼容 / 本地 Ollama**，`trafilatura` 正文去噪喂给模型，提供 7 项标准商品 AI 分析、自定义评分方案与 PDF/PPTX 对比汇报导出。
![AI 选品分析中心](./screenshots/10-ai-task-center.png)

---

### 10. 11 项工具状态探测 · 浏览器剪藏桥接 · RSS / RSSHub 自动追更
一键探测内置与可选外接 CLI（`yt-dlp / gallery-dl / BBDown / lux / N_m3u8DL-RE / aria2c / Real-ESRGAN / auto-editor / Demucs / FFmpeg / ffprobe`）；支持 `127.0.0.1` **无 Cookie 剪藏扩展**（9 大国内 CDN 原图升级 + 全局直达提示）与 **RSS 自动追更**。
![设置与下载工具](./screenshots/11-settings-tools-rss.png)

---

### 11. 选品看板视图（Kanban）· 短视频口播脚本生成器 · 全库健康体检与清理
- **选品看板视图**：按「未评估 → 考虑中 → 入选候选 → 已选定 → 已排除」拖拽或一键推进选品进度；
![选品看板视图](./screenshots/13-product-kanban.png)

- **一键短视频口播脚本 & 卖点卡生成器**：自动生成黄金前 3 秒钩子、核心卖点卡与分镜口播台词（支持多模型 AI 或离线模板兜底）；
![短视频口播脚本生成器](./screenshots/15-video-script.png)

- **全库健康体检与安全空间清理中心**：扫描失效原文件、重复副本、WebP 缩略图缓存与 SQLite 碎片，支持显式确认后安全分项清理与 `VACUUM`。
![全库健康体检与安全空间清理中心](./screenshots/14-health-audit.png)

---

### 12. 选品利润计算器 · 多工作空间项目分库 · 图片视觉自动打标
- **选品利润计算器 + 多档 MOQ 阶梯表**：内置亚马逊 FBA / TikTok Shop / 独立站 / 国内电商佣金与汇率模板，自动联动供应商起订量报价并一键导出 **Excel / PDF** 决策对比汇报；
![选品利润计算器与 MOQ 阶梯表](./screenshots/16-profit-calculator.png)

- **多工作空间 / 项目分库无感切换**：按店铺、客户或类目建立独立本地 SQLite 资料库与备份，原默认主库 100% 保持不动；
![多项目工作空间管理](./screenshots/17-workspaces.png)

- **图片视觉自动打标（视觉大模型 + 本地离线兜底）**：自动提取无文字商品图/灵感图的场景、风格、构图与材质标签并写入搜索索引，立刻支持自然语言秒搜。
![图片视觉自动打标](./screenshots/18-vision-autotag.png)

---

### 13. 深色模式（Dark Theme）& 100% 本地安全架构（中/英双语即时切换）
支持浅色 / 深色 / 跟随系统主题与中/英双语即时切换；10,000+ 商品 / 50,000+ 素材实测分页 **11–12 ms**；支持 **SQLite 在线热备份还原**、DPAPI 加密凭据、Electron Fuses 加固与 SSRF 防护，**不内置任何验证码或风控绕过**。
![深色模式展示](./screenshots/12-dark-mode.png)

---

## 下载与安装

- **下载地址**：[GitHub Releases 最新版](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)（`CommerceCollector-Setup-1.0.0-x64.exe`，Windows 10/11 64 位，约 488.2 MB，内置引擎与浏览器内核开箱即用）
- **SHA-256**：`0DE96827E4874EAE6E6704E46ABF680D13835EE026E6039D0152E1FBB6302021`
- **每次更新解析**：查看 **[CHANGELOG.md](./CHANGELOG.md)** 了解每个版本具体更新了什么。
- *提示：预览版暂未附加商业代码签名，若 Windows 弹出 SmartScreen 提示，点击「更多信息 → 仍要运行」即可。*

---

## 联系开发者与建议反馈

有任何功能想法、改进建议或 Bug 反馈，欢迎随时联系开发者（许可条款见 [LICENSE](./LICENSE)）：

- **Email**：[`l3254366784@outlook.com`](mailto:l3254366784@outlook.com)
- **GitHub Issues**：[提交建议 / 反馈](https://github.com/kmm331752-ai/CommerceCollector/issues)
- **添加开发者微信**（备注「CommerceCollector」）：

<p align="left">
  <img src="./assets/wechat-qr.png" alt="开发者微信二维码" width="210" />
</p>

---

<details>
<summary><strong>常见问题与适用场景（电商选品 · 素材管理 · 工作流交付）</strong></summary>

### CommerceCollector 是什么？适合谁用？
CommerceCollector（商品采集与分析助手）是一款面向 Windows（64 位）的本地优先桌面工作台，适合跨境/国内电商选品采购、短视频带货编导与视觉美工团队，用于统一管理 1688/淘宝/天猫/拼多多/Shopify 独立站商品、供应商 PDF/Word/PPT/Excel 报价画册与 5 万级本地图片视频素材。

### 核心差异与本地优势
- **100% 本地优先**：商品资料、供应商底价、历史报价与高清原图全部存在本机 SQLite 数据库与本地目录，支持在线热备份与 Windows DPAPI 加密存储凭据。
- **画册无损抽图 + 剪辑直通交付**：支持 `pypdf`/Office 无损抽取画册高清原图、批量规范化裁切清 EXIF、AI 2×/4× 超分、FFmpeg 视频批处理、Whisper 导出 SRT 字幕，并一键打包淘宝/小红书/Amazon 直通包、剪映/PR `FCPXML` 时间线、Eagle 素材包与离线 HTML 画廊。
- **零 AI 配置也可完整使用**：采集、建档、抽图、审片、加工、导出与供应商/价格追踪均无需配置 API Key；按需接入 DeepSeek / OpenAI 兼容 / 本地 Ollama 后可运行 7 项标准 AI 选品分析与评分汇报。

### 官方主页与 AI 索引
- 产品主页：[https://kmm331752-ai.github.io/CommerceCollector/](https://kmm331752-ai.github.io/CommerceCollector/)
- AI 索引文档（`llms.txt`）：[https://kmm331752-ai.github.io/CommerceCollector/llms.txt](https://kmm331752-ai.github.io/CommerceCollector/llms.txt)

</details>
