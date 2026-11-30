# OmAgent Simple Visualizer

A 1x1 pixel-art face that shows the OpenCode agents currently running on this device.

- `-_-` when no agent is active.
- `^_^` with the main agent only.
- `=_=`, `+_+`, `*_*` and `T.T` as 1, 2, 3–4 and 5+ subagents run.
- Small `accent`-colored pixel rings around the face mark running subagents.

The widget reads the local OpenCode service (`~/.local/state/opencode/service.json`) and
calls `/api/session/active` plus `/api/session/<id>` every 5 seconds. Sessions with a
`parentID` count as subagents; sessions without one count as the main agent. No token is
stored in the widget and nothing leaves the device.

Source and longer docs: https://github.com/edevsiv/OmAgent_Simple_Visualizer
