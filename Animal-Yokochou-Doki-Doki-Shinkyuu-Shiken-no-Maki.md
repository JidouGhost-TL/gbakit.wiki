# Animal Yokochou - Doki Doki Shinkyuu Shiken! no Maki

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BAXJ-r0-5bc28bab88c47289.html)**

- **Full Release Title:** Animal Yokochou - Doki Doki Shinkyuu Shiken! no Maki (Japan)
- **Game Code / Family:** `BAXJ` / `BAX`
- **Release Key:** `BAXJ-r0-5bc28bab88c47289`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Boot](screenshots/BAXJ-r0-5bc28bab88c47289-boot.png)

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `496` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `SRAM_F_V103`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`37` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `37` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `11` · RLE `0x14/15`: `10`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `0` `≥200`) · `14` relative `u32` TOCs · `97` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x360ade`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x000a74`, `0x000af4`, `0x000b20` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000e8c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1025d8`, `0x10c296`, `0x10f610`, `0x11207e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
