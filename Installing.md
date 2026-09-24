# Installing

Downloads are on the [releases page](https://github.com/ahmmedrejowan/tessera/releases/latest).

| Your computer | Take |
|---|---|
| macOS, Apple Silicon (M1 and newer) | the `arm64` `.dmg` |
| macOS, Intel | the `x64` `.dmg` |
| Windows 10 and 11 | the `.exe` |
| Linux, anywhere | the `.AppImage` |
| Debian and Ubuntu | the `.deb` |

Each release also lists a `SHA256SUMS` file, so you can check a download is the one that was built.

## The first time you open it

Tessera is free software, and the builds are not signed with a paid certificate. Apple charges
99 dollars a year for that, and Windows certificates cost more; neither is going to happen for a
free program. So each system asks once, and only once.

### macOS

Double-clicking will say **"Tessera is damaged and can't be opened"**. It is not damaged; macOS
says that about anything it cannot check with Apple.

1. Drag Tessera into Applications.
2. **Right-click** (or Control-click) Tessera in Applications.
3. Choose **Open**.
4. In the box that appears, choose **Open** again.

After that it opens normally, for good.

If you would rather do it in the terminal: `xattr -dr com.apple.quarantine /Applications/Tessera.app`.

### Windows

SmartScreen says **"Windows protected your PC"**.

1. Choose **More info**.
2. Choose **Run anyway**.

### Linux

The AppImage needs to be made executable: `chmod +x Tessera-*.AppImage`, then run it. The .deb
installs with `sudo dpkg -i tessera_*.deb` or your usual package tool.

## Updating

Tessera checks for a newer version and tells you; it never installs anything by itself. Help, then
About, has the check and the link. Your library is untouched by an update.

## Uninstalling

Delete the app. Your library is your own folder and stays exactly where it is; Tessera's own data
(the index, previews, settings) lives in the usual place for your system and can be deleted too.

- macOS: `~/Library/Application Support/Tessera`
- Windows: `%APPDATA%\Tessera`
- Linux: `~/.config/Tessera`
