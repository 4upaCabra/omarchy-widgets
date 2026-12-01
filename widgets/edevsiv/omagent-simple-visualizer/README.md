# OmAgent Simple Visualizer

A 1x1 animated pixel-art face that shows the OpenCode agents currently running on this
device, in the colors of the Linux theme.

- `-_-` when no agent is active.
- `^_^` with the main agent only.
- `=_=`, `+_+`, `*_*` and `T.T` as 1, 2, 3–4 and 5+ subagents run.
- The face color follows the theme palette: `green` when idle, `accent` for the main
  agent, `yellow` for 1–2 subagents, `orange` for 3–4 and `red` for 5 or more.
- A small eye orbits the face for each running subagent, in a lighter shade of the same
  status color.
- It breathes and blinks. Tap it for a hop, a `^_^` and two hearts (with haptic feedback).
- It draws only the face: no border, background or glow of its own. The outline around
  the tile is the launcher's.

The widget reads the local OpenCode service (`~/.local/state/opencode/service.json`) and
calls `/api/session/active` plus `/api/session/<id>` every 5 seconds. Sessions with a
`parentID` count as subagents; sessions without one count as the main agent. No token is
stored in the widget and nothing leaves the device.

Requires `python`. Source and longer docs:
https://github.com/edevsiv/OmAgent_Simple_Visualizer
