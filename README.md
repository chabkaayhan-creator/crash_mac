# کراش مک — نسخه مستقل (Firebase) + پوسته اندروید

## ۱) ساخت Firebase (رایگان)
1. در console.firebase.google.com یک پروژه بساز.
2. Build → Authentication → Get started → Sign-in method → **Email/Password** را فعال کن.
3. در Authentication → Users یک کاربر **مدیر** بساز (ایمیل و رمز دلخواه). مقدار **User UID** او را کپی کن.
4. Build → Firestore Database → Create database (حالت Production).
5. در Firestore → Rules، محتوای `firestore.rules` را بگذار و `YOUR_ADMIN_UID` را با UID مدیر عوض کن، بعد Publish.
6. Project settings → Your apps → Web (</>) → یک اپ وب بساز و مقدارهای `firebaseConfig` را بگیر.

## ۲) تنظیم بازی
فایل `app/src/main/assets/index.html` را باز کن و بالای بخش script این‌ها را پر کن:
`FIREBASE_CONFIG` (apiKey, authDomain, projectId, appId) و `ADMIN_UID`.
برای تست سریع می‌توانی همین فایل را در مرورگر کامپیوتر هم باز کنی.

## ۳) ساخت APK
1. Android Studio → New Project → **Empty Views Activity** (Kotlin، پکیج `com.example.crashmac`).
2. فایل `MainActivity.kt` را جایگزین کن و پوشه `assets` را کنار `java` در `app/src/main/` قرار بده.
3. `AndroidManifest.xml` را با نسخه همین پوشه هماهنگ کن (مجوز INTERNET و آیکون/تم خودت).
4. در `app/build.gradle(.kts)` بخش dependencies اضافه کن:
   `implementation("androidx.webkit:webkit:1.11.0")`
5. Build → Build APK(s). فایل APK در `app/build/outputs/apk/debug` است.

## ۴) استفاده
- مدیر: «ورود مدیر» با ایمیل و رمز Firebase، دانش‌آموز اضافه کن (رمز حداقل ۶ کاراکتر)، «شروع بازی خودکار» را بزن و صفحه را باز نگه دار.
- بازیکن: نام کاربری و رمزی که مدیر داده را بزند.
