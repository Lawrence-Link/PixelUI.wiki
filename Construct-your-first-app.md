# Building Your First Application

This document explains how to build an embedded application based on the IApplication interface, using a simplified code skeleton as a reference.

## 1. Application Core Structure
> All applications must inherit from the IApplication interface. This provides essential capabilities like lifecycle management (onEnter, onExit) and interaction handling (draw, handleInput).

### Example App Skeleton
```C++
class MyNewApp : public IApplication {
private:
    PixelUI& m_ui;
    FocusManager m_focusman;
    // Declare your widgets and state variables here
    // e.g., NumScroll my_setting_widget;
    // e.g., std::shared_ptr<Coroutine> animationCoroutine_;

public:
    // Constructor: Takes a reference to the core UI interface
    MyNewApp(PixelUI& ui) : m_ui(ui) 
    // Initialize your components here
    // e.g., , my_setting_widget(ui)
    {};

    void draw() override;
    bool handleInput(InputEvent event) override;
    void onEnter(ExitCallback cb) override;
    void onExit() override;
};
```

### Private Member Varibles
Applications typically contain the following core components:

1. ```PixelUI& m_ui```: A reference to the framework's core UI interface, used to access system-level functions like drawing, animation, and coroutines.

2. **Widget Instances(optional)**: The primary building blocks of the UI, such as NumScroll, Clock, TextButton, and Label.

3. **FocusManager (optional)**: Manages user interaction focus. It determines which widget currently receives key events, crucial for applications using physical buttons or directional input.

## 2. Lifecycle and Initialization ```(onEnter)```
The ```onEnter``` method is the application's entry point, used to perform all necessary setup and initialization.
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

## 3. Drawing and Rendering ```(draw)```
The ```draw``` method is called every time the screen needs updating. This is where all rendering operations take place.

### Key Point: Direct Access to the U8G2 Handle (```getU8G2()```)
If you need to perform low-level, custom drawing operations (e.g., drawing lines, points, or rendering text with specific fonts), you can access the underlying U8G2 handle via the PixelUI reference.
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

## 4. Input Handling (handleInput)
```handleInput``` is responsible for receiving and processing user input events (button presses or encoder rotates). Since every app manage its own ```FocusManager```, you should pass the event to the ```FocusManager``` in case there's an Widget in its active state.

```C++
bool handleInput(InputEvent event) override {
    IWidget* activeWidget = m_focusman.getActiveWidget();
    
    // 1. Prioritize handling by the "Active" Widget
    // A widget becomes "active" when the user hits SELECT, and it requires multiple inputs 
    // to complete a task (e.g., number scrolling, text input).
    if (activeWidget) {
        if (activeWidget->handleEvent(event)) {
            // If the widget returns true, it's done processing, hand control back to FocusManager
            m_focusman.clearActiveWidget();
        }
        return true; // Event handled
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

## 5. Exit and Cleanup (onExit)

onExit is called when the application is closing, responsible for releasing resources and stopping activities.
```C++
void onExit() override {
    m_ui.setContinousDraw(false); // Stop continuous drawing to save power/CPU

    // Clean up coroutines. This will be explained in later chapters.
    if (animationCoroutine_) {
        m_ui.removeCoroutine(animationCoroutine_);
        animationCoroutine_.reset();
    }
    
    // Perform any other necessary cleanup here
}
```

## 6. Application Registration Mechanisms
To allow the framework to discover and launch your application using AppLauncher, it must be registered. The framework offers two primary mechanisms:

### Mechanism 1: Static Registration (USE_STATIC_APP_REGISTER_ENABLED)

This method leverages C++ global object initialization to automatically add the application to the list via a static global object (AppRegistrar).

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
```C++
AppItem my_new_app_item{
    .title = "My New App",
    .bitmap = nullptr,
    .createApp = [](PixelUI& ui) -> std::unique_ptr<IApplication> { 
        return std::make_unique<MyNewApp>(ui); 
    },
};
```
later in the program you shall execute things like this: 
```C++
extern AppItem my_new_app_item;

void registerApps() {
    auto& app_man = AppManager::getInstance(); // acquire for global AppManager singleton..
    app_man.registerApp(my_new_app_item);
}
```

### Recommendation and Rationale

Recommendation: In a production environment, it is generally recommended to use Manual Registration (defining the AppItem struct).

Reason: Aggressive Linker Optimization

In embedded systems development, compilers and linkers often employ aggressive optimization strategies to produce the smallest and fastest firmware.

Risk of Static Registration: Static registration relies on the compiler ensuring that the global static object (AppRegistrar) is initialized. If the linker determines that this object (and its application creation function) is not explicitly referenced or called elsewhere in the program flow, it may treat it as "Dead Code" and aggressively optimize it out and ignore it during the linking stage.

Stability of Manual Registration: By defining an AppItem struct and explicitly adding it to the AppManager vector, you create a clear reference to that data structure. This ensures your application is correctly discovered and loaded by the framework.

Therefore, unless you have full understanding of your linker's behavior, using the Manual Registration mechanism is the safer approach to avoid your application mysteriously disappearing in release builds.