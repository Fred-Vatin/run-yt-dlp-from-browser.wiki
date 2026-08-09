## 🛠️ Configuration: `config.ps1`

Next to your `yt-download.ps1`, create a new file named `config.ps1`. Open it in your preferred code editor (e.g., VS Code, Notepad++) and paste this template:

```pwsh
<#*==========================================================================
* ℹ   User Configuration File (config.ps1)
  Place this file in the same directory as "yt-download.ps1".
  And rename it "config.ps1"
  Documentation: https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/How-to-setup-and-use%E2%80%AF%3F
===========================================================================#>

# Force the script to run in verbose mode.
# Useful for debug before opening an issue.
New-Variable -Name Verbose -Value $false -Option Constant

# ---------------------------------------------------------------------------
# 1. PATHS & DIRECTORIES
# ---------------------------------------------------------------------------

# Subfolder name created inside the default OS Downloads directory
New-Variable -Name DownloadFolderName -Value "yt-dlp" -Option Constant

# Custom parent download directory (uncomment to override OS default)
# Note: Files will be saved in "$DownloadsPath/$DownloadFolderName"
# New-Variable -Name DownloadsPath -Value "E:\Parent\for\Downloads" -Option Constant

# ---------------------------------------------------------------------------
# 2. MEDIA SETTINGS & QUALITY
# ---------------------------------------------------------------------------

# Default video format/quality (optimized for social media uploads like X/Twitter)
New-Variable -Name VideoQuality -Value "bestvideo*[vcodec^=avc1]+bestaudio[acodec^=mp4a]/bestvideo*+bestaudio/best"

# Default video container extension
New-Variable -Name VideoContainer -Value "mp4" -Option Constant

# URLs that should automatically trigger audio-only downloads
New-Variable -Name AutoAudio -Value @("https://music.youtube.com/watch?v=") -Option Constant

# ---------------------------------------------------------------------------
# 3. FILE NAMING TEMPLATES
# ---------------------------------------------------------------------------

# Naming template including the channel/uploader name
New-Variable -Name TemplateNameChannel -Value "%(uploader|)s%(uploader& - )s%(title).70s.%(ext)s" -Option Constant

# Naming template using only the video title
New-Variable -Name TemplateNameTitle -Value "%(title).70s.%(ext)s" -Option Constant

# Set to $true to use templateNameTitle, or $false to use templateNameChannel
New-Variable -Name UseTitle -Value $true -Option Constant

# ---------------------------------------------------------------------------
# 4. AUTHENTICATION (COOKIES)
# ---------------------------------------------------------------------------

# Enable browser cookies extraction (highly recommended to avoid blocks)
New-Variable -Name UseBrowserCookies -Value $true -Option Constant

# Browser and optional profile name for cookie extraction (e.g., "firefox", "chrome", "edge")
New-Variable -Name BrowserCookies -Value "firefox:xyz.Youtube" -Option Constant

# Path to a dedicated cookies.txt file (not recommended for security reasons) (not a constant)
New-Variable -Name myCookies -Value "D:/pathTo/cookies.txt"

# ---------------------------------------------------------------------------
# 5. EXTERNAL TOOLS
# ---------------------------------------------------------------------------

# Path to the YDL-UI graphical interface executable
New-Variable -Name UI_Path -Value "D:/Path/To/YDL-UI_Portable/YDL-UI.exe" -Option Constant

# JavaScript runtime used by recent yt-dlp versions to improve download speed
# Comment this line to let yt-dlp auto-detect or use the slower fallback.
# See: https://github.com/yt-dlp/yt-dlp/wiki/ejs
New-Variable -Name JsRuntime -Value "bun" -Option Constant

# ---------------------------------------------------------------------------
# 6. USER EXPERIENCE & INTERFACE
# ---------------------------------------------------------------------------

# Automatically open file explorer and select the file once downloaded
New-Variable -Name SelectDownloadedFile -Value $true -Option Constant

# Enable colored console output (set to $false if characters render poorly)
New-Variable -Name UseColorfulOutput -Value $true -Option Constant

# Play an audio alert upon download success or failure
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