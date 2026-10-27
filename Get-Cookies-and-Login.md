
# Overview

When watching online videos or listening to music, some services may require you to log in (e.g., for age verification, high-quality playback, or special content).  

On YouTube, for example, certain videos — or even all videos under some conditions — cannot be played unless you are logged in.  

In such cases, as of 2025, using cookies is generally the most practical method for authentication.  
You must pass the cookies from your browser to yt-dlp to log in to each service.  

There are two ways to do this:  

* [Automatically extract cookies from a browser](#automatically-extract-cookies)
* [Manually prepare a cookie file](#prepare-a-cookie-file-manually)

# Automatically extract cookies

This is the simplest method: just specify the browser name.  
However, as of March 2025, this works reliably on Windows only with Firefox.  
You will need to use Firefox and log in to the target websites in advance.  

> Chromium-based browsers (e.g., Chrome, Edge) previously supported automatic cookie extraction, but this stopped working around June 2024 due to security restrictions.
> In the future, Firefox might also block automatic extraction.

In the extension’s configuration file, set the `cookie_browser` key in the [COOKIE] section like this:  

```
cookie_browser=firefox
```

Once logged in with Firefox, you can watch login-required content in PotPlayer/yt-dlp.  
After creating login cookies, you can close Firefox and use PotPlayer.  
But Keep the site logged in when closing Firefox. Also disable any settings that delete cookies when closing Firefox.  

> **Note:** If you log out in Firefox, yt-dlp will lose access. Log in again in Firefox to restore it.

When using [Firefox Multi-Account Containers](https://support.mozilla.org/kb/containers), you can specify the container name for media playback, and yt-dlp will handle only the cookies associated with that container.  

```
cookie_browser=firefox::Video & Music
```

Even if you primarily use Chrome or Edge, you can keep Firefox as a secondary browser just for automatic cookie extraction.  

# Prepare a cookie file manually

See also: [yt-dlp Wiki – Extractors](https://github.com/yt-dlp/yt-dlp/wiki/Extractors)

Here, we use Chrome and its extension "***Get cookies.txt LOCALLY***" as an example.  
This procedure also works for most other browsers.  

Note: Do not confuse "***Get cookies.txt LOCALLY***" with "***Get cookies.txt***" (without LOCALLY).
The one without "LOCALLY" is prohibited as malware.

1. Add "[*Get cookies.txt LOCALLY*](https://chromewebstore.google.com/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc)" to Chrome.  
	> "*Get cookies.txt LOCALLY*" also works in other Chromium-based browsers (e.g., Edge).

2. Log in to the target website in Chrome.  

3. Use "*Get cookies.txt LOCALLY*" to create a cookie file and save it in a folder that does not have access restrictions but is difficult for others to find.  
	>For detailed extraction methods, see the next chapter. ([simple method](#simple-method--add-websites-one-by-one) and [stable method](#stable-method--prevent-interference-with-browser))  

4. In the extension’s configuration file, set the `cookie_file` key in the [COOKIE] section to the cookie file you saved:  
	>This cookie file is updated by ***yt-dlp.exe*** each time it is used, so it must always be accessible from *yt-dlp.exe*.  
	>
	>Example 1  
	>```
	>cookie_file=C:\MyData 2025 3\♨secret☹\cookie2503.txt
	>```
	>  
	>Example 2  
	>```
	>  
	>cookie_file=%APPDATA%\PotPlayerMini64\Extension\Media\PlayParse\cookies01.txt
	>```

## Simple method – Add websites one by one

1. Open and log in to the target site in Chrome.  

2. Use the [**Export As**] button in "***Get cookies.txt LOCALLY***" to save its cookies.  

3. For multiple sites, repeat steps 1 and 2, and merge the cookies into a single file.  

If you log out in your browser, these cookies become invalid and must be re-extracted.  
For cookies that are independent of your browser's logout status, use the next stable method.  

When saving a cookie file, the [**Export All Cookies**] button collects all browser cookies in a single step.  
However, this is not recommended for security reasons, as it may include cookies from unrelated sites, such as financial services.  
While this button is also used in the next “stable method”, it only collects cookies from the sessions in a temporary incognito/private window in that case.  

## Stable method – Prevent interference with the browser

This method uses a browser’s Incognito window to store all necessary cookies independently.  

**An Incognito window** is also called **a Private window** or **an InPrivate window**, depending on the browser.  

1. Open the details of "***Get cookies.txt LOCALLY***" from Chrome’s extension settings and enable it to run in Incognito mode.  

2. Open a Chrome Incognito window.  
	> The Incognito window can be opened via the menu button at the top right of the browser.  
	> To prevent unnecessary cookies, keep options like "Block third-party cookies" or "Enhanced tracking prevention" enabled.  

3. Open the target websites one by one in the Incognito window, log in to your accounts on each site, then close their tabs.  
	> Do not close the Incognito window itself; close only the individual website tabs.  
	> To avoid the Incognito window closing automatically, open a new tab before closing a website tab.  
	> Make sure not to log out of the websites; simply close the tabs while logged in.  

4. In the Incognito window, open "*Get cookies.txt LOCALLY*" and click the [**Export All Cookies**] button to save cookies from all the opened websites into a single file.  
	> This file will include cookies for every website opened in step 3.  

5. Close the Incognito window.  
	> Closing the Incognito window discards its cookies from the browser,  
	> leaving only the copied cookies and associated tokens for yt-dlp.  

This method creates cookies with tokens that are separate from your browser, reducing possible conflicts.  

## For Firefox

Firefox also supports manual cookie extraction via its add-on "[cookies.txt](https://addons.mozilla.org/firefox/addon/cookies-txt/)".  

With the "simple method" above, you can choose which container’s cookies to export if using [Multi-Account Containers](https://support.mozilla.org/kb/containers).  

With the "stable method" above. PotPlayer/yt-dlp will not be affected by the Firefox's login status.  

## Additional notes

Unless you log out, cookies usually last for months, but they can expire or be invalidated at any time.  
If that happens, recreate the cookie file.  

