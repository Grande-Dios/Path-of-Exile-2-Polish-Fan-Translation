# Changelog

## 1.1.1 — 2026-12-22
Tested on Steam build **27491293**.

**Program**
- New window and new music.
- The program is ready for more than one game: the game is chosen in the window and all messages are neutral.
- The whole program is now one file, `PolishStudio_1.1.1_GitHub.exe`: nothing to unpack, no other files needed.
  Its data is kept in `%LOCALAPPDATA%\PolishStudio`; an existing folder from the ZIP version keeps working.
- Choice of platform (Steam, Epic Games or another folder) and of what to translate: everything, story only,
  or everything without skill and stat descriptions.
- **Check for updates** downloads a newer translation without downloading the whole program.
- Fixed: after an interrupted installation, or when the second backup could not be saved, the program refused
  to restore English although it had a valid backup.
- The downloaded translation engine is now verified by checksum.
- A clear message for the standalone client (`Content.ggpk`), which is not supported.
- Nothing has to be copied by hand or downloaded any more: Node.js and the translation engine are included.

**Translation**
- All texts translated again from German and then checked against the English original.
- New texts of the current game version.
- Ready-made trade messages to other players are in English again.
- About **3,400** texts that always stayed in English are now translated: descriptions of single skills,
  names and descriptions on the world map, trial rooms and shop item descriptions.
- The letter „ń” is now visible in the game's small-caps font (it was drawn as a plain N).
- Preparing the translation is several times faster.

## 1.1.0 — 2026-12-12
Tested on Steam build **27340507**.

**Translation**
- Full review of all texts — about **4,900 fixes**
  (wrong meaning, grammar, speaker's gender, glossary terms, typos and broken characters).
- **141** texts that were still in English are now translated (UI labels, music titles, sound captions).
- Cosmetic item names are back in English, like other item names.

## 1.0.0 — 2026-12-11
- First release: Polish translation of dialogues, quests, UI, skills and passives.
