# Call Popups

> Popups are methods of alert / parameter selecting, that are managed by `PopupManager`.

Popups are derived from class `PopupBase`, and rendered uniformly by the UI core.

`PopupManager` internally maintains an etl::vector buffer. Popups with the highest priority will be rendered.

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