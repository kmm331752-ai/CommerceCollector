# CommerceCollector（商品采集与分析助手）

> **本地优先的电商选品、多平台素材采集与 AI 创意工作流桌面工作台（Windows 64 位）**  
> 本项目为**闭源软件发布仓库**，仅用于分发官方桌面安装包、版本更新日志与收集用户反馈建议，**不包含源代码**。

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#安装与使用)
[![License](https://img.shields.io/badge/Source-Closed%20Source%20(All%20Rights%20Reserved)-orange?style=flat-square)](./LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-2EA44F?style=flat-square)](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)

---

## 下载安装包

请前往 **[GitHub Releases 最新版本页](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)** 下载 Windows 安装包：

- **安装包文件名**：`CommerceCollector-Setup-0.5.6-preview-x64.exe`
- **系统要求**：Windows 10 / Windows 11（64 位 x64）
- **文件大小**：约 571 MB（已内置 Python 本地引擎、FFmpeg、yt-dlp 与受管浏览器内核，开箱即用）
- **SHA-256 校验值**：`D78FA32FA2B9C6F84A98A455240C8E4118D79EF82E7A126159F6379AC08199FF`

> **Windows SmartScreen 提示说明**：当前版本为预览分发版，暂未附加商业代码签名证书。双击安装时如弹出「Windows 已保护你的电脑」，点击 **「更多信息」→「仍要运行」** 即可正常安装。安装前可使用下方命令核对 SHA-256：
> ```powershell
> Get-FileHash .\CommerceCollector-Setup-0.5.6-preview-x64.exe -Algorithm SHA256
> ```

---

## 核心功能亮点

### 1. 多渠道商品与素材获取
- **多平台链接采集与批量导入**：支持电商商品、独立站/跨境商品页（Schema.org / OpenGraph 自动提取）、社媒图文与视频链接、CSV / XLSX / XLS 表格批量建档。
- **供应商画册批量建档 & 无损抽图**：直接导入供应商 PDF / Word (`.docx`) / PPT (`.pptx`) / Excel 画册，自动解析商品清单与报价，并支持无损提取文档内嵌高清商品原图自动去重入库。
- **浏览器剪藏 & 订阅追更**：内置本地 `127.0.0.1` 剪藏桥接（不读取任何 Cookie），支持国内 CDN 原图无损升级；支持 RSS / Atom / RSSHub 订阅源自动追更与热文件夹自动监听入库。
- **按需扩展外部下载工具**：可自由配置 `gallery-dl`、`BBDown`、`lux`、`N_m3u8DL-RE`、`aria2c`、`Real-ESRGAN` 等开源 CLI 工具。

### 2. 本地优先的素材管理与创意加工
- **高速素材库与审片工作流**：支持多维筛选、主色板按色系找图、自然语言/相似图搜索、1–5 星评级、审片状态、嵌套/智能动态集合、衍生血缘追踪与全屏快速审片。
- **内置加工工具箱**：批量规范化（裁切/压缩/清 EXIF/水印）、白底/透明底抠图、AI 2×/4× 画质超分放大、视频拆镜分镜与批处理（去音轨/提音频/转码/封面/GIF）、情绪板与详情长图拼图。
- **下游一键交付**：支持电商/社媒平台直通包、剪映/PR `FCPXML` 时间线包、Eagle / Notion 资产包、离线 HTML 交付画廊与一键工作流预设。

### 3. AI 选品分析与数据安全
- **AI 选品洞察与对比**：内置标准商品 AI 分析、通用选品评分方案、跨平台同款聚合、供应商与价格历史追踪，支持一键导出 PDF / PPTX / Excel / JSON / Markdown / CSV。
- **本地数据安全**：所有商品资料、素材文件与 SQLite 数据库均保存在本地目录，支持数据库在线热备份与一键还原，API Key 经 Windows 系统级 DPAPI 加密存储。

---

## 反馈建议与联系开发者

非常欢迎提出任何**功能想法、使用建议、Bug 反馈或合作需求**！你可以通过以下任意方式联系我：

- **Email**：[`l3254366784@outlook.com`](mailto:l3254366784@outlook.com)
- **GitHub Issues**：直接在本仓库 [提交 Issue](https://github.com/kmm331752-ai/CommerceCollector/issues)
- **添加开发者微信**（扫码添加好友，备注「CommerceCollector」或「软件建议」）：

<p align="left">
  <img src="./assets/wechat-qr.png" alt="开发者微信二维码" width="220" />
</p>

---

## 版权与声明

本软件为**闭源软件（All Rights Reserved）**，未授权任何形式的源码反编译、二次打包传播或未经许可的商业转售。详情请参阅 [LICENSE](./LICENSE)。
