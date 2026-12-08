<div align="center">

# SENTINELA OS

**Real-time environmental monitoring with an ESP32, Firebase and a live web dashboard.**

An ESP32 reads temperature, humidity and motion, classifies the environment as *normal*, *attention* or *alert* on the device itself (LEDs and buzzer), and streams every reading to Firebase. A static dashboard shows the live state only while the hardware is really talking, plus the recent trend.

[![CI](https://github.com/WilliamSousaTech/SENTINELA/actions/workflows/ci.yml/badge.svg)](https://github.com/WilliamSousaTech/SENTINELA/actions/workflows/ci.yml)
![ESP32](https://img.shields.io/badge/ESP32-Arduino-E7352C?logo=espressif&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Realtime%20DB-FFCA28?logo=firebase&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-4-FF6384?logo=chartdotjs&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<img src="docs/dashboard.webp" alt="SENTINELA dashboard: hardware online, temperature, humidity, motion detected, NORMAL classification and two trend charts" width="760">

<sub>Screenshot with sample data.</sub>

</div>

## How it works

```mermaid
flowchart LR
    DHT["DHT11<br/>temp + humidity"] --> ESP["ESP32<br/>classify on device"]
    PIR["HC-SR501<br/>motion"] --> ESP
    ESP --> OUT["LEDs green / yellow / red<br/>+ buzzer"]
    ESP -->|PATCH every 3 s: state + heartbeat| S[("/sensores")]
    ESP -->|POST every 3 s| H[("/historico")]
    S --> WEB["Dashboard<br/>online only if heartbeat ≤ 9 s"]
    H --> WEB
```

**Classification** (same rule in the firmware and in the dashboard):

| State | Rule |
|---|---|
| 🔴 Alert | temperature > 35 °C **or** humidity < 30 % |
| 🟡 Attention | temperature 32–35 °C **or** humidity 30–40 % |
| 🟢 Normal | everything else |

## Engineering details

- **Honest "online" badge.** The dashboard only shows live values if the firmware's heartbeat (`ultimoContato`) is less than 9 s old or a new history record has just arrived; otherwise it says the hardware is offline instead of showing stale numbers.
- **Motion is pushed immediately.** A PIR change triggers an out-of-cycle update, so the panel reacts without waiting for the next 3 s tick.
- **Bounded history download.** The dashboard asks Firebase only for the last 120 records (`orderBy="$key"&limitToLast=120`) and sorts by push key, instead of downloading the whole, ever-growing history every 2 seconds.
- **Non-blocking firmware.** Sensor reads, heartbeat, history and Wi-Fi reconnection each run on their own `millis()` timer; invalid DHT reads (`NaN`) are skipped.

## Run it

1. **Firmware:** open `firmware/sentinela.ino` in the Arduino IDE (ESP32 board package + *DHT sensor library*), set your Wi-Fi name and password **only on your machine**, and flash. Pins: DHT11 → 23, PIR → 19, buzzer → 18, LEDs → 25/26/27.
2. **Dashboard:** any static server, for example `python -m http.server`, then open `http://localhost:8000`.

## Limits

A study prototype. The Realtime Database is open for the device to write without authentication and the firmware uses `setInsecure()` for TLS; a production version would use device auth (custom tokens) and certificate pinning. The DHT11 drifts about ±2 °C and ±5 % humidity.

## Author

**William Sousa** · [GitHub](https://github.com/WilliamSousaTech) · MIT License
