# مركز المدفأة — إدارة التوصيل

نظام داخلي لإدارة التوصيل والتركيب. المشروع في مرحلة التأسيس، ولم يكتمل التحقق منه باستخدام Supabase حقيقي بعد.

## التشغيل المحلي

يتطلب Node.js وpnpm. من هذا المجلد نفّذ `pnpm install --frozen-lockfile` ثم انسخ `.env.example` إلى `.env.local` وأكمل القيم. شغّل `pnpm dev`، وافتح العنوان الذي يظهر في الطرفية. شغّل `pnpm lint` و`pnpm typecheck` و`pnpm test` و`pnpm build` للفحص. ويمكن تشغيل `./scripts/test-postgres.sh` باستخدام Docker لاختبار الهجرة وعزل الأدوار على قاعدة محلية مؤقتة بمحاكاة واجهات Auth وStorage الأساسية.

المتغيرات المطلوبة هي `NEXT_PUBLIC_SUPABASE_URL` لعنوان المشروع، و`NEXT_PUBLIC_SUPABASE_ANON_KEY` للمفتاح العام، و`SUPABASE_SERVICE_ROLE_KEY` للمفتاح السري على الخادم فقط، و`NEXT_PUBLIC_APP_URL` لعنوان التطبيق المعتمد في روابط البريد. في Vercel اضبطها في إعدادات المشروع لكل بيئة. لا تضع مفتاح الخدمة في مستودع الشيفرة أو متغير يبدأ بـ `NEXT_PUBLIC_`.

## إعداد Supabase

1. استخدم مشروع Supabase مخصصًا، وراجع ملف `supabase/migrations/202612130001_foundation.sql` قبل تطبيقه عبر SQL Editor أو Supabase CLI. لم تُختبر الهجرة بعد على مشروع فعلي.
2. في Authentication عطّل التسجيل العام، واضبط Site URL وRedirect URLs بحيث تسمح بعنوان التطبيق ومسار `/auth/callback`. فعّل SMTP ملائمًا للإنتاج.
3. عدّل قوالب Invite user وReset password في Supabase لاستخدام رابط التطبيق بالصيغة التالية، مع متغيرات قالب Supabase المناسبة لكل رسالة. تحقق من عمل الرسالتين بعد الإعداد.

   `https://YOUR-APP/auth/callback?token_hash={{ .TokenHash }}&type=invite`

   للاستعادة استبدل `invite` بـ `recovery`. لا تستخدم عنوان التطبيق القادم من طلب العميل في إعدادات البريد.
4. أنشئ أول مستخدم مدير من لوحة Authentication في Supabase بطريقة آمنة، واضبط بريده المؤكد. ثم من SQL Editor الخاص بالمشروع، وبعد استبدال القيم المثال بقيم المدير، نفّذ مرة واحدة:

```sql
insert into public.profiles (id, full_name, email, phone, role, is_active)
select id, 'اسم المدير', email, '0500000000', 'manager', true
from auth.users where email = 'manager@example.com';
```

تأكد من إنشاء صف واحد ومطابقته للمستخدم المقصود. أنشئ حسابات بقية المستخدمين من صفحة الموظفين. كلمة مرور قاعدة البيانات ليست مفتاح Supabase العام أو مفتاح الخدمة.

## القيود الحالية

لم يُنفّذ رفع الفواتير أو استخراجها أو توزيع الشحنات أو تحديثها، ولا الإشعارات الفورية والتقارير. بيانات Supabase الفعلية ضرورية لاختبار الدعوات، والاستعادة، وRLS، وتطبيق الهجرة. لا يُنصح بالنشر للإنتاج قبل استكمال الاختبارات الأمنية والتكاملية المذكورة في `docs/SECURITY.md`.

## النشر على Vercel

عند استيراد المستودع، اضبط Root Directory على `ksafireplace-app`. راجع [دليل النشر](docs/VERCEL_DEPLOYMENT.md) لمتغيرات البيئة وإعداد Supabase والتحقق بعد النشر. لم تُختبر النسخة بعد على حساب Vercel أو مشروع Supabase مستضاف.

انظر `docs/` لتفاصيل المخطط والقرارات وخارطة الطريق.
