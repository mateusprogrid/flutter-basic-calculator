# Flutter Basic Calculator

A simple calculator application developed with Flutter as part of my studies in mobile development.

The project demonstrates the fundamentals of state management, user input handling, arithmetic operations, and interface construction using Flutter widgets.

## Features

* Addition
* Subtraction
* Multiplication
* Division
* Support for decimal numbers
* Support for both comma and dot decimal separators
* Input validation
* Division by zero validation
* Dynamic result display

## Technologies

* Flutter
* Dart
* Material Design

## Concepts Practiced

This project explores several Flutter and Dart concepts, including:

* `StatelessWidget`
* `StatefulWidget`
* `setState`
* `TextEditingController`
* `TextField`
* `ElevatedButton`
* `Row`
* `Column`
* `Scaffold`
* `AppBar`
* `InputDecoration`
* `double.tryParse`
* Nullable types
* Widget lifecycle
* `dispose()`

## How It Works

The application contains two numeric input fields.

The user enters two values and selects one of four available operations:

* `+` Addition
* `-` Subtraction
* `×` Multiplication
* `÷` Division

The result is calculated and displayed dynamically on the screen.

The application also validates invalid inputs and prevents division by zero.

## Project Structure

```text
lib/
└── main.dart
```

The entire calculator logic and interface are implemented in `main.dart`.

## Running the Project

Make sure Flutter is installed and configured on your machine.

Clone the repository:

```bash
git clone https://github.com/mateusprogrid/flutter-basic-calculator.git
```

Enter the project directory:

```bash
cd flutter-basic-calculator
```

Install the dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

## Example

```text
First number: 10
Second number: 5

Addition       → 15.0
Subtraction    → 5.0
Multiplication → 50.0
Division       → 2.0
```

If the second number is `0` during a division operation, the application displays an error message instead of attempting the calculation.

## Purpose

This project was created for educational purposes while studying Flutter and Dart, with a focus on understanding widgets, state management, controllers, user input, and basic application logic.

## Author

Mateus Melo
