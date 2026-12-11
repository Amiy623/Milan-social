# Milan Social (Android starter)

Package: `com.milansocial.app`

## Open and run
1. Install Android Studio (latest stable) and open this folder.
2. Allow Gradle sync and install Android SDK 35 if prompted.
3. In Firebase Console for project `milan-social`, enable **Authentication > Anonymous** and create a **Cloud Firestore** database.
4. Apply secure Firestore rules before publishing. Do not use open read/write rules in production.
5. Run on an Android device or emulator.

## Included
- Jetpack Compose Android starter UI
- Bengali/English language toggle
- Basic feed composer and Firestore post write
- Guest authentication entry point
- Profile tab and report affordance

## Important limitations
This is a starter source project, not a signed APK or a production-ready Facebook clone. Login, media uploads, friend/follow graph, comments, notifications, moderation/report processing, privacy controls, and production security rules still need implementation and testing. Firestore post loading is currently local demo state; only new post writes are sent to Firestore.
