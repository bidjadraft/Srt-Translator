# Gemini SRT Translator for Android

A professional Android application designed to translate SRT subtitle files into multiple languages using the Google Gemini API.

## Overview

This application provides a mobile-first solution for subtitle translation. It leverages the Gemini API to provide high-quality, context-aware translations while strictly preserving the original SRT structure and timestamps.

## Key Features

* **Android Native Interface:** Built with Jetpack Compose for a smooth and modern user experience.
* **Gemini API Integration:** Fast and accurate translations using a personal Gemini API key.
* **Multi-Language Support:** Translate a single source file into several target languages simultaneously.
* **Format Integrity:** Ensures all timestamps (`00:00:00,000`) and sequence numbers remain untouched.
* **Local File Management:** Import SRT files from your device and export translated versions directly to your storage.

## Setup Guide

1.  **Obtain API Key:** Generate a Gemini API key from [Google AI Studio](https://aistudio.google.com/).
2.  **Install Application:** Download and install the latest `.apk` from the releases section.
3.  **Configure Key:** Open the app settings and enter your API key to enable translation services.

## Usage Instructions

1.  **Select File:** Tap the "Select SRT" button to choose a subtitle file from your Android device.
2.  **Select Languages:** Choose your desired target languages.
3.  **Process:** Press "Translate" and monitor the progress as the AI processes the text.
4.  **Save:** Once completed, the translated files will be saved to your `Downloads` folder.

## Technical Specifications

* **Platform:** Android (Kotlin)
* **AI Model:** Gemini 1.5 Flash / Pro
* **Permissions:** Requires storage access to read and write subtitle files.

## Contributing

Contributions to the translation logic or the UI are welcome. Please open an issue or submit a pull request for any proposed changes.
