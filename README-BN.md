# MyTasbeeh — শুধু অ্যান্ড্রয়েড ফোন দিয়ে ফ্রিতে APK

কোনো সফটওয়্যার কিনতে বা কোড লিখতে হবে না। Chrome ব্রাউজার ব্যবহার করুন।
(GitHub-এর কোনো বাটন না পেলে Chrome মেনু ⋮ → **Desktop site** চালু করুন।)

## ধাপ ১: রিপোজিটরি তৈরি
1. https://github.com/signup থেকে ফ্রি অ্যাকাউন্ট খুলুন।
2. **+ → New repository** চাপুন, নাম দিন `mytasbeeh-android`, **Private** বেছে নিন, **Add a README file**-এ টিক দিন, তারপর **Create repository**।

## ধাপ ২: ZIP আপলোড (Extract করতে হবে না)
**Add file → Upload files → choose your files** থেকে `MyTasbeeh-GitHub.zip` বাছুন, তারপর **Commit changes**।

## ধাপ ৩: workflow ফাইল যোগ করা (একবারই)
1. ফোনের Files অ্যাপে ZIP-এর একটি কপি খুলুন, অথবা আলাদা দেওয়া `build-android.yml` ফাইলটি নিন। ফাইলটি খুলে **সব লেখা কপি** করুন।
2. GitHub-এ **Add file → Create new file** চাপুন।
3. ফাইলের নামের ঘরে হুবহু লিখুন: `.github/workflows/build-android.yml`
4. নিচের বড় ঘরে Paste করে **Commit changes** চাপুন।

(যদি ZIP-এর সব ফাইল ফোল্ডারসহ আগেই আপলোড করতে পারেন, তাহলে ধাপ ২ ও ৩ লাগবে না।)

## ধাপ ৪: APK বানানো
1. **Actions** ট্যাবে যান। Enable করতে বললে করুন।
2. **Build MyTasbeeh Android APK → Run workflow → Run workflow**।
3. সবুজ ✅ আসা পর্যন্ত অপেক্ষা করুন (সাধারণত কয়েক মিনিট)।

## ধাপ ৫: ডাউনলোড ও ইনস্টল
1. সফল run-টি খুলে নিচের **Artifacts** থেকে `MyTasbeeh-debug-apk` ডাউনলোড করুন।
2. ডাউনলোড হওয়া ZIP Extract করে `app-debug.apk` খুলুন।
3. চাইলে **Install unknown apps** অনুমতি দিন, তারপর Install করুন।

## Offline PWA (ঐচ্ছিক)
PWA ইনস্টল করতে একটি HTTPS ঠিকানা লাগে। GitHub Pages ফ্রি, তবে ফ্রি অ্যাকাউন্টে রিপোজিটরি **Public** হতে হয়।
1. **Settings → Pages → Source: GitHub Actions** বেছে নিন।
2. **Run workflow**-এর সময় **Also publish the Offline PWA**-তে টিক দিন।
3. পাওয়া লিংকটি Chrome-এ খুলে **⋮ → Install app / Add to Home screen**। একবার লোড হলে অফলাইনেও চলবে।

APK-এর জন্য PWA বা কোনো সার্ভার লাগে না।

## জরুরি তথ্য
- **পুরোনো ডেটা:** ওয়েবসাইটের কাউন্টার নিজে থেকে অ্যাপে আসবে না। ওয়েবসাইটে **Export** করে লেখাটি কপি করুন, অ্যাপে **Import**-এ Paste করুন।
- অ্যাপ আনইনস্টল করলে ডেটা মুছে যায়, তাই মাঝে মাঝে ব্যাকআপ রাখুন।
- এটি **debug APK**, ব্যক্তিগত ব্যবহারের জন্য। Play Store-এ দেওয়া যাবে না।
- `android/app/debug.keystore` একটি পরীক্ষামূলক signing key। এটি থাকায় নতুন APK পুরোনোটির উপর ইনস্টল হয়। রিপোজিটরি Public হলে অন্যরাও এই key পাবে।
- build লাল ❌ হলে ব্যর্থ ধাপটির লেখার স্ক্রিনশট নিয়ে সাহায্য চান।
