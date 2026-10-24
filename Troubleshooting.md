# Troubleshooting

## Windows blocks the installer

It is unsigned: **More info → Run anyway**. See [Unsigned installer](Unsigned-installer).

## The antivirus deletes a file

Mod loaders put a `winhttp.dll` next to the game so that the game loads BepInEx; some antivirus
programs flag that pattern. Check the file against the release page (see
[Unsigned installer](Unsigned-installer#check-that-your-file-is-the-published-one)), then allow the game
folder in your antivirus and install again.

## There is no "Open Online" in the pause menu

- Is the mod installed? `BepInEx` must be in the game folder, and `BepInEx\LogOutput.log` must mention
  `Cult of the Lamb Multiplayer Mod`.
- Online play opens only **after the prologue**.
- Did Steam update the game? The mod is made for **1.5.26**. See [Installation → After a game update](Installation#after-a-game-update).

## The friend can't join

- **Same mod version** on both PCs.
- The **Steam overlay** must be on (Steam → Settings → In Game), invites go through it.
- The friend accepts the invite **from the main menu**.
- VPNs and NAT don't matter: the connection goes through Steam's relays, no ports to open.

## In the dungeon we are in different runs

The **host enters first**, then the friend goes through **the same door within 10 minutes**. Leave
the dungeon and try again in that order.

## Lag

The icon top right shows what is wrong: bars = ping, packets = loss, cable = no answer. Wi-Fi and
busy downloads make it worse; a cable helps most.

## Reporting a bug

[Open an issue](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/issues/new) with:
- the mod version, and who saw it (host or friend);
- what you did and what happened;
- `BepInEx\LogOutput.log` from the game folder of **both** players (attach the files);
- a screenshot, if you can.

---

## По-русски

**Windows блокирует установщик.** У него нет подписи: **Подробнее → Выполнить в любом случае**.
Подробно: [Неподписанный установщик](Unsigned-installer#по-русски).

**Антивирус удаляет файл.** Загрузчики модов кладут рядом с игрой `winhttp.dll`, чтобы игра загрузила
BepInEx, и некоторые антивирусы на это реагируют. Сверьте файл со страницей релиза, добавьте папку игры
в исключения антивируса и установите мод заново.

**В меню паузы нет «Онлайн игры».**
- Мод установлен? В папке игры должна быть папка `BepInEx`, а в `BepInEx\LogOutput.log` строка
  `Cult of the Lamb Multiplayer Mod`.
- Онлайн-игра открывается только **после пролога**.
- Steam обновил игру? Мод сделан для версии **1.5.26**.

**Друг не может подключиться.**
- **Одинаковая версия мода** у обоих.
- Включён **оверлей Steam** (Steam → Настройки → В игре), приглашения идут через него.
- Друг принимает приглашение **из главного меню**.
- VPN и NAT не мешают: связь идёт через серверы Steam, порты открывать не нужно.

**В подземелье разные забеги.** **Хост заходит первым**, друг идёт **через ту же дверь в течение
10 минут**. Выйдите из подземелья и зайдите заново в этом порядке.

**Лагает.** Значок в правом верхнем углу подскажет причину: палочки — пинг, пакеты — потери, кабель —
нет ответа. Wi-Fi и загрузки в фоне ухудшают связь, сильнее всего помогает кабель.

**Сообщить об ошибке:** [создайте issue](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/issues/new)
и укажите версию мода, кто видел ошибку (хост или друг), что делали и что случилось. Приложите
`BepInEx\LogOutput.log` из папки игры **обоих** игроков и, если можно, скриншот.
