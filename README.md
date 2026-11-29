# TITAN

### Android Automation, Touch Scripting, Gaming Optimization and ESP32 Toolkit

TITAN is an all-in-one Android control center combining terminal access, touch automation, scheduled jobs, gaming optimization, floating cursors and ESP32 hardware tools.

Designed to bring multiple utilities together in a single Android application.

---

## Project Information

| Property | Details |
|---|---|
| Project | TITAN |
| Package | com.titan.app |
| APK Version | 1.0 |
| Manual Version | 2.0 |
| Platform | Android |
| Minimum Android | Android 8.0+ |
| Architecture | Android application |

## Download

Get the latest available build from this repository.

**TITAN Android Application**

[Download TITAN APK](release/TITAN.apk)

**User Documentation**

[Download TITAN User Manual (PDF)](release/TITAN_User_Manual.pdf)

### Installation

1. Download TITAN.apk.
2. Open the downloaded APK.
3. Allow installation from your file manager if Android requests it.
4. Install the application.
5. Open TITAN and run Doctor.
6. Grant permissions when required by individual features.

Note: Android may display a security warning when installing applications outside the Play Store.

---

## Features

### 1. Terminal and Command Input

TITAN provides a command interface and a full terminal experience.

Features:
- Execute shell commands.
- Run scripts using file paths.
- Live command output.
- Full terminal through ttyd.
- Save and reuse command snippets.
- Clipboard integration.
- Contacts and notification helpers.
- Export command logs.

Example:

```bash
termux-notification -t TITAN -c Hello
termux-tts-speak 'Hello from TITAN'
