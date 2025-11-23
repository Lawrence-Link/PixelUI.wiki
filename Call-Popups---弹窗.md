# Call Popups

> Popups are methods of alert / parameter selecting, that are managed by `PopupManager`.

Popups are derived from class `PopupBase`, and rendered uniformly by the UI core.

`PopupManager` internally maintains an etl::vector buffer. Popups with the highest priority will be rendered.

## Popup types
There're 3 types of Popups that are currently implemented (being used in my GeigerCounter project):

1. `PopupInfo`
2. `PopupProgress`
3. `PopupValue4Digits`

You should call APIs provided by PixelUI instance to simplify the process.

```C++
/** Create PopupInfo
     * @brief Shows an informational popup.
     * @param text The text content.
     * @param title Optional title.
     * @param width Popup width.
     * @param height Popup height.
     * @param duration Display duration.
     * @param priority Popup priority.
*/
ui.showPopupInfo(const char* text, const char* title = "", uint16_t width = 80, uint16_t height = 30, uint16_t duration = 3000, uint8_t priority = 0);
```

```C++
    /**
     * @brief Shows an popup contain 4 digits.
     * @param text The text content.
     * @param title Optional title.
     * @param width Popup width.
     * @param height Popup height.
     * @param duration Display duration.
     * @param priority Popup priority.
     * @param update_cb function callback when value changed.
     */
    void showPopupValue4Digits(
        int32_t& value,
        const char* title = "", 
        uint16_t width = 80, 
        uint16_t height = 30, 
        uint16_t duration = 3000, 
        uint8_t priority = 0, 
        std::function<void(int32_t val)> update_cb = nullptr);
```

```C++
/**
     * @brief Shows a progress popup.
     * @param value A reference to the progress value.
     * @param minValue Minimum value.
     * @param maxValue Maximum value.
     * @param title Optional title.
     * @param width Popup width.
     * @param height Popup height.
     * @param duration Display duration.
     * @param priority Popup priority.
     * @param update_cb function callback when value changed.
     * @param use_apparent_val Don't display the "%"
     */
    void showPopupProgress(int32_t& value, 
        int32_t minValue, 
        int32_t maxValue, 
        const char* title, 
        uint16_t width = 100, 
        uint16_t height = 40, 
        uint16_t duration = 3000, 
        uint8_t priority = 0, 
        std::function<void(int32_t val)> update_cb = nullptr, bool use_apparent_val = false);
```

