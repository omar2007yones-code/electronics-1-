# Electronics 1 — GitHub Pages & PWA Package

## خطوات الرفع على GitHub Pages (دقيقتين)
1. اعمل Repository جديد على GitHub (Public) وليكن اسمه `electronics-1`.
2. فك ضغط ملف `electronics_1_github_ready.zip` وارفع كل الملفات والمجلد `pdfs/` جوه الـ repo.
3. ادخل **Settings → Pages → Branch: `main` → `/ (root)` → Save**.
4. بعد دقيقة واحدة هتلاقي الرابط شغّال، وتقدر تفتحه من الموبايل وتدوس **Install / Add to Home Screen** هينزل كبرنامج كامل بأيقونة إلكترونيات، وكل الـ 5 PDFs هتنزل مباشرة.

## إزاي التحديث يوصل للناس تلقائي؟
الموقع شغّال بـ **Network-First Auto-Update Service Worker**:
- أي تعديل ترفعه على `index.html` بيوصل للناس أول ما يفتحوا البرنامج أو يرجعوا له من الخلفية تلقائياً بدون ما يمسحوا الكاش.
- لو غيّرت الأيقونات أو ملفات ثابتة، غيّر بس الرقم في أول سطر من `sw.js` (مثلاً `elec1-v2.0.1`) وارفع الملف، والتطبيق هيحدّث نفسه تلقائي عند كل المستخدمين.
