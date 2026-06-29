# 🚀 Nexus ERP — دليل النشر على الإنتاج (Vercel / Netlify + Postgres)

دليل شامل لنشر النظام على Vercel أو Netlify مع قاعدة بيانات Postgres مدارة.

---

## 📋 المتطلبات قبل النشر

| المتطلب | الوصف |
|---------|-------|
| حساب GitHub | لرفع الكود (Vercel/Netlify يقرآن من Git) |
| حساب Supabase / Neon / Railway | لإنشاء قاعدة بيانات Postgres مجانية |
| حساب Vercel أو Netlify | لاستضافة التطبيق |

---

## 1️⃣ إعداد قاعدة بيانات Postgres

### الخيار A: Supabase (موصى به — مجاني حتى 500MB)

1. اذهب إلى https://supabase.com وأنشئ حساب
2. **New Project** → اختر اسماً ومنطقة (region) قريبة من مصر (eu-central-1 أو us-east-1)
3. انتظر دقيقة حتى يُنشأ المشروع
4. اذهب إلى **Project Settings → Database → Connection string**
5. انسخ **URI** بصيغة:
   ```
   postgresql://postgres.[ref]:[password]@aws-0-[region].pooler.supabase.com:6543/postgres?pgbouncer=true
   ```
6. احفظه في ملف آمن — ستحتاجه في الخطوة التالية

### الخيار B: Neon (مجاني حتى 3GB)

1. اذهب إلى https://neon.tech وأنشئ حساب
2. **New Project** → اختر region قريبة
3. انسخ **Connection string** من dashboard:
   ```
   postgresql://[user]:[pass]@ep-[id]-pooler.[region].aws.neon.tech/[db]?sslmode=require
   ```

### الخيار C: Railway (مجاني لـ 30 يوم)

1. https://railway.app → **New Project → Provision PostgreSQL**
2. من تبويب **Variables** انسخ `DATABASE_URL`

---

## 2️⃣ النشر على Vercel (الأسهل)

### الخطوة 1: ارفع الكود إلى GitHub

```bash
cd nexus-erp-egypt
git init
git add .
git commit -m "Initial commit: Nexus ERP"
git branch -M main
git remote add origin https://github.com/USERNAME/nexus-erp-egypt.git
git push -u origin main
```

### الخطوة 2: اربط Vercel بـ GitHub

1. اذهب إلى https://vercel.com → **Login with GitHub**
2. **Add New → Project** → اختر مستودع `nexus-erp-egypt`
3. سيكتشف Vercel أنه مشروع Next.js تلقائياً

### الخطوة 3: أضف متغيرات البيئة

في صفحة إعداد المشروع، انزل إلى **Environment Variables** وأضف:

| Key | Value |
|-----|-------|
| `DATABASE_URL` | postgresql://... (من Supabase/Neon) |
| `DIRECT_URL` | postgresql://... (نفس السابق لكن بدون `?pgbouncer=true` إن وُجد) |
| `AUTH_SECRET` | شغّل: `openssl rand -base64 32` |
| `NEXT_PUBLIC_APP_URL` | https://your-app.vercel.app |
| `AUTH_URL` | https://your-app.vercel.app |
| `PRISMA_SCHEMA_PATH` | prisma/schema.postgres.prisma |

### الخطوة 4: انقر Deploy

- سيشغّل Vercel: `npm install` → `npm run build`
- مدة البناء الأولى: ~3-5 دقائق
- ستحصل على رابط مثل: `https://nexus-erp-egypt-xxx.vercel.app`

### الخطوة 5: شغّل migrations على Postgres

من terminal محلي (مع DATABASE_URL = Postgres):

```bash
# تأكد أن .env.production يحتوي على DATABASE_URL = Postgres URL
npx prisma migrate deploy --schema=prisma/schema.postgres.prisma
npx prisma db seed --schema=prisma/schema.postgres.prisma
```

أو استخدم Vercel CLI:

```bash
npm i -g vercel
vercel login
vercel link  # اربط المشروع المحلي
vercel env pull .env.production  # اسحب متغيرات البيئة من Vercel
npx prisma migrate deploy --schema=prisma/schema.postgres.prisma
```

✅ **تم!** تطبيقك متاح على: `https://nexus-erp-egypt.vercel.app`

---

## 3️⃣ النشر على Netlify

### الخطوة 1: ثبّت @netlify/next adapter

```bash
cd nexus-erp-egypt
npm install -D @netlify/next
```

### الخطوة 2: ارفع إلى GitHub (نفس خطوات Vercel أعلاه)

### الخطوة 3: اربط Netlify بـ GitHub

1. https://app.netlify.com → **Login with GitHub**
2. **Add new site → Import an existing project**
3. اختر مستودع `nexus-erp-egypt`
4. إعدادات البناء (تُملأ تلقائياً من `netlify.toml`):
   - **Build command**: `npm run build`
   - **Publish directory**: `.next`

### الخطوة 4: أضف Environment Variables

في **Site settings → Environment variables** أضف نفس المتغيرات المذكورة في Vercel أعلاه.

### الخطوة 5: انقر Deploy

- مدة البناء: ~3-5 دقائق
- ستحصل على رابط: `https://[random-name].netlify.app`

### الخطوة 6: شغّل migrations (نفس خطوات Vercel)

---

## 4️⃣ اختيار المنطقة (Region)

لأداء أفضل في مصر، اختر منطقة قريبة جغرافياً:

| المنصة | المنطقة الموصى بها |
|--------|---------------------|
| Vercel | `sin1` (Singapore) أو `fra1` (Frankfurt) |
| Netlify | `eu-west-1` (Dublin) أو `us-east-1` |
| Supabase | `eu-central-1` (Frankfurt) أو `me-central-1` (UAE) |
| Neon | `aws-eu-central-1` |

---

## 5️⃣ نسخ احتياطي قاعدة البيانات

### نسخ احتياطي يومي (Supabase)

Supabase يعمل نسخاً احتياطية يومية تلقائياً في الخطة المجانية (تحتفظ بـ 7 أيام).

### نسخ احتياطي يدوي

```bash
# تصدير
pg_dump $DATABASE_URL > backup-$(date +%Y%m%d).sql

# استعادة
psql $DATABASE_URL < backup-20260629.sql
```

---

## 6️⃣ استكشاف الأخطاء

### خطأ: `PrismaClientInitializationError`

**السبب**: `DATABASE_URL` غير صحيح أو شبكة محظورة.

**الحل**:
1. تأكد أن URL يبدأ بـ `postgresql://` (وليس `file:`)
2. تأكد أن `?sslmode=require` موجود في نهاية URL
3. للـ Supabase pooler: استخدم port `6543` (وليس `5432`)

### خطأ: ` relation "User" does not exist`

**السبب**: migrations لم تُشغّل على Postgres.

**الحل**:
```bash
npx prisma migrate deploy --schema=prisma/schema.postgres.prisma
npx prisma db push --schema=prisma/schema.postgres.prisma --accept-data-loss
```

### خطأ: `Function timeout exceeded` (Netlify)

**السبب**: query أطول من 26 ثانية.

**الحل**:
1. أضف indexes على الأعمدة المستخدمة في `where` / `orderBy`
2. استخدم pagination (`take: 50`) في list endpoints
3. ارقِ إلى Netlify Pro لدالة أطول (60s)

### خطأ: `Module not found: @netlify/next`

**السبب**: لم تثبّت الـ adapter.

**الحل**:
```bash
npm install -D @netlify/next
```

---

## 7️⃣ مراقبة الأداء

### Vercel
- لوحة تحكم → **Analytics** (مجاني)
- **Logs** → Function logs في الوقت الفعلي

### Netlify
- لوحة تحكم → **Functions** → اضغط على أي دالة لرؤية logs
- **Analytics** (مدفوع)

### Postgres
- Supabase: **Logs** → Database queries
- Neon: **Monitoring** tab
- استخدم `EXPLAIN ANALYZE` لتحسين الـ slow queries

---

## 8️⃣ الترقية لـ Production Hardening

قبل الإطلاق الرسمي، راجع:

- [ ] تغيير جميع كلمات السر الافتراضية (`password123`)
- [ ] تفعيل 2FA على حساب Vercel/Netlify
- [ ] ضبط `AUTH_SECRET` بقيمة 32+ حرف عشوائي
- [ ] تفعيل HTTPS فقط (تلقائي في Vercel/Netlify)
- [ ] ضبط rate limiting على `/api/auth/login`
- [ ] تفعيل CSRF protection على forms
- [ ] مراجعة `.env` لا يحتوي على أسرار قبل الـ commit
- [ ] نسخ احتياطي تلقائي لقاعدة البيانات
- [ ] مراقبة uptime (UptimeRobot / BetterStack — مجاني)

---

## 📞 دعم المنصات

| المنصة | الدعم |
|--------|-------|
| Vercel | https://vercel.com/docs |
| Netlify | https://docs.netlify.com |
| Supabase | https://supabase.com/docs |
| Neon | https://neon.tech/docs |
| Prisma | https://www.prisma.io/docs |
