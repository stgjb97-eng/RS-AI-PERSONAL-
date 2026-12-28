# RS AI PERSONAL — ব্যক্তিগত সংস্করণ

এই কপি শুধু মালিকের জন্য আলাদা deployment তৈরির ভিত্তি। Public কপির ফাইলের সঙ্গে deploy বা database share করবেন না।

## নিরাপত্তার বর্তমান অবস্থা
- এই কপিতে মূল `admin.html` রাখা হয়েছে, কিন্তু এটিকে এখনই নিরাপদ personal admin panel ধরে নেওয়া যাবে না।
- `server.js`-এর বর্তমান `/api/chat` ও `/api/verify-key` endpoint-এ owner authentication নেই।
- `admin.html` একটি Google Apps Script URL-এ admin key পাঠায়; Apps Script-এর server-side key validation ও deployment access আলাদাভাবে যাচাই করতে হবে।
- `DEBUG_KEYSTORE.txt` এবং nested project ZIP ইচ্ছাকৃতভাবে বাদ দেওয়া হয়েছে। Signing keystore কখনো GitHub-এ commit করবেন না।
- ব্যক্তিগত সাইটে strong login, server-side owner authorization, private database, audit log, backup/rollback, CSRF/origin protections যোগ না করা পর্যন্ত এটি ইন্টারনেটে deploy করবেন না।

## লক্ষ্যভিত্তিক Personal Update Engine
1. Owner-only authentication (server-side session/token; browser-এ master secret নয়)।
2. Knowledge Base CRUD: facts, features, plans, prices, versioned revisions।
3. Function Registry: feature definitions and status; AI নিজে production code চালাতে পারবে না।
4. Code change proposals: AI patch তৈরি করবে; diff দেখাবে; tests/build চালাবে; owner approval ছাড়া deploy নয়।
5. Git branch + pull request based release; automatic backup and rollback।
6. Private persistent database (managed PostgreSQL/Supabase/Neon বা সমমানের) — hosting-এর ephemeral filesystem-এ স্থায়ী তথ্য রাখা যাবে না।

## Deploy নিষেধ
এটি একটি starter copy, production-ready self-modifying system নয়। আগে owner authentication ও persistent storage implement/test করতে হবে।
