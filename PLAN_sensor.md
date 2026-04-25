# Plan: sensor.h / sensor.cpp

**Difficulty: ⭐⭐⭐ 3/5**
**Branch: `feature/sensor-read`**
**Depends on: `config.h`**
**Required by: `parking_sensor.ino`**

---

## Background

The JSN-B02 is a waterproof ultrasonic distance sensor. If you have used an HC-SR04 before, the JSN-B02 works differently. Instead of Trig and Echo pins, it communicates over **UART** (Universal Asynchronous Receiver/Transmitter) — a serial communication protocol.

UART communication works like a two-way conversation over two wires: TX (transmit) and RX (receive). You send a message to the sensor, and it sends a message back.

The JSN-B02 protocol is straightforward:
1. You send it a single byte: `0x55` (this is the trigger command in hexadecimal)
2. The sensor responds with exactly 4 bytes containing the measured distance

The 4-byte response is structured as follows:
- Byte 0: Header — always `0xFF`, used to confirm a valid packet
- Byte 1: High byte of distance
- Byte 2: Low byte of distance
- Byte 3: Checksum — used to verify the data was not corrupted

To get the distance in millimeters, combine bytes 1 and 2:
```
distance = (Byte1 << 8) + Byte2
```

The checksum (Byte 3) should equal the sum of bytes 0, 1, and 2, masked to a single byte:
```
checksum = (Byte0 + Byte1 + Byte2) & 0xFF
```
If the checksum does not match, the reading should be discarded.

The ESP32 has three hardware serial ports. `Serial` is reserved for USB (uploading code and Serial Monitor). Use `Serial2` for the JSN-B02, configured to use GPIO16 (RX) and GPIO17 (TX) as defined in `config.h`.

---

## What This File Must Do

### sensor.h
Declare the interface — any functions that `parking_sensor.ino` will call.

### sensor.cpp
Implement two functions:

**Initialise sensor**
- Sets up the UART serial port at the correct baud rate and on the correct GPIO pins
- Takes no inputs, returns nothing
- Should be called once at the start of each wake cycle

**Read distance**
- Sends the trigger byte to the sensor
- Waits for the 4-byte response
- Validates the header byte and checksum
- Returns the distance in millimeters if valid
- Returns a clear error value if the reading fails or checksum is invalid

---

## Requirements

- Use `Serial2` for JSN-B02 communication, not `Serial`
- The baud rate for the JSN-B02 is **9600**
- Use the GPIO pin numbers from `config.h`, not hardcoded numbers
- If the checksum fails or no response is received, return a value that `parking_sensor.ino` can clearly identify as an error (think about what value would never be a real distance reading)
- Both functions must have full header comment blocks
- Comment the byte parsing clearly — this is unfamiliar to most contributors
- Follow file header comment standard from the README

---

## Expected Inputs / Outputs

| Function | Input | Output |
|---|---|---|
| Initialise sensor | Nothing | Nothing |
| Read distance | Nothing | Integer distance in millimeters, or error value |

---

## Notes

- Give yourself enough wait time after sending `0x55` for the sensor to respond before reading. The sensor needs a moment.
- The effective range of the JSN-B02 is approximately 20mm to 4500mm. Readings outside this range are likely invalid.
- Think carefully about your error return value — it should be something clearly outside the valid measurement range so the calling code can easily check for it.
