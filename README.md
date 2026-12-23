# AFX engine

The C++20 effects engine shared by the AFX products: scene effects, isolator, X-Pad, drums, release effects and tempo tracking. It has no audio-device, UI or hardware code.

| Used by | For |
| --- | --- |
| [AFX-1000](https://github.com/AxelMcKenna/AFX-1000) | Hardware unit, firmware, Mac app and plugins |
| [afx-standalone](https://github.com/AxelMcKenna/afx-standalone) | Raspberry Pi touchscreen unit for the FLX4 |

## Build and test

```sh
uv sync --locked
uv run cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 3
uv run ctest --test-dir build --output-on-failure
```

## Use it from another project

```cmake
add_subdirectory(engine)
target_link_libraries(my_app PRIVATE afx::engine)
```

Start with [`include/rmx/Engine.h`](include/rmx/Engine.h). Included this way, only the library is built. Set `RMX_BUILD_TESTS` or `RMX_BUILD_TOOLS` for the rest. Existing `rmx` names in code are kept.

## Layout

| Path | Contents |
| --- | --- |
| `include/rmx`, `src/core` | The engine. List new source files in `src/core/sources.txt` |
| `tests` | Engine and measurement checks |
| `tools/cli`, `tools/probes` | Offline renderer, benchmark, soak and measurement probes |
| `tools/audio`, `research/audio` | Sound-matching tools and their recorded measurements |
| `docs` | [DSP model](docs/dsp-model.md), [sound matching](docs/audio-matching.md), [controls](docs/controls.md) |

`.rmx-audio-output-paused` deliberately stops bulk audio generation. Read it before removing it.

The history before the split comes from AFX-1000 and covers only the files kept here. See [LICENSE](LICENSE): this is proprietary, not open source.
