<div align="center">

# Flutter Basic Calculator

**A calculator for the four basic operations, with input validation.**

<img src="https://img.shields.io/badge/Flutter-011356?style=flat-square&logo=flutter&logoColor=16E6FF" alt="Flutter">
<img src="https://img.shields.io/badge/Dart-011356?style=flat-square&logo=dart&logoColor=16E6FF" alt="Dart">
<img src="https://img.shields.io/badge/Material_Design-011356?style=flat-square&logo=materialdesign&logoColor=16E6FF" alt="Material Design">

</div>

## About

I built this app in the mobile development classes of my Systems Analysis and Development degree at USCS. The goal was to practice state, text input and user feedback.

## Features

- Addition, subtraction, multiplication and division of two numbers.
- Decimals with a comma or a dot, so `2,5` and `2.5` both work.
- A message when a field is empty or is not a number.
- Protection against division by zero.

## What I practiced

| Topic | Where it appears |
| --- | --- |
| State | `StatefulWidget` and `setState` update the result on screen |
| Input | A `TextEditingController` for each field, released in `dispose` |
| Validation | `double.tryParse` returns null for invalid text instead of failing |
| Layout | `Column`, `Row` and `Padding` |

## Getting started

You need [Flutter](https://docs.flutter.dev/get-started/install) installed. Run `flutter doctor` to check your setup.

```bash
git clone https://github.com/mateusprogrid/flutter-basic-calculator.git
cd flutter-basic-calculator
flutter pub get
flutter run
```

All the code is in [`lib/main.dart`](./lib/main.dart). The interface is in Portuguese.

---

<div align="center">

Built by **Mateus Melo** · [Portfolio](https://hub.mateusmelo.workers.dev/) · [LinkedIn](https://www.linkedin.com/in/mateus-melo-746818364/) · [GitHub](https://github.com/mateusprogrid)

</div>
