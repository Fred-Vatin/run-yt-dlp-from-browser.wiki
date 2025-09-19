## Install command handler script

- Download [yt-download.zip](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/releases/latest).
- Unzip
- Move `yt-download.ps1` in a location where it will stay forever. Any folder in your documents or OneDrive.
- Right-click on an empty space next to the `yt-download.ps1` file to open the context menu and click on `open in terminal`

<img width="400" height="328" alt="image" src="https://github.com/user-attachments/assets/2ab81060-8fb0-49eb-9951-37110b9a126f" />

> [!NOTE]
> Your default terminal profile at startup must be set to `Powsershell 7` for the previous and next command to work. Check this [section](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/Prerequisites#setup-terminal-to-use-powershell-7) if you’re not sure.

Run this command:
```pwsh
& '.\yt-download.ps1'
```

It will display the help. Read it to check if default paths need to be edited.

If it is ok, run:

```pwsh
& '.\yt-download.ps1' -install
```

---

## Install userscript

To install the userscript in [Tampermonkey](https://www.tampermonkey.net/), click below:

[![Install Userscript](https://img.shields.io/badge/Install_Userscript-yt--dlp-blue?style=for-the-badge)](https://raw.githubusercontent.com/Fred-Vatin/run-yt-dlp-from-browser/main/user%20script/ytdl.user.js)

1. _Ensure the [Tampermonkey](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/Prerequisites#install-tampermonkey-on-your-browser) extension is installed in your browser._
2. _Click the link above._
3. _Tampermonkey will automatically detect the script and prompt you to install it. Click "Install" in the Tampermonkey window._

---

[NEXT](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/How-to-setup-and-use%E2%80%AF%3F)