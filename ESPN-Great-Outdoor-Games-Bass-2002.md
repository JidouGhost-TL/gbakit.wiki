# ESPN Great Outdoor Games - Bass 2002

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMGE-r0-a4eba4cb9d757029.html)** · **[Save Format Map](ESPN-Great-Outdoor-Games-Bass-2002-Save-map)**

- **Full Release Title:** ESPN Great Outdoor Games - Bass 2002 (USA)
- **Game Code / Family:** `AMGE` / `AMG`
- **Release Key:** `AMGE-r0-a4eba4cb9d757029`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[ESPN Great Outdoor Games - Bass 2002 Save Map](ESPN-Great-Outdoor-Games-Bass-2002-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/espn-great-outdoor-games-bass-2002/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_V112`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0047e0`, `0x004858`, `0x004884` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x004af4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x030ab2`, `0x1a20ee`, `0x20e1ae`, `0x21f302`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
