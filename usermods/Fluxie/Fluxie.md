# Fluxie

A side-lit desk light with an OLED clock and weather display, built as a WLED-MM usermod.


https://github.com/user-attachments/assets/4fbf0e53-bd6d-4fa2-8433-086a9d420dc2


## Use

On first boot, Fluxie prompts for Wi-Fi setup and synchronizes its clock.

- **Turn:** Navigate menus or adjust values.
- **Press:** Open the menu, select, or confirm.
- **Back:** Return, save an edit, or toggle the light from the clock.

The circular main menu remembers its last selection across restarts. Menus return to the clock when idle, and any input wakes the display.

### Menu

- **Weather:** Current conditions, 24-hour temperature and precipitation graphs, and a seven-day forecast. Turn to browse; press to refresh.
- **Clock:** Time and date formats, timezone, synchronization, clock hands, and hand-following views. Daylight-saving adjustments are manual.
- **Display:** Contrast, timeout, clock text, and node borders. Unlimited timeout requires OLED burn-in confirmation.
- **Panes:** Assign individual weather conditions and RGB colors.
- **Light:** Brightness, lighting modes, effects, and blending.
- **Settings:** Units, weather ZIP code, Wi-Fi, and reset options.
- **Connect:** WLED and network information.
- **Help:** Controls, menus, and setup instructions.

New installations default to Eastern time, Fahrenheit, inches, and mph. Saved preferences take precedence.

### Lighting

Fluxie supports three lighting modes:

- **Solid:** All panes display a selected color.
- **Weather:** Illuminates panes matching current weather conditions.
- **Demo:** Cycles through panes at the selected blend speed.

Weather effects include Steady, Breathe, Wave, and Color roll. Optional blending cycles through matching weather conditions and additional statuses such as fog, wind, poor air quality, and severe weather.

The ten default panes represent sun, partly cloudy, cloudy, cloudy night, night, rain, thunder, snow, drizzle, and freezing rain. Pane 1 is at the bottom/front. Multiple matching panes can illuminate simultaneously.

Visual brightness compensates for differences in perceived LED brightness. Standard brightness is also available. Visual mode may require tuning for different LEDs and diffusers.

Apply Fluxie effects to a WLED segment containing all 40 LEDs. Pane colors and lighting settings are also available under **Settings > Usermods > Fluxie**.

### Connectivity and settings

Weather data comes from Open-Meteo, including its air-quality API. Weather mode remains dark until valid data is received and retains the last forecast during connection failures.

Network reset clears Wi-Fi credentials and static IP settings while preserving AP credentials. Factory reset clears settings, Wi-Fi, and presets.

Upgrading from the older five-group weather configuration restores default pane colors while preserving the selected lighting mode.

## Style

Fluxie aims to be quiet, useful, intuitive, and fun, both in its interface and its code.

- Prefer straightforward, readable code over unnecessary abstractions.
- Keep features small and controls consistent.
- Use restrained labels, consistent typography, and uncluttered screens.
- Keep comments short, mostly lowercase, and focused on intent rather than implementation.

## Implementation

### Input

A separate ESP32 task samples the PCF8574 input expander and queues up to 128 input events while the UI is busy. The main loop processes them in order. Loop polling is available as a fallback.

`Fluxie Input queue drops` in `/json/info` reports queue overflow, not missed electrical transitions. Interrupt stalls and I2C contention can still cause missed encoder steps.

### Display

The SSD1306 uses a full 128×64 U8g2 framebuffer over shared I2C. Unchanged frames are skipped, and partial tile updates reduce transfer overhead.

Animations target approximately 30 FPS. Transfers remain synchronous, and orbital animations use elapsed time with immediate retargeting.

The bus currently runs at 400 kHz, above the standard PCF8574's specified 100 kHz. A full framebuffer transfer takes at least 23 ms at this speed. Verify component compatibility, transfer timing, and input reliability on actual hardware.

### Responsiveness

Weather requests and parsing run in a separate ESP32 task. The UI reads complete snapshots without blocking, discards outdated location results, and retains forecasts on failure. Failed requests retry after one minute.

Settings save after 750 ms of inactivity. OLED transfers use short timeouts, with a one-second retry delay for unreachable displays. WLED networking and filesystem operations can still stall the main loop.

## Code

| Path | Purpose |
|---|---|
| `usermod_fluxie.h` | WLED lifecycle and configuration |
| `hardware/` | Wiring, display, encoder, and buttons |
| `ui/` | UI state, rendering, navigation, and actions |
| `weather/` | Weather worker, requests, parsing, and forecast storage |
| `assets/` | Weather icons and startup splash |

## Build

The `esp32c3dev_fluxie` PlatformIO override defines the ESP32-C3 environment, I2C pins, and display dependency. Hardware constants are in `hardware/fluxie_config.h`.

USB serial startup waits are shortened to reduce boot time. Late serial connections may miss early startup messages.

```sh
npm ci
npm run build
npm test
pio run -e esp32c3dev_fluxie
```
