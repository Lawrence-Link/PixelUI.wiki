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

## NumScroll
