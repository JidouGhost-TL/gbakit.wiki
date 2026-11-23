# Kunio-kun Nekketsu Collection 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B9CJ-r0-90ac9e05cb65c48d.html)** · **[Save Format Map](Kunio-kun-Nekketsu-Collection-3-Save-map)**

- **Full Release Title:** Kunio-kun Nekketsu Collection 3 (Japan)
- **Game Code / Family:** `B9CJ` / `B9C`
- **Release Key:** `B9CJ-r0-90ac9e05cb65c48d`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/B9CJ-r0-90ac9e05cb65c48d-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kunio-kun Nekketsu Collection 3 Save Map](Kunio-kun-Nekketsu-Collection-3-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kunio-kun-nekketsu-collection-3/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: none

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0008dc`, `0x000910` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d70`, `0x005e78`, `0x00621c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x00799e`, `0x0b3f5a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
