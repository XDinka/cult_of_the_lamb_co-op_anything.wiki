<p align="right"><b>🇬🇧 English</b> &nbsp;|&nbsp; <a href="Что-то-не-так">🇷🇺 Русский</a></p>

<p align="center"><img alt="" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/divider.png" width="380"></p>

# Something's wrong?

Find your problem below. Click it to see what to do.

<details>
<summary><b>🛡 Windows won't let me start the installer</b></summary>

That's the warning about the missing signature. Click **More info**, then **Run anyway**.
[Is it safe?](Unsigned-installer)

</details>

<details>
<summary><b>🦠 My antivirus deleted or blocked a file</b></summary>

Mods for Unity games put a small file called `winhttp.dll` next to the game so the game can load
mods. Some antivirus programs don't like that. Make sure you downloaded the mod from the
[official releases page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest),
add the game's folder to your antivirus exceptions, and install again.

</details>

<details>
<summary><b>❓ There's no "Multiplayer" in the main menu</b></summary>

- "Open Online" in the pause menu shows only after the **prologue**; the main menu's **Multiplayer** is always there.
- Did the install work? Open the installer again: it should say *"The mod is installed"*.
- Did Steam just update the game? The mod may need a new version. Check the
  [releases page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases).

</details>

<details>
<summary><b>⚠ The main menu says the mod's hooks don't fit this game version</b></summary>

Steam updated the game after this version of the mod came out, and part of the mod no longer fits the
game's code. The rest still works, but co-op may misbehave. If a newer mod is out, the window offers it:
press **Accept** and it updates right there. If not, a fix is on the way: the mod offers it in the main
menu as soon as it's out. Your partner gets a note about it when you play together.

<p align="center"><img alt="The update offer" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/changelog/0.3.6-patches-update.png" width="560"></p>

</details>

<details>
<summary><b>🚪 My friend can't join</b></summary>

- Play on **the same mod version**. Only the joining friend gets a window when the versions differ; the
  host sees a note with both. A friend on 0.9.3 or older must update first: their mod can take what the
  DLCs give out of the host's save. If that's your friend, don't press **Play** in the lobby; if you're
  already in the game (after Play, or online through Esc → Open Online), press **Stop hosting** in the
  pause menu right away. The update is in the game's
  main menu, or the installer's **Update**.
- The **Steam overlay** must be on: Steam → **Settings → In Game → Enable the Steam Overlay**.
- The friend accepts the invite while in the game's **main menu**.
- No need to open ports or turn off a VPN: the connection goes through Steam.

</details>

<details>
<summary><b>🗡 In the dungeon we ended up in different places</b></summary>

The **host must go through the dungeon door first**, then the friend through **the same door** within
10 minutes. Go back to the cult and try again in that order.

</details>

<details>
<summary><b>💾 Putting an older copy of a save back</b></summary>

Putting a copy back brings back the whole save as it was then: everything played after it is lost,
unless you put your safe copy back (step 8). Decide before you replace anything.

1. In the list of saves (main menu → **Play**), note the day and the number of followers on that save's
   card, then close the game.
2. Press **Win+R**, paste `%USERPROFILE%\AppData\LocalLow\Massive Monster\Cult Of The Lamb` and press
   **Enter** (the `AppData` folder is hidden, so clicking your way there doesn't work).
3. Copy the `saves`, `backup` and `cotlmp-backups` folders into a new folder somewhere safe, for example
   on your Desktop: this is your safe copy. Keep it until the restored save is checked, and take every
   try from it, not from the folders here: each time the game saves it deletes its oldest copies, and
   each game together deletes the mod's oldest copy.
4. Find your slot. The game doesn't show slot numbers, so don't guess: a wrong number rolls back a
   different save. Load that save (with mod 0.9.4 or newer, or without the mod), press Esc and the save
   button in the pause menu, wait until it has saved, then quit (quitting alone doesn't save). In the
   game's `saves` folder, its `slot_N.mp` now has the newest **Date modified**.
5. In your safe copy, pick a copy by the **Date modified** of its save file:
   - **The mod's copies**, only on the host's PC: made before every game together, the last five per
     slot, in `cotlmp-backups\slot_N`. A folder's name is when the copy was made; the date of the
     `slot_N.mp` inside is when the game wrote that save.
   - **The game's own copies**, in `backup`: `slot_N.<number>.mp` and `meta_N.<number>.mp`, 10 per slot,
     from the last 5 times the game saved by itself (that can be one evening). The highest number is
     the save as it was at step 1 and changes nothing, and the copies come in identical twos: take an
     earlier one by its date.
6. Put it into the game's `saves` folder (the one you opened in step 2), not into the one in your safe
   copy:
   - A mod copy: copy the files from its folder into `saves` and confirm replacing them.
   - A game copy: copy the pair with the same number into a new empty folder (a new one for each try),
     rename them there to `slot_N.mp` and `meta_N.mp`, then copy them into `saves` and confirm replacing
     them. Leave `coop_players_N.dat` as it is (the game keeps no copy of it).
7. Start the game with mod 0.9.4 or newer, or without the mod (0.9.3 or older takes what the DLCs give
   out of the save again on the first load). If Steam asks about the files right away, choose the files
   on this computer. While still in the main menu, look in the game's `saves` folder: `slot_N.mp` should
   still have the **Date modified** of the copy you put back. If the date is newer, Steam Cloud may have
   put its own back (we haven't tested Steam Cloud): close the game, turn Steam Cloud off for this game in
   its properties in Steam, and do steps 6–7 again. Then load the save and look before you play on: on
   its card the day should be the one from step 1 or earlier. If it is not the copy you wanted, close the
   game and go back to step 5.
8. To undo it: close the game first, then copy `slot_N.mp`, `meta_N.mp` and `coop_players_N.dat` from
   the `saves` folder in your safe copy back into the game's `saves` and confirm replacing them. Check it
   as in step 7, and only then delete your safe copy.

</details>

<details>
<summary><b>💾 I own a DLC and my save lost things (mod 0.9.3 or older)</b></summary>

**Before you load that save again or host a game on it,** do steps 1–3 of *Putting an older copy of a
save back* above (copy `saves`, `backup` and `cotlmp-backups` somewhere safe). Every save and every game
together pushes the oldest copies out, and only they can be from before the loss.

Up to 0.9.3 the mod told the game that no DLC was owned. Each time a save loaded with the mod installed,
alone or in co-op, the host's save and the friend's own saves alike, the game took out what the DLCs
give, and its next save made that stay. Since 0.9.4 the game checks your DLCs with Steam itself, as
without the mod. A friend still on 0.9.3 or older can still take what the DLCs give out of the host's
save: have them update before you play together.

What was taken doesn't come back by itself. Once the game sees again that you own a DLC (with mod 0.9.4
or newer, or without the mod), it gives back the packs' skins, buildings, outfits (at the next load) and
fleece, though the fleece you wore goes back to the plain one. Of Woolhaven only the access comes back,
not the land you bought and the expansion progress, the followers' marriages, the wedding ritual, the
DLC shrine's decorations and the offerings to Yngya.

An older copy of the save may still have them (*Putting an older copy of a save back* above). A copy is
safe only if it was written before the loss: before that save was first loaded with mod 0.9.3 or older,
or, if you already had 0.9.4 or newer, the mod's copy made before the game with a friend on 0.9.3 or
older. The mod makes its copies only before games together, so if you played alone there are only the
game's own copies, from its last 5 saves.

</details>

<details>
<summary><b>🐌 It lags</b></summary>

Look at the icon in the top right corner ([what it means](How-to-play#-the-connection-icon)).
Close big downloads and streams, and connect with a cable instead of Wi-Fi if you can.

</details>

<details>
<summary><b>↩ I want to remove the mod</b></summary>

Open the installer and press **Remove mod**.

The mod's files are removed and the files it replaced come back; BepInEx's logs, cache and settings stay
in the `BepInEx` folder. Your saves stay as they are, and so do the mod's copies of them
(`cotlmp-backups`) and the friends' characters (`saves\coop_players_N.dat`). Without the mod the game
gives back what the DLC packs give, as 0.9.4 does, but not what was lost of Woolhaven, the marriages and
the rest (see *I own a DLC and my save lost things* above). If `BepInEx\plugins\COTLMP` is still in the game's folder afterwards, an old
version still runs: delete that folder.

</details>

## 🐞 Reporting a bug

The quickest is **[our Discord](https://discord.gg/h8ZJNyWUP9)**, for bugs and ideas. In the game:
**Multiplayer → Bugs and ideas**. If the mod showed an error window, press **Copy the log** in it: the log
goes to the clipboard and Discord opens; paste it into your message (Ctrl+V).

Or [create an issue](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/issues/new) (you need a
free GitHub account) and write:
1. Which mod version, and who had the problem: the host or the friend.
2. What you did, and what happened.
3. Attach the file `LogOutput.log` from **both** players. It's in the game's folder, inside `BepInEx`.
   (To find the game's folder: in Steam, right-click Cult of the Lamb → **Manage → Browse local files**.)
4. A screenshot, if you have one.
