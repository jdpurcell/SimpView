# SimpView

SimpView is a small, native image viewer for macOS, written in Swift.
It displays any image format that macOS can decode.
It's built for fast, keyboard/gesture-friendly browsing.

<img src="docs/screenshot.png" alt="Screenshot" width="511" height="381">

## Features

- Fast folder-based browsing with jump navigation and random image navigation.
- Zoom controls: Zoom to Fit, Zoom to Fill, Actual Size, Zoom In/Out with customizable step, and Sticky Zoom (i.e. preserve when navigating).
- HDR image support with Standard, Constrained High, and High dynamic range modes.
- Adjacent-image preloading (optional).
- Multi-window workflow with recent files, Show in Finder, and session restore support.
- Mouse, trackpad, and touchscreen controls, with configurable scroll behavior and a viewport context menu.
- Preferences for sort order, navigation speed (when holding down arrow keys), jump distance, title bar hiding, etc.
- Browse images directly from USB-connected cameras via PTP (Picture Transfer Protocol).
- Signed and notarized, so it opens normally without Gatekeeper workarounds.
- Lightweight and minimal. No buttons/toolbars in the viewer, no image thumbnail browser, no editing, no animation support, no metadata viewing, etc. If you need those, look elsewhere.

## Supported Platforms

- macOS 15+, Apple silicon only

## Controls

### Keyboard

| Action | Shortcut |
| --- | --- |
| Open image | ⌘O |
| Previous / next image | ← / → |
| Jump backward / forward | ⌥← / ⌥→ (distance set in Settings) |
| First / last image | Home / End |
| Random image | R |
| Zoom to Fit / Zoom to Fill | ⌘9 / ⌘8 |
| Actual Size | ⌘0 |
| Zoom in / out | ⌘+ / ⌘− |
| Set zoom level | L |
| Toggle Sticky Zoom | Z |
| Show in Finder | ⌘Return |
| Copy image file | ⌘C |
| Save a copy | ⇧⌘S |
| New / duplicate window | ⌘N / ⇧⌘N |
| Close window / close all windows | ⌘W / ⌥⌘W |

Hold an arrow key to continue navigating at the speed configured in Settings.

### Mouse and trackpad

| Input | Action |
| --- | --- |
| Left-button drag | Pan |
| Pinch | Zoom |
| Middle click | Zoom to Fit |
| ⌘ middle click | Zoom to Fill |
| Right click | Context menu |

Scrolling has two modes, selected by **Settings → Images → Scrolling pans**:

| Input | Default (off) | Scrolling pans enabled |
| --- | --- | --- |
| Vertical scroll | Zoom | Pan vertically |
| Horizontal trackpad scroll / swipe | Navigate | Pan horizontally |
| ⌘ vertical scroll | Pan vertically | Zoom |
| ⌘ horizontal trackpad scroll / swipe | Pan horizontally | Navigate |

### Touchscreen (macOS 27+)

Drag with one finger to pan, pinch to zoom, and touch and hold for the context menu.
Tap the left or right edge in the middle half of the viewport to go to the previous
or next image.

## Tips

- Middle click can be done via trackpad with [Middle](https://middleclick.app/) or [Multitouch](https://multitouch.app/). The latter requires setting `defaults write com.brassmonkery.Multitouch clickModifierPassThrough -int 1` for Command-key modifier functionality (i.e. Zoom to Fill).
