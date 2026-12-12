# StudyMate

A production-quality, offline-first Android student productivity app built with **Kotlin, Jetpack Compose (Material 3), Hilt, Room, WorkManager, Jetpack Glance**, and **Firebase** (Auth, Cloud Firestore, Cloud Storage, Cloud Functions + Anthropic Claude API).

## Firebase Setup (Required for Auth, Sync, Files & Claude AI)

1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a project (e.g., `studymate-app`).
2. Add an Android app with package name `com.studymate.app`.
   - For Google Sign-In, add your debug SHA-1 fingerprint (`./gradlew signingReport`).
3. Download `google-services.json` and place it at:
   `StudyMate/android/app/google-services.json`
   *(This file is gitignored and never committed.)*
4. Enable **Authentication** → **Email/Password** and **Google** sign-in providers.
5. Enable **Cloud Firestore** and **Firebase Storage**.
6. For **Claude AI Cloud Functions**:
   - Copy `.env.example` to `StudyMate/firebase/functions/.env` for local Firebase Emulator Suite testing.
   - In production, store your Anthropic key in Firebase Secret Manager:
     ```bash
     firebase functions:secrets:set ANTHROPIC_API_KEY
     ```

## Building & Running (Phase 1)

```bash
cd StudyMate/android
./gradlew assembleDebug
```
