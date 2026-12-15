# الكشاف | المعجم العربي

نسخة HTML مستقلة من المعجم العربي **الكشاف**، مع قاعدة البيانات مقسمة إلى ثلاثة ملفات ثنائية صغيرة نسبيًا لتسهيل الرفع عبر واجهة GitHub.

## التشغيل
افتح `index.html` في متصفح حديث، ثم اضغط زر الدخول وانتظر تجهيز قواعد البيانات.

## النشر على GitHub Pages
1. أنشئ مستودعًا جديدًا على GitHub.
2. ارفع محتويات هذا المجلد إلى الفرع `main` مع وضع `index.html` وملفات `database.part1.bin` و`database.part2.bin` و`database.part3.bin` جميعًا في جذر المستودع.
3. من **Settings → Pages** اختر **Deploy from a branch**.
4. اختر الفرع `main` والمجلد `/ (root)` ثم اضغط **Save**.

## الرفع
أصبح `index.html` صغيرًا، وكل ملف قاعدة بيانات أقل من 25 MB ويمكن رفعه منفردًا من واجهة GitHub.

```bash
git init
git add .
git commit -m "Release Al-Kashaf Arabic Dictionary"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

استبدل `USERNAME` و`REPOSITORY` ببيانات مستودعك.

## الطباعة
- زر **طباعة جميع النتائج** يطبع كل بطاقات نتائج البحث، حتى البطاقات المخفية مؤقتًا بمرشح النوع.
- زر **طباعة** داخل كل بطاقة يطبع النتيجة المحددة وحدها.

تظل إشعارات مصادر البيانات وتراخيصها الأصلية داخل التطبيق. حقوق الهوية والتصميم © 2026.
