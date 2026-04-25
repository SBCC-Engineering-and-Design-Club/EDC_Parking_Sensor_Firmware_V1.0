# Plan: state.h / state.cpp

**Difficulty: ⭐⭐⭐ 3/5**
**Branch: `feature/state`**
**Depends on: `config.h`**
**Required by: `parking_sensor.ino`**

---

## Background

When the ESP32 enters deep sleep, almost everything is powered down — including regular RAM. This means any variables stored in your program are lost. When the ESP32 wakes up, it is essentially starting fresh.

However, the ESP32 has a small region of memory called **RTC memory** (about 8KB) that stays powered even during deep sleep. By storing data there, you can persist information across sleep cycles.

In this project, we use RTC memory to remember the last known state of the parking space (occupied or empty). This is critical — without it, the ESP32 would have no way to know whether the state has changed since the last reading, and would send an API update every single time it wakes up rather than only when something changes.

To store a variable in RTC memory in the ESP32 Arduino core, use the `RTC_DATA_ATTR` attribute before the variable declaration:

```cpp
RTC_DATA_ATTR bool lastState = false;
```

This tells the compiler to place the variable in RTC memory. It will survive deep sleep cycles.

---

## What This File Must Do

### state.h
Define the interface for the state module. This means declaring any functions and any RTC memory variables that other files will need to use.

### state.cpp
Implement two functions:

**Read last state**
- Takes no inputs
- Returns the last known parking state stored in RTC memory
- Returns a sensible default on first boot (before any state has been saved)

**Write new state**
- Takes the new parking state as input
- Saves it to RTC memory
- Returns nothing

---

## Requirements

- The parking state should be represented as a boolean — `true` for occupied, `false` for empty (or the reverse, your choice, but comment it clearly)
- The RTC variable must be declared with `RTC_DATA_ATTR`
- Both functions must have full header comment blocks (purpose, params, returns)
- Follow file header comment standard from the README
- Include `config.h` at the top of `state.cpp`

---

## Expected Inputs / Outputs

| Function | Input | Output |
|---|---|---|
| Read state | Nothing | Boolean — current stored state |
| Write state | Boolean — new state to save | Nothing |

---

## Notes

- Think carefully about what the default state should be on first boot, before any reading has been taken. What assumption is safest?
- RTC memory is initialised once on first power-on and then persists. The `RTC_DATA_ATTR` variable declaration can include a default value for that first boot case.
- This is one of the simpler logic files but introduces a concept (RTC memory) that is unique to the ESP32 and has no Arduino Uno equivalent. Take time to understand it before writing.
