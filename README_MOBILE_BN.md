# AL ZAHRA PERSONAL PLANNER — মোবাইল দিয়ে APK তৈরির নির্দেশনা

## গুরুত্বপূর্ণ
এই ZIP-এ Android Studio প্রজেক্টের প্রাথমিক সংস্করণ এবং GitHub Actions দিয়ে ক্লাউডে Debug APK তৈরির workflow আছে। এটি এখনো পূর্ণাঙ্গ প্রোডাকশন অ্যাপ নয়। বর্তমানে ১২টি মডিউলের হোম স্ক্রিন ও My Tasks-এর অস্থায়ী ডেমো আছে; স্থায়ী ডেটা সংরক্ষণ, PIN/ফিঙ্গারপ্রিন্ট, ব্যাকআপ, রিমাইন্ডার এবং বাকি মডিউলের পূর্ণ ফর্ম এখনো যোগ করা হয়নি।

## শুধু Android মোবাইল দিয়ে APK তৈরি
১. ZIP ফাইলটি ডাউনলোড করে Extract করুন।
২. Chrome-এ https://github.com খুলে নিজের অ্যাকাউন্টে Sign in করুন (অ্যাকাউন্ট না থাকলে তৈরি করুন)।
৩. `New repository` চাপুন। নাম দিন `al-zahra-personal-planner`। চাইলে Private রাখুন। Create repository চাপুন।
৪. নতুন repository-তে `Add file` → `Upload files` নির্বাচন করে ZIP Extract করা ফোল্ডারের ভেতরের সব ফাইল ও `.github` ফোল্ডার আপলোড করুন। শুধু ZIP ফাইল আপলোড করবেন না।
৫. Upload শেষে `Commit changes` চাপুন।
৬. Repository-র `Actions` ট্যাবে যান। `Build AL ZAHRA APK` workflow নির্বাচন করে `Run workflow` চাপুন।
৭. Build শেষ হলে workflow run খুলুন। নিচে `Artifacts` থেকে `AL-ZAHRA-PERSONAL-PLANNER-APK` ডাউনলোড করুন।
৮. ZIP artifact Extract করুন। `app-debug.apk` ফাইলটি খুলে Android-এর ইনস্টল নির্দেশনা অনুসরণ করুন।

## নিরাপত্তা
- APK-টি Debug build; Play Store/production release নয়।
- GitHub repository Private রাখার পরামর্শ দেওয়া হচ্ছে, কারণ সোর্স কোড আপনার ব্যক্তিগত প্রকল্প।
- অজানা ওয়েবসাইট থেকে APK ডাউনলোড করবেন না।
