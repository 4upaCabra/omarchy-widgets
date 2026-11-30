# Pi-hole

A Pi-hole v6 monitor. The tile shows % blocked, blocked and total queries today and the size of the
blocklist; taller tiles add clients, temperature, queries per minute and a graph. Tap it for the full view:
blocking and DNS status, pausing and resuming blocking, available updates, today's numbers, the Pi's CPU,
load, memory and temperature, network, the top blocked and allowed domains, the top client and the most
recently blocked domain, the admin panel and a reboot button.

Needs Linux in the launcher, and Pi-hole v6 (the `/api` it talks to came with v6).

## Setup

Tap the tile, then in **settings**:

1. **host or ip**: the Pi-hole's address. `http://192.168.1.2/admin` works too; the scheme, path and
   port are taken from it.
2. **api password**: the Pi-hole web password, or an app password from Settings > Web interface / API.
   It's saved to `~/.config/pihole-face/password` (mode 600) in the phone's Linux, never in the widget's
   settings, so it isn't synced to your other devices. **forget password** deletes it.
3. **polling**: how often it asks the Pi-hole, 2 to 60 seconds. It only polls while its home page shows.

## How it works

The widget runs a small Python script (embedded in the file, run with `python3 -c`) that logs in to
`/api/auth`, polls `/api/padd`, and prints one line of JSON per poll. Its session ID is kept in
`~/.config/pihole-face/session` (mode 600) and reused after a restart, so it never holds more than one of
the Pi-hole's API sessions; it logs out when it is stopped. Pausing and resuming blocking post to
`/api/dns/blocking` on that same session.

With **use https** on, the Pi-hole's certificate is not checked, since its own is self-signed.

## The reboot button (optional)

**hold to reboot** runs `ssh <user>@<host> sudo /sbin/reboot` from the phone's Linux. It never asks for a
password: without the setup below it fails and says why.

1. In settings, tap **show this phone's ssh key**. If the phone's Linux has no `~/.ssh/id_ed25519` yet,
   this creates one without a passphrase (so ssh can run unattended); otherwise it shows the existing one.
   **share key** sends it on.
2. On the Pi, add that line to `~/.ssh/authorized_keys` of the ssh user (`pihole` by default).
3. On the Pi, allow that user to run only the reboot without a password, in `/etc/sudoers.d/pihole-reboot`:

   ```
   pihole ALL=(ALL) NOPASSWD: /sbin/reboot
   ```

The first connection trusts the Pi's host key (`StrictHostKeyChecking=accept-new`); later ones check it.

## Errors and problems

A red dot and **ERR** on the tile mean the widget can't get data: the Pi-hole is unreachable, the password is
wrong, or the Pi-hole has no free API sessions. The full view says which, and what to do about it.

A yellow dot and **⚠ N** mean the Pi-hole itself reports problems: its diagnosis messages (Tools > Pi-hole
diagnosis, checked every 30 s) and DNS being offline. The tile shows the first one, the full view lists them all.
**↑** means a Pi-hole update is available, and **OFF** that blocking is paused.

## Buttons

Actions that change something need a long press: pause (5 min, 30 min, until resumed), resume, the admin
panel and reboot.
