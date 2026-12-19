# 💧 Clear Drop: Smart Water Quality Monitoring

> **Know if your water is safe to drink.**
> Clear Drop measures what is dissolved and floating in water, then tells you in plain words whether to drink it.

![Status](https://img.shields.io/badge/status-working%20prototype-0a86ad)
![Board](https://img.shields.io/badge/board-ESP32--S3-0a86ad)
![Sensors](https://img.shields.io/badge/sensors-TDS%20%7C%20Turbidity-0a86ad)
![Dashboard](https://img.shields.io/badge/dashboard-HTML%20%2F%20CSS%20%2F%20JS-0a86ad)
![Team](https://img.shields.io/badge/team-Binary%20Brains-0a86ad)

🌐 **Live website:** `https://<your-username>.github.io/<repo-name>/` *(see [Hosting the website](#-hosting-the-website))*

---

## 📌 Overview

**Clear Drop** is an IoT-based water quality monitor built by **Team Binary Brains**. An **ESP32-S3** reads a **TDS probe** and a **turbidity sensor**, converts the signals into **ppm** and **NTU** values, and sends them to a web dashboard. The dashboard shows live numbers, a short trend line and one clear verdict.

| Indicator | Unit | What it tells us |
|-----------|------|------------------|
| **TDS** (Total Dissolved Solids) | ppm | How much dissolved minerals and salts are in the water |
| **Turbidity** | NTU | How cloudy the water is (suspended particles) |

## 🎯 Problem Statement

Unsafe water often looks and tastes fine until it causes harm. Laboratory testing is slow and costly, and most people have no quick way to check the water they drink every day. Clear Drop gives a fast, low-cost, real-time check and explains the result in words anyone can understand.

## ✨ Key Features

- **Real-time monitoring:** live TDS and turbidity readings, refreshed every 2 seconds.
- **Plain-language verdict:** *Safe to drink*, *Use caution* or *Not safe to drink*, with a one-line reason.
- **Early contamination alert:** the status turns amber or red as soon as a reading leaves the safe range.
- **Trend sparklines:** a short history line next to each reading shows how values are moving.
- **Visual water drop:** the drop on the dashboard turns murkier as turbidity and TDS rise.
- **Two ways to connect:** read the device over **USB (Web Serial)** or **Wi-Fi (HTTP)**.
- **Demo mode:** try the dashboard without hardware, using simulated readings or two sliders.
- **IoT and cloud ready:** the sensor node is wireless, so readings can reach a dashboard from anywhere.

## 🖥️ Dashboard Walkthrough

The website has five parts, from top to bottom:

```text
┌──────────────────────────────────────────────────────────────┐
│  💧 Clear Drop      Readings · How it works · Safe levels · Team │
├──────────────────────────────────────────────────────────────┤
│  Know if your water is safe to drink.        ┌───────────────┐  │
│  [See the readings] [Meet the team]          │   💧  (drop)   │  │
│                                              │ ● Safe to drink│  │
│                                              │ 180 ppm TDS ╱╲╱│  │
│                                              │ 0.6 NTU     ──╱│  │
│                                              │ [TDS slider]   │  │
│                                              │ [NTU slider]   │  │
│                                              │ [Connect USB]  │  │
│                                              │ [ESP32 IP][WiFi]│  │
│                                              └───────────────┘  │
├──────────────────────────────────────────────────────────────┤
│  How Clear Drop works: 3 steps                                  │
│  What it does for you: monitoring · IoT ready · alerts          │
│  What the numbers mean: TDS table + turbidity table             │
│  Team Binary Brains · Support the project                       │
└──────────────────────────────────────────────────────────────┘
```

1. **Live readings panel:** the animated water drop, the verdict, the TDS and turbidity values with sparklines, the demo sliders and the USB / Wi-Fi connect controls.
2. **How it works:** three steps, from sensing to verdict.
3. **What it does for you:** real-time monitoring, IoT and cloud readiness, early contamination alerts.
4. **What the numbers mean:** the guide-value tables below.
5. **Team and mission.**

## ⚙️ How It Works

```mermaid
flowchart LR
    A[💧 Water sample] --> B[TDS probe]
    A --> C[Turbidity sensor]
    B --> D[ESP32-S3<br/>reads signals,<br/>converts to ppm and NTU]
    C --> D
    D -->|USB serial<br/>115200 baud| E[Web dashboard]
    D -->|Wi-Fi<br/>GET /data| E
    E --> F{Verdict}
    F -->|all in range| G[✅ Safe to drink]
    F -->|one reading borderline| H[⚠️ Use caution]
    F -->|one reading too high| I[❌ Not safe to drink]
```

1. **Sensors read the water.** The TDS probe measures dissolved solids; the turbidity sensor measures cloudiness.
2. **The ESP32-S3 checks it.** The board turns sensor signals into ppm and NTU values.
3. **The website shows the answer.** You see the numbers, a trend line and a verdict.

## 📊 Guide Values

The verdict uses these common guide values for drinking water.

**TDS (total dissolved solids)**

| Reading | Meaning | Status |
|---------|---------|--------|
| under 300 ppm | Excellent | ✅ Safe |
| 300 to 600 ppm | Good | ✅ Safe |
| 600 to 1200 ppm | Caution | ⚠️ Use caution |
| over 1200 ppm | Unsafe | ❌ Not safe |

**Turbidity (cloudiness)**

| Reading | Meaning | Status |
|---------|---------|--------|
| 1 NTU or less | Clear | ✅ Safe |
| 1 to 5 NTU | Caution | ⚠️ Use caution |
| over 5 NTU | Unsafe | ❌ Not safe |

**Verdict logic:** each reading gets its own level (safe, caution or unsafe) and the **worst of the two** becomes the final verdict. For example, perfectly clear water with a TDS of 800 ppm is shown as *Use caution*.

```mermaid
flowchart TD
    S[New TDS + turbidity reading] --> T{TDS level}
    S --> U{Turbidity level}
    T -->|"≤ 600 ppm"| T0[Level 0]
    T -->|"601 – 1200 ppm"| T1[Level 1]
    T -->|"> 1200 ppm"| T2[Level 2]
    U -->|"≤ 1 NTU"| U0[Level 0]
    U -->|"1 – 5 NTU"| U1[Level 1]
    U -->|"> 5 NTU"| U2[Level 2]
    T0 & T1 & T2 & U0 & U1 & U2 --> M[Final level = the higher of the two]
    M --> R[0 Safe · 1 Caution · 2 Not safe]
```

> ⚠️ These are common guide values, not a laboratory test. Sensor readings also depend on calibration and on supply voltage, so always check that the board is powered correctly.

## 🔌 Device Data Format

The dashboard accepts one JSON object per reading with two fields: `tds` (ppm) and `ntu`.

```json
{"tds": 182, "ntu": 0.6}
```

| Connection | How the dashboard reads it |
|------------|----------------------------|
| **USB** (Web Serial) | One JSON line per reading at **115200 baud**, ending with a newline. Works in **Chrome or Edge** on a laptop. |
| **Wi-Fi** | The dashboard polls `http://<esp32-ip>/data` every **2 seconds** and expects the same JSON. The laptop and ESP32 must be on the same network. |

Example firmware output (Arduino):

```cpp
// Print one JSON reading per line over serial at 115200 baud
Serial.print("{\"tds\":");  Serial.print(tdsPpm);
Serial.print(",\"ntu\":");  Serial.print(turbidityNtu, 1);
Serial.println("}");
```

## 🧰 Tech Stack

| Layer | Technology |
|-------|------------|
| Microcontroller | ESP32-S3 |
| Sensors | TDS probe, turbidity sensor |
| Firmware | Arduino code (sensor reading, ppm and NTU conversion, threshold logic) |
| Dashboard | Single-file HTML, CSS and vanilla JavaScript, with inline SVG graphics |
| Device link | Web Serial API (USB) and HTTP `fetch` (Wi-Fi) |

## 👥 Team Binary Brains

| Member | Primary Domain | Key Contributions |
|--------|----------------|-------------------|
| **Ahmad Agha** | Error Analysis, Web Interface & Pitching | Root-cause analysis of errors, building and presenting the web dashboard, problem framing and pitching |
| **Saad Ahmed** | Hardware | Physical assembly, sensor integration, wiring and setup reliability |
| **Bashir Salman** | Arduino & Microcontroller Setup | Microcontroller configuration, sensor code, reading and processing logic, threshold support |

### 🙋 My Role: Ahmad Agha

- **Error detection and root-cause analysis:** investigated errors and unexpected behaviour as they appeared and traced them to their source.
- **Web interface and visual presentation:** structured the dashboard to communicate TDS and turbidity readings, safety verdicts, guide values and workflow clearly.
- **Problem framing and pitching:** explained why water quality monitoring matters, defined the problem and solution, and presented the project.

**Mission:** keep water safe and clean through real-time, IoT-based monitoring that supports sustainable water management.

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# 2. Upload the firmware to the ESP32-S3
#    Open the sketch in the Arduino IDE, select your ESP32-S3 board and upload.

# 3. Open the dashboard
#    Double-click index.html (use Chrome or Edge for USB mode).
```

**Try it without hardware:** open `index.html` and drag the two sliders. The verdict, the drop colour and the trend lines update instantly.

**Connect the real device:**
1. Power the ESP32-S3 with the sensors connected.
2. Click **Connect by USB** and choose the board's serial port. (Close the Arduino Serial Monitor first.)
3. Or type the ESP32 address and click **Connect by Wi-Fi**.
4. The note under the panel changes to *Live from your ESP32-S3*. Click **Resume demo** to go back to demo readings.

### Hardware checklist

- [ ] ESP32-S3 board
- [ ] TDS sensor and module
- [ ] Turbidity sensor and module
- [ ] Jumper wires and breadboard
- [ ] USB cable and a stable power supply

## 🌐 Hosting the Website

The dashboard is one file, so it works on **GitHub Pages**:

1. Make sure the file is named `index.html` in the repository root.
2. Go to **Settings → Pages**.
3. Under **Source** choose **Deploy from a branch**, then **main** and **/ (root)**, and save.
4. After about a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

> **Note:** USB mode works on the hosted site. Wi-Fi mode calls an `http://` address, which browsers block from an `https://` page, so use Wi-Fi mode by opening `index.html` locally.

## 🛣️ Future Improvements

- Add more sensors, such as pH and temperature
- Cloud data logging and long-term trend history
- Mobile alerts when water becomes unsafe
- Calibrate against lab-tested samples
- Design a waterproof enclosure for field use

## ⚠️ Disclaimer

Clear Drop is an educational prototype. Its readings are indicative only and are **not** a replacement for certified laboratory water testing.

## 📬 Contact

**Ahmad Agha**, Mechatronics Engineering Student, Sialkot, Punjab
✉️ ahmad.mechtro@gmail.com

---

⭐ If you find this project useful, consider giving it a star!
