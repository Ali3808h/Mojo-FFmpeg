ملفات بناء نسخة اختبار من Pojav Legacy مع اكتشاف إضافة Mojo FFmpeg.

ما الذي يفعله Workflow؟
- ينزّل سورس TeamPojavLauncher/PojavLauncher عند commit 917a02655d8e9e6a33ea2093f41767d883107711، المطابق لنسخة pojav-legacy-20261006.
- يتحقق أن كود LibraryPlugin يبحث عن git.mojo.ffmpeg.
- يضيف git.mojo.ffmpeg إلى <queries> في AndroidManifest.xml كي يستطيع Android إظهار حزمة الإضافة للانشر.
- يبني Full Debug APK ويرفعه كـ Artifact.

مهم جداً:
- الناتج Full Debug، وبحسب app/build.gradle في هذا المصدر، نسخة debug تستخدم applicationIdSuffix '.debug' وتوقيع customDebug. لذلك هذه نسخة اختبار منفصلة وليست تحديثاً مضموناً للتطبيق المثبت حالياً.
- لا تحذف ولا تستبدل اللانشر الحالي. لا تثبت APK الناتج قبل مقارنة package name والتوقيع والتأكد من مكان ملفات اللعبة/التسجيلات.
- لم يتم بناء أو اختبار APK في هذه البيئة. يجب تشغيل GitHub Actions ومراجعة نجاح البناء أولاً.
