# MangaBox Ultimate V1

نسخة أولية قابلة للنشر كواجهة ويب/PWA، ومهيأة لتغليفها كتطبيق Android عبر Capacitor.

## ما يعمل في هذه النسخة
- واجهة عربية RTL متجاوبة.
- جلب بيانات MangaDex عبر Cloudflare Worker الموجود لديك.
- بحث وعرض تفاصيل المانجا والفصول.
- قارئ صفحات مع تحميل كسول ومؤشر بطارية لكل صورة.
- حفظ المكتبة وسجل القراءة محلياً.
- مشاركة الشاشة يدوياً بإذن المستخدم، ثم OCR باستخدام Tesseract.js.
- إرسال النص المستخرج إلى خدمة ترجمة متوافقة مع LibreTranslate API بعد ضبط عنوانها.
- PWA وملف إعداد Capacitor كبداية لتطبيق Android.

## ما يحتاج إعداداً قبل أن يعمل
1. تأكد أن Worker الخاص بك يسمح بتمرير مسارات MangaDex التالية:
   - `/manga`
   - `/manga/{id}`
   - `/manga/{id}/feed`
   - `/at-home/server/{chapterId}`
2. افتح `index.html` عبر HTTPS أو localhost؛ مشاركة الشاشة لا تعمل عادةً على صفحات HTTP غير الآمنة.
3. في الإعدادات أضف عنوان خدمة ترجمة متوافقة مع LibreTranslate، مثل خادم تملكه أو خدمة موثوقة. لا يوجد مفتاح ترجمة مضمّن.
4. مصدر القراءة الإضافي حالياً إطار ربط (plugin-ready) وليس موصلاً جاهزاً؛ يلزم API قانوني وموثق من مزود المصدر قبل تفعيله. لا تستخدم scraping أو تجاوز حماية المواقع.
5. لا تضع مفاتيح API سرية في `app.js` أو أي ملف منشور للعامة. مررها عبر Cloudflare Worker مع متغيرات البيئة.

## النشر على GitHub Pages مع الحفاظ على المشروع القديم
- خذ نسخة احتياطية من مستودعك أولاً.
- ادمج ملفات هذه الحزمة في جذر المستودع أو مجلد تجريبي منفصل.
- لا تستبدل `worker` الحالي ولا تحذف ملفاتك القديمة.
- إذا كان لديك `index.html` و`style.css` و`app.js` مخصصون بالفعل، قارنها قبل الاستبدال. هذه الحزمة هي نقطة بداية مستقلة وليست تحديثاً مضموناً متوافقاً مع كل تعديلاتك السابقة.
- فعّل GitHub Pages على الفرع والمجلد الصحيحين.

## تشغيل Android
هذه الحزمة تجهز `capacitor.config.json` فقط. بناء APK يحتاج Node.js وCapacitor CLI وAndroid Studio/Android SDK على كمبيوتر أو بيئة بناء سحابية:
```bash
npm init -y
npm install @capacitor/core @capacitor/cli
npx cap init MangaBox com.sponteam.mangabox --web-dir .
npm install @capacitor/android
npx cap add android
npx cap sync android
```
ملاحظة: Screen Capture API في متصفح Android قد يختلف دعمه، وداخل WebView/تطبيق Android الأصلي قد يحتاج إضافة Native مبنية على Android MediaProjection. لذلك لا تعتبر ترجمة الشاشة مضمونة داخل APK قبل اختبارها على الجهاز المستهدف.

## شكل واجهة مصدر إضافي
المصدر الإضافي يجب أن يوفّر adapter يحوّل بياناته إلى الشكل الموحد:
```js
{
  id: "source:item-id",
  title: "Title",
  cover: "https://...",
  status: "ongoing",
  description: "..."
}
```
ثم تتم إضافة وظائف البحث، التفاصيل، الفصول، وروابط الصفحات ضمن adapter مستقل. لا يكفي رابط موقع عادي ليصبح مصدراً قابلاً للقراءة تلقائياً.
