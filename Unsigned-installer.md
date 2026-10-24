# Unsigned installer

`CotlCoopInstaller.exe` has no digital signature. This page says what that means, how to check that
your download is genuine, and how to install the mod without the exe at all.

## What you will see

When you start the installer, Windows SmartScreen may show:

> **Windows protected your PC**
> Microsoft Defender SmartScreen prevented an unrecognized app from starting.
> Publisher: Unknown publisher

Click **More info**, then **Run anyway**. Your browser may also say the file "isn't commonly
downloaded"; choose **Keep**.

## Why there is no signature

A signature tells Windows *who* published a file. Getting one means buying a code signing
certificate from a certificate authority, every year, and proving who you are. This is a free fan
project, so the installer is not signed. SmartScreen warns about every new unsigned file until enough
people have run it, whatever is inside.

**The warning does not mean Windows found anything bad.** It only means it does not know the publisher.

## Why it is safe to run

- **Open source.** All of the mod's code, the installer's included, is public under the MIT license:
  [github.com/XDinka/cult_of_the_lamb_co-op_anything](https://github.com/XDinka/cult_of_the_lamb_co-op_anything)
  (the installer is in [`installer/`](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/tree/main/installer)).
- **What it does.** It finds Cult of the Lamb in your Steam library, backs up the files it replaces,
  and copies in [BepInEx 5.4.23.5](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.5),
  [COTL API 0.3.4](https://github.com/xhayper/COTL_API/releases/tag/v0.3.4) and the mod.
  **Remove mod** puts the backups back. It writes nothing outside the game folder (it only reads where Steam keeps its libraries).
- **Only from the official page.** Download it from the
  [Releases page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest) and
  nowhere else. A copy from a forum, a Discord re-upload or a mirror can be anything.

## Check that your file is the published one

GitHub shows a **sha256** checksum next to every file on the release page. Compute the checksum of
your download and compare:

1. Open PowerShell (Start → type `PowerShell`).
2. Run (change the path if you saved the file elsewhere):
   ```powershell
   Get-FileHash "$env:USERPROFILE\Downloads\CotlCoopInstaller.exe" -Algorithm SHA256
   ```
3. The `Hash` it prints must be the same as the sha256 shown for `CotlCoopInstaller.exe` on the
   [release page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest).
   If it differs, delete the file and download it again from that page.

You can also paste the checksum into [VirusTotal](https://www.virustotal.com/gui/home/search) to see
what dozens of antivirus engines say about it.

## Install without the exe

Prefer not to run an unsigned exe? Use the release zip instead:

1. Download `cotl-coop-anything-<version>.zip` from the
   [release page](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest).
2. Extract it and run `install.cmd` (it is a plain text script: open it in Notepad first to see what it does).
3. `uninstall.cmd` removes the mod.

Or build everything from source yourself: see [For developers](For-developers).

---

## По-русски

У `CotlCoopInstaller.exe` нет цифровой подписи. Ниже: что это значит, как проверить файл и как
поставить мод вообще без exe.

**Что вы увидите.** Windows SmartScreen может показать «Система Windows защитила ваш компьютер» и
«Издатель: неизвестный издатель». Нажмите **Подробнее**, затем **Выполнить в любом случае**. Браузер
может написать, что файл «скачивают редко», выберите **Сохранить**.

**Почему нет подписи.** Подпись сообщает Windows, *кто* выпустил файл. Для неё нужно каждый год
покупать сертификат у удостоверяющего центра и подтверждать личность. Это бесплатный фанатский проект,
поэтому установщик не подписан. SmartScreen предупреждает о любом новом неподписанном файле, пока его
не запустит достаточно людей, независимо от содержимого. **Предупреждение не значит, что Windows
нашла что-то плохое**, она просто не знает издателя.

**Почему это безопасно.**
- Весь код мода, включая установщик, открыт под лицензией MIT:
  [репозиторий](https://github.com/XDinka/cult_of_the_lamb_co-op_anything), установщик в папке
  [`installer/`](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/tree/main/installer).
- Установщик находит Cult of the Lamb в библиотеке Steam, сохраняет копии заменяемых файлов и кладёт
  BepInEx 5.4.23.5, COTL API 0.3.4 и сам мод. Кнопка **«Удалить мод»** возвращает копии на место.
  За пределами папки игры он ничего не записывает (только читает, где Steam хранит библиотеки).
- Скачивайте только со [страницы релизов](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest).
  Копия с форума, из Discord или с зеркала может оказаться чем угодно.

**Как проверить файл.** На странице релиза рядом с каждым файлом GitHub показывает контрольную сумму
**sha256**. Посчитайте её у скачанного файла в PowerShell:
```powershell
Get-FileHash "$env:USERPROFILE\Downloads\CotlCoopInstaller.exe" -Algorithm SHA256
```
Строка `Hash` должна совпасть с sha256 у `CotlCoopInstaller.exe` на странице релиза. Если не совпадает,
удалите файл и скачайте заново с этой страницы. Сумму можно также вставить в
[VirusTotal](https://www.virustotal.com/gui/home/search) и посмотреть, что скажут десятки антивирусов.

**Без exe.** Скачайте `cotl-coop-anything-<версия>.zip` со страницы релиза, распакуйте и запустите
`install.cmd`. Это обычный текстовый скрипт, его можно сначала открыть в Блокноте. `uninstall.cmd`
удаляет мод. Или соберите всё сами из исходников: [For developers](For-developers).
