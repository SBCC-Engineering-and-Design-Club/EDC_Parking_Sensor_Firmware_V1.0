# Parking Sensor — Master Development Plan

---

## Before You Start

Read the README in full before touching any code. It covers:
- How to set up Arduino IDE with ESP32 support
- How to use GitHub Desktop and the branching workflow
- Documentation standards every file must follow
- Key ESP32 concepts if you are coming from Arduino

Every contributor works on their own feature branch. No direct pushes to `main` or `dev`. When your file is complete, open a Pull Request to `dev` and wait for review.

---

## File Difficulty Ratings

| File | Difficulty | Why |
|---|---|---|
| `config.h` | ⭐ 1/5 | No logic, just definitions. Good starting point. |
| `state.h/.cpp` | ⭐⭐⭐ 3/5 | Introduces RTC memory, a concept unique to ESP32. |
| `sensor.h/.cpp` | ⭐⭐⭐ 3/5 | Requires understanding UART and byte-level data parsing. |
| `network.h/.cpp` | ⭐⭐⭐⭐ 4/5 | WiFi management, HTTP POST, and JSON formatting. Most moving parts. |
| `parking_sensor.ino` | ⭐⭐⭐ 3/5 | Ties everything together. Requires all other files to be understood first. |

---

## Recommended Implementation Order

The files depend on each other. Build them in this order:

```
1. config.h              — No dependencies. Everyone else depends on this.
2. state.h / state.cpp   — Depends on config.h
3. sensor.h / sensor.cpp — Depends on config.h
4. network.h / network.cpp — Depends on config.h
5. parking_sensor.ino    — Depends on all of the above
```

`config.h` must be completed first. All other files import it. Do not start any other file until `config.h` is reviewed and merged to `dev`.

`parking_sensor.ino` must be started last, after all modules are complete or near-complete.

---

## How the Files Fit Together

```
parking_sensor.ino
    │
    ├── config.h          (read by all files)
    │
    ├── state.h/.cpp      (read/write last known parking state in RTC memory)
    │
    ├── sensor.h/.cpp     (take a distance reading from the JSN-B02 sensor)
    │
    └── network.h/.cpp    (connect to WiFi, send POST, disconnect)
```

On every wake cycle, `parking_sensor.ino` calls functions from each module in sequence. None of the modules call each other — they only communicate through the main sketch.

---

## Shared Conventions

All contributors must follow the documentation standards in the README. Key points:
- Every file needs a file header comment
- Every function needs a purpose/params/returns comment block
- Every value in `config.h` needs units and valid range in comments
- No hardcoded values anywhere except `config.h`

---

## Branch Naming

| File you are working on | Branch name |
|---|---|
| `config.h` | `feature/config` |
| `state.h/.cpp` | `feature/state` |
| `sensor.h/.cpp` | `feature/sensor-read` |
| `network.h/.cpp` | `feature/wifi-post` |
| `parking_sensor.ino` | `feature/main-sketch` |
