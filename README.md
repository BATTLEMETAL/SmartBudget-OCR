# SmartBudget OCR - Android Budget Manager

[![Android](https://img.shields.io/badge/Android-SDK%2026+-3DDC84?logo=android)](.)
[![Java](https://img.shields.io/badge/Java-17+-ED8B00?logo=openjdk)](.)
[![Thesis](https://img.shields.io/badge/WSB%20University-Engineering%20Thesis-blue)](.)

SmartBudget OCR is an Android personal finance manager with a built-in receipt scanner using OCR (ML Kit). Engineering thesis project - WSB Wroclaw 2025.

---

## Features

| Feature | Description |
|---|---|
| Receipt Scanning | OCR with Google ML Kit - extracts amounts and categories automatically |
| Expense Dashboard | Weekly/monthly charts with MPAndroidChart |
| Offline-First | Room Database - works without internet |
| Categories | Automatic expense categorization |

## Tech Stack

- **Platform:** Android SDK 26+, Java 17+
- - **OCR:** Google ML Kit (Text Recognition v2)
  - - **Database:** Room (SQLite)
    - - **Charts:** MPAndroidChart
      - - **Architecture:** MVVM + Repository
       
        - ## Quick Start
       
        - ```bash
          git clone https://github.com/BATTLEMETAL/SmartBudget-OCR.git
          # Open in Android Studio Hedgehog or newer
          # Build and Run (API 26+)
          ```

          ## Context

          Engineering thesis at WSB University Wroclaw, degree program:
          **Mobile Application Engineering and IT Systems** (2021-2025)
          
