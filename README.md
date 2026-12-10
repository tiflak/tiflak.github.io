# موقع مركز طفلك للتخاطب والتأهيل

موقع تعريفي بصفحة واحدة (عربي RTL) لمركز طفلك للتخاطب والتأهيل وتنمية المهارات.

## الملفات

```
index.html          الصفحة كاملة (HTML واحد)
assets/style.css    التنسيقات
assets/fonts/       خط Tajawal (woff2، مستضاف محليًا)
assets/hero.webp    صورة الهيرو
assets/play.webp    صورة قسم "دعم يناسب احتياج طفلك"
assets/about.webp   صورة قسم "عن المركز"
assets/hero.jpg     صورة المشاركة في واتساب/السوشيال (og:image)
assets/favicon.svg  أيقونة الموقع
```

لا يحتاج الموقع أي بناء أو مكتبات: HTML + CSS + سكربت صغير لشريط واتساب في الموبايل.

## النشر على GitHub Pages

1. أنشئ مستودعًا جديدًا على GitHub (Public، مثال: `tiflak-site`).
2. من مجلد الموقع:

```bash
git init
git add .
git commit -m "موقع مركز طفلك للتخاطب والتأهيل"
git branch -M main
git remote add origin https://github.com/<USERNAME>/tiflak-site.git
git push -u origin main
```

3. من صفحة المستودع: Settings ← Pages ← Source: `Deploy from a branch` ← Branch: `main` / `root` ← Save.
4. بعد دقيقة إلى دقيقتين يصبح الموقع على:
   `https://<USERNAME>.github.io/tiflak-site/`

## تعديل المحتوى

كل النصوص داخل `index.html`. رقم الواتساب مكرر في عدة روابط بالشكل
`https://wa.me/966570246230` — عند تغييره يُستبدل في كل المواضع.

## ملاحظة

المحتوى الطبي/التعريفي لا يقدّم تشخيصًا، وهذا مذكور في تذييل الصفحة.
