# Green Eggs and Ham by Dr. Seuss

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUSE-r0-47d822b098cf1808.html)** · **[Save Format Map](Green-Eggs-and-Ham-by-Dr-Seuss-Save-map)**

- **Full Release Title:** Green Eggs and Ham by Dr. Seuss (USA)
- **Game Code / Family:** `BUSE` / `BUS`
- **Release Key:** `BUSE-r0-47d822b098cf1808`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/BUSE-r0-47d822b098cf1808-boot.png) ![Loaded](screenshots/BUSE-r0-47d822b098cf1808-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Green Eggs and Ham by Dr. Seuss Save Map](Green-Eggs-and-Ham-by-Dr-Seuss-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/green-eggs-and-ham-by-dr-seuss/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `98` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0aaef6`, `0x187d10`, `0x1c81b0`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
