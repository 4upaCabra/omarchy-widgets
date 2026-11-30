# Water Widget+

Pixel-art hydration tracker for the Omalauncher home screen. Tap the glass or the `+`
button to log a 250 ml cup; watch the water rise, splash and bubble. A 7-day bar chart
keeps the week in view, and the daily goal can be changed right on the tile.

![Preview of the 3x1 tile with live data](preview.png)

This is version 2.2, based on the original `islate1/water` widget. Full source,
documentation and release notes: <https://github.com/edevsiv/water_widget_plus>.

## Features

- Filling glass with waves, bubbles, splashes and sparks when the goal is reached.
- Counter as `cups / goal` plus millilitres (250 ml per cup); default goal 8 cups (2 L).
- Seven-day chart with a goal line and weekday letters (`STQQSSD` in pt-BR, `MTWTFSS` in English).
- At midnight the previous day's total moves to the history and the counter resets.
- Second face for changing the goal (1–30 cups), reached by tapping the middle of the tile.
- Texts in English and Brazilian Portuguese through `strings { }`.
- Adaptive frame rate: 30 fps during animations, 8 fps when idle.
- Uses only theme colours, so it follows the current Omarchy theme.

## How to use

| Tap | Action |
|---|---|
| Glass or `+` | Log one cup (250 ml), up to 30 cups |
| `−` | Remove one cup, down to zero |
| Middle area | Flip to the goal screen and back |
| `+` / `−` on the goal screen | Raise / lower the goal by one cup |

Cups, goal, day and history are `persist` and survive launcher restarts.

## Requirements

None. The only source is `clock`; there are no shell commands, packages, API keys or
network calls, so `requires { pacman: [] }` is correct and the widget also works on a
phone without Linux installed.

## Development

The whole widget is one OWL file (owl 23) in this folder. Run the store checker from the
repository root:

```sh
java -jar tools/owl.jar review . widgets/edevsiv/water-widget-plus/widget.owl
```

Licensed under MIT; see the `meta` block in `widget.owl` and the licence in the source repository.
