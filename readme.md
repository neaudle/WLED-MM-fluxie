# Fluxie

Fluxie is a side-lit acrylic desk light with an OLED clock, weather display, and rotary encoder interface, built on [WLED-MM](https://github.com/MoonModules/WLED-MM).

## Features

- Ten individually configurable illuminated panes.
- Analog clock and local weather forecasts.
- Rotary encoder navigation with animated menus.
- Weather-reactive, solid color, and demonstration lighting modes.
- Perceptual brightness compensation.
- WLED web interface and network controls.

## Hardware

- ESP32-C3
- 128×64 SSD1306 OLED
- PCF8574 I2C input expander
- Rotary encoder and buttons
- 40 addressable RGB LEDs
- Layered acrylic panes

## Build

Clone this repository and open it in VS Code with PlatformIO installed.

```sh
git clone https://github.com/neaudle/WLED-MM-fluxie.git
cd WLED-MM-fluxie
npm ci
npm run build
pio run -e esp32c3dev_fluxie
```

## Documentation

See the [Fluxie usermod documentation](usermods/fluxie/fluxie.md) for controls, configuration, implementation details, and development guidelines.

Fluxie-specific code is primarily contained in `usermods/fluxie/`, with build configuration supplied through `platformio_override.ini`.

## Development

This repository is a dedicated WLED-MM fork for Fluxie. The `fluxie` branch contains active development and periodically incorporates upstream changes.

Contributions, bug reports, and suggestions are welcome. The project favors readable code, simple controls, and practical hardware design.

## Credits and licensing

Fluxie builds upon the work of [WLED](https://github.com/wled/WLED) and [MoonModules WLED-MM](https://github.com/MoonModules/WLED-MM).

Weather data is provided by [Open-Meteo](https://open-meteo.com/).

See the repository's license for licensing terms.
