# تقرير الفحص اليدوي وحالات الاختبار — موقع Growth Wave

**تاريخ الفحص:** 10–11 ديسمبر 2026  
**المهندسة المسؤولة:** م/ شهد حسام (`ShahdHossam9`)  
**النطاق المستهدف:** https://growthwave-sa.com/home  
**بيئة الفحص:** Chrome Desktop (`1440×900`) + Mobile (`390×844`) + فحص الشبكة والسيو والترويسات

---

## النتيجة العامة

التنقل العام بين أقسام الموقع (`/home`, `/aboutus`, `/hr-consultations`, `/services`, `/Courses`, `/resources`, `/contact-us`, `/policies?tab=terms`, `/login`) يعمل بحالة `HTTP 200`، وزر التحويل للإنجليزية (`EN`) يبدّل المحتوى والاتجاه (`lang="en" dir="ltr"`) بشكل صحيح، كما أن التحقق من الحقول الفارغة في نموذج «تواصل معنا» يعمل، ولا يوجد تمرير أفقي على الموبايل أو الديسكتوب. **رغم ذلك ظهرت مشكلات تقنية مؤثرة:** خطأ JavaScript حقيقي في صفحة «من نحن» (`/aboutus`)، وتعطل تحميل صور الدورات القادمة من `dashboard.growthwave-sa.com` داخل صفحة `/Courses`، ووسم `viewport` غير قياسي يمنع التكبير، وإرجاع HTML بدل `robots.txt`/`sitemap.xml`، وغياب ترويسات الأمان مع كشف `X-Powered-By: ASP.NET`.

---

## 1. ملخص المشاكل المؤكدة (Bug Summary)

| ID | المشكلة | الفئة | الخطورة | الصفحة / المسار |
|---|---|---|---|---|
| `BUG-GW-01` | خطأ JavaScript في `/aboutus` (`Cannot read properties of undefined (reading 'nativeElement')`) | الواجهة البرمجية (JS) | **عالية (High)** | `/aboutus` |
| `BUG-GW-02` | فشل تحميل صور الدورات من `dashboard.growthwave-sa.com/pluginfile.php/...` داخل صفحة `/Courses` | الصور والتكامل | **عالية (High)** | `/Courses` |
| `BUG-GW-03` | دمج وسمي `charset` و `viewport` بشكل خاطئ ومنع التكبير (`user-scalable=no`) | معايير HTML وسهولة الوصول | **متوسطة (Medium)** | جميع الصفحات |
| `BUG-GW-04` | ملفا `/robots.txt` و `/sitemap.xml` يرجعان كود HTML بدل TXT/XML وغياب صفحة 404 | السيو والتوجيه | **متوسطة (Medium)** | `/robots.txt`, `/sitemap.xml`, `/*` |
| `BUG-GW-05` | غياب ترويسات الأمان الأساسية وكشف تقنية السيرفر `X-Powered-By: ASP.NET` | الأمان (Security) | **متوسطة (Medium)** | جميع المسارات |
| `BUG-GW-06` | غياب وسم `<h1>` في الرئيسية، ووسوم الميتا وOG غير موجودة، والعنوان ثابت `Growth Wave` | السيو (SEO) | **متوسطة (Medium)** | `/home` وجميع الصفحات |
| `BUG-GW-07` | 14 من 14 صورة في الرئيسية بدون `alt` واستخدام أسماء تجريبية `example.png` | سهولة الوصول والمحتوى | **متوسطة (Medium)** | `/home` |
| `BUG-GW-08` | روابط الـ Footer تستخدم `<a>` بدون `href`، وحقول `/contact-us` تفتقر لسمتي `name` و `required` في HTML | سهولة الوصول والمعايير | **منخفضة (Low)** | `/home`, `/contact-us` |

---

## 2. تفاصيل المشاكل المؤكدة (Detailed Bug Reports)

### `BUG-GW-01` — خطأ برمجي (Runtime TypeError) في صفحة «من نحن» (`/aboutus`)
* **الخطورة:** عالية (High)
* **الرابط:** https://growthwave-sa.com/aboutus
* **الدليل الملاحظ في Console:**
  ```text
  ERROR TypeError: Cannot read properties of undefined (reading 'nativeElement')
      at t.ngAfterViewInit (https://growthwave-sa.com/main-ON7MZVMD.js:19:11535)
  ```
* **السبب والأثر:** محاولة الوصول إلى `ViewChild` غير معرّف داخل `ngAfterViewInit` قبل توفر العنصر في الـ DOM (أو عند غيابه)، مما قد يعطّل تهيئة أنيميشن أو سلوك تفاعلي داخل الصفحة.

### `BUG-GW-02` — تعطل عرض صور الدورات القادمة من لوحة Moodle في `/Courses`
* **الخطورة:** عالية (High)
* **الرابط:** https://growthwave-sa.com/Courses
* **الدليل الملاحظ:**
  * عند فتح `/Courses` والتمرير حتى النهاية ظهرت صورتان مكسورتان (`brokenCount: 2`، `ERR_ABORTED` أثناء تحميل الصفحة):
    * `https://dashboard.growthwave-sa.com/pluginfile.php/546/course/overviewfiles/iStock-2160028956.jpg`
    * `https://dashboard.growthwave-sa.com/pluginfile.php/540/course/overviewfiles/iStock-1188037249.jpg`
  * عند طلب الرابطين مباشرةً رجعا `200 OK`، ما يشير لبطء استجابة خادم `dashboard.growthwave-sa.com` أو تعارض تحميل عبر الصفحة، فتظهر بطاقات الدورات بدون صور.

### `BUG-GW-03` — وسم `<meta>` مركب بشكل غير قياسي ويمنع التكبير (Zoom)
* **الخطورة:** متوسطة (Medium)
* **الدليل الملاحظ في `<head>`:**
  ```html
  <meta charset="utf-8" name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
  ```
* **المشكلة:**
  1. دمج `charset="utf-8"` مع `name="viewport"` في وسم واحد يخالف مواصفة HTML5.
  2. وضع `maximum-scale=1, user-scalable=no` يمنع المستخدمين من التكبير (Pinch-to-Zoom) على الموبايل، وهو ما يخالف معايير سهولة الوصول WCAG 1.4.4.

### `BUG-GW-04` — تعطل `/robots.txt` و `/sitemap.xml` وغياب صفحة 404
* **الخطورة:** متوسطة (Medium)
* **الدليل الملاحظ:**
  * فتح `/robots.txt` و `/sitemap.xml` يرجع كود HTML الخاص بالتطبيق بحالة `200` (`<title>Growth Wave</title>`).
  * فتح مسار غير موجود مثل `/nonexistent-qa-404` يعرض محتوى الصفحة الرئيسية نفسها بحالة `HTTP 200` بدلاً من صفحة خطأ 404.

### `BUG-GW-05` — كشف تقنية السيرفر وغياب ترويسات الحماية
* **الخطورة:** متوسطة (Medium)
* **الدليل الملاحظ:**
  * ترويسات الاستجابة تكشف صراحةً: `X-Powered-By: ASP.NET` (بالإضافة لكونها عبر Cloudflare).
  * غياب ترويسات الأمان: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`.

### `BUG-GW-06` — قصور السيو (SEO) وغياب `<h1>` والبيانات الوصفية
* **الخطورة:** متوسطة (Medium)
* **الدليل الملاحظ:**
  * لا يوجد أي وسم `<h1>` في الصفحة الرئيسية (`H1s: 0`).
  * `<title>` ثابت باسم `Growth Wave` عبر كل الصفحات (`/home`, `/aboutus`, `/services`, `/Courses`, `/resources`, `/contact-us`, `/policies`).
  * غياب `<meta name="description">`, `<link rel="canonical">`, ووسوم `og:*` و `twitter:*`.

### `BUG-GW-07` — غياب النص البديل (`alt`) لكل صور الرئيسية وأسماء صور تجريبية
* **الخطورة:** متوسطة (Medium)
* **الدليل الملاحظ:**
  * جميع الصور الـ **14** في `/home` خالية من سمة `alt`.
  * عدة صور ما زالت تحمل اسم ملف تجريبي (`assets/images/example.png`).

### `BUG-GW-08` — روابط Footer بدون `href` وحقول نموذج التواصل
* **الخطورة:** منخفضة (Low)
* **الدليل الملاحظ:**
  * روابط الـ Footer («الرئيسية»، «من نحن»، «الشروط والأحكام»، «سياسة الخصوصية»، «تواصل معنا») مكتوبة بوسوم `<a>` بدون `href` وتعتمد فقط على حدث النقر عبر JS، مما يمنع فتحها في تبويب جديد أو زحفها.
  * حقول `/contact-us` تخلو من سمتي `name` و `required` في HTML الأصلي (رغم أن التحقق عبر Angular Reactive Forms يعمل عند الإرسال).

---

## 3. حالات الاختبار اليدوية (Manual Test Cases)

| Test Case ID | الوحدة / الصفحة | سيناريو الاختبار | الخطوات | النتيجة المتوقعة | النتيجة الفعلية | الحالة |
|---|---|---|---|---|---|---|
| `TC-GW-01` | الرئيسية | فتح الموقع والتحقق من اللغة والاتجاه | افتح `https://growthwave-sa.com/home` | تحميل الصفحة (`200`) واتجاه `rtl` ولغة `ar` | فتح `200 OK`، `lang="ar" dir="rtl"`، وجميع صور الرئيسية الـ 14 محملة | **Pass** |
| `TC-GW-02` | التدويل (i18n) | التحويل للغة الإنجليزية بزر `EN` | اضغط `EN` في الشريط العلوي | ترجمة القوائم والمحتوى وتحوّل `lang="en" dir="ltr"` | تحولت اللغة بالكامل للإنجليزية مع `lang="en" dir="ltr"` | **Pass** |
| `TC-GW-03` | من نحن (`/aboutus`) | فتح صفحة من نحن وفحص Console | افتح `/aboutus` | فتح الصفحة بدون أخطاء JS | ظهرت الصفحة لكن ظهر خطأ `TypeError` (`nativeElement`) في Console | **Fail** |
| `TC-GW-04` | الدورات (`/Courses`) | فتح مجالات التدريب وفحص صور الدورات | افتح `/Courses` ومرّر لبطاقات الدورات | تحميل كل صور الدورات | فشل تحميل صورتين من `dashboard.growthwave-sa.com` (`brokenCount: 2`) | **Fail** |
| `TC-GW-05` | الاستشارات والخدمات | فتح `/hr-consultations` و `/services` و `/resources` | تنقل عبر صفحات الخدمات ومصادر المعرفة | فتح الصفحات بـ `200` وبدون أخطاء Console | فتحت جميعها بـ `200 OK` وبدون أخطاء Console أو صور مكسورة بعد الانتظار | **Pass** |
| `TC-GW-06` | تواصل معنا | التحقق من حقول الفورم الفارغة في `/contact-us` | افتح `/contact-us` واضغط «إرسال» بدون إدخال بيانات | ظهور رسائل تنبيه للحقول المطلوبة ومنع الإرسال | ظهرت الرسائل (`الاسم مطلوب.`، `البريد الإلكتروني مطلوب.`، `الرسالة مطلوبة.`) ولم يُرسل طلب | **Pass** |
| `TC-GW-07` | السياسات والدخول | الضغط على «الشروط والأحكام» و«تسجيل دخول» | اضغط الرابطين من الرئيسية | التوجه السليم لصفحات السياسات والدخول | انتقل إلى `/policies?tab=terms` و `/login` بنجاح | **Pass** |
| `TC-GW-08` | التجاوب (Responsive) | فحص الديسكتوب `1440×900` والموبايل `390×844` | قس `scrollWidth` في العرضين | عدم وجود overflow أفقي | `scrollWidth === innerWidth` (`1440` و `390`) | **Pass** |
| `TC-GW-09` | سهولة الوصول | فحص `<meta viewport>` و `alt` الصور وروابط Footer | راجع `<head>` وعناصر `<img>` و `<a>` | سمة viewport صالحة تسمح بالتكبير + `alt` للصور + `href` للروابط | يمنع التكبير (`user-scalable=no`) + 14 صورة بدون `alt` + Footer بدون `href` | **Fail** |
| `TC-GW-10` | السيو والبنية | فحص `robots.txt` و `sitemap.xml` و `H1` و `404` | افحص الروابط وعناوين `<head>` | ملفات robots/sitemap سليمة + `H1` واحد + صفحة 404 | robots/sitemap ترجع HTML + صفر `<h1>` + `/nonexistent` يفتح الرئيسية بـ `200` | **Fail** |
| `TC-GW-11` | الأمان | فحص ترويسات الاستجابة | راجع HTTP Headers | إخفاء معلومات السيرفر ووجود ترويسات الأمان | يكشف `X-Powered-By: ASP.NET` وتغيب ترويسات الأمان الأساسية | **Fail** |

---

## 4. حدود الفحص

* تم التحقق من validation نموذج «تواصل معنا» فقط عند ترك الحقول فارغة (مع حجب أي `POST` خارجي) دون إرسال بيانات فعلية لخادم الإنتاج.
* لم يتم اختبار تسجيل الدخول الفعلي في `/login` لعدم توفر حساب مستخدم فعال.
