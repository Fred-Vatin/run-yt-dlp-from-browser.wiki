## (Optional but recommended) Install a Nerd Font

[Nerd Fonts](https://www.nerdfonts.com/#features) patches developer targeted fonts with a high number of glyphs (icons). Specifically to add a high number of extra glyphs from popular ‘iconic fonts’ such as [Font Awesome](https://github.com/FortAwesome/Font-Awesome), [Devicons](http://vorillaz.github.io/devicons/), [Octicons](https://github.com/github/octicons), and others.

It will provide a better experience if you use it in your terminal or code editor, allowing you to use lots of icons and glyphs.

I suggest you to install **[FiraCode Nerd Font](https://www.nerdfonts.com/font-downloads)** because this font is well known and has features like ligatures and provides all letters for all languages. **Don’t download** the `FiraMono` flavor.

![image](https://github.com/user-attachments/assets/61461919-2eaf-4c2f-82a2-29a589ce2199)

---

## Using Windows Terminal

### Install

**Windows Terminal** is already installed on Windows 11.

On Windows 10, you need to install it. Just open the **Microsoft Store** and look for **Windows Terminal** or click this [this link](https://apps.microsoft.com/detail/9N0DX20HK701) and open it in the store.

---

## (Optional but recommended) Install **UniGetUI**

If an application can be installed using the Winget command line, this UI can be helpful to search/install/update Windows/Python/Powershell/Rust/NodeJS applications and packages.

So while you are in the **Microsoft Store**, install **[UniGetUI](https://apps.microsoft.com/detail/XPFFTQ032PTPHF)**.

---

## Install **Powershell 7**

Use one of these install methods.

#### Method 1: **UniGetUI**

Search for `Microsoft.PowerShell`.

![image](https://github.com/user-attachments/assets/57f56fa9-3359-4dbb-89bf-a11316887429)

Install the **winget** version. Be sure to select the one whose ID is `Microsoft.Powershell` and version > 7.

#### Method 2: Winget

Open a terminal **as administrator** and use this command 
```pwsh
winget install --id "Microsoft.PowerShell" --exact --scope machine --source winget --accept-source-agreements --disable-interactivity --silent
```

`--scope machine` tells winget to install Powershell for all users.

---

## Setup **Terminal** to use **Powershell 7**

After you installed Pwsh 7, reboot if you’re asked to. Then open **Windows Terminal**. You need to add a profile for Pwsh if it doesn’t exist yet.

Open the settings.

![image](https://github.com/user-attachments/assets/f2b06621-698d-4262-bd9c-1d9e2577578e)

First, set up the default profile appearance using _FiraCode Nerd Font_.
![image](https://github.com/user-attachments/assets/14644773-3ede-4d16-91ff-6087f8ee118c)
![image](https://github.com/user-attachments/assets/d1b366fb-acc2-4f5a-bf15-1a09b0d27d83)

Check if a `PowerShell 7` profile already exists. If not, add a new profile

![image](https://github.com/user-attachments/assets/c7698a22-332c-4237-a537-7356f7556bab)

Set it up like this

![image](https://github.com/user-attachments/assets/414baf1c-3069-41bd-97ed-a7f1ae2146aa)

- Name: `Powershell 7` (or `pwsh` if you prefer)
- Command line: `"C:\Program Files\PowerShell\7\pwsh.exe"`
- Icon: `ms-appx:///ProfileIcons/pwsh.png`

Duplicate this profile and name it: `Powershell 7 [admin]`. Check the `Run this profile as administrator`.

(optional) Set it as the default at startup
<img alt="image" src="https://github.com/user-attachments/assets/bf060f77-79b6-49e7-8c54-796416f20006" />


Windows Terminal should have added some other profiles. Select the one named `Command prompt` or `CMD`. Set it up like this:
![image](https://github.com/user-attachments/assets/ab55131a-861e-4c46-906d-a7217e324c87)

---

## Allow Powershell scripts to run

Open your terminal. It should open a tab with your pwsh profile by default. If not, open a new tab with the pwsh profile.
![image](https://github.com/user-attachments/assets/a728a2bc-2054-4f18-a4e4-1445a8eb9e89)

Run the command:
```pwsh
Get-ExecutionPolicy -Scope LocalMachine
```

If the output is not `RemoteSigned` then run this command:

```pwsh
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine
```

If later, you still have problem to run `.ps1` script, re-run those commands changing the scope for `-Scope CurrentUser`.

---

## Install `yt-dlp` and its dependencies on your OS globally

Use one of these methods.

#### Method 1: **UniGetUI**

First, you also need to install `ffmpeg` using the package ID `yt-dlp.FFmpeg`. FFmpeg is required by `yt-dlp` to handle **audio and video post-processing**, such as merging separate audio/video streams, converting formats, or embedding metadata. It acts as a powerful backend for these essential tasks after the initial download. Be sure to install the winget version:

<img alt="image" src="https://github.com/user-attachments/assets/953b7eae-fdef-4124-8aaf-a835f1349830" />

Then install `yt-dlp` whose package ID is `yt-dlp.yt-dlp`.

![image](https://github.com/user-attachments/assets/221156fb-5b10-410e-a3aa-e15d7a506517)

#### Method 2: **Winget**

Run those commands successively in your terminal (**DO NOT RUN IT as administrator**), using pwsh profile.
```pwsh
winget.exe install --id "yt-dlp.FFmpeg" --exact --source winget --accept-source-agreements --disable-interactivity --silent  --accept-package-agreements --force
```

```pwsh
winget.exe install --id "yt-dlp.yt-dlp" --exact --source winget --accept-source-agreements --disable-interactivity --silent  --accept-package-agreements --force  
```

---

### Check `yt-dlp` installation

Before anything, sign out from Windows and sign in to be sure to reload all system variables.

If your terminal was opened, open a new tab with your pwsh profile and run those commands successively:

```pwsh
yt-dlp --update
```

It should output something like
```
Latest version: stable@2025.09.05 from yt-dlp/yt-dlp
yt-dlp is up to date (stable@2025.09.05 from yt-dlp/yt-dlp)
```
or update to the last version.

Then run
```pwsh
ffmpeg -version
```

If those commands returns an error like `yt-dlp` or `ffmpeg` is not known as a command, then open your file explorer paste `%LocalAppData%\Microsoft\WinGet\Packages` in the address bar and press Enter. You should check the folder names.

<img width="848" height="233" alt="image" src="https://github.com/user-attachments/assets/37c83c6d-9182-4da9-94be-b62f9c67ea60" />

If there is no folder begining with `yt-dlp.FFmpeg` and `yt-dlp.yt-dlp`, then install failed. Try to install again using winget method above and check if there are errors returned in the terminal during install.

If the folders exist and contain the expected `.exe` files, then the problem is there were not added to the user path. See below.

#### Check path

Download **[Rapid Environment Editor](https://www.rapidee.com/en/download)** _zip_ or _setup.exe_. Right click the package and be sure to **unblock** if necessary.

![image](https://github.com/user-attachments/assets/0aeb4dec-7332-41f5-b402-24b4ae82d399)

Install and run as administrator. Unfold user path and check if path to `yt-dlp` and `ffmpeg` exist.

<img alt="image" src="https://github.com/user-attachments/assets/5ce31ab2-91a4-49d5-b665-66f77906cb3b" />

If not, add them. Right click on path and select `add value`. After you checked those paths exist in your file explorer and contain the `.exe`, add them one by one:

```
%localappdata%\Microsoft\WinGet\Packages\yt-dlp.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe\ffmpeg-N-120858-gae448e00af-win64-gpl\bin
```

```
%localappdata%\Microsoft\WinGet\Packages\yt-dlp.yt-dlp_Microsoft.Winget.Source_8wekyb3d8bbwe
```

Don’t forget to save:

![image](https://github.com/user-attachments/assets/489af302-cc6a-4ed0-a371-2f1daf2cecb5)

Sign out/sign in again in Windows and [check again](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/Prerequisites#check-yt-dlp-installation) if it works.

---

## (optional) install YDL-UI

YDL-UI provides a simplified way to download videos using "yt-dl", without the hassle of using the command-line. This is achieved by dynamically generating youtube-dl argument queries that can be run with a click of a button. YDL-UI is packaged with a release of yt-dl and ffmpeg.

Download [YDL-UI](https://github.com/Maxstupo/ydl-ui/releases) and put in a location where it won’t move. Then edit the `UI_Path` value in the `yt-download.ps1` script.

My scripts can use this app. Sometimes it can help to easily tweak the format you want to download. The downside is, as I write those lines, it can not use the yt-dl and ffmpeg installed globally on your system by default. It is a portable app and already provides `.exe` files in the bin folder. But they are outdated. 

![image](https://github.com/user-attachments/assets/46b20945-e3aa-496b-b293-7bb2a1fed22b)

So you can simply delete the bin folder content and open the settings to set the absolute paths to the `.exe` installed by winget.

- ffmpeg: `%localappdata%\Microsoft\WinGet\Packages\yt-dlp.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe\ffmpeg-N-120858-gae448e00af-win64-gpl\bin\ffmpeg.exe`
- yt-dlp: `%LocalAppData%\Microsoft\WinGet\Packages\yt-dlp.yt-dlp_Microsoft.Winget.Source_8wekyb3d8bbwe\yt-dlp.exe`

Update the ffmpeg path because it changes when it is updated.

---

## Install **Tampermonkey** on your browser

Just go to [https://www.tampermonkey.net](https://www.tampermonkey.net/) and install the first one clicking the button `Get from store`.

---

[NEXT](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/wiki/How-to-install%E2%80%AF%3F)