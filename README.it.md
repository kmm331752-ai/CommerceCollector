<p align="center">
  <a href="./README.md">简体中文</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.ru.md">Русский</a> ·
  <a href="./README.ar.md">العربية</a> ·
  <strong>Italiano</strong>
</p>

# CommerceCollector

> **Workspace desktop local-first per sourcing e-commerce, raccolta asset multipiattaforma e workflow creativo AI (Windows x64)**  
> Questo repository è il **portale ufficiale di distribuzione per un software closed-source**: ospita gli installer desktop, le note dettagliate sugli aggiornamenti e i canali di feedback. **Il codice sorgente NON è open source.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#download)
[![License](https://img.shields.io/badge/Source-Closed%20Source%20(All%20Rights%20Reserved)-orange?style=flat-square)](./LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-2EA44F?style=flat-square)](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)
[![Changelog](https://img.shields.io/badge/Updates-CHANGELOG-6f42c1?style=flat-square)](./CHANGELOG.md)

---

## Download

Scarica l'installer per Windows dalla pagina **[GitHub Releases](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)**:

- **Installer**: `CommerceCollector-Setup-0.5.6-preview-x64.exe`
- **Sistema operativo**: Windows 10 / Windows 11 (64-bit x64)
- **Dimensione**: ~571 MB (include motore Python locale, FFmpeg, yt-dlp e Chromium gestito — pronto all'uso)
- **SHA-256**: `61321C505EFC2CEF742EBEC726130B9B0148CF70FD39A6FED0153FE23302AB27`

> **Nota su Windows SmartScreen**: questa versione preview non dispone ancora di certificato commerciale Authenticode. Se compare SmartScreen, verifica l'hash SHA-256 e clicca su **Ulteriori informazioni → Esegui comunque**:
> ```powershell
> Get-FileHash .\CommerceCollector-Setup-0.5.6-preview-x64.exe -Algorithm SHA256
> ```

---

## Screenshot reali del software

### Panoramica Workspace (Tema Chiaro)
![Panoramica Workspace](./screenshots/01-overview-light.png)

### Libreria Prodotti (Import Tabelle · Import Cataloghi · Fornitori · Deduplicazione)
![Libreria Prodotti](./screenshots/02-product-library.png)

### Import Massivo Cataloghi Fornitori ed Estrazione Immagini Lossless (PDF/Office)
![Import Cataloghi](./screenshots/03-catalog-import-dialog.png)

### Libreria Asset & Hub Workflow Creativo (Filtri · Video · Collage · AI Upscale · Esportazioni)
![Libreria Asset e Workflow](./screenshots/04-asset-library-workflow.png)

### Stato Strumenti · Bridge Clipper Browser · Sincronizzazione RSS / RSSHub
![Impostazioni e Strumenti](./screenshots/05-settings-tools-rss.png)

### Tema Scuro (Dark Theme)
![Tema Scuro](./screenshots/06-dark-mode-showcase.png)

---

## Dettaglio dell'ultimo aggiornamento (v0.5.6-preview.20261228)

Ogni rilascio include un'analisi chiara di **cosa è cambiato** in **[CHANGELOG.md](./CHANGELOG.md)**:

- **Nuove funzionalità**: accesso diretto all'importazione cataloghi `PDF/DOCX/PPTX/XLSX` con estrazione lossless delle immagini (`pypdf`); banner globale immediato per il browser clipper; pulizia dei testi web con `trafilatura`; sincronizzazione automatica feed RSS/Atom/RSSHub (`feedparser`); upscaling AI 2×/4× opzionale (`realesrgan-ncnn-vulkan`) con fallback Pillow Lanczos e tracciamento della genealogia.
- **Correzioni chiave e sicurezza**: supporto byte-range HTTP `206` per la ricerca fluida nei video lunghi (video da 17 minuti in ~160 ms); oscuramento dei percorsi locali nelle risposte IPC di upscaling; validazione booleana rigorosa per i manifest dei plugin; controllo unificato IPv4/IPv6 pubblico e DNS fail-closed (inclusi IPv4-mapped IPv6 e `198.18.0.0/15`).

---

## Funzionalità principali

- **Raccolta multicanale**: link e-commerce/social/storefront, importazione CSV/XLSX/XLS, analisi cataloghi fornitori PDF/Office, bridge clipper locale su `127.0.0.1` (senza lettura di cookie), feed RSS e monitoraggio automatico cartelle.
- **Libreria media e produzione creativa**: filtri multidimensionali, ricerca per palette cromatica e somiglianza visiva/semantica, valutazioni 1–5 stelle, raccolte nidificate e smart, normalizzazione batch (ritaglio/compressione/rimozione EXIF/watermark), scontorno, AI upscale 2×/4×, rilevamento scene video e collage/moodboard.
- **Sourcing AI e consegna**: kit pronti per marketplace, timeline FCPXML/CapCut, pacchetti Eagle/Notion, gallerie HTML offline, analisi e scoring AI dei prodotti, export PDF/PPTX/Excel/JSON/Markdown/CSV e backup/ripristino a caldo SQLite.

---

## Feedback, suggerimenti e contatti dello sviluppatore

Hai idee, suggerimenti o segnalazioni? Contatta direttamente lo sviluppatore:

- **Email**: [`l3254366784@outlook.com`](mailto:l3254366784@outlook.com)
- **GitHub Issues**: [Apri una segnalazione](https://github.com/kmm331752-ai/CommerceCollector/issues)
- **WeChat dello sviluppatore** (scansiona il QR code indicando «CommerceCollector»):

<p align="left">
  <img src="./assets/wechat-qr.png" alt="QR Code WeChat dello sviluppatore" width="220" />
</p>

---

## Licenza

**Closed Source — Tutti i diritti riservati (All Rights Reserved).** Consulta [LICENSE](./LICENSE) per i dettagli.
