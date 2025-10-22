# Display Your First Page

After successfully porting U8G2 and ETL to your system, the next logical step is to display the first page on your screen — the App Menu Page, also known as AppLauncher. This page serves as the entry point for your entire system.

## Overview
The **AppLauncher** is a standard ```IconView``` application. Its primary function is to poll all registered applications from the singleton instance of AppSystem.
Each application implements a standard interface derived from the base class ```IApplication```. The AppLauncher visually represents these applications as icons that the user can select to open.

## Understand the architecture
The system uses a layered architecture based on the ViewManager class maintained by the PixelUI instance. Here is how it works:
1. You may want to create the AppLauncher as the root application.
2. The ViewManager maintains a stack of applications (views).
3. The Renderer always renders the top view on the stack(or PopupWindows ).
4. To display the launcher, simply push it to the view stack — it becomes the currently active view.
This architecture allows smooth transition between applications.

## Pseudo Code Example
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
```
