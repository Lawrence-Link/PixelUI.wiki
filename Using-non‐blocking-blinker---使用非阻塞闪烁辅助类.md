# Using non-blocking blinker / 使用非阻塞闪烁辅助类

> Blinker is a class-type that is especially useful when it comes to showing alert messages on your display.

> An example of it can be seen from the app_counter class in the Geiger-Counter-V3.

## Implement blinker class in your app class

```C++
// --- USER DEFINED APP: A Geiger counter UI demo ---
class APP_COUNTER: public IApplication {
private:
    PixelUI& m_ui;
    Blinker blinker_calibration_icon; // create a blinker assistant.

public:
    APP_COUNTER(PixelUI& ui) : 
    m_ui(ui), 
    blinker_calibration_icon(ui, 100), // 100ms initial blink interval;
    {}

    void draw() override {
      U8G2& u8g2 = m_ui.getU8G2();
      blinker_calibration_icon.update();
      if (blinker_calibration_icon.visible()) { // Determine if the it is the time to draw the icon.
        u8g2.drawXBM(/* draw something */);
      }
    }

    // ...
```

