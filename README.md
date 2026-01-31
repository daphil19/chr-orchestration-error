This repo serves as a minimally reporoducible example of a KMP project where [compose hot reload](https://github.com/JetBrains/compose-hot-reload) breaks on [KDE linux](https://github.com/JetBrains/compose-hot-reload/issues/469).

To demonstrate the issue, follow the README in [compose hot reload](https://github.com/JetBrains/compose-hot-reload) and start from either Intellij or via the gradle task. Either should produce an exception very close to startup.

Some system details:
  OS: CachyOS x86_64
  Kernel: Linux 6.18.7-2-cachyos
  Uptime: 12 mins
  DE: KDE Plasma 6.5.5
  WM: KWin (Wayland)
  Locale: en_US.UTF-8

This is a Kotlin Multiplatform project targeting Desktop (JVM).

* [/composeApp](./composeApp/src) is for code that will be shared across your Compose Multiplatform applications.
  It contains several subfolders:
  - [commonMain](./composeApp/src/commonMain/kotlin) is for code that’s common for all targets.
  - Other folders are for Kotlin code that will be compiled for only the platform indicated in the folder name.
    For example, if you want to use Apple’s CoreCrypto for the iOS part of your Kotlin app,
    the [iosMain](./composeApp/src/iosMain/kotlin) folder would be the right place for such calls.
    Similarly, if you want to edit the Desktop (JVM) specific part, the [jvmMain](./composeApp/src/jvmMain/kotlin)
    folder is the appropriate location.

### Build and Run Desktop (JVM) Application

To build and run the development version of the desktop app, use the run configuration from the run widget
in your IDE’s toolbar or run it directly from the terminal:
- on macOS/Linux
  ```shell
  ./gradlew :composeApp:run
  ```
- on Windows
  ```shell
  .\gradlew.bat :composeApp:run
  ```

---

Learn more about [Kotlin Multiplatform](https://www.jetbrains.com/help/kotlin-multiplatform-dev/get-started.html)…