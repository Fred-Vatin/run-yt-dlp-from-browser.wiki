If you need to ask something, open a [discussion](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/discussions).

If you need to report a bug, open an [issue](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/issues)

Unless you are sure there is bug, open a discussion first.

## Firefox Freeze when launching ytdl protocol

If you click the button or run any command from the userscript, Firefox freezes.

### Step to reproduce the issue
- Open any site
- Paste `ytdl:?type=auto&url=https://www.youtube.com/watch?v=2m8n3VRO0o8` in your url bar and press `ENTER`

If firefox freezes, you must kill the `firefox.exe` process.

### Solution

Reopen Firefox and press `CTRL+SHIFT+DEL`. Set the action like:

<img width="450" alt="image" src="https://github.com/user-attachments/assets/d987af0c-990e-415d-a491-94d41d9b8f98" />

Restart Firefox and test again the steps to reproduce the issue above.

If the issue persists, the problem might be caused by some Windows 11 components. To test it, press `Win+i`. If your settings hangs and is stuck with this:
<img width="500" image" src="https://github.com/user-attachments/assets/b5151367-416a-4c50-a7de-5cc19b5e4ec7" />

Reboot the PC and press `Win+i` again to see if it is fixed. In this case, Firefox should open protocols and other external applications now. If Windows 11 still has problem to display some settings sections (home, system, etc.), read this [article](https://www.kapilarya.com/fix-windows-11-settings-app-crashes-or-hangs). Always run powershell commands mentioned in the article in an admin console/terminal. Try to restart `explorer.exe` before any other solutions.

