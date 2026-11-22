# Bratz

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2RE-r0-fb4811eac43aa876.html)** · **[Save Format Map](Bratz-Save-map)**

- **Full Release Title:** Bratz (USA) (En,Fr,Es)
- **Game Code / Family:** `A2RE` / `A2R`
- **Release Key:** `A2RE-r0-fb4811eac43aa876`
- **Engine / SDK Community:** `comm-020`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2RE-r0-fb4811eac43aa876-boot.png) ![Live VRAM Tiles](screenshots/A2RE-r0-fb4811eac43aa876-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Bratz Save Map](Bratz-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bratz/bratz.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bratz/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `18` · **Caller Chains:** `3` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `381` · RLE (`0x30`): `661` · Compressed Pointer Tables: `1` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `2048` non-zero tiles · `1` active palettes · VRAM ROM matches: `0/255` · PRAM ROM matches: `0/0`
