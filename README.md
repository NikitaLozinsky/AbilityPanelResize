<a name="top"></a>
<h1 align="center">Ability Panel Resize</h1>

<p align="center">
  <b>Resizable and scrollable ability panel for Wrath of the Righteous</b><br>
  <b>Растягиваемая и прокручиваемая панель способностей для Wrath of the Righteous</b><br>
  <i>Pathfinder: Wrath of the Righteous · PC · Unity Mod Manager · Harmony</i>
</p>

<p align="center">
  <a href="https://github.com/NikitaLozinsky/AbilityPanelResize/actions/workflows/offline.yml"><img src="https://github.com/NikitaLozinsky/AbilityPanelResize/actions/workflows/offline.yml/badge.svg?branch=main" alt="Offline checks"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3F826B?style=flat-square" alt="MIT"></a>
  <a href="https://github.com/NikitaLozinsky/AbilityPanelResize/releases/tag/v0.1.7"><img src="https://img.shields.io/badge/Release-v0.1.7-C69A54?style=flat-square" alt="Release v0.1.7"></a>
  <a href="https://www.nexusmods.com/pathfinderwrathoftherighteous/mods/1169"><img src="https://img.shields.io/badge/Nexus_Mods-1169-DA8E35?style=flat-square" alt="Nexus Mods"></a>
  <a href="https://github.com/NikitaLozinsky/AbilityPanelResize/stargazers"><img src="https://img.shields.io/github/stars/NikitaLozinsky/AbilityPanelResize?style=flat-square&color=C69A54" alt="GitHub stars"></a>
  <a href="https://github.com/NikitaLozinsky/AbilityPanelResize/issues"><img src="https://img.shields.io/github/issues/NikitaLozinsky/AbilityPanelResize?style=flat-square&color=C69A54" alt="GitHub issues"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/C%23%20%2F%20.NET%204.7.2-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C# and .NET 4.7.2">
  <img src="https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white" alt="Unity">
  <img src="https://img.shields.io/badge/UMM%200.32.4%2B%20%2F%20Harmony-704827?style=flat-square" alt="Unity Mod Manager and Harmony">
  <img src="https://img.shields.io/badge/Locales-EN%20%2F%20RU-3F826B?style=flat-square" alt="English and Russian">
</p>

<p align="center">
  <a href="#english"><b>English</b></a> ·
  <a href="#русский"><b>Русский</b></a> ·
  <a href="#architecture"><b>Architecture</b></a> ·
  <a href="#архитектура"><b>Архитектура</b></a> ·
  <a href="#installation"><b>Installation</b></a> ·
  <a href="#установка"><b>Установка</b></a> ·
  <a href="ROADMAP.md"><b>Roadmap / План</b></a> ·
  <a href="tasks/README.md"><b>Tasks / Задачи</b></a>
</p>

<p align="center">
  <img src="AbilityPanelResize/Assets/prev.jpg" alt="Ability Panel Resize in Wrath of the Righteous · Панель способностей в игре" width="900">
</p>

---

## English

**Ability Panel Resize** is a Unity Mod Manager + Harmony mod for **Pathfinder: Wrath of the Righteous** that makes the PC ability bar (`ActionBarGroupType.Ability`) resizable with the mouse and scrollable, while saving per-character panel dimensions outside game saves. The spell and item panels keep their original layout.

### Features

| Area | Available functionality |
|---|---|
| Resizable panel | Drag left/right edges symmetrically, top edge segments around the collapse button, or the upper-right corner. |
| Scrollable grid | Wraps the ability slots in a `ScrollRect` with mouse wheel support, stencil masking (`Mask` + `RectMask2D`), and a styled vertical scrollbar. |
| Per-character persistence | Saves individual panel sizes per `CharacterId` (plus a shared fallback) in `Settings.xml` without touching save files. |
| Live toggle & restore | Enable/disable resizing on the fly from UMM settings (`Ctrl+F10`) via `PanelSwitch` without restarting the game. |
| Convert popup & selection sync | Keeps `ActionBarConvertedView` popups visible outside the clip mask and syncs single-unit model clicks to inventory/character sheets. |
| Localization & diagnostics | Full `enGB` / `ruRU` localization (`Localization.json`) and built-in geometry/cursor/structure probes (`Ctrl+Alt+S`, `Ctrl+Alt+C`). |

### Controls

| To change | Mouse action |
|---|---|
| Width | Drag either side. Both sides move equally. |
| Height | Drag the top edge on either side of the collapse button. The bottom stays in place. |
| Both dimensions | Drag the **upper-right corner**. |
| Visible rows | Use the mouse wheel over the panel or drag the scrollbar when available. |

### Architecture

```mermaid
flowchart TB
    UMM["Unity Mod Manager · Main"] --> HARMONY["Harmony Patches"]
    HARMONY --> BUILD["AbilityPanelBuildPatch"]
    HARMONY --> REFRESH["Refresh & Visibility Patches"]
    HARMONY --> POPUP["Convert Popup & Empty Slots Patches"]
    HARMONY --> SYNC["SelectionSyncPatch"]
    subgraph UI["Patched Ability Panel Hierarchy"]
        BUILD --> ADAPTER["ResizeElementAdapter"]
        ADAPTER --> HANDLES["PanelResizeHandle · 5 edge/corner zones"]
        ADAPTER --> VIEWPORT["ViewportMask · ScrollRect + Content"]
        ADAPTER --> SCROLLBAR["AbilityScrollbar"]
        ADAPTER --> HEADER["HeaderInsetTracker"]
    end
    subgraph STORE["Settings & Localization"]
        ADAPTER --> SETTINGS["Settings.xml · per-character sizes"]
        UMM --> LOC["Localization.json · EN / RU"]
    end
    classDef entry fill:#23434c,stroke:#73b1c4,color:#fff
    classDef store fill:#275343,stroke:#84bf9e,color:#fff
    classDef runtime fill:#704827,stroke:#deb175,color:#fff
    class UMM,HARMONY,BUILD,REFRESH,POPUP,SYNC entry
    class SETTINGS,LOC store
    class ADAPTER,HANDLES,VIEWPORT,SCROLLBAR,HEADER runtime
```

### Installation

1. Install [Unity Mod Manager](https://www.nexusmods.com/site/mods/21) **0.32.4 or later** for Wrath of the Righteous.
2. Download **AbilityPanelResize.zip** from [GitHub Releases](https://github.com/NikitaLozinsky/AbilityPanelResize/releases/latest) or [Nexus Mods](https://www.nexusmods.com/pathfinderwrathoftherighteous/mods/1169). For the **GitHub v0.1.7** archive, use the manual steps below; for a clean archive, drag the ZIP onto the **Mods** tab in UMM.
3. Start the game, select a character, and open the abilities panel. Press **Ctrl+F10** to open UMM and expand **Ability Panel Resize**.

> **Manual installation for GitHub v0.1.7**
>
> Copy only `AbilityPanelResize.dll`, `Info.json`, and `Localization.json` into `Mods/AbilityPanelResize/` under the game folder. Skip the bundled `Settings.xml` to preserve your own settings or start with the defaults.

### Settings and troubleshooting

- **Remember panel size between sessions** stores the last size for each character in `Settings.xml`. A new character uses the last shared size if available. **Reset size to defaults** clears all character sizes.
- To restore the original panel immediately, turn off **Make the ability panel resizable and scrollable** in the mod settings. Single-hero model click synchronization can remain enabled independently.
- If the panel looks empty, toggle **Clip icons at the window edge**. If resizing stops early, raise the width/height limits. Icon alignment, wheel speed, and grab zone thickness are configurable in the same menu.

### Build from source

Requires Windows, .NET SDK (`net472`), and `WOTR_PATH` pointing to your Wrath of the Righteous installation. The `DeployMod` target copies `AbilityPanelResize.dll`, `Info.json`, and `Localization.json` to `$(WOTR_PATH)\Mods\AbilityPanelResize`.

```powershell
dotnet build AbilityPanelResize.sln -c Release
```

### Verification and documentation

[MIT](LICENSE) · `DeCopiDoge1966` · [Verification log](docs/LOG.md) · [Development roadmap](ROADMAP.md) · [Task cards](tasks/README.md)

[Back to top](#top) · [Русский](#русский)

---

## Русский

**Ability Panel Resize** — мод для **Pathfinder: Wrath of the Righteous** (Unity Mod Manager + Harmony), который делает панель способностей (`ActionBarGroupType.Ability`) растягиваемой мышью и прокручиваемой, сохраняя индивидуальные размеры для каждого героя вне файлов сохранения. Окна заклинаний и предметов сохраняют штатную компоновку.

### Возможности

| Область | Что доступно |
|---|---|
| Изменение размера | Симметричное растягивание за левый и правый края, верхние сегменты вокруг кнопки сворачивания и правый верхний угол. |
| Прокрутка сетки | Оборачивает слоты способностей в `ScrollRect` с колесом мыши, трафаретной маской (`Mask` + `RectMask2D`) и вертикальным скроллбаром. |
| Память на каждого героя | Сохраняет размеры панели по `CharacterId` (и последний общий размер) в `Settings.xml` без изменения сохранений. |
| Переключение на лету | Включение и откат к штатной панели из настроек UMM (`Ctrl+F10`) через `PanelSwitch` без перезапуска игры. |
| Подменю и выбор героя | Выводит подменю вариантов (`ActionBarConvertedView`) из-под маски и синхронизирует выбор героя по клику на модель с инвентарём и листом персонажа. |
| Локализация и диагностика | Полная локализация `ruRU` / `enGB` (`Localization.json`) и встроенные пробы геометрии/курсора/иерархии (`Ctrl+Alt+S`, `Ctrl+Alt+C`). |

### Управление

| Что изменить | Действие мышью |
|---|---|
| Ширину | Тяните за левый или правый край. Обе стороны раздвигаются симметрично. |
| Высоту | Тяните за верхнюю грань по любую сторону от кнопки сворачивания. Нижняя граница останется на месте. |
| Оба размера | Тяните за **правый верхний угол**. |
| Видимые ряды | Крутите колесо над панелью или перетащите бегунок, если он появился. |

### Архитектура

```mermaid
flowchart TB
    UMM["Unity Mod Manager · Main"] --> HARMONY["Патчи Harmony"]
    HARMONY --> BUILD["AbilityPanelBuildPatch"]
    HARMONY --> REFRESH["Патчи обновления и видимости"]
    HARMONY --> POPUP["Патчи меню конверсии и пустых слотов"]
    HARMONY --> SYNC["SelectionSyncPatch"]
    subgraph UI["Иерархия изменённой панели способностей"]
        BUILD --> ADAPTER["ResizeElementAdapter"]
        ADAPTER --> HANDLES["PanelResizeHandle · 5 зон граней и угла"]
        ADAPTER --> VIEWPORT["ViewportMask · ScrollRect + Content"]
        ADAPTER --> SCROLLBAR["AbilityScrollbar"]
        ADAPTER --> HEADER["HeaderInsetTracker"]
    end
    subgraph STORE["Настройки и локализация"]
        ADAPTER --> SETTINGS["Settings.xml · размеры по героям"]
        UMM --> LOC["Localization.json · RU / EN"]
    end
    classDef entry fill:#23434c,stroke:#73b1c4,color:#fff
    classDef store fill:#275343,stroke:#84bf9e,color:#fff
    classDef runtime fill:#704827,stroke:#deb175,color:#fff
    class UMM,HARMONY,BUILD,REFRESH,POPUP,SYNC entry
    class SETTINGS,LOC store
    class ADAPTER,HANDLES,VIEWPORT,SCROLLBAR,HEADER runtime
```

### Установка

1. Установите [Unity Mod Manager](https://www.nexusmods.com/site/mods/21) **версии 0.32.4 или новее** для Wrath of the Righteous.
2. Скачайте **AbilityPanelResize.zip** с [GitHub Releases](https://github.com/NikitaLozinsky/AbilityPanelResize/releases/latest) или [Nexus Mods](https://www.nexusmods.com/pathfinderwrathoftherighteous/mods/1169). Версию **0.1.7 с GitHub** установите вручную по инструкции ниже; архив без настроек можно перетащить на вкладку **Mods** в UMM.
3. Запустите игру, выберите героя и откройте панель способностей. Чтобы изменить настройки, нажмите **Ctrl+F10** и раскройте **Ability Panel Resize**.

> **Ручная установка версии 0.1.7 с GitHub**
>
> Скопируйте только `AbilityPanelResize.dll`, `Info.json` и `Localization.json` в `Mods/AbilityPanelResize/` в каталоге игры. Пропустите `Settings.xml` из архива, чтобы сохранить свои настройки или начать со стандартных значений.

### Настройки и решение проблем

- **Запоминать размер между сессиями** сохраняет размеры каждого героя в `Settings.xml` мода. Герой без своей записи получает последний общий размер, если он есть. Сброс очищает размеры **всех** героев.
- Чтобы сразу вернуть исходную панель, снимите галочку **«Растягивать и прокручивать панель способностей»** в настройках мода. Синхронизацию выбора героя по клику на модель можно оставить включённой отдельно.
- Если панель пустая, отключите **«Обрезать иконки по краю окна»**. Если окно перестало растягиваться, увеличьте предел ширины или высоты. Там же настраиваются центровка иконок, скорость прокрутки и толщина зоны захвата.

### Сборка из исходников

Требуются Windows, .NET SDK (`net472`) и переменная окружения `WOTR_PATH` с путём к установленной игре. Цель `DeployMod` автоматически копирует `AbilityPanelResize.dll`, `Info.json` и `Localization.json` в `$(WOTR_PATH)\Mods\AbilityPanelResize`.

```powershell
dotnet build AbilityPanelResize.sln -c Release
```

### Проверка и документация

[MIT](LICENSE) · `DeCopiDoge1966` · [Журнал проверок](docs/LOG.md) · [План разработки](ROADMAP.md) · [Карточки задач](tasks/README.md)

[К началу](#top) · [English](#english)
