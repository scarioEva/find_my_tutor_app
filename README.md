# Find My Tutor

An Android app for the Nottingham Trent University campus that helps students find their tutors and book appointments with them.

Built with Java in Android Studio as coursework for the Mobile Interactive Systems module (MSc Computer Science), where it earned a High Distinction.

## What it does

- **QR check-in:** tutors check in and out at campus buildings by scanning a QR code. The code is validated against the building data in Firestore, the tutor's location is updated, and students following that tutor get a push notification.
- **Live availability:** students can see in real time whether a tutor is in the office. A green checkmark on the tutor's card shows they are checked in at their main office; if they are at a different building, their profile shows the current location with an "out of office" status.
- **Appointment booking:** tutors set their availability on a weekly basis (except weekends), which automatically generates 30-minute time slots. Students pick a slot, the tutor is notified with the student's name, date and time, and a booked slot becomes unavailable to everyone else until it is cancelled.
- **Accounts and security:** email verification on registration through Firebase Authentication, a "forgot password" reset link, and profile photos stored securely in Firebase Cloud Storage.

## How it works

Tutors scan a building's QR code from the scanner in the bottom navigation bar. The app reads the building data from the code, verifies it against Firestore, updates the tutor's record with the current location, and triggers Firebase Cloud Messaging to notify students who follow that tutor. Because check-in uses QR codes rather than GPS, a tutor's location is only visible while they are on campus.

## Tech stack

- **Language:** Java (Android SDK 34, min SDK 21)
- **Backend:** Firebase Authentication, Cloud Firestore, Cloud Storage, Firebase Cloud Messaging
- **Libraries:** ZXing for QR scanning, Material Design 3 components, Glide, OkHttp, Lottie
- **Build:** Gradle (Kotlin DSL), Android Studio

## Getting started

1. Clone the repository.
2. Open the project in Android Studio and let Gradle sync.
3. Run on an emulator or a physical device (Android 5.0 / API 21 or later).

## Notes

- Past appointments are removed automatically once their date and time have passed.
- The app is open for anyone to register, so a future improvement would be an admin check that validates NTU student or tutor email addresses.

## Copyright and Licence

Copyright (c) 2024 Akhil Ashokan. All rights reserved. Shared for
portfolio viewing only. No copying, reuse, redistribution, or submission
as coursework without written permission. See the [LICENSE](LICENSE) file.
