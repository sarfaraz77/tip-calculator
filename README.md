# 💰 Tip Calculator (Jetpack Compose)

A simple Android application built with **Jetpack Compose** that calculates tip amounts based on bill value, service quality, and an optional round-up toggle.  
The project follows clean Compose principles and includes **unit tests** and **instrumented UI tests**.

<img src="https://github.com/user-attachments/assets/f82490aa-e6a6-45fd-abdc-dcb7fddbf62b" alt="Tip Calculator Preview" height="420"/>

---

## Features
- Fully built using **Jetpack Compose**
- Real-time tip calculation
- Optional **round-up** switch
- Numeric input with proper keyboard handling
- Scrollable layout for smaller screens
- Currency formatting using `NumberFormat`

---

## How It Works
- User enters the bill amount and tip percentage
- Tip is calculated instantly as the input changes
- Toggle allows rounding the tip to the nearest whole value
- UI recomposes automatically on state updates

---

## Architecture & Concepts
- Declarative UI with composable functions
- State management using `remember` and `mutableStateOf`
- Stateless reusable composables (`EditNumberField`, `RoundTheTipRow`)
- Business logic separated from UI (`calculateTip`)

---

## Testing
This project includes both **unit testing** and **instrumented testing**:

### Unit Tests
- Validate tip calculation logic
- Test rounding behavior and edge cases
- Fast JVM tests without Android framework

### Instrumented Tests
- Verify UI behavior on real devices/emulators
- Ensure correct interaction with input fields and switches
- Validate displayed results

---

## Tech Stack
- Kotlin
- Jetpack Compose
- Material 3
- JUnit (Unit Testing)
- AndroidX Test / Espresso (Instrumented Testing)
- Android Studio

---

## Learning Goals
This project demonstrates:
- State-driven UI in Jetpack Compose
- Input handling and validation
- Separation of UI and business logic
- Writing **unit** and **instrumented** tests for Compose apps
