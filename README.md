# 🧮 Android Calculator App

A beautiful and functional calculator built using **Kotlin**, **Android Studio**, and **LinearLayout**, designed with a sleek **modern dark theme**.

---

## ✨ Features

* 🧮 **Basic Arithmetic:** Add, Subtract, Multiply, Divide
* 🎨 **Modern Dark Theme:** Clean, minimal, Material-inspired UI
* 📱 **Responsive Layout:** Optimized using LinearLayout
* 🔢 **Decimal Support:** Accurate floating‑point calculations
* ⚡ **Real-time Calculation:** Fast, efficient logic with proper operator precedence
* 🔄 **Extra Functions:** Percentage (%), Sign toggle (±), Clear (C)
* 💫 **Visual Feedback:** Smooth, interactive button animations

---

## 🛠 Technology Stack

* **Language:** Kotlin
* **Layout:** XML + LinearLayout
* **Design:** Material Design Components
* **Minimum SDK:** Android 5.0 (API 21)

---

## 🚀 Installation

### Prerequisites

* Android Studio Arctic Fox or newer
* Android SDK 21+
* Java 8 / Kotlin-compatible JDK

## 📁 Project Structure

```
app/
├── src/main/
│   ├── java/com/example/calculator/
│   │   └── MainActivity.kt
│   ├── res/
│   │   ├── layout/
│   │   │   └── activity_main.xml
│   │   ├── values/
│   │   │   ├── colors.xml
│   │   │   ├── strings.xml
│   │   │   └── themes.xml
│   │   └── drawable/
│   │       ├── button_number.xml
│   │       ├── button_operator.xml
│   │       └── button_function.xml
│   └── AndroidManifest.xml
```

---

## 🎯 Key Components

### UI Design

* **Main Display:** Large text for results
* **Operation Display:** Shows ongoing calculation
* **Buttons:** Organized into rows:

  * Number Buttons (Gray): `0-9`, `.`
  * Operator Buttons (Orange): `+`, `-`, `×`, `÷`, `=`
  * Function Buttons (Light Gray): `C`, `±`, `%`

### Functionality Examples

```
7 + 8 = 15
15 × 3 = 45
100 ÷ 4 = 25

# Sign Toggle
50 ± → -50

# Percentage
75 % → 0.75

# Clear
C → resets everything
```

---

## 🔧 Code Highlights

### MainActivity.kt

* Clean separation of UI & logic
* State management for operations & results
* Input validation
* Efficient calculation methods

### XML Layout

* Fully responsive **LinearLayout** architecture
* Proper **weight** distribution for equal button sizes
* Material color scheme
* Rounded button drawables with pressed states

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 🙏 Acknowledgments

* Google Material Design guidelines
* Android Developer Documentation
* Kotlin for clean, expressive syntax

---

## ⭐ If you like this project, star the repo!

Built with ❤️ using **Kotlin & Android Studio**
