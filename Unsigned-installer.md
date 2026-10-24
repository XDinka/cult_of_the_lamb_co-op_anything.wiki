<p align="center"><img alt="" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/divider.png" width="380"></p>

# Is it safe?

**Short answer: yes.** Windows warns you only because the installer has no digital signature, not
because anything is wrong with it.

## What you'll see

A blue window: **"Windows protected your PC"** and **"Unknown publisher"**.

👉 Click **More info**, then **Run anyway**.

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

<p align="center"><img alt="" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/divider.png" width="380"></p>

<p align="center"><img alt="По-русски" src="https://raw.githubusercontent.com/XDinka/cult_of_the_lamb_co-op_anything/main/Media/readme/title-russian.png" width="760"></p>

## По-русски

**Коротко: да, это безопасно.** Windows предупреждает только потому, что у установщика нет цифровой
подписи, а не потому, что с ним что-то не так.

**Что вы увидите:** синее окно **«Система Windows защитила ваш компьютер»** и **«Неизвестный издатель»**.
👉 Нажмите **Подробнее**, затем **Выполнить в любом случае**.

**Почему Windows предупреждает.** Цифровая подпись — это как печать, которая говорит, *кто* сделал
программу. За неё каждый год платят специальной компании. Это бесплатный фанатский проект, поэтому
печати нет. Windows предупреждает о **любой** новой программе без печати, что бы в ней ни было.
**Предупреждение не значит, что Windows нашла вирус.** Она просто не знает, кто сделал файл.

**Почему можно доверять:**
- 📖 **Открытый код.** Весь код мода, включая установщик, открыт, его может прочитать любой:
  [репозиторий](https://github.com/XDinka/cult_of_the_lamb_co-op_anything).
- 📁 **Трогает только папку игры.** Кладёт мод в папку игры и сохраняет копию каждого заменённого
  файла. **«Удалить мод»** возвращает всё как было. Больше на компьютере ничего не меняется.
- 🏠 **Одно официальное место.** Скачивайте только со [страницы релизов](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest).
  Копия, перезалитая на форум или в Discord, может оказаться чем угодно.

<details>
<summary><b>🔍 Проверить файл самому (2 минуты)</b></summary>

На странице релиза рядом с каждым файлом написан код **sha256** — отпечаток файла. Если отпечаток
вашего файла совпадает, это ровно тот файл, что опубликован.

1. Нажмите **Пуск**, введите `PowerShell` и откройте его.
2. Вставьте эту строку и нажмите **Enter**:
   ```powershell
   Get-FileHash "$env:USERPROFILE\Downloads\CotlCoopInstaller.exe"
   ```
3. Сравните длинный код после `Hash` с sha256 у `CotlCoopInstaller.exe` на
   [странице релиза](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest).
   Совпадает — всё хорошо. Не совпадает — удалите файл и скачайте заново с этой страницы.

Этот код можно также поискать на [VirusTotal](https://www.virustotal.com/gui/home/search): там видно,
что о файле думают десятки антивирусов.

</details>

<details>
<summary><b>📦 Не хотите запускать exe?</b></summary>

Скачайте `.zip` со [страницы релиза](https://github.com/XDinka/cult_of_the_lamb_co-op_anything/releases/latest),
распакуйте и запустите `install.cmd`. Это обычный текстовый файл: сначала можно открыть его в Блокноте
и посмотреть, что он делает. `uninstall.cmd` удаляет мод.

</details>
