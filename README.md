# 📝 Flutter Stopwatch App
This is a clean and functional Flutter Stopwatch App built using Flutter’s built‑in Stopwatch class and Timer.periodic() for real‑time UI updates. The app allows users to Start, Stop, Reset, and Record Laps, making it a perfect beginner-friendly project to learn about Flutter UI, timers, state management, and performance‑efficient time tracking.

## 📱 Features
- Start / Stop stopwatch functionality
- Reset timer and clear laps
- Lap recording with dynamic list display
- Millisecond‑level precision using Stopwatch API
- Smooth UI updates via Timer.periodic()
- Clean Material UI with responsive layout

## 🚀 Getting Started
Follow these steps to set up and run the project:
- **1. Install Flutter**
If you haven’t already, follow the official installation guide: <br/>
👉 Flutter Setup Guide

- **2. Create a new Flutter project**
```sh
flutter create flutter_stopwatch_app
```

- **3. Add the code**
Replace the default lib folder with the provided tutorial files: - main.dart - stopwatch_page.dart

- **4. Run the application**
```sh
flutter run
```
## 📂 Project Structure
```plaintext
flutter_stopwatch_app/
│
├── lib/
│   ├── main.dart              → App entry point
│   └── stopwatch_page.dart    → Stopwatch logic & UI
│
├── pubspec.yaml               → Project configuration
└── README.md                  → Documentation
```

## 🧠 How It Works
The stopwatch uses Dart’s native Stopwatch class for accurate time measurements. A **Timer.periodic()** refreshes the UI every 30ms, ensuring a smooth display.

**Timer Behavior:**
When the user interacts with buttons: 
- Start → starts the stopwatch and triggers UI updates.
- Stop → halts the stopwatch and stops periodic updates.
- Lap → stores the current elapsed time.
- Reset → stops timer, resets stopwatch, and clears lap records.
- Lap entries are displayed in a scrollable list, with newest laps shown first.

## 💻 Core Code Overview
- _start(): Begins the stopwatch and initializes a 30ms periodic update.
- _top(): Stops both the stopwatch and the periodic timer.
_lap(): captures and stores the current elapsed duration.
_reset(): clears all stored laps and resets the entire stopwatch.
_formatTime(): formats elapsed time into MM:SS.CC or HH:MM:SS.CC for readability.

## Demo
https://github.com/user-attachments/assets/ec9cce3a-ea4b-4f49-b8bc-33ae8775e04d

## 🎨 Future Improvements
- Add dark mode toggle for theme customization
- Improve animations using AnimatedSwitcher or TweenAnimationBuilder
- Integrate vibration or sound feedback for button actions
- Add lap statistics like fastest/slowest times
- Save laps using local storage (shared_preferences, Hive)








