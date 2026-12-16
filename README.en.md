# RaidPad 1.5.0

## New in 1.5.0

In Quests, open **All objective data** to browse the nested fields from the API. Parameter badges appear below each objective. Numbers in the shared checklist refer to the related objectives. Select an image to enlarge it or an item name to compare offers and barter requirements. Long lists support search in English and Russian.

The estimate uses the lowest known price for each required entry and one choice per alternative group. It excludes quest-locked purchases, barter and optional entries. Missing prices make the total partial. Checklist marks are saved separately from quest progress for each profile and mode.

## New in 1.4.1

16 Mechanic quests now include a materials checklist. Select an image to enlarge it or an item name to compare prices and barters. Checks are saved locally and do not change quest progress. Estimates use cash offers excluding quest-locked purchases. Check trader loyalty and FIR requirements. Trader prices and barters come from the bundled snapshot. Flea prices update with the catalog.

## New in 1.4.0

**Flea Market → Inventory (Grid)**. Choose a size, search for an item and press Enter. Drag items to move them, press R to rotate or Delete to remove. A red border marks the lowest proceeds per slot. Yellow labels flag items needed for progress. Clearing the grid only affects RaidPad.

With OCR enabled, a recognized inventory screenshot replaces the layout. Items are packed automatically without reproducing their screen positions. A counter shows how many did not fit. Each profile and mode keeps a separate grid until the app exits.

Gunsmith cards now highlight the current quest and show series progress.

## New in 1.3.0

Quest markers count unique objectives. Hover for the quest title, click for the full list and choose “Open in Quests →” to focus the relevant objective. Close the card with the cross, an outside click or Esc.

## New in 1.1.0

- **Flea Market → Raid Bag.** Take an in-game screenshot with your backpack or stash open. Bind your mouse button to the in-game screenshot action if desired. OCR defaults to on. A successful scan replaces the current profile and mode's list. Each visible label counts once. Correct stack quantities and missed items manually. Bags last until exit.
- **Player profile → PMC skills.** Adjust eight skills or take an in-game screenshot of Skills with zero coordinates. Install the Windows OCR component for the selected language.
- **Hideout.** Set module levels to calculate remaining materials through maximum levels alongside active FIR requirements. Select a module or craft and set a timer. The optional construction adjustment per management level defaults to 0%. Override the remaining duration when needed. Timers persist across restarts. Keep RaidPad running for timely notifications. Mark completed upgrades manually.
- **Map → Open on phone.** The QR session also shows the current bag and timers. Stop sharing after use. The loot layer defaults to off. Example container contents and nearby locks are estimates.


[Русский](README.md) · **English** · [First public release](RELEASE_NOTES.md#english)

RaidPad is an unofficial **Escape from Tarkov** companion for **Windows 11 x64**. Plan a raid around your active objectives, follow the map on your phone, and check which loot to keep for quests. Each player has separate PvP and PvE journals.

[Install](#install) · [Phone map](#phone) · [Desktop map](#map) · [Quests and FIR](#quests) · [Flea market](#market) · [Troubleshooting](#help)

The app interface is in Russian. This guide includes the Russian button labels so you can follow along.

> [!IMPORTANT]
> **RaidPad deletes new in-game PNGs after successful processing by default.** To keep screenshots, open **Квесты → F9** (Quests → current hotkey) before your first raid. Clear **Удалять скриншот игры после обработки** (Delete screenshot after processing) and click **Назначить** (Assign). RaidPad keeps the latest file already present when it starts or when you select a folder.

<a id="install"></a>
## Installation and first run

The `release` directory contains both Windows builds and the checksum file. Choose one executable.

| File | How to use it |
| --- | --- |
| `RaidPad_1.5.0_x64-setup.exe` | Run the installer for your current Windows user. |
| `RaidPad_1.5.0_x64-portable.exe` | Save it in its own writable folder and run it directly. Keep the `-portable` suffix in the filename. |
| `SHA256-1.5.0.txt` | Compare the hash of your download with the line matching its filename. |

Both builds require [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Neither executable is digitally signed. To verify a download, open PowerShell in your download folder and run the matching command.

```powershell
Get-FileHash .\RaidPad_1.5.0_x64-setup.exe -Algorithm SHA256
Get-FileHash .\RaidPad_1.5.0_x64-portable.exe -Algorithm SHA256
```

1. Close any other running copies of RaidPad. Choose **PvP** or **PvE**, open **Квесты** (Quests), and select your profile.
2. RaidPad checks BSG and Steam installations. Open **Квесты → Импорт из логов** (Import from logs) to verify the folder. You can select the game root, `build`, or `Logs`. Set a wipe date to include sessions from that day onward. Leave it blank for the full available history.
3. Check the screenshot folder in the same window. It defaults to `Escape from Tarkov\Screenshots` under your Windows Documents folder. You can also change it using the gear icon on the map.
4. Open **Карта** (Map). RaidPad reads the location from the logs when a raid loads. Select the location manually if the game did not record it. Take an **in-game screenshot** and check the coordinates at the bottom of the map.

**Your position updates when you take an in-game screenshot.** RaidPad reads the coordinates and orientation from the PNG filename. It checks the newest file on startup and whenever you switch folders. Between screenshots, the marker stays at the last known position. **F9** captures quest text for OCR. Use the game's own screenshot key to update the marker.

<a id="phone"></a>
## Open the map on a phone or tablet

The phone only needs a browser. Your PC can connect to the same router over Ethernet.

1. Connect the phone to the same home network as the PC over Wi-Fi. Leave RaidPad running on the PC.
2. Open **Карта** (Map) and click the smartphone icon, **Открыть на телефоне** (Open on phone). If the controls are hidden, exit clean map mode or return to GPS from the 3D overview.
3. If several addresses appear, select the PC's home network adapter. RaidPad tries port `8765` first and picks another port if needed.
4. Scan the **QR code** with the phone's camera and open the link. You can also use **Копировать ссылку** (Copy link). Keep the entire link, including the session key after `#`.
5. Tap **Цели** (Objectives) to open the list. Tap an objective with coordinates to jump to it. Pinch to zoom. Dragging the map or changing floors manually pauses tracking. Tap **Моя позиция** (My position) to resume.
6. To end sharing, reopen the QR window on the PC and click **Остановить** (Stop). Closing the dialog with the X leaves sharing on.

Multiple devices can connect at once. Each receives the current map, floor, position, up to 512 recent route points, and remaining objectives. The browser retries after a connection loss. Stopping the server invalidates the session key.

> [!WARNING]
> The map uses unencrypted HTTP and WebSocket connections on your local network. Anyone who has the full link and network access to the server can view your raid. Use a trusted private network. Keep the QR code private and do not forward the port to the internet.

<details>
<summary>Preview the phone map</summary>

<img src="screens/phone-preview.png" width="320" alt="Ground Zero on a phone with a player marker, floor selector and raid objectives">

</details>

<a id="map"></a>
## Desktop map

| Tool | What it does |
| --- | --- |
| Map views and floors | **Детальная 2.5D** uses map tiles. **Тактическая схема** uses bundled SVG plans where available. Elevation and building boundaries determine your floor. You can override it manually. |
| Raid objectives | **Цели** lists unfinished steps of active quests on this map, groups nearby objectives, and links to the journal or a map point. Steps without coordinates remain visible in the list. |
| Search and layers | **Слои** controls PMC and Scav extracts, transits, spawns, bosses and guards, landmarks, stashes, containers, keys, doors, switches, and hazards. Search can find objects on hidden layers. |
| Tracking | **Следить за мной** follows each new screenshot. **Моя позиция** centers once on desktop. The dotted path breaks at floor changes. The eraser clears the route. |
| Pins and ruler | Right-click to place a floor-specific pin. Click twice with **Линейка** to measure horizontal distance in meters. `Esc` cancels a measurement or restores the controls in clean map mode. |
| RE3MR overview | **3D-обзор (RE3MR)** offers zoomable static illustrations, area views, and a transit map. The ruler measures image pixels here. Choose **К GPS · 2.5D** to see your player marker again. |

Pins and route history stay in memory until a new raid, a map or mode change, or app exit. Extract conditions, boss spawn chances, and loot locations are reference data. Check actual availability in the game.

In the 3D overview, click **Папка** (Folder) to import PNG, JPG, or JPEG files using the original filenames or keys from the [manifest](re3mr.json), such as `factory.png`. Original illustrations are downloaded separately.

<a id="quests"></a>
## Quests, profiles, and loot to keep

- **Filters.** Each trader shows their active quest count. Combine Russian or English search, map, status, and **Только Каппа** (Kappa only). **Взято** means active, **Доступно** means available based on known conditions and PMC level, **Завершено** means completed, and **Все** shows all. The Kappa badge follows the source's `kappaRequired` flag.
- **Quest details.** Check the required level, prerequisites, failure conditions, progress, keys, markers, and cameras. Raid preparation shows the latest unit price and scan time. Tick objectives or edit counts, then click **Сохранить** (Save). Rewards and follow-up quests appear below.
- **Сводка лута (FIR)** lists items you still need to keep for active Found in Raid objectives. For paired find and hand-in steps in one quest, RaidPad uses the larger remaining count. Interchangeable items share a quota. The app does not subtract your stash contents. Click a quest name to open it.
- **Log import.** RaidPad reads history and watches for new events. It checks each session for its mode. If the evidence is missing or conflicting, the selected mode in the header applies. Confirm the log folder again when switching players. You can rerun an import or correct missing progress manually.
- **Text recognition.** Open the quest screen in the game and press **F9** or click **Снимок** (Capture). Use **Файл / Ctrl+V** for a review before saving. Install the Russian and English Windows OCR components. You can assign F1–F12 or Ctrl/Alt plus a letter or digit. New menu screenshots with zero coordinates also go through OCR.
- **Journal management.** Use the profile menu to move progress between modes or clear the selected journal. Moving merges quests, keeps the highest counters, and clears the source journal. Both actions require confirmation. Importing logs again may restore entries.

<details>
<summary>Preview the quest journal</summary>

![Quest filters and raid preparation panel](screens/quest-layout.png)

</details>

<a id="market"></a>
## Flea market and prices

Under **Барахолка → Профиль игрока** (Flea market → Player profile), set your PMC level (1–79), Intelligence Center (0–3), and Hideout Management skill (0–51). The quest journal uses the same PMC level for that mode. Intelligence Center 3 gives a 30% fee discount. Each skill level adds 0.3 percentage points up to a total of 45% at levels 50–51. The fee is rounded once per batch.

| View | What it shows |
| --- | --- |
| Каталог и Лутинг · Catalog | Over 5,400 items, RU/EN search, favorites, level restrictions, gross roubles per slot, net payout, and margin. Quick filters cover valuable loot, FIR items, trader sales, keys, barter items, and building supplies. |
| Price trends | The latest low compared with 24-hour and 7-day averages. A peak or dip signal requires at least a 10% difference in the same direction from every available average. A dash means insufficient data. |
| Флип торговцам · Vendor flip | Best enabled RUB trader payout minus purchase price. Margin uses purchase price as the denominator. The default window is one hour. Change the scan age, disable traders, or enter custom prices. |
| Крафт в Убежище · Crafting | Recipe, station, duration, consumed ingredients, net batch proceeds, and profit per cycle and hour. Fuel and reusable tools are excluded. Missing ingredient prices leave profit unknown. |
| Оценить лот · Lot calculator | Unit and batch costs, target profit, maximum purchase price, and trader versus flea payouts. Import a listing screenshot or override the estimated fee with the in-game amount. |
| Патроны · Price summary | Market coverage, median price, and distribution of minimum listings by price range. |

Click **Обновить** (Refresh) to request new prices. A scan is a snapshot. Check stock, item condition, and sale restrictions in the game. Crafting recipes use Tarkov.dev GraphQL, then the JSON feed, then saved data if both are unavailable.

<details>
<summary>Custom prices and CSV import</summary>

Open an item and select **Цены и CSV** (Prices and CSV). Enter a RUB payout or import a UTF-8 CSV with a header. Use only the selected mode per file (`regular` for PvP or `pve` for PvE). Identify an item by ID, unique slug, or Russian display name. Clear a custom price and save to restore the default.

```csv
mode,item,trader,rub
regular,electric-motor,therapist,23000
regular,Болты,Механик,12000
```

</details>

<a id="help"></a>
## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The phone cannot open the map | Check the selected IP, the shared network, and guest Wi-Fi client isolation. Allow incoming connections for RaidPad on the Windows private network. Rescan the code after restarting sharing. |
| The map opens without a marker | Read the status on the PC. Check the screenshot folder, latest in-game PNG, location, and floor. Menu screenshots, renamed files, and positions outside the map cannot provide a visible marker. |
| Quest progress is missing | Check the mode, player, log folder, and wipe date. The game may omit events. Use OCR or edit the quest manually. |
| Map imagery or prices are missing | The PC needs internet access for new tiles, illustrations, prices, and history. Check connectivity and the last scan time. |

## Storage and backups

The installed build stores JSON in `%LOCALAPPDATA%\com.raidpad.app`. Portable creates `RaidPad_1.5.0_x64-portable.data` beside the EXE. Close the app and copy the whole folder before migrating. For another portable build, match the folder name to the new executable's filename without `.exe`, then append `.data`.

Journals live in `profiles.json`, settings in `settings.json`, and the log folder binding in `logs.json`. Favorites, manual prices, and map selection use WebView2 local storage. Both builds share the map cache under `%APPDATA%\com.raidpad.app`. When migrating from an installed copy of Tarkov Companion, RaidPad copies missing files from `%LOCALAPPDATA%\local.astra.tarkovcompanion` and keeps the originals.

OCR and log parsing run on the PC. The phone receives raid data without raw logs, screenshots, player profile names, or file paths. RaidPad contacts external sources for prices, reference data, images, and icons.

## Build from source

Use Node.js 22, stable Rust for `x86_64-pc-windows-msvc`, MSVC 2022, Windows SDK, and WebView2. Run these commands in PowerShell from the project root.

```powershell
npm.cmd ci
npm.cmd test
node pack.mjs
cargo test --locked --release --manifest-path src-tauri/Cargo.toml
npm.cmd run desktop
.\release.ps1
```

The output goes to `release\`. Run `npm.cmd start` for the development web UI. Native features require the EXE. See the [technical notes and additional checks in Russian](docs/DEVELOPMENT.md).

## Credits

Data from [Tarkov.dev](https://tarkov.dev/). Maps from [the-hideout / leaflet-tiles](https://github.com/the-hideout/leaflet-tiles) and [tarkov-dev-svg-maps](https://github.com/the-hideout/tarkov-dev-svg-maps). The SVGs and their RaidPad styling are distributed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). 3D Map Art © [RE3MR](https://reemr.se/), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Original RE3MR illustrations are not bundled in the executables. The interface uses [Leaflet](https://leafletjs.com/), [Lucide](https://lucide.dev/), and Manrope.
