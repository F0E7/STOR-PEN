# مداد | Midad

متجر أقلام فاخرة بطابع سعودي، مع عارض ثلاثي الأبعاد تفاعلي. ملف HTML واحد بلا خطوات بناء.

A Saudi-inspired luxury pen store with an interactive 3D viewer. One HTML file, no build step.

> **تنبيه / Notice:** الدفع تجريبي. مايجمع بيانات بطاقات ولا تُنشأ طلبات حقيقية. / Checkout is a demo: no payment data is collected and no real orders are placed.

---

## العربية

### المزايا
- **عارض ثلاثي الأبعاد** (Three.js) لقلمين: **نجد** (حبر جاف بالضغط) و**الدرعية** (رولر بغطاء ومشبك).
- **تدوير بالسحب** أو بأسهم لوحة المفاتيح، وزر لسحب رأس القلم أو نزع الغطاء.
- **تخصيص مباشر:** ستة ألوان لنقش المينا، وثلاثة ألوان للجسم، ولونان للمعدن.
- **واجهة عربية أولاً** من اليمين لليسار مع زر للإنجليزية (يُحفظ الاختيار في المتصفح).
- **أسعار بالريال السعودي** مع تفصيل ضريبة القيمة المضافة 15٪، وشحن مجاني فوق 400 ر.س.
- **سلة** محفوظة في `localStorage` ومتزامنة بين التبويبات.
- **طلب تجريبي** بمناطق المملكة الـ13، مع التحقق من رقم الجوال (`05XXXXXXXX`) والعنوان الوطني المختصر.

### التشغيل
افتح `index.html` في المتصفح مباشرة. يحتاج الاتصال بالإنترنت لتحميل مكتبة three.js وخطوط Google.

للنشر على GitHub Pages: **Settings ← Pages ← Branch: `main` / `(root)`**.

### التعديل على المنتجات والأسعار
كل الإعدادات في أعلى وسم `<script>` داخل `index.html`:

| ما تريد تغييره | المتغير |
|---|---|
| الأسعار والمنتجات | `MODELS` |
| الألوان | `COLORS` و`BODIES` و`TRIMS` |
| حد الشحن المجاني ورسومه والضريبة | `CFG` |
| النصوص العربية والإنجليزية | `D.ar` و`D.en` |
| صور المنتج | `PHOTOS` (صور base64) |

> الأسعار والمواصفات والنصوص التسويقية الحالية **قيم مؤقتة**، استبدلها ببيانات منتجك الحقيقية.

### التحويل إلى متجر حقيقي
هذا الملف واجهة فقط. للبيع الفعلي تحتاج:
1. **خادماً** يحسب الأسعار ويحفظ الطلبات (لا تثق بأرقام المتصفح).
2. **بوابة دفع** تستضيف صفحة الدفع (مدى، Apple Pay، STC Pay، تمارا، تابي) حتى لا تلمس بيانات البطاقات.
3. **SKU ومخزوناً** لكل متغير، ورقم طلب يولّده الخادم.
4. تثبيت إصدار three.js مع `integrity` (SRI) أو تضمينه ضمن حزمة خاصة بك.

---

## English

### Features
- **3D viewer** (Three.js r128) for two pens: **Najd** (click ballpoint) and **Diriyah** (capped rollerball).
- **Drag or arrow-key rotation**, plus a toggle to retract the tip or uncap the pen.
- **Live customization:** six enamel pattern colors, three body finishes, two trim metals.
- **Arabic-first RTL UI** with an English switch (saved in the browser).
- **SAR pricing** with a 15% VAT breakdown and free shipping over SAR 400.
- **Cart** persisted in `localStorage` and synced across tabs.
- **Demo checkout** with Saudi regions, mobile (`05XXXXXXXX`) and short national address validation.

### Run
Open `index.html` in a browser. An internet connection is needed to load three.js and Google Fonts.

To deploy on GitHub Pages: **Settings → Pages → Branch: `main` / `(root)`**.

### Customize
All configuration sits at the top of the `<script>` block in `index.html`:

| To change | Variable |
|---|---|
| Products and prices | `MODELS` |
| Colors | `COLORS`, `BODIES`, `TRIMS` |
| Free-shipping threshold, fee, VAT | `CFG` |
| Arabic and English copy | `D.ar`, `D.en` |
| Product photos | `PHOTOS` (base64 images) |

> Current prices, specs and marketing copy are **placeholders**. Replace them with your real product data.

### Going live
This file is a front end only. To sell for real you need:
1. A **server** that computes prices and stores orders (never trust browser-side numbers).
2. A **payment gateway** with a hosted payment page (mada, Apple Pay, STC Pay, Tamara, Tabby) so card data never touches your site.
3. **SKUs and stock** per variant, and server-generated order numbers.
4. A pinned three.js version with `integrity` (SRI), or bundle it yourself.

---

Made with love by Eid · صُنع بحب من عيد
