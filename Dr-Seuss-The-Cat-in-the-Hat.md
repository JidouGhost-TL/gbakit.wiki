# Dr. Seuss' The Cat in the Hat

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AQTE-r0-6259e10489779d8e.html)** · **[Save Format Map](Dr-Seuss-The-Cat-in-the-Hat-Save-map)**

- **Full Release Title:** Dr. Seuss' The Cat in the Hat (USA)
- **Game Code / Family:** `AQTE` / `AQT`
- **Release Key:** `AQTE-r0-6259e10489779d8e`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dr. Seuss' The Cat in the Hat Save Map](Dr-Seuss-The-Cat-in-the-Hat-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dr-seuss-the-cat-in-the-hat/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `332` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x3586a0`, `0x386006`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
