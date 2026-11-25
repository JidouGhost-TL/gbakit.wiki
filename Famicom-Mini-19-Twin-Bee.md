# Famicom Mini 19 - Twin Bee

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FTWJ-r0-ad87847573efc8f3.html)** · **[Save Format Map](Famicom-Mini-19-Twin-Bee-Save-map)**

- **Full Release Title:** Famicom Mini 19 - Twin Bee (Japan)
- **Game Code / Family:** `FTWJ` / `FTW`
- **Release Key:** `FTWJ-r0-ad87847573efc8f3`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FTWJ-r0-ad87847573efc8f3-boot.png) ![Loaded](screenshots/FTWJ-r0-ad87847573efc8f3-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Famicom Mini 19 - Twin Bee Save Map](Famicom-Mini-19-Twin-Bee-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/famicom-mini-19-twin-bee/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `22` · Huffman `0x13`: `5` · RLE `0x14/15`: `14`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `60` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Wireless Adapter (RFU_V1023)**
- **Wireless Adapter (RFU_V1023):** Nintendo Wireless Adapter (`AGB-015`) SDK `RFU_V1023` + `RFU-MBOOT`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable, 📡 Wireless Adapter
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0057d8`, `0x005b44`, `0x005c9c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000ea4`, `0x005ae8`, `0x005dc4`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x006314`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x024dbc`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `RFU-MBOOT` at offset `0x02927c`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x006320`
- **Nintendo Wireless Adapter (AGB-015):** RFU driver signature `NINTENDOSio32ID` at offset `0x029288`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x00090a`, `0x06d1ae`, `0x06fc8a`, `0x07b404` · SDK signatures: `MBOOT` at `0x006318`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
