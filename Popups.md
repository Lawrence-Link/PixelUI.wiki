<!-- Generated from wiki-origin/docs/pixelui. Do not edit this Wiki page directly. -->

# Popups

Popups display short messages, progress, or a fixed-width integer input. In normal use, call `PixelUI::showPopup...()` directly instead of constructing Popup objects yourself.

## Information Popup

```cpp
if (!ui.showPopupInfo("Saved", "Settings", 80, 30, 1500)) {
    // The queue is full or the manager is dispatching.
}
```

## Progress Popup

The compatibility overload accepts an `int32_t&`, uses step 1 and percentage formatting, and now edits with `CommitOnConfirm` semantics:

```cpp
int32_t progress_ = 0; // persistent App member

ui.showPopupProgress(progress_, 0, 100, "Updating", 100, 40, 5000,
    [this](int32_t value) { progress_ = value; });
```

The removed `useApparentValue` flag has no Boolean replacement: choose percentage, raw, scaled, or unit-bearing text with a `NumericFormatter`.

For a configurable step or live editing, keep the range and formatter configuration as persistent members:

```cpp
NumericRange progressRange_{};
PercentageFormat progressFormat_{&progressRange_, "%"};

void showProgress() {
    if (!NumericRange::tryCreate(-40, 120, 5, progressRange_)) return;
    auto binding = ValueEditorBinding::reference(
        progress_, &SettingsApp::progressChanged, this);
    ui.showPopupProgress(binding, progressRange_,
        NumericFormatter::percentage(progressFormat_),
        "Updating", 100, 40, 5000, ValueEditPolicy::Live);
}
```

Progress input follows the edit policy explicitly:

| Input | `CommitOnConfirm` | `Live` |
| --- | --- | --- |
| LEFT/RIGHT | Change only the draft by `range.step()` | Write and notify after each successful step |
| SELECT | Write and notify if changed, then close | Close without an extra notification |
| BACK | Discard the draft and close | Restore and notify the original value if changed, then close |

If a binding write fails, the Popup stays open and keeps a consistent draft. See [Numeric values](Numeric-Values) for the session contract.

## Fixed-width integer input

```cpp
int32_t setpoint = 25;

if (!ui.showPopupValueDigits(
        setpoint,
        3,          // 1 - PIXELUI_MAX_INT_FIXED_WIDTH
        "Target",
        100,
        56,
        3000,
        [this](int32_t value) { target_ = value; })) {
    // request rejected
}
```

Construction and queueing do not modify `setpoint`. The digit count may range from 1 to `PIXELUI_MAX_INT_FIXED_WIDTH`.

The editor has two levels of interaction. Focus moves among every digit, OK, and CANCEL. Selecting a digit enters that digit's local edit mode; selecting it again leaves only that local mode and keeps the Popup open.

| State and input | Result |
| --- | --- |
| Focused digit + SELECT | Enter local digit editing |
| Active digit + LEFT/RIGHT | Change only that digit |
| Active digit + SELECT | Finish that digit; do not commit or close |
| OK + SELECT | Commit the combined value and close |
| CANCEL + SELECT, or BACK anywhere | Cancel the whole session and close |
| Timeout, `clearPopups()`, or destruction | Cancel an unfinished session |

The compatibility overload uses `CommitOnConfirm`: its callback runs once on OK, and only when the combined value changed. CANCEL and BACK do not invoke it. With the `ValueEditorBinding` overload and `ValueEditPolicy::Live`, each successful digit change writes and notifies immediately; every cancellation path restores and notifies the original value if it changed.

The default layout is 100x56. The minimum height is 56; the minimum width is computed from the wider of the digit row and the OK/CANCEL action row. Requests below those limits, or larger than the actual display, are rejected before enqueueing. In particular, the default editor cannot open on a 96x40 display; there is no silent compact-layout fallback.

Always check the return value. `false` means the binding, digit count, requested layout, display bounds, queue capacity, or protected-dispatch state rejected the request. `true` means only that the request was accepted; non-owning data must still survive its pending and active lifetime.

## Queue and capacity

PopupManager is a fixed-capacity FIFO:

```text
active Popup -> pending request 1 -> pending request 2
```

- Only the active Popup is constructed, drawn, and receives input.
- Pending entries are validated type-specific `etl::variant<InfoRequest, ProgressRequest, ValueDigitsRequest>` descriptors, processed in arrival order.
- `PIXELUI_MAX_POPUP_NUM` includes the active and pending Popups.
- There is no priority or preemption; a new request returns `false` when the queue is full.
- The active Popup lives in a single-slot `etl::variant_pool`. It is destroyed before the next Popup is constructed in the same stable slot.
- A request callback is moved through the queue and into the active Popup; it is not copied.
- Destroying one Popup stops only its own animations; it does not clear unrelated App animations.

## Lifetime and reentrancy

Text/title/font pointers, binding contexts, formatter contexts and referenced suffix/range objects, injected sessions, and references captured by callbacks are non-owning. Queueing extends their required lifetime through both pending and active use, not merely until `showPopup...()` returns.

Popping an App clears its active and pending Popups. Call `clearPopups()` earlier when data belongs to a shorter-lived owner.

PopupManager rejects enqueue and clear operations while constructing, destroying, updating, drawing, or dispatching input. Do not synchronously open or clear a Popup from those callbacks. Record the request and perform it after the current dispatch returns. Ordinary consecutive calls outside protected dispatch remain FIFO while capacity is available.
