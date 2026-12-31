<p align="center">
  <a href="./README.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.ru.md">Русский</a> ·
  <strong>العربية</strong> ·
  <a href="./README.it.md">Italiano</a>
</p>

<h1 align="center">CommerceCollector</h1>

<p align="center">
  <strong>مساحة عمل محلية لاختيار المنتجات · جمع الوسائط · المعالجة المجمّعة · تحليل الذكاء الاصطناعي (Windows x64)</strong><br/>
  <sub>بوابة الإصدارات الرسمية لنظام Windows · حزم التثبيت وتفاصيل التحديثات وملاحظات المستخدمين</sub>
</p>

<p align="center">
  <a href="https://github.com/kmm331752-ai/CommerceCollector/releases/latest"><img src="https://img.shields.io/badge/تحميل-Windows%20x64-2EA44F?style=for-the-badge" alt="Download"/></a>
  <a href="./CHANGELOG.md"><img src="https://img.shields.io/badge/التحديثات-CHANGELOG-6f42c1?style=for-the-badge" alt="Changelog"/></a>
  <a href="#التواصل-مع-المطور"><img src="https://img.shields.io/badge/تواصل-Email%20%2F%20WeChat-0078D6?style=for-the-badge" alt="Contact"/></a>
</p>

![لوحة العمل الرئيسية](./screenshots/en-01-overview.png)

---

<div dir="rtl">

## جولة مرئية في المميزات المنفّذة

### 1. جمع الروابط متعدد المنصات والتوجيه التلقائي
يدعم **1688 وTaobao وTmall وPinduoduo ومتاجر Shopify/Schema.org وBilibili وXiaohongshu ومنصات التواصل** مع تنظيم السرعة واستكمال التحميل.
</div>

![جمع الروابط](./screenshots/en-06-url-collection.png)

---

<div dir="rtl">

### 2. الاستيراد المحلي · مراقبة المجلدات الساخنة · مدخل الكتالوجات
استيراد الملفات والمجلدات، حزم **1688 Official Assistant**، مجلدات التسجيل التلقائي، ومدخل مباشر لكتالوجات الموردين.
</div>

![الاستيراد المحلي](./screenshots/03-local-import.png)

---

<div dir="rtl">

### 3. مكتبة المنتجات (عرض شبكي / جدولي · استيراد الجداول · دمج المكررات)
إدارة المنتجات والـ SKU والأسعار والتقييمات مع استيراد **CSV/XLSX/XLS** ودمج آمن للمكررات دون حذف الملفات.
</div>

![مكتبة المنتجات](./screenshots/en-02-kanban.png)

---

<div dir="rtl">

### 4. استيراد كتالوجات الموردين واستخراج الصور الأصلية بدون فقدان جودة
تحليل ملفات **PDF / DOCX / PPTX / XLSX** وتحرير الأسعار والحد الأدنى للطلب (MOQ) + استخراج الصور الأصلية عبر `pypdf` مع إزالة التكرار SHA-256.
</div>

![معاينة استيراد الكتالوج](./screenshots/05-catalog-import-preview.png)

---

<div dir="rtl">

### 5. إدارة الموردين (CRM) · العينات · المخاطر وسجل الأسعار
متابعة بيانات الموردين، MOQ، حالة العينات، مستويات المخاطر، وعروض الأسعار بعملات متعددة.
</div>

![إدارة الموردين](./screenshots/06-suppliers-crm.png)

---

<div dir="rtl">

### 6. مكتبة وسائط فائقة السرعة (البحث باللون · المجموعات الذكية · المراجعة السريعة)
**ذاكرة صور مصغرة 320px WebP** + **تقديم فيديو فوري HTTP 206** (160 مللي ثانية لفيديو 17 دقيقة)، البحث باللون، OCR، والمراجعة السريعة بزر `Space`.
</div>

![مكتبة الوسائط](./screenshots/07-asset-library-grid.png)

---

<div dir="rtl">

### 7. صندوق المعالجة المجمّعة (فيديو · لوحات إلهام · تكبير AI 2×/4×)
**معالجة FFmpeg للفيديو** (كتم الصوت / MP3·WAV / MP4 / أغلفة / GIF)، **لوحات إلهام وشرائط تفاصيل**، **إزالة الخلفية**، **مسح EXIF/علامة مائية**، و**تكبير AI 2×/4×** (`Real-ESRGAN` أو Lanczos مع تتبع النسب).
</div>

![المعالجة الإبداعية وتكبير AI](./screenshots/08-workflow-process.png)

---

<div dir="rtl">

### 8. التصدير المباشر (حزم المنصات · FCPXML · Eagle · معرض HTML دون اتصال)
تصدير حزم **Taobao/Xiaohongshu/Amazon**، تايملاين **CapCut/PR `FCPXML`**، حزم **Eagle/Notion**، و**معرض HTML يعمل دون إنترنت**.
</div>

![التصدير والتسليم](./screenshots/en-03-asset-workflow-rename.png)

---

<div dir="rtl">

### 9. مركز تحليل الذكاء الاصطناعي (نماذج متعددة · تقييم · تقارير PDF/PPTX)
يدعم **DeepSeek / OpenAI / Ollama المحلي** مع تنظيف النصوص `trafilatura` و7 قوالب تحليل قياسية وتقارير مقارنة.
</div>

![مركز الذكاء الاصطناعي](./screenshots/en-04-video-script.png)

---

<div dir="rtl">

### 10. فحص 9 أدوات · جسر متصفح دون Cookie · مزامنة RSS / RSSHub
فحص 9 أدوات مدمجة واختيارية (`yt-dlp / gallery-dl / BBDown / lux / N_m3u8DL-RE / aria2c / Real-ESRGAN / FFmpeg / ffprobe`) مع جسر قصاصات `127.0.0.1` ومزامنة **RSS**.
</div>

![الإعدادات والأدوات](./screenshots/en-05-health-audit.png)

---

<div dir="rtl">

### 11. حاسبة الأرباح وشرائح MOQ · مساحات عمل متعددة · الوسم البصري بالذكاء الاصطناعي
قوالب **Amazon FBA / TikTok Shop / Shopify** مع تصدير Excel/PDF، قواعد بيانات SQLite معزولة لكل متجر، ووسم بصري تلقائي للصور يعمل محلياً دون إنترنت.
</div>

![حاسبة الأرباح وشرائح MOQ](./screenshots/en-08-profit-calculator.png)

![مدير مساحات العمل المتعددة](./screenshots/en-09-workspaces.png)

![الوسم البصري التلقائي](./screenshots/en-10-vision-autotag.png)

---

<div dir="rtl">

### 12. الوضع الداكن (Dark Theme) وأمان محلي 100%
تصفح **11–12 مللي ثانية** على 10,000+ منتج / 50,000+ أصل، **نسخ احتياطي فوري SQLite**، تشفير DPAPI، وحماية SSRF كاملة.
</div>

![الوضع الداكن](./screenshots/en-07-dark-mode.png)

---

<div dir="rtl">

## التحميل

- **ملف التثبيت**: [GitHub Releases](https://github.com/kmm331752-ai/CommerceCollector/releases/latest) (`CommerceCollector-Setup-1.0.0-x64.exe`، لنظام Windows 10/11 64-bit، ~488.2 ميجابايت)
- **SHA-256**: `0DE96827E4874EAE6E6704E46ABF680D13835EE026E6039D0152E1FBB6302021`
- **تفاصيل التحديثات**: راجع **[CHANGELOG.md](./CHANGELOG.md)** لمعرفة ما تم تحديثه في كل إصدار.
- *ملاحظة: عند ظهور تنبيه SmartScreen انقر «مزيد من المعلومات ← التشغيل على أي حال».*

---

## التواصل مع المطور

نرحب بأي أفكار أو اقتراحات أو بلاغات في أي وقت (راجع [LICENSE](./LICENSE) لشروط الترخيص):

- **Email**: [`l3254366784@outlook.com`](mailto:l3254366784@outlook.com)
- **GitHub Issues**: [إرسال اقتراح أو بلاغ](https://github.com/kmm331752-ai/CommerceCollector/issues)
- **WeChat المطور** (مع ملاحظة «CommerceCollector»):

</div>

<p align="right">
  <img src="./assets/wechat-qr.png" alt="رمز QR لحساب WeChat" width="210" />
</p>
