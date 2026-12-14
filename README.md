# Jammer

> **Exploration Project**
>
> This repository is a personal exploration project. I built it to try ideas out and learn in public, so expect unfinished edges and changing directions. It is not maintained as a finished product.

## Description

This repository contains a PlatformIO project for an ESP32 development board. The configuration in `platformio.ini` uses the Arduino framework and lists `nrf24/RF24@^1.5.0` and `arduinogetstarted/ezButton@^1.0.6` as library dependencies. The C++ code lives in `src/main.cpp`.

## Project Contents

- `.gitignore`: Git ignore rules for PlatformIO build output and VS Code files.
- `.vscode/extensions.json`: VS Code extension recommendations for this project.
- `include/README`: Documentation for the directory intended for project header files.
- `lib/README`: Documentation for the directory intended for project specific libraries.
- `platformio.ini`: PlatformIO configuration file with the `esp32dev` environment.
- `src/main.cpp`: Main C++ source file for this project.
- `test/README`: Documentation for the PlatformIO Test Runner directory.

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

Prerequisites: PlatformIO must be installed. The `esp32dev` environment in `platformio.ini` uses `platform = espressif32`, `board = esp32dev`, and `framework = arduino`.

```bash
pio run -e esp32dev
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.
