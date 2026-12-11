# تقرير الفحص اليدوي وحالات الاختبار — موقع Wfrley

**تاريخ الفحص:** 10–11 ديسمبر 2026  
**المهندسة المسؤولة:** م/ شهد حسام (`ShahdHossam9`)  
**النطاق المستهدف:** https://wfrley.com/  
**بيئة الفحص:** Chrome Desktop (`1440×900`) + Mobile (`390×844`) + فحص الشبكة والترويسات

---

## النتيجة العامة

الصفحات الأساسية للموقع (`/home` و `/pricing` و `/register`) تفتح بحالة `HTTP 200`، وزر `Login` يوجّه بشكل سليم إلى لوحة الإدارة (`https://admin.wfrley.com/?language=en`)، كما أن التجاوب على الموبايل سليم بدون تمرير أفقي. **لكن الموقع يعاني من مشكلات واضحة في التعريب (RTL) ومعالجة المسارات (Routing/404) والسيو:** عند اختيار اللغة العربية يظل اتجاه الصفحة `LTR` واللغة `lang="en"`، وفتح مسارات غير معرفة مثل `/login` أو أي رابط خاطئ يُسقط Angular Router بخطأ `NG04002` ويعرض شاشة بيضاء فارغة، كما أن `robots.txt` و`sitemap.xml` يرجعان صفحة HTML بدلاً من الملفات القياسية.

---

## 1. ملخص المشاكل المؤكدة (Bug Summary)

| ID | المشكلة | الفئة | الخطورة | الصفحة / المسار |
|---|---|---|---|---|
| `BUG-WFR-01` | عند التحويل إلى العربية يظل اتجاه الصفحة `LTR` وسمة `lang="en"` بدون `dir="rtl"` | التدويل (i18n / RTL) | **عالية (High)** | جميع الصفحات |
| `BUG-WFR-02` | المسارات غير المعرفة (مثل `/login` أو `/nonexistent`) تسبّب خطأ `NG04002` وشاشة بيضاء فارغة | التوجيه ومعالجة الأخطاء | **عالية (High)** | `/login`, `/*` |
| `BUG-WFR-03` | فشل تحميل سكربت خارجي `bootstrap-icons.js` على جميع الصفحات (`ERR_BLOCKED_BY_ORB`) | الواجهة والشبكة | **متوسطة (Medium)** | `/home`, `/pricing`, `/register` |
| `BUG-WFR-04` | ملفا `/robots.txt` و `/sitemap.xml` يرجعان كود HTML الخاص بالـ SPA بدل TXT/XML | السيو والبنية (SEO) | **متوسطة (Medium)** | `/robots.txt`, `/sitemap.xml` |
| `BUG-WFR-05` | غياب كامل لوسوم السيو الأساسية والمشاركة الاجتماعية وتكرار 3 وسوم `<h1>` في الرئيسية | السيو (SEO) | **متوسطة (Medium)** | `/home`, `/pricing`, `/register` |
| `BUG-WFR-06` | بطء ملحوظ في التحميل الأولي للرئيسية (~43.4 ثانية حتى `networkidle`) | الأداء (Performance) | **متوسطة (Medium)** | `/home` |
| `BUG-WFR-07` | غياب ترويسات الحماية الأساسية من استجابة الخادم | الأمان (Security) | **متوسطة (Medium)** | جميع المسارات |
| `BUG-WFR-08` | تداخل HTML غير قياسي (`<button>` داخل `<a>`) و11 صورة بدون `alt` | سهولة الوصول (A11y) | **منخفضة (Low)** | `/home` |
| `BUG-WFR-09` | أخطاء إملائية وتنسيقية طفيفة (`business&`, `pricing` بحرف صغير، `White-lable app.png`) | جودة المحتوى | **منخفضة (Low)** | `/home` |

---

## 2. تفاصيل المشاكل المؤكدة (Detailed Bug Reports)

### `BUG-WFR-01` — بقاء اتجاه الصفحة `LTR` و `lang="en"` بعد التحويل للعربية
* **الخطورة:** عالية (High)
* **خطوات إعادة الإنتاج:**
  1. افتح https://wfrley.com/home.
  2. اختر «العربية» (`value="ar"`) من قائمة اللغة في الشريط العلوي.
* **النتيجة المتوقعة:** ترجمة النصوص للعربية مع تحديث وسم `<html>` إلى `lang="ar" dir="rtl"` وعكس محاذاة القوائم والبطاقات.
* **النتيجة الفعلية:** النصوص تتحول للعربية فعلاً، لكن `<html lang="en">` يبقى كما هو وسمة `dir` تظل فارغة (`""`)، فتظهر الواجهة العربية باتجاه إنجليزي (LTR).

### `BUG-WFR-02` — خطأ `NG04002` وشاشة بيضاء فارغة عند فتح `/login` أو أي مسار غير موجود
* **الخطورة:** عالية (High)
* **خطوات إعادة الإنتاج:**
  1. افتح مباشرةً `https://wfrley.com/login` أو `https://wfrley.com/nonexistent-qa-404`.
* **النتيجة المتوقعة:** صفحة 404 واضحة (أو توجيه من `/login` إلى `https://admin.wfrley.com/`).
* **النتيجة الفعلية:** يظهر في Console الخطأ التالي:  
  `ERROR Ke: NG04002: 'login'` / `ERROR Ke: NG04002: 'nonexistent-qa-404'`  
  ويُعاد التوجيه إلى `https://wfrley.com/` بمحتوى نصي فارغ تماماً (شاشة بيضاء).  
  *(ملاحظة: الضغط على زر `Login` نفسه في الـ Header يوجّه بنجاح إلى `https://admin.wfrley.com/?language=en`.)*

### `BUG-WFR-03` — فشل طلب `bootstrap-icons.js` في كل صفحة (`net::ERR_BLOCKED_BY_ORB`)
* **الخطورة:** متوسطة (Medium)
* **الدليل الملاحظ:** في كل من `/home` و `/pricing` و `/register` يتم طلب:  
  `https://cdn.jsdelivr.net/npm/bootstrap-icons/font/bootstrap-icons.js`  
  ويفشل بالمتصفح برمز `net::ERR_BLOCKED_BY_ORB` لأن حزمة `bootstrap-icons` لا توفر ملف JavaScript في هذا المسار.
* **الحل المقترح:** حذف وسم `<script>` الخاص بـ `bootstrap-icons.js` واستخدام ملف CSS فقط (`bootstrap-icons.min.css`).

### `BUG-WFR-04` — تعطل `/robots.txt` و `/sitemap.xml` وإرجاع HTML بدلاً منهما
* **الخطورة:** متوسطة (Medium)
* **الدليل الملاحظ:** عند طلب `https://wfrley.com/robots.txt` و `https://wfrley.com/sitemap.xml` يرجعان حالة `HTTP 200` بنفس محتوى `index.html` (`<!doctype html><html lang="en"...><title>Wfrley</title>`).
* **التوصية:** إضافة ملفي `robots.txt` و`sitemap.xml` في `assets`/المجلد الجذري أو استثناءهما من قواعد إعادة توجيه الـ SPA.

### `BUG-WFR-05` — قصور حاد في وسوم السيو (SEO) وتكرار وسم `<h1>`
* **الخطورة:** متوسطة (Medium)
* **الدليل الملاحظ:**
  * وجود **3 وسوم `<h1>`** في نفس الصفحة الرئيسية (`Grow your business& increase your sales`, `Next generation technology`, `Boost your sales now!`).
  * غياب `<meta name="description">`, `<link rel="canonical">`, `og:title`, `og:description`, `og:image`, `twitter:card`.
  * عنوان الصفحة `<title>` ثابت كـ `Wfrley` فقط عبر جميع المسارات (`/home`, `/pricing`, `/register`).

### `BUG-WFR-06` — بطء التحميل الأولي للرئيسية (`~43.4 ثانية`)
* **الخطورة:** متوسطة (Medium)
* **الدليل الملاحظ:** استغرق التحميل الكامل (`networkidle`) في بيئة الفحص حوالي `43,401 ms` بسبب حجم الصور غير المضغوطة والاعتماد على عدد كبير من طلبات الأصول عند الفتح الأول.

### `BUG-WFR-07` — غياب ترويسات الحماية الأساسية (Security Headers)
* **الخطورة:** متوسطة (Medium)
* **الدليل الملاحظ:** ترويسات الاستجابة من الخادم لا تحتوي على `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`.

### `BUG-WFR-08` — تداخل أزرار داخل روابط وغياب `alt` للصور
* **الخطورة:** منخفضة (Low)
* **الدليل الملاحظ:**
  * استخدام `<button>` داخل `<a>` في زر `Get started for free`: `<a routerlink="/register" href="/register"><button ...>`، وهو غير متوافق مع معايير HTML5 وسهولة الوصول.
  * وجود **11 صورة** بدون `alt` في `/home` (مثل `Frame 133713.png` و `Free.png` و `Distance.png`).

### `BUG-WFR-09` — ملاحظات نصية وأسماء ملفات
* **الخطورة:** منخفضة (Low)
* **الدليل الملاحظ:**
  * نقص مسافة قبل `&` في `Grow your business& increase your sales`.
  * كلمة `pricing` في القائمة الرئيسية بحرف صغير بينما بقية العناصر تبدأ بحرف كبير (`Home`, `Products`, `Technology`, `Login`).
  * خطأ إملائي في اسم ملف الصورة `White-lable app.png`.

---

## 3. حالات الاختبار اليدوية (Manual Test Cases)

| Test Case ID | الوحدة / الصفحة | سيناريو الاختبار | الخطوات | النتيجة المتوقعة | النتيجة الفعلية | الحالة |
|---|---|---|---|---|---|---|
| `TC-WFR-01` | الرئيسية | فتح الموقع الرئيسي | افتح `https://wfrley.com/` | التحويل إلى `/home` بحالة `200` وظهور الهيرو والأقسام | فتح `/home` (`200 OK`) وظهور المحتوى والصور كلها (`35/35`) بعد التمرير | **Pass** |
| `TC-WFR-02` | الأسعار (`/pricing`) | فتح صفحة الباقات والتحقق من العرض | افتح `/pricing` | ظهور باقات الاشتراك وخيارات Monthly / Yearly | ظهرت الباقات وخيار `Save 15% on yearly plan!` بدون أخطاء | **Pass** |
| `TC-WFR-03` | التسجيل (`/register`) | التحقق من حقول نموذج التسجيل | افتح `/register` بدون إدخال بيانات | الحقول المطلوبة (`required`) تمنع الإرسال وزر `submit` معطل حتى الإدخال | الحقول الأساسية عليها `required: true` (ما عدا الهاتف) وزر الإرسال `disabled: true` | **Pass** |
| `TC-WFR-04` | تسجيل الدخول | الضغط على زر `Login` في الهيدر | اضغط زر `Login` | الانتقال إلى صفحة/بوابة تسجيل الدخول | انتقل إلى `https://admin.wfrley.com/?language=en` | **Pass** |
| `TC-WFR-05` | تسجيل الدخول | فتح المسار `/login` مباشرةً | افتح `https://wfrley.com/login` | فتح صفحة دخول أو توجيه سليم | خطأ `NG04002` بالـ Console وشاشة بيضاء فارغة | **Fail** |
| `TC-WFR-06` | التدويل (i18n) | التحويل إلى اللغة العربية | اختر `العربية` من `<select>` اللغات | ترجمة النصوص + تحوّل `<html lang="ar" dir="rtl">` | النصوص ترجمت، لكن ظل `lang="en"` و `dir=""` (LTR) | **Fail** |
| `TC-WFR-07` | التجاوب (Responsive) | فحص الديسكتوب `1440×900` والموبايل `390×844` | افحص العرض والأفقي (`scrollWidth`) | عدم وجود overflow أفقي | `scrollWidth === innerWidth` في الوضعين (`1440` و `390`) | **Pass** |
| `TC-WFR-08` | الشبكة والأصول | فحص الأخطاء البرمجية وطلبات الشبكة | راقب Console و Network عبر `/home` و `/pricing` و `/register` | عدم وجود طلبات فاشلة أو أخطاء Console | فشل طلب `bootstrap-icons.js` بـ `ERR_BLOCKED_BY_ORB` في جميع الصفحات | **Fail** |
| `TC-WFR-09` | السيو والبنية | فحص `/robots.txt` و `/sitemap.xml` | افتح `/robots.txt` و `/sitemap.xml` | إرجاع ملف نصي للروبوتات و XML للخريطة | كلاهما يرجع HTML الخاص بالتطبيق بحالة `200` | **Fail** |
| `TC-WFR-10` | السيو والوسوم | فحص `meta description`, `OG`, `H1` | راجع `<head>` وعناوين `<h1>` | وسم `<h1>` واحد + وصف ميتا + وسوم OG | 3 وسوم `<h1>` + غياب `description`, `canonical`, `OG` | **Fail** |
| `TC-WFR-11` | معالجة الأخطاء | فتح رابط غير موجود | افتح `https://wfrley.com/nonexistent-qa-404` | صفحة 404 واضحة للمستخدم | خطأ `NG04002` وشاشة بيضاء فارغة | **Fail** |
| `TC-WFR-12` | الأمان | فحص ترويسات الأمان | راجع HTTP Response Headers | وجود `HSTS`, `CSP`, `X-Frame-Options`, `X-Content-Type-Options` | جميع الترويسات المذكورة غير موجودة | **Fail** |

---

## 4. حدود الفحص

* لم يتم إرسال نموذج إنشاء الحساب في `/register` لتجنب إنشاء بيانات وهمية على بيئة الإنتاج؛ اقتصر الفحص على التحقق من خصائص الحقول وحالة زر الإرسال.
* لم يتم اختبار لوحة الإدارة الخارجية `admin.wfrley.com` لعدم توفر بيانات دخول ولخروجها عن النطاق الرئيسي المطلوب.
