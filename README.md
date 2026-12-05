<div align="center">
<h1>GMOD Addon Manager</h1>
<p><strong>Desktop app around gmod addon manager windows</strong></p>
<p>Addon organizer, duplicate detection and broken addon finder in one offline panel.</p>

<a href="https://civildeckhandflange.github.io/gmod-addon-manager/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://civildeckhandflange.github.io/gmod-addon-manager/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://civildeckhandflange.github.io/gmod-addon-manager/"><img src="assets/hero.svg" alt="GMOD Addon Manager preview banner" width="920"></a>
</div>

## Summary

The scope of GMOD Addon Manager is deliberately narrow: **gmod addon manager windows**, offline, on a normal Windows desktop. There is no launcher and no dashboard - just the panel and the profiles it stores locally.

## The reasoning

The brief was short: cover one query well, keep the file count low, and explain every switch in plain words. Everything that did not fit that brief was left out.

- **Readable state.** Every toggle shows its current value without a second window.
- **Reversible.** Any change can be undone before the next launch.
- **Offline first.** Settings live next to the app; nothing is uploaded.

## Capabilities

| Feature | What it does |
|---|---|
| **Addon organizer** | The panel row for Addon organizer keeps every Gmod Addon value on disk: add an entry, edit it later, and the change is written before you move on. |
| **duplicate detection** | Anything filed under duplicate detection stays tied to Gmod Addon — each row holds a value plus a short note, made for honest session-to-session comparison. |
| **broken addon finder** | Use broken addon finder without touching anything else: type a number or a name and the Gmod Addon board stores it on the spot, no extra dialogs. |
| **collection manager** | Entries collected for collection manager sort by date or name, so an old Gmod Addon run is easy to pull up and line up against the current one. |
| **download cleanup** | download cleanup stays inside the same panel and applies to the current offline profile. The value is saved locally, so the next session opens with the same setup and no extra steps. Values stay on the same screen. |
| **Saved profiles** | The data behind Saved profiles lives in a plain file inside the app folder, so your Gmod Addon notes survive a move to another PC. |

## Where the build lives

The release lives at [https://civildeckhandflange.github.io/gmod-addon-manager/](https://civildeckhandflange.github.io/gmod-addon-manager/). Download, unzip, run. The same page is refreshed when 1.0.0 moves on.

Most setups never need elevation. Reach for run as administrator only if the app reports that it cannot write its own folder.

## Usage notes

- The tool never touches the game process and sends nothing online while you keep the panel open during a Gmod Addon session.
- All entries stay on your machine, so you decide where the folder lives and who may read the saved files later.
- Follow the game's terms of service and any rules set by the community or squads you play Gmod Addon with.
- Back up the folder before moving it between computers so your saved lists never disappear during a transfer.
- Values you type are planning notes for yourself, not official numbers from the publisher or the live servers.

The limits are intentional. Offline, single-player, your files - anything else is out of scope by design.

## Start here

1. **Unpack the archive.** Save the folder anywhere you can write to and start the panel; the first screen opens with empty lists for Gmod Addon ready for entry within seconds on any recent Windows machine.
2. **Add what you track.** Type your Gmod Addon entries row by row — names, counts and dates stay editable, and a wrong value can be corrected later without clearing the whole profile for the current session.
3. **Keep it beside the game.** Run the window next to Gmod Addon or on a second display; ticking a row after a session keeps the board honest, and the saved numbers are waiting when you sit back down again.

Each entry is written when you change it, so closing the window early loses nothing.

## Before installing

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Short answers

<details>
<summary>Which GMOD Addon version does this work with?</summary>

The panel is not wired into the GMOD Addon binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will GMOD Addon online protection notice GMOD Addon Manager?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits GMOD Addon files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to GMOD Addon Manager itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Ownership note

GMOD Addon Manager is an independent project. It is not affiliated with, endorsed by, or sponsored by any game publisher. Game names and trademarks belong to their respective owners. Use the utility in the modes the game allows and keep a backup of your configuration before changing anything.

<sub>GMOD Addon Manager 1.0.0, 2026, MIT</sub>
