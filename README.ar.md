<p align="center">
  <a href="./README.md">简体中文</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.ru.md">Русский</a> ·
  <strong>العربية</strong> ·
  <a href="./README.it.md">Italiano</a>
</p>

<div dir="rtl">

# CommerceCollector（مساعد جمع وتحليل المنتجات）

> **مساحة عمل مكتبية محلية لاختيار منتجات التجارة الإلكترونية، وجمع الوسائط متعددة المنصات، وتدفق العمل الإبداعي بالذكاء الاصطناعي (Windows x64)**  
> هذا المستودع مخصص **لتوزيع حزمة التثبيت الرسمية للبرنامج المغلق المصدر** ومشاركة تفاصيل التحديثات واستقبال اقتراحات المستخدمين، **ولا يحتوي على الشيفرة المصدرية**.

</div>

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=flat-square)](#التحميل-والتثبيت)
[![License](https://img.shields.io/badge/Source-Closed%20Source%20(All%20Rights%20Reserved)-orange?style=flat-square)](./LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-2EA44F?style=flat-square)](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)
[![Changelog](https://img.shields.io/badge/Updates-CHANGELOG-6f42c1?style=flat-square)](./CHANGELOG.md)

---

<div dir="rtl">

## التحميل والتثبيت

يمكنك تحميل مثبت Windows مباشرة من **[صفحة الإصدارات (GitHub Releases)](https://github.com/kmm331752-ai/CommerceCollector/releases/latest)**:

- **اسم ملف التثبيت**: `CommerceCollector-Setup-0.5.6-preview-x64.exe`
- **نظام التشغيل**: Windows 10 / Windows 11 (نواة 64 بت x64)
- **حجم الملف**: حوالي 571 ميجابايت (يتضمن محرك Python المحلي وFFmpeg وyt-dlp ومتصفحًا مدمجًا، جاهز للعمل فورًا)
- **بصمة SHA-256**: `61321C505EFC2CEF742EBEC726130B9B0148CF70FD39A6FED0153FE23302AB27`

> **ملاحظة Windows SmartScreen**: هذه النسخة التجريبية غير موقّعة بشهادة توقيع تجارية بعد. إذا ظهر تنبيه SmartScreen، يرجى التحقق من بصمة SHA-256 ثم النقر على **مزيد من المعلومات ← التشغيل على أي حال**.

</div>

```powershell
Get-FileHash .\CommerceCollector-Setup-0.5.6-preview-x64.exe -Algorithm SHA256
```

---

<div dir="rtl">

## لقطات شاشة حقيقية من البرنامج

### 1. لوحة العمل الرئيسية (الوضع الفاتح)
</div>

![لوحة العمل الرئيسية](./screenshots/01-overview-light.png)

<div dir="rtl">

### 2. مكتبة المنتجات (استيراد الجداول · استيراد الكتالوجات · الموردون · دمج المكررات)
</div>

![مكتبة المنتجات](./screenshots/02-product-library.png)

<div dir="rtl">

### 3. استيراد كتالوجات الموردين واستخراج الصور الأصلية بدون فقدان جودة (PDF / Office)
</div>

![استيراد كتالوجات الموردين](./screenshots/03-catalog-import-dialog.png)

<div dir="rtl">

### 4. مكتبة الوسائط ومركز تدفق العمل الإبداعي (تصفية متعددة · معالجة الفيديو · تكبير AI · تصدير)
</div>

![مكتبة الوسائط وتدفق العمل](./screenshots/04-asset-library-workflow.png)

<div dir="rtl">

### 5. فحص الأدوات · جسر قصاصات المتصفح · مزامنة RSS / RSSHub التلقائية
</div>

![الإعدادات والأدوات](./screenshots/05-settings-tools-rss.png)

<div dir="rtl">

### 6. الوضع الداكن (Dark Theme)
</div>

![الوضع الداكن](./screenshots/06-dark-mode-showcase.png)

---

<div dir="rtl">

## ملخص تحليل آخر تحديث (v0.5.6-preview.20261228)

يتضمن كل إصدار شرحًا تفصيليًا لما تم تحديثه في ملف **[CHANGELOG.md](./CHANGELOG.md)**:

- **ميزات جديدة**: ترقية استيراد كتالوجات `PDF/DOCX/PPTX/XLSX` إلى مدخل رئيسي مع استخراج الصور الأصلية عبر `pypdf`؛ شريط تنبيه فوري عند استلام قصاصات المتصفح؛ تنظيف النصوص عبر `trafilatura`؛ مزامنة خلاصات RSS/Atom/RSSHub عبر `feedparser`؛ دعم تكبير الصور بالذكاء الاصطناعي 2×/4× (`realesrgan-ncnn-vulkan`) مع خيار بديل عالي الدقة وتتبع الأصول المشتقة.
- **إصلاحات جوهرية وأمنية**: دعم البث الجزئي `HTTP 206` لتقديم وتأخير الفيديوهات الطويلة فورًا (فيديو 17 دقيقة يستجيب خلال 160 مللي ثانية)؛ إزالة المسارات المطلقة من استجابات التكبير؛ التحقق الصارم من القيم المنطقية في ملفات الإضافات؛ توحيد فحص عناوين IPv4/IPv6 العامة وDNS ضد SSRF.

---

## أبرز المميزات

- **جمع المنتجات والوسائط من مصادر متعددة**: روابط المتاجر ومنصات التواصل، استيراد جداول CSV/XLSX/XLS، تحليل كتالوجات الموردين، جسر المتصفح المحلي `127.0.0.1` (دون قراءة ملفات تعريف الارتباط)، ومراقبة المجلدات الساخنة وخلاصات RSS.
- **مكتبة وسائط ومعالجة إبداعية**: البحث باللون السائد والبحث الدلالي/البصري، تقييم 1–5 نجوم، مجموعات ذكية ومتداخلة، توحيد المقاسات وإزالة EXIF والعلامة المائية، إزالة الخلفية، تكبير الصور 2×/4×، وتقسيم مشاهد الفيديو وإنشاء لوحات الإلهام.
- **تحليل الذكاء الاصطناعي والتصدير**: تقييم المنتجات بالذكاء الاصطناعي، مطابقة المنتجات عبر المنصات، تصدير FCPXML وEagle وNotion ومعارض HTML دون اتصال وتقارير PDF/PPTX/Excel، مع نسخ احتياطي فوري لقاعدة البيانات المحلية SQLite.

---

## الاقتراحات والتواصل مع المطور

نرحب بجميع **الأفكار والاقتراحات وتقارير الأخطاء** عبر الوسائل التالية:

- **البريد الإلكتروني (Email)**: [`l3254366784@outlook.com`](mailto:l3254366784@outlook.com)
- **GitHub Issues**: [إرسال اقتراح أو بلاغ](https://github.com/kmm331752-ai/CommerceCollector/issues)
- **إضافة المطور على WeChat** (امسح رمز QR مع كتابة «CommerceCollector»):

</div>

<p align="right">
  <img src="./assets/wechat-qr.png" alt="رمز QR لحساب WeChat الخاص بالمطور" width="220" />
</p>

---

<div dir="rtl">

## حقوق الملكية والترخيص

هذا البرنامج **مغلق المصدر وجميع الحقوق محفوظة (All Rights Reserved)**. راجع ملف [LICENSE](./LICENSE) للتفاصيل.

</div>
