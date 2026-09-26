# Mission: TNC Savegame/Menu Load Path

**Objective:** Find a reproducible method to load an existing TNC map from the Retail Menu or an existing savegame, enabling measurement of the primary DLC Override Canary (`100000` vs. `900000`).

**Context:**
- `dlc_4` with the primary Mapspec for `game/wolf/c02/c02p0`, `chunkid: 26`, `refchunks: [1]` is detected.
- `+map`, `+exec`, and `+loadGame` were not executed prior to the Menu via direct EXE start.
- Existing Save: `%USERPROFILE%\Saved Games\MachineGames\Wolfenstein II The New Colossus\base\savegame.user\76561198797530505\SLOT2\GAME-AUTOSAVE0`, which reports `c02p0` in its `game.details`.

**Scope:** Read-only or isolated work within Workspace files. Do not modify any further game installation and do not start the game process. Investigate configuration files, `d01_*.txt`, logs, EXE command strings, and existing documentation for correct syntax/sequence (`loadGame`, Savegame UI, startup command queue, map launch).

**Acceptance:** Exact, documented start/load procedure or clear negative finding; at least one counter-check against an obvious but incorrect syntax. Report exclusively to `re_probes/agent_reports/save_load_route.md`.
