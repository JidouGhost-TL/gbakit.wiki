# F-Zero - Climax

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFTJ-r0-7602b6bc997e4932.html)** · **[Save Format Map](F-Zero-Climax-Save-map)**

- **Full Release Title:** F-Zero - Climax (Japan) (Virtual Console)
- **Game Code / Family:** `BFTJ` / `BFT`
- **Release Key:** `BFTJ-r0-7602b6bc997e4932`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `Flash 1M`

## Screenshots

![Boot](screenshots/BFTJ-r0-7602b6bc997e4932-boot.png) ![Loaded](screenshots/BFTJ-r0-7602b6bc997e4932-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[F-Zero - Climax Save Map](F-Zero-Climax-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/f-zero-climax/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `653` · RLE (`0x30`): `22` · Compressed Pointer Tables: `8` · SDK Save Tags: `FLASH1M_V102`

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0382cc`, `0x0383a0`, `0x0383fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0384bc`, `0x038520`, `0x03858c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07e28a`, `0x109258`, `0x10caa6`, `0x1e42e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
