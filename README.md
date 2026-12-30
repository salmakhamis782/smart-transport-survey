# استبيان التنقّل الذكي — Smart Transport Survey

صفحة استبيان ثابتة (static) جاهزة للنشر على GitHub Pages وربطها بدومين من Hostinger.

## الملفات
- `index.html` — صفحة الاستبيان (عربي RTL، 11 سؤال، بتبعت الردود لـ Formspree).

---

## خطوة 1: تجميع الردود (Formspree)
الصفحة ثابتة فمينفعش تخزّن ردود لوحدها — بنستخدم **Formspree** (مجاني):

1. اعملي حساب على [formspree.io](https://formspree.io).
2. اعملي **New Form** وهتاخدي رابط شكله: `https://formspree.io/f/abcdwxyz`.
3. في `index.html` دوّري على السطر:
   ```js
   const FORM_ENDPOINT = "https://formspree.io/f/YOUR_FORM_ID";
   ```
   وغيّري `YOUR_FORM_ID` برقم الفورم بتاعك.
4. الردود هتوصلك على إيميلك + لوحة تحكم Formspree (تقدري تصدّريها Excel/CSV).

> بديل من غير Formspree: ممكن نخلّي الصفحة تفتح Google Form بدل كده — قوليلي لو تحبي.

---

## خطوة 2: النشر على GitHub Pages
1. اعملي repository جديدة على GitHub (مثلاً `smart-transport-survey`).
2. ارفعي ملفات الفولدر ده عليها (أو خلّي Claude يعمل `git push`).
3. من **Settings → Pages**: اختاري الـ branch (`main`) و `/root`، واحفظي.
4. هيطلعلك لينك شكله: `https://USERNAME.github.io/smart-transport-survey/`.

## خطوة 3: ربط دومين Hostinger (sk-group)
1. في مجلد المشروع، ضيفي ملف اسمه `CNAME` جواه اسم الدومين بالظبط (مثال: `survey.sk-group.com`).
2. على **Hostinger → DNS / Name Servers** للدومين:
   - **لو subdomain** (زي `survey.sk-group.com`): ضيفي **CNAME** record:
     - Name: `survey`
     - Points to: `USERNAME.github.io`
   - **لو الدومين الأساسي** (`sk-group.com`): ضيفي **4 A records** تشاور على:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
3. في GitHub **Settings → Pages → Custom domain**: اكتبي الدومين واحفظي، وفعّلي **Enforce HTTPS**.
4. الربط بياخد من دقايق لـ 24 ساعة.

> ملاحظة: Claude ماينفعش يدخل حساب Hostinger بتاعك، فخطوة الـ DNS دي بتعمليها بنفسك من لوحة تحكم Hostinger.
