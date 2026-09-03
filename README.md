# SmartBudget-OCR — Android Budget Manager with ML Kit OCR

[![Android](https://img.shields.io/badge/Android-SDK%2034-3DDC84?logo=android&logoColor=white)](./app/build.gradle.kts)
[![Java](https://img.shields.io/badge/Java-17+-ED8B00?logo=openjdk&logoColor=white)](./app/src/main/java)
[![ML Kit](https://img.shields.io/badge/ML%20Kit-OCR-4285F4?logo=google&logoColor=white)](./app/build.gradle.kts)
[![Room](https://img.shields.io/badge/Room-Database-4479A1)](./app/src/main/java/com/example/smartbudget/data)
[![Status](https://img.shields.io/badge/Status-B.Eng.%20Thesis-purple)](.)

> **B.Eng. thesis project** — WSB University, Engineering of Mobile Applications.  
> An Android budget manager that uses **Google ML Kit Text Recognition** to scan receipts via camera and automatically extract expense data, eliminating manual data entry.

---

## ✨ Key Features

### 📷 ML Kit OCR Receipt Scanning
- Point camera at a receipt → ML Kit extracts text in real time
- Parsed amounts and categories saved automatically to Room DB
- Handles both Polish and English receipt formats

### 💰 Budget Management
- Add, edit, and categorize expenses manually or via OCR scan
- Monthly budget limits with visual progress tracking
- Expense history with category breakdown

### 📊 Spending Analytics
- Category-based spending charts
- Monthly overview and comparison
- Export to summary view

### 🏗️ Architecture
- **MVVM** pattern (ViewModel + LiveData)
- **Room DB** for offline-first persistence
- **Repository pattern** for clean data layer separation
- **RecyclerView** with DiffUtil for efficient list updates

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Java 17 |
| Architecture | MVVM + Repository |
| OCR | Google ML Kit Text Recognition v2 |
| Local DB | Room (SQLite) + DAO + LiveData |
| UI | Material Design 3 · RecyclerView · ViewBinding |
| Min SDK | API 26 (Android 8.0) |

---

## 📱 Screenshots

> Screenshots not available in public repository due to university submission constraints.  
> The application was evaluated and graded at WSB University, Engineering of Mobile Applications — B.Eng. capstone project.

---

*Built by [Michał Zalewski](https://github.com/BATTLEMETAL)*
