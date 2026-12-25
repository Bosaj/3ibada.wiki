# Installation

3ibada is a single portable native executable (`3ibada.exe`) with no installer. Nothing is written to the Windows registry unless you enable **Start with Windows**, and no shortcut is made unless you ask for one.

## Install

1. Build `native\target\release\3ibada.exe` ([Building from source](Building-from-Source)) or download the release executable.
2. Place `3ibada.exe` in a folder you will keep (for example `Documents` or `C:\Tools\3ibada\`), not in `Downloads`.
3. Run it. On first launch (`settings.json` absent), the Studio opens automatically and the eight-pointed star icon appears in the system tray.
4. On the **Today** page, a bar asks **Add 3ibada to the Start menu and desktop?** Click **Add** to create both shortcuts, or **Not now**. It is asked once; the same choices are in **Settings → Startup → Start menu shortcut / Desktop shortcut**.
5. Open the **Place** tab and choose your city and your school for Asr. All 190 Moroccan cities use the official Ministry of Habous timetable.
6. Optional: turn on **Settings → Startup → Start with Windows**.

If you move `3ibada.exe` later, run it once from its new folder: it points its shortcuts and its **Start with Windows** entry at the new place when the old file is gone.

## "Windows protected your PC" and other warnings

When you run `3ibada.exe` from the internet, Windows may show a blue **Windows protected your PC** box (Microsoft Defender SmartScreen), or the browser may say the file "isn't commonly downloaded". This is not a virus alert. It means:

- the file is **not signed** with a code-signing certificate, and
- not many people have downloaded this exact file yet, so SmartScreen has no reputation for it.

Every new release is a new file, so the warning comes back after each update until the file is signed.

### Get past it safely

1. Download only from the [download page](https://bosaj.github.io/3ibada/) or the GitHub **Releases** page.
2. Optional: compare the file's fingerprint with the one in the release notes:
   ```powershell
   Get-FileHash .\3ibada.exe -Algorithm SHA256
   ```
3. In the blue box click **More info**, then **Run anyway**. In Edge, open the downloads list, then **⋯ → Keep → Show more → Keep anyway**.
4. Or: right-click the file → **Properties** → tick **Unblock** → **OK**. Windows then stops asking for this file.

### The MSIX package

The `.msix` on the Releases page is signed with a **test** certificate. Windows refuses it until you trust `3ibada-test.cer`, which needs an administrator PowerShell (see [Microsoft Store](Microsoft-Store), step 5). That is fine for testing but too much for most people; use the `.exe` instead.

### How the warning goes away for good

| Option | Cost | Result | Status for 3ibada |
|---|---|---|---|
| **Microsoft Store** | Free for individual developers since September 2025 | The Store signs the package. People install from the Store with one click and get updates automatically. No warning at all | Recommended. Everything is ready in `packaging/msix`; the owner needs a Partner Center account. See [Microsoft Store](Microsoft-Store) |
| **SignPath Foundation** | Free for open-source projects | A real certificate (publisher shown as "SignPath Foundation"). SmartScreen still needs some downloads to build reputation, but the "unknown publisher" warning goes | In progress. The repository is now MIT-licensed and the release exe is built and signed by GitHub Actions (`.github/workflows/build.yml`); the SignPath Foundation application is the remaining step. See `CODE_SIGNING.md` |
| **Azure Artifact Signing** (Trusted Signing) | About US$10 a month | Microsoft-issued certificate with fast reputation | Individual developers must live in the United States or Canada, so not available from Morocco today |
| **Bought certificate** (OV/EV) | US$200 to 500 a year | Signed file. Since 2024 even EV certificates no longer skip SmartScreen at once; reputation still builds with downloads | Not planned |

## Uninstall

1. Right-click the tray icon (or taskbar pill) and choose **Quit**.
2. If you enabled **Start with Windows**, turn it off first in Settings so the `3ibada` entry under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` is deleted.
3. If you enabled the Lock Screen card, click **Settings → Lock screen → Restore original** first to restore your original wallpaper.
4. Turn off **Start menu shortcut** and **Desktop shortcut** in Settings, or delete `3ibada.lnk` from the desktop and from `%APPDATA%\Microsoft\Windows\Start Menu\Programs`.
5. Delete `3ibada.exe` and remove `%LOCALAPPDATA%\3ibada`.

## Command-line flags

| Flag | Effect |
|---|---|
| `--background` | Start in the tray and widgets without opening the Studio (ignored on first run when `settings.json` does not exist yet). Autostart uses this flag. |
| `--tab=today\|month\|qibla\|place\|settings` | Open the Studio directly on the specified tab. |
| `--flyout` | Open the taskbar flyout on startup. |

Launching a second instance checks the `Local\3ibada.single` mutex, posts `WM_SHOW_STUDIO` to the running instance's hidden `Ibada.Core` window, and exits immediately.

## Files created by 3ibada

| Path | Content |
|---|---|
| `%LOCALAPPDATA%\3ibada\settings.json` | User settings (`settings.rs`) |
| `%LOCALAPPDATA%\3ibada\cache\` | Cached Habous raw `.js` files and parsed per-city monthly `.json` files |
| `%LOCALAPPDATA%\3ibada\lock\original.jpg` or `original.png` | Untouched backup of your original Windows lock-screen wallpaper |
| `%LOCALAPPDATA%\3ibada\lock\live.png` | Composited lock-screen wallpaper currently applied to Windows |
| `%LOCALAPPDATA%\3ibada\lock\last.txt` | Status string from the most recent lock-screen update (`OK`, `RESTORED`, or `ERR ...`) |
| `%USERPROFILE%\Documents\3ibada-<city>-<yyyy>-<mm>.csv` | Created only when you click **Export CSV** on the **Month** tab |
