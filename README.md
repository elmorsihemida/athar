# Athar (أثر) 🌿

**An ongoing charity for those we love.** Each person who has passed away gets a page where family and friends gather to read Quran, remember God and make dua.

[العربية](#العربية)

## Features

- A separate page for each person, with their name, photo and a shareable link.
- Group khatma: reserve a juz, read it in the built-in mushaf, then mark it done.
- Digital tasbeeh for salawat on the Prophet ﷺ, with a shared count.
- Ready-made duas, plus your own.
- Join from the link without an account. Sign-in is only needed to create pages.

## Tech stack

- HTML, CSS and JavaScript in a single file (`index.html`).
- [Supabase](https://supabase.com) for the database and authentication.
- GitHub Pages for hosting.

## Setup

1. Create a Supabase project.
2. Create the tables, functions and security policies in the **SQL Editor** (the SQL file is not included in this repository).
3. Put your project URL and **publishable** key in `index.html`.
4. Upload the files to GitHub and enable **Pages**.
5. In Supabase, under **Authentication → URL Configuration**, set your site URL in **Site URL** and **Redirect URLs**.

## Security

- Row Level Security is enabled on all tables.
- Guests can only act through specific database functions.
- The publishable key is public by design. **Never commit** the `secret` / `service_role` key or the database password.
- Anyone with a page link can take part in it.

## Roadmap

- [ ] Rate limits against abuse.
- [ ] Photo storage in Supabase Storage.
- [ ] Google sign-in or a custom email service.
- [ ] Feminine wording for duas.
- [ ] Review of the Quran text and duas before public release.

## Credits

The Quran text and Hafs font are attributed to the King Fahd Glorious Quran Printing Complex, via [quran-data-kfgqpc](https://github.com/thetruetruth/quran-data-kfgqpc). Check the Complex's terms of use.

---

## العربية

**صدقة جارية لمن نحب.** صفحة لكل متوفى، يجتمع فيها الأهل والأصحاب على القراءة والذكر والدعاء.

### المميزات

- صفحة مستقلة لكل متوفى باسمه وصورته، ولها لينك خاص يتبعت للعيلة.
- ختمة جماعية: حجز جزء، وقراءته من المصحف داخل التطبيق، ثم تعليمه «تم».
- سبحة إلكترونية للصلاة على النبي ﷺ بعدد مشترك.
- أدعية جاهزة للمتوفى، مع إمكانية إضافة أدعية جديدة.
- المشاركة من اللينك بدون تسجيل، والتسجيل لإنشاء الصفحات فقط.

### التقنيات

- HTML وCSS وJavaScript في ملف واحد (`index.html`).
- [Supabase](https://supabase.com) لقاعدة البيانات وتسجيل الدخول.
- GitHub Pages للاستضافة.

### التشغيل

1. أنشئ مشروعًا على Supabase.
2. أنشئ الجداول والدوال وقواعد الحماية من **SQL Editor** (ملف SQL غير مرفوع في الريبو).
3. ضع رابط مشروعك ومفتاح **Publishable** في `index.html`.
4. ارفع الملفات على GitHub وفعّل **Pages** من الإعدادات.
5. في Supabase، من **Authentication → URL Configuration**، ضع رابط الموقع في **Site URL** و**Redirect URLs**.

### الأمان

- Row Level Security مفعّل على كل الجداول.
- الزائر يتعامل من خلال دوال محددة فقط.
- مفتاح `publishable` عام بطبيعته. **لا ترفع أبدًا** مفتاح `secret` أو `service_role` أو كلمة سر قاعدة البيانات.
- أي شخص معه لينك الصفحة يستطيع المشاركة فيها.

### المطلوب لاحقًا

- [ ] حدود لمنع العبث والإضافات المتكررة.
- [ ] تخزين الصور في Supabase Storage.
- [ ] دخول بجوجل أو خدمة إيميل خاصة.
- [ ] صيغة الدعاء للمتوفاة.
- [ ] مراجعة نص المصحف والأدعية قبل النشر العام.

### المصادر

- نص المصحف وخط حفص منسوبان إلى مجمع الملك فهد لطباعة المصحف الشريف، ومأخوذان من مستودع [quran-data-kfgqpc](https://github.com/thetruetruth/quran-data-kfgqpc). راجع شروط الاستخدام لدى المجمع.

---

نسألكم الدعاء لكل من كُتب اسمه هنا 🤍
