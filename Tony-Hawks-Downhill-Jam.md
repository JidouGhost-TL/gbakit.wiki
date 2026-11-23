# Tony Hawk's Downhill Jam

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BXSE-r0-8bbce4c794057ab9.html)** · **[Save Format Map](Tony-Hawks-Downhill-Jam-Save-map)**

- **Full Release Title:** Tony Hawk's Downhill Jam (USA)
- **Game Code / Family:** `BXSE` / `BXS`
- **Release Key:** `BXSE-r0-8bbce4c794057ab9`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BXSE-r0-8bbce4c794057ab9-boot.png) ![Loaded](screenshots/BXSE-r0-8bbce4c794057ab9-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Tony Hawk's Downhill Jam Save Map](Tony-Hawks-Downhill-Jam-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tony-hawks-downhill-jam/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `3` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x7f62c0`, `0x814ec8`, `0x817aae`, `0x82eb3a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
