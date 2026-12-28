<p align="center">
  <a href="./README.md">简体中文</a> ·
  <strong>English</strong> ·
  <a href="./README.ru.md">Русский</a> ·
  <a href="./README.ar.md">العربية</a> ·
  <a href="./README.it.md">Italiano</a>
</p>

# CommerceCollector

> **All-in-One, Local-First Desktop Workspace for E-Commerce Sourcing, Multi-Platform Asset Collection, Creative Production & AI Decision Analytics (Windows x64)**  
> This repository is the **official closed-source distribution portal** for Windows installers, detailed release update breakdowns, and user feedback. **Source code is NOT open source.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#download--installation)
[![License](https://img.shields.io/badge/Source-Closed%20Source%20(All%20Rights%20Reserved)-orange?style=flat-square)](./LICENSE)
[![Download](https://img.shields.io/badge/Download-v0.5.6%20Preview%20x64-2EA44F?style=flat-square)](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)
[![Changelog](https://img.shields.io/badge/Updates-CHANGELOG-6f42c1?style=flat-square)](./CHANGELOG.md)

---

## Table of Contents

- [1. Why CommerceCollector? Problems Solved](#1-why-commercecollector-problems-solved)
- [2. Who Is It For?](#2-who-is-it-for)
- [3. End-to-End Workflow Architecture](#3-end-to-end-workflow-architecture)
- [4. Deep Dive Into the 7 Core Modules](#4-deep-dive-into-the-7-core-modules)
- [5. Real Software Screenshots](#5-real-software-screenshots)
- [6. 5-Minute Quick Start](#6-5-minute-quick-start)
- [7. Bundled & Optional External Tools Matrix](#7-bundled--optional-external-tools-matrix)
- [8. Privacy, Security & Compliance Commitments](#8-privacy-security--compliance-commitments)
- [9. Download & Installation](#9-download--installation)
- [10. Latest Update Breakdown](#10-latest-update-breakdown)
- [11. FAQ](#11-faq)
- [12. Feedback, Ideas & Contact Developer](#12-feedback-ideas--contact-developer)

---

## 1. Why CommerceCollector? Problems Solved

E-commerce buyers, cross-border sellers, and creative content teams routinely lose hours juggling fragmented tools:

| Everyday Pain Point | Traditional Workflow | How CommerceCollector Solves It |
| :--- | :--- | :--- |
| **Scattered Product & Media Data** | Supplier links in spreadsheets, PDF/PPT catalogs in chat history, product photos & videos buried in random folders | **Unified Local Asset Hub**: Products, SKUs, quotes, suppliers, images, videos, subtitles, and OCR text are linked inside one local SQLite workspace |
| **Duplicate & Low-Quality Media** | Downloading the same hero image 5 times, blurry thumbnails, cryptic filenames, manual folder browsing | **SHA-256 exact deduplication + perceptual-hash visual clustering + blur/low-res audit + dominant color palette & semantic search** |
| **Repetitive Pre-Listing & Editing Prep** | Manually resizing for Taobao/Amazon/Shopify/TikTok, stripping EXIF, adding watermarks, removing backgrounds, muting B-roll, building detail strips | **Built-in Batch Toolbox + Platform Listing Kits + CapCut/Premiere FCPXML Timeline Export** turn raw files into ready-to-publish deliverables in one step |
| **Gut-Feel Product Selection** | Lost supplier quotes, unknown price history, no structured side-by-side comparison | **Price History Tracking + Supplier Sample/Risk CRM + Cross-Platform Same-Product Matching + AI Product Analysis & Weighted Scorecards + PDF/PPTX Reports** |
| **Cloud Privacy & SaaS Lock-In** | Uploading sensitive supplier pricing to third-party SaaS clouds with recurring monthly fees | **100% Local-First**: Every database, image, video, and quote stays on your own Windows PC or local NAS, with online SQLite hot backup and open-format exports |

---

## 2. Who Is It For?

- **Cross-Border & Domestic E-Commerce Sourcing Teams**: Consolidate 1688, Taobao/Tmall, Pinduoduo, Shopify/independent storefronts, and supplier PDF/PPT/Excel catalogs for price comparison, supplier tracking, and AI-assisted scoring reports.
- **Short-Video & Social Commerce Editors**: Collect reference videos and galleries, auto-detect scenes (`PySceneDetect`), transcribe speech to `.srt` subtitles (`faster-whisper`), batch-mute B-roll, and export ready-to-edit `FCPXML` timelines for CapCut / Premiere Pro / Final Cut Pro.
- **Visual Designers & Merchandisers**: Search references by dominant color palette, fast-review with 1–5 star ratings and review statuses, batch-crop/compress/strip EXIF/watermark, generate white-background cutouts, AI 2×/4× upscale, build moodboards/long detail strips, and deliver Eagle libraries or offline HTML review galleries.
- **Solo Operators**: Run the full loop — source → organize → analyze → produce listing kits — on one Windows machine with zero cloud lock-in.

---

## 3. End-to-End Workflow Architecture

```text
[1. Multi-Source Acquisition] ──▶ [2. Dedup & Archiving] ──▶ [3. Local Multimodal Analysis]
 · E-Commerce / Storefronts        · SHA-256 Exact Dedup      · RapidOCR Text Extraction
 · CSV / XLSX / XLS Tables         · Auto Tag & Collections   · faster-whisper STT / SRT
 · PDF / DOCX / PPTX Catalogs      · Product-SKU-Asset Links  · zxing-cpp Barcode / QR
 · Browser Clipper & RSS Feeds     · 320px WebP Thumb Cache   · Color Palette & SceneDetect
                                                                          │
                                                                          ▼
[6. Downstream Delivery]      ◀── [5. Creative Processing] ◀── [4. AI Sourcing & Scoring]
 · Taobao/XHS/Amazon Kits          · Batch Crop/Compress/EXIF  · 7 Standard AI Product Prompts
 · CapCut / PR FCPXML              · White / Transparent Cutout· Custom Weighted Scorecards
 · Eagle / Notion Packs            · AI 2x/4x Upscale+Lineage  · Cross-Platform Match & Diff
 · Offline HTML Gallery            · Moodboards / Long Strips  · Supplier CRM & Price History
 · PDF / PPTX / Excel / JSON       · Video Batch (Mute/GIF)    · Comparison Report Export
```

---

## 4. Deep Dive Into the 7 Core Modules

### 4.1 Multi-Source Acquisition
- **E-Commerce, Independent Storefronts & Social Links**: Automatic URL routing across 1688, Taobao, Tmall, Pinduoduo, Bilibili, YouTube, Instagram, Pinterest, Weibo, and any public storefront supporting `Schema.org / JSON-LD / OpenGraph` (Shopify, WooCommerce, DTC brand sites). Includes sitemap/feed URL discovery, per-host rate limiting & backoff, HTTP Range resume, minimum resolution filtering, and a dedicated **1688 Official Assistant (Excel + ZIP)** importer.
- **First-Class Supplier Catalog Import & Lossless Image Extraction**: Accessible directly from both **Product Library** and **Local Import**. Parses `PDF`, `DOCX`, `PPTX`, `XLSX`, `XLS`, `CSV`, `HTML`, and `Markdown` via `MarkItDown` to draft editable product/SKU/MOQ/quote tables and batch-commit them; simultaneously supports **`pypdf` + Office media-layer lossless image extraction** to pull original embedded high-res product images without re-compression (with SHA-256 dedup and auto-tagging).
- **Tabular Bulk Import**: Supports modern `.xlsx`, legacy BIFF `.xls`, and `.csv` with column preview and configurable duplicate strategy (update price snapshot or skip).
- **MV3 Browser Clipper Bridge (v1.2.0)**: Local `127.0.0.1` loopback bridge protected by random Bearer tokens (**never reads browser cookies**). Adapts DOM sections for major CN e-commerce/content sites (main/SKU/detail/article/gallery), upgrades **9 major CDN URLs to lossless originals**, and triggers an instant global notification banner in the desktop app with one-click jumps to the Task Queue or Asset Review.
- **RSS / Atom / RSSHub Auto-Sync & Hot Folders**: Subscribe to RSS/Atom/RSSHub feeds for automated high-res image ingestion and tagging; monitor multiple local hot folders plus an external live-recorder output directory (`DouyinLiveRecorder`, `biliup`, `res-downloader`).
- **Failed Download Recovery Loop**: Export failed URLs (plain text or `yt-dlp` batch manifest) and backfill downloaded files from any local folder with automatic dedup.

### 4.2 High-Speed Local Asset Library & Curation
- **Full-Scope Views & 320px WebP LRU Thumbnail Cache**: Toggle `All Assets / Social / Hot-Folder & Local`, switch between Table and Grid views, and browse large libraries smoothly.
- **Multi-Dimensional Filtering, Nested & Smart Collections**: Combine orientation (landscape/portrait/square), resolution tier (`4K / HD / SD`), 1–5 star ratings, review statuses (`New / Retouch / Ready / Published / Rejected`), video duration buckets, file formats, derivation kinds, and dominant color families. Save filters or create nested & dynamic smart collections.
- **Fast Review Lightbox & Instant 206 Video Seeking**: Press `Space` for distraction-free keyboard-driven review (rate, tag status, annotate). Local media playback uses streaming **HTTP `206 Partial Content` byte ranges** — verified to seek a 17-minute video to 80% in **~160 ms**.
- **Parent-Derivative Lineage**: Tracks `parent_asset_id` and `derivation_kind` across every video clip, processed derivative, collage, and AI upscale.
- **Quality/Duplicate Audit & Disk Maintenance**: Perceptual-hash near-duplicate clustering, Laplacian blur detection, low-resolution flagging, rule-based batch renaming preview, orphan disk file scanner, and dry-run library reorganization.

### 4.3 Creative Batch Processing Toolbox
- **Batch Normalize**: Crop to `original / 1:1 / 3:4 / 4:5 / 4:3 / 16:9 / 9:16`, cap max dimensions, convert to `JPEG / WebP / PNG`, enforce max file size in KB, **strip EXIF metadata**, and stamp custom text watermarks (6 positions + tile, configurable opacity).
- **One-Click Product Cutout**: Export clean **pure-white background** or **transparent PNG** cutouts.
- **AI 2× / 4× Upscaling**: Integrates optional `realesrgan-ncnn-vulkan` GPU upscaling (`realesrgan-x4plus`, `anime`, etc.) with automatic **high-precision Pillow Lanczos + UnsharpMask fallback**, automatically registering lineage derivatives.
- **Smart Video Scene Detection (`PySceneDetect`) & FFmpeg Batch Processing**: Auto-detect scene cuts with midpoint previews and clip export; batch-run 6 video ops (**mute B-roll**, **extract MP3**, **extract 16kHz WAV**, **compress 1080p MP4**, **extract hero covers**, **export GIF**).
- **Moodboards & Collages**: Combine 2–9 images into `2×2` moodboards, `3×3` grids, vertical e-commerce detail strips, or side-by-side comparison layouts.

### 4.4 Downstream Workflow Delivery
- **Platform Listing Kits**: One-click export bundles tailored for **Taobao/Tmall (`1:1 + 3:4`)**, **Xiaohongshu/Douyin (`3:4` + copy sheet)**, and **Amazon/Shopify (white-bg + WebP)**.
- **Editing Timelines (`FCPXML`)**: Package selected video clips, images, and confirmed subtitles into standard `FCPXML` projects ready for CapCut / Premiere Pro / Final Cut Pro.
- **Design & Knowledge Exports**: Export **Eagle library packs**, **Notion/Feishu structured asset packs**, **self-contained offline HTML delivery galleries** (double-click to review in any browser), plus Billfish and Obsidian workspace sync.
- **Workflow Presets & Local Read-Only Automation API**: Save multi-step presets and query assets/presets via Bearer-authenticated `127.0.0.1` endpoints (`/v1/assets`, `/v1/presets`).

### 4.5 Product Library, Supplier CRM & Price History
- Manage products, SKUs, bound media, favorites, ratings, decision states, and bulk attribute edits.
- **Safe Deduplication & Merge**: Detect duplicate products by external ID, URL, or title similarity; preview all transferred SKUs, bindings, tags, AI results, scorecards, and packages without ever deleting disk files.
- **Cross-Platform Same-Product Matching**: Group matching products across platforms using title, SKU, color, and visual cues with automatic price-spread calculation.
- **Supplier CRM & Price Tracking**: Track supplier contacts, MOQs, sample statuses, risk flags, multi-currency quotes (`CNY/USD/EUR/HKD/JPY`), historical price snapshots, and HMAC-signed Webhook alerts.
- **Multi-Format Export**: Export **Excel, PDF comparison reports, PPTX slide decks, JSON, Markdown, and CSV**.

### 4.6 Local Multimodal Understanding & AI Sourcing
- **RapidOCR** (image text extraction with mandatory human confirmation before search indexing), **faster-whisper** (speech-to-text + `.srt`/`.txt` export), **zxing-cpp** (barcode/QR decoding), dominant color palette & hybrid semantic/visual similarity search.
- **Multi-Provider AI Gateway**: Connect DeepSeek or any OpenAI-compatible API (including local Ollama) with per-model pricing/token analytics, **`trafilatura` clean Markdown denoising**, 7 standard product AI prompts, versioned custom Prompt templates, and customizable weighted **Scoring Profiles**.

### 4.7 Large-Library Performance & Local Operations
- **Benchmarked on 10,002 Products + 50,003 Assets** (packaged Windows build at 150% DPI): cold startup to first usable products in **1.14 s**, grid first-image render in **218 ms** (12/12 first-screen decoded within 1.5 s), median pagination latency **11 ms** (page 1) / **12 ms** (page 900), keyword search **53 ms**.
- **SQLite Online Hot Backup & Restore**, redacted diagnostics bundle export, Light/Dark/System themes, and global `Ctrl+K` command palette.

---

## 5. Real Software Screenshots

> Captured directly from the packaged Windows `CommerceCollector.exe` using clean synthetic demo data.

### 1. Workspace Overview (Light Theme)
![Workspace Overview](./screenshots/01-overview-light.png)

### 2. Product Library (Tabular Import · Catalog Import · Suppliers · Deduplication)
![Product Library](./screenshots/02-product-library.png)

### 3. Supplier Catalog Bulk Import & Lossless PDF/Office Image Extraction
![Catalog Import Dialog](./screenshots/03-catalog-import-dialog.png)

### 4. Asset Library & Creative Workflow Hub
![Asset Library & Workflow](./screenshots/04-asset-library-workflow.png)

### 5. 9-Tool Status Probe · Browser Clipper Bridge · RSS / RSSHub Auto-Sync
![Settings & Tools](./screenshots/05-settings-tools-rss.png)

### 6. Dark Theme Showcase
![Dark Mode Showcase](./screenshots/06-dark-mode-showcase.png)

---

## 6. 5-Minute Quick Start

1. Download and install `CommerceCollector-Setup-0.5.6-preview-x64.exe` from [GitHub Releases](https://github.com/kmm331752-ai/CommerceCollector/releases/latest).
2. Open **Settings → Storage** and choose a local directory for archived assets and SQLite data.
3. Bring in your first data via **Product Library → Catalog / Tabular Import**, **URL Collection**, **Local Import**, **Browser Clipper**, or **RSS Feeds**.
4. Open **Asset Library → Workflow Hub** to filter, fast-review (`Space`), batch-process, upscale, and export platform kits or `FCPXML` timelines.
5. *(Optional)* Add a DeepSeek or OpenAI-compatible API key under **Settings → Model Services** (encrypted via Windows DPAPI) to run AI product analysis and scoring comparisons.

---

## 7. Bundled & Optional External Tools Matrix

| Tool | Integration | Purpose |
| :--- | :--- | :--- |
| **Python Engine + SQLite** | Bundled | Core database, parsers, OCR, STT, catalog extraction, workflow orchestration |
| **FFmpeg / ffprobe** | Bundled | Media probing, muxing, scene clip splitting, video batch processing |
| **yt-dlp** | Bundled | Public video & audio downloading |
| **Managed Chromium** | Bundled | Dynamic storefront rendering and persistent login sessions |
| **gallery-dl** | Optional CLI | 300+ image gallery sites (Instagram, Pinterest, Weibo, etc.) |
| **BBDown / lux / N_m3u8DL-RE** | Optional CLI | High-bitrate Bilibili, CN video platforms, HLS/DASH streams |
| **aria2c** | Optional CLI | Optional 16-connection segmented download acceleration |
| **realesrgan-ncnn-vulkan** | Optional CLI | Optional GPU AI 2×/4× upscaling (falls back to Pillow Lanczos automatically) |

---

## 8. Privacy, Security & Compliance Commitments

- **Local-First Storage**: All business records, pricing, images, and videos remain strictly on your device.
- **Credential Protection & Redaction**: API keys are encrypted via Windows DPAPI (`safeStorage`); diagnostics exports automatically redact API keys, Bearer tokens, cookies, passwords, and Windows usernames.
- **Hardened Boundaries**: Loopback-only (`127.0.0.1`) Bearer-authenticated clipper bridge (zero cookie access), unified public IPv4/IPv6 & fail-closed DNS SSRF protection (blocking loopback, RFC 1918, cloud metadata, IPv4-mapped IPv6, and RFC 2544 `198.18.0.0/15`), strict boolean validation on declarative plugin manifests, and zero raw disk paths sent from renderer to main process.
- **Compliance**: No CAPTCHA bypass, login bypass, signature cracking, or anti-bot evasion is built into the software.

---

## 9. Download & Installation

Download from **[GitHub Releases](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)**:

- **Installer**: `CommerceCollector-Setup-0.5.6-preview-x64.exe`
- **OS**: Windows 10 / Windows 11 (64-bit x64)
- **Size**: 598,656,108 bytes (~571 MB)
- **SHA-256**: `61321C505EFC2CEF742EBEC726130B9B0148CF70FD39A6FED0153FE23302AB27`

> **SmartScreen Tip**: Preview builds are not yet signed with a commercial Authenticode certificate. Verify the SHA-256 hash below, then choose **More info → Run anyway**:
> ```powershell
> Get-FileHash .\CommerceCollector-Setup-0.5.6-preview-x64.exe -Algorithm SHA256
> ```

---

## 10. Latest Update Breakdown

Every release includes a clear **"What Changed"** breakdown in **[CHANGELOG.md](./CHANGELOG.md)** and on GitHub Releases:

- **v0.5.6-preview.20261228**: Added first-class supplier catalog import + `pypdf`/Office lossless image extraction, global clipper banner, `trafilatura` denoising, `feedparser` RSS/RSSHub sync, and AI 2×/4× upscaling with lineage; fixed long-video seeking via HTTP `206` byte ranges (~160 ms on 17-min video), redacted upscale IPC paths, enforced strict plugin booleans & origin-scoped local bridge downloads, and unified IPv4/IPv6 + fail-closed DNS SSRF checks. 👉 Full details in [CHANGELOG.md](./CHANGELOG.md).

---

## 11. FAQ

1. **Is CommerceCollector open source?** No — it is closed-source proprietary software. This repository distributes official installers, update breakdowns, and issue tracking only (see [LICENSE](./LICENSE)).
2. **Why is the installer ~571 MB?** It bundles a self-contained Python runtime, FFmpeg/ffprobe, yt-dlp, local OCR/STT/vision dependencies, and managed Chromium so you can run it out of the box with zero environment setup.
3. **Is an AI API key mandatory?** No. Every sourcing, cataloging, curation, processing, and export feature works 100% locally without any API key; an API key is only needed if you run AI product analysis/scoring.

---

## 12. Feedback, Ideas & Contact Developer

Have ideas, feature requests, workflow suggestions, or bug reports? Contact the developer directly:

- **Email**: [`l3254366784@outlook.com`](mailto:l3254366784@outlook.com)
- **GitHub Issues**: [Open an Issue](https://github.com/kmm331752-ai/CommerceCollector/issues)
- **Developer WeChat** (scan to add — please note "CommerceCollector"):

<p align="left">
  <img src="./assets/wechat-qr.png" alt="Developer WeChat QR Code" width="220" />
</p>

---

## License

**Closed Source — All Rights Reserved.** See [LICENSE](./LICENSE).
