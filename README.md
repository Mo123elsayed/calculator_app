# Calculator App

A Flutter calculator with a clean, responsive interface. You build an expression on screen and evaluate it, with a blinking cursor and press feedback on the keys.

![Flutter](https://img.shields.io/badge/Flutter-172033?style=flat-square) ![Dart](https://img.shields.io/badge/Dart-172033?style=flat-square) ![ScreenUtil](https://img.shields.io/badge/ScreenUtil-172033?style=flat-square)

## Features

- Build an arithmetic expression by tapping the keys and evaluate it with `=` (parsed and evaluated by `math_expressions`).
- **C** clears the display and the result.
- **AC** takes the last result and puts it back in the display as the start of a new expression.
- Blinking cursor on the display line, and a separate line for the result.
- Reusable `CustomButton` widget with a `flex` value so keys can span wider columns.
- Responsive sizing with `flutter_screenutil`, and a small color/text theme in `lib/core/theme`.

## Tech stack

Flutter, Dart, `math_expressions` (expression parsing and evaluation), `flutter_screenutil` (responsive sizing).

State is handled with `setState` in the calculator screen — there is no state-management package in this project.

## Project structure

```text
lib/
  main.dart
  calculator_app.dart                                   app widget and theme
  core/theme/app_color.dart, app_text.dart              colors and text styles
  features/calculation/presentation/
    calculator_screen.dart                              display, keypad and logic
    widgets/custom_button.dart                          calculator key
Apk/app-release.apk                                     prebuilt Android build
```

## Run locally

### Requirements

- Flutter SDK with Dart compatible with `^3.8.1` (the constraint in `pubspec.yaml`).
- A configured Android emulator or connected device.

```bash
git clone https://github.com/Mo123elsayed/calculator_app.git
cd calculator_app
flutter pub get
flutter run
```

### Install the prebuilt APK

`Apk/app-release.apk` in this repository is a release build you can install directly on an Android device.

## Author

Mohamed Elsayed — Junior Flutter Developer

- Portfolio: [mo123elsayed.github.io/my-portofolio](https://mo123elsayed.github.io/my-portofolio/)
- LinkedIn: [muhammedelsayed-dev](https://www.linkedin.com/in/muhammedelsayed-dev)
- Email: muhammed.elsayed.usc@gmail.com
