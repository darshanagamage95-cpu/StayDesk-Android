STAYDESK ANDROID STUDIO PROJECT

This Android wrapper packages the uploaded StayDesk_Public_Booking_Website ZIP's
index.html as a local WebView app. The Admin/Staff website login and customer
public directory remain backed by the existing Supabase project configured
inside the supplied HTML.

BUILD APK
1. Install Android Studio (current stable) on a computer.
2. Extract this ZIP.
3. Android Studio > Open > select the extracted StayDesk_Android_Studio_Project folder.
4. Allow Gradle Sync and install Android SDK Platform 35 if prompted.
5. Build > Build Bundle(s) / APK(s) > Build APK(s).
6. The debug APK will be at app/build/outputs/apk/debug/app-debug.apk.

NOTES
- This is an Android Studio source project, not a precompiled APK.
- Internet is required for Supabase and the Supabase JS CDN.
- Photo selection is supported through Android's file picker.
- WhatsApp and other external links are handed to Android apps/browser.
- Test login, staff permissions, property photo upload, booking sync, and
  public booking availability on real devices before operational use.
- Never add a Supabase service_role key to the HTML or APK.
