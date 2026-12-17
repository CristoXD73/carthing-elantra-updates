# Car Thing updates (Hyundai Elantra screen)

My Spotify Car Thing checks [`manifest.json`](manifest.json) here every 10 minutes over the iPhone's Personal
Hotspot and installs any update with a higher `version`. Updates are SWUpdate-style `.swu` packages in
[`updates/`](updates/); they do **not** need a signature. Every install keeps a rollback copy, and the Car
Thing puts the old version back by itself if the update stops a service from running.

To publish one, from the `elantra` branch of steam-machine-second-screen (`screen-app/`):

```sh
tools/ota-publish.sh 1007 "What changed" build/carthing-ui-elantra=/usr/local/bin/carthing-ui
```

`manifest.json`:

```json
{"version": 1007, "url": "https://raw.githubusercontent.com/CristoXD73/carthing-elantra-updates/main/updates/1007.swu",
 "sha256": "...", "size": 123, "notes": "What changed", "mode": "now"}
```

`mode`: `now` installs straight away, `ask` asks on the screen first.
