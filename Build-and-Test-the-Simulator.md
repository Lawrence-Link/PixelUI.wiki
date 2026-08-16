<!-- Generated from wiki-origin/docs/pixelui. Do not edit this Wiki page directly. -->

# Build and Test the Simulator

The simulator displays the U8g2 framebuffer through Qt6. It is the fastest way to visually check App, Widget, and animation changes.

## Prerequisites

```bash
git submodule update --init --recursive
```

You need CMake, a C++20 compiler, and Qt6 Core, Gui, and Widgets. If CMake cannot find Qt, provide its prefix explicitly:

```bash
cmake -S . -B build \
  -DBUILD_SIMULATOR=ON \
  -DCMAKE_PREFIX_PATH=/opt/homebrew/opt/qt
cmake --build build -j
```

Run the simulator with:

```bash
./build/simulator/u8g2_emulator
```

## Regression tests

```bash
ctest --test-dir build --output-on-failure
```

Current tests cover App arena and ViewManager lifecycle, Chart buffers, inline Animation storage, the Popup pool, PopupValueDigits, FocusManager migration, and the Widget tree.

## AddressSanitizer

```bash
cmake -S . -B build-asan \
  -DBUILD_SIMULATOR=ON \
  -DENABLE_ASAN=ON \
  -DCMAKE_PREFIX_PATH=/opt/homebrew/opt/qt
cmake --build build-asan -j
ctest --test-dir build-asan --output-on-failure
```

ASan is particularly useful for finding Widget, callback, or Animation references to destroyed App members.

## Memory report

```bash
./build/tests/memory_metrics
```

`sizeof` results apply only to the current compiler, ABI, and configuration. Measure again after porting to an MCU and inspect the linker map for RAM and flash use.

## Minimum pre-commit checks

```bash
git diff --check
rg -n "std::|#include <(vector|string|memory|functional|map|queue)>" \
  include src examples tests
```

The second command is a quick scan. Keep the simulator's Qt/STL boundary separate from PixelUI core findings.
