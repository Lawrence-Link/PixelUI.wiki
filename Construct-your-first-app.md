# Building Your First Application

This document explains how to build an application based on the IApplication interface, using a simplified code skeleton as a reference.

本文档解释了如何构建一个基于 PixelUI `IApplication` 接口的**App应用程序**。

## 1. Application Core Structure / App的结构
> **All applications must inherit from the IApplication interface.** This provides essential capabilities like lifecycle management (onEnter, onExit) and interaction handling (draw, handleInput).
> **所有应用程序都必须继承自 `IApplication` 接口**。这提供了基本的应用程序能力，例如生命周期管理（`onEnter` `onExit`）和交互处理（`handleInput`）。
### Example App Skeleton App骨架举例

```C++
class MyNewApp : public IApplication {
private:
    PixelUI& m_ui;
    FocusManager m_focusman;
    // Declare your widgets and state variables here
    // 稍后可以在此处定义控件
    // e.g., NumScroll my_setting_widget;

public:
    // Constructor: Takes a reference to the core UI interface
    // 构造函数接受一个对 `PixelUI` 的引用, 存入私有成员中
    MyNewApp(PixelUI& ui) : m_ui(ui) 
    // Initialize your components here
    // 可以在此处进行组件的栈上初始化
    // e.g., , my_setting_widget(ui)
    {};

    void draw() override;  // Called by renderer, to display context. 会被renderer调用，用来绘制UI上下文
    bool handleInput(InputEvent event) override;  // App side input handling APP侧输入事件处理
    void onEnter(ExitCallback cb) override; // called when entering the app (being pushed into the viewstack). 进入APP时调用（被压入视图栈）
    void onExit() override; // called when exiting app (being popped out of the view stack). 被弹出视图栈的时候调用
    void onPause() override; // called when new app being pushed into the viewstack, causing this one to pause. 新APP被压入视图堆栈，导致本应用暂停时调用
    void onResume() override; // called when new app being resumed (upper one being popped out.) 当本应用恢复时, 上层应用被弹出堆栈时调用
};
```

--- 

### Private Member Varibles / 私有成员变量

Applications private member typically contain the following **core components**:

应用程序私有成员通常包含以下**核心组件**：

1. **PixelUI& m_ui**: A reference to the framework's core UI interface, used to access system-level functions like drawing, animation, and coroutines. 对框架核心 UI 接口的引用，用于访问系统级功能，例如绘图、动画和协程， 也提供对U8G2的直接调用

2. **Widget Instances**: The primary building blocks of the UI, such as NumScroll, analog_clock, TextButton, and Label. UI 的主要图形要素，例如 `NumScroll`, `analog_clock`, `TextButton`, `Label`

3. **FocusManager**: Manages user interaction focus. It determines which widget currently receives key events, crucial for applications using physical buttons or directional input. 管理光标交互焦点。它决定了当前哪个部件接收按键事件，这对于使用物理按钮或方向输入的应用程序至关重要。

4. **Animation varibles**: For animation positions. 动画变量，用来标定坐标

## 2. Lifecycle and Initialization ```(onEnter)``` / App生命周期：初始化
The ```onEnter``` method is the application's entry point, used to perform all necessary setup and initialization.

`onEnter` 方法是应用程序的入口点，用于执行所有必需的设置和初始化。

```C++
void onEnter(ExitCallback cb) override {
    IApplication::onEnter(cb);
    m_ui.setContinousDraw(true); // Enable continuous drawing, no need for markDirty.

    // 1. Widget Configuration
    // Set position, size, range, etc., for all your widgets here.
    // e.g., my_widget.setPosition(10, 30);
    // e.g., my_widget.onLoad();

    // 2. Focus Management Setup
    // Add all interactive widgets to the FocusManager.
    // e.g., m_focusman.addWidget(&my_widget);
}
```

## 3. Exit and Cleanup (onExit) / App生命周期：析构与清理

**在退出的时候进行清理**

`onExit` is called when the application is closing, responsible for releasing resources and stopping activities.

`onExit` 会在应用程序弹出视图堆栈的时候被调用以进行资源清理。

```C++
void onExit() override {

    m_ui.setContinousDraw(false); // Stop continuous drawing to save power/CPU
    m_ui.removeCoroutine(&coroutine_anim); // Remove coroutine from the manager.
    
    // Perform any other necessary cleanup here
}
```

## 4. Drawing and Rendering ```(draw)``` / 绘图与renderer调用
The ```draw``` method is called every time the screen needs updating. This is where all rendering operations take place.

draw 方法在每次屏幕需要更新时都会被调用。所有渲染操作都在这里进行。

### Direct Access to the U8G2 Handle (```getU8G2()```)

**你可以直接访问U8G2的API！**

If you need to perform low-level, custom drawing operations (e.g., drawing lines, points, or rendering text with specific fonts), you can access the underlying U8G2 handle via the PixelUI reference.

如果你需要执行低级别、自定义的绘图操作（例如，绘制线条、点，或使用特定字体渲染文本），**可以直接通过 PixelUI 引用来访问底层的 U8G2 句柄。**

```C++
void draw() override {
    // Get the U8G2 handle via getU8G2() for low-level drawing
    U8G2& u8g2 = m_ui.getU8G2();

    // Perform low-level drawing operations
    // Example: Draw a simple box at (10, 10) with size 50x50
    u8g2.drawBox(10, 10, 50, 50);
    
    // ...
}
```

## 5. Input Handling (handleInput) / 输入事件处理
```handleInput``` is responsible for receiving and processing user input events (button presses or encoder rotates). Since every app manage its own ```FocusManager```, you should pass the event to the ```FocusManager``` in case there's an Widget in its active state.

`handleInput` 负责接收和处理用户输入事件（按钮按下或编码器旋转）。由于每个应用程序都管理自己的 `FocusManager`，因此在有部件处于活动状态时，你应该将事件传递给该 `FocusManager`

```C++
bool handleInput(InputEvent event) override {
    IWidget* activeWidget = m_focusman.getActiveWidget();
    
    // 1. Prioritize handling by the "Active" Widget
    // A widget becomes "active" when the user hits SELECT, and it requires multiple inputs 
    // to complete a task (e.g., number scrolling).

    // 1. 优先由“活动（Active）”组件处理 
    // 当用户按下 SELECT 键，且该组件需要多次输入来完成任务时（例如， NumScroll滚动）
    // 该部件就会变为**“活动”状态**。

    if (activeWidget) {
        if (activeWidget->handleEvent(event)) {
            // If the widget returns true, it's done processing, it time to hand control back.
            // 如果一个组件的handleInput返回了true, 那就代表已经完成了处理， 应该把控制权交回上一级
            m_focusman.clearActiveWidget();
        }
        return true; // Event handled 任务被处理了
    }
    
    // 2. Otherwise, execute focus movement and application-level actions
    if (event == InputEvent::BACK) {
        requestExit(); // Request application exit
    } else if (event == InputEvent::RIGHT) {
        m_focusman.moveNext(); // Move focus to the next widget
    } else if (event == InputEvent::SELECT) {
        m_focusman.selectCurrent(); // Select the current widget (may activate it)
    }
    return true;
}
```

## 6. Application Registration Mechanisms

To allow the framework to discover and launch your application using AppLauncher, it must be registered. The framework offers two primary mechanisms:

为了允许框架找到你的应用程序并使用AppLauncher进行引导，你的应用需要进行注册。UI框架提供了两种机制。

### Mechanism 1: Static Registration (USE_STATIC_APP_REGISTER_ENABLED)

** 方法1： 静态链接(DEMO 里启用声明 USE_STATIC_APP_REGISTER_ENABLED) **

This method enables the App to be automatically registered with the App system. You only need to place a single line of static registration code, which calls the App registrar, alongside your application definition.

这种方法使你只需在应用程序定义旁边添加一行静态注册代码调用App注册机，App即可自动被注册到App系统。

```C++
static AppRegistrar my_new_app_registrar({
    .title = "My New App",
    .bitmap = nullptr,
    .createApp = [](PixelUI& ui) -> std::unique_ptr<IApplication> {
        return std::make_unique<MyNewApp>(ui);
    },
    .order = 10
});
```

### Mechanism 2: Manual Registration (```AppItem``` Struct)
This method defines a simple ```AppItem``` struct, which then requires you to manually reference or register this struct within a global application list in your project's main configuration.

**这种方式首先要声明一个`AppItem`结构体，然后要求你手动地在项目的主配置中，将该结构体引用或注册到一个全局应用程序列表中。**

```C++
AppItem my_new_app_item{
    .title = "My New App",
    .bitmap = nullptr,
    .createApp = [](PixelUI& ui) -> std::unique_ptr<IApplication> { 
        return std::make_unique<MyNewApp>(ui); 
    },
};
```
**later in the program you shall execute things like this: **

**稍后在程序中你需要执行类似下面的模式：**

```C++
extern AppItem my_new_app_item;

void registerApps() {
    auto& app_man = AppManager::getInstance(); // acquire for global AppManager singleton..
    app_man.registerApp(my_new_app_item);
}
```

### Recommendation / 注册机制建议

Recommendation: In a production environment, it is generally **recommended to use Manual Registration** (defining the AppItem struct) because of the aggressive linker optimization.

**In embedded systems development, compilers and linkers often employ aggressive optimization strategies to produce the smallest and fastest firmware.**

Risk of Static Registration: Static registration relies on the compiler ensuring that the global static object (AppRegistrar) is initialized. If the linker determines that this object (and its application creation function) is not explicitly referenced or called elsewhere in the program flow, it may treat it as "Dead Code" and aggressively optimize it out and ignore it during the linking stage.

Stability of Manual Registration: By defining an AppItem struct and explicitly adding it to the AppManager vector, you create a clear reference to that data structure. This ensures your application is correctly discovered and loaded by the framework.

Therefore, unless you have full understanding of your linker's behavior, **using the Manual Registration mechanism is the safer approach to avoid your application mysteriously disappearing in release builds**.

---

推荐使用手动注册机制（即定义 `AppItem` 结构体）。 主要原因是激进的链接器优化。

**在嵌入式系统开发中，编译器和链接器为了生成最小、最快的固件，经常采用激进的优化策略。**

静态注册的风险： 静态注册依赖于编译器确保全局静态对象 `AppRegistrar` 能够被初始化。如果链接器判断该对象（以及它的应用程序创建函数）在程序流程中的其他地方没有被明确引用或调用，它可能会将其视为**“冗余代码”（Dead Code），并在链接阶段激进地将其剔除**。

手动注册的稳定性： 通过定义 `AppItem` 结构体并显式地将其添加到 `AppManager` 向量中，你就创建了一个对该数据结构的清晰引用。这能确保你的应用程序被框架正确地发现和加载。

因此，除非你完全确定你所使用的链接器的行为，否则使用**手动注册机制是一种更安全的方法**，可以避免你的应用程序在发布版本中莫名其妙地消失。