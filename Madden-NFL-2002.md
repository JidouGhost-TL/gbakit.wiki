# Madden NFL 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A2ME-r0-0eb0316e9eaf3848.html)** · **[Save Format Map](Madden-NFL-2002-Save-map)**

- **Full Release Title:** Madden NFL 2002 (USA)
- **Game Code / Family:** `A2ME` / `A2M`
- **Release Key:** `A2ME-r0-0eb0316e9eaf3848`
- **Engine / SDK Community:** `comm-032`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/A2ME-r0-0eb0316e9eaf3848-boot.png) ![Loaded](screenshots/A2ME-r0-0eb0316e9eaf3848-loaded.png) ![Live VRAM Tiles](screenshots/A2ME-r0-0eb0316e9eaf3848-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Madden NFL 2002 Save Map](Madden-NFL-2002-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/madden-nfl-2002/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `414` non-zero tiles · `16` active palettes · VRAM ROM matches: `42/45` · PRAM ROM matches: `0/2`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x105db0`, `0x2d4fc8`, `0x38c48a`, `0x38e43e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
