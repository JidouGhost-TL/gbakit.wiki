# Lady Sia

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ALDE-r0-e5621eacc61af62e.html)** · **[Save Format Map](Lady-Sia-Save-map)**

- **Full Release Title:** Lady Sia (USA) (En,Fr,De,Es,It,Nl)
- **Game Code / Family:** `ALDE` / `ALD`
- **Release Key:** `ALDE-r0-e5621eacc61af62e`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Lady Sia Save Map](Lady-Sia-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lady-sia/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04bcb0`, `0x0e59d4`, `0x15a59c`, `0x1e3b16`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
