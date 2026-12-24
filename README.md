# Flutter Calculator

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)

A basic calculator built with Flutter Material widgets and stateful Dart logic.

## Project Purpose

Provide a simple mobile interface for everyday arithmetic while demonstrating Flutter widget composition, state handling and calculator interaction.

## Features
- Addition, subtraction, multiplication and division.
- Decimal input, double-zero button, clear and equals.
- Results displayed to two decimal places.

## Stack
Flutter, Dart (SDK >=2.7.0 and <3.0.0), Material widgets and flutter_test.

## Setup
Install Git and a legacy Flutter SDK compatible with the Dart constraint and the removed OutlineButton API. Configure an Android emulator or physical device, or Xcode for iOS.

```sh
git clone https://github.com/MrLeanage/flutter_calculator.git
cd flutter_calculator
flutter pub get
flutter devices
flutter run
flutter test
```

## Structure
- `lib/main.dart`: calculator UI, operand state and arithmetic logic.
- `pubspec.yaml`: dependencies and SDK constraints.
- `test/`: test sources.
- `android/`, `ios/`, `windows/`: platform project files.

## Limitations
This is a learning project using legacy Flutter APIs. Current Flutter releases may require migration. Arithmetic edge cases and platform builds have not been independently validated.
