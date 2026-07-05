# Native Android Text-To-Speech (TTS) Engine 🗣️

A lightweight, native Android application built in Java that converts user text input into spoken audio using the Android `TextToSpeech` API. 

This project was built to demonstrate a practical understanding of Android hardware service integration, event-driven UI logic, and proper memory management.

## 🚀 Features
* **Live Audio Synthesis:** Converts typed text into speech instantly via an intuitive UI.
* **Custom Configuration:** Configured for `Locale.ENGLISH` with a customized speech rate (`0.9f`) for clearer pronunciation.
* **Memory Safe:** Implements proper Android Activity lifecycle management by shutting down the TTS engine in `onDestroy()` to prevent background memory leaks.
* **Error Handling:** Includes initialization checks to ensure the TTS engine is fully loaded before accepting user input.

## 🛠️ Tech Stack
* **Language:** Java
* **UI/Layout:** XML 
* **Core API:** `android.speech.tts.TextToSpeech`
* **IDE:** Android Studio

## 📸 How It Works
1. The user types a sentence into the `EditText` field.
2. The user clicks the **Speak** button.
3. The app extracts the string, flushes the audio queue (`QUEUE_FLUSH`), and plays the synthesized voice out loud.

## 💻 Code Highlight: Lifecycle Management
One of the core focuses of this mini-project is proper resource management. The TTS engine is explicitly released when the app is closed to free up system memory:

```java
@Override
protected void onDestroy() {
    if (ts != null) {
        ts.stop();
        ts.shutdown();
    }
    super.onDestroy();
}

⚙️ How to Run Locally
Clone this repository to your local machine.
Open the project in Android Studio.
Sync the Gradle files.
Run the app on an Android Emulator or a physical device connected via USB/Wi-Fi debugging. Ensure your device's media volume is turned up!