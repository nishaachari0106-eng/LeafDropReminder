# LeafDrop Reminders (Android)

A native Android starter app for water reminders, annual birthdays, one-time dated reminders, and choosing a ringtone from the device.

## Build and install
1. Install **Android Studio** on a computer.
2. Open this `LeafDropReminder` folder in Android Studio.
3. Let Gradle sync; install Android SDK Platform 35 if prompted.
4. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Transfer `app/build/outputs/apk/debug/app-debug.apk` to your Android phone and open it to install. You may need to allow “Install unknown apps” for the app you use to open the APK.

## Important Android settings
- Allow notifications when prompted.
- On Android 12+, allow **Alarms & reminders** / exact alarm access if the phone asks.
- Exempt the app from aggressive battery optimization if reminders are delayed by the phone manufacturer.
- Ringtone selection uses the phone's built-in ringtone picker.

## Notes
This is a source project, not a signed Play Store release. The birthday/date entries are saved locally on the phone. Water reminders use a daily start/end window and a selectable interval. This starter version schedules yearly birthday alerts and one-time date alerts at 9:00 AM. Exact alarm access and notification behavior vary by Android version and device vendor.
