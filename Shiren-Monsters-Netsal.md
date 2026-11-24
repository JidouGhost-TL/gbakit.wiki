# Shiren Monsters - Netsal

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ANVJ-r0-31d27522804bb725.html)** · **[Save Format Map](Shiren-Monsters-Netsal-Save-map)**

- **Full Release Title:** Shiren Monsters - Netsal (Japan)
- **Game Code / Family:** `ANVJ` / `ANV`
- **Release Key:** `ANVJ-r0-31d27522804bb725`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Screenshots

![Boot](screenshots/ANVJ-r0-31d27522804bb725-boot.png) ![Loaded](screenshots/ANVJ-r0-31d27522804bb725-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shiren Monsters - Netsal Save Map](Shiren-Monsters-Netsal-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shiren-monsters-netsal/shiren-monsters-netsal.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shiren-monsters-netsal/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `12` · **Caller Chains:** `3` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`56` ASCII strings · `4` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `1`
- **Scene & Packaging Footprint:** `90` ROM pointer tables (`≥32` entries, `4` `≥200`) · `32` relative `u32` TOCs · `215` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x048000`, `0x0483c8`, `0x068ab0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x068f6c`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x000494`
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x000494`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0xce60aa`, `0xd236e0`, `0xd23c38`, `0xdedc6c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
