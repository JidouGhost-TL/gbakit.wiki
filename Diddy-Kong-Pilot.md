# Diddy Kong Pilot

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/RARE-r0-08c9b79d4a16ade4.html)** · **[Save Format Map](Diddy-Kong-Pilot-Save-map)**

- **Full Release Title:** Diddy Kong Pilot (Unknown) (Proto) (2003)
- **Game Code / Family:** `RARE` / `RAR`
- **Release Key:** `RARE-r0-08c9b79d4a16ade4`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/RARE-r0-08c9b79d4a16ade4-boot.png) ![Loaded](screenshots/RARE-r0-08c9b79d4a16ade4-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Diddy Kong Pilot Save Map](Diddy-Kong-Pilot-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/diddy-kong-pilot/diddy-kong-pilot.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/diddy-kong-pilot/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `11` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `2` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Custom 16-bit Huffman (`49` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `21` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `6` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `56` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `270` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x01dafc`, `0x01dc3c`, `0x01dd9c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x01d73c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0b6b20`, `0x0b6c56`, `0x5cc8d0`, `0x5d5a46`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
