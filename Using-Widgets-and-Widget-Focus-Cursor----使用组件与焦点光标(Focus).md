# Using Widgets and Widget Focus Cursor / 使用组件与焦点光标(`Focus`)

> Widgets are organised visual content like `text_button`, `analog_clock`, `histogram`, that can be displayed in your app.

> 组件是应用内可以显示特定内容的预先整理好的视觉元素集合， 比如`文字按键text_button`, `模拟表盘analog_clock`,  `直方图histogram`等。

## Widget Catalog and Usage 组件目录和使用方法

All widgets are inherited from IWidget. You can integrate them into your applications by themselves(if there's no need for focusing) or alongside with FocusManagers.

所有小组件都继承自 IWidget。你可以将它们单独应用到你的App程序中（如果不需要聚焦）或与 FocusManagers 一起集成（这样可以用焦点光标指向它， 让其捕获焦点或执行更多内容。）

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

### Constructor Prototype / 构造函数原型
```C++
TextButton(PixelUI& ui, uint16_t x, uint16_t y, uint16_t w, uint16_t h) 
```

### Exported API / 导出API
|API|功用|functionality|
| :--- | :--- | :--- |
void onLoad() override; | 调用入场动画 |
void onOffload() override; | 析构 无实际用途 |
void draw() override; | 绘制控件图形 |
void setCallback(std::function<void()> cb) | 设置按下后的回调函数 |
void setPosition(uint16_t x, uint16_t y) | 再次配置位置 |
void setSize(uint16_t w, uint16_t h) | 配置按键宽高 |
void setText(const char* text) | 配置按键文字内容 |


