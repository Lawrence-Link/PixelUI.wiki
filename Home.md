# Welcome to the PixelUI wiki!

PixelUI is an embedded UI library based on u8g2 and ETL (Embedded Template Library), designed for embedded systems.

📚 Table of Contents
- [Project Structure]()

**Overview**
- [**Quick Start**](https://github.com/Lawrence-Link/PixelUI/wiki/Quick-Start-Guide)
  - [Load AppLauncher at boot](https://github.com/Lawrence-Link/PixelUI/wiki/Load-AppLauncher-at-boot)
  - [Construct your first app](https://github.com/Lawrence-Link/PixelUI/wiki/Construct-your-first-app)
  - [Using Animations](https://github.com/Lawrence-Link/PixelUI/wiki/Using-Animations---%E4%BD%BF%E7%94%A8%E5%8A%A8%E7%94%BB)
  - [Using Widgets]()
  - [Using Non-block blinker]()
  - [Call Popups]()
  - [Using IconView]()
  - [Using ListView]()
  

**Core Modules Explaination**
  - [Animation System]()
  - [App Management]()
  - [AtomicGuard]()
  - [Coroutine System]()
  - [StateMachine]()
  - [ViewManager]()

**Customization**
 - [Customize Popups]()

# Project Structures:
```
.
├── CMakeLists.txt
├── doc
│   └── img
├── examples
│   ├── app_counter.cpp
│   ├── app_cube_demo.cpp
│   ├── app_dynamic_info.cpp
│   ├── app_info.cpp
│   ├── app_registry.cpp
│   ├── app_registry.h
│   ├── app_time_settings.cpp
│   ├── charging_animation.cpp
│   └── ListViewDemo1.cpp
├── include
│   ├── blinker
│   ├── config.h
│   ├── core
│   │   ├── animation
│   │   ├── app
│   │   │   ├── app_system
│   │   │   └── IApplication(Interface)
│   │   ├── AtomicGuard
│   │   ├── CommonTypes
│   │   ├── coroutine
│   │   ├── StateMachine
│   │   └── ViewManager
│   ├── focus
│   ├── PixelUI(CORE)
│   ├── ui
│   │   ├── AppLauncher
│   │   ├── IconView
│   │   ├── IDrawable(Interface)
│   │   ├── ListView
│   │   └── Popup
│   │       ├── PopupBase
│   │       ├── PopupInfo
│   │       ├── PopupInterface
│   │       ├── PopupManager
│   │       ├── PopupProgress
│   │       └── PopupValue4Digits
│   └── widgets
│       ├── analog_clock
│       ├── brace
│       ├── curve_chart
│       ├── histogram
│       ├── icon_button
│       ├── IWidget.h
│       ├── label
│       ├── num_scroll
│       └── text_button
└── third_party/ (ETL and U8G2)
```

