# EDC_Parking_Sensor_Firmware_V1.0
Engineering Design Club Parking Sensor Firmware Code

# Parking Sensor — Project README
README written By Claude AI in association with Sean Wirtz
---

## Table of Contents
1. [Project Overview](#project-overview)
2. [Hardware](#hardware)
3. [Software & Tools Setup](#software--tools-setup)
4. [Repository Structure](#repository-structure)
5. [Code Structure](#code-structure)
6. [GitHub Workflow](#github-workflow)
7. [Documentation Standards](#documentation-standards)
8. [Key ESP32 Concepts for New Contributors](#key-esp32-concepts-for-new-contributors)

---

## Project Overview

This project is a solar-powered parking sensor built around an ESP32 microcontroller and a JSN-B02 waterproof ultrasonic distance sensor. The sensor periodically checks whether a parking space is occupied and sends that data to a web API when the state changes (empty → occupied, or occupied → empty). A companion website is planned for a future phase.

**Core behavior:**
- Wakes from deep sleep every 5 minutes (configurable)
- Takes a distance reading from the JSN-B02
- Compares reading to last known state (stored in RTC memory — survives sleep)
- If state changed: connects to WiFi, sends HTTP POST to API, disconnects
- Returns to deep sleep

---

## Hardware

| Component | Part | Notes |
|---|---|---|
| Microcontroller | ESP32-DEVKITC-32UE | Main MCU. 3.3V logic. Has WiFi + Bluetooth |
| Distance Sensor | JSN-B02 | Waterproof ultrasonic. Communicates over UART |
| Battery | 18650 LiPo (2600mAh) | With JST connector |
| Solar Charge Controller | HiLetgo CN3791-based board | Manages solar → LiPo charging |
| Boost Converter | MT3608 | Steps LiPo 3.7V up to 5V for system power |
| Solar Panel | DFRobot 2W panel | 6V output |

**Important hardware note — 3.3V logic:**
Unlike Arduino Uno/Nano which run at 5V, the ESP32 runs at 3.3V. Its GPIO pins are NOT 5V tolerant. Connecting a 5V signal directly to an ESP32 GPIO can permanently damage it. Always use a voltage divider or level shifter when interfacing with 5V components.

---

## Software & Tools Setup

### Arduino IDE

1. Download and install [Arduino IDE](https://www.arduino.cc/en/software) if you haven't already.

### Adding ESP32 Board Support

The Arduino IDE doesn't include ESP32 support by default. Follow these steps:

1. Open Arduino IDE
2. Go to **File → Preferences**
3. Find the "Additional Boards Manager URLs" field and paste in:
```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```
4. Click OK
5. Go to **Tools → Board → Boards Manager**
6. Search for `esp32`
7. Find **esp32 by Espressif Systems** and click Install (this may take a few minutes)

### Selecting the Right Board

Every time you open Arduino IDE to work on this project:

1. Go to **Tools → Board → esp32 → ESP32 Dev Module**
2. Set the following under **Tools**:
   - Upload Speed: `921600`
   - Flash Frequency: `80MHz`
   - Partition Scheme: `Default 4MB`
3. Select the correct **Port** (the COM port or /dev/tty port your ESP32 is connected to)

### Required Libraries

All libraries used in this project are included in the ESP32 Arduino core — no additional installs needed. These include:
- `HardwareSerial` — for UART communication with the JSN-B02
- `HTTPClient` — for sending HTTP POST requests
- `WiFi` — for WiFi connection management

### GitHub Desktop

1. Download and install [GitHub Desktop](https://desktop.github.com/)
2. Sign in with your GitHub account
3. Clone the repository: **File → Clone Repository** and find the parking sensor repo
4. Always work on a feature branch — never commit directly to `main` (see GitHub Workflow below)

---

## Repository Structure

```
parking_sensor/
├── parking_sensor.ino   — Main sketch. Wake/sleep cycle and top-level logic
├── config.h             — All configurable values (threshold, interval, WiFi credentials, API endpoint)
├── sensor.h/.cpp        — JSN-B02 UART read logic
├── network.h/.cpp       — WiFi connect, HTTP POST, disconnect
└── state.h/.cpp         — RTC memory read/write (persists last known state through deep sleep)
```

---

## Code Structure

### Wake Cycle (what happens every 5 minutes)

```
1. Wake from deep sleep (triggered by internal timer)
2. Read distance from JSN-B02 over UART
3. Compare reading to last known state stored in RTC memory
4. If state changed:
       a. Connect to WiFi
       b. Send HTTP POST to API with new state
       c. Disconnect WiFi
       d. Update state in RTC memory
5. Return to deep sleep for configured interval
```

### config.h

All values that may need to be adjusted live here. Every value includes a comment with its units and valid range. Nothing should be hardcoded elsewhere in the project.

### Why deep sleep?

The ESP32 draws ~240mA when active with WiFi on. In deep sleep it drops to ~10µA. At a 5-minute check interval with only a few seconds awake per cycle, the system is asleep roughly 98% of the time — essential for a solar/battery powered device.

### Why RTC memory?

Regular RAM is wiped when the ESP32 enters deep sleep. RTC memory is a small region (8KB) that survives sleep cycles. We use it to store the last known parking state so the ESP32 can compare on wake-up without needing WiFi or any external communication first.

### JSN-B02 — How it differs from HC-SR04

If you've used an HC-SR04 ultrasonic sensor before, the JSN-B02 works differently. Instead of Trig/Echo pulses, it communicates over UART (serial):
- You send it a single trigger byte: `0x55`
- It responds with a 4-byte packet containing the measured distance
- Parse those 4 bytes to get your distance reading in millimeters

---

## GitHub Workflow

We use a branching strategy to keep the codebase stable and changes reviewable.

### Branch Structure

```
main          — Stable, tested code only. No direct pushes ever.
dev           — Integration branch. Merges into main when fully tested on hardware.
feature/[name] — Your working branch. e.g. feature/sensor-read, feature/wifi-post
fix/[name]    — For bug fixes. e.g. fix/sleep-timer
```

### Step-by-Step for Contributors

1. Make sure your local repo is up to date: in GitHub Desktop, click **Fetch origin**
2. Create a new branch from `dev`: **Branch → New Branch**, name it `feature/your-feature-name`
3. Make your changes in Arduino IDE and save
4. In GitHub Desktop, write a short descriptive commit message and commit
5. Push your branch: **Push origin**
6. Open a Pull Request on GitHub: **Branch → Create Pull Request**
   - Set the base branch to `dev` (not `main`)
   - Write a brief description of what you changed and why
7. Wait for review before merging. The project lead will review PRs.

**Never push directly to `main` or `dev`.**

---

## Documentation Standards

All contributors must follow these conventions.

### File Header (top of every file)

```cpp
// Project:     Parking Sensor
// File:        [filename]
// Author:      [your name]
// Date:        [date created or last modified]
// Description: [one or two sentence description of what this file does]
```

### Function Header (above every function)

```cpp
// Purpose:  [what this function does]
// Params:   [param name] — [what it is and its units/type]
//           [param name] — [what it is and its units/type]
// Returns:  [what it returns, or "void"]
```

### Inline Comments

- Comment anything non-obvious
- The JSN-B02 byte protocol and RTC memory usage especially need clear comments since these are unfamiliar concepts
- Don't comment the obvious (e.g. `i++; // increment i`)

### config.h Comments

Every configurable value must include:
- What it does
- Its units
- Its valid or recommended range

Example:
```cpp
// Distance threshold below which a parking space is considered occupied
// Units: millimeters
// Range: 100–4000mm (JSN-B02 effective range)
#define DETECTION_THRESHOLD_MM 500

// How long the ESP32 sleeps between sensor readings
// Units: seconds
// Recommended: 30–600 seconds depending on power budget
#define SLEEP_INTERVAL_SEC 300
```

---

## Key ESP32 Concepts for New Contributors

If you are coming from Arduino Uno/Nano, here are the most important differences to know:

| Topic | Arduino Uno | ESP32 |
|---|---|---|
| Logic voltage | 5V | 3.3V |
| 5V tolerant pins | Yes | **No — will damage the chip** |
| Serial ports | 1 (shared with USB) | 3 hardware serial ports |
| Pin numbering | Matches board label | Use GPIO number in code |
| Built-in WiFi | No | Yes |
| Built-in Bluetooth | No | Yes |
| Deep sleep | Not available | Yes (~10µA) |
| CPU speed | 16MHz | 240MHz (dual core) |

### Pin Numbering

On the ESP32 Dev Kit, the number printed on the board is the GPIO number. In your code you reference pins by their GPIO number. Example: a pin labeled `GPIO4` on the board is referenced as `4` in code.

### Input-Only Pins

GPIO 34, 35, 36, and 39 are **input only**. They cannot be used as outputs and have no internal pull-up resistors. Do not try to drive anything from these pins.

### Serial Ports

The ESP32 has three hardware serial ports: `Serial`, `Serial1`, and `Serial2`. `Serial` is used by the USB connection (for uploading and Serial Monitor). Use `Serial1` or `Serial2` for the JSN-B02 so as not to conflict with the USB serial connection.
