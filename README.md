# Dream Fitness Gym — سيستم الأونلاين ومتابعة العملاء

تطبيق ويب عربي RTL كامل بهوية Dream Fitness Gym (دمرو، المحلة الكبرى — واتساب 01068252544)،
مبني بأسلوب أصلي مستوحى وظيفياً من دراسة السوق المسجلة في Google Sheet، بدون نسخ كود أو محتوى من أي موقع.

## التشغيل المحلي (localhost)
المتطلبات: Node.js إصدار 22 أو أحدث فقط — بدون أي مكتبات خارجية.

```bash
cd dream-fitness-system
node server.js
# افتح http://localhost:8787
```

- أول دخول: `admin@dreamfitness.local` / `admin123` — **غيّر كلمة السر فوراً** (أو شغّل بـ `ADMIN_PASS=كلمة_قوية node server.js` قبل أول تشغيل).
- قاعدة البيانات ملف SQLite واحد `data.db` يُنشأ تلقائياً (Schema متوافقة مع Cloudflare D1 في `schema.sql`).
- زر «بيانات تجريبية» في لوحة النهارده يضيف عميلاً/ليد/دفعة/تشيك إن موسومة «تجريبي» للاختبار فقط.
- الاختبار العملي الكامل: `node test/e2e.js` (25 فحصاً: رحلة ليد→دفع→أونبوردينج→تشيك إن أحمر→أوتوميشن→بورتال + صلاحيات).

## الأقسام
لوحة النهارده (أولويات اليوم) • حضور الجيم • تشيك إن أسبوعي بفرز أحمر/أصفر/أخضر • رسايل عملاء •
صادرة باعتماد بشري (لا إرسال واتساب تلقائي أبداً؛ الاعتماد يفتح wa.me للإرسال اليدوي) • مدفوعات ومراجعة إيصال •
ليدز كانبان • أونبوردينج • عملاء وملف عميل وبورتال برابط خاص • برامج ومكتبة تمارين ببدائل •
خطط أكل مصرية ببدائل • ردود جاهزة بمتغيرات • تقارير • أوتوميشن بقواعد (غياب/تجديد/أحمر) باعتماد •
فريق وأدوار (owner/coach/admin/sales) • أجهزة وصيانة • InBody وقياسات • مهام مشاكل بمالك وموعد •
إعدادات هوية وباقات ومواعيد وخصوصية النساء • صفحة بيع/تسجيل عامة • تصدير JSON.

البيانات الافتراضية: باقات رجال 350 وسليمينج 450، نساء 350/450، يومي 30/40، InBody أول مرة مجاناً ثم 50،
رجال 3ع–1ص، نساء سبت/اتنين/أربع 11:30–2:30 وأحد/تلات/خميس 9:30–1، الجمعة إجازة، كاميرات مغلقة وقت النساء.

## الأمان
تسجيل دخول بجلسات HttpOnly، كلمات سر مهشّرة scrypt، صلاحيات حسب الدور (المدفوعات للمالك/الإداري،
الحذف للمالك، البرامج والأكل للمالك/الكوتش)، بورتال العميل برابط خاص عشوائي، لا بيانات حقيقية مضمّنة.

## نسخة Cloudflare Workers (جاهزة للنشر)
`cloudflare/worker.js` هي نفس الـ API والواجهة العربية، لكن على Cloudflare Workers:
قاعدة D1 عبر binding باسم `DB`، والواجهة من `public/` عبر Assets binding،
الجلسات محفوظة في جدول `sessions` في D1، وكلمات السر PBKDF2-SHA256 عبر WebCrypto
(scrypt غير متاح في Workers — لذلك نسخة Cloudflare تبدأ بقاعدة جديدة ولا تنقل كلمات سر النسخة المحلية).

اختبار محلي بدون حساب Cloudflare:
```bash
node test/worker-sim.js          # محاكاة D1 فوق SQLite: 21 فحصاً
cd cloudflare
npx wrangler d1 execute dream-fitness --local --file=../schema.sql
npx wrangler dev --local         # http://127.0.0.1:8787
```

## خطوات النشر أونلاين بالضبط
1. أكّد إيميل حساب Cloudflare من رسالة التحقق، ثم سجّل دخول Wrangler:
   `cd cloudflare && npx wrangler login`
2. أنشئ قاعدة D1 وانسخ `database_id` الناتج مكان `REPLACE_AFTER_CREATING_D1` في `cloudflare/wrangler.toml`:
   `npx wrangler d1 create dream-fitness`
3. طبّق الجداول على القاعدة الحقيقية:
   `npx wrangler d1 execute dream-fitness --remote --file=../schema.sql`
4. عيّن كلمة سر مدير قوية قبل أول تشغيل (تُستخدم مرة واحدة عند بذرة أول مستخدم):
   `npx wrangler secret put ADMIN_PASS`
5. انشر: `npx wrangler deploy` — الرابط يكون `https://dream-fitness-system.<subdomain>.workers.dev`
6. اختبر أونلاين: افتح الرابط، سجّل دخول `admin@dreamfitness.local` بكلمة السر اللي عيّنتها،
   جرّب زر البيانات التجريبية والبورتال والأوتوميشن، ثم احذف البيانات التجريبية قبل الاستخدام الحقيقي.
7. ارفع المجلد إلى GitHub (حساب cpmahmoud94) — `data.db` و`.wrangler/` مستثنيان في `.gitignore` —
   واربط Workers بالريبو من لوحة Cloudflare لو عايز نشراً تلقائياً مع كل تحديث.
8. قبل الإطلاق: نسخ احتياطي دوري (تصدير JSON من اللوحة)، ومراجعة صلاحيات الفريق.

## الملفات
- `server.js` — نسخة Node المحلية (localhost)
- `cloudflare/worker.js` — نسخة Cloudflare Workers + D1 (نفس الـ API)
- `cloudflare/wrangler.toml` — إعداد النشر (Worker + Assets + D1 binding `DB`)
- `public/index.html` — الواجهة العربية RTL كاملة (متجاوبة مع الموبايل)
- `schema.sql` — جداول SQLite/D1 (18 جدولاً منها `sessions`)
- `test/e2e.js` — اختبار قبول النسخة المحلية (25 فحصاً)
- `test/worker-sim.js` — اختبار محاكاة D1 لنسخة Workers (21 فحصاً)
