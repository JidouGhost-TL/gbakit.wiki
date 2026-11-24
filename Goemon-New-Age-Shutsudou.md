# Goemon - New Age Shutsudou!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGNJ-r0-4e98448d88b22666.html)** · **[Save Format Map](Goemon-New-Age-Shutsudou-Save-map)**

- **Full Release Title:** Goemon - New Age Shutsudou! (Japan)
- **Game Code / Family:** `AGNJ` / `AGN`
- **Release Key:** `AGNJ-r0-4e98448d88b22666`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AGNJ-r0-4e98448d88b22666-boot.png) ![Loaded](screenshots/AGNJ-r0-4e98448d88b22666-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Goemon - New Age Shutsudou! Save Map](Goemon-New-Age-Shutsudou-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/goemon-new-age-shutsudou/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` ASCII strings · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `10` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `145` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1de94a`, `0x285940`, `0x286d7c`, `0x2a23e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
