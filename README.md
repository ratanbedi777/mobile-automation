# 📱 Mobile Automation Macro Recorder (Built on GitHub Codespaces)

This project is a proof-of-concept for a **system-wide mobile macro recorder** designed to run and be developed entirely without a traditional PC/Desktop setup.

The application allows a user to **record** a sequence of taps, swipes, and inputs across their Android device and **replay** that sequence automatically.

## ⚙️ Core Technology

| Feature | Technology Used | Purpose |
| :--- | :--- | :--- |
| **Development Environment** | **GitHub Codespaces** | Allows for full Linux/Android development via a mobile browser. |
| **Core Automation Logic** | **Java** (Android Native) | Implements the **Android Accessibility Service**. |
| **Build System** | **Gradle** & **GitHub Actions** | Compiles the native Java code into a runnable **.apk** file remotely. |
| **Macro Replay** | `AccessibilityService.dispatchGesture()` | The specific Android API used to simulate recorded touch events. |

## 🚀 Mobile-Only Setup & Compilation Guide

This project is built and compiled using only a mobile device and GitHub's cloud tools.

### Phase 1: Environment Setup (Inside Codespaces)

The following tools are manually installed in the Codespaces terminal to enable Android compilation:

1.  **Java Runtime:** `openjdk-17-jdk`
2.  **Android SDK:** Command Line Tools, `platform-tools`, `android-34` platform, and `build-tools;34.0.0`.
3.  **Build Tool:** Gradle (latest stable version).

### Phase 2: Building the Application

Due to the lack of an on-device emulator in Codespaces, the final `.apk` file is built using **GitHub Actions**.

1.  **Trigger Build:** A push to the `main` branch or a manual trigger starts the GitHub Action workflow defined in **`.github/workflows/build_apk.yml`**.
2.  **Compilation:** The Action uses Gradle on a fresh Ubuntu server to compile the Java source code and all Android resources.
3.  **Download:** The resulting `app-debug.apk` file is zipped and uploaded as a build **Artifact**, which can be downloaded directly to the mobile device for installation and testing.

## ⚠️ Important Note on Permissions

The core functionality of this app relies on the **Android Accessibility Service**. To run this application:

* The user must manually navigate to their device's settings.
* The user must grant the app permission to access the **Accessibility Service** before the macro recording or playback features will work. This is a security requirement by the Android OS.

## 📝 Project Structure (Minimal Android)

The key files in this repository are:

* `app/src/main/java/com/macroapp/MyAccessibilityService.java`: The main code file containing the **recording and playback logic**.
* `app/src/main/res/xml/accessibility_service_config.xml`: Defines the service's capabilities (`canPerformGestures`, `typeAllMask`).
* `app/src/main/AndroidManifest.xml`: Declares the `AccessibilityService` to the Android system.
* `.github/workflows/build_apk.yml`: The YAML file that runs the cloud compilation process.
