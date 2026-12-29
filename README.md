# Blockyard

Look at your Minecraft schematics (`.nbt`) in 3D with the blocks of your own modpack, change them, see what they cost, and try your Create machines before you build them.

**This is a test version for Windows.** It is made for the modpack of our server (Minecraft 1.21.1). With other mods, recipes and costs can be wrong. Mac and Linux are planned.

**[Download](https://github.com/FighterPilotO5/blockyard/releases)**: take the file `Blockyard-…-windows.zip`. The files with `update` in their name are for Blockyard's own update. The files called "Source code" are added by GitHub and hold only this page.

## Start

1. Extract the zip (right-click, Extract All). Do not start it from inside the zip.
2. Open the folder `Blockyard` and double-click `Blockyard.exe`. Nothing is installed.
3. Choose your modpack in the list. The first start can take a minute.

Your builds are kept in `Documents\Blockyard`. The app only reads the modpack; the one thing it can write there is a build, when you press Add to instance.

## Add your schematics

**From the modpack** (what you saved in the game with Create's Schematic and Quill):

1. Click **Copy from instance**, above the list on the left.
2. Tick the schematics you want and click **Copy**.
3. They are now in the list under **Builds to start from**. Click one to open it.

**From anywhere else** (a download, or a file from a friend): put the `.nbt` file into `Documents\Blockyard\Builds to start from`. It is in the list a few seconds later. Put it right into that folder: folders inside it are not looked at.

Only `.nbt` files work, not `.schem` or `.litematic`.

**Back into the game:** open the build and click **Add to instance**. It is then in the modpack's `schematics` folder, and you can choose it at Create's Schematic Table.

Your originals are never changed: when you change a build and save it, the copy is under **Saved builds**.

## If Windows or your browser warns you

Blockyard is new and not signed, so Windows and browsers do not know it yet. Go on only if you downloaded the zip from this page.

**1. The browser holds the download back** ("isn't commonly downloaded", or something like it)

- **Edge:** open the list of downloads, point at the file, choose the three dots, **Keep**, then **Show more**, then **Keep anyway**.
- **Chrome and others:** open the list of downloads and choose **Keep** beside the file. The words differ from version to version.

**2. A blue box says "Windows protected your PC"** when you start `Blockyard.exe`

1. Click **More info** (small, under the text).
2. Click **Run anyway**, which appears then at the bottom.

This allows this one app and turns nothing off. Windows normally asks only once for each download.

To avoid the box: before you extract the zip, right-click it, choose **Properties**, tick **Unblock** at the bottom, and press OK. That tells Windows that you trust this one file.

**3. There is no "Run anyway", or the message names Smart App Control**

Then this computer does not allow unknown apps, and there is no exception for a single one. Please do not turn that protection off for Blockyard. Write to the address below instead.

**4. Anything that names a virus or a threat**

Do not start the app. Send a screenshot to the address below. Never turn off your virus protection for Blockyard.

To be sure that you have the right file, compare its checksum with the one in the release's text. In PowerShell, in the folder of the zip: `Get-FileHash .\Blockyard-*-windows.zip`

## Good to know

Keep copies of builds that matter to you.

**Update:** in Blockyard, Help, Check for updates. It fetches the new version from this page, checks the publisher's signature, and opens again by itself. Builds, settings and unsaved work stay. Blockyard goes to the internet only when you press that. By hand: close Blockyard, then replace the folder by the new one.

## Something is wrong

Write to the address below: what you did, what happened, and a screenshot. The logs are in `%LOCALAPPDATA%\Blockyard\logs`. They name folders on your computer, your user name included, so do not post them in public.

## Licence

Free for personal, non-commercial use under the [Blockyard Licence](LICENSE). Please do not pass the download on; share the link to this page instead. The source code is not published. The licences of the software by others are in the download (`THIRD_PARTY_NOTICES.txt`).

Published by FighterPilotO5. Contact: fighterpiloto5@yahoo.com (Discord: fighterpiloto5)

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**
