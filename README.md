# Ordo

A fast, featherweight keyboard launcher for Windows and Linux. Press **Ctrl+Space**, type, and
instantly launch apps, find files, do quick math, search the web, open system settings,
or run commands — all from one bar.

Built in native Rust (no Electron, no web runtime), so it stays tiny and instant:
~2–4 MB idle RAM, 0% idle CPU, a ~1.5 MB binary, and results in well under a frame.

**Latest release: 0.3.0** — full Linux desktop support (`x86_64`), right-aligned pin badges that keep app/file icons, portable config beside `ordo.exe`, and faster cold-path responsiveness.

### 🌐 Website & demo video → **[ordo-aayushsharat.vercel.app](https://ordo-aayushsharat.vercel.app)** · 📝 [Changelog](https://ordo-aayushsharat.vercel.app/changelog.html)

## Download

### Windows
**[⬇ Download Ordo for Windows (installer)](https://github.com/AayushSharat/Ordo/releases/latest/download/OrdoSetup.exe)** — per-user, no admin needed. Recommended.

- **Portable:** [Ordo-portable.zip](https://github.com/AayushSharat/Ordo/releases/latest/download/Ordo-portable.zip) — unzip and run `ordo.exe` (config stays beside the executable).

### Linux (`x86_64`, glibc 2.34+, X11 or Wayland with XWayland)
**[⬇ Download Ordo for Linux (.tar.gz)](https://github.com/AayushSharat/Ordo/releases/latest/download/Ordo-linux-x86_64.tar.gz)** — native Rust binary (~1.6 MB) + bundled plugins + `install.sh`.

```sh
tar -xzf Ordo-linux-x86_64.tar.gz
cd Ordo-0.3.0-linux-x86_64
./install.sh --autostart   # installs to ~/.local/bin/ordo (use --uninstall to remove)
```

Then bind **Ctrl+Space** to `~/.local/bin/ordo` in your desktop Keyboard settings (e.g. GNOME Settings → Keyboard → View and Customize Shortcuts → Custom Shortcuts).

- **Linux notes:** Requires X11 or XWayland (pure Wayland without XWayland is not yet supported). Fullscreen suppression covers X11/XWayland windows; native Wayland fullscreen apps do not expose fullscreen state over X11. System tray icon and in-app auto-updater are Windows-only (`ordo --quit` exits the Linux daemon).

- Or browse [all releases & files](https://github.com/AayushSharat/Ordo/releases/latest) (each release ships a combined `SHA256SUMS` to verify both Windows and Linux downloads).

### ⚠️ Windows blocks or deletes the download? (It's a false alarm)

Ordo isn't **code-signed** yet, so Windows doesn't recognize the publisher and may treat
it as suspicious. Ordo is **closed-source, has no telemetry**, and its source of updates is pinned
and SHA-256-verified — but Windows can't know that without a signature. Two things you
might see:

1. **SmartScreen** — *"Windows protected your PC."* Click **More info → Run anyway**.
2. **Defender removes the file** (*"Threat found"*, file deleted/quarantined). This is a
   **false positive**. To keep it:
   - Open **Windows Security → Virus & threat protection → Protection history**.
   - Find the Ordo item → **Actions → Allow / Restore**.
   - Or before downloading, add the Ordo install folder to **exclusions**
     (`%LOCALAPPDATA%\Programs\Ordo`).

Code signing (which removes both warnings for good) is on the roadmap.

## Features

- **App launch** — fuzzy-search installed apps (Windows Start Menu / Store apps; Linux `.desktop` apps launched in isolated systemd user scopes).
- **File search** — instant, Everything-style filename search. Indexes Desktop, Documents,
  Downloads, Pictures, Videos & Music by default with live filesystem watchers; add any folder by typing **`add folder`**.
- **Calculator** — type `2+2*8`, `sqrt(144)`, `0xff+1`; Enter copies the result.
- **Web search** — `g rust` → Google, plus `yt` / `w` / `gh`; or just type a URL.
- **System Settings** — `bluetooth`, `display`, `wifi`, `startup apps`, … open the right settings panel on Windows, GNOME, and KDE.
- **Commands** — `sleep`, `lock`, `shutdown`, `restart`, `kill <app>`, `em <emoji>` (out-of-process plugins).
- **Fullscreen-aware** — type `fullscreen` to toggle whether Ordo stays hidden over games and presentations.
- **Pinned favorites** — highlight any result and press **Ctrl+P** (or type `pin <name>` / `unpin <name>`) to keep it at the top with its icon preserved and a pin badge on the right.
- **Most-used** — an empty summon shows your pinned items followed by the apps and folders you use most.
- **Light / dark** — follows your system theme, live.

## Usage

Summon with **Ctrl+Space**. Change it any time — type `shortcut` (or on Windows, right-click
the tray icon → **Change shortcut…**), then press your new combo. Type to search; ↑/↓ to select;
Enter to run; Esc to dismiss. On Windows, Ordo lives in the tray (right-click for options and Quit);
on Linux, Ordo runs as a background daemon (`ordo --quit` to exit).

**Searching files in other folders?** Type **`add folder`** and pick one (or `add folder
D:\Path` / `add folder ~/Projects` to add it directly). Ordo indexes it instantly and remembers it — no config editing.

## Feedback

Found a bug or have an idea? Please open an issue — it genuinely shapes what gets built next:

- 🐛 **[Report a bug](https://github.com/AayushSharat/Ordo/issues/new?template=bug_report.yml)**
- 💡 **[Request a feature / share feedback](https://github.com/AayushSharat/Ordo/issues/new?template=feature_request.yml)**
- Or browse [existing issues](https://github.com/AayushSharat/Ordo/issues).

## Changelog

See **[CHANGELOG.md](CHANGELOG.md)** (or the [web version](https://ordo-aayushsharat.vercel.app/changelog.html))
for what's new in each release. On Windows, in-app updates appear as an **"Update Ordo"** row when you
summon it — press Enter to install.

## Privacy

Ordo has **no telemetry**. It touches the network only to (a) check for updates and
(b) open URLs you explicitly choose. Nothing about what you search or launch ever leaves
your machine.

## License

Ordo is free to use under the included freeware license. © 2026 Aayush Sharat. All rights reserved.
See [LICENSE.txt](LICENSE.txt) for the complete terms.
