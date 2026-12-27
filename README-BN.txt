Dr. Drive 3D - Android Studio project

এই ফোল্ডারটি Android Studio-তে Open করে Gradle Sync দিন। Android SDK Platform 35 এবং Android Gradle Plugin 8.7.3 ডাউনলোড/ইনস্টল লাগতে পারে।

APK তৈরি:
Build > Build Bundle(s) / APK(s) > Build APK(s)

Play Store AAB:
Build > Generate Signed Bundle / APK > Android App Bundle
তারপর নিজের release keystore তৈরি করে নিরাপদে রাখবেন।

গুরুত্বপূর্ণ:
- গেমের মূল index.html অপরিবর্তিতভাবে assets-এ রাখা হয়েছে।
- HTML-এ Tailwind CSS, Three.js এবং Google Fonts অনলাইন CDN থেকে লোড হয়; তাই প্রথমবার চালাতে ইন্টারনেট লাগবে।
- package/application ID: com.pranto.drdrive3d (Play Store-এ প্রকাশের আগে প্রয়োজনমতো বদলাবেন)।
- এটি source project, compiled APK নয়। এই build environment-এ Android SDK/Gradle নেই, তাই এখানে APK compile করা সম্ভব হয়নি।

GitHub দিয়ে APK build (কম্পিউটার ছাড়াও করা যায়, তবে GitHub account লাগবে):
1. ZIP extract করে পুরো project GitHub-এ নতুন repository হিসেবে upload করুন।
2. Repository-এর Actions tab খুলুন।
3. “Build Dr. Drive 3D APK” workflow নির্বাচন করে Run workflow চাপুন।
4. Build সফল হলে নিচের Artifacts থেকে Dr-Drive-3D-debug-apk ডাউনলোড করুন।
5. ZIP extract করলে app-debug.apk পাবেন। এটি testing/debug APK; Play Store release-এর জন্য signed AAB আলাদাভাবে তৈরি করতে হবে।
