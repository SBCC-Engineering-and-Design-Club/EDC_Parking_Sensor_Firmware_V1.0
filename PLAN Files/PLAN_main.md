# Plan: parking_sensor.ino

**Difficulty: ⭐⭐⭐ 3/5**
**Branch: `feature/main-sketch`**
**Depends on: `config.h`, `state.h`, `sensor.h`, `network.h`**
**Required by: nothing — this is the top-level file**

---

## Background

`parking_sensor.ino` is the main sketch — the entry point of the program. On a standard Arduino, `setup()` runs once and `loop()` runs repeatedly forever. On the ESP32 with deep sleep, the pattern is different.

Every time the ESP32 wakes from deep sleep, it runs `setup()` again from the top. The `loop()` function is effectively never used in a deep sleep design. Instead, all the logic runs in `setup()`, and at the end, the ESP32 is sent back to deep sleep.

Think of each wake cycle as its own complete mini-program that runs, does its job, and exits.

**Deep sleep** on the ESP32 is triggered by calling:
```cpp
esp_deep_sleep_start();
```

Before calling this, you configure how long to sleep using:
```cpp
esp_sleep_enable_timer_wakeup(duration_in_microseconds);
```

Note the units — the sleep duration is in **microseconds**. Your `config.h` defines the interval in seconds, so you will need to convert.

---

## What This File Must Do

### setup()
This is where all the logic lives. In order:

1. Initialise the sensor (call the sensor module's init function)
2. Take a distance reading (call the sensor module's read function)
3. Handle a failed reading gracefully — if the sensor returns an error value, go back to sleep without doing anything else
4. Determine the current parking state from the distance reading — compare the reading to the threshold in `config.h`
5. Read the last known state from RTC memory (call the state module)
6. Compare current state to last known state
7. If they are the same — no change, go straight to sleep
8. If they are different:
   - Connect to WiFi
   - Send the new state to the API
   - Disconnect WiFi
   - Save the new state to RTC memory
9. Configure the sleep timer using the interval from `config.h`
10. Enter deep sleep

### loop()
Leave this empty with a comment explaining why.

---

## Requirements

- All module functions are called from here — no sensor, network, or state logic lives in this file directly
- The sleep duration conversion from seconds to microseconds must use the value from `config.h`, not a hardcoded number
- Handle the case where WiFi connection fails — log to Serial and go back to sleep rather than hanging
- Handle the case where the POST fails — log to Serial, still update RTC state, still go back to sleep
- Use `Serial.begin()` and `Serial.println()` for debug output — this is visible in the Arduino IDE Serial Monitor when connected via USB
- Follow file header comment standard from the README

---

## Expected Inputs / Outputs

This file has no external inputs or outputs of its own. It orchestrates calls to the other modules and manages the sleep cycle.

---

## Notes

- Do not start this file until `config.h`, `state.h/.cpp`, `sensor.h/.cpp`, and `network.h/.cpp` are all complete and reviewed
- The `loop()` function must exist (Arduino requires it) but will never run in practice — comment this clearly
- Serial debug output is very useful during development. Consider printing the raw distance reading, the determined state, whether a state change was detected, and the outcome of the WiFi/POST steps
- The conversion from seconds to microseconds: multiply by 1,000,000. Consider defining this multiplier as a constant rather than a magic number
