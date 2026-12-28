<p align="center">
  <a href="./README.md">简体中文</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.ru.md">Русский</a> ·
  <a href="./README.ar.md">العربية</a> ·
  <strong>Italiano</strong>
</p>

# CommerceCollector

> **Workspace desktop tutto-in-uno e local-first per sourcing e-commerce, raccolta asset multipiattaforma, produzione creativa batch e analisi decisionale AI (Windows x64)**  
> Questo repository è il **portale ufficiale di distribuzione di un software closed-source**: ospita gli installer Windows, l'analisi dettagliata di ogni aggiornamento e i canali per inviare feedback. **Il codice sorgente NON è open source.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#download-e-installazione)
[![License](https://img.shields.io/badge/Source-Closed%20Source%20(All%20Rights%20Reserved)-orange?style=flat-square)](./LICENSE)
[![Download](https://img.shields.io/badge/Download-v0.5.6%20Preview%20x64-2EA44F?style=flat-square)](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)
[![Changelog](https://img.shields.io/badge/Updates-CHANGELOG-6f42c1?style=flat-square)](./CHANGELOG.md)

---

## 1. Perché CommerceCollector? Quali problemi risolve?

Buyer, venditori e-commerce e team creativi perdono ore ogni giorno tra strumenti scollegati:

| Problema ricorrente | Flusso tradizionale | Come lo risolve CommerceCollector |
| :--- | :--- | :--- |
| **Dati frammentati** | Link nei fogli di calcolo, cataloghi PDF/PPT dei fornitori nelle chat, foto e video sparsi in cartelle casuali | **Hub Locale Unificato (SQLite)**: prodotti, SKU, preventivi, fornitori, immagini, video, sottotitoli e testi OCR collegati in un unico workspace locale |
| **Duplicati e bassa qualità** | Stessa immagine scaricata più volte, miniature sfocate, nomi file incomprensibili | **Deduplicazione esatta SHA-256 + clustering visivo pHash + controllo sfocatura/risoluzione + ricerca per palette cromatica e semantica** |
| **Preparazione ripetitiva per listing e montaggio** | Ritaglio manuale per ogni marketplace, rimozione EXIF, watermark, scontorno, video muto B-roll, strisce dettagli | **Toolbox batch integrato + Kit per marketplace + Export timeline FCPXML per CapCut / Premiere Pro** pronti in un solo passaggio |
| **Selezione prodotti a sensazione** | Preventivi persi, nessuna cronologia prezzi né confronto strutturato | **Storico prezzi + CRM fornitori (campioni/rischi/MOQ) + matching cross-piattaforma + analisi/scoring AI e report PDF/PPTX** |
| **Rischi cloud e abbonamenti SaaS** | Prezzi di acquisto sensibili caricati su cloud di terzi con canoni mensili | **100% Local-First**: database, originali e preventivi restano sul tuo PC Windows, con backup a caldo SQLite ed export in formati aperti |

---

## 2. A chi è rivolto?

- **Team di sourcing e venditori e-commerce (cross-border e locali)**: unifica 1688, Taobao/Tmall, Pinduoduo, Shopify/storefront indipendenti e cataloghi fornitori PDF/PPT/Excel per confrontare prezzi, gestire campioni e produrre report AI.
- **Editor video e team social commerce**: raccogli video di riferimento, rileva automaticamente le scene (`PySceneDetect`), trascrivi l'audio in sottotitoli `.srt` (`faster-whisper`), rimuovi l'audio in blocco per B-roll ed esporta progetti `FCPXML` per CapCut / Premiere Pro / Final Cut Pro.
- **Designer visivi e merchandiser**: cerca ispirazioni per colore dominante, seleziona rapidamente (1–5 stelle e stati di revisione), normalizza in batch (ritaglio/EXIF/watermark), scontorna su sfondo bianco/trasparente, esegui AI upscale 2×/4×, crea moodboard ed esporta librerie Eagle o gallerie HTML offline.
- **Imprenditori indipendenti**: gestisci l'intero ciclo «sourcing → archivio media → analisi AI → pacchetto di pubblicazione» su un solo PC Windows senza vincoli cloud.

---

## 3. Approfondimento sui 7 moduli principali

### 3.1 Acquisizione multicanale di prodotti e asset
- **Link e-commerce, storefront indipendenti e social**: routing automatico su 1688, Taobao, Tmall, Pinduoduo, Bilibili, YouTube, Instagram, Pinterest, Weibo e qualsiasi sito pubblico compatibile con `Schema.org / JSON-LD / OpenGraph` (Shopify, WooCommerce, siti brand DTC). Include discovery da Sitemap/RSS, rate-limiting per host, ripresa HTTP Range, filtro risoluzione minima e importatore dedicato **1688 Official Assistant (Excel + ZIP)**.
- **Importazione cataloghi fornitori ed estrazione lossless di immagini**: accessibile direttamente da **Libreria Prodotti** e **Import Locale**. Analizza `PDF`, `DOCX`, `PPTX`, `XLSX`, `XLS`, `CSV`, `HTML` e `Markdown` con `MarkItDown` per creare prodotti e preventivi in blocco; integra **`pypdf` + lettura media Office** per estrarre le immagini originali ad alta risoluzione senza ricompressione (con deduplicazione SHA-256).
- **Importazione massiva tabelle (CSV / XLSX / XLS)**: compatibile con `.xlsx`, vecchi `.xls` BIFF e `.csv` con anteprima e gestione dei duplicati.
- **Bridge Clipper Browser MV3 (v1.2.0)**: bridge locale `127.0.0.1` protetto da token Bearer casuale (**nessuna lettura dei cookie**), classificazione sezioni DOM (principale/SKU/dettaglio/galleria), upgrade di 9 grandi CDN alle immagini originali lossless e banner globale immediato nell'app desktop.
- **Feed RSS / Atom / RSSHub e cartelle monitorate**: sincronizzazione automatica di feed RSS/Atom/RSSHub con tagging e monitoraggio cartelle locali o directory di registrazione esterna (`DouyinLiveRecorder`, `biliup`, `res-downloader`).

### 3.2 Libreria media locale ad alte prestazioni e revisione
- **Cache miniature LRU WebP 320px**, vista Tabella e Griglia, filtro rapido `Tutti / Social / Cartelle Locali`.
- **Filtri multidimensionali, raccolte nidificate e smart**: combinabili per orientamento, qualità (`4K/HD/SD`), rating 1–5 stelle, stato di revisione, durata video, formato, tipo di derivato e famiglia cromatica.
- **Revisione rapida a schermo intero (`Space`) e seek video immediato (`HTTP 206`)**: il protocollo asset locale supporta streaming byte-range — un video di 17 minuti salta all'80% in circa **160 ms**.
- **Genealogia degli asset (Lineage)**, audit duplicati/sfocatura (pHash + Laplaciano), rinomina automatica, scansione file orfani e riorganizzazione sicura con anteprima (`dry-run`).

### 3.3 Toolbox creativo batch per immagini e video
- **Normalizzazione batch**: ritaglio proporzioni (`originale / 1:1 / 3:4 / 4:5 / 4:3 / 16:9 / 9:16`), lato massimo, conversione `JPEG/WebP/PNG`, limite peso in KB, **rimozione completa EXIF** e watermark testuale configurabile.
- **Scontorno con un clic**: esportazione su **sfondo bianco puro** o **PNG trasparente**.
- **AI Upscale 2× / 4×**: supporto opzionale GPU `realesrgan-ncnn-vulkan` con fallback automatico **Pillow Lanczos + nitidezza** e tracciamento automatico della genealogia.
- **Rilevamento scene (`PySceneDetect`) e batch FFmpeg**: esportazione clip per scena + 6 azioni video (rimozione audio B-roll, estrazione MP3, WAV 16kHz, compressione 1080p MP4, copertine, GIF) e creazione moodboard/collage (`2×2`, `3×3`, striscia verticale dettagli, confronto affiancato).

### 3.4 Consegna diretta a piattaforme e software esterni
- **Kit pronti per marketplace**: Taobao/Tmall (`1:1 + 3:4`), Xiaohongshu/Douyin (`3:4` + testi), Amazon/Shopify (sfondo bianco + WebP).
- **Timeline di montaggio (`FCPXML`)**: pacchetto pronto per CapCut / Premiere Pro / Final Cut Pro con clip, immagini e sottotitoli.
- **Esportazioni per design e team**: pacchetti **Eagle**, **Notion/Feishu**, **galleria HTML offline autonoma** (apribile con un doppio clic), sincronizzazione Billfish/Obsidian, preset di workflow e API locale read-only (`/v1/assets`, `/v1/presets`).

### 3.5 Libreria prodotti, CRM fornitori e storico prezzi
- Gestione completa di prodotti, SKU, asset collegati, rating, stati decisionali, modifica massiva e fusione sicura dei duplicati (**senza mai eliminare i file su disco**); aggregazione automatica cross-piattaforma con calcolo dello spread di prezzo.
- CRM fornitori (contatti, MOQ, stato campioni, livello di rischio, quotazioni multivaluta `CNY/USD/EUR/HKD/JPY`), storico prezzi, avvisi Webhook firmati HMAC ed export in **Excel, PDF, PPTX, JSON, Markdown, CSV**.

### 3.6 Analisi locale multimodale e AI Sourcing
- **RapidOCR** (estrazione testo con conferma umana prima dell'indicizzazione), **faster-whisper** (trascrizione vocale + export `.srt`/`.txt`), **zxing-cpp** (codici a barre e QR), palette cromatica e ricerca ibrida semantica/visiva.
- **Gateway AI multimodello**: DeepSeek e qualsiasi API compatibile OpenAI (incluso Ollama locale), pulizia pagine web via `trafilatura`, 7 prompt standard di analisi prodotto, template versionati, profili di scoring personalizzabili e monitoraggio token/costi.

### 3.7 Prestazioni su grandi librerie e sicurezza locale
- **Benchmark reale su 10.002 prodotti e 50.003 asset** (Windows, scaling 150% DPI): avvio fino ai primi prodotti in **1,14 s**, prima immagine in griglia in **218 ms** (12/12 decodificate entro 1,5 s), mediana paginazione **11 ms** (pag. 1) / **12 ms** (pag. 900), ricerca parole chiave **53 ms**.
- Backup/ripristino a caldo SQLite, export diagnostica redatta, chiavi API cifrate con Windows DPAPI, protezioni SSRF unificate (IPv4/IPv6 e DNS fail-closed), e nessun meccanismo di bypass CAPTCHA, login o anti-bot.

---

## 4. Screenshot reali del software

### 1. Panoramica Workspace (Tema Chiaro)
![Panoramica Workspace](./screenshots/01-overview-light.png)

### 2. Libreria Prodotti
![Libreria Prodotti](./screenshots/02-product-library.png)

### 3. Import Cataloghi Fornitori ed Estrazione Immagini Lossless
![Import Cataloghi](./screenshots/03-catalog-import-dialog.png)

### 4. Libreria Asset & Hub Workflow Creativo
![Libreria Asset e Workflow](./screenshots/04-asset-library-workflow.png)

### 5. Stato 9 Strumenti · Clipper Browser · RSS / RSSHub
![Impostazioni e Strumenti](./screenshots/05-settings-tools-rss.png)

### 6. Tema Scuro (Dark Theme)
![Tema Scuro](./screenshots/06-dark-mode-showcase.png)

---

## 5. Download e installazione

Scarica l'installer da **[GitHub Releases](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)**:

- **Installer**: `CommerceCollector-Setup-0.5.6-preview-x64.exe` (Windows 10/11 64-bit x64, 598.656.108 byte / ~571 MB)
- **SHA-256**: `61321C505EFC2CEF742EBEC726130B9B0148CF70FD39A6FED0153FE23302AB27`

> **Windows SmartScreen**: questa versione preview non dispone ancora di firma commerciale Authenticode. Verifica l'hash SHA-256 e clicca **Ulteriori informazioni → Esegui comunque**:
> ```powershell
> Get-FileHash .\CommerceCollector-Setup-0.5.6-preview-x64.exe -Algorithm SHA256
> ```

**Analisi dettagliata degli aggiornamenti**: ogni versione include la sezione completa «cosa è cambiato» in **[CHANGELOG.md](./CHANGELOG.md)**.

---

## 6. Feedback, suggerimenti e contatti dello sviluppatore

Hai idee, proposte o segnalazioni? Contatta direttamente lo sviluppatore:

- **Email**: [`l3254366784@outlook.com`](mailto:l3254366784@outlook.com)
- **GitHub Issues**: [Apri una segnalazione](https://github.com/kmm331752-ai/CommerceCollector/issues)
- **WeChat dello sviluppatore** (scansiona il QR code indicando «CommerceCollector»):

<p align="left">
  <img src="./assets/wechat-qr.png" alt="QR Code WeChat dello sviluppatore" width="220" />
</p>

---

## Licenza

**Closed Source — Tutti i diritti riservati (All Rights Reserved).** Consulta [LICENSE](./LICENSE).
