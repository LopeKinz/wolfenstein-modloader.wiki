# Documentation — Getting Started

This directory describes two games and a tool:

- **Wolfenstein: The New Order** (id Tech 5, `WolfNewOrder_x64.exe`) — the SDK reads, patches, and launches this game.
- **Wolfenstein II: The New Colossus** (id Tech 6, `NewColossus_x64vk.exe`) — the SDK locates and launches it, passing Cvars, and **now writes its archives too**: `wolfsdk/tncpatch.py` patches its IDCL containers directly (`wolfsdk/game.py`, `TITLES["tnc"].mods = True` for both titles). Decl value edits, a BC1 weapon skin, and a full `dlc_0`-precedence custom map have all been confirmed working in a real, running game — see the table below and [TNC Modding Surface](TNC-Modding-Surface).

The tool itself is described in `../README.md`. This section contains what has been discovered about the games.

**Download:** the first app release, WolfSDK 0.2.0, is on the [release page](https://github.com/LopeKinz/wolfenstein-modloader/releases/tag/wolfsdk-0.2.0): a Loader for players and a Studio for modders (the Studio download contains the Loader too). Windows only, Steam versions of both games. Unzip and run `WolfSDK.cmd`; Python is bundled.

---

## The Most Important Rule: Measured ≠ Speculated

This project is only as valuable as you can trust your claims. Therefore, the documents define three levels of proof, most sharply formulated in `Asset-Loading-Paths.md`:

| Grade | Means | Example |
|---|---|---|
| **Measured / RUNTIME** | In the log of a running game, on the disc, or proven via a run with real data. | `WARNING: com_allowConsole CANNOT be set in retail!` in `qconsole.log` |
| **Inferred / CVAR** | Read from the binary; the Name↔Meaning mapping is guessed via neighborhood. The `.text` of both games is SteamStub-encrypted, there is no call site as proof. | `fs_overlaypath` — "Extra location for game files (with precedence over fs_basepath)" |
| **Speculated / STRING** | The text exists in the binary, nothing more. A dead code path looks just as good. | `FSPATH_OVERLAY` as an RTTI name |

A string in the EXE does not prove that the function exists. How large the difference is: of 2231 "Cvar names" harvested as strings from Part 2, **409 are not Cvars at all**, and **1433 real Cvars were missed**. The engine's own registry holds 3,256, of which 304 are exposed to the retail console ([`TNC-CVar-Catalog.md`](TNC-CVar-Catalog), [`TNC-CVar-Validation.md`](TNC-CVar-Validation)).

For the game launched so far, almost nothing has been done. By far the largest part of all statements about *Effect* is unverified; statements about *Format* are mostly not.

---

## Which Document Answers Which Question

| Question | Document |
|---|---|
| What do the archives from Part 1 look like? (`master.index`, `chunkN.index/.resources`, Decls, BIM) | [`File-Formats.md`](File-Formats) |
| How do I write a Mod? Which fields exist for weapons, skins, enemies? | [`Modding-Guide.md`](Modding-Guide) |
| What doesn't work, and why? How does the Retail-Cvar block work? | [`Modding-Limits.md`](Modding-Limits) |
| What asset types exist at all, how many, text or binary? | [`Engine-Modding-Surface.md`](Engine-Modding-Surface) |
| What in the game has not been touched yet? Starting equipment, `.entities`, `.script`, AI, Ammo | [`TNO-Modding-Surface.md`](TNO-Modding-Surface) |
| The same for **Part 2**: 174 types, difficulty levels, enemy health, Gore, cost of an Edit | [`TNC-Modding-Surface.md`](TNC-Modding-Surface) |
| How is the Audio layer built, and how do you make the game louder/grittier? | [`Audio.md`](Audio) |
| Menu, HUD, Menu text — what can be changed? | [`UI-Assets.md`](UI-Assets) |
| How does the Megatexture (`.pages`) work? | [`TNO-Virtual-Textures.md`](TNO-Virtual-Textures) |
| How are the texture databases of Part 2 (`.texdb`) built? | [`TNC-Texture-Database.md`](TNC-Texture-Database) |
| Can you load loose files instead of archives? DLC folders? Overlay paths? | [`Asset-Loading-Paths.md`](Asset-Loading-Paths) |
| What do save games and profiles look like, and what is protected there? | [`Save-Games-and-Profiles.md`](Save-Games-and-Profiles) |
| Which Cvars does Part 2 have, with description and default? | [`TNC-CVar-Catalog.md`](TNC-CVar-Catalog) — 3116 settable Cvars from the engine registry |
| Which Cvars does Part 1 have, which are cheats, and how do you set them? | [`TNO-CVar-Catalog.md`](TNO-CVar-Catalog) — 3194 Cvars from the engine registry |
| Where do the documents contradict each other? | [`Known-Contradictions.md`](Known-Contradictions) |
| What has happened since the last session, what is open? | [`Research-Status-2026-09-21.md`](Research-Status-2026-09-21) |
| How does Part 2's console/Cvar restriction work, and which commands reach the game without a patch? | [`TNC-Console-Unlock.md`](TNC-Console-Unlock) |
| What do Kiscule's 205 script node types do, grouped by purpose? | [`Kiscule-Node-Reference.md`](Kiscule-Node-Reference) |

Raw data without prose: `cvars_tnc.json` and `cvars_tno.json` (the engines' cvar registries), `cvars_tnc_echt.json` (`listCvars` output of the running engine: the 304 exposed Cvars), `samples/` (Before/After images of Gore Mods).

`Asset-Loading-Paths.md` and `TNO-Virtual-Textures.md` are long. Both have a short answer at the very top; those who only need the decision read only that.

---

## What Works, What Doesn't, What Is Unverified

"Unverified" here always means: **plausible but not confirmed in a running game** — not "uncertain measured".

### Wolfenstein: The New Order (id Tech 5)

| Area | Status | Proof |
|---|---|---|
| Read archives, 203,843 assets, 105 types | **works, measured** | Index Round-Trip byte-identical, `File-Formats.md` |
| Parse Decls and surgically change them | **works, measured** | 0 Round-Trip deviations, `File-Formats.md` §4 |
| Patch in existing Slot + Revert | **works, measured** | Apply→Revert sha256-identical; Order-invariant `Modding-Limits.md` §4 |
| Load patched archives in game | **works, measured** — 14/14 `.resources` rebuilt, 373 assets, 48 min playtime, 0 error lines in log | `Modding-Limits.md` §4 |
| Weapon values, enemies, skins, Gore via Decls | **works** (Format measured, **Effect unverified in game**) | `Modding-Guide.md` |
| Sound Decls: Volume, Range, Mixbuses | **works** (Format measured, Effect unverified) | `Audio.md` §4 |
| Player starting equipment (`entityDef:player/…`) | **works** (Fields measured, Effect unverified) | `TNO-Modding-Surface.md` §4.4 |
| `g_permaGodMode`, `g_permaInfiniteAmmo`, `g_fov`, `g_damageScale`, `pm_togglesprint`, `com_showFPS`, `g_showHud` | **works**, not affected by the block | `Modding-Limits.md` §1 |
| Cheat cvars (`devgui`, Gore Cvars, all `pm_*` speeds, `g_gravity`, Intro skip) via Config or `+name value` | **does not work**, measured — rejected from a Config, accepted from command line and wiped by Cheat Reset. `toggle name v v` (console or `+toggle`) is **code-only**, not yet run in game | `Modding-Limits.md` §1-2, [TNO-CVar-Catalog](TNO-CVar-Catalog) |
| Console in The New Order | **unmeasured** — opens with Ctrl+^ (code only); `com_allowConsole` does not open it | `Modding-Limits.md` §2 |
| DevGUI / Ingame Menu via `debugmenu.txt` | **does not work**, measured at the main menu — file patchable, but no consumer for `debugmenu.txt` found in the exe (code only); `devgui` only stays on inside a level | `Modding-Limits.md` §2, `UI-Assets.md` §5 |
| Patch EXE (Steam version) | **does not work** — `.text` is SteamStub-encrypted | `Modding-Limits.md` §2 |
| Particles (`particle`) change | **does not work**, measured | `TNO-Modding-Surface.md` §6.1 |
| New 3D Geometry (`.md6mesh`) | **does not work** — binary, not examined | `Modding-Limits.md` §5 |
| Replace Virtual-Texture-**Pixel** | **does not work** — container read, Codec (clipped JPEG-XR) not | `TNO-Virtual-Textures.md` §8 |
| Create new assets (new index entry) | **does not work** without extending the Patcher | `TNO-Modding-Surface.md` §6.4 |
| Change Menu text (`strings/*.lang`) length-preserving | **unverified** — raw deposited, raw write path exists in Patcher, `mods/menue_marke` built but never applied | `UI-Assets.md` §3 |
| Replace HUD/UI Textures (BIM) | **unverified** — Encoder exists (only RGBA8); the engine loaded four self-built BIMs error-free, no one has checked how they look | `Modding-Limits.md` §5, `File-Formats.md` §5 |
| `.entities` / `.script` change (Enemies, Pickups, Script VM) | **unverified** — plaintext, but enforces Chunk Rebuild | `TNO-Modding-Surface.md` §4.1/4.2 |
| Loose files instead of archive (`fs_overlaypath`) | **unverified** — Cvar and search path output prove it, precedence not | `Asset-Loading-Paths.md`, Experiment E1/E2 |
| Own DLC package (`dlc/<name>/info.txt`) | **unverified** — possession check against Steam visible in binary | `Asset-Loading-Paths.md`, E7 |
| Translate `renderProg` HLSL at runtime | **unverified** | `TNO-Modding-Surface.md` §2.10 |
| Edit save games | **blocked** — nothing encrypted, but the 4-byte checksum header is not recomputable | `Save-Games-and-Profiles.md` §3 |

### Wolfenstein II: The New Colossus (id Tech 6)

| Area | Status | Evidence |
|---|---|---|
| Developer console (`com_enableDeveloperMode 1`) | **works, measured** — real console in retail build, impossible in Part 1 | `Research-Status-2026-09-21.md` |
| Cvars via startup argument | **works** — Steam asks once at `steam://` arguments | `Research-Status-2026-09-21.md` |
| Cvar catalog from the engine registry (3,256 registered, 3116 settable, 304 exposed; descriptions and defaults) | **works, measured** — read from a memory snapshot of the running game | [`TNC-CVar-Catalog.md`](TNC-CVar-Catalog) |
| Read `.texdb`, unpack Oodle | **works, measured** — 24 files, 437,706 entries, gap 0 | `TNC-Texture-Database.md` |
| Read `IDCL` archives (`.resources`, v12) | **works** — layout verified against all 24 files; unpacker not yet connected | `wolfsdk/idcl.py`, `Known-Contradictions.md` W8 |
| Apply mods / write archives | **works, measured** — `wolfsdk/tncpatch.py` writes IDCL containers directly; decl value edits (pistol magazine 10→30) confirmed in game | `wolfsdk/game.py` (`mods=True`), `tnc-decl-edits` session notes |
| Change audio | **does not work** — Wwise banks, no bank parser | `Audio.md` §7 |
| Replace textures (weapon skin, single material) | **works, measured** — a custom BC1 pistol skin (`.bimage`+`.texdb` blocks re-encoded and appended, all 40 `textures.cache` copies patched) shows on the first-person model in a running game | session notes, 2026-09-25 |
| Replace textures (Virtual-Texture/Megatexture pixel plane) | **does not work** — Key-to-asset name mapping missing, tile content undeciphered, every size change rewrites the entire (up to 8 GB) file; unaffected by the weapon-skin finding above, which is a different, smaller container | `TNC-Texture-Database.md` §6 |
| Change save games | **partial** — `.verify` is not a lock (save game loaded as "corrupted" in dev mode), profile/progress are AES encrypted | `Save-Games-and-Profiles.md` §5 |
| Loose files (`resource_loadLooseAssets`) | **unverified** — Cvar description matches verbatim, runtime evidence missing | `Asset-Loading-Paths.md`, E5/E6 |
| Custom DLC / custom map (`dlc/<name>/…`, `dlc_0` precedence) | **works, measured** — the engine mounts the first `dlc/*` folder (alphabetical) whose `packagemapspec.json` lists the map; a `dlc_0` folder beats retail `dlc_2` for map `c2v1`, confirmed in game with a relit custom light layout and a normal mission start | [`TNC-Custom-Map-Status.md`](TNC-Custom-Map-Status), [Research-Report-Tnc-Custom-Maps](Research-Report-Tnc-Custom-Maps) |
| `cfile` entries (encrypted configs/localization under `.resources`) | **works, measured** — the AES-128-CBC/HMAC-SHA256 key is derived (`"swapTeam\n\x00"` + salt + resource name), round-trip byte-exact on 67/67 retail payloads; the loader builds new, game-accepted payloads under existing names (`wolfsdk/tnccrypt.py`), used to unlock the restricted console below | [Research-Report-Cfilekey2](Research-Report-Cfilekey2) |
| Console/Cvar restriction (34/304 exposed vs. 234/3,256 total) | **works, measured** — `resourceExec <loader-replaced cfile> -s` drops the restriction for the file; `God`, `Notarget`, `g_infiniteAmmo 1` confirmed executing in a real save game | [`TNC-Console-Unlock.md`](TNC-Console-Unlock) |
| `+devMode_` prefix, `devMode_enable` | **partially confirmed** — `devMode_enable` is a real, exposed, retail-settable Cvar (observed live at value `1` on a running process), but it gates only one dispatcher branch that no proven entry point reaches — not load-bearing for the console unlock above | [`TNC-Console-Unlock.md`](TNC-Console-Unlock) §1, `Save-Games-and-Profiles.md` §5 |

---

## Before you believe anything stated here

These documents were created side-by-side in a short time and contradicted each other at **20 places**. Raised in [`Known-Contradictions.md`](Known-Contradictions), processed on 21.09.2026: 17 were fixed in the text, 3 remain open with justification — two of which are embedded in the code and belong to other workers.

What changed the direction of the statement so that no one falls back to an old status:

- The Patcher does **not** hang onto the file end but writes into the slot;
  `File-Formats.md` §3 described up to that point the procedure, which demonstrably leads to a crash (W4).
- A **BIM Encoder exists** (`wolfsdk/image.py`, only RGBA8) — six places explained it as missing (W5).
- The **`IDCL` Container** (Part 2) and the **`.pages` Container** (Virtual Textures) are read, not "unsolved" (W8, W9).
- The **2231 Cvars** for Part 2 are candidates; 222 of them are among the 304 exposed Cvars (W3). Against the full registry of 3,256: 1822 are real, 409 are not Cvars.
- The **Slot space is exactly `csize`**, not `csize + 15` (W6).

In case of a conflict, the rule remains: **the newer, more detailed individual investigation overrides the older summary** — and both override the README.

---

## Recalculate Evidence

Every document names the tool from which its numbers originate. All are purely read-only and do not start a game:

```
python tools/verify_all.py              # all harmless checks
python tools/survey_engine.py           # engine-surface.md
python tools/survey_modding_surface.py  # moddingflaeche-tno.md
python tools/survey_tnc.py              # moddingflaeche-tnc.md   (~4 min)
python tools/probe_audio.py             # audio.md        (~70 s)
python tools/probe_ui_assets.py         # ui-assets.md
python tools/probe_vtpages.py selftest  # virtualtextures.md
python tools/probe_texdb.py             # texdb.md
python tools/probe_idcl.py              # IDCL-Derivation
python tools/probe_loadpaths.py --self-test   # ladepfade.md
python tools/probe_savegame.py          # spielstaende.md
```

`probe_loadpaths.py --self-test` also checks the **negative findings**. If it fails after a game update, the affected document is outdated — this applies generally to all verification tools here.
