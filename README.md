# Song

Arrange scenes on a timeline

Generated from the [CrossPad app template](https://github.com/CrossPad/crosspad-apps).

## What is in here

| Path | Purpose |
|------|---------|
| `src/SongApp.cpp` | The song timeline: sequencer scenes as blocks with repeats, song mode, loop, locate; `REGISTER_APP` (no pad logic — the pads stay the Sampler's) |
| `CMakeLists.txt` | ESP-IDF component; the PC simulator globs `src/` itself |
| `crosspad-app.json` | Registry metadata (name, id, platforms, requirements) |

## Install into a project

```bash
# ESP-IDF
idf.py app-install --app song --origin <this repo URL>
idf.py fullclean && idf.py build

# PC simulator
python3 scripts/app_manager.py install song --origin <this repo URL>
```

New app directories are only discovered at configure time, so the clean build
is required once after installing.

## Making it yours

1. Rewrite `Song_create()` — it is a plain LVGL widget tree.
2. Rewrite `SongPadLogic` — `onPadPress` is the pad callback.
3. Keep the split: pad callbacks run on the pad thread and must not touch LVGL.
   Record what happened, let the LVGL timer draw it.

## Publishing

To list it in the public registry, add the repo to `external-apps.json` in
[CrossPad/crosspad-apps](https://github.com/CrossPad/crosspad-apps) and give the
repo the `crosspad-app` topic. A private repo works fine without that — it just
stays yours.

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).

## Changelog

- **0.3.1**: fix: layout fits under the top bar
- **0.3.0**: Song screen on the transport bar
- **0.2.0**: maintenance
- **0.1.0**: first version
