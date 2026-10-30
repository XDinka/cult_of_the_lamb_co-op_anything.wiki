<p align="right"><b>🇬🇧 English</b> &nbsp;|&nbsp; <a href="Установка">🇷🇺 Русский</a></p>

<p align="center"><img alt="What you need" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/title-needs.png" width="760"></p>

# Installing the mod

**Both players install it.** It takes about a minute.

<p align="center">
  <a href="https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest/download/CotlCoopInstaller.exe"><img alt="Download now: Windows installer, free" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/download.png" width="560"></a>
</p>

## Step by step

1. **Download** [`CotlCoopInstaller.exe`](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest/download/CotlCoopInstaller.exe).
   Your browser may ask whether to keep it: choose **Keep**.
2. **Close Cult of the Lamb** if it is running.
3. **Open the downloaded file.** Windows shows a blue window *"Windows protected your PC"*:
   click **More info**, then **Run anyway**. ([Why?](Unsigned-installer))
4. The installer finds the game in Steam by itself. Press **Install**.
5. Done! Start the game from Steam as usual.

<p align="center"><img alt="The installer" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/installer.png" width="560"></p>

> [!TIP]
> **The installer can't find the game?** Press **Browse…** and pick the folder where the game is.
> To find it: in Steam, right-click Cult of the Lamb → **Manage → Browse local files**.

## Removing the mod

Open the installer again and press **Remove mod**.

The mod's files are removed and the files it replaced come back; BepInEx's logs, cache and settings stay
in the `BepInEx` folder. Your saves stay as they are, and so do the mod's copies of them
(`cotlmp-backups`) and the friends' characters (`saves\coop_players_N.dat`). Without the mod the game
gives back what the DLC packs give, as 0.9.4 does, but not what was lost of Woolhaven, the marriages and
the rest (see *I own a DLC and my save lost things* in [Troubleshooting](Troubleshooting)). If `BepInEx\plugins\COTLMP` is still in the game's folder afterwards, an old
version still runs: delete that folder.

## A new version is out

**Update in the game's main menu:** when a new version is out, a window offers it. Usually the mod
updates right in the game; a version that needs a new BepInEx or COTL API downloads the installer and
restarts the game through it. Or download the new installer, open it and press **Update**.

**Play on the same version.** When a friend joins, only the friend gets a window: with a newer host the
friend can update to the host's version, with an older host the friend can ask the host to update (only
then does the host get the update window). The host sees just a short note with both versions. If you
host, ask your friend which version they have before you invite them: it shows in their main menu
(**Multiplayer Edition v…**). If it, or the note, says 0.9.3 or older: in a lobby, don't press **Play**;
if you're already in the game (you pressed Play, or opened online with Esc → **Open Online**), press
**Stop hosting** in the pause menu right away. Their mod can take what the DLCs give out of your save (see *I own a DLC and my save lost things* in [Troubleshooting](Troubleshooting)). Have them update
first.

> [!IMPORTANT]
> **The game updated and something broke?** The mod is made for a specific game version. After a big
> game update, remove the mod and wait for a new mod version on the
> [releases page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases).

<details>
<summary><b>Install without the exe (for the careful)</b></summary>

1. On the [releases page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest),
   download `cotl-coop-anything-<version>.zip`.
2. Unpack it and close the game. If you already have the mod, run this zip's `uninstall.cmd` first
   (see below). Then run `install.cmd`.
3. `uninstall.cmd` removes the mod.


**Don't run `install.cmd` over an installed mod.** It keeps the old mod aside as if it were the game's
own files, and removing the mod later puts that old version back, where neither **Remove mod** nor
`uninstall.cmd` can see it any more (0.9.3 or older then takes what the DLCs give out of saves
again). To update with the zip, run its `uninstall.cmd` first, then
`install.cmd`. Updating in the game's main menu needs no zip; only a version that needs a new BepInEx or
COTL API downloads and starts the installer exe, so without any exe the zip is the only way.

**Removed the mod, but `BepInEx\plugins\COTLMP` is still in the game's folder?** Then an old version still
runs. Delete that folder: it removes only this mod, not other BepInEx mods.

</details>
