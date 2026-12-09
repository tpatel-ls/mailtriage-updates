# LS Mail for Windows

LS Mail for the LS Global Group team, on Windows 10 (version 1809 or later)
and Windows 11.

**[Download LS Mail 2.0.10 for Windows](https://github.com/tpatel-ls/mailtriage-updates/releases/download/windows-v2.0.10/LS.Mail_2.0.10_x64-setup.exe)**

> **Internal build.** This version isn't signed with a code-signing
> certificate yet, so Windows warns you before the installer opens. That's
> expected for now; steps 2 and 3 below get you past it.

## Install

1. Download the installer with the link above, and open it from your
   Downloads.
2. Your browser may hold the download back as one it doesn't often see. In
   Microsoft Edge, point at the download, choose **…** (More actions), then
   **Keep**; if it asks again, choose **Show more**, then **Keep anyway**.
3. When you open it, Windows says **"Windows protected your PC"** and names
   an unknown publisher. Choose **More info**, then **Run anyway**.
4. The installer opens. Choose **Next**, then **Install**. It installs for
   you alone, in your own user folder, so it never asks for an
   administrator.
5. Choose **Finish**, and LS Mail opens.

If your PC doesn't have Microsoft Edge WebView2 (almost every Windows 10 and
11 PC does), the installer downloads it first, which takes a minute more.

## Sign in

1. In LS Mail, choose **Sign in with Google**. Your browser opens Google's
   sign-in page, and LS Mail shows **Waiting for Google**.
2. Choose your **@lsglobalgroup.com** account, and allow what LS Mail asks
   for: to read, send and organize your mail, to see and edit your
   calendar, and to keep its own settings in your Google Drive's app folder
   (it can't see anything else in your Drive).
3. The browser says **You're signed in to LS Mail. You can close this tab.**
   Back in LS Mail, your Inbox loads.

To add another account later, choose **Add account** in LS Mail's account
menu.

## Updates

LS Mail keeps itself up to date. It checks for a new version when it opens
and every hour after, downloads it in the background, and installs it the
next time you quit LS Mail (**Ctrl+Q**, or **Quit LS Mail** in the tray
icon's menu). There's nothing to download or reinstall. Closing the window
only hides LS Mail in the tray; quitting is what installs an update.

To see your version: **Settings**, then **About**.

## Help

- **Something looks wrong:** quit LS Mail (**Ctrl+Q**) and open it again from
  the Start menu.
- **Uninstall:** in Windows **Settings**, choose **Apps**, **Installed
  apps**, then **LS Mail** and **Uninstall**. Your mail stays in Gmail;
  uninstalling only removes LS Mail from this PC.
- **Anything else:** reply to the message that sent you this page.
