# تقرير مشاكل تطبيق Flutter فقط (مرتبة بالأولوية) — مشروع `Serv5 Hub`

> [!NOTE]
> **نطاق هذا الملف:**
> - يركّز هذا الملف على **مشاكل تطبيق Flutter فقط** (Widgets، Lifecycle، UI/UX، Dark Mode، RTL، i18n، Routing/GoRouter، Cubit/State Management، Dio/WebView/Local Storage، إعدادات Android/iOS وFCM، البنية المعمارية Clean Architecture، الكود الميت، واختبارات Flutter).
> - تم **استبعاد** مشاكل ونواقص الباك إند وعقود الـ API السيرفرية (مثل Endpoints Postman غير الموجودة على السيرفر أو سياسات الباك إند المفتوحة).
> - تم إنشاء الملف داخل مجلد `projects` دون تعديل أي ملف داخل مستودع `serv5-hub-app` (`git status --short` فارغ تماماً).
> - **ملاحظة تحقق:** أداتا `flutter analyze` و`flutter test` لم تتمكنا من التشغيل لعدم توفر Flutter SDK في البيئة الحالية (وعدم وجود `.dart_tool/package_config.json`).

---

## ملخص جدول الأولويات (Flutter فقط)

| الأولوية | الوصف العام | عدد البنود |
| :--- | :--- | :---: |
| **P0 — حرج (Blockers)** | Crash فوري، ثغرة جلسة WebView، علقات التخزين/الشبكة في العميل، فقدان بيانات الحالة | **4** |
| **P1 — عالٍ (High)** | كسر Dark Mode، ثغرات GoRouter/ExtraCodec، سباقات Cubit، أخطاء Parsing/Timer، بيانات UI ثابتة، واختبارات متعارضة | **10** |
| **P2 — متوسط (Medium)** | مشاكل UX، تضارب لغة الإقلاع، دورة حياة `TextFormField`، RTL، تراجع أداء/تكرار، وWebView UI | **7** |
| **P3 — منخفض (Hygiene)** | ازدواجية `screenutil`، تكرار JSON، FCM غير مهيأ، إعدادات Android/iOS، مخالفات طبقات، و21 ملفاً ميتاً | **6** |

---

## P0 — حرج / Blockers

### 1. [Flutter UI / Crash] تعطل `showDatePicker` بـ `AssertionError` في شاشة طلب الإذن
- **المكان:** [permission_request_screen.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/permission_request_screen.dart#L42-L43)
- **المشكلة:** تمرير `firstDate: DateTime.now()` بدون `DateUtils.dateOnly(...)` يترك الساعات والدقائق والثواني داخل `firstDate`. عند اختيار تاريخ اليوم (تكون ساعته `00:00:00`) ثم فتح المنتقي مرة ثانية، يصبح `initialDate` قبل `firstDate` بالوقت مما يسبب Crash فوري (`AssertionError`).
- **الحل في Flutter:** استخدام `DateUtils.dateOnly(DateTime.now())` لكل من `firstDate` و`initialDate`.

### 2. [Flutter Security / WebView] بقاء جلسة `WebViewCookieManager` نشطة بعد تسجيل الخروج
- **المكان:**
  - [auth_cubit.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/manager/auth_cubit.dart#L142-L177) (`logout`)
  - [auth_session_manager.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/network/auth_session_manager.dart#L300-L336) (`clearSession`)
- **المشكلة:** لا `AuthCubit.logout` ولا `AuthSessionManager.clearSession` يمسحان كوكيز وتخزين `WebViewCookieManager` الخاصة بشاشة `LegacyWebsiteCubit`. على الأجهزة المشتركة يمكن للمستخدم التالي الدخول على حساب السابق عبر الـ WebView.

### 3. [Flutter Storage & Dio Client] تعليق انتهاء صلاحية التوكن محلياً + غياب Timeouts + Refresh مزدوج
- **المكان:**
  - [tocken_storage_service.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/network/tocken_storage_service.dart#L171-L195) و [#L216-L228](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/network/tocken_storage_service.dart#L216-L228)
  - [api_service.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/network/api_service.dart#L128-L148), [#L198-L210](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/network/api_service.dart#L198-L210), [#L288](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/network/api_service.dart#L288)
- **المشكلة:**
  1. `TokenStorageService.saveTokens` يحفظ `_accessExpiresAtKey` فقط إذا كان `accessExpiresAt != null && accessExpiresAt.trim().isNotEmpty`، ولا يمسح `_cachedAccessExpiresAt` / `_accessExpiresAtKey` القديم لو عاد `null`، فتبقى `isAccessTokenExpired()` ترجع `true` باستمرار.
  2. إذا فشل التجديد الاستباقي مؤقتاً (`outcome.isSuccess == false`) يمرر `ApiService` التوكن المنتهي (`resolveToken()`)، فيرتد `401` ويدخل `onError` في محاولة Refresh ثانية لنفس الطلب.
  3. تهيئة `Dio` و`_refreshDio` تخلو من `connectTimeout` و`receiveTimeout` و`sendTimeout`.

### 4. [Flutter State & Model] فقدان الصلاحيات في `AuthCubit.updateCachedPhone` وقصور `CurrentUserModel`
- **المكان:**
  - [auth_cubit.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/manager/auth_cubit.dart#L106-L126)
  - [current_user_model.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/data/models/current_user_model.dart#L35-L42), [#L81](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/data/models/current_user_model.dart#L81)
  - [auth_remote_data_source.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/data/datasource/auth_remote_data_source.dart#L107)
- **المشكلة:**
  1. `updateCachedPhone` يعيد بناء `CurrentUserModel` بدون نسخ `numericId` و`managedTeams` و`permissions` و`teamId` و`team`، فتُفقد الصلاحيات والفرق المخزنة بمجرد تحديث رقم الهاتف.
  2. `CurrentUserModel.fromJson` يفشل ويرتد للغلاف `json` إذا لم يوجد مفتاح `'user'` متداخل، ويرمي `'Authenticated user data is incomplete.'`، كما يفترض أن `permissions` دائماً `Map` ويتجاهل صيغة `List`.

---

## P1 — عالٍ (High)

### 1. [Flutter Dark Mode / Theme] فرض `ColorScheme.light(...)` داخل `showDatePicker`
- **المكان:**
  - [leave_request_screen.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/leave_request_screen.dart#L65)
  - [permission_request_screen.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/permission_request_screen.dart#L48)
- **المشكلة:** تحديد `ColorScheme.light(...)` يفرض ألوان الوضع الفاتح داخل منتقي التاريخ حتى عند تفعيل الثيم الداكن.

### 2. [Flutter Routing / GoRouter] مسارات بدون حماية وسقوط `Map` من `AppExtraCodec`
- **المكان:**
  - [app_routing.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/navigation/app_routing.dart#L133-L146)
  - [app_extra_codec.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/navigation/app_extra_codec.dart#L23-L32)
- **المشكلة:**
  - قائمة `protectedRoutes` في `AppRouter.evaluateRedirect` تنقصها حماية مساري `AppRoutes.attendanceDetails` و`AppRoutes.legacyWebsiteCheckIn`.
  - `AppExtraCodec._encode` يسقط أي كائن غير `num`/`bool`/`String` (يرجع `null`)، ما يضيّع الخرائط الممررة مثل `{'sessionExpired': true}` في `SessionCheckView` و`{'resetSuccess': true}` في `ResetPasswordView`.

### 3. [Flutter Cubit / State & Parsing] سباقات `TasksCubit` وأخطاء عدادات `TasksState` وكراش `TaskModel`
- **المكان:**
  - [tasks_cubit.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/manager/tasks_cubit.dart#L21), [#L115-L120](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/manager/tasks_cubit.dart#L115-L120)
  - [tasks_state.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/manager/tasks_state.dart#L34), [#L38-L48](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/manager/tasks_state.dart#L38-L48)
  - [task_model.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/data/models/task_model.dart#L33), [#L135](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/data/models/task_model.dart#L135)
- **المشكلة:**
  1. `TasksCubit.loadTasks`: الحارس `if (state.isLoading && state.tasks.isNotEmpty) return;` لا يمنع التداخل حين تكون القائمة فارغة ولا يوجد `requestId`؛ و`createTask` يستدعي `loadTasks()` بدون `await` وعند الفشل يسند `errorMessage` فيمسح الشاشة الفارغة برسالة `tasks.loadFailed`.
  2. `TasksState`: `openCount` يرجع `total` مباشرة حتى مع فلتر `completed`/`cancelled`، و`dueSoonCount` يعد المهام الـ `cancelled` ويفحص الصفحة الحالية فقط.
  3. `TaskModel.fromJson`: يرمي `FormatException` عند `due_at`/`due_date == null`، ولا يستدعي `.toLocal()`، ويتجاهل `assignees` كـ `List` و`team` كـ `Map`.

### 4. [Flutter Timer / UI / Parsing] انحراف مؤقت الحضور وبيانات ثابتة في واجهات الحضور
- **المكان:**
  - [attendance_details_cubit.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/manager/attendance_details_cubit.dart#L18-L23)
  - [attendance_today_widgets.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/widgets/attendance_today_widgets.dart#L72), [#L151](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/widgets/attendance_today_widgets.dart#L151)
  - [attendance_details_section.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/widgets/attendance_details_section.dart#L152)
  - [attendance_model.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/data/models/attendance_model.dart#L149), [#L174](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/data/models/attendance_model.dart#L174), [#L199](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/data/models/attendance_model.dart#L199)
- **المشكلة:**
  1. `AttendanceDetailsCubit` يحدّث مدة العمل بحساب فرق ساعة الجهاز (`_now().difference(state.checkInTime!)`) بدلاً من البناء على `initialState.workingDuration`.
  2. `AttendanceTodaySummary` يعرض تاريخاً ثابتاً `'home.date'.tr()` (`"Tuesday, 14 May 2024"`) وحالة ثابتة `'attendance.present'.tr()`، و`AttendanceDetailsSection` يتجاهل `attendanceStatusLabel` الممرر ويعرض `'attendance.present'.tr()` دائماً.
  3. `AttendanceModel`: `_boolValue` و`_integerValue` يرفضان القيم النصية (`'true'`/`'1'`)، و`_clockDateTime` يهمل `.toLocal()`.

### 5. [Flutter UI / State] فلاتر معطلة في الطلبات، مسح الصفحة عند أخطاء Pagination، وتثبيت `branchId = 1`
- **المكان:**
  - [requestfilters.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/widget/requestfilters.dart#L152-L169)
  - [requests_screen.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/requests_screen.dart#L50-L55)
  - [absences_state.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/manager/absences_state.dart#L6) و [absences_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/absences_view.dart)
- **المشكلة:**
  - `RequestFilters` يستقبل `requestTypes` و`onRequestTypeSelected` ولا يفعلهما في الواجهة.
  - `RequestsScreen` يستبدل الشاشة كلها بـ `CustomErrorWidget` لو `state.errorMessage != null` حتى مع وجود بيانات محملة في `state.page`.
  - `AbsencesState` يثبّت `branchId = 1` بدون أي أداة UI لاختيار الفرع في `AbsencesView`.

### 6. [Flutter Auth UI] تدفقات ناقصة في شاشات الدخول واستعادة كلمة المرور
- **المكان:**
  - [login_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/login_view.dart#L72) و [auth_remote_data_source.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/data/datasource/auth_remote_data_source.dart#L32-L45)
  - [forgot_password_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/forgot_password_view.dart#L44-L47)
  - [reset_password_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/reset_password_view.dart#L57-L65)
- **المشكلة:**
  - `LoginView` لا يحتوي على زر/رابط "Forgot password?" (فيظل مسار `AppRoutes.forgotPassword` معزولاً)، ولا يحتوي على عنصر UI للتحكم في `rememberMe` (مثبّت `true` في الواجهة وفي `signIn`).
  - `ForgotPasswordView` و`ResetPasswordView` لا يعرضان أخطاء `AuthFailure` عبر SnackBar، و`ResetPasswordView` يخلو من حقل إدخال OTP/Token.

### 7. [Flutter UI / Mock Views] أقسام وشاشات ببيانات ثابتة وهمية
- **المكان:**
  - [priorities_section.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/home/presentation/view/widgets/priorities_section.dart#L30-L41)
  - [notifications_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/notifications/presentation/view/notifications_view.dart) و [notification_store.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/notifications/presentation/manager/notification_store.dart)
- **المشكلة:** `PrioritiesSection` يعرض أرقاماً ثابتة (`"2 due today"`, `"1 pending review"`) ونصوصاً غير تفاعلية، بينما `NotificationsView` و`NotificationStore` يعتمدان على بيانات ثابتة من عام 2024 وحالة قراءة في الذاكرة فقط.

### 8. [Flutter Client Services / Parsing] تضارب معرف الجهاز محلياً وإهمال الأرقام في `ServerFailure`
- **المكان:**
  - [persistent_device_id_service.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/services/persistent_device_id_service.dart) مقابل [attendance_device_service.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/data/datasource/attendance_device_service.dart#L188-L198)
  - [failures.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/failure/failures.dart#L74-L88), [#L97-L102](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/failure/failures.dart#L97-L102) و [home_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/home/presentation/view/home_view.dart#L230)
- **المشكلة:**
  - `PersistentDeviceIdService` يولّد UUID عشوائياً عند تسجيل الدخول، بينما `AttendanceDeviceService._readPlatformDeviceId` يقرأ `_androidId.getId()` / `identifierForVendor` عند الحضور والانصراف، ولا يتم استدعاء `ApisEndpoints.bindDevice`.
  - `ServerFailure.fromDioException` يتجاهل القيم الرقمية (`int`/`num`) في `error['details']` (فيضيع `remaining_seconds` الذي تحتاجه `HomeView`) ويستبدل `extractedMessage` بقيمة تقنية من `details`.

### 9. [Flutter Role Gating] قصر الوصول على `super_admin` وحجب `admin` و`hr` في العميل
- **المكان:**
  - [app_routing.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/navigation/app_routing.dart#L152-L161)
  - [absences_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/absences_view.dart#L35-L36)
  - [attendance_overview_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/attendance_overview_view.dart#L45-L46)
  - [history_absences_entry.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/widgets/history_absences_entry.dart#L12)
  - [attendance_overview_entry.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/widgets/attendance_overview_entry.dart#L17)
- **المشكلة:** جميع شاشات وفحوصات المسارات هذه تقبل `role == 'super_admin'` فقط وتمنع أصحاب أدوار `'admin'` و`'hr'`.

### 10. [Flutter Tests] اختبارات معطوبة أو تثبّت أخطاء قائمة
- **المكان:**
  - [widget_test.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/test/widget_test.dart#L127-L133), [#L157](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/test/widget_test.dart#L157), [#L164](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/test/widget_test.dart#L164), [#L279-L285](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/test/widget_test.dart#L279-L285)
  - [check_in_remote_data_source.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/data/datasource/check_in_remote_data_source.dart#L31-L36)
  - [login_api_integration_test.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/test/features/auth/data/login_api_integration_test.dart#L149-L159)
  - [absences_route_access_test.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/test/core/navigation/absences_route_access_test.dart) و [history_absences_entry_test.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/test/features/attendance/presentation/history_absences_entry_test.dart)
- **المشكلة:**
  - `widget_test.dart` يتوقع `'Forgot password?'` المحذوف، ويفتح `/home` بدون جلسة (فيحجبه `evaluateRedirect`)، ولا يسجل `ensureTasksDependencies()`، ويتوقع `wifi_ssid`/`wifi_bssid` عند الانصراف بينما `CheckInRemoteDataSourceImpl.checkOut` يمرر `includeWifi: false`.
  - الاختبارات الأخرى تثبّت بالخطأ `'remember_me': true` عند `rememberMe: false` وحصر الوصول الإداري في `'super_admin'`.

---

## P2 — متوسط (Medium)

### 1. [Flutter Auth UI / UX] تجمّد نص زر الإظهار وتضارب ألوان الحقول
- **المكان:** [login_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/login_view.dart#L170), [#L212](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/login_view.dart#L212), [#L219](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/login_view.dart#L219) و [auth_form_field.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/widgets/auth_form_field.dart#L25-L83)
- **المشكلة:** زر التبديل يعرض `'login.show'.tr()` دائماً (بينما مفتاح `'login.hide'` مهمل)، وحقل الإيميل يستخدم `textSecondary` مقارنة بـ hint كلمة المرور `textPrimary` بدلاً من إعادة استخدام `AuthTextField`.

### 2. [Flutter i18n / Splash & Guest] نصوص إنجليزية ثابتة، تجاهل وضع الضيف، وتعارض اللغة الافتراضية
- **المكان:**
  - [splash_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/splash_view.dart#L40), [#L51](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/splash_view.dart#L51)
  - [session_check_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/session_check_view.dart#L37-L42), [#L60](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/session_check_view.dart#L60), [#L69](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/session_check_view.dart#L69), [#L79](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/session_check_view.dart#L79)
  - [main.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/main.dart#L55) و [api_service.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/network/api_service.dart#L229-L231)
- **المشكلة:** نصوص hardcoded بالإنجليزية (`'Workforce, in one place.'`, `'Employee app · Version 1.0.0'`, `'Checking your session'`)، وتجاهل `AuthSessionManager.isGuestSession` في `SessionCheckView`، وتعارض `startLocale: const Locale('en')` في `main.dart` مع افتراضي `'ar'` في `ApiService` عند أول تشغيل.

### 3. [Flutter Widget Lifecycle & Profile UX] عدم تحديث `initialValue` وأخطاء توجيه وRTL وحفظ محلي
- **المكان:**
  - [personal_information_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/profile/presentation/view/personal_information_view.dart#L55-L62)
  - [profile_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/profile/presentation/view/profile_view.dart#L129-L130), [#L138-L139](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/profile/presentation/view/profile_view.dart#L138-L139), [#L248](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/profile/presentation/view/profile_view.dart#L248), [#L278-L280](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/profile/presentation/view/profile_view.dart#L278-L280), [#L325](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/profile/presentation/view/profile_view.dart#L325)
  - [settings_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/profile/presentation/view/settings_view.dart#L45-L50), [#L98](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/profile/presentation/view/settings_view.dart#L98)
- **المشكلة:**
  - `PersonalInformationView`: `TextFormField(initialValue: value)` بدون `key` أو controller فلا يتحدث بعد جلب البيانات من `'-'`، وتفتقد الهاتف والشركة والفرع.
  - `ProfileView`: `'profile.notificationPreferences'` يفتح `AppRoutes.notifications`، و`'profile.aboutApp'` يفتح `AppRoutes.settings`؛ عند `user == null` يعرض Placeholder وهمي للرياض؛ وأيقونة `Icons.chevron_right_rounded` لا تنعكس في RTL.
  - `SettingsView`: تفضيلات الإشعارات في `_preferences` بالذاكرة فقط وتضيع عند الخروج، ورقم النسخة `'1.0.0 (1)'` مكتوب يدوياً.

### 4. [Flutter Performance, Navigation & RTL] مشاكل شاشة `AttendanceOverview`
- **المكان:**
  - [attendance_overview_cubit.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/manager/attendance_overview_cubit.dart#L205-L298)
  - [attendance_overview_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/attendance_overview_view.dart#L47), [#L436](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/attendance_overview_view.dart#L436), [#L450](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/attendance_overview_view.dart#L450)
  - [attendance_overview_record_card.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/widgets/attendance_overview_record_card.dart#L134), [#L187](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/widgets/attendance_overview_record_card.dart#L187)
- **المشكلة:** `_loadEmployeeOptions` يحمل جميع الصفحات تسلسلياً بـ `while (true)`، واستخدام `context.go('/home')` نصياً وأيقونات `chevron_left_rounded`/`chevron_right_rounded` غير متوافقة مع RTL، و`DateTime.tryParse` بدون `.toLocal()`، ومفاتيح الحالة تفتقد قيماً مثل `'weekend'`.

### 5. [Flutter Tasks UI / UX] تفاصيل المهام، البطاقات، وشيت الإنشاء
- **المكان:**
  - [task_details_cubit.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/manager/task_details_cubit.dart#L60-L63)
  - [task_details_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/view/task_details_view.dart#L45-L51), [#L303-L305](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/view/task_details_view.dart#L303-L305)
  - [task_card.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/view/widgets/task_card.dart#L56)
  - [task_create_sheet.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/view/widgets/task_create_sheet.dart#L44), [#L258-L259](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/view/widgets/task_create_sheet.dart#L258-L259)
  - [tasks_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/view/tasks_view.dart#L347-L364)
- **المشكلة:** `advanceStatus` قد يرجع `state.task` القديم إذا فشل `loadTask`، و`TaskDetailsView` يعرض `'tasks.actionFailed'.tr()` حتى عند فشل التحميل الأولي ويعرض صف الفريق فارغاً، و`TaskCard` يترك `' · '` معلقة ولا يظهر `isOverdue`، و`TaskCreateSheet` يثبّت الساعة `16:00` مع تكرار SnackBar الخطأ مع `TasksView`، و`_TaskSearchField` بدون `controller` أو زر مسح.

### 6. [Flutter Shared Widgets & Home/Requests UI] أخطاء متفرقة في الويدجت والواجهة
- **المكان:**
  - [custom_error_widget.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/feedback/custom_error_widget.dart#L40), [#L45](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/feedback/custom_error_widget.dart#L45) (`getIt<TokenStorageService>()` غير محمي وزر Sign-in فارغ `onPressed: () {}`)
  - [failures.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/failure/failures.dart#L53), [#L156](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/failure/failures.dart#L156) (`'No Internet Connection'` غير مترجمة وعرض `exception.message` الخام)
  - [home_cubit.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/home/presentation/manager/home_cubit.dart#L10-L14) (`greetingPeriod` يُحسب مرة واحدة فقط)
  - [home_header.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/home/presentation/view/widgets/home_header.dart#L74-L76) (`userName![0]` بدون `.trim()`)
  - [home_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/home/presentation/view/home_view.dart#L140-L141), [#L149-L150](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/home/presentation/view/home_view.dart#L149-L150) (تباعد مزدوج `12.h` + `16.h` وتعليق `checkInDistanceMeters`)
  - [attendance_today_widgets.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/presentation/view/widgets/attendance_today_widgets.dart#L207-L215) (غياب `Divider` قبل `workInProgress`)
  - [requestslist.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/widget/requestslist.dart#L283-L291) (نقص حالة `'rejected'` في `_defaultStatusColor`)

### 7. [Flutter WebView State & UI] طمس حالة الخطأ وشريط تقدم عالق عند 100%
- **المكان:**
  - [legacy_website_cubit.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/legacy_website/presentation/manager/legacy_website_cubit.dart#L52)
  - [legacy_website_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/legacy_website/presentation/view/legacy_website_view.dart#L46-L66)
- **المشكلة:** `onPageFinished` -> `_syncPageState()` يطمس حالة `LegacyWebsiteStatus.failure` إلى `loaded`، و`LinearProgressIndicator` يبقى ظاهراً عند `progress == 100`.

---

## P3 — منخفض / حزم Flutter، المنصات، البنية والتنظيف (Low)

### 1. [Flutter Packages] ازدواجية `flutter_screenutil` و`flutter_screenutil_plus`
- **المكان:** [app.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/app.dart) و [pubspec.yaml](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/pubspec.yaml)
- **التفصيل:** تهيئة `ScreenUtilPlusInit` و`su.ScreenUtilInit` معاً في `app.dart`. هناك **66 ملفاً** تستخدم `flutter_screenutil_plus` مقابل **17 ملفاً** لا تزال على `flutter_screenutil` القديمة:
  - [custom_snack_bar.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/feedback/custom_snack_bar.dart)
  - شاشات وودجتس `auth`: [forgot_password_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/forgot_password_view.dart)، [login_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/login_view.dart)، [reset_password_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/reset_password_view.dart)، [session_check_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/session_check_view.dart)، [splash_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/splash_view.dart)، [auth_back_bar.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/widgets/auth_back_bar.dart)، [auth_brand.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/widgets/auth_brand.dart)، [auth_button.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/widgets/auth_button.dart)، [auth_form_field.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/widgets/auth_form_field.dart)، [auth_notice.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/widgets/auth_notice.dart)، [auth_progress_indicator.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/widgets/auth_progress_indicator.dart)، [reset_steps.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/auth/presentation/view/widgets/reset_steps.dart)
  - شاشات وودجتس `requests`: [requests_screen.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/requests_screen.dart)، [requestfilters.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/widget/requestfilters.dart)، [requestsheader.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/widget/requestsheader.dart)، [requestslist.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/widget/requestslist.dart)

### 2. [Flutter i18n JSON] تكرار مفتاح `'urgent'` في ملفي الترجمة
- **المكان:** [en.json](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/assets/translations/en.json#L193), [#L197](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/assets/translations/en.json#L197) و [ar.json](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/assets/translations/ar.json#L193), [#L197](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/assets/translations/ar.json#L193) داخل `tasks.priority`.

### 3. [Flutter Push Notifications / FCM] خدمة إشعارات غير مفعلة وتضارب أيقونات
- **المكان:** [notification_service.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/services/notification_service.dart#L30), [#L90](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/services/notification_service.dart#L90) و [AndroidManifest.xml](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/android/app/src/main/AndroidManifest.xml#L10)
- **المشكلة:** `NotificationService.init()` لا يُستدعى أبداً، وملفات `google-services.json` و`GoogleServiceInfo.plist` غير موجودة، مع تضارب `@mipmap/launcher_icon` (سطر 90) و`@mipmap/ic_launcher` (سطر 30 والـ Manifest).

### 4. [Flutter Platform Config — Android & iOS] إعدادات البناء والصلاحيات
- **Android:** في [build.gradle.kts](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/android/app/build.gradle.kts#L20), [#L37](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/android/app/build.gradle.kts#L37) معرف التطبيق ما زال `com.example.serv5_hub` وتوقيع الـ release يستخدم `debug`.
- **iOS:** في [Info.plist](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/ios/Runner/Info.plist) الاتجاهات الأفقية مسموحة عند الإقلاع قبل تهيئة `ScreenOrientationService` في Dart، وقراءة `wifi_ssid`/`wifi_bssid` على iOS تحتاج إعداد الصلاحيات/entitlements وإلا تعود `null`.

### 5. [Flutter Architecture, DI, Naming & Theme] مخالفات وتضليل دلالي
- [tasks_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/presentation/view/tasks_view.dart#L207-L221) يستورد `CurrentUserModel` مباشرة في طبقة الـ UI ويفحص `cachedUserJson` متزامناً.
- `LocalizationCubit` ([localization_cubit.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/utils/change_lang/localization_cubit.dart)) غير مسجل في [service_locator.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/di/service_locator.dart).
- فوضى تسمية في `requests`: مجلد `widget/` بدل `widgets/`، واستيراد `requestsheader.dart` و`requests_header.dart` معاً في [requests_screen.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/requests_screen.dart#L15)، وتعليقات ميتة في [requestfilters.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/requests/presentation/view/widget/requestfilters.dart#L1-L124)، ودالة ميتة `_showPictureMessage` في [profile_view.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/profile/presentation/view/profile_view.dart#L31).
- [app_colors.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/theming/app_colors.dart#L36-L37): في الوضع الفاتح `error = warning` و`success = textSecondary`.
- [AGENTS.md](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/AGENTS.md): مراجع قديمة لملفات غير موجودة (`.github/copilot-instructions.md` و`.agents/`) ووصف متقادم لـ `AppRouter.evaluateRedirect`.

### 6. [Flutter Dead Code] 21 ملفاً غير مرجعي في `lib/` + UseCase غير مستخدم
- `ReassignAbsentTasksUseCase` مسجل في [service_locator.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/di/service_locator.dart#L341-L345) لكنه غير مستدعى من أي Cubit أو شاشة.
- الملفات غير المرجعية داخل `lib/`:
  1. [tasks_local_data_source.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/tasks/data/datasource/tasks_local_data_source.dart)
  2. [attendance_summary_model.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/features/attendance/data/models/attendance_summary_model.dart)
  3. [assets_constant.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/assets/assets_constant.dart)
  4. [network_info.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/network/network_info.dart)
  5. [notification_service.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/services/notification_service.dart)
  6. [whatsapp_service.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/services/whatsapp_service.dart)
  7. [top_down_theme_clipper.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/theming/top_down_theme_clipper.dart)
  8. [use_case_with_param.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/use_case/use_case_with_param.dart)
  9. [app_text_form_field.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/app_text_form_field.dart)
  10. [learning_app_bar.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/learning_app_bar.dart)
  11. [auth_animated_widget.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/animation/auth_animated_widget.dart)
  12. [bounce_widget.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/animation/bounce_widget.dart)
  13. [grid_view_animation.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/animation/grid_view_animation.dart)
  14. [list_view_animation.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/animation/list_view_animation.dart)
  15. [custom_bottom_button.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/buttons/custom_bottom_button.dart)
  16. [custom_icon_button.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/buttons/custom_icon_button.dart)
  17. [custom_error_dialog.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/feedback/custom_error_dialog.dart)
  18. [login_required_dialog.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/feedback/login_required_dialog.dart)
  19. [custom_cached_image.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/images/custom_cached_image.dart)
  20. [custom_loading_overlay.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/widgets/loading/custom_loading_overlay.dart)
  21. [app_constants.dart](https://github.com/ShahdHossam9/serv5-hub-app/blob/main/lib/core/utils/constants/app_constants.dart)
