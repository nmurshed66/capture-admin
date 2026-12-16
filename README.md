# Capture Tracker — মোবাইল অ্যাডমিন প্যানেল

## ১. প্যানেল অনলাইনে তোলা (একবারের কাজ)
`mobile` ফোল্ডারের সব ফাইল (index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png) যেকোনো ফ্রি স্ট্যাটিক হোস্টিংয়ে আপলোড করুন — যেমন GitHub Pages বা Netlify Drop। https:// ঠিকানা লাগবে।

## ২. ফোনে কানেক্ট করা
এক্সটেনশন আপডেট করার পর (২.১২৬) এক্সটেনশনের Options পেজ খুলুন (chrome://extensions → Details → Extension options)। "Mobile panel link" ঘরে হোস্টিংয়ের ঠিকানা বসিয়ে "Copy phone setup link" চাপুন। লিংকটা নিজেকে পাঠিয়ে ফোনে খুললেই প্যানেল নিজে থেকে কানেক্ট হবে। (লিংকে Sheet key আছে, তাই অন্যকে দেবেন না।)
ব্রাউজারের মেনু থেকে "Add to Home screen" দিলে অ্যাপের মতো খুলবে।

## ৩. ফোনে পুশ নোটিফিকেশন
ফোনে ফ্রি **ntfy** অ্যাপ ইনস্টল করুন, Options পেজে "Generate random topic" → Save, তারপর একই topic নামে ntfy অ্যাপে subscribe করুন। "Send test alert" দিয়ে পরীক্ষা করুন।
নোটিফিকেশন আসবে: নতুন Capture Ready প্রজেক্ট, আর Late হয়ে যাওয়া প্রজেক্ট।
