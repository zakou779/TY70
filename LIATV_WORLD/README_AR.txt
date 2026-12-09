LIATV WORLD - مشروع Android Java/XML
====================================

المزايا:
- تحميل الباقات والقنوات من https://live.liatv.net/api/networks
- تحميل سيرفرات القناة من /channels/{id}/stream
- مشغل AndroidX Media3 ExoPlayer مع دعم HLS/M3U8
- اختيار السيرفر، البحث، المفضلة، صفحة حول التطبيق
- لا يحتاج إلى Telegram bot أو Telegram token.

فتح المشروع:
1) افتح مجلد LIATV_WORLD في Android Studio أو بيئة تدعم Gradle.
2) نفّذ Gradle Sync مع اتصال إنترنت لتنزيل المكتبات.
3) ابنِ التطبيق من Build > Build APK(s).

ملاحظات:
- يتطلب اتصال إنترنت، وقد لا تتوفر كل القنوات دائماً.
- بنية JSON المتوقعة مبنية على مثال API المرفق: networks ككائن، وchannels داخل كل شبكة، ثم data.servers عند طلب البث.
- إذا كانت استجابة API مختلفة، يلزم تعديل محلل JSON.
- استخدم روابط ومصادر بث تملك حق الوصول إليها.
- لا يوجد Telegram bot token داخل المشروع.
- تم ضبط targetSdk 35 و minSdk 23.
- يعتمد المشروع على Android Gradle Plugin 8.9.1 و Media3 1.5.1.

تم تطوير هذا التطبيق بكل فخر من قبل زكريا.
