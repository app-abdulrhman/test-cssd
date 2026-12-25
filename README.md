دليل إعداد قواعد الأمان في Firebase Firestore (خطوة بخطوة)

هذا الدليل يشرح لك كيف تراجع وتُحدّث قواعد الأمان لمشروعك dental-st داخل لوحة تحكم Firebase.

الخطوة 1: الدخول إلى قواعد الأمان

افتح موقع Firebase Console.

اختر مشروعك: dental-st.

من القائمة الجانبية على اليسار، اضغط على Build ← Firestore Database.

من التبويبات العلوية داخل Firestore، اضغط على تبويب Rules (القواعد).

الخطوة 2: مراجعة القواعد الحالية

ستجد كوداً يشبه أحد هذه الأشكال:

إذا وجدت allow read, write: if true;
هذا يعني أن قاعدة البيانات مفتوحة تماماً لأي شخص في الإنترنت حتى بدون تسجيل دخول! (يجب تغييره فوراً).

النسخة الأفضل حالياً (بما أن موقعك يستخدم signInAnonymously):
استبدل القواعد بالكود التالي:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // السماح فقط بالوصول إلى مستند البوابة الرئيسي للمستخدمين المسجلين (بما فيهم Anonymous)
    match /artifacts/dental-sterilization-portal/public/data/portal_state/main {
      allow read, write: if request.auth != null;
    }

    // منع الوصول إلى أي مسار أو مجموعة أخرى غير مصرح بها
    match /{document=**} {
      allow read, write: if false;
    }
  }
}


ملاحظة مهمة:
هذا الكود يحصر الوصول في المسار المحدد لبيانات البوابة فقط (portal_state/main) ويغلق أي مسارات أخرى، مع التأكد من أن الطلب قادم عبر Firebase Authentication (request.auth != null).
لا تستخدم allow read, write: if false; على portal_state/main الآن، لأن ذلك سيوقف الموقع عن العمل فوراً.

الخطوة 3: نشر القواعد (Publish)

بعد لصق الكود في محرر Rules.

اضغط على زر Publish الأزرق في الأعلى.

انتظر ثواني حتى تظهر رسالة أن القواعد تم نشرها بنجاح.

الخطوة 4: التأكد أن الموقع ما زال يعمل

افتح موقعك (index.html) في المعاينة.

تأكد أن الشارة الخضراء Firebase ظاهرة في الأعلى (وليست Sync Error أو Write Error).

جرّب تسجيل الدخول وإضافة/حذف أي بيانات للتأكد من أن الحفظ السحابي يعمل بشكل طبيعي.
