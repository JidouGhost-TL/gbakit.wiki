# Tottoko Hamutarou 4 - Nijiiro Daikoushin Dechu

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A84J-r0-94fe1a5a479f0720.html)**

- **Full Release Title:** Tottoko Hamutarou 4 - Nijiiro Daikoushin Dechu (Japan)
- **Game Code / Family:** `A84J` / `A84`
- **Release Key:** `A84J-r0-94fe1a5a479f0720`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`50` ASCII strings · `23` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `61` · Huffman `0x13`: `2` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `13` `≥200`) · `35` relative `u32` TOCs · `164` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x1cd5f8`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x05fa1c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x21227e`, `0x3b9a52`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
