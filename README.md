# xXx Studio

**English** | [한국어](README.ko.md)

A Windows toolkit that installs everything from screen capture to image editing, viewing, sticker making and background removal in one go.

## Download

**[Download xXxStudio-Setup-x64.exe](https://github.com/kaljake70/xxx-studio-pro/releases/latest/download/xXxStudio-Setup-x64.exe)**

This link always points to the latest version. Older versions and version-numbered files are on the [Releases](https://github.com/kaljake70/xxx-studio-pro/releases) page.

Product page: <https://kaljake70.github.io/xxx-studio-pro/>

## Included apps

You can choose which apps to install.

| App | What it does |
|---|---|
| **xXx Studio** | The main editor for creating and editing drawings and documents. The editor needs an internet connection to open. |
| **xXx Capture** | Screen capture, annotation, text recognition (OCR), screen recording and GIF, color tools, a screen ruler and a magnifier. |
| **xXx Viewer** | A fast image viewer for flipping through pictures. |
| **xXx Sticker** | An editor for making animated stickers. |
| **xXx Background Remover** | Removes the background from images. Processing happens entirely on your PC. |
| **xXx Quick Editor** | Quickly annotate images and add mosaic. |
| **PromptDeck** | Keeps your prompts and notes and lets you paste them with a shortcut. Installed only when selected under "Custom installation". |

## System requirements

- Windows 10 or Windows 11, 64-bit (x64)
- About 1.2 GB of disk space (with all apps)
- No separate .NET runtime is needed. It is included in the installer.
- If the Microsoft Edge WebView2 Runtime is missing, it is installed during setup. Its installer is included.

## How to install

1. Download `xXxStudio-Setup-x64.exe` from the link above.
2. Run the file. If Windows shows "Windows protected your PC", click **More info → Run anyway** (see below).
3. Choose a language and the apps to install, then click "Install". No administrator rights are needed. The apps are installed for the current user only.

### About the SmartScreen warning

The installer is not code-signed, so Windows SmartScreen may warn about an "unknown publisher". Click **More info**, then **Run anyway** to continue. You can check that the downloaded file matches the original with the SHA-256 value below.

## File verification (SHA-256)

| Version | File | Size | SHA-256 |
|---|---|---|---|
| 1.1.36 | `xXxStudio-Setup-x64.exe` (= `xXxStudio-Setup-1.1.36-x64.exe`) | 336,855,686 bytes | `8F41572CF7003D7AE91FB2331C0978B900F73CACAE07A287128AFB3C24565B77` |

Check it in PowerShell with:

```powershell
Get-FileHash .\xXxStudio-Setup-x64.exe -Algorithm SHA256
```

## How to uninstall

- Open **Settings → Apps → Installed apps**, find "xXx Studio" and click **Uninstall**.
- Or run the uninstall entry in the xXx Studio folder of the Start menu.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Open source licenses

The open source components included in this program and their licenses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). After installation, the full license texts are in the `licenses` folder of each app.

This repository is for distributing the installer only. It does not contain the app source code.
