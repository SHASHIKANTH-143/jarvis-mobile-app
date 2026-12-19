# Jarvis Mobile App

A native Android AI voice assistant designed to work seamlessly both offline and online. Built with Kotlin and Jetpack Compose, Jarvis offers hands-free wake-word detection and device control.

## Key Features
- **Offline & Online Modes:** Supports local on-device AI processing (Vosk / sherpa-onnx and quantized GGUF models via `llama.cpp`) as well as online cloud mode.
- **Hands-Free Wake Word:** Always-ready activation using a foreground microphone service ("Hey Jarvis").
- **Smart Device Control:** Automates actions on your Android device using `AccessibilityService` and Android Text-to-Speech (TTS).
- **Modern UI:** Clean, responsive interface built with Jetpack Compose (Minimum SDK 28).

## Download & Installation
1. Go to the [Releases](https://github.com/SHASHIKANTH-143/jarvis-mobile-app/releases) page to download the latest APK.
2. Install the APK on your Android device (allow installation from unknown sources if prompted).
3. Grant the required microphone and accessibility permissions on first launch to enable full voice control.

## Tech Stack
- **Language:** Kotlin
- **UI Framework:** Jetpack Compose
- **Voice & AI:** Vosk / sherpa-onnx, `llama.cpp`, Android TTS
