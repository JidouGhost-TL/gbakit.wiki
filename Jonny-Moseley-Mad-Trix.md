# Jonny Moseley Mad Trix

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AJME-r0-32fe927b16c18f7d.html)** · **[Save Format Map](Jonny-Moseley-Mad-Trix-Save-map)**

- **Full Release Title:** Jonny Moseley Mad Trix (USA, Europe) (En,Fr,De,Es,It)
- **Game Code / Family:** `AJME` / `AJM`
- **Release Key:** `AJME-r0-32fe927b16c18f7d`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AJME-r0-32fe927b16c18f7d-boot.png) ![Loaded](screenshots/AJME-r0-32fe927b16c18f7d-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Jonny Moseley Mad Trix Save Map](Jonny-Moseley-Mad-Trix-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/jonny-moseley-mad-trix/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V121`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x686df4`, `0x6b734c`, `0x6b7818`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
