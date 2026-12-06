# Telegram Bot Manager → APK

## វិធីងាយបំផុត (មិនចាំបាច់ដំឡើង Android Studio)
1. បង្កើត repository ក្នុង GitHub (ឥតគិតថ្លៃ) ហើយ upload ឯកសារទាំងអស់ក្នុង folder នេះ (រួមទាំង folder `.github`)។
2. ចូល tab **Actions** → **Build APK** → **Run workflow**។
3. ពេលចប់ (~5 នាទី) ទាញយក **TelegramBotManager-APK** ពី Artifacts → ដាក់ `app-debug.apk` ក្នុងទូរស័ព្ទ ហើយដំឡើង។

## ឬ បង្កើតលើកុំព្យូទ័រខ្លួនឯង
```
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
APK: `android/app/build/outputs/apk/debug/app-debug.apk` (ត្រូវការ Node 20+, JDK 21)

## ការរក្សាទិន្នន័យ
ទិន្នន័យ (chats, សារ, Bot Token, mode, update offset) រក្សាក្នុង localStorage + IndexedDB ហើយ save ស្វ័យប្រវត្តិរាល់ពេលផ្លាស់ប្តូរ និងពេលចាកចេញពី app។ មានប៊ូតុង Backup/Restore ក្នុង ⚙ Bot Token។
ចំណាំ: ការ Uninstall app នឹងលុបទិន្នន័យ — សូម Backup មុន។
