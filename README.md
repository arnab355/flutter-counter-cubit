# Flutter Counter App (BLoC/Cubit)

A clean and responsive Counter Application built with Flutter using the **BLoC (Cubit)** state management pattern. This project demonstrates clean architecture, reactive state handling, and immutability using `Equatable`.

## Features
* Reactive State Management:** Utilizes `flutter_bloc` to manage app state cleanly without mutating variables directly.
* Optimized Rebuilds:** Inherits `Equatable` in states to prevent unnecessary widget tree redraws.
* Modern Material Design:** A clean, colorful interface with `SafeArea` layout protection.


## Tech Stack & Architecture

* Framework: Flutter
* Language: Dart
* State Management: BLoC / Cubit (`flutter_bloc`)
* Equality Comparison: `equatable`

## App Architecture Workflow:
`UI (HomeScreen)` ➔ `Triggers Cubit Method` ➔ `Cubit Modifies Business Logic` ➔ `Emits New Immutuable State` ➔ `BlocBuilder Updates UI`


## Getting Started

To get a local copy up and running, follow these simple steps:


### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/arnab355/flutter-counter-cubit.git](https://github.com/arnab355/flutter-counter-cubit.git)
