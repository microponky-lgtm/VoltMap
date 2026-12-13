![VoltMap India Banner](docs/screenshots/00-voltmap-banner.png)

# ⚡ VoltMap India

**Live Multi-Network EV Charger Radar, Highway Trip Planner, Floating Driving HUD & Native Android Auto Cockpit**

[![Live Web App](https://img.shields.io/badge/Live_Web_App-voltmap--9lt.pages.dev-0ea5e9?style=for-the-badge)](https://voltmap-9lt.pages.dev)
[![Android APK](https://img.shields.io/github/v/release/microponky-lgtm/VoltMap?style=for-the-badge&color=10b981&label=Download_APK)](https://github.com/microponky-lgtm/VoltMap/releases/latest)
[![Android Auto](https://img.shields.io/badge/Android_Auto-Native_30fps_Cockpit-3ddc84?style=for-the-badge&logo=androidauto&logoColor=black)](#4-floating-driving-hud--android-auto-cockpit)
[![100% Free](https://img.shields.io/badge/100%25_Free-Zero_Login_%C2%B7_Zero_Ads-f59e0b?style=for-the-badge)](#coverage--honest-limitations)

[Open Web App](https://voltmap-9lt.pages.dev) · [Download Latest APK](https://github.com/microponky-lgtm/VoltMap/releases/latest) · [Features](#key-features) · [Why VoltMap](#what-makes-voltmap-unique) · [Screenshots](#screenshots) · [Install](#quick-install) · [Disclaimer](#privacy--disclaimer)

---

> [!TIP]
> **No account, no wallet reload, no ads.** Open [voltmap-9lt.pages.dev](https://voltmap-9lt.pages.dev) on any phone or install the Android APK to see real-time free guns, GST-inclusive `₹/kWh` prices, and highway reliability before you drive.

---

## Key Features

### 1. 1-Tap Cheapest ↔ Nearest Switching & Deep Filters
Stop guessing which charger is actually open or affordable. Flip between **Nearest** and **Cheapest** in one tap with **GST-inclusive `₹/kWh` tariffs** shown upfront across Web, Phone HUD, and Android Auto.

- **Network / CPO Filter**: Filter across Statiq, Tata Power EZ Charge, Zeon Charging, and roaming partner networks.
- **Power & Gun Filter**: Switch between **DC Fast** and **AC Slow**, and filter by exact connector (`CCS2`, `Type 2`, `GB/T`).
- **Speed, Price & Status Controls**: Set **Minimum Speed (`kW`)**, **Maximum Price (`₹/kWh`)**, **Free Only** (open gun right now), and **Public Only**.

### 2. Intelligent EV Highway Trip Planner
Plan intercity drives built around how EVs actually behave on Indian highways:
- **Range & Battery-Aware Planning**: Automatically schedules charging stops matched to your car's real range and battery percentage.
- **Elevation-Aware Routing**: Factors in climbs and descents (ghats, hills, and highway gradients) so arrival estimates stay realistic.
- **Automatic Backup Chargers**: Identifies nearby backup fast chargers along every stop so a busy or offline gun never strands your trip.
- **Saved Trips Vault + 1-Tap Send to Car**: Store planned routes offline in your **Saved Trips Vault** and push your active trip straight to Android Auto in one tap.

### 3. Live Charger Analytics & Ghost Charger Detection
Know whether a charger is genuinely reliable before taking a 15 km highway detour:
- **~200+ Highway Route Chargers Watched 24×7**: Continuously tracks high-traffic stations across India's most-used expressways and flags chronically broken **"Ghost Chargers"** automatically.
- **Custom 7-Day Tracking for Any Charger**: Tap **Track 7d** on any charger you care about — near your home, office, or weekend route — to build custom hourly **Offline, Availability & Busyness** charts and spot the quietest hours to plug in.

### 4. Floating Driving HUD & Android Auto Cockpit
Designed for glanceable, distraction-free awareness while driving:
- **Floating Driving HUD**: A compact, draggable live charger radar that floats cleanly over Google Maps on your phone.
- **Native 30fps Android Auto Cockpit**: Smooth live charger radar right on your car's infotainment display with a directional **heading cone** and adaptive day/night contrast.
- **Google Maps ETA Coexistence**: Keeps your active Google Maps turn-by-turn navigation and live ETA running seamlessly alongside VoltMap.
- **Backup Free & 30-Min "Notify Free" Alerts**: Switch to a free backup charger in one tap, or tap **Notify Free** on a busy station to get alerted the moment a gun opens up.

---

## What Makes VoltMap Unique

Indian EV drivers normally juggle **5+ separate CPO apps** just to check whether one highway charger is free and working. VoltMap brings everything into one fast cockpit:

| Everyday EV Pain Point | How VoltMap Solves It |
| :--- | :--- |
| Switching across 4–5 CPO apps mid-drive | **Single unified live map** across major networks & roaming partners |
| Hidden GST & tariff surprises | **GST-inclusive `₹/kWh` pricing** with 1-tap **Cheapest ↔ Nearest** |
| Driving to a "green" pin that is actually dead | **Ghost Charger Detection** + hourly Offline, Availability & Busyness history |
| Guessing highway range on climbs & ghats | **Elevation & range-aware Trip Planner** with automatic **backup chargers** |
| Losing Google Maps in the car | **Native Android Auto radar** that coexists with live Google Maps ETA |
| Forced logins, wallets & paywalls | **100% free, zero login, zero ads, zero subscriptions** |

---

## Coverage & Honest Limitations

VoltMap is an independent project built with **limited investment** using the best free and publicly available resources — keeping it **100% free forever** for India's EV community.

- **Supported Networks**: Live gun availability, kW speeds, and tariffs across **3 core live networks** — **Statiq**, **Tata Power EZ Charge**, and **Zeon Charging** — plus all **roaming partner CPOs** visible through them (including **GLIDA**, **BPCL**, **ChargeZone**, **EarthtronEV**, **Statiq × TATA.ev**, and more).
- **Tata Power EZ Charge Tariffs (Estimated `*`, Not Live)**: While Tata Power EZ Charge **gun availability & status are live**, Tata Power does not publish live per-station pricing publicly without login. VoltMap displays **estimated GST-inclusive rates marked with `*`** for quick comparison — always check the official Tata Power EZ Charge app for the exact live tariff before plugging in.
- **Standalone Networks**: Smaller independent CPOs that are not integrated with these networks are not listed yet. For independent local networks, please continue checking their dedicated apps alongside VoltMap.

---

## Screenshots

> [!NOTE]
> Screenshots below automatically render as soon as the matching PNG files are added to `docs/screenshots/`.

### Android Auto Cockpit (Car Infotainment)
![VoltMap Android Auto Cockpit](docs/screenshots/01-android-auto-cockpit.png)
*Native 30fps EV charger radar on the car screen with live pins, heading cone, Google Maps ETA coexistence, and 1-tap Navigate / Backup Free controls.*

### Live Charger Radar & Highway Trip Planner
| Live Multi-Network Map | Elevation-Aware Highway Trip Planner |
| :---: | :---: |
| ![Live Multi-Network Map](docs/screenshots/02-web-live-map.png) | ![Highway Trip Planner](docs/screenshots/03-trip-planner.png) |

### Live Charger Analytics & Phone HUD Vault
| Hourly Analytics & Ghost Detection | Phone HUD & Saved Trips Vault |
| :---: | :---: |
| ![Charger Analytics](docs/screenshots/04-charger-analytics.png) | ![Phone HUD & Saved Trips Vault](docs/screenshots/05-phone-hud-vault.png) |

---

## Quick Install

### Option 1 — Instant Web App (Android, iPhone & Desktop)
1. Open **[voltmap-9lt.pages.dev](https://voltmap-9lt.pages.dev)** in Chrome or Safari.
2. Tap **Add to Home Screen** (or **Install App**) for a full-screen app experience — zero sign-up required.

### Option 2 — Android Phone & Android Auto APK
1. Download the latest signed APK from **[GitHub Releases](https://github.com/microponky-lgtm/VoltMap/releases/latest)**.
2. Tap the downloaded APK to install (allow *Install unknown apps* if prompted).
3. Open **VoltMap** and grant **Location (GPS)**, **Notifications** (for *Notify Free* alerts), and **Display over other apps** (for the Floating HUD).
4. **Enable VoltMap in Android Auto**:
   - On your phone, go to **Settings → Connected devices → Android Auto → Version** and tap **Version** 10 times to enable *Developer settings*.
   - Open the top-right **⋮ menu → Developer settings** and check **Unknown sources**.
   - Connect to your car — **VoltMap** will appear right in your Android Auto app launcher.

---

## Privacy & Disclaimer

> [!IMPORTANT]
> - **Independent Community Project**: VoltMap is an independent, non-commercial tool built for Indian EV drivers. It is **not affiliated with, endorsed by, or officially partnered with** Statiq, Tata Power EZ Charge, Zeon Charging, Google, or any charging network operator. All brand names and trademarks belong to their respective owners.
> - **Live Data & Estimated Pricing**: Charger availability, connector power (`kW`), and tariffs (`₹/kWh`) are displayed as reported by public network feeds and may occasionally lag or differ at the physical station. **Tata Power EZ Charge rates are estimated (`*`) and not live.** Always verify final pricing and charger status on the official CPO app before starting a session.
> - **Road Safety**: Always prioritize safe driving and obey local traffic laws. Configure filters, trip routes, and Saved Trips while parked — never interact with your phone screen while driving.
> - **Privacy First**: VoltMap requires **no account, no login, and no personal profile**. GPS location is used strictly on-device and to find nearby public charging stations.

---

**Built for India's EV drivers — drive further, wait less, pay smarter.** ⚡
