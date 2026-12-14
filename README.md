# Jammer

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

## Description

This firmware runs on an ESP32 development board and drives an NRF24 radio through the VSPI bus. The firmware stops the ESP32 Bluetooth controller and WiFi stack during startup. The firmware then starts a constant carrier transmission on the radio and changes the radio channel in a loop.

The code reads a switch on GPIO 33 on every loop iteration. A HIGH state calls `two()`. The `two()` function moves the channel by 2 and reverses direction after the channel passes the bounds set in the code. A LOW state calls `one()`. The `one()` function sets channels 0 through 78 in order. The active source file is `src/main.cpp`. The HSPI pin comment, the pressed and released serial messages, and the random channel snippet stay in comments and do not run.

## Project Contents

- `.github/PULL_REQUEST_TEMPLATE.md`: Pull request template with a description section and a checklist.
- `.gitignore`: Ignores `.pio` build output and generated VS Code files listed in the file.
- `.vscode/extensions.json`: Recommends `platformio.platformio-ide` in VS Code and lists `ms-vscode.cpptools-extension-pack` as unwanted.
- `CODE_OF_CONDUCT.md`: Conduct rules and reporting route for this repository.
- `CONTRIBUTING.md`: Contribution rules for forks and pull requests.
- `LICENSE`: MIT License text with copyright 2026 Fajar Maulid.
- `README.md`: Project documentation for this repository.
- `SECURITY.md`: Private vulnerability reporting route and supported branch.
- `include/README`: Placeholder text for project header files. This directory holds no header files in the current tree.
- `lib/README`: Placeholder text for project specific libraries. This directory holds no library source files in the current tree.
- `platformio.ini`: PlatformIO configuration for the single environment `esp32dev`. The environment sets `platform = espressif32`, `board = esp32dev`, and `framework = arduino`. The `lib_deps` entries are `nrf24/RF24@^1.5.0` and `arduinogetstarted/ezButton@^1.0.6`.
- `src/main.cpp`: Firmware source file. The file includes `RF24.h`, `ezButton.h`, `esp_bt.h`, and `esp_wifi.h`.
- `test/README`: Placeholder text for the PlatformIO Test Runner directory. This directory holds no test source files in the current tree.

The firmware in `src/main.cpp` uses the object `RF24 radio(22, 21, 16000000)`. The constructor sets CE to GPIO 22 and CSN to GPIO 21. The constructor comment sets SPI speed to 16000000. The active pin comment for VSPI lists SCK on GPIO 18, MISO on GPIO 19, MOSI on GPIO 23, CS on GPIO 21, and CE on GPIO 22. A separate HSPI comment lists SCK on GPIO 14, MISO on GPIO 12, MOSI on GPIO 13, CS on GPIO 15, and CE on GPIO 16. The code creates `SPIClass(VSPI)`, so the VSPI pins describe the active bus. The switch object is `ezButton toggleSwitch(33)`. The switch input therefore uses GPIO 33.

The `setup()` function calls `esp_bt_controller_deinit()`, `esp_wifi_stop()`, and `esp_wifi_deinit()`. The `setup()` function starts Serial at 115200 baud. The `setup()` function sets the switch debounce time to 50 ms with `toggleSwitch.setDebounceTime(50)`. The `setup()` function then calls `initSP()`.

The `initSP()` function creates the VSPI object and calls `radio.begin(sp)`. A successful start prints `Sp Started !!!` to Serial. A failed start prints `SP couldn't start !!!` to Serial. After a successful start, the code calls `radio.setAutoAck(false)`, `radio.stopListening()`, and `radio.setRetries(0, 0)`. The code sets payload size to 5 and address width to 3. The code sets power amplifier level to `RF24_PA_MAX` and calls `radio.setPALevel(RF24_PA_MAX, true)`. The code sets data rate to `RF24_2MBPS` and CRC length to `RF24_CRC_DISABLED`. The code calls `radio.printPrettyDetails()` and then `radio.startConstCarrier(RF24_PA_MAX, i)`. The global channel variable `i` starts at 45.

The `loop()` function calls `toggleSwitch.loop()` first and then reads `toggleSwitch.getState()`. A HIGH state calls `two()`. The `two()` function adds 2 to the channel when `flag` equals 0. The `two()` function subtracts 2 from the channel when `flag` equals 1. The `two()` function sets `flag` to 1 when channel passes 79 in the upward direction. The `two()` function sets `flag` to 0 when channel passes below 2 in the downward direction. The `two()` function applies the new value with `radio.setChannel(i)`. A LOW state calls `one()`. The `one()` function loops a local counter from 0 while the counter stays below 79 and calls `radio.setChannel(i)` for each value. The pressed and released branches and the random channel snippet remain inside comments in the current source.

## Project Structure

```text
.github/
.gitignore
.vscode/
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
include/
lib/
platformio.ini
src/
test/
```

## Running the Project

Prerequisites: PlatformIO must be installed. The `esp32dev` environment in `platformio.ini` uses `platform = espressif32`, `board = esp32dev`, and `framework = arduino`. The hardware needs an ESP32 board that matches `esp32dev`. The NRF24 radio needs wiring that matches the active VSPI pins in `src/main.cpp`, with CE on GPIO 22 and CSN on GPIO 21. The switch needs wiring to GPIO 33, because `ezButton toggleSwitch(33)` reads that pin. Serial output uses 115200 baud, because `setup()` calls `Serial.begin(115200)`.

Build the firmware for the `esp32dev` environment:

```bash
pio run -e esp32dev
```

Upload the firmware to the connected board with the same environment:

```bash
pio run -e esp32dev -t upload
```

Expected behavior after startup: the firmware disables the ESP32 Bluetooth controller and WiFi stack. The firmware starts Serial at 115200 baud and initializes the VSPI bus for the radio. A successful radio start prints `Sp Started !!!` and starts a constant carrier at maximum power level on channel 45. Each loop iteration reads the switch on GPIO 33. A HIGH switch state steps the channel by 2 and reverses direction at the bounds handled in `two()`. A LOW switch state sweeps through channels 0 through 78 in `one()`.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.
