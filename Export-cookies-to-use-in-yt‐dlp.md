# EXPORTING

Read this [section](https://github.com/yt-dlp/yt-dlp/wiki/FAQ#how-do-i-pass-cookies-to-yt-dlp) from the yt-dlp FAQ.

Basically, the simplest way is it to open a terminal from where you want to save the cookies and run:

```pwsh
yt-dlp --cookies-from-browser chrome --cookies cookies.txt
```

Replace `chrome` with your browser. Valid values:
- firefox
- edge
- chrome
- vivaldi
- etc.

If for some reason, `yt-dlp` can not find your cookies, try the extensions they suggest in their FAQ.

For **firefox**, [cookies.txt](https://addons.mozilla.org/en-US/firefox/addon/cookies-txt/) works. To save for one domain, I recommend using the `Current container and site`. Less buggy. Do it for all domain you need cookies, then create a `cookies.txt` and concatenate (copy/paste) the individual cookies.

For **chromium/edge** browsers, use [Get cookies.txt LOCALLY](https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc).

# SECURITY

Save your `cookies.txt` file to a secure location and edit the `yt-download.ps1` script to set the cookie path. *(about line 41)*

First, test your `cookies.txt` without editing it. If it works, make a backup and start to edit it and remove the cookies you don’t need. It is strongly recommended to only keep the minimum required cookies. Test again with this new file. If `yt-dlp` doesn’t report error about cookies, you can delete your backup and use this one.

> [!CAUTION]
> This file should not be accessible to anyone. Save it to a location like your documents or OneDrive because only you or admin can read their content.
>
> If this file is stolen, it can be used to log in to your accounts.
>
> This is why you should enable 2FA authentication for the sites the `cookies.txt` contains.
>
> This is why you should remove all non relevant websites the `cookies.txt` contains.