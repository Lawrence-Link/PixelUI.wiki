# **Welcome to the PixelUI wiki! / 欢迎来到 PixelUI Wiki！**

PixelUI is an embedded UI library based on U8g2lib and ETL (Embedded Template Library), designed for embedded systems.

PixelUI 是为嵌入式系统设计的OLED UI，基于U8g2lib与ETL.


**Overview** 总览
- [**Quick Start**](https://github.com/Lawrence-Link/PixelUI/wiki/Quick-Start-Guide-%E2%80%90-%E5%BF%AB%E9%80%9F%E7%A7%BB%E6%A4%8D) **起床移植！**
  - [Load AppLauncher at boot](https://github.com/Lawrence-Link/PixelUI/wiki/Load-AppLauncher-at-boot) **启动时加载应用菜单作为App引导**
  - [Construct your first app](https://github.com/Lawrence-Link/PixelUI/wiki/Construct-your-first-app) **构建你的第一个App**
  - [Using Animations](https://github.com/Lawrence-Link/PixelUI/wiki/Using-Animations---%E4%BD%BF%E7%94%A8%E5%8A%A8%E7%94%BB) **使用动画**
  - [Using Widgets](https://github.com/Lawrence-Link/PixelUI/wiki/Using-Widgets-and-Focus-Cursor-%E4%BD%BF%E7%94%A8%E7%BB%84%E4%BB%B6%E4%B8%8E%E7%84%A6%E7%82%B9%E5%85%89%E6%A0%87(Focus)) **使用Widgets**
  - [Using Non-block blinker](https://github.com/Lawrence-Link/PixelUI/wiki/Using-non%E2%80%90blocking-blinker---%E4%BD%BF%E7%94%A8%E9%9D%9E%E9%98%BB%E5%A1%9E%E9%97%AA%E7%83%81%E8%BE%85%E5%8A%A9%E7%B1%BB) **使用非阻塞闪烁辅助类**
  - [Call Popups]() **弹窗**
  - [Using IconView]() **使用标准图标菜单**
  - [Using ListView]() **使用标准列表菜单**

**Core Modules Explaination**
  - [Animation System]()
  - [App Management]()
  - [AtomicGuard]()
  - [Coroutine System]()
  - [StateMachine]()
  - [ViewManager]()

**Customization**
 - [Customize Popups]()

# Project Structures / 当前大体结构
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

