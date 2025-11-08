## Wiki: Using Animations / 使用动画

> The **PixelUI** framework provides a powerful and easy-to-use animation system that allows you to smoothly transition any `int32_t` variable from its current value to a target value, creating fluid user interface effects. The core functionality is encapsulated in the `PixelUI::animate()` function.

> **PixelUI** 框架提供了一套强大易用的定点数动画系统，允许你将任何 `int32_t` 变量从当前值平滑过渡到目标值，从而创建流畅的非线性用户界面。核心功能封装在 `PixelUI::animate()` 函数中。

### 1. Core Animation Functions / 核心动画函数

Users should utilize the `animate` methods encapsulated within the `PixelUI` class as much as possible. These functions automatically create, start, and manage the animations, eliminating the need for users to interact directly with the underlying `Animation` classes.

用户应尽可能利用 `PixelUI` 主类中封装的 `animate` 方法。这些函数会自动创建、启动和管理动画，无需用户直接接触底层的 `Animation` 类。

![animate function](https://github.com/Lawrence-Link/PixelUI/blob/main/doc/img/animation_wiki.gif)

#### 1.1. Animating a Single Value / 动画单个值

Used to transition an integer variable from its current value to a target value.

用于将一个整数变量从其当前值过渡到目标值。

```cpp
/**
 * @brief Creates and starts a single-value animation.
 * @param value Reference to the value to animate.
 * @param targetValue The final value.
 * @param duration Duration of the animation (in ms).
 * @param easing Easing function to use (default: LINEAR).
 * @param prot Protection status (default: NOT_PROTECTED).
 */
void PixelUI::animate(int32_t& value, int32_t targetValue, uint32_t duration, 
                      EasingType easing = EasingType::LINEAR, 
                      PROTECTION prot = PROTECTION::NOT_PROTECTED);
```

### Example Usage (Referencing charging_animation.cpp): 
### 示例用法（参考 charging_animation.cpp）:
```C++
// Example: Smoothly transition ringPercent from current to 0 over 600ms, using EASE_OUT_CUBIC. This will create the Animation, and then add it to the Animation Manager. 
// 示例：将 ringPercent 从当前值平滑过渡到 0，历时 600ms，使用 EASE_OUT_CUBIC 缓动。 这会创建动画实例 并存入AnimationManager里
m_ui.animate(ringPercent, 0, 600, EasingType::EASE_OUT_CUBIC);
```

#### 1.2. Animating Two Values (2D Coordinates) / 动画两个值 (2D 坐标)
Used to simultaneously and smoothly transition two integer variables (typically X and Y coordinates), with both animations sharing the same duration and easing function.

用于同时平滑过渡两个整数变量（通常是 X 和 Y 坐标），两个动画共用相同的持续时间和缓动函数。
```C++
void PixelUI::animate(int32_t& x, int32_t& y, int32_t targetX, int32_t targetY, 
                      uint32_t duration, EasingType easing = EasingType::LINEAR, 
                      PROTECTION prot = PROTECTION::NOT_PROTECTED);
```

#### 1.3 Animation Manager / 动画管理器
AnimationManager was implemented to unify animation update and life cycle maintainance.

![AnimationManager](https://github.com/Lawrence-Link/PixelUI/blob/main/doc/img/Animation_Wiki2.png)

### 2. Rendering and Refresh Mechanism / 渲染与刷新机制
The ```PixelUI``` framework uses an redraw mechanism to cut down unnecessary display updates. Understanding the ```markDirty``` and ```setContinousDraw``` features is crucial for handling both static UI and animations.

PixelUI 框架使用一定的重绘机制来减少不必要的显示更新。理解 ```markDirty``` 和 ```setContinousDraw``` 是非常之重要的。

#### 2.1. Dirty Area Refresh / 脏区刷新
In the standard operating mode (when ```continousMode_``` is ```false```), the ```PixelUI::renderer()``` function relies on the dirty flag (```isDirty_```) to determine if a redraw is needed.

在标准操作模式下（即 ```continousMode_``` 为 ```false``` 时），```PixelUI::renderer()``` 函数依赖于脏标志位（```isDirty_```）来决定是否需要重绘。

- **With Animations**: When there are active animations, the underlying AnimationManager automatically signals the UI to redraw on every frame to reflect the value changes. **The renderer will automatically mark the dirty area and refresh the display.**

 - 有动画时： 当存在活动的动画时，底层的 AnimationManager 会自动通知 UI 在每一帧重绘，以反映数值变化。**渲染器会自动标定脏区并刷新**。

- **Without Animations**: Once all animations are complete, the automatic redraw calls will stop. ***The UI update will cease***. For any subsequent changes to the static UI (e.g., button press, state change), you must manually call ```m_ui.markDirty()``` to force a redraw.

 - **没有动画时**： 一旦所有动画完成，自动的重绘调用将停止。此时对 ```draw``` 的调用会停止，更新将会停止。 对于任何后续的静态 UI 更改（例如，按钮按下、状态切换），您必须手动调用 m_ui.markDirty() 来驱动刷新。

### 2.2. Continous Draw Mode / 连续绘图模式 (建议)
For applications that require a constantly running display loop (e.g., a clock face with seconds, or a complex visual effect not managed by the built-in ```animate``` function), you can enable continuous drawing.

对于需要持续运行显示循环的应用（例如，带有秒钟的时钟界面，或不使用内置 ```animate``` 函数管理的复杂视觉效果），可以启用连续绘图。

- Activation: Set the continuous mode flag in your application's entry point:

- 激活： 在 ```onEnter()``` 函数中设置连续模式标志：

```C++
void onEnter(ExitCallback cb) override {
    // ...
    m_ui.setContinousDraw(true); // Disables dirty detection and forces continuous draw
    m_ui.markDirty();
}
```

**Effect**: Enabling continousDraw disables the check for the dirty flag and forces renderer() to call draw() repeatedly. This is useful for disabling detection of dirty changes and continuously calling draw.

**效果**： 启用 continousDraw 会禁用对脏标志的检测，并强制 renderer() 反复调用 draw()。 

**Deactivation**: It is a best practice to disable this mode upon exiting to conserve resources:

**禁用**： 退出时禁用此模式以节省资源：
```C++
void onExit() override {
    m_ui.setContinousDraw(false); 
    // ... (Clear animations)
}
```

### 3. Animation Protection and Cleanup / 动画保护与清理

The `PROTECTION` parameter and cleanup functions allow fine-grained, two-tiered control over animation lifecycles.

`PROTECTION` 参数和清理函数允许对动画的生命周期进行二层次的精细控制。

| parameter / 参数 | Purpose / 作用 |
| :--- | :--- |
| `PROTECTION::PROTECTED` | Prevents the animation from being cleared by `clearUnprotectedAnimations()`. / 阻止动画被 `clearUnprotectedAnimations()` 清除。 |
| `PROTECTION::NOT_PROTECTED` | Default behavior. Animation is cleared when finished or by `clearUnprotectedAnimations()`. / 默认行为。动画完成或被 `clearUnprotectedAnimations()` 调用时会被清理。 |

| Function / 函数 | Purpose / 作用 |
| :--- | :--- |
| `m_ui.clearUnprotectedAnimations()` | Clears all **non-protected** animations. / 清理所有 **非** 受保护的动画。 |
| `m_ui.clearAllAnimations()` | Clears all animations (including protected ones). / 清理所有动画（包括受保护的）。 |