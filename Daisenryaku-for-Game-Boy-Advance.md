# Daisenryaku for Game Boy Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/ADSJ-r0-41fbc76313475068.html)** · **[Save Format Map](Daisenryaku-for-Game-Boy-Advance-Save-map)**

- **Full Release Title:** Daisenryaku for Game Boy Advance (Japan)
- **Game Code / Family:** `ADSJ` / `ADS`
- **Release Key:** `ADSJ-r0-41fbc76313475068`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Screenshots

![Boot](screenshots/ADSJ-r0-41fbc76313475068-boot.png) ![Loaded](screenshots/ADSJ-r0-41fbc76313475068-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Daisenryaku for Game Boy Advance Save Map](Daisenryaku-for-Game-Boy-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/daisenryaku-for-game-boy-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `51` · RLE (`0x30`): `3` · Compressed Pointer Tables: `3` · SDK Save Tags: `FLASH_V126`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`4` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `46` · LZ77 `0x11/12`: `279` · Huffman `0x13`: `4` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `12` ROM pointer tables (`≥32` entries, `3` `≥200`) · `0` relative `u32` TOCs · `228` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_512K`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **Mobile Adapter GB (CGB-005)**
- **Mobile Adapter GB (CGB-005):** Mobile System GB HTTP/1.0 + SMTP/POP3 stack
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x02aa98`, `0x02ab78`, `0x02abc0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x02ad44`, `0x0352bc`, `0x0373e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
