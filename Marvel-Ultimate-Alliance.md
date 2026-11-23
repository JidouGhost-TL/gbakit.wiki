# Marvel - Ultimate Alliance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B4ME-r0-8dd28ec9cfe93a64.html)** · **[Save Format Map](Marvel-Ultimate-Alliance-Save-map)**

- **Full Release Title:** Marvel - Ultimate Alliance (USA)
- **Game Code / Family:** `B4ME` / `B4M`
- **Release Key:** `B4ME-r0-8dd28ec9cfe93a64`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B4ME-r0-8dd28ec9cfe93a64-boot.png) ![Loaded](screenshots/B4ME-r0-8dd28ec9cfe93a64-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Marvel - Ultimate Alliance Save Map](Marvel-Ultimate-Alliance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/marvel-ultimate-alliance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x308ca6`, `0x35fbc0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
