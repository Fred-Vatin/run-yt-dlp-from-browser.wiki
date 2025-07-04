## (Optional but recommended) Install a Nerd Font

[Nerd Fonts](https://www.nerdfonts.com/#features) patches developer targeted fonts with a high number of glyphs (icons). Specifically to add a high number of extra glyphs from popular ‘iconic fonts’ such as [Font Awesome](https://github.com/FortAwesome/Font-Awesome), [Devicons](http://vorillaz.github.io/devicons/), [Octicons](https://github.com/github/octicons), and others.

I suggest you to install **[FiraCode Nerd Font](https://www.nerdfonts.com/font-downloads)** because this font is well known and has features like ligatures and provides all letters for all languages. **Don’t download** the `FiraMono` flavor.
![image](https://github.com/user-attachments/assets/61461919-2eaf-4c2f-82a2-29a589ce2199)

## Using Windows Terminal

### Install
**Windows Terminal** is already installed on Windows 11.

On Windows 10, you need to install it. Just open the **Microsoft Store** and look for **Windows Terminal** or click this [this link](https://apps.microsoft.com/detail/9N0DX20HK701) and open it in the store.

## (Optional but recommended) Install **UniGetUI**

If an application can be installed using the Winget command line, this UI can be helpful.

While you are at in the **Microsoft Store**, install **[UniGetUI](https://apps.microsoft.com/detail/XPFFTQ032PTPHF)**. This a helpful tool to search/install/update Windows/Python/Powershell/Rust/NodeJS applications and packages. We will use it to install `yt-dlp` and its dependencies.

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

Open the settings
![image](https://github.com/user-attachments/assets/f2b06621-698d-4262-bd9c-1d9e2577578e)

Add a new profile
![image](https://github.com/user-attachments/assets/c7698a22-332c-4237-a537-7356f7556bab)

Set it up like this


## Install `yt-dlp` and its dependencies on your OS globally

