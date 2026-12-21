# ClipBoardSync

**Share text, photos, and files between Windows and your phone over Wi-Fi.** Open ClipBoardSync in your Android or iPhone browser. No cloud or accounts.

```
[ This computer ]  ⇄  [ Your phone ]
  sharing app          same Wi-Fi      browser + QR code
```

---

## Features

- **Pair in your browser** — scan the Windows QR code with your phone’s camera and open the link. Your browser remembers the pairing for that computer address.
- **Works both ways** — share your current Windows clipboard or start a Windows sharing session. To share from a phone, paste text into the browser page or choose a photo or file. Incoming clips appear in the app for you to copy or save.
- **Text, photos, and files** — what lands where:
  | Direction | Text | Photo | File / folder |
  |---|---|---|---|
  | PC → phone | appears in feed, tap **Copy** | thumbnail + Save | name, size + Save |
  | Phone → PC | appears in the desktop feed with **Copy** | thumbnail + Copy or Save | name, size + Save |
- **Fresh session with searchable history** — the Windows **This session** view starts fresh when you open the window, including from the tray. History and pins survive restarts (kept 200 items / 30 days). **Clear** on the phone browser hides that phone's view. Deleting a clip removes it everywhere, including its file.
- **Private by pairing** — new phones enter the code once, then stay paired via a server-issued token. History, uploads, and downloads all require pairing; wrong codes lock out after 5 tries. Password-manager clips marked do-not-record are never shared. Works fully offline (no internet requests at all).
- **Simple desktop app** — light and dark themes, QR code connection, a phone counter that counts phones (not the app itself).
- **One-click app** — install with `ClipBoardSync-Setup-*.exe`, or run the portable `ClipBoardSync.exe` from Releases.

---

## Quick Start (end users)

1. Download the portable `ClipBoardSync.exe` from the Releases page.
2. Double-click to launch ClipBoardSync. Clipboard capture starts off.
3. Join the **same Wi-Fi** on your computer and phone.
4. Open **Connect device → Phone browser**. Scan the QR code with your phone’s camera and open the link in your browser.
5. Use **Share current clipboard** to send the current Windows item or **Start sharing** to share new copies until you stop or close the window. On the phone page, paste text or select a photo or file to send.

---

## Developer Guide

### Prerequisites

- Windows 10/11 (native clipboard hooks are Win32-only; the server is platform-independent)
- Python 3.13+

### Setup & run

```bash
uv sync                  # or: pip install -r requirements.txt

python run_desktop.py    # the desktop app (window, tray, quick paste); `--minimized` starts in the tray
python run_gui.py        # same thing (kept so old shortcuts keep working)
python run_app.py        # headless terminal launcher (see --help for --port/--headless)
```

The desktop window adds: `Ctrl+K` search with keyboard navigation (`↑ ↓ Enter`, `P` pin, `Del` delete),
drag-and-drop or `Ctrl+V` sharing, a system tray icon, and a global `Ctrl+Shift+V`
quick-paste overlay. Closing the window stops clipboard capture. The tray can still receive items or share the current clipboard until you quit.

### Checks

```bash
pytest -q                                 # unit + integration suite
pytest tests/smoke_exe.py -q --exe=...    # needs a built headless exe (see below)
pytest tests/test_phone_web.py -v         # needs: pip install playwright && playwright install chromium
ruff check client server/auth.py server/filenames.py server/media.py server/net.py server/store.py tests/
```

### Build the standalone executable

```bash
python build_exe.py                       # GUI, fast-start folder build (dist/ClipBoardSync/)
python build_exe.py --mode onefile        # portable single exe
python build_exe.py --target headless     # console build for the smoke test
```

`dist/`, `build/` and `*.spec` are git-ignored — publish them as **GitHub Release assets**, never commit them. Wrap the folder build in an installer with Inno Setup 6 using `installer.iss`.

---

## Architecture

| Layer | Technology |
|-------|------------|
| Sync engine | FastAPI + Uvicorn, WebSocket (`/ws`), REST history (`/api/history`), upload (`/api/upload`), pairing (`/api/pair`) |
| Windows client | Native Win32 clipboard hooks (pywin32) wired into asyncio |
| Desktop GUI | WebView2 window + tray + hotkey (`gui/`), loopback admin API |
| Mobile frontend | Vanilla HTML/CSS/JS (no CDN, no frameworks), native WebSocket + Clipboard APIs |

### Project structure

```
ClipBoardSync/
├── gui/                  # Desktop shell: WebView2 window, tray, hotkey, engine
├── server/               # FastAPI app, sync hub, pairing, storage
│   ├── admin.py          # loopback-only desktop API (token-gated)
│   └── static/desktop/   # desktop window UI (HTML/CSS/JS)
│   ├── auth.py           # PIN + device tokens + brute-force throttle
│   ├── hub.py            # WebSocket fan-out, history, device list
│   ├── store.py          # SQLite history, pins, upload janitor
│   ├── media.py          # thumbnail helper
│   ├── net.py            # LAN IP, free-port probe, single instance
│   ├── filenames.py      # safe download names
│   └── static/           # Mobile dashboard (HTML/CSS/JS)
├── client/               # Clipboard monitor + WebSocket client
│   ├── clipboard_backend.py  # Win32/Fake backends, content hash
│   └── config.py         # device id + receive prefs (prefs.json)
├── assets/               # Application icon
├── run_desktop.py        # Desktop app entry point (what the exe runs)
├── run_gui.py            # Forwards to run_desktop.py
├── run_app.py            # Headless entry point (--port/--headless)
├── build_exe.py          # PyInstaller build script
├── installer.iss         # Inno Setup installer script
├── tests/                # pytest suite + built-exe smoke test
└── DESIGN.md             # Design system & UI guidelines
```

Receive preferences live in `~/.clipboardsync/prefs.json`. The desktop app uses the receive folder for explicit saves and honors private-clip preferences. The command-line client also supports automatic receiving. App data (history DB, shared files, trust store) lives in `%LOCALAPPDATA%\ClipBoardSync` on Windows.

### Linking two computers

Open **Connect a device → Another computer** on the second PC. Nearby computers on the same Wi-Fi are listed (or type the address and port), then enter the pairing code shown on the first PC under **Connect a device → Phone browser**. Shared items appear on both computers and their connected phones. The link is remembered and reconnects on its own. Remove it with **Disconnect**, or revoke it from the first PC under Settings → Paired devices.

### Design

The interface follows `DESIGN.md`: graphite and porcelain surfaces with a vermilion accent, vector icons, restrained radius, clean list of shared clips, and keyboard-first search. Use plain `Sharing` language — never bridge, engine, or backend in user-facing text. Any UI changes must respect it.

---

## Troubleshooting

- **Phone can't open the link** — same Wi-Fi on both? Allow ClipBoardSync through Windows Firewall for private networks. The app rolls to the next free port (8000–8010) if 8000 is busy — re-scan the code after a restart.
- **QR shows the wrong address** — the address follows the active network; switching Wi-Fi updates it. Laptops with VPNs/virtual adapters: prefer the 192.168.x.x address.
- **Code rejected twice** — codes are single-use and lock out after 5 wrong tries; open the Devices tab for a fresh code and wait a few minutes after a lockout.
- **Second launch does nothing** — by design: one copy runs at a time; use the open window.
- **Do I need internet?** No. Sharing runs on your Wi-Fi only and works offline.
- **Paste button missing on the phone** — one-tap paste needs HTTPS; over plain `http` tap the box and use the system Paste.
