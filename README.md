# 🛡️ PathsParser-GUI

> A fast Windows tool that takes a list of file paths (e.g. paths recovered from a memory dump) and, for each one, tells you: **does it still exist**, **is it digitally signed**, and **does it match a YARA cheat/malware heuristic**.
>
> Быстрый инструмент для Windows: берёт список путей к файлам (например, извлечённых из дампа памяти) и для каждого показывает — **существует ли файл**, **подписан ли он цифровой подписью** и **срабатывает ли на нём YARA-эвристика чита/малвари**.

---

## 🇬🇧 English

###  What it does

1.  **Loads paths** from text files — `search results.txt`, `paths.txt`, `p.txt` (from `C:\` and next to the `.exe`), any other `.txt` next to the exe, plus files you add manually with **➕**. Each line that contains a `X:\...` path is parsed.
2.  **For every file it reports:**
   -  **Status** — Present / Deleted / Directory / Not MZ
   -  **Signature** — Signed / Not signed / Cheat Signature / Fake Signature
   -  **YARA** — which detection rule(s) matched (shown as coloured badges)
   -  **Replaces** — optional replacement-artifact detection
3.    **YARA scanning is always on** — built-in ("our") rules **plus** any custom `*.yar` file you drop next to the exe.

### 🚦 Status column

| Status | Meaning |
|---|---|
| 🟢 **Present** | File exists on disk |
| 🔴 **Deleted** | Path was referenced but the file is gone |
| 🔵 **Directory** | Path is a folder |
| 🟡 **Not MZ** | Exists but is **not** a PE executable (no `MZ` header) |

### ✍️ Signature column

| Value | Meaning |
|---|---|
| 🟢 **Signed** | Valid Authenticode / catalog signature |
| 🔴 **Not signed** | No valid signature |
| ⛔ **Cheat Signature** | Signed by a publisher known for cheats (Manthe Industries, Slinkware, Amstion, …) |
| 🟠 **Fake Signature** | Cert is present in a **local** store (self-installed trust) — a classic fake-trust trick |



###  YARA rules — what each letter means

Every hit is shown as a colour-coded badge. Badge colour = rule category:

| Badge | Rule | 🎯 Detects |
|---|---|---|
| 🟠 | **A** | **Clickers** — strings like `clicker`, `autoclick`, `clicking`, `double_click`, `Jitter Click`, `Butterfly Click`, `String Cleaner` |
| 🟠 | **A2** | **Native autoclicker** — non-.NET PE that imports `user32!mouse_event` **and** `GetAsyncKeyState` |
| 🟠 | **A3** | **.NET autoclicker** — managed PE that P/Invokes `mouse_event` + `GetAsyncKeyState` |
| 🟣 | **B** | **Native packers/protectors** by section name — `.vmp*`, `Themida`, `UPX*`, `.enigma*`, `.aspack`, `.MPRESS*`, `.petite`, … |
| 🟣 | **B2** | **Protector marker strings** — `VMProtect`, `The Enigma Protector`, `Obsidium`, `Themida`, `ExeStealth` |
| 🔵 | **C** | **.NET obfuscators** — ConfuserEx, .NET Reactor, Eazfuscator.NET, SmartAssembly, Babel, Agile.NET, Goliath, Dotfuscator, NETGuard, Skater |
| 🔵 | **D** | **.NET packers/embedders** — Costura/Fody, Reactor.NET, DNGuard, .NETSHRINK |
| 🟢 | **E** | **Compiled Python** — PyInstaller / py2exe markers (`_MEIPASS`, `PyInstaller`, `PYZ-00.pyz`, `python3.dll`, `pyiboot01_bootstrap`) |
| 🟣 | **F** | **Packed native EXE (heuristic)** — non-.NET, not a DLL, ≤3 imports, ≤5 sections, entropy ≥ 7.5 |
| 🔴 | **sA** | **Specific known cheats** — exact strings for Exodus, Slinky, Vape, UNICORN, UwU, Breeze, dream-injector, Monolith, Sapphire, Kangaroo, … |


Fallback rules `clickers_fb` / `cheats_fb` (🟠/🔴) are compiled instead of A/sA if the `pe` module ever fails to load.



### 🎛️ Filters (results view)

`Unsigned only` · `Show Deleted` · `Show Not MZ` · `Replaced` *(shown only if you scanned for replaces)*. Nothing checked = show everything; search box filters by path / signature / rule name.






## 🇷🇺 Русский

###  Что делает

1.  **Загружает пути** из текстовых файлов — `search results.txt`, `paths.txt`, `p.txt` (из `C:\` и рядом с `.exe`), любые другие `.txt` рядом с exe, а также файлы, добавленные вручную кнопкой **➕**. Разбирается каждая строка, содержащая путь вида `X:\...`.
2.  **По каждому файлу показывает:**
   -  **Status** — есть / удалён / папка / не PE
   -  **Signature** — подпись
   -  **YARA** — какие правила сработали (цветные бейджи)
   -  **Replaces** — опциональный поиск артефактов подмены
3.  **YARA-сканирование всегда включено** — встроенные («наши») правила **плюс** любой ваш `*.yar`, положенный рядом с exe.

###  Колонка Status

| Статус | Значение |
|---|---|
| 🟢 **Present** | Файл существует на диске |
| 🔴 **Deleted** | Путь упоминался, но файла уже нет |
| 🔵 **Directory** | Путь — это папка |
| 🟡 **Not MZ** | Существует, но **не** PE-исполняемый (нет заголовка `MZ`) |

###  Колонка Signature

| Значение | Смысл |
|---|---|
| 🟢 **Signed** | Действительная подпись Authenticode / каталога |
| 🔴 **Not signed** | Действительной подписи нет |
| ⛔ **Cheat Signature** | Подписано издателем, известным по читам (Manthe Industries, Slinkware, Amstion, …) |
| 🟠 **Fake Signature** | Сертификат лежит в **локальном** хранилище (само-установленное доверие) — классический трюк с фейковым доверием |



###  Правила YARA — что значит каждая буква

Каждое срабатывание показывается цветным бейджем. Цвет = категория правила:

| Бейдж | Правило |  Что ловит |
|---|---|---|
| 🟠 | **A** | **Кликеры** — строки `clicker`, `autoclick`, `clicking`, `double_click`, `Jitter Click`, `Butterfly Click`, `String Cleaner` |
| 🟠 | **A2** | **Нативный автокликер** — не-.NET PE, импортирующий `user32!mouse_event` **и** `GetAsyncKeyState` |
| 🟠 | **A3** | **.NET-автокликер** — управляемый PE с P/Invoke `mouse_event` + `GetAsyncKeyState` |
| 🟣 | **B** | **Нативные пакеры/протекторы** по имени секции — `.vmp*`, `Themida`, `UPX*`, `.enigma*`, `.aspack`, `.MPRESS*`, `.petite`, … |
| 🟣 | **B2** | **Строки-маркеры протекторов** — `VMProtect`, `The Enigma Protector`, `Obsidium`, `Themida`, `ExeStealth` |
| 🔵 | **C** | **.NET-обфускаторы** — ConfuserEx, .NET Reactor, Eazfuscator.NET, SmartAssembly, Babel, Agile.NET, Goliath, Dotfuscator, NETGuard, Skater |
| 🔵 | **D** | **.NET-пакеры/эмбеддеры** — Costura/Fody, Reactor.NET, DNGuard, .NETSHRINK |
| 🟢 | **E** | **Скомпилированный Python** — маркеры PyInstaller / py2exe (`_MEIPASS`, `PyInstaller`, `PYZ-00.pyz`, `python3.dll`, `pyiboot01_bootstrap`) |
| 🟣 | **F** | **Упакованный нативный EXE (эвристика)** — не-.NET, не DLL, ≤3 импортов, ≤5 секций, энтропия ≥ 7.5 |
| 🔴 | **sA** | **Конкретные известные читы** — точные строки Exodus, Slinky, Vape, UNICORN, UwU, Breeze, dream-injector, Monolith, Sapphire, Kangaroo, … |
| ⚪ | *(custom)* | Любое правило из вашего собственного `*.yar` |

Запасные правила `clickers_fb` / `cheats_fb` (🟠/🔴) компилируются вместо A/sA, если модуль `pe` вдруг не загрузится.



### 🎛️ Фильтры (экран результатов)

`Unsigned only` · `Show Deleted` · `Show Not MZ` · `Replaced` *(показывается только если сканировали replaces)*. Ничего не отмечено = показывать всё; поле поиска фильтрует по пути / подписи / имени правила.

## 🎨 Badge colour legend / Легенда цветов бейджей

| Colour / Цвет | Category / Категория |
|---|---|
| 🔴 Red / Красный | Specific cheat / Конкретный чит (`sA`, `cheats_fb`) |
| 🟠 Orange / Оранжевый | Clicker / Кликер (`A`, `A2`, `A3`, `clickers_fb`) |
| 🟣 Purple / Фиолетовый | Packer / protector / Пакер-протектор (`B`, `B2`, `F`) |
| 🔵 Blue / Синий | .NET obfuscator / .NET-обфускатор (`C`, `D`) |
| 🟢 Teal / Бирюзовый | Compiled Python / Скомпилированный Python (`E`) |
| ⚪ Gray / Серый | Custom `.yar` / Пользовательское правило |

---


