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

- You both need **the same mod version**. Open the installer on both PCs and press **Update** if needed.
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
<summary><b>🐌 It lags</b></summary>

Look at the icon in the top right corner ([what it means](How-to-play#-the-connection-icon)).
Close big downloads and streams, and connect with a cable instead of Wi-Fi if you can.

</details>

<details>
<summary><b>↩ I want to remove the mod</b></summary>

Open the installer and press **Remove mod**. Everything goes back to how it was.

</details>

## 🐞 Reporting a bug

[Create an issue](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/issues/new) (you need a
free GitHub account) and write:
1. Which mod version, and who had the problem: the host or the friend.
2. What you did, and what happened.
3. Attach the file `LogOutput.log` from **both** players. It's in the game's folder, inside `BepInEx`.
   (To find the game's folder: in Steam, right-click Cult of the Lamb → **Manage → Browse local files**.)
4. A screenshot, if you have one.
