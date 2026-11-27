# مكتبة humanize للغة APL

كلمات عربية للغة APL تلف humanize, humanize.filesize, humanize.i18n, humanize.lists, humanize.number, humanize.time.

## التثبيت

```
عمار مكتبة تحميل humanize
```

أو من داخل مشروعك:

```apl
استورد humanize
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها humanize، humanize.filesize، humanize.i18n، humanize.lists، humanize.number، humanize.time، فلازم تكون متسطبة:

```
pip install humanize humanize.filesize humanize.i18n humanize.lists humanize.number humanize.time
```

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `هيومنايز_تعريب_ثاوساندس_سيباراتور` | `humanize.i18n.thousands_separator` | دالة |
| `هيومنايز_تعريب_جلب_ترجمة` | `humanize.i18n.get_translation` | دالة |
| `هيومنايز_تعريب_ديسيمال_سيباراتور` | `humanize.i18n.decimal_separator` | دالة |
| `هيومنايز_تعريب_عطّل` | `humanize.i18n.deactivate` | دالة |
| `هيومنايز_تعريب_فعّل` | `humanize.i18n.activate` | دالة |
| `هيومنايز_حجم_ملف_حجم_طبيعي` | `humanize.filesize.naturalsize` | دالة |
| `هيومنايز_رقم_ترتيبي` | `humanize.number.ordinal` | دالة |
| `هيومنايز_رقم_رقم_صحفي` | `humanize.number.apnumber` | دالة |
| `هيومنايز_رقم_رقم_كلمات` | `humanize.number.intword` | دالة |
| `هيومنايز_رقم_علمي` | `humanize.number.scientific` | دالة |
| `هيومنايز_رقم_فواصل_أرقام` | `humanize.number.intcomma` | دالة |
| `هيومنايز_رقم_قيّد` | `humanize.number.clamp` | دالة |
| `هيومنايز_رقم_كسري` | `humanize.number.fractional` | دالة |
| `هيومنايز_رقم_متري` | `humanize.number.metric` | دالة |
| `هيومنايز_ليستس_طبيعي_قائمة` | `humanize.lists.natural_list` | دالة |
| `هيومنايز_وقت_تاريخ_طبيعي` | `humanize.time.naturaldate` | دالة |
| `هيومنايز_وقت_فرق_دقيق` | `humanize.time.precisedelta` | دالة |
| `هيومنايز_وقت_فرق_طبيعي` | `humanize.time.naturaldelta` | دالة |
| `هيومنايز_وقت_وقت_طبيعي` | `humanize.time.naturaltime` | دالة |
| `هيومنايز_وقت_ونيت` | `humanize.time.Unit` | دالة |
| `هيومنايز_وقت_يوم_طبيعي` | `humanize.time.naturalday` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `humanize_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي humanize، humanize.filesize، humanize.i18n، humanize.lists، humanize.number، humanize.time، والحقوق هناك لأصحابها وبرخصتهم الأصلية. الملف ده مجرد واجهة عربية حواليها.
