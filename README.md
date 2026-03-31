# Breakfast UI - Flutter

This is a basic Flutter application created to test core Flutter concepts, with a strong focus on learning.

The project is structured as a UI practice app, using reusable widgets, custom fonts, and SVG icons.

## Overview

The main screen includes:

- Top app bar with title and actions
- Search input with icons
- Category section
- Diet recommendation section
- Popular items section

Displayed data is loaded from local mock lists in model classes.

## Current Features

- Mobile UI with vertical scrolling layout
- Horizontal cards for categories and diet recommendations
- Popular items list with visual highlighting
- SVG icons and illustrations
- Poppins font applied across the app theme

## Technologies and Packages

- Flutter SDK
- Dart
- flutter_svg
- cupertino_icons

## Main Structure

```text
lib/
	main.dart
	pages/
		home.dart
	models/
		category_model.dart
		diet_model.dart
		popular_model.dart
assets/
	icons/
fonts/
```

## How to Run

### 1) Prerequisites

- Flutter installed and configured
- Dart SDK (included with Flutter)
- A configured device or emulator

### 2) Install dependencies

```bash
flutter pub get
```

### 3) Run the project

```bash
flutter run
```

## Useful Commands

```bash
flutter analyze
flutter test
```

## Assets and Typography

- SVG icons: assets/icons folder
- Font used: Poppins (declared in pubspec and applied as global theme font)

## Project Status

This is a basic learning project and UI prototype built to practice Flutter fundamentals.

Suggested next improvements:

- Add navigation between screens
- Connect to real data sources (API or local database)
- Implement real search and filter behavior
- Add widget tests for key UI components
- Improve accessibility and responsiveness

## References

- Official Flutter documentation: https://docs.flutter.dev/
