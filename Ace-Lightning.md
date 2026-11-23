# Ace Lightning

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALXP-r0-ed65e2d655c61691.html)** · **[Save Format Map](Ace-Lightning-Save-map)**

- **Full Release Title:** Ace Lightning (Europe)
- **Game Code / Family:** `ALXP` / `ALX`
- **Release Key:** `ALXP-r0-ed65e2d655c61691`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/ALXP-r0-ed65e2d655c61691-boot.png) ![Loaded](screenshots/ALXP-r0-ed65e2d655c61691-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ace Lightning Save Map](Ace-Lightning-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ace-lightning/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `22` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3a111a`, `0x3d7514`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
