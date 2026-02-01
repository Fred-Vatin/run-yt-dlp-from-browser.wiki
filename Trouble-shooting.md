If you need to ask something, open a [discussion](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/discussions).

If you need to report a bug, open an [issue](https://github.com/Fred-Vatin/run-yt-dlp-from-browser/issues)

Unless you are sure there is bug, open a discussion first.

## Firefox Freeze when launching ytdl protocol

If you click the button or run any command from the userscript, Firefox freezes.

### Step to reproduce the issue
- Open any site
- Paste `ytdl:?type=auto&url=https://www.youtube.com/watch?v=2m8n3VRO0o8` in your url bar and press `ENTER`

If firefox freezes, you must kill the process.

### Solution

Reopen Firefox and press `CTRL+SHIFT+DEL`. Set the action like:

<img width="450" alt="image" src="https://github.com/user-attachments/assets/d987af0c-990e-415d-a491-94d41d9b8f98" />

Restart Firefox and test again the steps to reproduce the issue above.

