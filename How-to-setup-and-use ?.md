## 🛠️ Configuration: `config.ps1`

Next to your `yt-download.ps1`, create a new file named `config.ps1`. Open it in your preferred code editor (e.g., VS Code, Notepad++) and paste this template:

```pwsh
<#*==========================================================================
*	ℹ		This is your user configuration (config.ps1)
  This file must be next to "yt-download.ps1"
  Check https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/How-to-setup-and-use%E2%80%AF%3F
===========================================================================#>

# This folder name must exist as a child in the user downloads directory defined by the OS
New-Variable -Name DownloadFolderName -Value "yt-dlp" -Option Constant
# If of some reason you want to use another parent download directory you can uncomment this line
# Keep in mind that files will be downloaded to "$DownloadsPath/DownloadFolderName"
# New-Variable -Name DownloadsPath -Value "D:/Download" -Option Constant
# Open the file explorer and select the downloaded file
New-Variable -Name SelectDownloadedFile -Value $true -Option Constant

New-Variable -Name UI_Path -Value "D:/Programmes/Internet/youtube-dl/YDL-UI_Portable/YDL-UI.exe" -Option Constant

New-Variable -Name UseBrowserCookies -Value $true -Option Constant # true is recommended
# Must be the name of a yt-dlp supported browser and optionnaly the name of the profile directory containing the cookies you need
New-Variable -Name browserCookies -Value "firefox:oo49eawy.Youtube" -Option Constant
New-Variable -Name myCookies -Value "D:/pathTo/cookies.txt" # it is recommended to not use such a file for security reason.

New-Variable -Name templateNameChannel -Value "%(uploader|)s%(uploader& - )s%(title).70s.%(ext)s" -Option Constant
New-Variable -Name templateNameTitle -Value "%(title).70s.%(ext)s" -Option Constant
# if useTitle is true then use $templateNameTitle else $templateNameChannel
New-Variable -Name useTitle -Value $true -Option Constant

# default quality for video (make it compatible to upload on 𝕏)
New-Variable -Name videoQuality -Value "bestvideo*[vcodec^=avc1]+bestaudio[acodec^=mp4a]/bestvideo*+bestaudio/best"
# Videos will use this container
New-Variable -Name videoContainer -Value "mp4" -Option Constant
# set URLs for which the script will detect as audio
New-Variable -Name autoAudio -Value @("https://music.youtube.com/watch?v=") -Option Constant
# set default js runtime required in the new yt-dlp versions. This will improve download speed a lot. The download can also fail without it.
# Just comment to let yt-dlp search for installed js runtime or use a fallback (slow)
# check: https://github.com/yt-dlp/yt-dlp/wiki/ejs
New-Variable -Name jsRuntime -Value "bun" -Option Constant

# If some chars display weirdly or you want to be sure to see the original yt-dlp output, set it to $false
New-Variable -Name UseColorfulOutput -Value $true -Option Constant

# Play a sound in case of Success or Error. On Linux, the same sound will be played
New-Variable -Name PlaySound -Value $true -Option Constant

```

### User Variables

You can safely modify the following variables in `config.ps1` to match your preferences:

| Variable             | Default       | Description                                                                                                                                                                                                                                   |
| :------------------- | :------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DownloadFolderName` | "yt-dlp"      | Name of the folder where files will be saved. It is automatically created in your default Downloads directory.                                                                                                                                |
| `DownloadsPath`      | Downloads Dir | You can force another Path for your downloads but the full path will be `$DownloadsPath/$DownloadFolderName`.                                                                                                                                 |
| `UI_Path`            | ""            | The absolute path to `YDL-UI.exe` (optional).                                                                                                                                                                                                 |
| `browserCookies`     | "firefox"     | The browser to extract cookies from. See [Using your cookies in yt-dlp](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/Using-your-cookies-in-yt%E2%80%90dlp).                                                                     |
| `UseBrowserCookies`  | $true         | Set to `$true` to enable cookie extraction from the browser specified above.                                                                                                                                                                  |
| `myCookies`          | ""            | _Only be used if `UseBrowserCookies` is $false_. Path to a local `cookies.txt` file. See [Exporting to cookies.txt](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/Using-your-cookies-in-yt%E2%80%90dlp#exporting-to-cookiestxt). |
| `videoQuality`       | "best"        | Default quality for video                                                                                                                                                                                                                     |
| `videoContainer`     | "mp4"         | Videos will be downloaded in this container                                                                                                                                                                                                   |
| `jsRuntime`          | None          | js runtime required in the new yt-dlp versions. Check [this](https://github.com/yt-dlp/yt-dlp#strongly-recommended) to see which value is valid.                                                                                              |
| `UseColorfulOutput`  | $true         | Fancy the `yt-dlp` output.                                                                                                                                                                                                                    |
| `PlaySound`          | $true         | Play a sound in case of _Success_ or _Error_. On Linux, the same sound will be played.                                                                                                                                                        |


---

## 🚀 Usage via Terminal

### How to run the script
1. Navigate to the folder containing `yt-download.ps1` in File Explorer.
2. Right-click an empty space and select **Open in Terminal**.
3. Execute the script using the following syntax:
```pwsh
& '.\yt-download.ps1' <parameter>
```

<img width="400" alt="Open in Terminal Context Menu" src="https://github.com/user-attachments/assets/2ab81060-8fb0-49eb-9951-37110b9a126f" />

### Command Line Parameters

*   **`-help`**: Displays help information and current default paths in the console.
*   **`-man`**: Opens this GitHub repository in your browser.
*   **`-install`**: Registers the `ytdl://` custom protocol in the Windows Registry to trigger the script via URLs.
*   **`-uninstall`**: Removes the `ytdl://` custom protocol from the registry.
*   **`-url`**: Handles specific video URLs (run `-help` for detailed syntax).

---

## 🌐 Browser Integration (Userscript)

### Setup
No configuration is required. The userscript is active on all websites but specifically targets **YouTube** and **YouTube Music** with dedicated UI elements.

### Downloading from YouTube & YouTube Music
A "Download" button is automatically injected into the top bar of the video player.

<img alt="YouTube Download Button" src="https://github.com/user-attachments/assets/905a403c-ecbc-4521-bafb-ea58c22710b7" />

1. Click the button to open the format menu.
2. Select your preferred quality/format.
3. The PowerShell script will automatically launch and handle the download via `yt-dlp`.

### Downloading from other sites
For sites without a dedicated button, use the Tampermonkey extension menu:

1. Click the **Tampermonkey icon** in your browser toolbar (ensure it is pinned).
2. Select the desired download format from the script menu.
3. **Shortcut Tip:** You can press the key corresponding to the underlined letter in the menu entry for faster access.

<img alt="Tampermonkey Menu" src="https://github.com/user-attachments/assets/bed1fa17-9624-4fe1-9321-4745063a38ce" />

> [!TIP]
> Use the **List formats** option to view all available streams detected by `yt-dlp`. This is highly useful for debugging or when you need to use specific format codes.

---

- *[TIPS: Run the script as a command from everywhere](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/TIPS:-Run-the-script-as-a-command-from-everywhere)*

---

[NEXT](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/Using-your-cookies-in-yt%E2%80%90dlp)