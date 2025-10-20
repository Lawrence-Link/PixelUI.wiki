# PixelUI Installation and Setup

PixelUI relies on the full buffer mode U8G2 library as its foundational graphics driver. This means that a successful port and integration of U8G2 must be completed prior to setting up PixelUI. Please refer to the official U8G2 documentation, specifically the [u8g2setupcpp · olikraus/u8g2 Wiki](https://github.com/olikraus/u8g2/wiki/u8g2setupcpp) page, for detailed instructions on U8G2 porting, or scroll through internet :)

## 1. U8G2 and ETL Integration
To ensure the library can compile and function correctly, you must configure your build environment to locate the necessary header files.

Include Paths: Ensure that the following directories are added to your build system's include paths (include_directory):
- u8g2lib/csrc (For U8G2 C source files)
- u8g2lib/cppsrc (For U8G2 C++ source files)
- etl (For the Embedded Template Library, which PixelUI uses)

## 2. PixelUI Instance Creation
After successfully setting up and creating an instance of the U8G2 driver, you can proceed to create the PixelUI instance.

1. Create U8G2 Instance: Instantiate your specific U8G2 object, typically a subclass of U8G2_LIB.

```C++
// Replace the constructor with the one appropriate for your display and interface.
U8G2_SH1106_128X64_NONAME_F_4W_HW_SPI u8g2(U8G2_R0, /* cs=*/ 10, /* dc=*/ 9, /* reset=*/ 8);

// --------------------------------------------------------------------------------
// or customize your own init function, use full buffer mode:
u8g2_Setup_sh1106_128x64_noname_f(u8g2, 
                                       U8G2_R0,
                                       u8g2_esp32_spi_byte_cb,
                                       u8g2_esp32_gpio_and_delay_cb);

// Initialize display
u8g2_InitDisplay(u8g2);

// Turn on display power
u8g2_SetPowerSave(u8g2, 0);

// Clear buffer then send
u8g2_ClearBuffer(u8g2);
u8g2_SendBuffer(u8g2);
```

2. Create PixelUI Instance: Create the PixelUI instance, passing the initialized U8G2 object as a parameter to its constructor.

``` C++
PixelUI ui(u8g2);
```

3. Rendering Loop and Input Handling
The core display functionality is driven by the renderer() method, which continuously updates the screen.
- Calling renderer(): You should repeatedly call the ui.renderer() method within your main application loop or a dedicated UI task/thread.

User interaction is processed by routing input events to the UI system.

- handleInput(InputEvent): The ui.handleInput(InputEvent) method should be called when an input event is detected. This function processes the event and automatically routes it to the currently active content (e.g., the focused menu item or dialog).

- Placement: This method should be located within your UI task or main loop, where input devices (buttons, encoders, etc.) are actively monitored and polled.
``` C++
void ui_task() {
    while (1) {
        // Handle input first
        InputEvent event = read_input_event(); // Function to get the latest input
        if (event_is_valid(event)) {
            ui.handleInput(event);
        }
        // render context
        ui.renderer();
        delay(10); // Introduce a delay for frame rate control
    }
}
```

4. Heartbeat and Timekeeping
PixelUI uses an internally maintained timestamp to calculate animations, timeouts, and other time-dependent events. You must periodically provide a "heartbeat" to keep this internal clock accurate.

- Heartbeat(ms) Method: Call the ui.Heartbeat(ms) method regularly. The ms argument is the time interval (in milliseconds) since the last call.

- Recommended Implementation: It is highly recommended to place the Heartbeat call within a timer interrupt service routine (ISR) for consistent timing.

- Suggested Interval: A call interval of $\mathbf{5ms}$ is a great choice. This sets the time granularity for all UI-related events to $5$ milliseconds.

```C++
// Example within a Timer ISR (Conceptual)
void HAL_TIM_PeriodElapsedCallback() {
    ui.Heartbeat(5); // Provide a 5ms heartbeat interval
}
```
