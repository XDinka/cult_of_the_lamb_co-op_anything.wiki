# Installation

**Both players** install the mod, and both need **the same mod version**.

## What you need

- Cult of the Lamb on **Steam**, version **1.5.26** (Steam build 25223484), for both players.
- Windows 10 or 11.
- **The host** needs a save. The friend doesn't: they play on the host's save, and their own saves are
  left as they are.

## With the installer (recommended)

1. Download [`CotlCoopInstaller.exe`](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest/download/CotlCoopInstaller.exe).
2. **Close the game.**
3. Run the installer. Windows will warn that it is unsigned: **More info → Run anyway**
   ([why](Unsigned-installer)).
4. It finds the game in your Steam library. Press **Install**.

It backs up every file it replaces. To remove the mod, run it again and press **Remove mod**.

<p align="center"><img alt="The installer" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/installer.png" width="560"></p>

Game not found (installed outside Steam's usual folders)? Pick the folder with `Cult Of The Lamb.exe`
in the installer. It also runs from the command line:
`CotlCoopInstaller.exe --quiet --dir "D:\SteamLibrary\steamapps\common\Cult of the Lamb"`.

## With the zip

1. Download `cotl-coop-anything-<version>.zip` from the [release page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest).
2. Extract it anywhere, close the game and run `install.cmd`.
3. `uninstall.cmd` removes the mod and puts the original files back.

The zip already contains BepInEx 5.4.23.5 and COTL API 0.3.4. Don't add other versions of them.

## Updating

Download the new installer and press **Install** again. Both players must update: different
versions can't play together.

## After a game update

When Steam updates Cult of the Lamb, the mod may stop working until a new mod version is out. If the
game crashes or the co-op menu is gone, **Remove mod** and check the
[releases](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases) for a new version.

---

## По-русски

Мод ставят **оба игрока**, и **версия мода должна быть одинаковой**.

**Что нужно:** Cult of the Lamb в **Steam** версии **1.5.26** у обоих игроков, Windows 10 или 11.
Сохранение нужно только **хосту**: друг играет на сохранении хоста, его собственные сохранения не трогаются.

**Установщик (рекомендуется):**
1. Скачайте [`CotlCoopInstaller.exe`](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest/download/CotlCoopInstaller.exe).
2. **Закройте игру.**
3. Запустите установщик. Windows предупредит, что у него нет подписи: **Подробнее → Выполнить в
   любом случае** ([почему](Unsigned-installer#по-русски)).
4. Установщик сам найдёт игру в библиотеке Steam. Нажмите **«Установить»**.

Заменяемые файлы сохраняются в резервную копию. Чтобы удалить мод, запустите установщик ещё раз и
нажмите **«Удалить мод»**. Если игра стоит не в обычной папке Steam, укажите папку с
`Cult Of The Lamb.exe` вручную.

**Архив:** скачайте `cotl-coop-anything-<версия>.zip` со [страницы релиза](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest),
распакуйте, закройте игру и запустите `install.cmd`. Удаление: `uninstall.cmd`. BepInEx и COTL API
уже лежат в архиве, другие их версии не добавляйте.

**Обновление:** скачайте новый установщик и снова нажмите «Установить». Обновляться должны оба.

**Если обновилась игра:** мод может перестать работать до выхода новой версии. Если игра падает или
пропал пункт онлайн-игры, удалите мод и проверьте [релизы](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases).
