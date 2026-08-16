# PixelUI Wiki / PixelUI 文档

![PixelUI logo](images/About.png)

PixelUI 是我为小屏嵌入式项目编写的 C++ UI 框架，底层使用 [U8g2](https://github.com/olikraus/u8g2) 绘图，并用 [ETL](https://www.etlcpp.com/) 提供固定容量容器和回调。它最初是为我自己的硬件项目写的，所以文档会尽量说清楚实际怎么用，也会保留当前实现的限制。

> 本 Wiki 以 [`v0.3.1-beta`](https://github.com/Lawrence-Link/PixelUI/releases/tag/v0.3.1-beta) 为基线。

![AppLauncher running in the simulator](images/demo-applauncher.gif)

AppLauncher 在 Qt 模拟器中的运行效果。

## 从哪里开始 / Start here

1. [快速移植](Quick-Start-Guide-‐-快速移植)：初始化 U8g2 和 PixelUI，接好时间、输入和刷新。
2. [启动 AppLauncher](Load-AppLauncher-at-boot---加载应用菜单作为App引导)：显示第一个页面。
3. [构建第一个 App](Construct-your-first-app---构建你的第一个App)：了解生命周期、注册和退出。
4. [使用 Widget 与 Focus](Using-Widgets-and-Focus-Cursor-使用组件与焦点光标%28Focus%29)：组件、父子树和按键导航。
5. [使用动画](Using-Animations---使用动画) / [弹窗](Call-Popups---弹窗) / [BlinkState](Using-non‐blocking-BlinkState---使用非阻塞闪烁辅助类)。

## 常用界面 / Ready-made views

- [IconView 与 ListView](Using-IconView-and-ListView---使用图标与列表菜单)
- `AppLauncher`：基于 [IconView](Using-IconView-and-ListView---使用图标与列表菜单) 的应用入口。

## 理解内部结构 / Architecture

- [PixelUI 架构概览](PixelUI-Architecture---架构概览)
- [事件驱动渲染与任务模型](Event-Driven-Rendering---事件驱动渲染与任务模型)
- [App 生命周期与 ViewManager](Application-Lifecycle-and-ViewManager---应用生命周期与页面栈)
- [固定 App 内存区](Fixed-Application-Arena---固定应用内存区)
- [资源上限与 config.h](Resource-Limits-and-Configuration---资源上限与配置)
- [回调与对象生命周期](Callbacks-and-Lifetime---回调与生命周期)
- [Canvas 与页面滚动](Canvas-Camera-and-Chart-Buffers---画布滚动与图表缓冲区)
- [Coroutine](Using-Coroutines---使用协程)
- [构建与测试模拟器](Build-and-Test-the-Simulator---构建与测试模拟器)
- [已知限制](Known-Limitations---已知限制)

## 项目大致结构 / Repository map

```text
include/       对外头文件，使用 API 时以这里为准
src/           PixelUI 和各模块的实现
examples/      App、Widget、ListView 和动画示例
simulator/     Qt6 桌面模拟器
tests/         容量、生命周期和回归测试
third_party/   U8g2 和 ETL 子模块
```

Wiki 面向“怎么用”；如果 Wiki 和 `v0.3.1-beta` 不一致，请先以该 tag 的代码为准，也欢迎提 issue / PR 告诉我。
