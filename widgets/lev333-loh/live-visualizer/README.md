# Live Visualizer

60 FPS real-time 24-band audio spectrum visualizer for Omalauncher.

## How it works

Because Android does not expose raw PCM audio streams through `NotificationListenerService`, this widget pairs with the open-source companion app **[VisBridge](https://github.com/lev333-loh/vis-bridge)** running locally on the phone:

- **VisBridge** captures FFT spectrum metadata (`Visualizer(0)` or `AudioPlaybackCapture` fallback) and broadcasts 24 normalized frequency bands (`[0.0..1.0]`) over `ws://127.0.0.1:18765`.
- Smooth 60 FPS rendering (`every frame` fast attack / smooth release) with `cava`-style idle bars when paused.
- Tap the widget to open its settings screen (`Bars` / `Dots` matrix style, `Mirrored` up-and-down toggle, player/bridge launchers, and optional fallback wave).
- Optional Linux source (`omarchyTheme`, using base `sed`/`awk`) reads the active Omarchy theme colors from `~/.config/omarchy/themes/` and syncs them to VisBridge over the local WebSocket.
- Includes `en`, `ru`, `uk`, and `zh` translations.
