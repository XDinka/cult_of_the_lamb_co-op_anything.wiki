<p align="right"><b>🇬🇧 English</b> &nbsp;|&nbsp; <a href="Это-безопасно">🇷🇺 Русский</a></p>

<p align="center"><img alt="" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/divider.png" width="380"></p>

# Is it safe?

**Short answer: yes.** Windows warns you only because the installer has no digital signature, not
because anything is wrong with it.

## What you'll see

A blue window: **"Windows protected your PC"** and **"Unknown publisher"**.

👉 Click **More info**, then **Run anyway**.

### Smart App Control blocks it?

On Windows 11 with **Smart App Control** on, a new unsigned program can be blocked outright, with no
**Run anyway** button: "Smart App Control blocked an app that may be unsafe". It may happen the first
time a new version's installer starts. Then don't fight it. If you already have the mod, take the update
in the game's main menu. For a new install, or when that update needs the installer too: download the
`cotl-coop-anything-….zip` from the [releases page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest),
unpack it and run `uninstall.cmd` (if the mod is already there, never `install.cmd` over it), then
`install.cmd` (see *Don't want to run an exe at all?* below). It installs the same mod.

## Why Windows warns

A digital signature is like a stamp that says *who* made a program. To get one, you pay a company
every year. This is a free fan project, so the installer has no stamp. Windows warns about **every**
new program without a stamp, whatever is inside.

**The warning doesn't mean Windows found a virus.** It only means Windows doesn't know who made the file.

## Why you can trust it

- 📖 **Open source.** All of the mod's code, the installer's too, is public. Anyone can read it:
  [the repository](https://github.com/XDinka/cult_of_the_lamb_co-op_anything).
- 📁 **The installer only changes the game folder** (it downloads newer versions of itself into a
  temporary folder). It puts the mod into the game's folder and keeps a copy of every file it replaces;
  **Remove mod** puts them back. The mod itself also writes next to the game's saves: copies of the
  host's save (`cotlmp-backups`) and the friends' characters (`coop_players_N.dat`). Those stay after
  Remove mod, and so do your saves as they are.
- 🏠 **One official place.** Download it only from the
  [releases page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest).
  A copy someone re-uploaded to a forum or Discord could be anything.

<details>
<summary><b>🔍 Check the file yourself (2 minutes)</b></summary>

The releases page shows a code called **sha256** next to each file — the file's fingerprint. If your
file's fingerprint matches, it's exactly the published file.

1. Press **Start**, type `PowerShell` and open it.
2. Paste this and press **Enter**:
   ```powershell
   Get-FileHash "$env:USERPROFILE\Downloads\CotlCoopInstaller.exe"
   ```
3. Compare the long code after `Hash` with the sha256 next to `CotlCoopInstaller.exe` on the
   [releases page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest).
   Same code: all good. Different: delete the file and download it again from that page.

You can also search that code on [VirusTotal](https://www.virustotal.com/gui/home/search), which shows
what dozens of antivirus programs say about the file.

</details>

<details>
<summary><b>📦 Don't want to run an exe at all?</b></summary>

Download the `.zip` from the [releases page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest),
unpack it, and if you already have the mod, run this zip's `uninstall.cmd` first; then run `install.cmd`.
It's a plain text file: open it in Notepad first to see what it does.
`uninstall.cmd` removes the mod.


**Don't run `install.cmd` over an installed mod.** It keeps the old mod aside as if it were the game's
own files, and removing the mod later puts that old version back, where neither **Remove mod** nor
`uninstall.cmd` can see it any more (0.9.3 or older then takes what the DLCs give out of saves
again). To update with the zip, run its `uninstall.cmd` first, then
`install.cmd`. Updating in the game's main menu needs no zip; only a version that needs a new BepInEx or
COTL API downloads and starts the installer exe, so without any exe the zip is the only way.

**Removed the mod, but `BepInEx\plugins\COTLMP` is still in the game's folder?** Then an old version still
runs. Delete that folder: it removes only this mod, not other BepInEx mods.

</details>
