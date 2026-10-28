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
time a new version's installer starts. Then don't fight it: download the `cotl-coop-anything-….zip`
from the [releases page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest),
unpack it and run `install.cmd` (see *Don't want to run an exe at all?* below). It installs the same
mod.

## Why Windows warns

A digital signature is like a stamp that says *who* made a program. To get one, you pay a company
every year. This is a free fan project, so the installer has no stamp. Windows warns about **every**
new program without a stamp, whatever is inside.

**The warning doesn't mean Windows found a virus.** It only means Windows doesn't know who made the file.

## Why you can trust it

- 📖 **Open source.** All of the mod's code, the installer's too, is public. Anyone can read it:
  [the repository](https://github.com/XDinka/cult_of_the_lamb_co-op_anything).
- 📁 **It only touches the game folder.** It puts the mod into the game's folder and keeps a copy of
  every file it replaces. **Remove mod** puts everything back. Nothing else on your PC changes.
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
unpack it and run `install.cmd`. It's a plain text file: open it in Notepad first to see what it does.
`uninstall.cmd` removes the mod.

</details>
