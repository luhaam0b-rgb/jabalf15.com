# 🚀 دليل نشر jabalf15.com على Vercel

## هيكل المشروع:
```
jabalf15-vercel/
├── index.html       ← الموقع (صفر مفاتيح مكشوفة)
├── vercel.json      ← إعدادات Vercel
└── api/
    └── ai.js        ← Backend آمن (Serverless Function)
```

## خطوات النشر:

### 1️⃣ ارفع المشروع على GitHub
- أنشئ Repository جديد (مثلاً: jabalf15-website)
- ارفع الملفات الثلاثة (index.html + vercel.json + api/ai.js)

### 2️⃣ انشر على Vercel
- اذهب إلى: https://vercel.com
- سجّل دخول بحساب GitHub
- اضغط "Add New Project"
- اختر الـ Repository اللي رفعته
- اضغط "Deploy"

### 3️⃣ أضف مفتاح Grok API (الأهم!)
- في لوحة Vercel → مشروعك → Settings → Environment Variables
- اضغط "Add New"
- Name: GROK_API_KEY
- Value: مفتاحك (مثل: xai-XXXXXXXXXX)
- اضغط Save
- ⚠️ بعدها اضغط "Redeploy" من تاب Deployments

### 4️⃣ اربط النطاق jabalf15.com
- في Vercel → مشروعك → Settings → Domains
- أدخل: jabalf15.com
- Vercel راح يعطيك إعدادات DNS
- روح لمزود النطاق (مثلاً GoDaddy / Namecheap)
- أضف السجلات:
  * A Record → 76.76.21.21
  * CNAME → cname.vercel-dns.com
- انتظر 5-30 دقيقة للتفعيل
- HTTPS تلقائي ومجاني!

## ✅ النتيجة:
- jabalf15.com يعمل بـ 12 أداة ذكاء اصطناعي + شات
- مفتاح API آمن 100% في الـ backend
- لا أحد يقدر يسرقه
