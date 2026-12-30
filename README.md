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

## خطوة 2: النشر على GitHub Pages — ✅ تمّت
- Repo: https://github.com/salmakhamis782/smart-transport-survey
- Pages متفعّلة على branch `main` / `root`.
- لينك GitHub المؤقت: `https://salmakhamis782.github.io/smart-transport-survey/`
- ملف `CNAME` موجود وفيه `sk-group.tech`.

## خطوة 3: ربط دومين Hostinger — الدومين: sk-group.tech
الدومين أساسي (apex)، فلازم **4 A records**. على **Hostinger → Domains → DNS / Name Servers** لـ `sk-group.tech`:

| Type | Name/Host | Points to | TTL |
| --- | --- | --- | --- |
| A | @ | 185.199.108.153 | Auto |
| A | @ | 185.199.109.153 | Auto |
| A | @ | 185.199.110.153 | Auto |
| A | @ | 185.199.111.153 | Auto |

(اختياري للـ www): A record أو CNAME من `www` يشاور على `salmakhamis782.github.io`.

بعد ما الـ DNS يشتغل (دقايق لـ 24 ساعة): روحي GitHub **Settings → Pages** وفعّلي **Enforce HTTPS**.

> ملاحظة: Claude ماينفعش يدخل حساب Hostinger بتاعك، فخطوة الـ DNS دي بتعمليها بنفسك.

## ⚠️ مهم: تفعيل تجميع الردود
لسه لازم تحطي رقم Formspree في `index.html` (السطر `YOUR_FORM_ID`) — من غيره الفورم هيفتح بس مش هيجمّع ردود. (راجعي خطوة 1).
