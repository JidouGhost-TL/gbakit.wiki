# Kidou Senshi Gundam Seed - Tomo to Kimi to Koko de.

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BGNJ-r0-ae8226e3f7578022.html)**

- **Full Release Title:** Kidou Senshi Gundam Seed - Tomo to Kimi to Koko de. (Japan)
- **Game Code / Family:** `BGNJ` / `BGN`
- **Release Key:** `BGNJ-r0-ae8226e3f7578022`
- **Engine / SDK Community:** `comm-013`
- **Battery Save Media:** `None / unknown`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `22` · LZ77 `0x11/12`: `59` · Huffman `0x13`: `17` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `33` ROM pointer tables (`≥32` entries, `1` `≥200`) · `0` relative `u32` TOCs · `176` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **Game Boy Player Enhanced (Logo)**
- **Game Boy Player Enhanced (Logo):** Official 18 KB GBP boot logo (`rgb555_indigo_palette_32b`) @ `0x068b18`
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche--rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x2f0698`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bd812`, `0x0e02a8`, `0x0e541a`, `0x0e6754`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
