## Setup `yt-download.ps1`

Just edit the `yt-download.ps1` file with your favorite code editor or notepad.

You can safely change those variables values:

- `DownloadFolderName` is the folder name for the downloaded files. This folder will be created if needed in your default downloads folder.
- `UI_Path` is the path to `YDL-UI.exe` if you want to use it.
- `myCookies` is the path to a saved `cookies.txt`. It can be required if you need to download from instragram, 𝕏 or any video requiring an account to be logged in. Check [how to export cookies](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/Export-cookies-to-use-in-yt‐dlp).

## How to run the script with parameters

- Open your file explorer and go to the `yt-download.ps1` file location.
- Right-click on a empty space next to the `yt-download.ps1` file to open the context menu and click on `open in terminal`

<img width="400" height="328" alt="image" src="https://github.com/user-attachments/assets/2ab81060-8fb0-49eb-9951-37110b9a126f" />

Run this command where `<parameter>` is described below.
```pwsh
& '.\yt-download.ps1' <parameter>
```

## Command line parameters

- `-help`
  - Open help and display default paths in the console
- `-man`
  - Open this repo
- `-install`
  - Register the custom protocol `ytdl://` in the registry that will run this script with the parameter -url when called.
- `-uninstall`
  - Unregister the custom protocol `ytdl://` from the registry.
- `-url`
  - (run `-help` for detail)

## Setup userscript

There is nothing to setup unless you want it to handle additional websites. Currently, it handles:
- youtube
- 𝕏
- instagram
- reddit
- twitch
- rutube
- canalplus

If you need to add more, open Tampermonkey dashboard and edit `yt-dlp`. At the top, add a line among the existing ones like:
```js
// @match        *://*website-to-add.com/*
```

## How to download from your browser

### Youtube and Youtube Music

On those sites, when you watch a video or listen a music piece, there will be a new button added at the top.

<img alt="image" src="https://github.com/user-attachments/assets/905a403c-ecbc-4521-bafb-ea58c22710b7" />

Clicking this button will open the powershell script and auto download the video or music with `yt-dlp`.

### Other sites or other formats

On the other sites, there is no button but a menu when you click on the tampermonekey icon in your browser toolbar. If the icon doesn’t display, you need to pin it from the extensions list.

<img alt="image" src="https://github.com/user-attachments/assets/bed1fa17-9624-4fe1-9321-4745063a38ce" />

Click on any menu entry to download the desired format. While the menu is open, you can also press the key corresponding to the underlined letters.

The `List formats` will display in the terminal all information about the available streams yt-dlp detect. It is useful to debug or edit the command line with custom parameters.