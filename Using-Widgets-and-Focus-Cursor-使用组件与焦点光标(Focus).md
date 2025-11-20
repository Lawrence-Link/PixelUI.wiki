# Using Widgets and Widget Focus Cursor / 使用组件与焦点光标(`Focus`)

> Widgets are organised visual content like `text_button`, `analog_clock`, `histogram`, that can be displayed in your app.

> 组件是应用内可以显示特定内容的预先整理好的视觉元素集合， 比如`文字按键text_button`, `模拟表盘analog_clock`,  `直方图histogram`等。

## Widget Catalog and Usage 组件目录和使用方法

All widgets are inherited from IWidget. You can integrate them into your applications by themselves(if there's no need for focusing) or alongside with FocusManagers.

所有小组件都继承自 `IWidget`。你可以将它们单独应用到你的App程序中（如果不需要聚焦）或与 FocusManagers 一起集成（这样可以用焦点光标指向它， 让其捕获焦点或执行更多内容。）

| Widget Class | Description | 中文描述 |
| :--- | :--- | :--- |
| **`NumScroll`** | A numerical value that can be scrolled up/down with animation. | 可通过动画向上/向下滚动的数值组件。 |
| **`Brace`** | Draws a decorative box around content, often used as a container. Can execute a callback on selection. | 装饰性边框, 通常用作显示内容的容器。选中时可执行回调。 |
| **`Label`** | Text string display. Supports all direction slide-in animation. | 文本字符串显示。支持各个方向的滑入动画。 |
| **`Clock`** | Analog clock face with moving hands. | 带有指针的模拟时钟界面。 | `Clock(PixelUI& ui)` |
| **`IconButton`** | A button component with an XBM icon image | 带有XBM图标的按钮组件 |
| **`TextButton`** | A button component with text content. | 带有文本内容的按钮组件。 |
| **`Histogram`** | Displays a bar chart for data visualization. | 显示用于数据可视化的条形图。 |
| **`CurveChart`** | Displays a line graph for data visualization. | 显示用于数据可视化的曲线图。 |

现在 PixelUI 对各种组件Widget的构造函数形式进行了统一来尽可能减少样板代码。一般情况下，组件Widget的构造函数会要求你提供以下内容：
- 对PixelUI的引用
- 方形Widget左上角的坐标 或 圆形Widget的圆心坐标
- Widget外形大小宽(`Width`)高(`Height`)或者半径(`Radius`)
- Widget其余需要在初始化时得知的参数（比如`Label`的弹出方向）

## TextButton / 文字按键控件

### Demonstration / 示意图
![Demonstration](https://github.com/Lawrence-Link/PixelUI/blob/main/doc/img/btn_wiki.png)

### Constructor Prototype / 构造函数原型
```C++
TextButton(PixelUI& ui, uint16_t x, uint16_t y, uint16_t w, uint16_t h, const char* text = "") 
```

### Exported API / 导出API
|API|功用|Functionality|
| :--- | :--- | :--- |
void onLoad() override; | 调用入场动画 | Call to  activate loading animation |
void onOffload() override; | 析构 无实际用途 | Call when being destructed, not used |
void draw() override; | 绘制控件图形 | Draw the widget on display |
void setCallback(std::function<void()> cb) | 设置按下后的回调函数 | Set callback invoked on focus selection |
void setPosition(uint16_t x, uint16_t y) | 再次配置位置 | Reconfigure the position |
void setSize(uint16_t w, uint16_t h) | 再次配置宽高 | Reconfigure the width and the height |
void setText(const char* text) | 配置文字内容 | Set the text content |

## CurveChart / 折线图

### Demonstration / 示意图
![Demonstration](https://github.com/Lawrence-Link/PixelUI/blob/main/doc/img/curve_chart_wiki.png)

### Constructor Prototype / 构造函数原型
```C++
CurveChart(PixelUI& ui, uint16_t pos_x, uint16_t pos_y, uint16_t size_w, uint16_t size_h, uint16_t size_w_exp, uint16_t size_h_exp, EXPAND_BASE base)
```

> `CurveChart` internally maintains a ring float buffer, whose length is determined by the parameter `size_w_exp` at initialization. It cannot be modified later.

> `CurveChart`内部会维护一个float环形缓冲区, Buffer的长度在初始化时由`size_w_exp`确定, 并不可再次被修改.

### Exported Base API / 导出的基础API
|API|功用|Functionality|
| :--- | :--- | :--- |
void onLoad() override; | 调用入场动画 | Call load animation |
void onOffload() override; | 析构 无实际用途 | Called when being destructed, not used |
void draw() override; | 绘制控件图形 | Draw the widget on display |
void setPosition(uint16_t x, uint16_t y) | 再次配置位置 | Reconfigure the position |
void setSize(uint16_t w, uint16_t h) | 再次配置宽高 | Reconfigure the width and the height |
bool isExpanded() | 返回扩张状态 | Get the expansion state |

### Exported Data manipulation API / 导出的数据操作API
|API|功用|Functionality|
| :--- | :--- | :--- |
void addData(float value) | 给CurveChart添加一位数据 | Add a data point to the CurveChart |
void clearData(); | 清理缓冲区 | Clear the data buffer |
float getMaxValue() const; | 获取历史最大值 | Get maximum value in the history |
float getAverageValue() const; | 获取历史平均值 | Get average value in the history |
float getMinValue() const; | 获取历史最小值 | Get minimum value in the history |
bool handleEvent(InputEvent event) | 接受输入事件 | To accept the input event |

### Description / 备注声明
`handleInput()` is generally managed by the app’s `FocusManager`. Upon receiving a `SELECT` event, the `CurveChart` expands based on `EXPAND_BASE` to the target size `size_w_exp` and `size_h_exp`; pressing it again (Sending `SELECT`) will collapse it. During this process, the Y-axis automatically scales according to the data, while the X-axis stretches or contracts to show or hide additional data points.

`handleInput`一般使用App内的`FocusManager`进行管理. 接受到`SELECT`事件后, `CurveChart`会基于`EXPAND_BASE`将自身扩大到目标大小`size_w_exp`与`size_h_exp`, 再次按下会收回. 过程中Y轴会自动根据数据进行缩放, X轴会拉伸以展示 / 隐藏多余数据点.

## Histogram / 直方图

### Demonstration / 示意图
![Demonstration](https://github.com/Lawrence-Link/PixelUI/blob/main/doc/img/histogram_wiki.png)

> ** Basically the same as `CurveChart`. **

> ** 同 `CurveChart` 基本一致 **

> `Histogram` internally maintains a ring float buffer, whose length is determined by the parameter `size_w_exp` at initialization. It cannot be modified later.

> `Histogram`内部会维护一个float环形缓冲区, Buffer的长度在初始化时由`size_w_exp`确定, 并不可再次被修改.

### Constructor Prototype / 构造函数原型
```C++
Histogram(PixelUI& ui, uint16_t pos_x, uint16_t pos_y, uint16_t size_w, uint16_t size_h, uint16_t size_w_exp, uint16_t size_h_exp, EXPAND_BASE base)
```

## Analog Clock / 大表盘
![Demonstration](https://github.com/Lawrence-Link/PixelUI/blob/main/doc/img/analog_clock_wiki.png)

> Demo: app_demo_analogclock_numscroll.cpp

### Constructor Prototype / 构造函数原型
```C++
Clock(PixelUI& ui, uint16_t pos_x, uint16_t pos_y, uint16_t radius)
```

### Exported Base API / 导出的基础API
|API|功用|Functionality|
| :--- | :--- | :--- |
void onLoad() override; | 调用入场动画 | Call load animation |
void onOffload() override; | 析构 无实际用途 | Called when being destructed, not used |
void draw() override; | 绘制控件图形 | Draw the widget on display |
void setPosition(uint16_t x, uint16_t y) | 再次设置位置 | Reconfigure the position |
void setRadius(uint16_t w, uint16_t h) | 再次设置半径 | Reconfigure the width and the height |
 
### Exported Data manipulation API / 导出的数据操作API
|API|功用|Functionality|
| :--- | :--- | :--- |
void setHour(uint8_t hour) | 设置小时 (0-12) | Set clock hour hand
void setMinute(uint8_t minute) | 设置分钟 (0-60) | Set clock minute hand
void setSecond(uint8_t second) | 设置秒 (0-60) | Set clock second hand

## NumScroll / 选数框
![Demonstration](https://github.com/Lawrence-Link/PixelUI/blob/main/doc/img/NumScroll_wiki.png)

### Constructor Prototype / 构造函数原型
```C++
NumScroll(PixelUI& ui, uint16_t x, uint16_t y, uint16_t w, uint16_t h)
```

> Demo: app_demo_analogclock_numscroll.cpp

### Exported Base API / 导出的基础API
|API|功用|Functionality|
| :--- | :--- | :--- |
void onLoad() override; | 调用入场动画 | Call load animation |
void onOffload() override; | 析构 无实际用途 | Called when being destructed, not used |
void draw() override; | 绘制控件图形 | Draw the widget on display |
void setPosition(uint16_t x, uint16_t y) | 再次配置位置 | Reconfigure the position |
void setSize(uint16_t w, uint16_t h) | 再次配置宽高 | Reconfigure the width and the height |
uint32_t getTimeout() const override | 返回Timeout时长 | Get the expansion state |

### Exported Data manipulation API / 导出的数据操作API
|API|功用|Functionality|
| :--- | :--- | :--- |
void setRange(int32_t min_val, int32_t max_val) | 设置数值区间 | Set the value range |
void setValue(int32_t val) | 设置当前数值 | Set the current value |
void setFixedIntDigits(uint8_t digits) | 设置固定显示位数 | Set fixed number of integer digits |
int32_t getValue() | 获取当前选中数值 | Get the currently selected value |

## Label / 标题
![Demonstration](https://github.com/Lawrence-Link/PixelUI/blob/main/doc/img/Label_Wiki.png)

> Demo: app_demo_textbutton_label.cpp

### Constructor Prototype / 构造函数原型
```C++
Label::Label(PixelUI& ui, uint16_t x, uint16_t y, const char* content, POS pos, const uint8_t* font = u8g2_font_wqy12_t_gb2312)
```

### Exported Base API / 导出的基础API
|API|功用|Functionality|
| :--- | :--- | :--- |
void onLoad() override; | 调用入场动画 | Call load animation |
void onOffload() override; | 析构 无实际用途 | Called when being destructed, not used |
void draw() override; | 绘制控件图形 | Draw the widget on display |
void setPosition(uint16_t x, uint16_t y) | 再次配置位置 | Reconfigure the position |
void setLoadPos(POS pos) | 再次配置滑入方向 | Reconfigure the slide in direction of the loading animation |

### Exported Data manipulation API / 导出的数据操作API
|API|功用|Functionality|
| :--- | :--- | :--- |
void setText(const char* source) | 设置文字内容 | Set the text |
void setCallback(std::function<void()> cb) | 设置Focus回调 | Set callback invoked on focus selection |

## Brace / 展示框
![Demonstration](https://github.com/Lawrence-Link/PixelUI/blob/main/doc/img/brace_wiki.png)

### Constructor Prototype / 构造函数原型
```C++
Brace::Brace(PixelUI& ui, uint16_t pos_x, uint16_t pos_y, uint16_t size_w, uint16_t size_h)
```

### Exported Base API / 导出的基础API
|API|功用|Functionality|
| :--- | :--- | :--- |
void onLoad() override; | 调用入场动画 | Call load animation |
void onOffload() override; | 析构 无实际用途 | Called when being destructed, not used |
void draw() override; | 绘制控件图形 | Draw the widget on display |
void setPosition(uint16_t x, uint16_t y) | 再次配置位置 | Reconfigure the position |
void setSize(uint16_t x, uint16_t y) | 再次配置大小 | Reconfigure the width and the height |

### Exported Data manipulation API / 导出的数据操作API
|API|功用|Functionality|
| :--- | :--- | :--- |
void setDrawContentFunction(std::function<void()> func) | 设置以Brace为中心的绘图内容 | Set the drawing function for Brace-centered content |
void setCallback(std::function<void()> cb) | 设置Focus选中回调 | Set callback invoked on focus selection |