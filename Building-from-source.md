# Building from source

SensorLab is a [PlatformIO](https://platformio.org/) project using the Arduino framework.

```bash
pip install platformio
```

```bash
pio run
```

The image is written to `.pio/build/cardputer-adv/firmware.bin`. Every push is also built by the
workflow in [`.github/workflows/build.yml`](https://github.com/RIAL0/SensorLab/blob/main/.github/workflows/build.yml). To publish a GitHub
release, run that workflow from the Actions tab with a version such as `v1.8`, or push a `v*` tag.

### Project layout

| Path | Contents |
|---|---|
| `src/main.cpp` | Start-up and the main menu loop |
| `src/menu_draw.h` | Menu items, order and icons |
| `src/ui.h`, `src/ui.cpp` | Shared screen, keyboard, dialog and SD card helpers |
| `src/app_*.cpp` | One file per tool or group of tools (`app_net.cpp` is the WiFi join feature) |
| `src/settings.h` | Persistent settings shared by the tools |
| `preview/preview.cpp` | Renders the main menu on a PC with the same drawing code (needs SDL2) |
| `release/` | Ready-to-install firmware image |
| `web/index.html` | The browser interface for web mode; `tools/embed_web.py` packs it into `src/web_page.h` |
| `tools/build_wiki.py` | Builds the [wiki](https://github.com/RIAL0/SensorLab/wiki) pages from this README |

To add a tool: write `void appMyTool()` in a new `src/app_*.cpp`, declare it in `src/apps.h`, add a
row to `MENU_ITEMS` in `src/menu_draw.h` and the function to `RUN` in `src/main.cpp` at the same
position.
