# SMS App

یک برنامهٔ پیامک اندرویدی با رابط کاربری ساده و امکانات مدیریت گفتگوها.

An Android SMS application with a simple interface and conversation-management features.

## فارسی

### امکانات
- ارسال و دریافت پیامک (SMS)
- نمایش و مدیریت گفتگوها
- آرشیو و سطل زبالهٔ پیام‌ها
- مدیریت مخاطبان مسدودشده
- پیامک زمان‌بندی‌شده
- پشتیبان‌گیری و بازیابی
- قفل برنامه
- پاسخ از طریق اعلان‌ها
- تشخیص متن کارت با استفاده از ML Kit روی دستگاه

### پیش‌نیازها
- Android 8.0 (API 26) یا بالاتر
- دستگاه دارای قابلیت پیامک و سیم‌کارت برای ارسال و دریافت SMS
- مجوزهای لازم برای پیامک، مخاطبان و اعلان‌ها

برای استفاده به‌عنوان برنامهٔ پیامک پیش‌فرض، برنامه را در تنظیمات اندروید به‌عنوان **Default SMS app** انتخاب کنید. برخی قابلیت‌ها بدون اعطای مجوزهای مربوطه در دسترس نخواهند بود.

### ساخت پروژه
1. پروژه را در Android Studio باز کنید.
2. اجازه دهید Gradle همگام‌سازی و وابستگی‌ها را دریافت کند.
3. برنامه را روی دستگاه اندرویدی اجرا کنید.

مشخصات فعلی پروژه: `minSdk 26`، `targetSdk 34`، Kotlin و Java 17.

## English

### Features
- Send and receive SMS messages
- View and manage conversations
- Message archive and trash
- Blocked contacts management
- Scheduled SMS
- Backup and restore
- App lock
- Reply from notifications
- On-device card text recognition powered by ML Kit

### Requirements
- Android 8.0 (API 26) or later
- SMS-capable device and an active SIM for sending and receiving SMS
- Required permissions for SMS, contacts, and notifications

To use the app as the default messaging app, select it as the **Default SMS app** in Android settings. Some features require the relevant permissions.

### Build
1. Open the project in Android Studio.
2. Allow Gradle to sync and download dependencies.
3. Run the app on an Android device.

Current project configuration: `minSdk 26`, `targetSdk 34`, Kotlin and Java 17.

## Permissions / مجوزها

The app requests permissions related to SMS, contacts, phone state, notifications, and receiving messages after device startup. Grant only the permissions needed for the features you use.

## License

No license has been specified yet. Add a `LICENSE` file before publishing if you want to define how others may use, modify, or distribute this project.

---

*README فارسی و انگلیسی / Persian and English README*
