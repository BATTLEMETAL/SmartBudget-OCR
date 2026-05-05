[![Kotlin](https://img.shields.io/badge/Kotlin-1.9+-7F52FF?style=flat&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Android](https://img.shields.io/badge/Android-SDK%2034-3DDC84?style=flat&logo=android&logoColor=white)](https://developer.android.com)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Analytics-FFCA28?style=flat&logo=firebase&logoColor=black)](https://firebase.google.com)
[![ML Kit](https://img.shields.io/badge/ML%20Kit-OCR-4285F4?style=flat&logo=google&logoColor=white)](https://developers.google.com/ml-kit)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-1.6-4285F4?style=flat&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![License](https://img.shields.io/badge/License-Academic-lightgrey?style=flat)](./README.md)

# SmartBudget-OCR — Android Budget Manager with ML Kit Receipt Scanning

> B.Eng. thesis project. An Android budget management app with on-device OCR receipt scanning powered by Google ML Kit — snap a receipt photo, extract the amount automatically, and track your spending across categories with Firebase-backed multi-device sync.

---

## 🔍 Core Feature: On-Device OCR Receipt Scanner

The standout feature: **zero-server text recognition** using Google ML Kit's on-device model. No receipt data leaves the phone.

```
┌─────────────────────────────────────────────────────┐
│              OCR Receipt Pipeline                   │
│                                                     │
│  Camera / Gallery                                   │
│       │                                             │
│       ▼                                             │
│  ML Kit Text Recognition                           │
│  (on-device, no network required)                  │
│       │                                             │
│       ▼                                             │
│  Amount Extraction (regex + heuristics)            │
│       │                                             │
│       ▼                                             │
│  Auto-fill Budget Entry Form                       │
│       │                                             │
│       ▼                                             │
│  Firebase Firestore (cloud sync)                   │
└─────────────────────────────────────────────────────┘
```

**Why on-device ML Kit over cloud OCR?**
- ✅ No API cost per scan
- ✅ Works offline (airport, no data)
- ✅ Receipt data stays on device (privacy)
- ✅ ~300ms recognition latency vs. 1-2s cloud round-trip

---

## ✨ Features

### 💰 Budget Tracking
- Add expenses manually or via OCR scan
- Categorise spending (Food, Transport, Entertainment, etc.)
- Monthly budget limits with overspend alerts
- **Material Calendar View** — browse spending history by date

### 🔐 Authentication (3 Methods)
| Method | Implementation |
|---|---|
| Email / Password | Firebase Auth |
| Google Sign-In | Google Play Services Auth |
| Facebook Login | Facebook SDK 16.x |

### 📊 Financial Analytics
- Spending breakdown by category
- Monthly trend charts
- Firebase Analytics for usage insights

### 🎨 Modern UI
- Built with **Jetpack Compose** + **Material Design 3**
- Dark/Light theme support
- Smooth navigation between budget views

---

## 🏗️ Architecture

```
SmartBudget-OCR/
├── UI Layer (Jetpack Compose + Material3)
│   ├── Login / Registration screens
│   ├── Dashboard — monthly overview
│   ├── Add Expense — manual + OCR flow
│   ├── Calendar View — date-based history
│   └── Analytics — category breakdown
│
├── Auth Layer (Firebase)
│   ├── Firebase Auth (email)
│   ├── Google Sign-In
│   └── Facebook Login SDK
│
├── ML Layer (on-device)
│   └── ML Kit Text Recognition v16
│       (Latin script, receipt amount extraction)
│
├── Data Layer
│   ├── Firebase Firestore (cloud sync)
│   ├── Firebase Analytics (usage tracking)
│   └── Gson (local JSON serialisation)
│
└── Build
    ├── Kotlin 1.9 + Gradle KTS
    ├── compileSdk 34, minSdk 24
    └── Firebase BOM 32.7.2
```

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| **Language** | Kotlin 1.9 |
| **UI Framework** | Jetpack Compose + Material Design 3 |
| **Authentication** | Firebase Auth — Email, Google, Facebook |
| **OCR Engine** | Google ML Kit Text Recognition v16 (on-device) |
| **Cloud Sync** | Firebase Firestore + Analytics |
| **Calendar** | Applandeo Material Calendar View |
| **Serialisation** | Gson 2.10 |
| **Min Android** | API 24 (Android 7.0 Nougat) |
| **Target Android** | API 34 (Android 14) |
| **Build System** | Gradle Kotlin DSL |

---

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/BATTLEMETAL/SmartBudget-OCR.git

# 2. Open in Android Studio Hedgehog or newer

# 3. Connect Firebase:
#    - Create project at console.firebase.google.com
#    - Download google-services.json → place in app/

# 4. Enable in Firebase Console:
#    - Authentication (Email, Google, Facebook)
#    - Firestore Database

# 5. Add Facebook App ID to strings.xml:
#    <string name="facebook_app_id">YOUR_APP_ID</string>

# 6. Build and run (device/emulator API 24+)
```

---

## 🎓 Academic Context

This project was developed as a **Bachelor of Engineering thesis** at WSB University, Wrocław. The research question: *"Can on-device ML reduce friction in personal finance tracking enough to change daily behaviour?"*

Key thesis findings:
- On-device OCR achieves **>90% accuracy** on standard supermarket/restaurant receipts
- Manual entry takes ~40s avg; OCR-assisted entry takes ~8s avg (**5× faster**)
- Multi-method auth (Google/Facebook) increased registration completion by reducing form friction

---

## 📋 Roadmap

- [x] Firebase Auth (Email + Google + Facebook)
- [x] ML Kit OCR receipt scanning (on-device)
- [x] Material Calendar View expense history
- [x] Jetpack Compose UI with Material3
- [x] Firebase Analytics integration
- [ ] Budget limit push notifications
- [ ] Export to CSV / PDF report
- [ ] Shared budgets (household/couple mode)
- [ ] Bank statement import (PDF parsing)

---

*B.Eng. thesis project — WSB University Wrocław. Demonstrates on-device ML integration, multi-provider authentication, and modern Android development with Jetpack Compose.*
