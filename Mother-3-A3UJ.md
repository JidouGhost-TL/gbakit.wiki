# Mother 3

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A3UJ-r0-df2d790116aa51de.html)**

- **Full Release Title:** Mother 3 (Japan) (Virtual Console)
- **Game Code / Family:** `A3UJ` / `A3U`
- **Release Key:** `A3UJ-r0-df2d790116aa51de`
- **Engine / SDK Community:** `comm-009`
- **Battery Save Media:** `Flash 512K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`18` ASCII strings · `6` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `53` ROM pointer tables (`≥32` entries, `1` `≥200`) · `288` relative `u32` TOCs · `346` OAM metasprite hits

### Verified ROM Offsets & Notes (Brownie Brown / HAL / Nintendo · RPG)

- **Verified Text Encoding:** 16-bit LE custom charmap ('A'=0x00DC, Japanese kana/kanji + Latin in 16-bit code units)
- **Sample Text Offset:** `0xD2AED0`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x0c7de8`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1e8272`, `0x1eabf2`, `0x40cfa6`, `0x45e3e4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
