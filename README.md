# Msg

**A zero-dependency, single-file JavaScript library for highly customizable modal windows, stacked toast popups, and full-viewport overlays.**

Drop in one script (no external CSS file required) and spin up modals, corner-stacked notifications with auto-close progress bars, or full-screen app layers—complete with two-tier z-index stacking, scroll locking, per-element theming, and full lifecycle hooks.

[Live Demo & Documentation](https://merkoba.github.io/Msg/)

---

## Features

- **Zero Dependencies & Self-Contained** — Ships as a single JS file (`dist/msg.js` or `dist/msg.min.js`) with default styles injected automatically.
- **Modals, Popups & Full Windows** — Built-in presets (`popup`, `popup_autoclose`, `window`) plus 9 screen positions (`center`, edges, and corners).
- **Two-Tier `zStack` Layering** — Separate z-index tiers (`zStack_level: 1` for popups, `zStack_level: 2` for modals) so popups stack cleanly behind active modals while each tier manages its own top-most order.
- **Vertical & Horizontal `sideStack`** — Corner and edge popups automatically stack vertically or horizontally, collapse gaps on close, and reflow when content resizes.
- **Auto-Close & Progress Bar** — Built-in auto-close timers with an optional bound progress bar (countdown or count-up) or manual `set_progress()` / `get_progress()` control.
- **Smart Keyboard & Scroll Handling** — `Escape` closes the highest modal, optional `clear_editables` lets `Escape` clear active text inputs word-by-word (or completely) before closing, and per-element scroll locking keeps background content still.
- **Flexible DOM & CSS Customization** — Pass HTML strings or live DOM `Element` nodes, customize every sub-element's classes (with `!` prefix support for raw unprefixed classes), and hook into every lifecycle and mouse event.

---

## Installation

### Manual

Grab either file from `/dist`:

```html
<script src="msg.js"></script>
```

or minified:

```html
<script src="msg.min.js"></script>
```

### NPM

```sh
npm install msg-modal
```

```html
<script src="node_modules/msg-modal/dist/msg.js"></script>
```

or via CommonJS:

```js
const Msg = require(`msg-modal`)
```

---

## Quick Start

### Basic Modal

```js
const msg = Msg.factory({
  class: `blue`,
  enable_titlebar: true,
  center_titlebar: true,
})

// Show HTML string (or a DOM Element)
msg.show(`<i>Hello</i> <b>World</b>`)

// Or set title + body in one call
msg.show([`Notice`, `Your settings have been saved.`])
```

### Stackable Auto-Close Toast Popup

```js
function notify(title, message, theme = `green`) {
  const toast = Msg.factory({
    preset: `popup_autoclose`,
    class: theme,
    enable_titlebar: true,
    autoclose_delay: 3000,
  })

  toast.show([title, message])
}

notify(`Success`, `File uploaded.`)
notify(`Warning`, `Disk space is low.`, `red`)
```

### Full-Screen Window Layer

```js
const view = Msg.factory({
  preset: `window`,
})

view.show(`<div class="my-fullscreen-app">...</div>`)
```

---

## Presets

Presets set sensible defaults while still allowing any individual option to be overridden:

| Preset | Applied Defaults |
| :--- | :--- |
| `popup` | `class: "green"`, `enable_overlay: false`, `position: "bottomright"`, `remove_after_close: true`, `zStack_level: 1`, `window_width: "460px"`, `lock: false` |
| `popup_autoclose` | Same as `popup`, plus `autoclose: true`, `enable_progressbar: true` |
| `window` | `window_width/min_width/max_width: "100vw"`, `window_height/min_height/max_height: "100vh"`, `disable_transformations: true`, `disable_content_padding: true`, `full_content: true`, `window_x: "none"` |

---

## DOM Structure & Styling

Each created instance mounts the following structure inside `document.body`, with predictable IDs (`Msg-<part>-<id>`) and classes (`Msg-<part>` and `Msg-<part>-<class>`):

```text
[container]                 (instance.container)
  [overlay]                 (instance.overlay, optional)
    [overlay-x]             (instance.overlay_x, optional)
  [window]                  (instance.window)
    [window-floating-x]     (instance.window_floating_x, optional)
    [topbar]                (instance.topbar, created with titlebar or inner X)
      [titlebar]            (instance.titlebar, optional)
      [window-inner-x]      (instance.window_inner_x, optional)
    [content-container]     (instance.content_container)
      [content]             (instance.content)
    [progressbar-container] (instance.progressbar_container, optional)
      [progressbar]         (instance.progressbar, optional)
```

### Built-in Themes

Pass `class` as `"default"`, `"blue"`, `"red"`, `"green"`, or `"black"`.

### Custom Classes

- Multiple classes are space-separated: `class: "foo bar"` adds `Msg-window-foo Msg-window-bar`, etc.
- Override individual parts with `<part>_class` (e.g. `window_class`, `overlay_class`, `overlay_x_class`, `titlebar_class`, `content_class`, `progressbar_class`).
- Prefix a class name with `!` to use it verbatim without the `Msg-<part>-` prefix (e.g. `content_class: "!big"` adds class `big`).

---

## Options

### Core & Appearance

| Option | Default | Description |
| :--- | :--- | :--- |
| `preset` | `undefined` | `"popup"`, `"popup_autoclose"`, or `"window"` |
| `id` | Auto-increment | Unique instance ID used in DOM element IDs |
| `class` | `"default"` | Theme/class suffix applied to all parts (`default`, `blue`, `red`, `green`, `black`, or custom) |
| `<part>_class` | `undefined` | Override `class` for a specific part (`container_class`, `overlay_class`, `overlay_x_class`, `window_class`, `topbar_class`, `titlebar_class`, `window_inner_x_class`, `window_floating_x_class`, `content_container_class`, `content_class`, `progressbar_container_class`, `progressbar_class`) |
| `position` | `"center"` | `"center"`, `"top"`, `"bottom"`, `"left"`, `"right"`, `"topleft"`, `"topright"`, `"bottomleft"`, `"bottomright"` |
| `enable_overlay` | `true` | Render the backdrop overlay |
| `enable_titlebar` | `false` | Render the titlebar inside the topbar |
| `center_titlebar` | `false` | Center titlebar text (compensates for `inner_left` / `inner_right` close buttons) |
| `window_x` | `"floating_right"` (`"inner_right"` if titlebar enabled) | Close button inside window: `"inner_right"`, `"inner_left"`, `"floating_right"`, `"floating_left"`, or `"none"` |
| `overlay_x` | `"none"` | Close button inside overlay: `"right"`, `"left"`, or `"none"` |
| `window_width` / `window_height` | `"auto"` | CSS width/height of `Msg-window` |
| `window_min_width` / `window_min_height` | `"auto"` | CSS min-width/min-height of `Msg-window` |
| `window_max_width` / `window_max_height` | `"80vw"` / `"80vh"` | CSS max-width/max-height of `Msg-window` |
| `window_cursor` / `titlebar_cursor` | `"default"` | CSS cursor for window / titlebar |
| `window_unselectable` | `false` | Sets `user-select: none` on the window |
| `disable_transformations` | `false` | Disables positioning transforms and pins window to `top: 0; left: 0` |
| `disable_content_padding` | `false` | Removes default `1.2rem` content padding |
| `full_content` | `false` | Sets content `width: 100%; height: 100%` |
| `replace_linebreaks` | `false` | Replaces `\n` with `<br>` in `set()` and `set_title()` |

### Behavior, Stacking & Timers

| Option | Default | Description |
| :--- | :--- | :--- |
| `lock` | `true` | Adds `.Msg-overflow-hidden` to `locked_element` while open |
| `locked_element` | `"body"` | CSS selector passed to `document.querySelector()` for scroll locking |
| `closeable` | `true` | Whether the modal can be closed at all |
| `close_on_overlay_click` | `true` | Close when clicking the overlay |
| `close_on_titlebar_click` | `false` | Close when clicking the titlebar |
| `close_on_escape` | `true` | Close when pressing `Escape` while highest |
| `clear_editables` | `false` | When pressing `Escape` inside an active text input/textarea, clear the last word first instead of closing |
| `clear_editables_full` | `false` | With `clear_editables`, clear the entire input value on one `Escape` press |
| `close_on_show` | `false` | Close the modal before showing it again if already open |
| `close_others_on_show` | `false` | Close all other open windows when first shown |
| `scroll_on_show` | `true` | Reset content scroll position to top on `show()` |
| `persistent` | `true` | Keep DOM elements mounted after `close()`; if `false`, destroys DOM on close |
| `remove_after_close` | `false` | Destroy DOM and unregister instance from `Msg.instances` after `close()` |
| `zStack_level` | `2` | Z-index tier: `1` (starts at `5000000`) or `2` (starts at `50000000`) |
| `sideStack` | `"vertical"` | Stacking direction for edge/corner positions: `"vertical"`, `"horizontal"`, or `"none"` |
| `sideStack_padding` | `20` | Gap in pixels between stacked windows |
| `sideStack_collapse` | `true` | Collapse remaining stacked windows when one closes |
| `edge_padding_x` / `edge_padding_y` | `20` | Viewport edge padding in pixels |
| `autoclose` | `false` | Automatically close after `autoclose_delay` ms |
| `autoclose_delay` | `5000` | Delay in milliseconds before auto-closing |
| `enable_progressbar` | `false` | Render the bottom progress bar |
| `bind_progressbar_to_autoclose` | `true` | Animate the progress bar in sync with `autoclose_delay` |
| `reverse_autoclose_progressbar` | `false` | Animate from `0% → 100%` instead of `100% → 0%` |

### Callbacks & Event Hooks

All callbacks receive `instance` as their argument. Returning `false` from any `before_*` hook aborts that action.

- **Lifecycle hooks:** `before_create`, `after_create`, `before_show`, `after_show`, `before_set`, `after_set`, `before_set_title`, `after_set_title`, `before_set_progress`, `after_set_progress`, `before_close`, `after_close`, `after_last_closed`, `before_toggle`, `after_toggle`, `before_destroy`, `after_destroy`
- **Interaction hooks:** `on_click`, `on_middle_click`, `on_wheel_down`, `on_wheel_up`, `on_overlay_click`, `on_titlebar_click`, `on_x_button_click`

---

## Instance Methods

### Display & Content
- `show(content?)` — Opens the modal and brings it to the top of its `zStack_level`. Accepts an HTML string, an `Element`, `[title, content]`, or no arguments to re-display existing content.
- `set(html)` — Updates content (HTML string or `Element`) without opening.
- `set_title(html)` — Updates titlebar content without opening.
- `set_or_show(content)` — Calls `set()` (and `set_title()` if given `[title, html]`) when already highest; otherwise calls `show()`.
- `close()` / `toggle()` — Closes or toggles the modal.
- `html()` / `title_html()` — Returns current innerHTML of content / titlebar.
- `hide_titlebar()` / `show_titlebar()` — Hides or shows the topbar (`titlebar` + `window_inner_x`).
- `scroll_top()` / `scroll_bottom()` — Scrolls `content_container` to the top or bottom.
- `set_progress(percentage)` / `get_progress()` — Sets or reads the progress bar (`0`–`100`).

### Lifecycle & Stacking
- `create()` / `recreate()` / `destroy()` / `remove()` — Manage DOM creation, recreation (after changing IDs/classes/options), destruction, and unregistration from `Msg.instances`.
- `created()` / `is_open()` / `is_highest()` — Inspect instance state.
- `to_top()` — Brings an open window to the top of its z-index tier without triggering `show` hooks.
- `highest_zIndex()` / `highest_instance()` — Query the topmost open window across instances.

### Global / Registry Helpers
- `instances()` / `higher_instances()` / `lower_instances()` / `get_instance_by_id(id)`
- `any_open()` / `any_higher_open()` / `any_lower_open()`
- `num_open()` / `num_open_higher()` / `num_open_lower()`
- `show_all()` / `close_all()` / `close_all_higher()` / `close_all_lower()`
- `create_all()` / `recreate_all()` / `destroy_all()`

---

## Development

```sh
# Lint docs/msg.js
./utils/check.sh

# Build dist/msg.js and dist/msg.min.js from docs/msg.js
./utils/prepare
```

---

## License

MIT
