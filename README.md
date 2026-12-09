# termux-panel-plus

**This is a separate fork/copy of [binamar/termux-panel](https://github.com/binamar/termux-panel)** (copied from commit `14df73a`, v0.7). It is not the original: the original stays stable on purpose.
هذا مشروع **منفصل (فورك)** من لوحة تيرمكس الأصلية، لتجربة أفكار جديدة دون المساس بها.

## الفروقات عن الأصل
| | الأصل | هذا الفورك |
|---|---|---|
| الملف | `panel.py` | `panel_plus.py` |
| المنفذ | 8765 | 8766 (يعملان معاً) |
| الإعدادات | `~/.config/termux-panel*.json` | `~/.config/termux-panel-plus*.json` (منفصلة، يلزم إعادة إدخال مفتاح Gemini) |
| إضافات | | `--book` و`--update` |

## التشغيل
```bash
pkg install python git poppler
git clone https://github.com/binamar/termux-panel-plus
cd termux-panel-plus && python panel_plus.py
```

## الواجهة
تبويب **📘 الكتب** في اللوحة: اختر ملف PDF من القائمة (تُبحث تلقائياً في التنزيلات والذاكرة) أو الصق مساره، ثم «ابدأ الاستخراج». يعرض التقدم مباشرة، والنتائج في `~/panel-books`.

## الأوامر الجديدة (نفس الميزات من سطر الأوامر)
- `python panel_plus.py --update`: يحدّث الفورك (git pull) ويعرض آخر نسخة.
- `python panel_plus.py --book كتاب.pdf [مجلد] [--ocr]`: يصنّف كل صفحة (نص / ممسوحة / رسم / فارغة)، ويستخرج النص إلى ملف MD والصور إلى مجلد `images`، ويكتب تقريراً. `--ocr` يشغّل tesseract على الصفحات الممسوحة (يحتاج `pkg install tesseract`، وحزمة العربية غير مؤكدة).
  الناتج في `~/panel-books/<اسم الكتاب>/`. والتصنيف تقديري.
