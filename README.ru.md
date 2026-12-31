<p align="center">
  <a href="./README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <strong>Русский</strong> ·
  <a href="./README.ar.md">العربية</a> ·
  <a href="./README.it.md">Italiano</a>
</p>

<h1 align="center">CommerceCollector</h1>

<p align="center">
  <strong>Локальное рабочее пространство для подбора товаров · Сбор медиа · Пакетная обработка · AI-анализ (Windows x64)</strong><br/>
  <sub>Официальный центр релизов для Windows · Установщики, разборы обновлений и обратная связь</sub>
</p>

<p align="center">
  <a href="https://github.com/kmm331752-ai/CommerceCollector/releases/latest"><img src="https://img.shields.io/badge/Скачать-Windows%20x64-2EA44F?style=for-the-badge" alt="Download"/></a>
  <a href="./CHANGELOG.md"><img src="https://img.shields.io/badge/Обновления-CHANGELOG-6f42c1?style=for-the-badge" alt="Changelog"/></a>
  <a href="#контакты-разработчика"><img src="https://img.shields.io/badge/Контакты-Email%20%2F%20WeChat-0078D6?style=for-the-badge" alt="Contact"/></a>
</p>

![Главная панель](./screenshots/en-01-overview.png)

---

## Визуальный обзор возможностей

### 1. Сбор ссылок с разных платформ и автоопределение
Поддержка **1688, Taobao, Tmall, Pinduoduo, Shopify/Schema.org, Bilibili, Xiaohongshu и соцсетей** с автомаршрутизацией и докачкой.
![Сбор ссылок](./screenshots/en-06-url-collection.png)

---

### 2. Локальный импорт · Автомониторинг папок · Быстрый импорт каталогов
Предпросмотр файлов и папок, импорт **1688 Official Assistant (Excel+ZIP)**, мониторинг горячих папок и прямой вход для каталогов.
![Локальный импорт](./screenshots/03-local-import.png)

---

### 3. База товаров (Плитка / Таблица · Импорт таблиц · Дедупликация)
Учёт товаров, SKU, цен и рейтингов; импорт **CSV/XLSX/XLS**, безопасное слияние дубликатов без удаления файлов и экспорт.
![База товаров](./screenshots/en-02-kanban.png)

---

### 4. Импорт каталогов поставщиков и извлечение фото без потерь
Разбор **PDF / DOCX / PPTX / XLSX** с редактированием цен и MOQ + извлечение оригинальных изображений через `pypdf` (дедупликация SHA-256).
![Импорт каталогов](./screenshots/05-catalog-import-preview.png)

---

### 5. CRM поставщиков · Образцы · Риски и история цен
Контакты поставщиков, MOQ, статус образцов, флаги риска, мультивалютные прайсы и история цен.
![CRM поставщиков](./screenshots/06-suppliers-crm.png)

---

### 6. Высокоскоростная медиабиблиотека (Поиск по цвету · Быстрый отбор)
**Кэш миниатюр 320px WebP** + **перемотка видео HTTP 206** (~160 мс на 17-минутном видео), фильтры по палитре и статусам, OCR и просмотр по `Space`.
![Медиабиблиотека](./screenshots/07-asset-library-grid.png)

---

### 7. Пакетная обработка (Видео · Коллажи · AI-апскейл 2×/4×)
**FFmpeg-пакеты** (без звука B-roll / MP3·WAV / MP4 / обложки / GIF), **мудборды**, **удаление фона**, **очистка EXIF/водяные знаки** и **AI-апскейл 2×/4×** (`Real-ESRGAN` / Lanczos + генеалогия).
![Пакетная обработка и AI-апскейл](./screenshots/08-workflow-process.png)

---

### 8. Экспорт в один клик (Наборы площадок · FCPXML · Eagle · HTML-галерея)
Готовые пакеты для **Taobao/Xiaohongshu/Amazon**, таймлайны **CapCut/PR `FCPXML`**, пакеты **Eagle/Notion** и **автономная HTML-галерея**.
![Экспорт и доставка](./screenshots/en-03-asset-workflow-rename.png)

---

### 9. Центр AI-анализа (Мультимодели · Скоринг · Отчёты)
Подключение **DeepSeek / OpenAI / Ollama**, очистка страниц `trafilatura`, 7 стандартных промптов, скоринг и отчёты PDF/PPTX.
![Центр AI-анализа](./screenshots/en-04-video-script.png)

---

### 10. 9 инструментов · Клиппер без Cookie · Подписки RSS / RSSHub
Проверка 9 встроенных и внешних CLI (`yt-dlp / gallery-dl / BBDown / lux / N_m3u8DL-RE / aria2c / Real-ESRGAN / FFmpeg / ffprobe`), локальный клиппер `127.0.0.1` и автосинхронизация **RSS**.
![Настройки и инструменты](./screenshots/en-05-health-audit.png)

---

### 11. Калькулятор маржи (MOQ + Excel/PDF) · Мульти-пространства · AI-тегирование фото
Шаблоны комиссий **Amazon FBA / TikTok Shop / Shopify**, изолированные локальные базы SQLite для разных магазинов и автоматическое визуальное тегирование фото (Vision LLM + офлайн-движок).
![Калькулятор маржи и MOQ](./screenshots/en-08-profit-calculator.png)

![Мульти-пространства](./screenshots/en-09-workspaces.png)

![AI-визуальное тегирование](./screenshots/en-10-vision-autotag.png)

---

### 12. Тёмная тема (Dark Theme) и 100% локальная безопасность
Пагинация **11–12 мс** на 10 000+ товаров / 50 000+ активов, **горячий бэкап SQLite**, шифрование ключей DPAPI и защита от SSRF.
![Тёмная тема](./screenshots/en-07-dark-mode.png)

---

## Скачать

- **Установщик**: [GitHub Releases](https://github.com/kmm331752-ai/CommerceCollector/releases/latest) (`CommerceCollector-Setup-1.0.0-x64.exe`, Windows 10/11 x64, ~488.2 МБ)
- **SHA-256**: `0DE96827E4874EAE6E6704E46ABF680D13835EE026E6039D0152E1FBB6302021`
- **Разбор обновлений**: **[CHANGELOG.md](./CHANGELOG.md)**
- *Примечание: при предупреждении SmartScreen нажмите «Подробнее → Выполнить в любом случае».*

---

## Контакты разработчика

Идеи, предложения и сообщения об ошибках приветствуются (условия лицензии см. в [LICENSE](./LICENSE)):

- **Email**: [`l3254366784@outlook.com`](mailto:l3254366784@outlook.com)
- **GitHub Issues**: [Создать обращение](https://github.com/kmm331752-ai/CommerceCollector/issues)
- **WeChat разработчика** (укажите «CommerceCollector»):

<p align="left">
  <img src="./assets/wechat-qr.png" alt="QR-код WeChat" width="210" />
</p>
