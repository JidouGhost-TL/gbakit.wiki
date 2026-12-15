# Playing GBA Games & Managing Battery Saves

> **[← Home](Home)** · **[How to Edit & Repair Saves](How-To-Edit-Saves)** · **[Save Data (1,451 Games)](Save-Data)** · **[Late-Game Saves & Unlocks](Late-Game-Saves)**

A practical guide to finding, backing up, converting, and transferring Game Boy Advance save files across **mGBA**, **BizHawk**, **RetroArch**, **Analogue Pocket**, **EverDrive GBA**, and **EZ-Flash Omega** — including Flash 128K, EEPROM (`eeprom_rev8`), RTC footers, and save padding quirks.

---

## 1. GBA Save Chip Types & Native Sizes

Every battery-backed GBA cartridge uses one of five hardware save geometries. Check a ROM's declared SDK save tag with `gbakit info game.gba` or in Tab 1 of the **[Offline Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)**:

| Save Chip | Native Size | SDK Tag(s) | Common Games |
| --- | ---: | --- | --- |
| **EEPROM 4K** | `512 B` | `EEPROM_V111`..`V126` | *Super Mario Advance*, *Classic NES / Famicom Mini*, *Kirby*, puzzle/action titles |
| **EEPROM 64K** | `8 KiB` (`8,192 B`) | `EEPROM_V122`..`V126` | *Zelda: The Minish Cap*, *Mario & Luigi*, *Boktai*, *Final Fantasy Tactics Advance* |
| **SRAM 256K** | `32 KiB` (`32,768 B`) | `SRAM_V110`..`V113`, `SRAM_F_V100`..`V103` | *Metroid Fusion*, *Metroid: Zero Mission*, *Fire Emblem*, *Castlevania* |
| **Flash 512K** | `64 KiB` (`65,536 B`) | `FLASH_V120`..`V126`, `FLASH512_V130`..`V133` | *Golden Sun*, *Advance Wars*, *Sonic Advance* |
| **Flash 1M** | `128 KiB` (`131,072 B`) | `FLASH1M_V102`..`V103` | *Pokémon Ruby/Sapphire/Emerald/FireRed/LeafGreen*, *Super Mario Advance 4* |

---

## 2. Where Emulators & Hardware Store Saves

| Platform | Default Save Folder | Extension | Notes & Quirks |
| --- | --- | --- | --- |
| **mGBA** (Standalone) | Same folder as the `.gba` ROM (or configured `Saves` directory) | `.sav` | Uses native chip size (`512 B` / `8 KiB` / `32 KiB` / `64 KiB` / `128 KiB`). For RTC games (e.g., *Pokémon Emerald*, *Boktai*), mGBA appends a **16-byte RTC footer** (making a 128 KiB Flash save `131,088 B`). |
| **BizHawk** (`mGBA` core) | `GBA/SaveRAM/` inside BizHawk folder | `.SaveRAM` | Raw binary identical to mGBA `.sav`. Rename `.SaveRAM` ↔ `.sav` when moving between BizHawk and mGBA/flashcarts. |
| **RetroArch** (`mGBA` core) | `saves/` (or `saves/mGBA/`) | `.srm` | Binary-compatible with `.sav`! Copy or rename `<Game>.srm` ↔ `<Game>.sav` when transferring to mGBA, Analogue Pocket, or flashcarts. |
| **Analogue Pocket** (`openFPGA` GBA core) | `Saves/gba/common/` on SD card | `.sav` | Uses raw `.sav` files. Works directly with mGBA `.sav` and renamed RetroArch `.srm` files (check whether your core expects 128 KiB Flash without or with RTC footer). |
| **EverDrive GBA** (Mini / X5) | `EDGBA/SAVE/` on microSD card | `.sav` (or `.eep`/`.srm`/`.fla` on older OS) | Often pads saves to a fixed block size (commonly `64 KiB` or `128 KiB`) and stores EEPROM in standard byte order. |
| **EZ-Flash Omega** (Standard / Definitive Edition) | `SAVER/` on microSD card | `.sav` | Pads many SRAM/EEPROM saves to fixed sizes (`32 KiB` / `64 KiB` / `128 KiB`). **Important on non-DE Omega:** wait **5 seconds** after saving in-game before powering off so the SD write finishes! |

---

## 3. Critical Save Quirks (Read Before Editing or Converting!)

### 1. When NOT to Trim Padding (`gbakit save trim`)

Flashcarts (EverDrive GBA, EZ-Flash Omega) and some emulators pad smaller saves (like 32 KiB SRAM or 8 KiB EEPROM) to `64 KiB` or `128 KiB`, or append a 16-byte RTC footer (`131,088 B` for Flash 128K + RTC).

- **Keep existing geometry when editing for the same device:** Both the **[Browser Workbench Save Editor ↗](https://jidoughost-tl.github.io/gbakit/workbench/)** and `gbakit save set` / `gbakit save fix` preserve your input file's padding/size automatically.
- **Do NOT run `gbakit save trim`** if you are putting the edited save straight back onto an EverDrive, EZ-Flash, or mGBA RTC setup that expects the padded size.
- **DO run `gbakit save trim`** only when converting a padded flashcart dump down to raw native chip size for archiving, sharing, or moving to an emulator that requires exact native size:
  ```bash
  gbakit save trim padded.sav --game BPEE -o clean-128k.sav --force
  ```

### 2. Flash 128K (`FLASH1M`) Truncation Trap

Some older emulators (like unconfigured VBA) default to `64 KiB` Flash instead of `128 KiB` Flash. On games like *Pokémon Emerald* (`BPEE`), *FireRed* (`BPRE`), or *Super Mario Advance 4*, a 64 KiB save will fail to save or report `"The 1M sub-circuit board is not installed"`.

- Confirm the save file is **131,072 bytes** (128 KiB) or **131,088 bytes** (128 KiB + 16-byte mGBA RTC footer) with `gbakit save info game.sav`.

### 3. EEPROM 8-Byte Block Reversal (`eeprom_rev8`)

Certain legacy emulators and hardware dumpers store 512 B / 8 KiB EEPROM saves with each 8-byte block reversed (`eeprom_rev8` endianness).

- `gbakit` detects and reverses `eeprom_rev8` blocks **transparently** when reading and writing, and preserves the original byte order on export so the edited save works immediately in the emulator or dumper that created it.

### 4. Real-Time Clock (RTC) Games

Games with an onboard RTC chip (*Pokémon Ruby/Sapphire/Emerald*, *Boktai 1/2/3*, *Sennen Kazoku*) store an extra **16-byte RTC state footer** in mGBA `.sav` files (`131,088 B` for Flash 128K, `8,208 B` for EEPROM 8K). `gbakit` recognizes this footer cleanly and leaves the RTC bytes intact during save edits and checksum repairs.

---

## 4. Safe Backup, Transfer & Edit Workflow

1. **Save in-game naturally first.** Boot the ROM, save inside the game, and **fully close the emulator** (or wait 5 seconds on EZ-Flash Omega) so the `.sav` / `.srm` is flushed to disk.
2. **Make a read-only backup copy** (`cp game.sav game.sav.bak`).
3. **Inspect, edit, or repair:**
   - **Browser (no install):** Open **[Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)** → **3. Save Editor**, drop your copy, pick your game (1,451 built-in definitions), edit fields, and click **Apply Edits & Download .sav** (or **Fix Checksums**).
   - **CLI:** Follow **[How to Edit & Repair Saves](How-To-Edit-Saves)** (`gbakit save verify`, `decode`, `set`, `fix`).
4. **Match the exact filename & extension** expected by your target emulator or flashcart (e.g., rename `.sav` → `.srm` for RetroArch `mGBA`, or `.sav` → `.SaveRAM` for BizHawk) while the emulator is closed, then launch the game.

---

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Emulator ignores my edited save or loads the old one | Emulator was still open when you replaced the file, or you loaded a **save state** (`.ss0` / `.state`) which overwrites SRAM | Close the emulator completely, copy the `.sav` / `.srm`, relaunch, and boot from the title screen instead of loading a save state. |
| RetroArch doesn't see my mGBA `.sav` | RetroArch `mGBA` core expects `.srm` in `saves/` | Rename `<RomName>.sav` to `<RomName>.srm` and place it in RetroArch's `saves/` folder. |
| *Pokémon* says `"The save file has been deleted"` after hex editing | Internal section checksums were not recalculated | Restore your backup and use the Browser Workbench **Save Editor** or `gbakit save fix BPEE work.sav -o fixed.sav` so checksums and `CopyGroup` mirrors update automatically. |
| *Pokémon* / *SMA4* fails to save at all | Emulator is configured for 64 KiB Flash instead of 128 KiB Flash | Switch to **mGBA** (auto-detects Flash 128K cleanly) or set save type to **Flash 128K** in your emulator settings. |

---

## Related

- **[How to Edit & Repair Saves](How-To-Edit-Saves)** — step-by-step Browser Workbench and `gbakit save` CLI editing guide
- **[Save Data (1,451 Games)](Save-Data)** — full index of reverse-engineered GBA save definitions and checksums
- **[Late-Game Saves & Unlocks](Late-Game-Saves)** — downloadable late-game `.sav` files across all 5 media types
- **[How to Apply a Patch](How-To-Apply-a-Patch)** — apply `.bps`, `.ips`, and `.ups` patches safely
