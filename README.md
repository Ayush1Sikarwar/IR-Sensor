# IR Obstacle Detection Demo

Brief demo project that reads a digital IR proximity sensor and reports obstacle presence to the serial console. See `src/main.cpp` for the implementation.

## Using CLion

- Open the project in CLion.
- Recommended to use the Arduino or PlatformIO plugin for flashing and serial monitor support.
- Build/run configuration depends on your board/toolchain (Arduino CLI, PlatformIO, or custom CMake).

## IDE Version

Tested with CLion 2025.3.2.

## Code Overview

- Entry: `src/main.cpp`.
- Behavior:
  - Initializes Serial at 9600 baud.
  - Configures the IR sensor input pin (constant `IR_PIN` in `src/main.cpp`, default: digital pin 2).
  - Polls the sensor every ~300 ms.
  - Prints `Obstacle Detected` when the sensor reads LOW and `No Obstacle` when HIGH.
  - Main loop is intentionally simple and left for extension.
- Key calls: `Serial.begin(9600);`, `pinMode(IR_PIN, INPUT);`, and `digitalRead(IR_PIN)` followed by `Serial.println(...)`.

## Libraries

- `Arduino.h` (core)

Install via Arduino Library Manager or the PlatformIO library registry if needed for your board core.

## Dependencies

- Arduino core for your board (e.g., Arduino AVR, ESP32, ESP8266).
- No additional third-party libraries are required for this demo.

## Components used with the IR sensor

- IR proximity sensor module (digital output).
- Microcontroller board (Arduino Uno / Nano / Mega, ESP8266, ESP32, etc.).
- Jumper wires and breadboard (optional).

## Software Requirements

- CLion 2025.3.2
- Arduino toolchain:
  - Arduino IDE or Arduino CLI, or
  - PlatformIO (recommended for integrated build/flash in CLion).
- C/C++ toolchain compatible with chosen board (installed via board support package).

## Hardware Requirements

- 3.3V or 5V compatible microcontroller (match sensor voltage).
- IR proximity sensor module (digital output).
- USB cable for programming and power.
- Optional: pull-up/pull-down resistors depending on your sensor module and wiring.

## Wiring (typical)

- VCC -> 5V (or 3.3V depending on your sensor and board)
- GND -> GND
- OUT -> Digital pin D2 (matches `IR_PIN` in `src/main.cpp`)

## Author

Ayush1Sikarwar (GitHub)
