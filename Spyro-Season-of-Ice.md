# Spyro - Season of Ice

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ASYE-r0-d331abe19e3f02e2.html)** · **[Save Format Map](Spyro-Season-of-Ice-Save-map)**

- **Full Release Title:** Spyro - Season of Ice (USA)
- **Game Code / Family:** `ASYE` / `ASY`
- **Release Key:** `ASYE-r0-d331abe19e3f02e2`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ASYE-r0-d331abe19e3f02e2-boot.png) ![Loaded](screenshots/ASYE-r0-d331abe19e3f02e2-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spyro - Season of Ice Save Map](Spyro-Season-of-Ice-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spyro-season-of-ice/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `265` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x11327c`, `0x19bd1e`, `0x233056`, `0x24311c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
