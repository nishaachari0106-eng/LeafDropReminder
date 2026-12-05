# LeafDrop Reminders 2.0 — Android project

Nature-green Android reminder app with:
- Daily water reminder window and adjustable interval
- Water intake log in millilitres (ml)
- Yearly birthday and one-time date reminders
- Device ringtone picker
- Notification and reboot receivers

## Build an APK using only your phone (GitHub Actions)
This project includes `.github/workflows/android-apk.yml` for cloud building.

1. Sign in to GitHub in your phone browser and create a **public or private repository** named `LeafDropReminders`.
2. Upload the contents of this folder to the repository, preserving the `.github/workflows/android-apk.yml` path. GitHub mobile web may require uploading files through the browser's desktop-site mode.
3. Open the repository's **Actions** tab and select **Build LeafDrop Android APK**. If prompted, enable workflows and tap **Run workflow**.
4. Wait for the workflow to finish successfully.
5. Open the completed workflow run, find **Artifacts**, and download `LeafDrop-Reminders-APK`.
6. Extract the downloaded artifact. It contains `app-debug.apk`. Tap it to install. Android may ask you to allow installation from that browser/file manager.

## Device permissions
Allow notifications. On Android 12 and newer, enable **Alarms & reminders** / exact alarm access if the system requests it. Some phone makers also require allowing background activity or disabling battery restrictions for reliable reminders.

## Important limitations
- This is a debug APK for personal testing, not a Play Store-signed release.
- Android may delay alarms if exact-alarm permission is denied or battery restrictions are aggressive.
- Birthday reminders are scheduled locally; keep the app installed and permit alarms/notifications.
- Water intake total is a simple manual log; it is not a medical hydration target.
- The source project is provided; this environment cannot run the Android cloud build or verify the resulting APK. GitHub Actions performs the build after you upload the project.
