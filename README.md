# Script budget checker

**Open it: https://usasoc-mods.github.io/script-checker/**

Arma Reforger gives the base game and every mod one shared table of 131,072 script slots. Past it, the server
crashes right after the script compile (`#InitGlobals`). This page shows which mods on a server use the most.

1. Choose the server's `config.json` (only the mod list is read).
2. Choose the mods folder: the server's `addons` folder, or `Documents\My Games\ArmaReforger\addons` on a game PC
   that has joined the server.
3. Optional: a `console.log` or `crash.log`, to see whether a crash was this limit.

Everything runs in your browser. No files are uploaded.

## How the numbers are made

- **Measured:** exact per-mod counts from the community [Ravens data](https://github.com/ravens-arma/ravens-data)
  (Muninn, CC0), snapshot of 17 Dec 2026, at 13.95 slots per Muninn unit.
- **Estimate:** the page reads each mod's scripts out of its `.pak` and counts the script calls, list and map
  types the way the engine does. Checked against 69 measured mods: usually within 13%, worst about 30%.
- Free room after the base game: about 63,560 slots (game 1.9.0.42).

Made by USASOC.
