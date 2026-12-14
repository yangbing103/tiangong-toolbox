# Tiangong Toolbox

A lightweight, native Kotlin Android utility suite integrating daily productivity tools and hardware-sensor diagnostics into a clean, high-contrast interface.

## Features

- **All-in-One Daily Utilities**: Quick-access everyday calculators, converters, and system helpers without bloat.
- **Hardware & Sensor Diagnostics**: Real-time inspection of device sensors (accelerometer, gyroscope, compass, light, proximity, and display metrics).
- **Clean Material UI**: High-contrast, distraction-free layout optimized for fast one-handed operation.
- **Lightweight & Native**: Built natively in Kotlin with minimal background overhead and fast cold-start performance.

## Tech Stack

- **Language**: Kotlin
- **Platform**: Android (Native SDK)
- **Architecture**: Modular utility architecture with ViewBinding / Jetpack components
- **Build System**: Gradle

## Getting Started

### Prerequisites

- Android Studio Ladybug (or newer)
- JDK 17+
- Android SDK (Min SDK 24+)

### Build & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/yangbing103/tiangong-toolbox.git
   ```
2. Open the project folder in **Android Studio**.
3. Verify `local.properties` (ensure any third-party SDK keys or signing configs remain local and excluded from version control).
4. Sync Gradle and run the `app` module on an emulator or physical Android device.

## Project Structure

```text
tiangong-toolbox/
├── app/
│   ├── src/main/
│   │   ├── java/com/tiangong/toolbox/   # Core activities, fragments & utility modules
│   │   ├── res/                         # Layouts, themes & vector assets
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── gradle/
└── README.md
```

## Contributing

Contributions, bug reports, and feature suggestions are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-tool`)
3. Commit your changes (`git commit -m 'Add new utility module'`)
4. Push to the branch (`git push origin feature/amazing-tool`)
5. Open a Pull Request

## License

Distributed under the **MIT License**. See `LICENSE` for more information.
