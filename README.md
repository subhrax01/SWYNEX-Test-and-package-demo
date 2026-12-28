# SWYNEX - Test and Package Demo (Task 04)

Final tested and packaged demo of the simulated **Field Service Booking** app built with **Flutter & Dart** (`Material 3`) for the SWYNEX Technologies App Development Internship (Curriculum V2 / Task 04).

## 1. End-to-End Project Summary (Tasks 01–04)
- **Task 01 (Map Booking Flow):** Mapped booking lifecycle (`pending` → `open` → `closed` / `cancelled`) and field definitions.
- **Task 02 (Build Screens):** Built interactive List, Detail, New Booking, and Confirmation screens using all 24 synthetic records from `practice-data.csv`.
- **Task 03 (Implement Booking State):** Added centralized `BookingStateStore`, JSON state inspection/reset (`mock-input.json` format), and occupied-slot conflict detection.
- **Task 04 (Test & Package Demo):** Executed end-to-end validation (T01–T04), captured demo evidence (screen recording & screenshots), and packaged all deliverables into this repository.

## 2. How to Run the Demo
1. Open your Flutter project in Android Studio.
2. Replace `lib/main.dart` with the `main.dart` file from this repository.
3. Run on an Android Emulator (`Pixel 10a`) or physical device using `flutter run`.
4. To build a shareable APK package: `flutter build apk --release`.

## 3. Validation Results
See `validation-results.csv` for full test details covering normal booking flow (T01), missing input guard (T02), occupied slot rejection (T03), and terminal-state/JSON persistence verification (T04).

## 4. Assumptions & Limitations
- Uses only supplied synthetic practice data (`practice-data.csv`, 24 records).
- State is managed in-memory for demo portability with zero third-party package dependencies; resets on app restart or via **Reset Data**.

## 5. Package Contents
- `main.dart` — Final tested Flutter source code
- `practice-data.csv` — Original supplied dataset (24 records)
- `data-dictionary.csv` — Field definitions
- `mock-input.json` — Supplied JSON input reference
- `validation-results.csv` — Completed validation log (T01–T04)
- Demo screenshots (`Screenshot 2026-12-28 192520.png`, `Screenshot 2026-12-28 192552.png`)
- `README.md` — Packaging guide, setup, assumptions, and limitations
