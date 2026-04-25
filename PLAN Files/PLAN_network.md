# Plan: network.h / network.cpp

**Difficulty: ⭐⭐⭐⭐ 4/5**
**Branch: `feature/wifi-post`**
**Depends on: `config.h`**
**Required by: `parking_sensor.ino`**

---

## Background

The ESP32 has built-in WiFi. Unlike an Arduino Uno, you do not need any external module — the WiFi hardware is on the chip itself and is accessed through the `WiFi` library included in the ESP32 Arduino core.

Because this device runs on battery and solar power, WiFi should only be active when absolutely necessary. The goal is to connect, send one HTTP POST request, and disconnect — as quickly as possible. Leaving WiFi on wastes power significantly (~240mA vs ~10µA in deep sleep).

**HTTP POST** is a standard way of sending data to a web server. Think of it like submitting a form on a website. You send a request to a URL, include some data in the body of the request, and the server responds with a status code telling you if it succeeded.

The data will be sent as **JSON** — a simple text-based format for structured data. For example:
```json
{"state": "occupied", "sensor_id": "sensor_01"}
```

JSON is the standard format for web APIs and will make it easy to build the website backend later.

The `HTTPClient` library (included in the ESP32 Arduino core) handles the POST request. The general flow is:
1. Create an `HTTPClient` object
2. Tell it the URL to send to
3. Set the content type to `application/json`
4. Send the POST with the JSON body
5. Check the response code (200 means success)
6. Close the connection

---

## What This File Must Do

### network.h
Declare the interface — functions that `parking_sensor.ino` will call.

### network.cpp
Implement three functions:

**Connect to WiFi**
- Uses the SSID and password from `config.h`
- Waits until the connection is established before returning
- Should have a timeout so it does not wait forever if the network is unavailable
- Returns a boolean indicating whether the connection succeeded

**Send state update**
- Takes the current parking state as input
- Builds a JSON string with the state
- Sends an HTTP POST to the endpoint defined in `config.h`
- Returns a boolean indicating whether the POST succeeded (check HTTP response code)

**Disconnect WiFi**
- Disconnects from WiFi cleanly
- Takes no inputs, returns nothing

---

## Requirements

- Include `WiFi.h` and `HTTPClient.h` (both part of the ESP32 Arduino core, no install needed)
- Use credentials and endpoint from `config.h` — nothing hardcoded
- The WiFi connect function must not block forever — implement a timeout
- Check the HTTP response code after the POST — 200 means success
- All three functions must have full header comment blocks
- Follow file header comment standard from the README

---

## Expected Inputs / Outputs

| Function | Input | Output |
|---|---|---|
| Connect to WiFi | Nothing | Boolean — true if connected, false if failed/timed out |
| Send state update | Boolean — current parking state | Boolean — true if POST succeeded |
| Disconnect WiFi | Nothing | Nothing |

---

## Notes

- WiFi connection can take a couple of seconds — this is normal. A timeout of around 10 seconds is reasonable.
- The HTTP response code from a successful POST is typically `200`. Any other code (404, 500, etc.) should be treated as a failure.
- Keep the JSON body simple for now — state and a sensor identifier is enough. The format can be expanded when the website is built.
- This is the most complex file in the project. If you get stuck, read the ESP32 HTTPClient documentation and ask for a review early rather than late.
