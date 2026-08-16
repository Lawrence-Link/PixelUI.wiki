<!-- Generated from wiki-origin/docs/pixelui. Do not edit this Wiki page directly. -->

# IconView and ListView

`IconView` and `ListView` are complete `IApplication` implementations, not Widgets placed inside another App.

## IconView

IconView suits a small number of items with XBM icons. A concrete derived class supplies its configuration:

```cpp
class ToolMenu final : public IconView {
public:
    ToolMenu(PixelUI& ui, void*) : IconView(ui) {
        IconItemList items;
        items.emplace_back("Clock", clockBits, nullptr);
        items.emplace_back("Counter", counterBits, nullptr);
        setItems(items);
        setTitle("< Tools >");
        enableProgressBar(true);
        enableStatusText(true);
        enableSelectedItemTitle(true);

        setSelectionCallback([this](int index, const IconItem&) {
            selected_ = index;
        });
    }

private:
    int selected_ = 0;
};
```

`IconItemList` is `etl::vector<IconItem, MAX_ICONVIEW_ITEMS>`. `title`, `bitmap`, and `userData` are non-owning pointers and must not refer to short-lived local data. AppLauncher is a ready-made use of IconView.

IconView computes its three visible slots, selector, scrolling, and progress bar from `getDisplayWidth()` and `getDisplayHeight()` using integer layout. It is not tied to a 128x64 display. The status text is composed through the shared fixed-buffer integer writer.

## ListView

ListView suits settings, Boolean switches, integer values, and nested submenus. It is abstract; a derived class must implement `onLoad()` and `onSave()`:

```cpp
class SettingsView final : public ListView {
public:
    SettingsView(PixelUI& ui, ListItem* items, int count)
        : ListView(ui, items, count) {}

    void onLoad() override {
        // Load storage values into the state referenced by ListItemExtra.
    }

    void onSave() override {
        // Write changed state back to storage.
    }
};
```

```cpp
bool soundEnabled = true;
int32_t brightness = 60;

ListItem items[] = {
    {.title = "Sound", .extra = {.switchValue = &soundEnabled}},
    {.title = "Brightness", .extra = {.intValue = &brightness}},
    {.title = "About", .pFunc = []() { open_about(); }},
};
```

A `ListItem` may point to a submenu through `nextList` and `nextListLength`. `PIXELUI_MAX_LISTVIEW_DEPTH` limits the history stack. Every ListItem, submenu, title string, and object referenced through an extra pointer must outlive the ListView.

ListView keeps at most one active switch animation, identified by the stable `ListItem*`, rather than keeping per-row animation state. Inactive switch positions come directly from their Boolean values. Consequently, equal row numbers in a parent and child menu never share animation state. The item arrays must therefore remain at stable addresses, not only remain alive.

The current ListView array API is intentionally low level. Consult `examples/ListViewDemo1.cpp` in the main repository before using it. Length must be greater than zero; do not construct it with an empty array.
