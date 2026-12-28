# SWYNEX — Test & Package Demo

A Flutter/Dart **Field Service Booking** demo package prepared for **SWYNEX Technologies — App Development Internship, Task 04**.

This repository brings together sample booking data, a field reference, JSON input, a validation template, and a screen-recording demonstration.

## Project overview

| Task | Focus |
|---|---|
| Task 01 | Map the booking flow and define booking fields |
| Task 02 | Build the booking screens and user flow |
| Task 03 | Manage booking state, inspect JSON data, and detect occupied-slot conflicts |
| Task 04 | Test the workflow and package demo evidence |

## Booking data fields

- **booking_id** — synthetic booking identifier
- **service** — Installation, Repair, or Consultation
- **slot** — booking time slot
- **status** — booking state, such as pending, open, or closed
- **technician** — assigned demo technician

## Repository contents

| File | Purpose |
|---|---|
| `practice-data (1).csv` | 24 synthetic booking records |
| `data-dictionary (1).csv` | Field names, examples, and meanings |
| `mock-input (1).json` | JSON representation of the sample booking records |
| `validation-template (1).csv` | Template for recording test cases and observed results |
| `Screen Recording 2026-12-28 204423.mp4` | Screen-recording demo evidence |
| `pubspec.yaml` | Flutter package configuration |
| `analysis_options.yaml` | Dart/Flutter static-analysis rules |

## Data and validation

The CSV dataset contains **24 synthetic records**. The JSON file provides the corresponding structured sample input.

The validation template currently includes these test categories:
- **T01:** Normal input
- **T02:** Missing or empty input
- **T03:** Constraint violation

Fill in the observed result, pass/fail status, and evidence fields after running each test. The template is not completed test evidence.

## Running the Flutter app

The current repository snapshot does **not** include the Flutter application source file (such as `lib/main.dart`) or a complete platform project structure. Therefore, this repository alone is not currently a standalone runnable Flutter app.

If you have the app source in your local project, open that project in Android Studio or VS Code and run:

```bash
flutter pub get
flutter analyze
flutter run
```

To create a release APK from the complete Flutter project:

```bash
flutter build apk --release
```

## Notes

- All booking records are fictional practice data.
- The CSV and JSON files are sample/reference inputs, not a live booking database.
- The screen recording is provided as demonstration evidence.
- Add the application source and completed validation evidence if this repository is intended to be a fully reproducible final package.

## Internship context

Prepared as part of the **SWYNEX Technologies App Development Internship — Task 04: Test and Package Demo**.

---

**Learning by building. Testing with care. Packaging with clarity.**