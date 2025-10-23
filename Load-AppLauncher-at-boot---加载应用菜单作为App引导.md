# Display Your First Page / 显示第一页内容

After successfully porting **U8G2** and **ETL** to your system, the next logical step is to display the first page on your screen — the **App Menu Page**, also known as **AppLauncher**. This page serves as the entry point for your entire system.

成功将 **U8G2** 和 **ETL** 移植到你的系统后，下一步就是要在屏幕上显示第一页——**应用菜单页**，也称为 **AppLauncher**。此页面是推荐作为整个系统的入口点。

---

## Overview / 概览
The **AppLauncher** is a standard **`IconView`** application. Its primary function is to poll all registered applications from the singleton instance of **`AppSystem`**.
Each application implements a standard interface derived from the base class **`IApplication`**. The **AppLauncher** visually represents these applications as icons that the user can select to open.

**AppLauncher** 是一个标准的 **`IconView`** 应用程序。它的主要功能是从 **`AppSystem`** 的单例实例中轮询所有已注册的应用程序。
每个应用程序都实现了从基类 **`IApplication`** 派生的标准接口。**AppLauncher** 将这些应用程序以图标的形式直观地展示出来，用户可以选择它们来打开。

---

## Understand the architecture / 理解架构
The system uses a layered architecture based on the **`ViewManager`** class maintained by the **`PixelUI`** instance. Here is how it works:
1. You may want to create the **AppLauncher** as the root application.
2. The **`ViewManager`** maintains a stack of applications (views).
3. The **`Renderer`** always renders the top view on the stack (or **`PopupWindows`**).
4. To display the launcher, simply push it to the view stack — it becomes the currently active view.
This architecture allows smooth transition between applications.

该系统使用一种分层架构，基于由 **`PixelUI`** 实例维护的 **`ViewManager`** 类。工作原理如下：
1. 一般情况下你大概会创建 **AppLauncher** 作为根应用程序，来引导你进入各个App程序。
2. **`ViewManager`** 维护一个应用程序（视图）堆栈。
3. **`Renderer`** 始终渲染堆栈顶部的视图（或 **`PopupWindows`**）。
4. 要显示启动器，只需将其推送到视图堆栈即可——它就成为了当前活动的视图。
这种架构允许应用程序之间平滑地切换。

---

## Pseudo Code Example / 伪代码示例
```C++
int main() {
#if (USE_STATIC_APP_REGISTER_ENABLED == 0) // If not using static app linking, register Apps manually
    registerApps();
    #endif

    ui.begin();
    auto appView = AppLauncher::createAppLauncherView(ui, *ui.getViewManagerPtr());
    ui.getViewManagerPtr()->push(appView);

        while (running) {
      
            if (event.has_value()) { // pass input event to this thread using a queue.
                ui.handleInput(eventOpt.value()); // pass ui input to it.
            }

            ui.renderer(); // call to render the context to display.
            std::this_thread::sleep_for(std::chrono::milliseconds(16)); // add some delay to the ui loop.
        }
}