# RPG Tsukuru Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A8TJ-r0-ffaa9d256ea01cbd.html)** · **[Save Format Map](RPG-Tsukuru-Advance-Save-map)**

- **Full Release Title:** RPG Tsukuru Advance (Japan)
- **Game Code / Family:** `A8TJ` / `A8T`
- **Release Key:** `A8TJ-r0-ffaa9d256ea01cbd`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/A8TJ-r0-ffaa9d256ea01cbd-boot.png) ![Loaded](screenshots/A8TJ-r0-ffaa9d256ea01cbd-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[RPG Tsukuru Advance Save Map](RPG-Tsukuru-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rpg-tsukuru-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `334` · RLE (`0x30`): `0` · Compressed Pointer Tables: `2` · SDK Save Tags: `FLASH512_V130`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x064628`, `0x0646f4`, `0x064938` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x064934`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x176dae`, `0x19abce`, `0x3756dc`, `0x79b678`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
