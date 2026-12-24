# Gaming Mouse Tester

A lightweight, standalone HTML page for testing mouse buttons and scroll-wheel events in a web browser. It provides a dedicated testing rectangle and a timestamped event log.

## Features

- Detects mouse button presses and releases inside the test rectangle.
- Identifies standard buttons and reports numeric codes for additional buttons.
- Logs vertical and horizontal scroll-wheel deltas.
- Shows local timestamps with millisecond precision.
- Displays the current `buttons` bitmask for button events.
- Suppresses the context menu inside the testing area.
- Includes a **Clear log** button.
- Works offline with no dependencies or installation.

## Getting started

1. Save `mouse_tester.html` to your computer.
2. Open it in a modern browser (for example, Edge, Chrome, or Firefox).
3. Move the pointer into the outlined rectangle.
4. Press and release mouse buttons or move the scroll wheel.
5. Read the events in the log below the rectangle. Select and copy log text if needed.

## Button codes

| Code | Button |
| --- | --- |
| `0` | Left |
| `1` | Middle / wheel click |
| `2` | Right |
| `3` | Back / side |
| `4` | Forward / side |
| `5+` | Extra button (if exposed by the browser) |

## Example log

```text
[19:11:42.125] DOWN: Left (code 0) | buttons mask: 1
[19:11:42.247] UP: Left (code 0) | buttons mask: 0
[19:11:43.012] WHEEL: down | deltaX: 0, deltaY: 100
```

Timestamps use your computer's local time. The `buttons mask` represents which buttons are held during an event, not the identity of the button that triggered it.

## How it works

The page uses browser `pointerdown`, `pointerup`, `mousedown`, `mouseup`, and `wheel` events. Non-left mouse events may appear in both pointer and mouse event entries. Wheel deltas are logged as provided by the browser; their units can vary. The page does not record pointer movement or measure mouse polling rate.

## Limitations

- Some gaming mouse buttons are handled by mouse software, the operating system, or browser shortcuts and may not reach the page.
- Browser behavior differs, especially for side buttons and simultaneous button presses.
- The page is a browser input-event tester, not a hardware diagnostic or latency benchmark.
- The log is stored only in the page and is lost on refresh or closing the tab.

## Files

- `mouse_tester.html`: complete application, including its CSS and JavaScript.
- `README.md`: this guide.
