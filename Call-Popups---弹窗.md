# Call Popups

> Popups are methods of alert / parameter selecting, that are managed by `PopupManager`.

Popups are derived from class `PopupBase`, and rendered uniformly by the UI core.

`PopupManager` internally maintains an etl::vector buffer. Popups with the highest priority will be rendered.

There're 3 types of Popups that are currently implemented (being used in my GeigerCounter project):

1. `PopupInfo`
2. `PopupProgress`
3. `PopupValue4Digits`

You should call APIs provided by PixelUI instance to simplify the process.