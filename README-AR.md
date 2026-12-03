# تطبيق سعي بلس - الإدارة (Android)

هذا مشروع Android مستقل يفتح لوحة إدارة سعي بلس مباشرة، دون إظهار واجهة الموقع العامة أولاً.

## الربط
- صفحة الإدارة: `https://saeeplus2027.github.io/Saee-plus2027/index.html#admin`
- API الحالي: `https://saee-plus-api.ligagym.workers.dev`
- يستخدم التطبيق جلسة الإدارة وواجهات API وقاعدة البيانات الحالية؛ لا ينشئ قاعدة بيانات جديدة ولا يضمّن كلمات مرور أو أسراراً.

## بناء APK عبر Android Studio
1. افتح Android Studio واختر **Open** ثم مجلد `SaeePlusAdminAndroid`.
2. وافق على تثبيت Android SDK Platform 35 وGradle plugin إذا طُلب ذلك.
3. انتظر Gradle Sync.
4. من القائمة اختر **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. ستجد الملف عادةً في `app/build/outputs/apk/debug/app-debug.apk`.

## ملاحظات
- يتطلب اتصال إنترنت.
- تسجيل دخول الأدمن يتم عبر Cloudflare Worker الحالي، وليس عبر كلمة مرور محلية جديدة.
- رفع الصور من الهاتف مدعوم من خلال منتقي الملفات في Android WebView.
- الروابط الخارجية تفتح في المتصفح، بينما يبقى الموقع وواجهة API داخل التطبيق.


## بناء APK تلقائياً عبر GitHub Actions
1. ارفع محتويات هذا المجلد إلى جذر مستودع GitHub (بحيث يكون مجلد `.github` بجانب `app` وملف `settings.gradle`).
2. ادفع التغييرات إلى الفرع `main` أو `master`، أو افتح تبويب **Actions** وشغّل **Build Saee Plus Admin APK** عبر **Run workflow**.
3. بعد نجاح العملية وظهور علامة خضراء، افتح عملية البناء نفسها وانزل إلى قسم **Artifacts**.
4. نزّل `SaeePlusAdmin-debug-APK` وفك ضغطه؛ ستجد داخله `app-debug.apk`، وانقله إلى هاتف Android وثبّته.

ملاحظة: هذا إصدار Debug للتجربة والتثبيت المباشر، وليس إصداراً منشوراً على Google Play.
