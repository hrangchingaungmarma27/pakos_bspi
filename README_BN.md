# PAKOS Website — সেটআপ ও ফ্রি হোস্টিং গাইড

এটি React + Vite + Firebase ভিত্তিক responsive ওয়েবসাইট। Firebase-এর Spark (free) plan দিয়ে শুরু করা যায়। Google-এ index হওয়া নিশ্চিত নয়; sitemap, Search Console এবং public crawlable content দিয়ে index হওয়ার সুযোগ তৈরি করতে হবে।

## ১) প্রয়োজনীয় সফটওয়্যার
- Node.js LTS
- একটি Google account
- Firebase account: https://console.firebase.google.com/

## ২) Firebase সেটআপ
1. Firebase Console-এ নতুন project তৈরি করো, নাম `pakos-bspi` বা পছন্দমতো।
2. Authentication → Sign-in method → Email/Password চালু করো।
3. Firestore Database তৈরি করো (production mode)।
4. Project settings → Your apps → Web app যোগ করে Firebase config কপি করো।
5. `src/firebase.js`-এর `YOUR_...` মানগুলো নিজের config দিয়ে বদলাও।
6. Firestore Rules-এ `firestore.rules` ফাইলের নিয়মগুলো publish করো।

## ৩) প্রথম Admin তৈরি
1. Authentication → Users থেকে নিজের Admin email/password দিয়ে user তৈরি করো।
2. Authentication user-এর UID কপি করো।
3. Firestore-এ `admins` নামে collection তৈরি করো।
4. Document ID হিসেবে ওই UID বসাও; field হিসেবে `role` = `admin` যোগ করো।
5. এই UID-যুক্ত account-ই admin dashboard-এ লগইন করতে পারবে। অন্য কাউকে admin করতে হলে তার UID-ও `admins` collection-এ যোগ করতে হবে।

## ৪) Facebook পেইজ লিংক
`src/main.jsx`-এর শুরুতে `SOCIAL` constant-এ PAKOS Facebook page এবং Admission Facebook page-এর আসল URL বসাও। এখন placeholder URL আছে।

## ৫) লোকাল কম্পিউটারে চালানো
টার্মিনাল/Command Prompt-এ project folder-এ গিয়ে:

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
```

## ৬) Firebase Hosting-এ ফ্রি প্রকাশ
```bash
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy
```
`firebase use --add`-এ তোমার Firebase project নির্বাচন করবে। Hosting ও Firestore rules deploy হবে। Firebase Spark plan-এর সীমা আছে; traffic বা storage বাড়লে usage ও billing policy দেখে নিও।

## ৭) Google Search-এ আনার ধাপ
- Hosting deploy করার পর Search Console: https://search.google.com/search-console/ এ domain/property যোগ করো।
- Domain verify করে homepage URL inspection → Request indexing করো।
- নিজের domain ব্যবহার করলে `public/sitemap.xml` এবং `public/robots.txt`-এ domain বসিয়ে deploy করো।
- Google-এ দেখা দিতে কয়েক দিন/সপ্তাহ লাগতে পারে; ranking বা indexing নিশ্চিত নয়।

## গুরুত্বপূর্ণ নিরাপত্তা ও অসম্পূর্ণতা
- Public member directory-তে সদস্যের নাম/ব্যাচ দেখায়। ফোন, ঠিকানা, রক্তের গ্রুপ বা অন্য ব্যক্তিগত তথ্য অনুমতি ছাড়া প্রকাশ কোরো না।
- Firestore rules-এ `dues`, `loans`, `repayments` admin-only রাখা হয়েছে।
- Admin panel থেকে সদস্য যোগ/মুছে ফেলা, ইভেন্ট প্রকাশ, মাসিক চাঁদা রেকর্ড, ঋণ রেকর্ড এবং ঋণ পরিশোধ রেকর্ড করা যায়। ঋণের বকেয়া স্বয়ংক্রিয়ভাবে আপডেট হয়। চালুর আগে বাস্তব ডেটা দিয়ে পরীক্ষা করো এবং নিয়মিত Firestore backup রাখো।
- `SOCIAL` links, Firebase config এবং প্রতিষ্ঠানের আসল তথ্য বসানো বাধ্যতামূলক।
