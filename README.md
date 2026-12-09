# SimpleTodo

A clean, lightweight native iOS todo app built with **Swift** and **SwiftUI**.

## Features

- **Add Tasks:** Quickly create new tasks using the top input bar or the keyboard's Return key.
- **Complete Tasks:** Tap any task row to toggle completion with a visual checkmark and strikethrough animation.
- **Delete Tasks:** Swipe left on any task to remove it from the list.
- **Local Persistence:** Automatically saves your tasks on-device using `UserDefaults` so your list stays intact across app launches.

## Tech Stack

- **Language:** Swift
- **UI Framework:** SwiftUI
- **Storage:** `UserDefaults` with `Codable` JSON encoding
- **Minimum Target:** iOS 16.0+ (uses `NavigationStack`)

## Getting Started

### Prerequisites
- macOS with **Xcode** installed
- *(Optional)* **Cursor** with the **Swift** and **SweetPad** extensions if editing outside Xcode

### Running the App

#### Option A: Using Xcode
1. Open `SimpleTodo.xcodeproj` in Xcode.
2. Select an iPhone Simulator (or connect a physical iPhone via USB).
3. Press **`Cmd + R`** to build and run.

#### Option B: Using Cursor
1. Open the project folder in Cursor.
2. Press **`Cmd + Shift + P`** and run **SweetPad: Build & Run**.
3. Select your target iPhone Simulator to launch the app.

## Project Structure

```text
SimpleTodo/
├── SimpleTodoApp.swift   # App entry point (@main)
└── ContentView.swift     # TodoItem data model, UI layout, and UserDefaults persistence
