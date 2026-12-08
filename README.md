# SUWADERM

**AI-Assisted Skin Disease Identification and Support System**

[![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![TensorFlow Lite](https://img.shields.io/badge/TensorFlow-Lite-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/lite)
[![Firebase](https://img.shields.io/badge/Firebase-Authentication-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)

> **Medical disclaimer:** SUWADERM is a research and preliminary decision-support application. It does not provide a definitive diagnosis and must not replace advice, diagnosis, or treatment by a qualified healthcare professional.

SUWADERM is a cross-platform Flutter application that helps users assess common skin conditions through a combination of an on-device TensorFlow Lite image classifier and a symptom-based questionnaire. The application is designed for users who may have limited access to dermatology services, while directing uncertain or high-risk results toward professional care.

---

## Table of Contents

1. [Project Objectives](#project-objectives)
2. [Key Features](#key-features)
3. [System Architecture](#system-architecture)
4. [Technology Stack](#technology-stack)
5. [Supported Screening Categories](#supported-screening-categories)
6. [Application Workflow](#application-workflow)
7. [Repository Structure](#repository-structure)
8. [Machine Learning Design](#machine-learning-design)
9. [Confidence and Validation Logic](#confidence-and-validation-logic)
10. [Privacy and Security](#privacy-and-security)
11. [Getting Started](#getting-started)
12. [Running the Application](#running-the-application)
13. [Testing](#testing)
14. [Limitations and Future Improvements](#limitations-and-future-improvements)
15. [Academic Thesis](#academic-thesis)
16. [Contributing](#contributing)

---

## Project Objectives

The main goals of SUWADERM are to:

- Provide an accessible mobile skin screening experience.
- Capture or select a lesion image and predict a possible skin condition.
- Improve the initial prediction through structured symptom questions.
- Display a confidence score and clear result information.
- Provide links to symptoms, treatments, and nearby dermatology resources.
- Encourage users to seek professional medical advice when necessary.
- Keep image inference on the user's device instead of requiring an image-upload API.

## Key Features

- Firebase email/password registration and login.
- Camera and gallery image selection.
- On-device TensorFlow Lite inference using a 299 × 299 model input.
- 91-class model artifact with a nine-label application label list.
- Confidence-threshold filtering for likely skin and non-skin images.
- Healthy-skin handling.
- Disease-specific Yes/No symptom decision trees.
- Dynamic confidence adjustment from questionnaire responses.
- Alternative-disease switching when the current result loses confidence.
- Disease descriptions and image-specific result screens.
- Google Search links for further information and treatment searches.
- Google Maps search for nearby dermatology clinics.
- General skin-care tips and project information.
- Responsive navigation through both app menus and a side drawer.

## System Architecture

```text
┌─────────────────────────────────────────────┐
│                 Flutter UI                    │
│ Login │ Home │ Capture │ Questionnaire │ Result │
└──────────────────────┬──────────────────────┘
                       │
┌──────────────────────▼──────────────────────┐
│              Application Services             │
│      AuthService  │  SkinDiseaseClassifier    │
└──────────────┬───────────────────────┬───────┘
               │                       │
┌──────────────▼─────────┐  ┌──────────▼─────────┐
│ Firebase Authentication │  │ Local TFLite Assets │
│ Email / Password        │  │ .tflite + labels.txt │
└─────────────────────────┘  └────────────────────┘
```

### Architectural layers

**Presentation layer**

`lib/` contains the Flutter screens and widgets:

- `login_screen.dart` — registration and login interface.
- `home_screen.dart` — primary navigation and feature menu.
- `skin_capture_screen.dart` — image capture, preview, and screening entry point.
- `questionnaire_screen.dart` — symptom-driven confidence refinement.
- `result_screen.dart` — diagnosis text, confidence, and external resources.
- `tips_screen.dart` — general skin-health guidance.
- `about_us_screen.dart` — application purpose and medical disclaimer.

**Service layer**

- `auth_service.dart` wraps Firebase Authentication operations.
- `skin_disease_classifier.dart` loads and executes the bundled TFLite model.
- `firebase_options.dart` provides platform-specific Firebase configuration.

**Data and asset layer**

- `assets/skin_disease_model_91class.tflite` contains the trained image model.
- `assets/labels.txt` maps model output positions to application labels.
- `shared_preferences` is available as a local storage dependency, although the current flow does not persist screening history.

**Platform integration layer**

The project includes generated Flutter runners for Android, iOS, web, Windows, Linux, and macOS. Android and iOS are the primary supported application targets.

## Technology Stack

| Area | Technology |
|---|---|
| UI framework | Flutter / Dart |
| Runtime | Flutter SDK 3.3 or newer-compatible Dart SDK |
| Authentication | Firebase Authentication |
| Firebase initialization | `firebase_core` |
| Machine learning | TensorFlow Lite via `tflite_flutter` |
| Image selection | `image_picker` |
| Image processing | `image` |
| Local storage dependency | `shared_preferences` |
| External links | `url_launcher` |
| UI assets and animation | `google_fonts`, `lottie` |
| Android build | Gradle Kotlin DSL, Google Services plugin |
| Linting | `flutter_lints` |

## Supported Screening Categories

The application label file contains:

1. Cellulitis
2. Impetigo
3. Athlete's Foot
4. Nail Fungus
5. Ringworm
6. Healthy Skin
7. Cutaneous Larva Migrans
8. Chickenpox
9. Shingles

The TFLite filename indicates a 91-class model, but the repository currently includes nine labels consumed by the application. The model and label count should remain synchronized before releasing or retraining a production version.

## Application Workflow

```text
Launch
  │
  ├── Firebase initialization
  ├── Login / registration
  └── Home screen
          │
          ├── Home
          ├── Health tips
          └── Skin scan
                  │
                  ├── Capture from camera
                  └── Select from gallery
                          │
                          ├── Resize image to 299 × 299
                          ├── Normalize RGB pixels to [0, 1]
                          └── Run TFLite inference
                                    │
                    ┌───────────────┴───────────────┐
                    │                               │
             Low confidence / non-skin       High-confidence result
                    │                               │
                    ▼                               ▼
              Not-a-skin result          Healthy → Direct result
                                           Disease → Questionnaire
                                                       │
                                                       ▼
                                               Adjust confidence
                                                       │
                                                       ▼
                                               Final result screen
                                                       │
                                                       ├── Learn more
                                                       ├── Treatment search
                                                       └── Nearby clinics
```

### Questionnaire behavior

For each predicted disease, `QuestionnaireScreen` uses a disease-specific node map containing questions, Yes/No transitions, and confidence impacts. Positive responses increase confidence by the configured amount, while negative responses reduce it.

If confidence falls below 50 percent while another top prediction is available, the questionnaire switches to the next candidate and restarts its decision tree. If the final adjusted confidence is below 70 percent, the result is classified as a likely non-skin or uncertain result.

## Repository Structure

```text
.
├── lib/
│   ├── main.dart                     # Firebase initialization and app root
│   ├── auth_service.dart             # Firebase sign-in, registration, sign-out
│   ├── login_screen.dart             # Authentication interface
│   ├── home_screen.dart              # Main navigation menu
│   ├── skin_capture_screen.dart      # Camera/gallery capture and scan flow
│   ├── skin_disease_classifier.dart  # TFLite loading and inference
│   ├── questionnaire_screen.dart     # Disease-specific symptom trees
│   ├── result_screen.dart            # Result, search, treatment and clinic actions
│   ├── tips_screen.dart              # General skin-health tips
│   ├── about_us_screen.dart          # Project overview and disclaimer
│   └── firebase_options.dart         # Generated platform Firebase configuration
├── assets/
│   ├── skin_disease_model_91class.tflite
│   ├── labels.txt
│   └── icon.png
├── android/                          # Android runner and Gradle configuration
├── ios/                              # iOS runner and Xcode project
├── web/                              # Flutter web runner
├── windows/                          # Windows desktop runner
├── linux/                            # Linux desktop runner
├── macos/                            # macOS desktop runner
├── test/widget_test.dart             # Basic Flutter widget smoke test
├── pubspec.yaml                      # Dart dependencies and app assets
├── pubspec.lock                      # Locked dependency versions
├── firebase.json                     # FlutterFire platform configuration
├── analysis_options.yaml             # Flutter lint configuration
└── W1953802_20221092_THESIS.pdf      # Academic project thesis
```

## Machine Learning Design

### Model loading

`SkinDiseaseClassifier.loadModel()`:

- Loads `assets/skin_disease_model_91class.tflite` through `Interpreter.fromAsset`.
- Configures two interpreter threads.
- Loads class names from `assets/labels.txt`.
- Reuses the interpreter across classifications.

### Image preprocessing

1. Read the image file as bytes.
2. Decode the image using the `image` package.
3. Resize it to 299 × 299 pixels.
4. Extract red, green, and blue channels.
5. Normalize each channel by dividing by 255.
6. Shape the input as a `[1, 299, 299, 3]` tensor.
7. Allocate a `[1, number_of_labels]` probability output.

The classifier sorts predictions from highest to lowest confidence and retains the highest result plus the top three predictions for questionnaire use.

### Inference location

Both model loading and image inference happen locally in the application. No image is sent to a custom backend or inference API by the current implementation.

## Confidence and Validation Logic

SUWADERM uses two confidence stages:

| Threshold | Purpose |
|---|---|
| `< 70%` in classifier | Reject likely non-skin or uncertain images |
| `< 50%` in questionnaire | Switch to the next candidate disease |
| `< 70%` at finalization | Return an uncertain/not-skin result |

Additional safeguards include:

- An explicit **“Not a skin image”** label check.
- A **“Healthy Skin”** and **“Healthy or unclear skin condition”** direct-result check.
- Filtering healthy/non-skin labels before questionnaire processing.
- A clear upload guidance message for invalid images.

These rules are heuristic confidence controls, not a substitute for clinical validation.

## Privacy and Security

The application currently has the following privacy characteristics:

- Skin images are processed on the device with TensorFlow Lite.
- Captured images are held temporarily in `File` objects during navigation.
- No custom database or image-storage service is implemented in this repository.
- Firebase Authentication handles account credentials.
- Login and registration are network-dependent.
- External treatment and clinic actions open Google Search or Google Maps.

Before production deployment, add:

- A privacy policy and clear consent flow.
- Firebase security rules or backend controls as appropriate.
- Account deletion and password recovery.
- Authentication state restoration instead of only screen navigation.
- Secure handling of analytics and crash reports, if introduced.
- Independent clinical validation and regulatory/legal review.

## Getting Started

### Requirements

- Flutter SDK 3.3.0 or compatible
- Dart SDK 3.3.0–3.x
- Firebase project: `suwaderm`
- FlutterFire CLI for regenerating Firebase configuration
- Android Studio or Xcode depending on target platform
- A physical device is recommended for camera testing

### 1. Clone the repository

```bash
git clone https://github.com/sandulwimalaweera/SUWADERM.git
cd SUWADERM
```

### 2. Install dependencies

```bash
flutter pub get
```

### 3. Configure Firebase

The repository already contains generated Firebase configuration files for Android, iOS, web, macOS, and Windows. For a different Firebase project, configure the app again:

```bash
flutterfire configure
```

Update the platform-specific configuration when changing application IDs or Firebase projects.

### 4. Verify connected devices

```bash
flutter devices
```

## Running the Application

### Android

```bash
flutter run -d android
```

### iOS

On macOS:

```bash
flutter run -d ios
```

### Web

```bash
flutter run -d chrome
```

### Windows, Linux, or macOS

```bash
flutter run -d windows
flutter run -d linux
flutter run -d macos
```

### Android release build

```bash
flutter build apk --release
```

## Testing

Run static analysis:

```bash
flutter analyze
```

Run the available widget test:

```bash
flutter test
```

The existing test under `test/widget_test.dart` is a basic smoke test that verifies application widget construction. More tests should be added for:

- Authentication success and failure states.
- Image preprocessing and invalid image handling.
- Model output mapping.
- Threshold behavior.
- Questionnaire transitions.
- Confidence adjustment and candidate switching.
- Result navigation and external link handling.

## Limitations and Future Improvements

- The application is a screening aid and not a diagnostic medical device.
- The repository's nine application labels are fewer than the model filename's 91-class name suggests; the model and label mapping must be verified.
- Skin appearance varies across skin tones, lighting conditions, image quality, and lesion locations.
- The code does not store screening history or provide account-linked medical records.
- Logout actions navigate to the login screen but do not consistently call `AuthService.logout()`; authentication state should be centralized.
- The widget test searches for a “Scan” label that may not exist on the initial login screen and may require correction.
- Severity guidance mentioned in the About screen is not implemented in the result logic.
- The questionnaire is rule-based rather than trained with clinical patient data.
- External searches can return variable, non-curated medical information.
- The project needs clinical testing, demographic performance analysis, and bias evaluation.

Recommended improvements include:

- Add robust model evaluation and calibration metrics.
- Add explainability such as heatmaps or confidence ranges.
- Add clinical data consent and an evidence-based red-flag workflow.
- Improve model and label management with a manifest file.
- Add offline and network-state handling.
- Add localization, accessibility, and WCAG-oriented testing.
- Add automated unit, widget, integration, and platform tests.
- Add a backend or database only if medical history and account features are intentionally introduced.

## Academic Thesis

The implementation and research work for this project are documented in:

- [`W1953802_20221092_THESIS.pdf`](./W1953802_20221092_THESIS.pdf)

Readers should use the thesis for the research rationale, methodology, system design decisions, model details, evaluation, and academic findings. Where the README and thesis differ, the thesis should be treated as the research record and the source code should be treated as the implementation record.

## Contributing

1. Fork the repository.
2. Create a feature or fix branch.
3. Keep UI, classifier, authentication, and navigation logic separated.
4. Run `flutter analyze` and `flutter test` before committing.
5. Open a pull request with screenshots or test evidence for UI changes.
6. Never commit real patient data or secrets.

---

## License

A license file is not currently included in this repository. All rights should be clarified before commercial or public distribution.
