# 🎓 RFID-Based Exam Entry System

![Platform](https://img.shields.io/badge/Platform-ESP32-blue?style=flat-square)
![Sensor](https://img.shields.io/badge/Sensor-RFID%20%7C%20Fingerprint-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

A smart, dual-authentication exam hall entry system built on **ESP32** that combines **RFID card scanning** and **fingerprint verification** to ensure only registered students gain access — with automatic **attendance logging**.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Hardware Used](#hardware-used)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [How It Works](#how-it-works)
- [Admin Operations](#admin-operations)
- [Setup & Installation](#setup--installation)
- [Future Improvements](#future-improvements)

---

## 🧠 Overview

Traditional exam entry systems rely on manual ID checks, which are time-consuming and prone to impersonation. This project automates the process using a **two-factor authentication** approach:

1. **RFID Card** — Student taps their registered card
2. **Fingerprint** — Biometric identity is verified

Only when both factors match is entry granted and attendance recorded — ensuring accuracy and preventing proxy attendance.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🪪 RFID Scan | Reads student ID card using RFID module |
| 🔏 Fingerprint Verification | Matches fingerprint using R305/R307 sensor |
| ✅ Dual Authentication | Entry only granted when both factors match |
| 📋 Attendance Logging | Auto-logs entry timestamp per student |
| 👤 Admin: Add Fingerprint | Enroll new student fingerprints via admin mode |
| 🗑️ Admin: Delete Fingerprint | Remove fingerprints of exited/invalid students |
| 🚫 Unauthorized Alert | Denies access and flags mismatches |

---

## 🔧 Hardware Used

| Component | Purpose |
|---|---|
| **ESP32** | Main microcontroller — handles logic, WiFi, and serial comms |
| **RFID Module (RC522 or compatible)** | Reads student RFID cards |
| **Fingerprint Sensor (R305 / R307)** | Captures and matches biometric fingerprint |
| **LCD Display (optional)** | Shows entry status messages |
| **Buzzer (optional)** | Audio feedback on access grant/deny |
| **Power Supply** | 3.3V / 5V regulated supply for ESP32 and peripherals |

---

## 🏗️ System Architecture

```
Student Arrives
      │
      ▼
[RFID Card Scan] ──── Not Registered? ──► Access Denied ❌
      │
   Registered
      │
      ▼
[Fingerprint Scan] ── Mismatch? ────────► Access Denied ❌
      │
   Match
      │
      ▼
[Entry Granted ✅] + [Attendance Logged 📋]
```

> See the `Block daigram/` folder for the full hardware connection diagram.

---

## 📁 Repository Structure

```
RFID-Project/
│
├── Block daigram/          # Circuit/system block diagram
├── FINGER_ADD/             # Code module for enrolling new fingerprints
├── FINGER_DELETE/          # Code module for deleting stored fingerprints
├── alogrithms/             # Core matching and verification logic
├── full code/              # Complete integrated project code
├── model pics/             # Project build photos
└── title                   # Project title/cover file
```

---

## ⚙️ How It Works

### Student Entry Flow
1. Student presents their **RFID card** to the reader.
2. ESP32 reads the card UID and checks it against the registered student database.
3. If valid, the system prompts for a **fingerprint scan**.
4. The R305/R307 sensor captures the fingerprint and matches it against the stored template for that student.
5. On a successful match → **entry is granted** and the **timestamp is logged**.
6. On a mismatch or unregistered card → **entry is denied** with an alert.

---

## 🔐 Admin Operations

### ➕ Adding a Fingerprint (`FINGER_ADD/`)
- Admin triggers enroll mode (via button or serial command)
- Student places finger on sensor **twice** for template capture
- Template is stored at a specific ID slot in the sensor memory
- Linked to the corresponding RFID UID

### ➖ Deleting a Fingerprint (`FINGER_DELETE/`)
- Admin selects the ID slot to delete
- Fingerprint template is erased from sensor memory
- Corresponding RFID entry can be invalidated

---

## 🚀 Setup & Installation

### Prerequisites
- Arduino IDE (or PlatformIO)
- ESP32 board package installed
- Libraries required:
  - `Adafruit Fingerprint Sensor Library`
  - `MFRC522` (for RFID)
  - `Wire.h`, `SPI.h` (built-in)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/Amrutkumarbh/RFID-Project.git

# 2. Open the full code in Arduino IDE
#    File → Open → full code/

# 3. Install required libraries via Library Manager

# 4. Select Board: ESP32 Dev Module
#    Tools → Board → ESP32 Arduino → ESP32 Dev Module

# 5. Set the correct COM Port and upload
```

### Wiring
Refer to the `Block daigram/` folder for pin connections between:
- ESP32 ↔ RFID Module (SPI)
- ESP32 ↔ Fingerprint Sensor R305/R307 (UART)

---

## 🔮 Future Improvements

- [ ] Web dashboard for real-time attendance monitoring
- [ ] Cloud sync of attendance logs (Firebase / Google Sheets)
- [ ] SMS/email alert to invigilator on unauthorized access
- [ ] OTA firmware updates via ESP32 WiFi
- [ ] Multi-exam session support with time-slot locking

---

## 👨‍💻 Author

**Amrutkumarbh**
- GitHub: [@Amrutkumarbh](https://github.com/Amrutkumarbh)

---


> ⭐ If you found this project helpful or interesting, consider giving it a star on GitHub!
