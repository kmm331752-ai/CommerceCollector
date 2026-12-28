<p align="center">
  <a href="./README.md">简体中文</a> ·
  <strong>English</strong> ·
  <a href="./README.ru.md">Русский</a> ·
  <a href="./README.ar.md">العربية</a> ·
  <a href="./README.it.md">Italiano</a>
</p>

# CommerceCollector

> **Local-First E-Commerce Sourcing, Multi-Platform Asset Collection & AI Creative Workflow Desktop Workspace (Windows x64)**  
> This repository is the **official closed-source binary distribution portal** for sharing desktop installers, release update breakdowns, and collecting user feedback. **Source code is NOT open source.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#download)
[![License](https://img.shields.io/badge/Source-Closed%20Source%20(All%20Rights%20Reserved)-orange?style=flat-square)](./LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-2EA44F?style=flat-square)](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)
[![Changelog](https://img.shields.io/badge/Updates-CHANGELOG-6f42c1?style=flat-square)](./CHANGELOG.md)

---

## Download

Download the Windows installer from **[GitHub Releases](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)**:

- **Installer**: `CommerceCollector-Setup-0.5.6-preview-x64.exe`
- **OS**: Windows 10 / Windows 11 (64-bit x64)
- **Size**: ~571 MB (bundled with local Python engine, FFmpeg, yt-dlp, and managed Chromium — ready out of the box)
- **SHA-256**: `61321C505EFC2CEF742EBEC726130B9B0148CF70FD39A6FED0153FE23302AB27`

> **Windows SmartScreen Note**: This preview build is not yet signed with a commercial Authenticode certificate. If SmartScreen appears, click **More info → Run anyway** after verifying the SHA-256 hash:
> ```powershell
> Get-FileHash .\CommerceCollector-Setup-0.5.6-preview-x64.exe -Algorithm SHA256
> ```

---

## Real Software Screenshots

### Workspace Overview (Light Theme)
![Workspace Overview](./screenshots/01-overview-light.png)

### Product Library (Tabular Import · Catalog Import · Suppliers · Deduplication)
![Product Library](./screenshots/02-product-library.png)

### Supplier Catalog Bulk Import & Lossless PDF/Office Image Extraction
![Catalog Import Dialog](./screenshots/03-catalog-import-dialog.png)

### Asset Library & Creative Workflow Hub (Multi-Dim Filters · Video Batch · Collage · AI Upscale · Exports)
![Asset Library & Workflow](./screenshots/04-asset-library-workflow.png)

### Tool Status Probing · Browser Clipper Bridge · RSS / RSSHub Auto-Sync
![Settings & Tools](./screenshots/05-settings-tools-rss.png)

### Dark Theme Showcase
![Dark Mode Showcase](./screenshots/06-dark-mode-showcase.png)

---

## Latest Update Breakdown (v0.5.6-preview.20261228)

Every release includes a detailed **"What Changed"** breakdown in **[CHANGELOG.md](./CHANGELOG.md)**:

- **New Capabilities**: First-class supplier catalog import (`PDF/DOCX/PPTX/XLSX`) with `pypdf`/Office lossless embedded image extraction; global browser clipper arrival banner; `trafilatura` main-article denoising; `feedparser` RSS/Atom/RSSHub auto-sync; optional `realesrgan-ncnn-vulkan` AI 2×/4× upscaling with Pillow Lanczos fallback & asset lineage tracking.
- **Key Fixes**: Streaming HTTP `206 Partial Content` range support for instant long-video seeking (17-min video seeks in ~160 ms); strict path redaction in upscale IPC replies; strict boolean validation for declarative plugin manifests + origin-scoped local bridge downloads; unified IPv4/IPv6 (including IPv4-mapped IPv6 & RFC 2544 `198.18.0.0/15`) and fail-closed DNS guards.

---

## Key Features

- **Multi-Source Acquisition**: E-commerce/independent-store/social URL collection, CSV/XLSX/XLS bulk import, supplier PDF/Office catalog parsing & lossless image extraction, loopback browser clipper bridge (zero cookie reading), RSS/RSSHub auto-sync, and hot-folder auto-watch.
- **Asset Library & Creative Processing**: Multi-dimensional filtering, dominant color palette search, semantic/visual similarity search, 1–5 star ratings & review statuses, nested & smart collections, parent-derivative lineage, batch normalization (crop/compress/strip EXIF/watermark), background removal, AI 2×/4× upscaling, video scene detection & batch processing, moodboards/collages.
- **Workflow Delivery & AI Sourcing**: Platform listing kits, CapCut/FCPXML editing timelines, Eagle/Notion packs, offline HTML delivery galleries, structured AI product analysis & scoring, cross-platform product matching, PDF/PPTX/Excel/JSON/Markdown/CSV export, and SQLite online hot backup/restore.

---

## Feedback, Ideas & Contact Developer

Have ideas, feature requests, or bug reports? Reach out directly:

- **Email**: [`l3254366784@outlook.com`](mailto:l3254366784@outlook.com)
- **GitHub Issues**: [Open an Issue](https://github.com/kmm331752-ai/CommerceCollector/issues)
- **WeChat** (scan to add the developer — note "CommerceCollector"):

<p align="left">
  <img src="./assets/wechat-qr.png" alt="Developer WeChat QR Code" width="220" />
</p>

---

## License

**Closed Source — All Rights Reserved.** See [LICENSE](./LICENSE) for details.
