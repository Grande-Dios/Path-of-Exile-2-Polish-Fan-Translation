# Polish Studio — user guide

The program installs a **Polish translation** into games. It supports **Path of Exile 2**.

In Path of Exile 2 these are in Polish: dialogues, quests, interface,
skill, passive and stat descriptions (about 140,000 texts).
No Python, Node.js or .NET installation is needed.

Deliberately **kept in English**: item names, affixes (prefixes and suffixes), uniques and item
classes. This keeps English loot filters and the trade site working.

---

## 1. Getting started

The whole program is one file. Nothing to unpack or install.

1. Save `PolishStudio_….exe` anywhere **outside** the game folder (e.g. the desktop).
2. Run it. Change the language with the **PL / EN** switch in the top right corner.

Settings, the game backup and the tools are kept in `%LOCALAPPDATA%\PolishStudio` (a few hundred MB),
so you can move or rename the EXE.

> **Already have the ZIP version?** Replace `PolishStudio.exe` in its folder.
> The program keeps using the data stored there.

> **Windows says "Windows protected your PC"?**
> The program has no paid publisher certificate. Click **More info → Run anyway**.

## 2. Choosing the game and the scope

- **Choose a game:** games marked "planned" have nothing to install yet.
- **Choose a platform:** Steam, Epic Games or another folder. The program finds the game by itself;
  if needed, click **Change folder**.
- **Choose what to translate:**
  - **Everything** — dialogues, quests, interface, skills and stats.
  - **Story only** — dialogues, quests and lore; interface and stats stay in English.
  - **Without stats** — skill and stat descriptions stay in English, handy when following guides.

You can change the scope at any time: choose another one and install again.

## 3. Installing the translation

1. **Close the game.**
2. In the program click **Install the translation**.
   The program builds the translated files and writes them into the game. It takes a few minutes.
   Everything it needs is inside the file, so nothing has to be downloaded.
3. In the game set the language to **English** (Options → Language). The texts will be in Polish.

> Turn the program's background music on or off with the **Music** label at the top.

## 4. After a game update

A game update usually removes the translation. Open the program and install it again.
New texts that are not in the translation yet stay in English.

Use **Check for updates** to download translation fixes (a few MB) without downloading the whole
program. At startup the program checks GitHub for a newer translation.

## 5. Back to English

Before installing, the program saves a copy of the original game file — in its data folder and in the
game folder (`Bundles2\LibGGPK3`). Restoring puts the original back and removes everything the
program added, even if its data folder was deleted.

- In the program: **Restore the English version**, or
- in Steam: right-click the game → **Properties → Installed Files → Verify integrity of game files**, or
- in Epic Games: three dots next to the game → **Manage → Verify**.

## 6. Troubleshooting

| Symptom | What to do |
|---|---|
| Game does not start / crashes | Restore the English version, then install again. |
| "The game still uses the translation files…" | Another copy of the program installed it. Repair the game files in the store (section 5), then try again — the program removes the old files itself. |
| "The file … is missing" (tools folder) | Check that your antivirus did not remove it and start the program again. The missing file comes back by itself. |
| "Close the game" | The game or its launcher is still running — close it. |
| Empty boxes instead of letters | Report it — the game font lacks a character. Capital "Ł" is deliberately turned into "ł". |

## 7. Removing the program

First click **Restore the English version** in the program, then delete the EXE and the folder
`%LOCALAPPDATA%\PolishStudio` (paste this path into the File Explorer address bar).
The licenses and sources of the programs used are in that folder, in `tools`.

## Important

Modifying game files is against the terms of use of its publisher (for Path of Exile 2: Grinding Gear Games).
You use this program at your own risk. This is an unofficial fan project.

*Dedicated to Grzegorz L., who doesn't speak English.*
