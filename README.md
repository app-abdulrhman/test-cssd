تقرير فحص الكود (معلومات تسجيل الدخول والبيانات الحساسة)

بعد قراءة كود index.html بالكامل، هذه هي النقاط الحساسة ومعلومات الاتصال الموجودة في الكود:

1. إعدادات الاتصال بـ Firebase (firebaseConfig)

توجد بيانات الربط مع مشروع Firebase الخاص بك في نهاية الملف:

apiKey: AIzaSyDHJzjlJ6A0SF5RtYWuVaxclcEPHuGPc9U

authDomain: dental-st.firebaseapp.com

projectId: dental-st

storageBucket: dental-st.firebasestorage.app

messagingSenderId: 248226913771

appId: 1:248226913771:web:dca1db49064af7da7ccdae

ملاحظة: وجود firebaseConfig في واجهة المتصفح أمر طبيعي في تطبيقات الويب (Firebase Web Apps)، لكن الأمان الفعلي يعتمد على قواعد الأمان (Firestore Security Rules) داخل لوحة تحكم Firebase.

2. تخزين وعرض كلمات المرور كنص واضح (Plaintext)

هذا هو أهم خطر أمني في الكود حالياً:

داخل قاعدة البيانات (USERS_DB / Firestore): كلمات المرور تُحفظ وتُقارن كنص واضح (u.password === password) بدون أي تشفير (Hashing).

داخل المتصفح (localStorage): يتم تخزين قائمة المستخدمين كاملة مع كلمات مرورهم تحت المفتاح dsp_uni_users_v3.

داخل لوحة تحكم الأدمن (renderManageUsers): الكود يعرض كلمة المرور مباشرة في الشاشة بجانب رقم الموظف:
PW: ${escapeHtml(u.password)}

3. تسجيل الدخول المجهول (Anonymous Auth)

في وحدة Firebase، يتم استخدام signInAnonymously(auth) للاتصال بـ Firestore.

هذا يعني أن أي شخص يفتح الرابط يحصل على صلاحية قراءة/كتابة المستند artifacts/dental-sterilization-portal/public/data/portal_state/main طالما أن قواعد Firestore تسمح بذلك للمستخدمين المجهولين.

وبالتالي يمكن نظرياً لأي شخص لديه معرفة برمجية فتح Console المتصفح وقراءة مصفوفة users (التي تحتوي على أرقام الموظفين وكلمات مرورهم).

4. أمثلة توضيحية داخل الحقول (Placeholders)

في حقل loginUsername: e.g., 00044523 or admin (مجرد نص توضيحي، لكن يفضل عدم وضع رقم موظف حقيقي كمثال).

ماذا تقترح أن نفعل؟ (بانتظار إذنك)

إخفاء عرض كلمة المرور من بطاقات المستخدمين في لوحة الأدمن (renderManageUsers).

تغيير المثال التوضيحي 00044523 إلى رقم وهمي مثل 123456.

(اختياري ومتقدم) تفعيل تشفير كلمات المرور باستخدام SHA-256 قبل الحفظ والمقارنة، أو الانتقال لاحقاً إلى Firebase Email/Password Authentication بدلاً من تخزين كلمات المرور داخل مستند Firestore.
