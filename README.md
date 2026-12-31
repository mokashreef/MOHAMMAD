# MOHAMMAD — الموقع الشخصي ومعرض أعمال محمد أبو خشريف

الكود المصدري للموقع الشخصي (Portfolio) لمحمد أبو خشريف، مؤسس Code Elta6ur: يعرض الخدمات البرمجية ومعرض الأعمال في تطوير الواجهات الأمامية وقوالب Blogger ومواقع WordPress.

## الرابط الحي

https://mohammad.code-elta6ur.com/

## الصفحات والمحتوى

- `index.html` — الصفحة الرئيسية
- `about.html` — نبذة عني
- `services.html` — الخدمات
- `portfolio.html` — معرض الأعمال
- `contact.html` — تواصل
- `where-to-find-me.html` — منصات العمل الحر والحسابات
- `en.html` — English version of the home page (also served at `/en`)
- `meREADME.md` — ملف تعريفي موسّع

## البنية التقنية

- واجهة HTML5 وCSS3 (`css/`) وJavaScript (`js/`) بدون إطار عمل، وصور في `img/`.
- أجزاء خادم PHP: `setup.php` ومجلدا `admin/` و`api/` و`uploads/` لإدارة المحتوى/الرفع، وقواعد خادم `.htaccess`.
- `en.html` — النسخة الإنجليزية من الصفحة الرئيسية (تُفتح أيضاً عبر `/en`)

## التشغيل محلياً

```bash
git clone https://github.com/mokashreef/MOHAMMAD.git
cd MOHAMMAD
python3 -m http.server 8000
```

ثم افتح http://localhost:8000 — الصفحات الثابتة تعمل مباشرة؛ أجزاء PHP (`admin/`، `api/`، `setup.php`) تحتاج خادم PHP مثل Apache/XAMPP.

## الرخصة

لا يوجد ملف رخصة في هذا المستودع؛ جميع الحقوق محفوظة لصاحب الموقع ما لم يُذكر خلاف ذلك. الكود منشور للاطّلاع على العمل، لا لإعادة الاستخدام التجاري.

## المؤلف

محمد أبو خشريف — مؤسس Code Elta6ur.
