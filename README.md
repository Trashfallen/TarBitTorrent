# TarBitTorrent

[Русская версия](README.ru.md)

BitTorrent client for Windows: a single Go exe, its own window, tray icon, self-update. No installation.

## Features

- **Adding torrents.** Magnet links, info hashes and .torrent files: the "Add" button, drag and drop, Ctrl+V anywhere, double click on a .torrent, magnet links from the browser.
- **Add dialog.** Folder, file selection, start now or paused, sequential download (watch a video before it finishes).
- **Torrent list.** Filters, search, sorting, column picker (right click on the header), context menu.
- **Details.** General info with a piece map, files with priorities, peers with their source (tracker, DHT, PEX, LSD), trackers with status, speed graph.
- **Limits.** Speed limits and "turtle" mode, ratio limit, download queue, moving files.
- **Speed test.** Ping, download and upload through Ookla servers (picked by ping), test history. Torrents slow down while the test runs.
- **Tray.** Open, pause/resume all, "turtle", quit. Closing the window hides it to the tray; a notification when a download finishes.
- **System.** Autostart with Windows, magnet and .torrent association, dark, light or system theme (the title bar follows it).
- **Updates.** When a new version is out, an "Update" button appears: the app downloads it, replaces itself and restarts with the same torrents.

## How seeds and peers are found

- All channels at once: trackers, DHT, PEX, local peer discovery (LSD, BEP 14), incoming connections through UPnP/NAT-PMP, TCP and uTP.
- The app polls trackers itself: you see the state of each one (working, error, seeds and peers in the swarm) and can re-announce before the tracker interval.
- Live public trackers are added to public torrents (the list refreshes every 12 hours), plus the ISP retracker `retracker.local`.
- The DHT routing table and known peers of each torrent are saved between runs, so search starts right after a restart.
- "Peer hunter": while a torrent has fewer than 8 peers or gets no data for a minute, it re-announces on all trackers and the local network (15 s, 30 s, 1, 2, 5 min) and adds fresh trackers.
- Private torrents: no public trackers, no DHT, no LSD.
- Connection encryption (helps when the ISP throttles torrents) and an option to identify as qBittorrent for trackers that allow only known clients.

## Tech stack

- **Go**, built with `CGO_ENABLED=0`.
- [anacrolix/torrent](https://github.com/anacrolix/torrent) and [anacrolix/dht](https://github.com/anacrolix/dht) - the BitTorrent engine and DHT.
- **WebView2** ([go-webview2](https://github.com/jchv/go-webview2)) - the window; the UI is HTML/JS served by the app.
- [fyne.io/systray](https://github.com/fyne-io/systray) - the tray icon.
- [speedtest-go](https://github.com/showwin/speedtest-go) - the speed test.

## Requirements

- Windows 10 or 11, x64.
- Microsoft Edge WebView2 Runtime (built into Windows 11, usually present on Windows 10).

## Getting started

Download `TarBitTorrent.exe` from [Releases](https://github.com/Trashfallen/TarBitTorrent/releases/latest) and run it. Settings, torrents and the log are kept in `%APPDATA%\TarBitTorrent`.

## Building

Requires Go (version in `go.mod`).

```
build.cmd        # dist\TarBitTorrent.exe
go test ./...
```
