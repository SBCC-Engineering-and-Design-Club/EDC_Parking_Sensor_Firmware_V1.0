# Plan: config.h

**Difficulty: ⭐ 1/5**
**Branch: `feature/config`**
**Depends on: nothing**
**Required by: all other files**

---

## Background

`config.h` is a header file that holds every configurable value in the project in one place. No logic lives here — only definitions. The reason for doing this is simple: if you ever need to change the WiFi password, the sleep interval, or the detection threshold, you change it in exactly one place and it automatically updates everywhere in the project that uses it.

In C++, `#define` is used to create these kinds of constants. A `#define` tells the compiler to replace every instance of the name with the value before the code is compiled. For example:

```cpp
#define SLEEP_INTERVAL_SEC 300
```

Anywhere in the code that `SLEEP_INTERVAL_SEC` appears, the compiler substitutes `300`.

Header files use include guards to prevent the file being imported more than once. Use `#pragma once` at the top of the file — this is the simplest way to do it and works fine on the ESP32 Arduino core.

---

## What This File Must Contain

### WiFi Credentials
- The network name (SSID) the ESP32 will connect to
- The network password

### API Endpoint
- A placeholder URL string for the server that will receive the parking state data
- This will be replaced with a real URL when the website is built

### Sensor Configuration
- The GPIO pin number used for UART receive (RX) from the JSN-B02
- The GPIO pin number used for UART transmit (TX) to the JSN-B02
- The distance threshold in millimeters below which a parking space is considered occupied

### Sleep Configuration
- The duration in seconds the ESP32 sleeps between sensor readings

---

## Requirements

- Use `#define` for all values
- Every value must have a comment above it stating:
  - What it does
  - Its units (where applicable)
  - Its valid or recommended range (where applicable)
- No logic, no functions, no variables — definitions only
- Follow the file header comment standard from the README

---

## Expected Inputs / Outputs

This file has no functions and produces no outputs at runtime. It is read by every other file in the project via `#include "config.h"`.

---

## Notes

- GPIO16 is RX (data coming in from the sensor)
- GPIO17 is TX (data going out to the sensor)
- The sleep interval and detection threshold are the two values most likely to be tuned during testing — make sure their comments make the units and range obvious to someone who has never seen this code before
