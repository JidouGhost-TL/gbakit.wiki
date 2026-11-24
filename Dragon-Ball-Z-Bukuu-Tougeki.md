# Dragon Ball Z - Bukuu Tougeki

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AZJJ-r0-1aa47934a937cdf1.html)** · **[Save Format Map](Dragon-Ball-Z-Bukuu-Tougeki-Save-map)**

- **Full Release Title:** Dragon Ball Z - Bukuu Tougeki (Japan)
- **Game Code / Family:** `AZJJ` / `AZJ`
- **Release Key:** `AZJJ-r0-1aa47934a937cdf1`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/AZJJ-r0-1aa47934a937cdf1-boot.png) ![Loaded](screenshots/AZJJ-r0-1aa47934a937cdf1-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Dragon Ball Z - Bukuu Tougeki Save Map](Dragon-Ball-Z-Bukuu-Tougeki-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/dragon-ball-z-bukuu-tougeki/dragon-ball-z-bukuu-tougeki.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/dragon-ball-z-bukuu-tougeki/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `16` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`48` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `17` · LZ77 `0x11/12`: `33` · Huffman `0x13`: `14` · RLE `0x14/15`: `19`
- **Scene & Packaging Footprint:** `85` ROM pointer tables (`≥32` entries, `22` `≥200`) · `80` relative `u32` TOCs · `170` OAM metasprite hits · FourCC archives: `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x00196c`, `0x0019ec`, `0x001a18` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x001d68`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b2b52`, `0x0bae8e`, `0x0bead0`, `0x0cdd86`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
