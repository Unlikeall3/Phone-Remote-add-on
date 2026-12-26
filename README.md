# 📱 Phone Remote — turn your phone into the ultimate remote for Kodi, CoreELEC & LibreELEC

**One add-on. Your phone becomes a remote, a file manager, a torrent player, a TV home screen and a game console launcher — all without installing a single app on the phone.**

Phone Remote runs a tiny web server inside Kodi and serves a fast, mobile-first web app. Open the address in any phone browser and you are in control. No account, no cloud, no extra software: everything stays on your local network.

---

## 🎛️ Control Kodi like never before

- **Full remote control**: D-pad, OK, back, home, context menu, playback buttons, volume and mute, with haptic-style feedback.
- **Remote mode with gestures**: swipe two fingers up or down to open or close the remote; use a swipes-only pad for the dark room, when you don't even want to look at the screen. Choose what each gesture does in the settings.
- **Volume knob & network AV receiver control**: swipe two fingers left or right and a rotary volume dial appears (with a seek bar above it). It auto-hides, and automatically discovers and controls the volume of your **network-connected AV receiver** (including **Onkyo**).
- **Multi-channel DSP processor**: built-in DSP support for multi-channel audio processing, giving you greater control over your surround sound setup.
- **Text input** from the phone keyboard straight into Kodi search fields.
- **Audio and subtitle switching**, seek by tapping or dragging, resume points, queue management and playlists.
- **HDMI-CEC volume**, Wake-on-LAN, power menu and a **sleep timer**.
- **System status & Task Manager**: monitor CPU, RAM, temperature, network and storage at a glance, and use the built-in **Task Manager** to inspect and manage running processes.

## 🗂️ Browse and play everything

- **File browser** for local drives, **FTP, SMB and NFS**, with rename, copy, move and delete.
- **Library browsing**: movies, TV shows, music and recently watched, with posters and fanart.
- **File catalog search**: a fast index of your files so you can find anything in seconds.
- **Share a folder from the phone to Kodi**: stream files from your phone to the TV without copying them first.
- **Video & audio capture**: record video and audio streams directly using ffmpeg (on Android, through a built-in Termux bridge).
- **IPTV**: load M3U/M3U8 playlists with channels, and watch them right away.

## 🔎 Global search

One search box for everything. It looks through your **local library**, your **files and folders**, and also asks the search of add-ons such as **YouTube** and **TMDb Helper**, then shows the results in **separate rows**, plus a **Lampa** row (movies and series from TMDB that lead straight to torrents). Need another add-on? Add it with a simple `gsearch.json` file.

## 🧲 Tstreamer: watch torrents instantly

Our own built-in torrent streaming engine, tuned for weak ARM boxes.

- **Watch while it downloads**: sequential and "smart head" piece selection, so playback starts quickly and seeking works.
- **Fast seeking**: after a jump, the pieces right ahead of the new position are fetched first from several peers at once, with a per-seek timing breakdown in the log.
- **Multi-process workers** that share the already-received blocks of the hot piece, so they build it together instead of downloading the same data twice.
- **Careful with memory**: RAM budgets, cache release when nobody is watching and memory returned to the system when you switch movies. It is built to survive boxes with 3–4 GB of RAM.
- **Hash-checks files already on disk**, resumes partial downloads and removes torrents together with their files cleanly.
- Also works with **qBittorrent** and **Transmission**, if you prefer an external client.

## 🍿 Lampa inside Kodi

Browse TMDB collections, search for a movie or a series, pick a release from your **JacRed / Jackett** parser, and start playing it through Tstreamer. You can also send a stream from Lampa on your phone and play it on the big screen.

## 📺 TV mode & the Phone Remote skin

- **TV mode**: a Netflix-style home page in the browser, with rows of history, add-on collections, app tiles and search results, a hero banner, trailers, focus navigation and a download button.
- **Phone Remote skin**: one tap builds a clean, minimal skin from Estuary with a clock, animation and "recently watched" rows, and switches to it; you can revert from the same card at any time.
- Customisable rows, spacing and poster size, with add-on tiles and a Lampa tile on the home screen.

## 🎮 More than a media player (experimental)

On supported **CoreELEC** boxes (Amlogic), Phone Remote can run a full Linux next to Kodi, with no second kernel and no reboot:

- A **Debian arm64 desktop** (Xfce or Openbox + Firefox) on the same HDMI output.
- **PS2 emulation with ARMSX2** on the Mali GPU through the malisx2 Vulkan driver, with gamepad support (including phone-as-gamepad).
- **Windows games and apps via Wine / Proton** (box64), **RetroArch**, and **Android via Waydroid**, where the kernel allows it.
- **Custom GPU driver upload** from the web UI, with safety checks and one-click rollback.
- When you are done, one button returns you to Kodi.

*These features are experimental and depend on your device and kernel.*

## 🧰 Built for real-world use

- **Diagnostic report in one tap**: logs, system, audio, GPU and an automatic analysis of "what went wrong".
- **PIN and access control** for the web UI; loopback and local network are handled safely.
- **Works with** Kodi on Android, CoreELEC, LibreELEC and Linux; the same web UI can run on a phone that has Kodi itself.
- Installable as a PWA, so it feels like a native app on your home screen.
- Frequent releases, detailed changelog and a developer who reads your logs.

---

## 🚀 Install in one minute

1. Download `service.phoneremote-<version>.zip` from **Releases**.
2. Kodi → Add-ons → **Install from zip file**.
3. Restart Kodi. The address (default `http://<ip>:8090`) is shown in a notification.
4. Open it on your phone and add it to the home screen. Done.

## ❤️ Support the project

If Phone Remote makes your couch time better, please **star the repo**, report bugs with a diagnostic report, and subscribe to the developer's YouTube channel: https://youtube.com/@unlikeall3

*Phone Remote — the remote that thinks it's a media center.*