<p align="center">
  <img src="images/banner.png" alt="Orbit, a Rust browser for Windows">
</p>

<p align="center">
  <a href="https://github.com/PxalFPS/Orbit/releases/latest/download/Orbit-Setup.exe"><img src="https://img.shields.io/badge/Download_for_Windows-F4F4F6?style=for-the-badge" height="42" alt="Download Orbit for Windows"></a>
</p>

<p align="center">Windows 10 (1809 or newer) and Windows 11, 64-bit · about 5 MB · no administrator rights needed</p>

<p align="center">
  <a href="https://github.com/PxalFPS/Orbit/releases/download/v0.6.1/Orbit-launch-4K60.mp4"><img src="images/launch.webp" width="960" alt="Orbit's launch video: the logo, the browser window, typing a search, scrolling a page and changing the background"></a>
</p>

<p align="center"><a href="https://github.com/PxalFPS/Orbit/releases/download/v0.6.1/Orbit-launch-4K60.mp4">Download the launch video in 4K, with sound</a> (20 seconds, 54 MB)</p>

![Orbit's New Tab page, with Yuna, a search box and shortcuts](images/new-tab.png)

Orbit is a small, dark web browser. Its window, tabs and menus are written in Rust and drawn straight by Windows, so there's no web page pretending to be an app. Websites run in Microsoft Edge WebView2, which only starts when you open one.

## What it does

- **Orbit Shield.** Blocks ads on websites, YouTube included. Click the shield beside the address box to see the count, switch between Balanced, Strict and Off, pause it, or turn it off for one site. CAPTCHAs and other human checks are left alone.
- **Clear your history.** Clear the last 24 hours, or turn on **Clear history on exit** to delete all of it each time you close Orbit. Cookies, cached files and download history are separate choices.
- **Backgrounds.** Keep Yuna, pick one of ten colours, or use your own picture. The stars and motion work on the colours too.
- **Search suggestions.** The search box shows your recent searches and sites as you type. The list is made on your PC, and private tabs don't have it.
- **Draggable tabs.** Drag a tab along the bar to move it, or out of it to give it a window of its own. Drop it on another window's tabs to join them. The page keeps running.
- **Pin and mute tabs.** Right-click a tab to pin it, mute it, copy it or move it to a new window. Pinned tabs shrink to their icon and come back when you restart Orbit. Muted videos keep playing.
- **Google AI Mode.** The star in the search box asks Google's AI Mode, in the countries where Google offers it. You can turn it off.
- **Bookmarks bar.** Drag to reorder, put folders inside folders, right-click to edit. Leave a name blank to show only the website's logo.
- **Chrome extensions.** Open one in the Chrome Web Store and select **Add to Orbit**. You see what it can access before you add it.
- **Password manager.** Passwords are encrypted on your PC and tied to their website. Orbit offers to save a login once it has worked, and to update it when the password changes. Click a login box and your saved logins for that site are listed under it. Orbit never fills one in until you choose it.
- **Site permissions.** Allow or block things like your camera, location, notifications and pop-ups once, and Orbit remembers it for that site. Click the icon at the start of the address to change or reset them, or see every site in Settings.
- **Links to other apps.** Click a link for an app such as Discord on a secure website, and Orbit asks before opening it. Links you didn't click are blocked.
- **Private tabs.** They stay out of your history, session and recently closed tabs.
- **Dark mode.** On from the start, for websites that support it.
- **Graphics acceleration.** On from the start. If websites flicker or look wrong, turn it off in Settings and Orbit relaunches with your tabs.
- **Import from Brave, Chrome, Edge or Firefox.** Brings your bookmarks, search engine and start-up choice. If the browser has several profiles, you pick one. Never history, cookies or passwords.
- **Memory Saver.** Tabs you haven't used for a few minutes are unloaded to free memory, and open again where you left them. Tabs that are playing something, on a call, downloading or holding text you typed are left alone. Choose how eager it is in Settings, or keep a site awake. Unloading tabs doesn't sign you out.
- **Page tools.** Zoom, which Orbit remembers for each site, find in page, print and full screen are in the menu.
- **Local data.** Bookmarks, history and settings stay on your PC.
- **Automatic updates.** Orbit downloads new versions from GitHub by itself. Press **Update** beside Downloads when it appears, or the update installs when you close Orbit. You can turn this off in Settings.

## Install

1. [Download Orbit-Setup.exe](https://github.com/PxalFPS/Orbit/releases/latest/download/Orbit-Setup.exe) and open it.
2. Orbit isn't code signed yet, so Windows may say **Windows protected your PC**. Select **More info**, then **Run anyway**.
3. Press **Install**. Orbit is then in your Start menu.
4. If you left **Make Orbit my default browser** on, Windows opens a page where you confirm it. On Windows 11, select **Set default**. Windows doesn't let any browser do this by itself.

From 0.6.0, Orbit keeps itself up to date. If you have an older version, download the newest installer once and open it to update. To remove Orbit, use **Settings → Apps** in Windows.

<p align="center">
  <img src="images/installer.png" width="640" alt="The Orbit installer, with switches for a desktop shortcut and the default browser, and an import choice">
</p>

<details>
<summary>Check your download</summary>

Run this in PowerShell from the folder with the file:

```powershell
Get-FileHash .\Orbit-Setup.exe
```

Version 0.8.11 should show:

```
15081632c41ecf2ea17bd144f9b1e576e7c4999eff6b7bbe285b99a03ad513ae
```

</details>

## Good to know

- This is an early version. It has been tested on Windows 11. It's built for Windows 10 too, but hasn't been tried on one yet.
- Orbit Shield can't remove every ad. Orbit avoids many of the ads built into Twitch streams, but ad breaks a channel runs for everyone still show, and so do Kick's. YouTube may take longer to start a video. If a site misbehaves, pause the shield there.
- Clearing history works on your PC only. It can't erase backups, memory dumps, or records kept by websites and other companies.
- Older "Manifest V2" extensions don't work, and some others may not either.
- If your PC doesn't have WebView2, the installer downloads it from Microsoft.

![Orbit's settings](images/settings.png)

If YouTube or Google keeps signing you out, turn on **Record sign-in problems** in **Privacy and security**. For a day, Orbit notes on your PC which sign-in cookies appear, go missing or aren't sent. It notes their names, never what they hold, and sends nothing anywhere.

Found a problem? [Open an issue](https://github.com/PxalFPS/Orbit/issues) and say which version of Windows you use.

![Yuna, Orbit's character, in black and white](images/yuna.png)

## Licence

Copyright © 2026 PxalFPS. All rights reserved. You're welcome to install and use Orbit for free. The source code isn't public, and you may not copy, change, sell or re-upload Orbit or its artwork without permission. See [LICENSE.md](LICENSE.md).

Orbit isn't affiliated with Google, Brave, Microsoft or Mozilla.
