Install **MILK — Cookie Manager** extension for your browser.

- [edge](https://microsoftedge.microsoft.com/addons/detail/milk-%E2%80%94-cookie-manager/jlephceclngfdednjllhjmjmbcjolhhl)
- [chrome](https://chromewebstore.google.com/detail/milk-%E2%80%94-cookie-manager/haipckejfdppjfblgondaakgckohcihp)
- [firefox](https://addons.mozilla.org/fr/firefox/addon/milk-cookie-manager/?utm_source=addons.mozilla.org&utm_medium=referral&utm_content=search)

Go to the website you want to export cookies from and click on the extension button in the toolbar.

<img alt="image" src="https://github.com/user-attachments/assets/6aa8beed-6894-4718-be9f-68bf3438eb3b" />

Click on the filter button to toggle the current domain filter or to get all the user cookies registered in the browser.

Click on the 3 dots button to open the menu and exports the cookies in netscape format.

Save the file to a secure location and edit the `yt-download.ps1` script to set the cookie path.

Since this is a text file, you can edit it and remove the cookies you don’t need. It is strongly recommended to only keep the minimum required cookies.

> [!CAUTION]
> This file should not be accessible to anyone. Save it to a location like your documents or OneDrive because only you or admin can read their content.
>
> If this file is stolen, it can be used to connect to your accounts.
>
> This is why you should enable 2FA authentication for the sites the `cookies.txt` contains.
>
> This is why you should remove all non relevant websites the `cookies.txt` contains.