# APEX DESKTOP 2.0

A Linux-inspired Android desktop interface built with Kotlin and native Android Views.

## Included in this starter project

- Desktop wallpaper and top status panel
- Bottom application dock and start menu
- Movable application windows
- Maximize and close window controls
- File Manager, Terminal, Code Editor and Settings interface prototypes
- GitHub Actions workflow for building a debug APK

## Build

The GitHub Actions workflow builds the debug APK on pushes to `main` and can also be started manually from the Actions tab.

The build uses:
- JDK 17
- Gradle 8.9
- Android Gradle Plugin 8.7.3
- Kotlin 2.0.21
- Android compile SDK 35

## Important limitations

This is an early desktop-interface prototype, not a Linux operating system. The Terminal and Code Editor are interface previews; they do not execute shell commands or compile code. The File Manager is not yet connected to Android storage. The status icons are illustrative rather than live device readings.

## Package

`com.apex.desktop`

## Version

2.0 (development starter)
