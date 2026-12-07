# Installing

Install Tag Automation on your **Laser PC**: the computer that runs xTool Creative Space or LightBurn and is connected to the laser. The app keeps everything on that computer, so install it on one computer only.

Download the installer first: open the repository's latest release (see [Download](../README.md#download)) and, under **Assets**, click `Mac.zip` or `Windows.zip`.

## Mac

1. Double-click `Mac.zip` in your Downloads folder to unzip it.
2. Open `Mac/Tag Automation-0.3.0.dmg`.
3. Drag **Tag Automation** onto the **Applications** shortcut in the same window.
4. Eject the "Tag Automation" disk.
5. Open the app from Applications.

**"Apple could not verify…" or "unidentified developer":** the app isn't signed with an Apple developer certificate. To open it the first time:

- Right-click (or Control-click) the app in Applications, choose **Open**, then click **Open** again. Or:
- Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to Tag Automation.

macOS asks only the first time.

## Windows

1. Right-click `Windows.zip` in your Downloads folder, choose **Extract All…**, then click **Extract**.
2. Run `Windows/Tag Automation Setup 0.3.0.exe`.
3. It installs straight away (no questions) and adds **Tag Automation** shortcuts to the desktop and Start menu.

**"Windows protected your PC":** the installer isn't code-signed. Click **More info**, then **Run anyway**.

The app installs for the current user only, so no administrator password is needed.

## Fonts

The tag text is drawn in **Helvetica Bold**.

- **Mac:** already installed.
- **Windows:** install Helvetica Bold (right-click the font file → *Install for all users*) before making tag jobs. The app checks the font and refuses to build tags if it doesn't match the template.

The **Blank Brand Tag Opt1** template uses **Aribau Rounded Bold**. It works only once that font's Bold weight is installed.

## Updating

Install the new version over the old one. Your color settings, clients and orders are kept: they're stored separately from the app (see [Tag Color Settings](2%20-%20Tag%20Color%20Settings.md#backups)).

## Uninstalling

- **Mac:** drag Tag Automation from Applications to the Trash.
- **Windows:** Settings → Apps → Tag Automation → Uninstall.

Your saved settings and records stay on the computer after uninstalling.
