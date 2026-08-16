<!-- Generated from wiki-origin/docs/pixelui. Do not edit this Wiki page directly. -->

# PixelUI Documentation

![PixelUI logo](images/About.png)

PixelUI is the C++ UI framework I wrote for small embedded displays. It uses [U8g2](https://github.com/olikraus/u8g2) for drawing and [ETL](https://www.etlcpp.com/) for fixed-capacity containers and callbacks. It started as part of my own hardware projects, so this documentation focuses on how the framework is actually used and keeps the current implementation limits visible.

> This documentation targets [`v0.3.1-beta`](https://github.com/Lawrence-Link/PixelUI/releases/tag/v0.3.1-beta).

## 中文文档请访问 [https://me0w.org/pixelui/](https://me0w.org/pixelui/)
>
> For a better reading experience, view the English documentation at [https://me0w.org/en/pixelui/](https://me0w.org/en/pixelui/).

![AppLauncher running in the simulator](images/demo-applauncher.gif)

AppLauncher running in the Qt simulator.

## Start here

1. [Quick start](Quick-Start): connect U8g2 and PixelUI to time, input, and rendering.
2. [Launch AppLauncher](Launch-AppLauncher-at-Boot): display the first screen.
3. [Build your first App](Build-Your-First-App): learn about lifecycle, registration, and exit handling.
4. [Use Widgets and Focus](Widgets-and-Focus): components, parent-child trees, and key navigation.
5. Add [animations](Using-Animations), [popups](Popups), or [BlinkState](BlinkState).

## Ready-made views

- [IconView and ListView](IconView-and-ListView)
- `AppLauncher`: an application entry point built on [IconView](IconView-and-ListView).

## Understand the architecture

- [PixelUI architecture overview](Architecture)
- [Event-driven rendering and task model](Event-Driven-Rendering)
- [App lifecycle and ViewManager](Application-Lifecycle-and-ViewManager)
- [Fixed application arena](Fixed-Application-Arena)
- [Resource limits and config.h](Resource-Limits-and-Configuration)
- [Callbacks and object lifetime](Callbacks-and-Lifetime)
- [Numeric ranges, formatting, and editing](Numeric-Values)
- [Canvas and page scrolling](Canvas-Camera)
- [Coroutines](Using-Coroutines)
- [Build and test the simulator](Build-and-Test-the-Simulator)
- [Known limitations](Known-Limitations)

## Repository map

```text
include/       Public headers; treat these as the API reference
src/           PixelUI and module implementations
examples/      App, Widget, ListView, and animation examples
simulator/     Qt6 desktop simulator
tests/         Capacity, lifecycle, and regression tests
third_party/   U8g2 and ETL submodules
```

The documentation explains how to use the framework. If it differs from the `v0.3.1-beta` source, follow the tagged source first, and please open an issue or PR to let me know.
