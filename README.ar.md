<div dir="rtl">

# H-RustyFiles — مدير الملفات السريع (النسخة العربية)

**H-RustyFiles** هو إصدار مبني على المشروع مفتوح المصدر **rustyfiles** (بلغة **Rust + GPUI**)، مُطوَّر ليعمل بسرعة فائقة دون تجمّد الواجهة، مع مراجعة للترجمة العربية وتحسينات لاتجاه العرض من اليمين إلى اليسار (RTL).

## المزايا الرئيسية

- **لا ينتظر القرص أبدًا:** قراءة المجلدات والأيقونات والصور المصغّرة وقوائم السياق وعمليات النسخ تعمل جميعها في خيوط خلفية حتى لا تتجمّد الواجهة.
- **علامات التبويب واللوحة المزدوجة:** تصفّح عدة مجلدات في نافذة واحدة أو اعرض لوحتين جنبًا إلى جنب.
- **الأرشيفات كمجلدات:** افتح ملفات ZIP و7z وRAR وTAR وتصفّحها مباشرة.
- **معاينة سريعة (DirectLook):** معاينة فورية للملفات بالضغط على `Space`.
- **بحث فوري وإعادة تسمية مجمّعة وتراجع (Undo).**
- **تحسينات عربية وRTL:** تدقيق مصطلحات `crates/rf-app/locales/ar.json`، وعكس أيقونات التنقّل وحسابات سحب الأشرطة الجانبية في وضع RTL.

## تفعيل اللغة العربية

1. افتح **الإعدادات ← عام ← اللغة** (`Settings → General → Language`).
2. اختر **العربية (beta)**.

راجع [docs/H-RUSTYFILES-ARABIC-RTL.md](docs/H-RUSTYFILES-ARABIC-RTL.md) لمعرفة تفاصيل ما تم إنجازه في دعم العربية وRTL وما يتبقّى للتحقق المرئي على Windows.

## البناء والتثبيت

- **Windows (CI):** يتوفّر سير عمل GitHub Actions في [`.github/workflows/h-rustyfiles-windows.yml`](.github/workflows/h-rustyfiles-windows.yml) لبناء نسخة الإصدار وإنشاء مثبّت `H-RustyFiles-Setup.exe` موقّع ذاتيًا بـ `CN=Eng. Hayder Fuad` (تُولَّد الشهادة مؤقتًا داخل CI دون حفظ أي مفاتيح في المستودع) مع ملف `SHA256SUMS.txt`.
- **البناء المحلي (Linux للاختبارات المشتركة):**
  ```bash
  cargo test -p rf-i18n -p rf-core
  ```
- **فحص ملف الترجمة العربية:**
  ```bash
  python3 scripts/i18n_check.py ar
  ```

## المطوّر (النسخة العربية — H-RustyFiles)

- **الاسم:** Eng. Hayder Fuad
- **الهاتف:** `776797221 967+` (`+967776797221`)
- **البريد الإلكتروني:** `asydalwr@gmail.com`
- **GitHub:** <https://github.com/asydalwr/H-RustyFiles>

## الترخيص ونسبة الفضل

هذا المشروع مشتق من **rustyfiles** تحت رخصة **MIT**:

- **المشروع الأصلي:** [gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)
- **حقوق المشروع الأصلي:** Copyright (c) 2026 Özer Güzel (gelenmedya)
- **نص الترخيص الكامل:** [LICENSE](LICENSE) (محفوظ كما هو دون تعديل)
- **إشعار الإسناد:** [NOTICE.md](NOTICE.md)

</div>
