# Real-Game `gbakit` CLI Cookbook

> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[AI Agents & Skills](AI-Agents-and-Skills)** · **[Translation Starter Guide](Translation-Starter-Guide)**

Copy-paste CLI recipes across real retail Game Boy Advance games — covering ROM header inspection, asset maps, battery save repair, M4A SoundFont/WAV export, `gba.data.schema` CSV round-trips, one-command debug menus, and verified `.bps` patching.

> **Prerequisite:** Supply your own legally dumped `.gba` ROMs and `.sav` files. Add `--json` to any command for structured output in scripts.

---

## 1. *Pokémon Emerald* (`BPEE`) / *FireRed* (`BPRE`) — Header, Save Repair & Audio SF2

Pages: [Pokémon Emerald Version](Pokemon-Emerald-Version) ([Save map](Pokemon-Emerald-Version-Save-map)) · [Pokémon FireRed Version](Pokemon-FireRed-Version-BPRE) ([Save map](Pokemon-FireRed-Version-BPRE-Save-map))

### Inspect ROM header, Flash 128K tag & RTC peripheral

```bash
gbakit info pokemon-emerald.gba
gbakit checksum pokemon-emerald.gba --json
```

### Verify, repair, and edit a Flash 128K battery save (preserving mGBA RTC footer)

```bash
cp pokemon-emerald.sav work.sav

# Check current checksum status across all save sections & CopyGroup mirrors
gbakit save verify BPEE work.sav
gbakit save decode BPEE work.sav

# Repair broken section checksums, then edit a field
gbakit save fix BPEE work.sav -o repaired.sav
gbakit save set repaired.sav play_time_hours 42 --format BPEE -o edited.sav --json
gbakit save verify BPEE edited.sav
```

### Scan M4A (`PokemonGen3`) audio, export tracks & compile a SoundFont 2 (`.sf2`)

```bash
gbakit audio scan pokemon-emerald.gba --json
gbakit audio export pokemon-emerald.gba -o emerald-audio/ --song 1
gbakit audio soundfont pokemon-emerald.gba -o emerald.sf2 --json
```

### Round-trip edit *Pokémon FireRed* (`BPRE`) battle moves or items via CSV

Using the bundled flagship schemas in `schemas/data/` (`bpre_items.schema.json`, `bpre_battle_moves.schema.json`, `bpre_species_info.schema.json`):

```bash
# Decode in-ROM items table to RFC-4180 CSV
gbakit schema decode pokemon-firered.gba \
  --schema schemas/data/bpre_items.schema.json \
  --csv bpre_items.csv --json

# ... edit bpre_items.csv in LibreOffice / Excel / text editor ...

# Patch edited CSV back into a new ROM and export a verified BPS patch
gbakit schema patch pokemon-firered.gba \
  --schema schemas/data/bpre_items.schema.json \
  --csv bpre_items.csv -o firered-mod.gba --json

gbakit patch create pokemon-firered.gba firered-mod.gba -o firered-items.bps --format bps
```

---

## 2. *Advance Wars* (`AWRE` / `AWRP`) — Asset Map, Unit Table CSV & Text Scan

Pages: [Advance Wars (`AWRE`)](Advance-Wars) · [Advance Wars (`AWRP`)](Advance-Wars-AWRP) ([Save map](Advance-Wars-AWRP-Save-map))

```bash
# Generate a whole-ROM asset map with 0x08xxxxxx code/data references
gbakit map generate advance-wars.gba --with-code-refs -o awre.asset-map.json --force --json
gbakit map verify advance-wars.gba awre.asset-map.json --json

# Decode and round-trip edit Advance Wars unit stats using the bundled schema
gbakit schema decode advance-wars.gba \
  --schema schemas/data/awre_units.schema.json \
  --csv awre_units.csv --json

gbakit schema patch advance-wars.gba \
  --schema schemas/data/awre_units.schema.json \
  --csv awre_units.csv -o awre-units-mod.gba --json

# Rip candidate palettes, 4bpp tilesets, tilemaps, and sprites
gbakit gfx rip advance-wars.gba -o awre-gfx/ --json
```

---

## 3. *Metroid: Zero Mission* (`BMXE`) — Sprite Stats Schema & Save Schema Export

Pages: [Metroid - Zero Mission (`BMXE`)](Metroid-Zero-Mission-BMXE) · [Late-Game Saves & Unlocks](Late-Game-Saves)

```bash
# Inspect header & SRAM_V113 save tag
gbakit info metroid-zm.gba

# Export BMXE's built-in save definition as a standalone formatkit.schema/1 JSON
gbakit save export-schema BMXE -o bmxe-save.schema.json
gbakit schema decode metroid-zm.sav --schema bmxe-save.schema.json --json

# Decode Metroid: Zero Mission enemy/sprite stats table to CSV
gbakit schema decode metroid-zm.gba \
  --schema schemas/data/bmxe_sprite_stats.schema.json \
  --csv bmxe_sprites.csv --json
```

*(Want to unlock the original 1986 NES *Metroid* mode in `BMXE` without patching the ROM? See **[Late-Game Saves & Unlocks](Late-Game-Saves)**.)*

---

## 4. *Golden Sun* (`AGSE`) — Camelot Text, Abilities/Items CSV & Audio Export

Pages: [Golden Sun](Golden-Sun) ([Save map](Golden-Sun-Save-map))

```bash
# Inspect Golden Sun ROM and Flash 64K save
gbakit info golden-sun.gba
gbakit save inspect golden-sun.sav --format AGSE --json

# Decode Golden Sun items & Psynergy abilities to CSV
gbakit schema decode golden-sun.gba \
  --schema schemas/data/agse_items.schema.json \
  --csv agse_items.csv --json

gbakit schema decode golden-sun.gba \
  --schema schemas/data/agse_abilities.schema.json \
  --csv agse_abilities.csv --json

# Scan Golden Sun's M4A sound engine and build a SoundFont 2 bank
gbakit audio scan golden-sun.gba --json
gbakit audio soundfont golden-sun.gba -o golden-sun.sf2 --json
```

---

## 5. *Castlevania: Aria of Sorrow* (`A2CE`) — One-Command Debug Menu, Weapons CSV & BPS Diff

Pages: [Castlevania - Aria of Sorrow (`A2CE`)](Castlevania-Aria-of-Sorrow-A2CE) · [Debug Menus](Debug-Menus)

### Unlock the hidden Boss Rush / Debug Room in one command

```bash
# Dry-run compatibility check (verifies game code, revision, and expected original bytes)
gbakit patch test aria-of-sorrow.gba --json

# Apply the verified 15-byte embedded debug-menu micro-patch
gbakit patch debug-menu aria-of-sorrow.gba -o aria-debug.gba
```

### Edit weapons/enemies via bundled `gba.data.schema` CSV & emit a verified `.bps` patch

```bash
# Export Aria of Sorrow weapons table to CSV
gbakit schema decode aria-of-sorrow.gba \
  --schema schemas/data/a2ce_weapons.schema.json \
  --csv a2ce_weapons.csv --json

# Patch modified CSV back into a new ROM
gbakit schema patch aria-of-sorrow.gba \
  --schema schemas/data/a2ce_weapons.schema.json \
  --csv a2ce_weapons.csv -o aria-rebalance.gba --json

# Create a BPS patch and round-trip verify byte-for-byte identity
gbakit patch create aria-of-sorrow.gba aria-rebalance.gba -o aria-rebalance.bps --format bps
gbakit patch apply aria-rebalance.bps aria-of-sorrow.gba verify.gba
sha256sum aria-rebalance.gba verify.gba
```

---

## Related

- **[Getting Started with `gbakit`](Getting-Started)** — install the CLI or launch the Browser Workbench
- **[How to Extract & Replace Sound](How-To-Extract-and-Replace-Sound)** — full 21-engine audio & sample replacement guide
- **[How to Mod ARM7TDMI / Thumb-1 Code](How-To-Mod-Code)** — byte-guarded `code_mods` and assembly hooks
- **[AI Agents & Skills](AI-Agents-and-Skills)** — Public JSON API and zero-to-outcome agent workflows
