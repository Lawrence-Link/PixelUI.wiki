# PixelUI Implementation and Setup
**PixelUI 的移植**

> PixelUI relies on the full buffer mode U8G2 library as its foundational graphics driver, and Embedded Template Library for container. This means that a successful port and integration of U8G2 must be completed prior to setting up PixelUI. Please refer to the official U8G2 documentation, specifically the [u8g2setupcpp · olikraus/u8g2 Wiki](https://github.com/olikraus/u8g2/wiki/u8g2setupcpp) page, for detailed instructions on U8G2 porting, or scroll through internet :)

> PixelUI 依赖于 U8G2 库的全缓冲模式作为其基础图形驱动程序, 以及ETL作为低开销容器库。这意味着在设置 PixelUI 之前，你必须先完成 U8G2 与 ETL 的移植。请参考 U8G2 官方文档，特别是 [u8g2setupcpp · olikraus/u8g2 Wiki](https://github.com/olikraus/u8g2/wiki/u8g2setupcpp) 页面，获取关于 U8G2 移植的详细说明，或者在网上搜索相关内容 :)

## 1. U8G2 and ETL Integration 配置U8G2和ETL
To ensure the library can compile and function correctly, you must configure your build environment to locate the necessary header files.

为确保库能够正确联合U8G2与ETL以编译和运行，你需要配置构建环境以定位所需的头文件。

Include Paths: Ensure that the following directories are added to your build system's include paths (include_directory):

包含路径： 请确保将以下目录添加到您的构建系统的包含路径（include_directory）中：
- u8g2lib/csrc (For U8G2 C source files)
- u8g2lib/cppsrc (For U8G2 C++ source files)
- etl (For the Embedded Template Library, which PixelUI uses)

## 2. PixelUI Instance Creation 创建U8G2的实例
After successfully setting up and creating an instance of the U8G2 driver, you can proceed to create the PixelUI instance.
成功设置并创建 U8G2 驱动程序的实例， 随后创建 PixelUI 实例。

**1. Create U8G2 Instance.**

**创建 U8G2 实例**

```C++
// Replace the constructor with the one appropriate for your display and interface.
// 用U8G2派生的驱动创建U8G2派生类的实例
U8G2_SH1106_128X64_NONAME_F_4W_HW_SPI u8g2(U8G2_R0, /* cs=*/ 10, /* dc=*/ 9, /* reset=*/ 8);

// --------------------------------------------------------------------------------
// or customize your own init function, use full buffer mode:
// 或者自定义你自己的初始化函数
U8G2 u8g2;

void initU8G2(u8g2_t* u8g2) {
u8g2_Setup_sh1106_128x64_noname_f(u8g2, 
                                       U8G2_R0,
                                       u8g2_esp32_spi_byte_cb,
                                       u8g2_esp32_gpio_and_delay_cb);

// Initialize display
// 初始化屏幕
u8g2_InitDisplay(u8g2);

// Turn on display power
// 启动屏幕电源
u8g2_SetPowerSave(u8g2, 0);

// Clear buffer then send
// 清除屏幕
u8g2_ClearBuffer(u8g2);
u8g2_SendBuffer(u8g2);
}

initU8G2(u8g2.getU8g2());
```

**2. Create PixelUI Instance, passing the initialized U8G2 object as a parameter to its constructor.**

**创建 PixelUI 的实例，将`U8G2`作为构造函数的参数传入.**

``` C++
PixelUI ui(u8g2);
```

** 3. Rendering Loop and Input Handling **

**循环调用渲染以及轮询以提供输入事件**

The core display functionality is driven by the `renderer()` method, which displays current frame.

屏幕的绘制由`renderer()`执行，它会刷屏幕的当前帧.

- Calling `renderer()`: You should repeatedly call the ui.renderer() method within your main application loop or a dedicated UI task/thread.

调用`renderer()`: 你应在主循环或专用的 UI 任务/线程中重复调用 ui.renderer() 方法。

User interaction is processed by routing input events to the UI system.

用户与UI界面的交互是通过将输入事件路由到 UI 系统当前激活的目标来处理的。

- `handleInput(InputEvent)`: The ui.handleInput(InputEvent) method should be called when an input event is detected. This function processes the event and automatically routes it to the currently active content (e.g., the focused menu item or dialog).

- `handleInput(InputEvent)`： 当要输入事件时，应调用 ui.handleInput(InputEvent) 方法。该函数会处理此事件，并将其自动路由（或分派）到当前处于活动状态的内容（例如，获取焦点的菜单项或对话框）。

- Placement of handleInput: This method should be located within your UI task or main loop, where input devices (buttons, encoders, etc.) are actively monitored and polled.

- handleInput放置位置： 此方法应位于 UI 任务或主循环中，即输入设备（按钮、编码器等）被主动监测和轮询的地方。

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

**4. Heartbeat and Timekeeping**
**PixelUI uses an internally maintained timestamp to calculate animations, timeouts, and other time-dependent events. You must periodically provide a "heartbeat" to keep this internal clock accurate.**

**心跳与时间保持**
**PixelUI 使用内部维护的时间戳来计算动画、超时和其他依赖于时间的事件。你必须定期提供`Heartbeat(ms)`的调用来保持这个内部时钟的准确性。**

- Heartbeat(ms) Method: Call the ui.Heartbeat(ms) method regularly. The ms argument is the time interval (in milliseconds) since the last call.
Heartbeat(ms) 方法： 定期调用 ui.Heartbeat(ms) 方法。参数 ms 是自上次调用以来所经过的时间间隔（以毫秒为单位）。

- Recommended Implementation: It is highly recommended to place the Heartbeat call within a timer interrupt service routine (ISR) for consistent timing.
- 建议将 Heartbeat 调用放在定时器中断服务程序 (ISR) 中，实现不间断的计时。

- Suggested Interval: A call interval of $\mathbf{5ms}$ is a great choice. This sets the time granularity for all UI-related events to $5$ milliseconds.
- 建议间隔： 一个**$5\text{ms}$** 的调用间隔是非常好的选择。这将所有与 UI 相关的事件的时间粒度设置为 $5$ 毫秒。

```C++
// Example within a Timer ISR (Conceptual)
void HAL_TIM_PeriodElapsedCallback() {
    ui.Heartbeat(5); // Provide a 5ms heartbeat interval
}
```
