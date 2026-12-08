# Callminder ⏰📱

**A Social Accountability Network Built to Beat Procrastination**  
*Google Solution Challenge 2026 Prototype*

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Llama 3](https://img.shields.io/badge/AI-Llama_3-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 📖 Overview

Most to-do lists and reminder apps fail for one simple reason: **notifications are too easy to ignore.** When a silent banner pops up on your phone, it takes less than a second to swipe it away and go back to procrastinating.

**Callminder** solves this by combining **social accountability** with **unignorable alerts**. Instead of relying solely on willpower, Callminder lets you connect with trusted friends, family, or study partners. When you have an important task, your trusted connections have the power to send you a **Remote Nudge**—waking up your phone with a full-screen, incoming-call-style alarm that forces you to take action.

---

## ✨ Key Features

- **🔔 The Remote Nudge (Full-Screen Alarm):** Bypasses silent notifications by allowing trusted friends to remotely trigger a **Native Android Full-Screen Intent**. Even if your screen is locked, the device wakes up with a customized call-style alarm screen.
- **🤖 AI-Powered Task Creation:** Powered by Llama 3, the **Conversational AI Creator** turns plain English (e.g., *"Remind me to submit my lab report every Friday at 5 PM"*) into a structured Callminder with dates, times, and recurrence rules.
- **📝 Classic Minders (Manual Control):** A dedicated manual creation form for precise control over **Task Name, Details, Date, Time, and complex Repetition schedules**.
- **🤝 Social Accountability & Permissions:** Connect with friends, manage exactly who has permission to nudge your device, and track **Reminder History** to see who is staying consistent.
- **🎨 Granular Customization:** Full **Dark/Light Mode** support, customizable snooze timers, and fine-grained notification sound settings.

---

## ⚙️ How It Works

### 1. Remote Nudge Delivery Flow
When a trusted friend triggers a nudge, Firebase syncs the event in real time to wake the target Android device over the lock screen.

```mermaid
flowchart LR
    A[Trusted Friend] -->|Triggers Nudge| B[(Firebase Firestore)]
    B -->|Real-Time Sync| C[Target Android Device]
    C -->|Acquires WakeLock| D[Native fullScreenIntent]
    D -->|Bypasses Lock Screen| E[Full-Screen Call Alarm]
```

### 2. AI-Powered Task Creation Flow
Instead of filling out forms manually, natural language input is parsed into a structured reminder and synced across devices.

```mermaid
flowchart LR
    A[Plain English Prompt] -->|API Request| B[Llama 3 via Groq / OpenRouter]
    B -->|Extracts Date, Time & Repeat| C[Structured Callminder]
    C -->|Saves & Syncs| D[(Firebase Firestore)]
```

---

## 🛠️ Tech Stack

| Layer | Technology | Role in Callminder |
| :--- | :--- | :--- |
| **Frontend** | Flutter (Dart) | Cross-platform UI, state management, and Dark/Light theming |
| **Backend & Database** | Firebase Firestore | Real-time syncing of tasks, social connections, and nudge triggers |
| **Authentication** | Firebase Auth + Native Android Google Sign-In | Fast, secure user onboarding and identity management |
| **AI / NLP** | Llama 3 (via Groq / OpenRouter) | Parses natural language into structured dates, times, and recurrence rules |
| **Native Android** | `fullScreenIntent` & WakeLock API | Wakes locked devices and renders the unignorable full-screen call alarm |

---

## 🚀 Getting Started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (latest stable version)
- Android Studio / Android SDK (for Native Android Intent testing)
- A [Firebase Project](https://console.firebase.google.com/) with Firestore and Google Sign-In enabled
- An API key from [Groq](https://console.groq.com/) or [OpenRouter](https://openrouter.ai/) for Llama 3

### Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/kurocancer/callminder.git](https://github.com/kurocancer/callminder.git)
   cd callminder
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase**
   - Download your `google-services.json` from the Firebase Console.
   - Place it inside `android/app/google-services.json`.

4. **Set up Environment Variables**
   - Create a `.env` file in the root directory and add your LLM API key:
     ```env
     AI_API_KEY=your_groq_or_openrouter_api_key
     ```

5. **Run the app**
   ```bash
   flutter run
   ```

> **Note:** Because the Remote Nudge relies on Native Android `fullScreenIntent` and WakeLock behavior, testing on a **physical Android device** is strongly recommended over an emulator.

---

## 🔐 Android Permissions

To deliver reliable, full-screen accountability alarms, Callminder requires:
- `USE_FULL_SCREEN_INTENT` — Displays the call-style alarm screen over the lock screen.
- `WAKE_LOCK` — Ensures the device wakes up when a remote nudge is received.
- `POST_NOTIFICATIONS` — Required on Android 13+ for alarm and reminder delivery.

---

## 🗺️ Future Roadmap

- [ ] **iOS Support:** Explore CallKit integration for full-screen alerts on iOS.
- [ ] **Group Accountability Pods:** Allow study groups or teams to share collective goals and streak boards.
- [ ] **Smart Snooze Limits:** Let trusted friends cap how many times a user can snooze a critical task.
- [ ] **Analytics Dashboard:** Visual weekly reports showing completion rates and procrastination patterns.

---


## 📽️ Reference video
https://github.com/user-attachments/assets/9d8a20d7-1edb-4196-abd6-c0b18778184d

---

## 👥 Team

- **Johane E Kuro** ([@kurocancer](https://github.com/kurocancer))
- **Devisaran** ([@saran729](https://github.com/saran729))
- **Abinandan** ([@abhinandanc21](https://github.com/abhinandanc21))

---

## 📄 License

This project was built as a prototype for the **Google Solution Challenge 2026** and is distributed under the **MIT License**.

```text
MIT License

Copyright (c) 2026 kurocancer

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```


