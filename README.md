# device_projection_clock

Опциональное устройство проекционных часов `ЧЧ:ММ:СС` на 6 разрядах × 10 адресных RGB-светодиодов для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core) (ESP32).
/ Optional 60-LED projection clock device (HH:MM:SS) for EspModular-Core (ESP32).

## Features

- 6 projection digits × 10 addressable RGB LEDs = 60 LEDs; at most one LED per digit is lit in every frame.
- Displays time 24 h or 12 h (`01..12` with leading zero, no AM/PM).
- Color effects `mono`, `rainbow`, `grad_static`, `grad_dynamic`, `colorcycle`; `effectDir` supports left→right, right→left, from/to center.
- Separate minute (`minuteFx`, every `minuteFxFreq`) and hour (`hourFx`, priority) animations: `off`, `fade_all`, `fade_seq`, `wipe_lr`, `wipe_rl`, `dissolve`, `flash`, `spin`, `slot`, `sweep`, `crossfade`.
- Pre-sync "rain" animation until valid time; configurable max duration, intensity and settle behavior.
- Bus modes `off`/`auto`/`macro`; public setters apply without saving; `proj_clock.save`/`proj_clock.save_mode` persist.
- Hardware map: ESP32 classic; DATA=GPIO16 (`dataPin`, `NeoGrbFeature`), 60 LEDs = 6 blocks × 10; blocks left→right `HH MM SS`; LED order in block `[4,3,2,1,5,6,0,9,8,7]`. Default output I2S+DMA; `-D PROJ_CLOCK_USE_RMT=1` selects RMT; `dataPin=-1` disables output.
- Board: ESP32 (`esp32_projection_clock`).
- Requires `module_udp`, `module_otaclient`.

### Required modules

| Component | Purpose |
|---|---|
| `module_udp` | UDP discovery/telemetry |
| `module_otaclient` | OTA updates |

## Resources (`core_state`)

Namespace `proj_clock` (`res = 1`, `prio = 70`). `minute_fx`/`hour_fx` are I32 (not ENUM) due to the core `CORE_STATE_MAX_ENUM=8` limit. Writing resources other than `proj_clock.mode`/`save_mode` is allowed only in `macro` mode.

| Resource | Type | Description |
|---|---|---|
| `proj_clock.mode` | ENUM (`off`/`auto`/`macro`) | Bus mode |
| `proj_clock.effect` | ENUM | Color effect |
| `proj_clock.brightness` | I32 | Brightness 0..255 |
| `proj_clock.color` | STR | Digits color `#RRGGBB` |
| `proj_clock.hour_format` | ENUM | Hour format (24 h / 12 h) |
| `proj_clock.text` | STR | Manual 6 digits |
| `proj_clock.minute_fx` | I32 | Minute transition effect 0..10 |
| `proj_clock.hour_fx` | I32 | Hour transition effect 0..10 |

Functions: `proj_clock.mode`, `proj_clock.effect`, `proj_clock.brightness`, `proj_clock.color`, `proj_clock.hour_format`, `proj_clock.text`, `proj_clock.minute_fx`, `proj_clock.hour_fx`, `proj_clock.save`, `proj_clock.save_mode`.

## Configuration

`/config_proj_clock.json`:

| Field | Description |
|---|---|
| `busMode` | Bus mode `0` off / `1` auto / `2` macro |
| `mode` | Operating/display mode |
| `dataPin` | WS2812 data GPIO (default 16) |
| `brightness` | Brightness 0..255 (default 255) |
| `hourFormat` | `0` = 24 h, `1` = 12 h |
| `effect`, `effectDir` | Color effect and direction |
| `digitsColor`, `digitsColor2` | Colors `#RRGGBB` (default `#00FF00` / `#0000FF`) |
| `animSpeed`, `colorsCount`, `cycleMode`, `palette[8]` | Effect parameters |
| `minuteFx`, `minuteFxDur`, `minuteFxFreq` | Minute animation: type, duration, frequency (every N minutes) |
| `hourFx`, `hourFxDur` | Hour animation: type, duration |
| `rainEnabled`, `rainDurMin`, `rainIntensity`, `rainSettleDur` | Pre-sync rain animation |
| `manualText` | Manual 6-digit test string (default `123456`) |

Defaults: GPIO16, brightness 255, 24 h, `mono`, green, `minuteFx=spin/1s` every minute, `hourFx=sweep/3s`, rain enabled (max 2 s, settle 1 s).

## Web & Terminal

Web page: `proj_clock.html` (`web/_menu.html`).

HTTP endpoints:

- `GET /proj_clock/save` — save parameters (auth);
- `GET /proj_clock/info` — CVT status (auth);
- `GET /proj_clock/test?action=sweep_all|sweep_digit|stop|fx_minute|fx_hour|rain` — debug/manual test (auth);
- `GET /proj_clock/ver` — module version.

Terminal: no dedicated commands.

## Installation

1. Clone this device and its required modules into `src/` (`device_projection_clock`, `module_udp`, `module_otaclient`), or run `python python/fetch_modules.py --env esp32_projection_clock`.
2. Add `+<device_projection_clock/>` and the required modules to the env `src_filter` (as in `device_projection_clock.ini`).
3. Add `src/device_projection_clock/device_projection_clock.ini` and the required modules' `.ini` files to `extra_configs` in `platformio.ini`.
4. Build the env; the device is registered via `[registry]`.

```bash
pio run -e esp32_projection_clock
```

See [`AGENTS.md`](AGENTS.md) for the LED map, transition effects and acceptance criteria.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
