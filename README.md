<div align="center">

# AgroIoTelligence

**End-to-end operational analytics platform for digitalized greenhouse management**

[![React Native](https://img.shields.io/badge/React_Native-0.81-61DAFB?style=flat&logo=react&logoColor=white)](https://reactnative.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Expo](https://img.shields.io/badge/Expo-54-000020?style=flat&logo=expo&logoColor=white)](https://expo.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-RTDB_+_Auth-FFCA28?style=flat&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Node-RED](https://img.shields.io/badge/Node--RED-IoT_Simulation-8F0000?style=flat&logo=nodered&logoColor=white)](https://nodered.org/)
[![Power BI](https://img.shields.io/badge/Power_BI-Analytics-F2C811?style=flat&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![License](https://img.shields.io/badge/License-Academic-lightgrey?style=flat)](./LICENSE)

*University project — Internet of Things & Cloud Computing · UNIA 2025/26*

</div>

---

## Overview

AgroIoTelligence is a full-stack agricultural intelligence system that consolidates data from multiple heterogeneous sources — IoT sensors, a cross-platform mobile app, and live market data — into a unified Business Intelligence report. The system is designed to support data-driven decision-making in greenhouse operations, covering the entire data lifecycle from sensor simulation to interactive dashboards.

The project demonstrates an end-to-end IoT + BI pipeline built in 25 development hours as part of the *Internet of Things and Cloud Computing* course at the [Universidad Internacional de Andalucía (UNIA)](https://www.unia.es/).

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        AGROIOTELLIGENCE SYSTEM                              │
│                                                                             │
│  ┌───────────────┐         ┌───────────────────────────────────────────┐   │
│  │   NODE-RED    │  MQTT / │              FIREBASE RTDB                │   │
│  │               │  HTTP   │           (Central Data Hub)              │   │
│  │  IoT Sensor   │────────▶│                                           │   │
│  │  Simulation   │         │  ┌─────────────┐  ┌──────────────────┐   │   │
│  │               │         │  │  /sensores  │  │  /cultivos       │   │   │
│  │ · Temperature │         │  │  temperature│  │  species         │   │   │
│  │ · Humidity    │         │  │  humidity   │  │  variety         │   │   │
│  │ · Radiation   │         │  │  radiation  │  │  operations      │   │   │
│  └───────────────┘         │  └─────────────┘  │  costs           │   │   │
│                            │                    └──────────────────┘   │   │
│  ┌───────────────┐         └───────────────────────────────────────────┘   │
│  │ AgroIoTellig. │                   ▲                  │                   │
│  │  Mobile App   │───────────────────┘                  │                   │
│  │               │  read/write                          │ read              │
│  │ React Native  │                                      ▼                   │
│  │   + Expo      │         ┌───────────────────────────────────────────┐   │
│  │               │──CSV──▶ │               POWER BI                    │   │
│  └───────────────┘ export  │                                           │   │
│                            │  Power Query ETL                          │   │
│  ┌───────────────┐         │  · Sensor data   (Firebase REST export)   │   │
│  │  WEB SCRAPING │────────▶│  · Crop data     (CSV from app)           │   │
│  │               │         │  · Market prices (web scraping)           │   │
│  │ Hortofruit.   │         │                                           │   │
│  │ market prices │         │  Dashboard KPIs & Analytics               │   │
│  └───────────────┘         └───────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Key Features

### Mobile Application (React Native + Expo)

| Feature | Description |
|---|---|
| **Authentication** | Secure login via Firebase Authentication |
| **Live Sensor Dashboard** | Real-time readings of temperature, humidity, and solar radiation pulled from Firebase RTDB, with historical records |
| **Crop Data Entry** | Form-based input for species, variety, agricultural operations, and associated costs |
| **CSV Export** | One-tap export of crop records to CSV for downstream analysis in Power BI or Excel |
| **Cross-platform** | Runs on Android, iOS, and web from a single codebase via Expo |
| **Mobile-first UI** | Fully responsive interface with safe-area handling for modern devices |

### Full System

| Feature | Description |
|---|---|
| **IoT Sensor Simulation** | Node-RED flows generate pseudo-random temperature, humidity, and radiation readings on a configurable interval and push them to Firebase RTDB via MQTT/HTTP |
| **Centralized Data Hub** | Firebase Realtime Database acts as the single source of truth for both live sensor streams and crop records entered via the app |
| **ETL Pipeline** | Power Query consolidates three data sources — sensor exports, app CSV, and scraped market prices — into a clean, unified data model |
| **BI Dashboard** | Power BI report with KPIs covering sensor trends, labour costs, and horticultural market prices segmented by product and date |
| **UML Use Case Model** | Formal requirements specification with a UML use case diagram covering all primary actors and system interactions |
| **Market Price Integration** | Web scraping of public horticultural market price sources enriches the BI report with real-world context |

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Mobile App** | React Native 0.81, TypeScript 5.9, Expo 54, React 19 |
| **Backend / Database** | Firebase Realtime Database, Firebase Authentication |
| **IoT Simulation** | Node-RED, MQTT, Node.js |
| **Analytics & BI** | Power BI, Power Query (M language) |
| **DevOps & Tooling** | Git, GitHub, VS Code, Android Studio |
| **Data Interchange** | CSV, JSON, REST |

---

## Screenshots

> App screenshots are available showcasing the authentication screen, live sensor dashboard, crop data entry form, and CSV export flow.

| Login | Sensor Dashboard | Data Entry | CSV Export |
|---|---|---|---|
| *(screenshot)* | *(screenshot)* | *(screenshot)* | *(screenshot)* |

---

## Requirements

### Mobile App

- [Node.js](https://nodejs.org/) >= 18
- [Expo CLI](https://docs.expo.dev/get-started/installation/) (`npm install -g expo-cli`)
- Android emulator (Android Studio) or physical device with Expo Go
- Firebase project with Realtime Database and Authentication enabled

### IoT Simulation

- [Node-RED](https://nodered.org/) >= 3.x
- MQTT broker (e.g., Mosquitto) — or the built-in HTTP nodes for direct Firebase REST calls

### Analytics

- Power BI Desktop (Windows)
- Internet access for web scraping data source refresh

---

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/AgroIoTelligence.git
cd AgroIoTelligence

# 2. Install dependencies
npm install

# 3. Configure environment variables
#    Copy the template and fill in your own Firebase project values
cp .env.example .env.local

# 4. Start the development server
npx expo start

# 5. Open on device
#    Press 'a' for Android emulator, 'i' for iOS simulator, or 'w' for web
```

> **Firebase setup:** Create a project at [firebase.google.com](https://firebase.google.com), enable Realtime Database and Email/Password Authentication, and populate `.env.local` with your project credentials. See `.env.example` for required variables.

---

## Use Cases

```
UC-01  Login               User authenticates with email and password
UC-02  View Sensors        User monitors live temperature, humidity, and radiation readings
UC-03  View History        User browses historical sensor records stored in Firebase
UC-04  Enter Crop Data     User records species, variety, operations, and costs for a crop
UC-05  Export CSV          User exports crop records as a CSV file for external analysis
UC-06  Sensor Simulation   System (Node-RED) generates and pushes periodic sensor readings
UC-07  ETL Refresh         Analyst triggers Power Query to merge sensor, crop, and market data
UC-08  Explore Dashboard   Analyst interacts with Power BI KPIs and filters by date/product
```

---

## Academic Context

| | |
|---|---|
| **Institution** | Universidad Internacional de Andalucía (UNIA) |
| **Programme** | Master's programme — Internet of Things & Cloud Computing |
| **Course** | Internet de las Cosas y Computación en la Nube |
| **Academic year** | 2025/26 |
| **Development effort** | ~25 hours |

### Future Work

- User self-registration with email verification
- Security hardening and Firebase Rules refinement
- Generative AI integration for predictive sensor behaviour modelling
- Push notifications for out-of-range sensor alerts
- Offline-first data entry with background sync

---

## Author

**Simón María Venzal Sánchez**
Universidad Internacional de Andalucía · 2025/26

---

## License

This project was developed as a university assignment and is shared for academic and educational purposes.
