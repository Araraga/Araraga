<div align="center">

# Arga Aryanta

**Full-Stack Web · Mobile Engineering · IoT & Embedded Systems · 3D CAD**

Purwokerto, Indonesia · Informatics, Universitas Jenderal Soedirman

[![GitHub Followers](https://img.shields.io/github/followers/Araraga?style=flat-square&color=18181B&labelColor=27272A&label=Followers)](https://github.com/Araraga?tab=followers)
[![Public Repos](https://img.shields.io/badge/Repositories-40+-18181B?style=flat-square&labelColor=27272A)](https://github.com/Araraga?tab=repositories)
[![Focus](https://img.shields.io/badge/Focus-Web%20%7C%20Mobile%20%7C%20IoT%20%7C%20CAD-8B6642?style=flat-square)](https://github.com/Araraga)

</div>

---

I build end-to-end digital and hardware-connected products — from **Next.js full-stack apps** and **native/cross-platform mobile apps** to **ESP32/LoRa telemetry ecosystems** and **parametric mechanical 3D CAD**.

### Hardware CAD — Live 360° ASCII Turntables
<sub>Rendered directly from production 3D CAD geometry (`iopakanv3.stl` & `bodystl.stl`) into lightweight zero-JS animated SVGs.</sub>

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://github.com/Araraga/ioternak_app">
        <img src="./assets/iopakan-ascii.svg" alt="IoPakan V3 360° ASCII CAD Animation" width="100%" />
      </a>
      <br />
      <sub><strong>IoPakan V3</strong> — Automated Smart Livestock Feeder · <code>361.8 × 353.1 × 512.5 mm</code></sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/Araraga/nodus-mobile">
        <img src="./assets/nodus-ascii.svg" alt="NODUS V4 360° ASCII CAD Animation" width="100%" />
      </a>
      <br />
      <sub><strong>NODUS V4</strong> — LoRa GPS Mountain Telemetry Node · <code>110.7 × 110.6 × 37.5 mm</code></sub>
    </td>
  </tr>
</table>

---

### Selected Work

| Project | Domain | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| [**Bily Interior Purwokerto**](https://github.com/Araraga/bily-interior-purwokerto) | Full-Stack Web & 3D CAD | `Next.js 15` `Prisma` `Three.js` `OpenCASCADE WASM` | Company profile, full Admin CMS & client 3D preview portal (`.stl` / `.step` / `.obj` / `.glb`) by order code. |
| [**Arsip**](https://github.com/Araraga/arsip-book-sharing) | Android Mobile | `Kotlin` `Jetpack Compose` `Hilt` `Firebase` `ArcGIS` | Location-based physical book sharing & lending app with interactive cover-pin map and WhatsApp handoff. |
| [**Turbion Calibre T-130**](https://github.com/Araraga/turbion-calibre-t130) | Mechanical CAD | `Parametric CAD` `STEP` `STL` `Horology` | One-minute mechanical desk tourbillon — complete BOM, assembly specs, 3D parts & studio renders. |
| [**AtmaLab UAJ**](https://github.com/Araraga/atmalab-uaj) | Full-Stack Web | `Next.js` `TypeScript` `Tailwind CSS` | Integrated laboratory & thermal/cold-chain equipment borrowing platform with K3 safety workflows. |
| [**NODUS Ecosystem**](https://github.com/Araraga/nodus-mobile) | IoT · Mobile · Web | `React Native` `Expo` `React` `Node.js` `LoRa` `MQTT` | End-to-end mountain hiking GPS tracking across firmware, basecamp gateway, cloud API, web & mobile. |
| [**IoTernak Ecosystem**](https://github.com/Araraga/ioternak_app) | Smart Farming IoT | `Flutter` `Node.js` `PlatformIO` `ESP32` | Smart livestock barn monitoring, automated feeding firmware & cross-platform control app. |

---

### Interactive Deep Dives

<details>
<summary><strong>Explore the NODUS IoT Ecosystem (5 repositories)</strong></summary>
<br />

```text
[ Nodus Track (LoRa GPS) ] ──LoRa──▶ [ Nodus Basecamp (ESP8266 + OLED) ]
                                                    │
                                                  MQTT
                                                    ▼
                                       [ Nodus Backend (Node.js) ]
                                           ┌────────┴────────┐
                                           ▼                 ▼
                              [ Nodus Web Dashboard ]  [ Nodus Mobile (Expo) ]
```

- **Mobile App:** [`Araraga/nodus-mobile`](https://github.com/Araraga/nodus-mobile) — Real-time trail map, telemetry cards & route history.
- **Command Center Web:** [`Araraga/nodus-web`](https://github.com/Araraga/nodus-web) — Live Leaflet GPS tracking & device management.
- **Backend Server:** [`Araraga/nodus-backend`](https://github.com/Araraga/nodus-backend) — MQTT ingestion & REST API.
- **Basecamp Gateway:** [`Araraga/nodus-basecamp`](https://github.com/Araraga/nodus-basecamp) — ESP8266 + LoRa E220-400T22D + OLED 128×64.
- **Tracker Firmware:** [`Araraga/nodus-firmware`](https://github.com/Araraga/nodus-firmware) — Portable LoRa GPS tracker node.

</details>

<details>
<summary><strong>Explore the IoTernak Smart Farming Ecosystem (3 public + 2 firmware repos)</strong></summary>
<br />

- **Mobile App:** [`Araraga/ioternak_app`](https://github.com/Araraga/ioternak_app) — Flutter dashboard for barn sensors & feeding schedules.
- **Backend API:** [`Araraga/ioternak_backend`](https://github.com/Araraga/ioternak_backend) — Node.js telemetry & control backend.
- **Web Platform:** [`Araraga/Betternak-Web`](https://github.com/Araraga/Betternak-Web) — Web interface for the IoTernak / Betternak ecosystem.
- **Sensor Monitor:** [`Araraga/iot-tekmes-monitor`](https://github.com/Araraga/iot-tekmes-monitor) — Real-time mechanical engineering sensor dashboard.

</details>

<details>
<summary><strong>Tech Stack & Engineering Toolkit</strong></summary>
<br />

| Area | Technologies |
| :--- | :--- |
| **Web & Backend** | `TypeScript` · `Next.js` · `React` · `Vite` · `Node.js` · `Express` · `Prisma` · `Tailwind CSS` · `SQLite` · `PostgreSQL` |
| **Mobile** | `Kotlin` · `Jetpack Compose` · `Hilt` · `Flutter` · `Dart` · `React Native` · `Expo` · `Firebase` |
| **IoT & Embedded** | `C++` · `PlatformIO` · `ESP32` · `ESP8266` · `LoRa (E220)` · `MQTT` · `Arduino` |
| **3D & CAD** | `Three.js` · `OpenCASCADE (WASM)` · `STEP / STL` · `Plasticity` · `3D Printing (FDM/SLA)` |

</details>

---

<div align="center">

<sub>Open for collaboration on full-stack web, mobile apps, IoT telemetry systems, and custom 3D engineering tools.</sub>

</div>
