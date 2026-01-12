# Kotlin Multiplatform (KMP) Full-Stack Skeleton

This project is a production-ready **Kotlin Multiplatform (KMP)** skeleton designed for high scalability. It targets **Android, iOS, Desktop (JVM), Web (Wasm/JS), and Server**, allowing you to share logic and UI across all platforms while maintaining native performance where it counts.

## 🛠 Tech Stack

This skeleton is built on the latest ecosystem tools to ensure efficiency and modern development standards:

* **Language:** Kotlin 2.0+ (Static typing, null safety, coroutines).
* **UI Framework:** Compose Multiplatform
    * Shares distinct UI code across Android, iOS, Desktop, and Web.
    * Uses a declarative API similar to React or Flutter but completely native to Kotlin.
* **Backend:** Ktor
    * An asynchronous framework for creating microservices and web applications.
    * Written in Kotlin, allowing code sharing (models/DTOs) between Server and Client.
* **Build System:** Gradle with Kotlin DSL.
    * Uses **Version Catalogs** (`libs.versions.toml`) for centralized dependency management.
    * Uses **Convention Plugins** (`build-logic`) to keep module build files clean and composable.
* **Concurrency:** Kotlin Coroutines & Flow.

---

## 📂 Module Architecture

The project is modularized to enforce a strict **Separation of Concerns**, making it easy to test and scale.

### 1. `composeApp` (The UI Layer)
**Location:** `/composeApp/src`

This module contains the **Presentation Layer**. It is responsible for rendering the UI and handling user interaction.
* **`commonMain`**: 99% of your UI code lives here. Screens, components, and themes defined here run on all platforms.
* **`androidMain`**, **`iosMain`**, **`jvmMain`**, **`wasmJsMain`**: Platform-specific entry points. Use these folders only when you need to access platform-specific APIs (e.g., changing the window title on Desktop, accessing the camera on Android).

### 2. `shared` (The Domain & Data Layer)
**Location:** `/shared/src`

This module holds the "Brain" of your application. It contains pure Kotlin logic that is shared between the Client apps and potentially the Server.
* **Responsibilities:** Networking (API Clients), Database Caching, Domain Models, and Business Logic.
* **Why separate from `composeApp`?** This allows you to reuse your business logic even if you decide to change your UI framework later, or if you want to build a CLI tool using the same logic.

### 3. `server` (The Backend)
**Location:** `/server/src/main/kotlin`

A standalone **Ktor** server application.
* It serves as the backend API for your apps.
* Because it is in the same repo, it can share Data Transfer Objects (DTOs) and Validation Logic directly with the `shared` module, ensuring your API and Client are always in sync.

### 4. `iosApp` (Native iOS Entry)
**Location:** `/iosApp/iosApp`

This is a standard Xcode project acting as a "Shell" for the iOS application.
* It initializes the shared Compose UI (`MainViewController`).
* It handles iOS-specific lifecycle events and settings (`Info.plist`).
* You can mix SwiftUI views here if you need strictly native iOS screens alongside your Shared Compose UI.

### 5. `build-logic` (Build Configuration)
**Location:** `/build-logic`

Custom Gradle plugins that define build conventions. Instead of copy-pasting configuration blocks between modules, we apply plugins like `id("convention.compose")` or `id("convention.kmp")`.

---

## Build & Run

### Android Application
* **IDE:** Select the `composeApp` configuration in the run widget.
* **Terminal:**
  ./gradlew :composeApp:assembleDebug

### Desktop (JVM) Application
* **IDE:** Select the `desktop` configuration in the run widget.
* **Terminal:**
  ./gradlew :composeApp:run

### iOS Application
* **IDE:** Install the "Kotlin Multiplatform Mobile" plugin. Select `iosApp` in the run widget.
* **Xcode:** Open the `iosApp` folder in Xcode and press Run (Cmd+R).

### Web Application
* **Wasm (Modern/Faster):**
  ./gradlew :composeApp:wasmJsBrowserDevelopmentRun
* **JS (Legacy Support):**
  ./gradlew :composeApp:jsBrowserDevelopmentRun

### Server
* **IDE:** Select the `server` configuration.
* **Terminal:**
  ./gradlew :server:run
