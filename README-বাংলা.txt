আসাদ টেলিকম v2 — প্রাথমিক নিরাপদ কাঠামো

এই সংস্করণে বাংলা মোবাইল/কম্পিউটার উপযোগী অ্যাডমিন লগইন, ড্যাশবোর্ড, Supabase Auth, সার্ভার-সাইড অ্যাডমিন যাচাই এবং লেনদেনের তালিকা দেখার ব্যবস্থা আছে।

গুরুত্বপূর্ণ: এটি এখনো লাইভ রিচার্জ অ্যাপ নয়। Flexiload/Supayo-এর যাচাইকৃত API ডকুমেন্টেশন ও অনুমোদন না পাওয়া পর্যন্ত কোনো রিচার্জ পাঠানো হবে না।

সেটআপ:
1. Supabase SQL Editor-এ schema.sql চালান।
2. public/config.js-এ Supabase URL এবং Publishable Key বসান। Secret Key কখনো এখানে দেবেন না।
3. Vercel Project Settings > Environment Variables-এ যোগ করুন:
   SUPABASE_URL = https://inykqxugqwiwoajcnhxb.supabase.co
   SUPABASE_SECRET_KEY = নতুন Secret Key (শুধু Vercel-এ)
   ADMIN_USER_ID = আপনার Auth User UUID
4. package.json-এর dependencies ইনস্টল করে GitHub বা Vercel CLI দিয়ে deploy করুন।
5. Deploy-এর পর নতুন করে redeploy করুন।

নিরাপত্তা: আগের চ্যাটে প্রকাশিত Secret Key ব্যবহার করবেন না; সেটি revoke করে নতুন Secret Key বানিয়ে শুধু Vercel-এ রাখুন।
Vercel Drop দিয়ে serverless API চালু হবে না; GitHub সংযোগ বা Vercel CLI deploy প্রয়োজন।
