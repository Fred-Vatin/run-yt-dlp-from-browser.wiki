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

If an application can be installed using the Winget command line, this UI can be helpful.

While you are at in the **Microsoft Store**, install **[UniGetUI](https://apps.microsoft.com/detail/XPFFTQ032PTPHF)**. This a helpful tool to search/install/update Windows/Python/Powershell/Rust/NodeJS applications and packages.

---

## Install **Powershell 7**

#### Using **UniGetUI**

![image](https://github.com/user-attachments/assets/ad8d1f88-9556-4ad2-9b98-13376bf33563)

Install the **winget** version as administrator
![image](https://github.com/user-attachments/assets/f8ffb2c8-142f-4def-8e8e-14d038aaf12e)

#### Using Winget

Open a terminal as admin and use this command `winget install -e --id Microsoft.PowerShell --scope machine`

`--scope machine` tells winget to install Powershell for all users.

### Setup **Terminal** to use **Powershell 7**

After you install Pwsh 7, reboot if you’re asked to. Then open **Window Terminal**. You need to add a profile for Pwsh.

Open the settings.

![image](https://github.com/user-attachments/assets/f2b06621-698d-4262-bd9c-1d9e2577578e)

First, set up the default profile appearance using _FiraCode Nerd Font_.
![image](https://github.com/user-attachments/assets/04dc948c-42af-436c-8a29-c11618adb26a)
![image](https://github.com/user-attachments/assets/d1b366fb-acc2-4f5a-bf15-1a09b0d27d83)

This can be useful but if you find it is too intrusive, change it to `Close only when process exists successfully`
![image](https://github.com/user-attachments/assets/17a33c95-b4e4-40e0-905b-eccb4645655f)

Add a new profile
![image](https://github.com/user-attachments/assets/c7698a22-332c-4237-a537-7356f7556bab)

Set it up like this
![image](https://github.com/user-attachments/assets/dbfe02c3-7c4b-41a0-b890-4b97f13fc621)

Name         : Powershell 7
Command line : pwsh
Icon         : ms-appx:///ProfileIcons/pwsh.png

Duplicate this profile and name it: `Powershell 7 [admin]`. Check the `Run this profile as administrator`.

(optional) Set it as the default at startup
![image](https://github.com/user-attachments/assets/83da8062-3150-480c-a626-150bced09ddf)


---

## Install `yt-dlp` and its dependencies on your OS globally

