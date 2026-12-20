# Arabic Learning System

একটি বাংলা-ভিত্তিক, ব্যক্তিগত Arabic Learning Web App। GitHub Pages-এ সরাসরি প্রকাশ করা যাবে। কোনো build tool, framework, API key বা server প্রয়োজন নেই।

## কী কী আছে

- **Dashboard:** মোট শব্দ, সম্পন্ন পাঠ, আজকের রিভিউ ও শেখার দিনের হিসাব।
- **১০টি ধাপের পাঠক্রম:** শব্দ ও বাক্য, ضمائر, Ism-এর চিহ্ন, جملة اسمية, ماضي/مضارع, ১৪ সিগা, Root & Pattern, ই‘রাব, حروف الجرّ এবং প্রয়োগ।
- **নিজস্ব Vocabulary Bank:** হরকতসহ আরবি, বাংলা অর্থ, Root, শব্দের ধরন, উচ্চারণ, উদাহরণ বাক্য ও তার অনুবাদ যোগ করা যায়।
- **Spaced Review:** Again / Hard / Good / Easy রেটিং অনুযায়ী পরবর্তী রিভিউয়ের তারিখ নির্ধারিত হয়। এটি একটি সহজ SRS scheduling model; Anki-এর পূর্ণ algorithm নয়।
- **Root & Pattern Explorer:** ছয়টি প্রাথমিক Root-এর শব্দপরিবার।
- **১৪ সিগা:** চারটি নির্বাচিত فعل-এর ماضي ও مرفوع مضارع রূপ।
- **নাহু ও ই‘রাব:** সংক্ষিপ্ত ব্যাখ্যা ও উদাহরণ।
- **Dialogue Practice:** পাঁচটি দৈনন্দিন Dialogue; প্রতিটি বাক্যের বাংলা অর্থ ও Text-to-Speech বোতাম।
- **Reading & Listening:** তিনটি সহজ পাঠ; হরকত ও বাংলা অনুবাদ লুকিয়ে Active Recall করা যায়।
- **Quiz:** ১০টি মিশ্র প্রশ্ন, উত্তর ও ব্যাখ্যা।
- **Backup / Restore:** সব ব্যক্তিগত অগ্রগতি JSON-এ Export ও Import করা যায়।
- **Offline-friendly:** Service Worker দিয়ে আগে খোলা পেজ Cache হয়; HTTPS/localhost প্রয়োজন।

## কীভাবে পড়বে

প্রস্তাবিত দৈনিক ৪৫ মিনিট:

1. ৮ মিনিট — Anki-ধাঁচের Review (এই অ্যাপের Review পেজ)।
2. ১২ মিনিট — একটি Core Lesson / Grammar।
3. ১০ মিনিট — Reading ও Listening।
4. ৮ মিনিট — Dialogue শুনে Shadowing।
5. ৭ মিনিট — নিজে ৩–৫টি বাক্য বলা বা লেখা।

সপ্তাহে একদিন: ১০–১৫টি শেখা শব্দ ব্যবহার করে ছোট অনুচ্ছেদ লেখো এবং ২–৩ মিনিট নিজের কণ্ঠে বলো। সম্ভব হলে শিক্ষক/দক্ষ আরবি জানা কারও কাছ থেকে সংশোধন নাও।

## শেখার লক্ষ্য ও সীমা

এই সংস্করণের মূল পাঠক্রম Classical/Quranic Arabic-এর Grammar ও শব্দগঠনভিত্তি, সঙ্গে সহায়ক MSA Reading এবং সাধারণ Dialogue। এটি কুরআনের তাফসির, ফতোয়া, পূর্ণাঙ্গ আরবি অভিধান বা কথ্য উপভাষার কোর্স নয়। কুরআনের কোনো আয়াতের ব্যাখ্যা বা নির্দিষ্ট শব্দের ধর্মীয় অর্থ যাচাই করতে নির্ভরযোগ্য তাফসির/অভিধান ও যোগ্য শিক্ষকের সহায়তা নেবে।

Text-to-Speech ব্রাউজার ও ডিভাইসের Arabic Voice ব্যবহার করে। সব ডিভাইসে আরবি ভয়েস নাও থাকতে পারে বা উচ্চারণের মান একই নাও হতে পারে। এটি মাখরাজ যাচাই করে না।

## ডেটা ও গোপনীয়তা

- শেখার ডেটা একই ব্রাউজারের `localStorage`-এ থাকে।
- এটি কোনো সার্ভারে স্বয়ংক্রিয়ভাবে পাঠানো হয় না।
- অন্য ডিভাইসে ডেটা নিতে Settings → Backup Export করে JSON ফাইল Import করতে হবে।
- Browser data clear করলে Backup না থাকলে অগ্রগতি হারাতে পারো।
- GitHub Pages-এ প্রকাশ করলে ওয়েবপেজটি Public হবে; ব্যক্তিগত তথ্য বা সংবেদনশীল নোট সেখানে লিখবে না।

## লোকালি পরীক্ষা

`index.html` ডাবল-ক্লিক করে সাধারণভাবে অ্যাপ চালানো যাবে। তবে Service Worker / offline cache পরীক্ষা করতে localhost বা GitHub Pages ব্যবহার করো।

Python থাকলে ফোল্ডারের ভেতর:

```bash
python -m http.server 8000
```

তারপর ব্রাউজারে `http://localhost:8000` খোলো।

## GitHub Pages-এ প্রকাশ

### আলাদা Project Repository

1. GitHub-এ `arabic-learning-system` নামে একটি Public repository তৈরি করো।
2. এই ফোল্ডারের সব ফাইল repository-এর root-এ Upload করো: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg` এবং `README.md`।
3. Repository → **Settings → Pages** খোলো।
4. **Build and deployment**-এ Source হিসেবে **Deploy from a branch** নির্বাচন করো।
5. Branch `main` এবং Folder `/(root)` নির্বাচন করে Save করো।
6. প্রকাশিত ঠিকানা সাধারণত হবে `https://YOUR-USERNAME.github.io/arabic-learning-system/`।

### আগে থেকে থাকা User Site Repository-তে

তোমার `username.github.io` repository-তে `arabic-learning-system` নামে একটি Folder তৈরি করে ফাইলগুলো সেখানে রাখলে Project subpath-এ চালানো যাবে। তবে `sw.js`-এর cache scope ও manifest path একই ফোল্ডারের মধ্যে থাকবে।

GitHub Pages-এর নির্দেশনা: <https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site>

## ভবিষ্যতে যোগ করার মতো ফিচার

- আলাদা Qur'anic Vocabulary track ও আয়াত-ভিত্তিক Root study (বিশ্বস্ত ডেটাসোর্সসহ)।
- Audio file upload এবং নিজের উচ্চারণ রেকর্ডিং।
- আরও فعل-এর পূর্ণ ১৪ সিগা, أمر/نهي, اسم الفاعل/المفعول-এর অনুশীলন।
- User-created lesson editor এবং CSV Import।
- Teacher review workflow ও cloud sync (এর জন্য backend/authentication প্রয়োজন হবে)।

