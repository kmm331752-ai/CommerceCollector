<p align="center">
  <strong>简体中文</strong> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.ru.md">Русский</a> ·
  <a href="./README.ar.md">العربية</a> ·
  <a href="./README.it.md">Italiano</a>
</p>

# CommerceCollector（商品采集与分析助手）

> **本地优先的电商选品、多平台素材采集与 AI 创意工作流桌面工作台（Windows 64 位）**  
> 本项目为**闭源软件官方发布仓库**，仅用于分发桌面安装包、版本更新解析与收集用户建议，**不包含源代码**。

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#下载安装包)
[![License](https://img.shields.io/badge/Source-Closed%20Source%20(All%20Rights%20Reserved)-orange?style=flat-square)](./LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-2EA44F?style=flat-square)](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)
[![Changelog](https://img.shields.io/badge/Updates-更新解析%20%2F%20CHANGELOG-6f42c1?style=flat-square)](./CHANGELOG.md)

---

## 下载安装包

请前往 **[GitHub Releases 最新版本页](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)** 下载 Windows 安装包：

- **安装包文件名**：`CommerceCollector-Setup-0.5.6-preview-x64.exe`
- **系统要求**：Windows 10 / Windows 11（64 位 x64）
- **文件大小**：约 571 MB（已内置 Python 本地引擎、FFmpeg、yt-dlp 与受管浏览器内核，开箱即用）
- **SHA-256 校验值**：`61321C505EFC2CEF742EBEC726130B9B0148CF70FD39A6FED0153FE23302AB27`

> **Windows SmartScreen 提示**：当前为测试预览版，暂未附加商业代码签名证书。如安装时提示「Windows 已保护你的电脑」，点击 **「更多信息」→「仍要运行」** 即可。校验命令：
> ```powershell
> Get-FileHash .\CommerceCollector-Setup-0.5.6-preview-x64.exe -Algorithm SHA256
> ```

---

## 真实软件界面截图

### 1. 工作台总览（浅色主题）
![工作台总览](./screenshots/01-overview-light.png)

### 2. 商品资料库（表格导入 · 画册导入 · 供应商管理 · 查重去重）
![商品资料库](./screenshots/02-product-library.png)

### 3. 供应商画册批量建档 & PDF/Office 原图无损抽取
![画册批量建档与无损抽图](./screenshots/03-catalog-import-dialog.png)

### 4. 素材库与创意工作流中枢（多维筛选 · 视频加工 · 拼图 · AI 超分 · 下游导出）
![素材库与工作流](./screenshots/04-asset-library-workflow.png)

### 5. 下载工具探测 · 浏览器剪藏桥接 · RSS / RSSHub 订阅追更
![设置与扩展工具](./screenshots/05-settings-tools-rss.png)

### 6. 深色模式（Dark Theme）
![深色模式展示](./screenshots/06-dark-mode-showcase.png)

---

## 最新版本更新解析（v0.5.6-preview.20261228）

> 每次版本发布均同步更新 **[CHANGELOG.md（完整更新解析）](./CHANGELOG.md)**，逐项说明本次更新了什么、解决了什么问题以及影响范围。

- **新增能力**：供应商 PDF / DOCX / PPTX / XLSX 画册升级为一级入口并支持 `pypdf` 原图无损抽取；浏览器剪藏入库全局直达提示条；`trafilatura` 网页正文深度去噪；`feedparser` RSS / Atom / RSSHub 订阅源自动追更；`realesrgan-ncnn-vulkan` AI 2×/4× 超分外接（含 Pillow Lanczos 兜底与血缘追踪）。
- **核心修复**：自定义素材协议升级为 HTTP `206` 字节流分段响应（彻底修复长视频拖动卡顿，17 分钟视频跳转 160 ms）；超分回执脱敏去除磁盘绝对路径；严格校验插件清单布尔字段并收窄本地桥接同源下载权限；统一 IPv4/IPv6（含 IPv4-mapped IPv6 与 `198.18.0.0/15`）及混合/空 DNS 安全校验。
- **详细解析**：查看 [CHANGELOG.md](./CHANGELOG.md)。

---

## 核心功能亮点

- **多渠道商品与素材获取**：电商/独立站/社媒链接采集、CSV/XLSX/XLS 表格批量导入、供应商画册建档与无损抽图、Chrome/Edge 剪藏桥接（不读 Cookie）、国内 CDN 原图无损升级、RSS 追更与热文件夹自动监听。
- **高速素材库与创意加工**：多维筛选、主色板按色系找图、语义/相似图搜索、1–5 星评级与审片状态、嵌套/智能集合、母子血缘、批量规范化（裁切/压缩/清 EXIF/水印）、抠白底/透明底图、AI 2×/4× 超分、视频拆镜与批处理、情绪板与详情长图拼图。
- **下游工作流与 AI 选品**：电商平台直通包、剪映/PR `FCPXML` 时间线、Eagle / Notion 资产包、离线 HTML 交付画廊、标准商品 AI 分析、评分方案、跨平台同款聚合、PDF/PPTX/Excel/JSON/Markdown/CSV 导出，以及 SQLite 在线热备份与还原。

---

## 反馈建议与联系开发者

欢迎提出任何**功能想法、使用建议、Bug 反馈或合作需求**！

- **Email**：[`l3254366784@outlook.com`](mailto:l3254366784@outlook.com)
- **GitHub Issues**：直接在本仓库 [提交 Issue](https://github.com/kmm331752-ai/CommerceCollector/issues)
- **添加开发者微信**（扫码添加好友，备注「CommerceCollector」或「软件建议」）：

<p align="left">
  <img src="./assets/wechat-qr.png" alt="开发者微信二维码" width="220" />
</p>

---

## 版权声明

本软件为**闭源软件（All Rights Reserved）**，未授权任何形式的反编译、源码提取或未经许可的二次分发。详情见 [LICENSE](./LICENSE)。
