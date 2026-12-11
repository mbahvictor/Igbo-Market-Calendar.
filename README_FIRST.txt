IGBO MARKET CALENDAR — CLOUD BUILD UPLOAD

Upload BOTH files in this folder to the ROOT of a new GitHub repository:
1. codemagic.yaml
2. Igbo_Market_Calendar_Android_Project.zip

Do not upload this outer ZIP as a single file. Extract this upload pack first, then upload the two files inside it.

Then connect the GitHub repository to Codemagic and start the workflow named:
Igbo Market Calendar Android APK

The workflow unpacks the Android Studio project, downloads Gradle on Codemagic's cloud builder, and runs assembleDebug. The APK artifact is:
IgboMarketCalendar/app/build/outputs/apk/debug/app-debug.apk

This is a debug APK for installation/testing, not a Play Store release.
