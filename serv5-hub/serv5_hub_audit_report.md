# تقرير الفحص الشامل وترتيب الأولويات — مشروع `Serv5 Hub`

> [!NOTE]
> **نطاق الفحص وحالة المستودع:**
> - تم إعداد هذا التقرير بدون تعديل أي ملف داخل المستودع (`git status --short` فارغ تماماً).
> - جميع الملاحظات مبنية على الفحص اليدوي الكامل لملفات المشروع ومقارنتها بعقود الـ API في `docs/Serv5_Hub_Complete_API.postman_collection.json` و `docs/new_api.md` و `docs/MOBILE_API_DOCUMENTATION.md` و `docs/app_collection.json`، بالإضافة لفحوصات ثابتة لملفات الترجمة والمراجع غير المستخدمة.
> - **قيود التحقق:** أداتا `flutter analyze` و`flutter test` لم تتمكنا من التنفيذ لعدم توفر Flutter SDK في البيئة الحالية (وعدم وجود `.dart_tool/package_config.json`).

---

## ملخص جدول الأولويات

| الأولوية | الوصف العام | المجالات المغطاة | عدد البنود الرئيسية |
| :--- | :--- | :--- | :---: |
| **P0 — حرج (Critical / Blockers)** | أعطال Crash، ثغرات جلسة/أمان، حلقات تجديد التوكن، تعطّل صلاحيات، تعارض عقد المصادقة وربط الجهاز | Backend/API، Auth/Security، Logic، UI Crash | **7** |
| **P1 — عالٍ (High)** | وظائف معطّلة أو مزيّفة، تعارض عقد الباك إند، أخطاء parsing/حسابات، تدمير حالة الشاشات، كسر Dark Mode، وتعارض الاختبارات | Backend/API، Logic/State، UI/Dark Mode، Tests | **11** |
| **P2 — متوسط (Medium)** | مشاكل UX، ترجمة ناقصة وتعارض لغة البداية، أخطاء RTL، سباقات أو حالات طرفية في الـ State، وتحذيرات WebView | UI/UX، i18n/RTL، State Edge Cases | **7** |
| **P3 — منخفض / تنظيف وبنية (Low / Hygiene)** | تكرار مفاتيح JSON، ازدواجية `screenutil`، تهيئة FCM، إعدادات Android/iOS، مخالفة طبقات، وملفات وEndpoints ميتة | Config/Platform، Architecture، Dead Code | **6** |

---

## P0 — حرج / Blockers (أولوية قصوى)

### 1. [Crash / UI] تعطل `DatePicker` بـ `AssertionError` في شاشة طلب الإذن
- **المكان:** `lib/features/requests/presentation/view/permission_request_screen.dart#L42-L43`
- **المشكلة:** تمرير `firstDate: DateTime.now()` بدون `DateUtils.dateOnly(...)` يجعل `firstDate` يحتوي على الساعات والدقائق والثواني، بينما التاريخ المختار من الـ picker تكون ساعته `00:00:00`. عند فتح الـ `showDatePicker` مرة ثانية بعد اختيار تاريخ اليوم يقع `initialDate` قبل `firstDate` بالوقت مما يسبب Crash فوري (`AssertionError`).
- **التصحيح المطلوب:** استخدام `DateUtils.dateOnly(DateTime.now())` لـ `firstDate` و`initialDate`.

### 2. [Auth / Networking] حلقة تجديد توكن عالقة + غياب Timeouts في `Dio`
- **المكان:**
  - `lib/core/network/tocken_storage_service.dart#L171-L195` و `lib/core/network/tocken_storage_service.dart#L216-L228`
  - `lib/core/network/api_service.dart#L128-L148` و `lib/core/network/api_service.dart#L198-L210` و `lib/core/network/api_service.dart#L288`
- **المشكلة:**
  1. `TokenStorageService.saveTokens` يكتب `_accessExpiresAtKey` فقط إذا كان `accessExpiresAt != null && accessExpiresAt.trim().isNotEmpty`، ولا يمسح القيمة القديمة (`_cachedAccessExpiresAt` / `_accessExpiresAtKey`) لو وصل Refresh بدون حقل انتهاء الصلاحية. النتيجة أن `isAccessTokenExpired()` تظل `true` للأبد فتعيد محاولة التجديد قبل كل طلب.
  2. إذا فشل التجديد الاستباقي بشكل مؤقت (`outcome.isSuccess == false`) يرسل `ApiService` التوكن المنتهي (`resolveToken()`)، فيرجع السيرفر `401` ويدخل `onError` في محاولة Refresh ثانية لنفس الطلب.
  3. تهيئة `Dio` و`_refreshDio` تخلو من `connectTimeout` و`receiveTimeout` و`sendTimeout`، ما قد يترك الطلبات معلّقة عند بطء أو انقطاع الشبكة.

### 3. [Security / Session Leak] بقاء جلسة `WebView` نشطة بعد تسجيل الخروج
- **المكان:**
  - `lib/features/auth/presentation/manager/auth_cubit.dart#L142-L177` (`logout`)
  - `lib/core/network/auth_session_manager.dart#L300-L336` (`clearSession`)
- **المشكلة:** لا `AuthCubit.logout` ولا `AuthSessionManager.clearSession` يقومان بمسح كوكيز وتخزين `WebViewCookieManager` الخاصة بـ `LegacyWebsiteCubit`. على جهاز مشترك يمكن للمستخدم التالي فتح موقع الشركة القديم بحساب المستخدم السابق.

### 4. [Backend Contract / Device Binding] تعارض `device_id` بين الدخول والحضور وإهمال `bind-device`
- **المكان:**
  - `lib/core/services/persistent_device_id_service.dart` (`StorageKeys.loginDeviceId`)
  - `lib/features/attendance/data/datasource/attendance_device_service.dart#L188-L198` (`_readPlatformDeviceId`)
  - `lib/core/network/api_end_points.dart` (`ApisEndpoints.bindDevice`)
- **المشكلة:**
  - تسجيل الدخول يرسل UUID عشوائي مخزّن محلياً (`PersistentDeviceIdService`).
  - تسجيل الحضور والانصراف (`checkIn` / `checkOut`) يرسلان معرف الجهاز الفعلي (`_androidId.getId()` على أندرويد أو `identifierForVendor` على iOS).
  - ثابت `ApisEndpoints.bindDevice` (`attendance/bind-device`) غير مستدعى في أي مكان في التطبيق.
  - إذا فرض الباك إند تطابق الجهاز المربوط بين Auth وAttendance ستُرفض عمليات الحضور أو تتطلب ربطاً يدوياً.

### 5. [Logic / Authorization] حجب `'admin'` و `'hr'` عن شاشات الغياب والملخص
- **المكان:**
  - `lib/core/navigation/app_routing.dart#L152-L161`
  - `lib/features/attendance/presentation/view/absences_view.dart#L35-L36`
  - `lib/features/attendance/presentation/view/attendance_overview_view.dart#L45-L46`
  - `lib/features/attendance/presentation/view/widgets/history_absences_entry.dart#L12`
  - `lib/features/attendance/presentation/view/widgets/attendance_overview_entry.dart#L17`
- **المشكلة:** جميع نقاط الفحص تشترط `role == 'super_admin'` حصراً للوصول إلى `absences` و`attendanceOverview`، مما يمنع أصحاب الأدوار `'admin'` و`'hr'` رغم أن التوثيق في `docs/Serv5_Hub_Complete_API.postman_collection.json#L5` (`admin | employee`) و `docs/new_api.md#L423` (`admin`, `hr`, `super_admin`) يعرّفهم كأدوار إدارية.

### 6. [Backend Contract / Auth Parsing] فشل قراءة `/auth/me` المسطح وفقدان الصلاحيات عند تحديث الهاتف
- **المكان:**
  - `lib/features/auth/data/models/current_user_model.dart#L35-L42` و `lib/features/auth/data/models/current_user_model.dart#L81`
  - `lib/features/auth/data/datasource/auth_remote_data_source.dart#L70-L87` و `lib/features/auth/data/datasource/auth_remote_data_source.dart#L107`
  - `lib/features/auth/presentation/manager/auth_cubit.dart#L106-L126`
- **المشكلة:**
  1. في `CurrentUserModel.fromJson` عند استلام رد `/auth/me` ببيانات المستخدم مباشرة داخل `data` بدون مفتاح `'user'` متداخل، يعود الشرط إلى الغلاف الخارجي `json` فيفشل `_looksLikeUser(json)` ويرمي استثناء `'Authenticated user data is incomplete.'`.
  2. حقل `permissions` يفترض أنه `Map` (`_map(user['permissions'])`) ويتجاهل صيغة الـ `List`.
  3. في `AuthCubit.updateCachedPhone` يتم إعادة بناء `CurrentUserModel` بدون نسخ `numericId` و`managedTeams` و`permissions` و`teamId` و`team`، فتضيع الصلاحيات والفرق المخزنة مؤقتاً بمجرد تحديث الهاتف.

### 7. [Auth Flow / Mocked Endpoints] نسيان وإعادة تعيين كلمة المرور وهمية ومعزولة عن UI
- **المكان:**
  - `lib/features/auth/data/datasource/auth_local_data_source.dart#L10-L23`
  - `lib/features/auth/data/repo/auth_repo_impl.dart#L68-L81`
  - `lib/features/auth/presentation/view/login_view.dart`
  - `lib/features/auth/presentation/view/forgot_password_view.dart#L44-L47`
  - `lib/features/auth/presentation/view/reset_password_view.dart#L57-L65`
- **المشكلة:**
  1. `requestPasswordReset` و`resetPassword` ينفذان `Future.delayed(500ms/600ms)` في `AuthLocalDataSource` بدلاً من استدعاء `POST /auth/forgot-password` و`POST /auth/reset-password` (`docs/Serv5_Hub_Complete_API.postman_collection.json#L448-L515`).
  2. لا يوجد زر أو رابط "Forgot password?" في `LoginView`، مما يجعل مسار `AppRoutes.forgotPassword` معزولاً.
  3. `ResetPasswordView` لا يحتوي على حقل إدخال Token/OTP، وكلا الشاشتين لا تعرضان رسالة خطأ `AuthFailure` في الـ UI.

---

## P1 — عالٍ (High)

### 1. [Backend / Auth API] تثبيت `remember_me: true` ونقص `refresh_token` في `logout`
- **المكان:**
  - `lib/features/auth/data/datasource/auth_remote_data_source.dart#L32-L45` و `lib/features/auth/data/datasource/auth_remote_data_source.dart#L119-L126`
  - `lib/features/auth/presentation/view/login_view.dart#L72`
- **المشكلة:**
  - دالة `signIn` تتجاهل قيمة `required bool rememberMe` الممررة وترسل `'remember_me': true` بشكل ثابت (وكذلك `LoginView` يمرر `rememberMe: true` بدون عنصر UI للاختيار).
  - دالة `logout` ترسل طلباً إلى `ApisEndpoints.logout` بدون إرسال body `{'refresh_token': ...}` المطلوب لإلغاء الـ refresh token على السيرفر (`docs/Serv5_Hub_Complete_API.postman_collection.json#L557`).

### 2. [Backend / Error Handling] ضياع `remaining_seconds` واستبدال رسالة الخطأ المفهومة في `ServerFailure`
- **المكان:** `lib/core/failure/failures.dart#L74-L88` و `lib/core/failure/failures.dart#L97-L102`، ومستهلكها في `lib/features/home/presentation/view/home_view.dart#L230`
- **المشكلة:**
  - `ServerFailure.fromDioException` يتخطى القيم من نوع `int`/`num` عند معالجة `error['details']`، مما يسقط حقل `remaining_seconds` الذي تحتاجه `HomeView` لإظهار المدة المتبقية قبل الانصراف المبكر.
  - عند وجود `details` نصية (مثل `'minimum_work_duration_not_completed'`) يستبدل الكود رسالة الخطأ الأساسية المقروءة بتلك السلسلة التقنية.

### 3. [Backend Contract / Check-Out] حذف `wifi_ssid` و`wifi_bssid` من طلب الانصراف
- **المكان:** `lib/features/attendance/data/datasource/check_in_remote_data_source.dart#L31-L36`
- **المشكلة:** `checkOut` يستدعي `toCheckOutJson()` (`includeWifi: false`) فيحذف `wifi_ssid` و`wifi_bssid` من الـ body، بخلاف عقد Postman v2 (`docs/Serv5_Hub_Complete_API.postman_collection.json#L812`) وبخلاف ما يتوقعه اختبار `test/widget_test.dart#L279-L285`.

### 4. [Routing & Codec] مسارات غير محمية وسقوط البيانات الممررة في `extra`
- **المكان:**
  - `lib/core/navigation/app_routing.dart#L133-L146`
  - `lib/core/navigation/app_extra_codec.dart#L23-L32`
- **المشكلة:**
  - قائمة `protectedRoutes` في `AppRouter.evaluateRedirect` تفتقد مساري `AppRoutes.attendanceDetails` و`AppRoutes.legacyWebsiteCheckIn`.
  - `AppExtraCodec._encode` يرجع `null` لأي كائن ليس `num` أو `bool` أو `String`، وبالتالي تضيع الخرائط الممررة مثل `{'sessionExpired': true}` في `SessionCheckView` و`{'resetSuccess': true}` في `ResetPasswordView`.

### 5. [Tasks Logic & Parsing] سباقات جلب، أخطاء عداد المهام، وكراش تواريخ فارغة
- **المكان:**
  - `lib/features/tasks/presentation/manager/tasks_cubit.dart#L21` و `lib/features/tasks/presentation/manager/tasks_cubit.dart#L115-L120`
  - `lib/features/tasks/presentation/manager/tasks_state.dart#L34` و `lib/features/tasks/presentation/manager/tasks_state.dart#L38-L48`
  - `lib/features/tasks/data/models/task_model.dart#L33` و `lib/features/tasks/data/models/task_model.dart#L135`
- **المشكلة:**
  1. في `TasksCubit`: الحارس `if (state.isLoading && state.tasks.isNotEmpty) return;` لا يمنع التداخل عندما تكون القائمة فارغة ولا يوجد `requestId` لإلغاء/تجاهل الردود الأقدم؛ وفي `createTask` يتم استدعاء `loadTasks()` بدون `await` وعند الفشل تُسند `errorMessage` فتُمسح الشاشة الفارغة برسالة `tasks.loadFailed`.
  2. في `TasksState`: `openCount` يرجع `total` مباشرة (حتى عند تصفية المهام الـ `completed` أو `cancelled`)، و`dueSoonCount` يعد المهام الـ `cancelled` ويفحص الصفحة المحملة حالياً فقط.
  3. في `TaskModel`: يرمي `FormatException` إذا جاء `due_at`/`due_date` بقيمة `null`، ولا يحوّل التواريخ بـ `.toLocal()`، ويتجاهل صيغ `assignees` كـ `List` و`team` كـ `Map`.

### 6. [Attendance Logic & Fake UI Data] انحراف مؤقت العمل وتثبيت بيانات حضور وهمية
- **المكان:**
  - `lib/features/attendance/presentation/manager/attendance_details_cubit.dart#L18-L23`
  - `lib/features/attendance/presentation/view/widgets/attendance_today_widgets.dart#L72` و `lib/features/attendance/presentation/view/widgets/attendance_today_widgets.dart#L151`
  - `lib/features/attendance/presentation/view/widgets/attendance_details_section.dart#L152`
  - `lib/features/attendance/data/models/attendance_model.dart#L149` و `lib/features/attendance/data/models/attendance_model.dart#L174` و `lib/features/attendance/data/models/attendance_model.dart#L199`
- **المشكلة:**
  1. `AttendanceDetailsCubit` يحسب المدة باستخدام ساعة الجهاز (`_now().difference(state.checkInTime!)`) بدلاً من البناء على `initialState.workingDuration` الواردة من السيرفر.
  2. `AttendanceTodaySummary` يعرض تاريخاً ثابتاً `'home.date'.tr()` (`"Tuesday, 14 May 2024"`) وحالة ثابتة `'attendance.present'.tr()`، وكذلك `AttendanceDetailsSection` يتجاهل قيمة `attendanceStatusLabel` الممررة ويعرض `'attendance.present'.tr()` فيُظهر حالة "حاضر" حتى للموظف المتأخر (`late`).
  3. `AttendanceModel`: الدالتان `_boolValue` و`_integerValue` ترفضان القيم النصية (`'true'`/`'1'`) وتُهمل `.toLocal()` في `_clockDateTime`.

### 7. [Absences & History Backend Drift] تثبيت `branchId = 1` ونقص معاملات السجل
- **المكان:**
  - `lib/features/attendance/presentation/manager/absences_state.dart#L6` و `lib/features/attendance/presentation/view/absences_view.dart`
  - `lib/features/attendance/data/models/absence_page_model.dart#L60`
  - `lib/features/attendance/data/datasource/attendance_history_remote_data_source.dart#L33-L39` و `lib/features/attendance/data/models/attendance_history_model.dart`
- **المشكلة:**
  - `AbsencesState` يثبّت `branchId = 1` ولا توجد واجهة لاختيار الفرع، كما أن `AbsencePageModel` يقرأ `employee['employee_number']` فقط ويهمل `employee['employee_code']` الموثق في `docs/new_api.md#L448`.
  - `AttendanceHistoryRemoteDataSource` لا يمرر `year` أو `page` أو `per_page`، و`AttendanceHistoryModel` لا يحلّل `pagination` و`available_months`.

### 8. [Requests Feature] فلاتر معطلة، نقص `request_type`، وتدمير الشاشة عند أخطاء Pagination
- **المكان:**
  - `lib/features/requests/data/datasource/requests_remote_data_source.dart#L90-L96`
  - `lib/features/requests/presentation/view/widget/requestfilters.dart#L152-L169`
  - `lib/features/requests/presentation/view/requests_screen.dart#L50-L55`
- **المشكلة:**
  - `createPermissionRequest` لا يرسل `'request_type': 'permission'` المطلوب في `docs/Serv5_Hub_Complete_API.postman_collection.json#L1763`، ولا يدعم رفع المرفقات.
  - `RequestFilters` يستقبل `requestTypes` و`onRequestTypeSelected` لكنه يتجاهلهما فعلياً.
  - `RequestsScreen` يعرض `CustomErrorWidget` مكان الصفحة كلها بمجرد وجود `state.errorMessage` حتى لو كانت `state.page != null` محمّلة بالفعل.

### 9. [Home & Notifications] شاشات وأقسام مزيّفة ببيانات ثابتة
- **المكان:**
  - `lib/features/home/presentation/view/widgets/priorities_section.dart#L30-L41`
  - `lib/features/notifications/presentation/view/notifications_view.dart` و `lib/features/notifications/presentation/manager/notification_store.dart`
- **المشكلة:**
  - `PrioritiesSection` يعرض نصوصاً ثابتة (`"2 due today"` و`"1 pending review"`) وأزرار/روابط غير تفاعلية.
  - `NotificationsView` و`NotificationStore` يعتمدان بالكامل على قائمة ثابتة من عام 2024 وحالة قراءة في الذاكرة المؤقتة فقط.

### 10. [UI / Dark Mode] كسر الثيم الداكن في منتقي التواريخ بشاشات الطلبات
- **المكان:**
  - `lib/features/requests/presentation/view/leave_request_screen.dart#L65`
  - `lib/features/requests/presentation/view/permission_request_screen.dart#L48`
- **المشكلة:** استخدام `ColorScheme.light(...)` بشكل صريح يفرض خلفية وألوان الوضع الفاتح داخل `showDatePicker` حتى أثناء تشغيل Dark Mode.

### 11. [Tests Suite Drift] اختبارات متقادمة أو تثبّت أخطاء قائمة
- **المكان:**
  - `test/widget_test.dart#L127-L133`, `test/widget_test.dart#L157`, `test/widget_test.dart#L164`, `test/widget_test.dart#L279-L285`
  - `test/features/auth/data/login_api_integration_test.dart#L149-L159`
  - `test/core/navigation/absences_route_access_test.dart` و `test/features/attendance/presentation/history_absences_entry_test.dart`
- **المشكلة:**
  - `widget_test.dart` يتوقع نص `'Forgot password?'` المحذوف، ويدخل `/home` بدون جلسة (مما يحجبه `evaluateRedirect`)، ولا يسجل `ensureTasksDependencies()`، ويتوقع `wifi_ssid`/`wifi_bssid` عند الانصراف.
  - الاختبارات الأخرى تثبّت بالخطأ سلوك `'remember_me': true` عند `rememberMe: false` وحصر الوصول الإداري على `'super_admin'`.

---

## P2 — متوسط (Medium)

### 1. [Auth UI / UX] تضارب ألوان الحقول وتجمّد نص زر إظهار كلمة المرور
- **المكان:** `lib/features/auth/presentation/view/login_view.dart#L170`, `lib/features/auth/presentation/view/login_view.dart#L212`, `lib/features/auth/presentation/view/login_view.dart#L219`، و `lib/features/auth/presentation/view/widgets/auth_form_field.dart#L25-L83`
- **المشكلة:** زر التبديل يعرض `'login.show'.tr()` دائماً (بينما مفتاح `'login.hide'` غير مستخدم)، وحقل الإيميل يستخدم `textSecondary` مقارنة بـ `textPrimary` في hint كلمة المرور بدلاً من إعادة استخدام المكوّن المشترك `AuthTextField`.

### 2. [i18n / Splash / Session Check] نصوص إنجليزية ثابتة، تجاهل وضع الضيف، وتضارب اللغة الافتراضية
- **المكان:**
  - `lib/features/auth/presentation/view/splash_view.dart#L40` و `lib/features/auth/presentation/view/splash_view.dart#L51`
  - `lib/features/auth/presentation/view/session_check_view.dart#L37-L42`, `lib/features/auth/presentation/view/session_check_view.dart#L60`, `lib/features/auth/presentation/view/session_check_view.dart#L69`, `lib/features/auth/presentation/view/session_check_view.dart#L79`
  - `lib/main.dart#L55` و `lib/core/network/api_service.dart#L229-L231`
- **المشكلة:**
  - نصوص hardcoded بالإنجليزية (`'Workforce, in one place.'`، `'Employee app · Version 1.0.0'`، `'Checking your session'`).
  - `SessionCheckView` يتجاهل `AuthSessionManager.isGuestSession`.
  - في أول تشغيل (بدون لغة مخزنة) تفتح الواجهة بـ `Locale('en')` بينما يرسل `ApiService` هيدر `Accept-Language: ar`.

### 3. [Profile & Settings UX] مسارات متبدلة، حقول لا تتحدث، وإعدادات غير محفوظة
- **المكان:**
  - `lib/features/profile/presentation/view/profile_view.dart#L129-L130`, `lib/features/profile/presentation/view/profile_view.dart#L138-L139`, `lib/features/profile/presentation/view/profile_view.dart#L248`, `lib/features/profile/presentation/view/profile_view.dart#L278-L280`, `lib/features/profile/presentation/view/profile_view.dart#L325`
  - `lib/features/profile/presentation/view/personal_information_view.dart#L55-L62`
  - `lib/features/profile/presentation/view/settings_view.dart#L45-L50` و `lib/features/profile/presentation/view/settings_view.dart#L98`
- **المشكلة:**
  - في `ProfileView`: `'profile.notificationPreferences'` يفتح `AppRoutes.notifications`، و`'profile.aboutApp'` يفتح `AppRoutes.settings`؛ عند `user == null` تظهر بيانات بديلة وهمية للرياض (`profile.identitySummary` / `profile.jobTitleValue`)؛ وأيقونة `Icons.chevron_right_rounded` لا تراعي RTL.
  - في `PersonalInformationView`: `TextFormField(initialValue: value)` بدون `key` أو controller لا تتحدث بعد تحميل البيانات غير المتزامن فتظل `'-'`، وتفتقد حقول الهاتف والشركة والفرع.
  - في `SettingsView`: تفضيلات الإشعارات محفوظة في `_preferences` المحلية بالذاكرة فقط وتضيع عند إغلاق الشاشة، ورقم الإصدار مكتوب يدوياً `'1.0.0 (1)'`.

### 4. [Attendance Overview] Endpoint غير موثق، جلب تسلسلي لكل الصفحات، وأخطاء RTL/توقيت
- **المكان:**
  - `lib/features/attendance/data/datasource/attendance_overview_remote_data_source.dart#L38-L61`
  - `lib/features/attendance/presentation/manager/attendance_overview_cubit.dart#L205-L298`
  - `lib/features/attendance/presentation/view/attendance_overview_view.dart#L47`, `lib/features/attendance/presentation/view/attendance_overview_view.dart#L436`, `lib/features/attendance/presentation/view/attendance_overview_view.dart#L450`
  - `lib/features/attendance/presentation/view/widgets/attendance_overview_record_card.dart#L134` و `lib/features/attendance/presentation/view/widgets/attendance_overview_record_card.dart#L187`
- **المشكلة:**
  - استدعاء مسار غير موثق `'attendance/overview'` مع حذف `page`/`per_page` عند تحديد `employeeId != null`، وإعادة محاولة HTTP 500 تلقائياً مرة واحدة.
  - `_loadEmployeeOptions` يسحب جميع الصفحات تسلسلياً بحلقة `while (true)`.
  - استخدام `context.go('/home')` نصياً وأيقونات `chevron_left_rounded` / `chevron_right_rounded` بدون عكس RTL.
  - `DateTime.tryParse` بدون `.toLocal()` ومفاتيح الحالة `'attendance.overview.status.${status ?? 'all'}'.tr()` لا تغطي حالات مثل `'weekend'`.

### 5. [Tasks UI & Details] حالات خطأ مكررة أو مضللة ونصوص معلقة
- **المكان:**
  - `lib/features/tasks/presentation/manager/task_details_cubit.dart#L60-L63`
  - `lib/features/tasks/presentation/view/task_details_view.dart#L45-L51` و `lib/features/tasks/presentation/view/task_details_view.dart#L303-L305`
  - `lib/features/tasks/presentation/view/widgets/task_card.dart#L56`
  - `lib/features/tasks/presentation/view/widgets/task_create_sheet.dart#L44` و `lib/features/tasks/presentation/view/widgets/task_create_sheet.dart#L258-L259`
  - `lib/features/tasks/presentation/view/tasks_view.dart#L347-L364`
- **المشكلة:**
  - `TaskDetailsCubit.advanceStatus` قد يرجع `state.task` القديم إذا نجح التحديث وفشلت إعادة التحميل `loadTask`.
  - `TaskDetailsView` يعرض `'tasks.actionFailed'.tr()` في SnackBar حتى عند خطأ التحميل الأولي (متجاهلاً `state.errorMessage`) ويعرض صف الفريق فارغاً عند خلو `task.team`.
  - `TaskCard` يترك `' · '` معلقة إذا كان `team` أو `description` فارغاً ولا يعرض مؤشر `isOverdue`.
  - `TaskCreateSheet` يثبّت الساعة `16:00`، يطلب IDs مفصولة بفواصل بدل Pickers، ويكرر SnackBar الخطأ مع `TasksView`؛ كما يفتقر `_TaskSearchField` إلى `controller` وزر مسح.

### 6. [Home, Requests & Shared Error Widget] تفاصيل UX وثغرات صغيرة
- **المكان:**
  - `lib/features/home/presentation/manager/home_cubit.dart#L10-L14` (`greetingPeriod` يُحسب مرة واحدة عند الإنشاء فقط)
  - `lib/features/home/presentation/view/widgets/home_header.dart#L74-L76` (`userName![0]` بدون `.trim()`)
  - `lib/features/home/presentation/view/home_view.dart#L140-L141` (تباعد مزدوج `12.h` + `16.h`) و `lib/features/home/presentation/view/home_view.dart#L149-L150` (`checkInDistanceMeters` معلّق)
  - `lib/features/attendance/presentation/view/widgets/attendance_today_widgets.dart#L207-L215` (غياب `Divider` قبل `workInProgress`)
  - `lib/features/requests/presentation/view/widget/requestslist.dart#L283-L291` (غياب حالة `'rejected'` في `_defaultStatusColor`)
  - `lib/core/widgets/feedback/custom_error_widget.dart#L40` و `lib/core/widgets/feedback/custom_error_widget.dart#L45` (`getIt<TokenStorageService>()` غير محمي وزر Sign-in بـ `onPressed: () {}` فارغ)
  - `lib/core/failure/failures.dart#L53` و `lib/core/failure/failures.dart#L156` (`'No Internet Connection'` غير مترجمة وتسريب `exception.message`)

### 7. [Legacy WebView] طمس حالة الفشل وشريط تقدم عالق عند 100%
- **المكان:**
  - `lib/features/legacy_website/presentation/manager/legacy_website_cubit.dart#L52`
  - `lib/features/legacy_website/presentation/view/legacy_website_view.dart#L46-L66`
- **المشكلة:** `onPageFinished` -> `_syncPageState()` يحول الحالة من `LegacyWebsiteStatus.failure` إلى `loaded`، كما أن `LinearProgressIndicator` يبقى ظاهراً عند `progress == 100`.

---

## P3 — منخفض / البنية، الإعدادات والنظافة (Low / Hygiene)

### 1. [i18n JSON] مفتاح `'urgent'` مكرر في ملفي الترجمة
- **المكان:** `assets/translations/en.json#L193` و `assets/translations/en.json#L197`، `assets/translations/ar.json#L193` و `assets/translations/ar.json#L193` داخل `tasks.priority`
- **الوضع:** 0 مفاتيح مفقودة بين ملفات `.tr()` و`en.json`/`ar.json`، لكن تكرار `'urgent'` قد يربك أدوات التدقيق أو التعديل.

### 2. [Flutter UI Scaling] ازدواجية `flutter_screenutil` و`flutter_screenutil_plus`
- **المكان:** `lib/app.dart` و `pubspec.yaml`
- **التفصيل:** التطبيق يهيّئ `ScreenUtilPlusInit` و`su.ScreenUtilInit` معاً في `lib/app.dart`. هناك **66 ملفاً** تعتمد على `flutter_screenutil_plus` مقابل **17 ملفاً** لا تزال على `flutter_screenutil` القديمة:
  - `lib/core/widgets/feedback/custom_snack_bar.dart`
  - شاشات وودجتس `auth`: `lib/features/auth/presentation/view/forgot_password_view.dart`، `lib/features/auth/presentation/view/login_view.dart`، `lib/features/auth/presentation/view/reset_password_view.dart`، `lib/features/auth/presentation/view/session_check_view.dart`، `lib/features/auth/presentation/view/splash_view.dart`، `lib/features/auth/presentation/view/widgets/auth_back_bar.dart`، `lib/features/auth/presentation/view/widgets/auth_brand.dart`، `lib/features/auth/presentation/view/widgets/auth_button.dart`، `lib/features/auth/presentation/view/widgets/auth_form_field.dart`، `lib/features/auth/presentation/view/widgets/auth_notice.dart`، `lib/features/auth/presentation/view/widgets/auth_progress_indicator.dart`، `lib/features/auth/presentation/view/widgets/reset_steps.dart`
  - شاشات وودجتس `requests`: `lib/features/requests/presentation/view/requests_screen.dart`، `lib/features/requests/presentation/view/widget/requestfilters.dart`، `lib/features/requests/presentation/view/widget/requestsheader.dart`، `lib/features/requests/presentation/view/widget/requestslist.dart`

### 3. [Push Notifications] خدمة FCM غير مفعلة ومختلطة الأيقونات
- **المكان:** `lib/core/services/notification_service.dart#L30` و `lib/core/services/notification_service.dart#L90`، `android/app/src/main/AndroidManifest.xml#L10`
- **المشكلة:** `NotificationService.init()` لا يُستدعى أبداً، وملفا `google-services.json` و`GoogleServiceInfo.plist` غير موجودين، كما يوجد تعارض بين `@mipmap/launcher_icon` (سطر 90) و`@mipmap/ic_launcher` (سطر 30 والـ Manifest).

### 4. [Platform / Release Readiness] إعدادات Android وiOS غير جاهزة للإنتاج
- **Android:** في `android/app/build.gradle.kts#L20` و `android/app/build.gradle.kts#L37` معرف التطبيق ما زال `com.example.serv5_hub` ونسخة الـ Release توقع بمفتاح `debug`.
- **iOS:** في `ios/Runner/Info.plist` اتجاهات الشاشة الأفقية مسموحة عند الإقلاع قبل تشغيل قيود `ScreenOrientationService` في Dart، كما يتطلب قراءة `wifi_ssid` / `wifi_bssid` على iOS تفعيل صلاحية/entitlement الـ Wi-Fi (وإلا تعود القيم `null`).

### 5. [Architecture & Cleanliness] مخالفات طبقات وتكرار ملفات وتوثيق قديم
- **مخالفة Clean Architecture:** `lib/features/tasks/presentation/view/tasks_view.dart#L207-L221` يستورد `CurrentUserModel` مباشرة في طبقة الـ UI ويفحص `permissions['can_create_task']` بشكل متزامن من `cachedUserJson`.
- **نقص DI:** `LocalizationCubit` (`lib/core/utils/change_lang/localization_cubit.dart`) غير مسجل في `lib/core/di/service_locator.dart`.
- **فوضى تسمية في `requests`:** استخدام المجلد المفرد `widget/` بدلاً من `widgets/`، واستيراد ملفين متشابهين معاً (`requestsheader.dart` و`requests_header.dart`) في `lib/features/requests/presentation/view/requests_screen.dart#L15`، مع كود معلّق ميت في `lib/features/requests/presentation/view/widget/requestfilters.dart#L1-L124` ودالة ميتة `_showPictureMessage` في `lib/features/profile/presentation/view/profile_view.dart#L31`.
- **تضليل دلالي في الألوان:** في `lib/core/theming/app_colors.dart#L36-L37` ألوان الوضع الفاتح تساوي `error = warning` و`success = textSecondary`.
- **وثائق متقادمة:** `AGENTS.md` يشير إلى `.github/copilot-instructions.md` و`.agents/` (غير موجودين فعلياً) ويدّعي أن `AppRouter.evaluateRedirect` no-op رغم أنه مفعّل.

### 6. [Postman v2 Gaps & Dead Code] ثوابت وEndpoints غير منفذة + 21 ملف غير مستخدم

#### أ) نواقص وفجوات مقابل عقد الباك إند (Postman v2)
- ثوابت موجودة في `lib/core/network/api_end_points.dart` لكنها غير مستخدمة إطلاقاً: `bindDevice`, `leaveBalances`, `attendanceSummary`.
- `ReassignAbsentTasksUseCase` مسجل في `lib/core/di/service_locator.dart#L341-L345` لكنه غير مستدعى من أي Cubit أو شاشة.
- ميزات موثقة في `docs/Serv5_Hub_Complete_API.postman_collection.json` غير منفذة في التطبيق: تسجيل حساب جديد (registration)، حذف الحساب، اعتماد/رفض إجازات الفريق، إدارة الشركات والفروع والفرق، لوحة القيادة (dashboard)، والتقارير.

#### ب) 21 ملف غير مستخدم/غير مرجعي داخل `lib/`
1. `lib/features/tasks/data/datasource/tasks_local_data_source.dart`
2. `lib/features/attendance/data/models/attendance_summary_model.dart`
3. `lib/core/assets/assets_constant.dart`
4. `lib/core/network/network_info.dart`
5. `lib/core/services/notification_service.dart`
6. `lib/core/services/whatsapp_service.dart`
7. `lib/core/theming/top_down_theme_clipper.dart`
8. `lib/core/use_case/use_case_with_param.dart`
9. `lib/core/widgets/app_text_form_field.dart`
10. `lib/core/widgets/learning_app_bar.dart`
11. `lib/core/widgets/animation/auth_animated_widget.dart`
12. `lib/core/widgets/animation/bounce_widget.dart`
13. `lib/core/widgets/animation/grid_view_animation.dart`
14. `lib/core/widgets/animation/list_view_animation.dart`
15. `lib/core/widgets/buttons/custom_bottom_button.dart`
16. `lib/core/widgets/buttons/custom_icon_button.dart`
17. `lib/core/widgets/feedback/custom_error_dialog.dart`
18. `lib/core/widgets/feedback/login_required_dialog.dart`
19. `lib/core/widgets/images/custom_cached_image.dart`
20. `lib/core/widgets/loading/custom_loading_overlay.dart`
21. `lib/core/utils/constants/app_constants.dart`
