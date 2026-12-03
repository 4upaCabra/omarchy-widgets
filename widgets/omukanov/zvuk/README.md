# Zvuk

A home-screen remote for the official Zvuk Android app.

It shows what Zvuk is playing and controls it through the phone's media
session: cover, title, artist, album, progress and duration; play/pause,
previous/next, seeking and ±10 seconds; media volume; a 15/30/60-minute sleep
timer; and playback speed. It also shows the buttons Zvuk publishes in its
notification (like/dislike, shuffle, repeat and others when present), can
share the current track and open Zvuk.

## Requirements

- The Zvuk app is installed.
- The launcher has notification access. Android only exposes another app's
  media session with this permission; the widget shows a button that opens the
  setting.

## Notes

- This is a remote, not a full client: the library, search, wave and lyrics
  stay in Zvuk.
- The app's own buttons depend on what Zvuk publishes; the widget does not use
  Zvuk's API, account or tokens.
- Playback speed is sent to Zvuk for podcasts and audiobooks; music playback
  may ignore it.
- No daemon, no network requests and no personal data.

## License

MIT
