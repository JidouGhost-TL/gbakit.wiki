# Minna no Soft Series - Zooo

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BMZJ-r0-c2361805590bfd6f.html)**

- **Full Release Title:** Minna no Soft Series - Zooo (Japan)
- **Game Code / Family:** `BMZJ` / `BMZ`
- **Release Key:** `BMZJ-r0-c2361805590bfd6f`
- **Engine / SDK Community:** `comm-057`
- **Battery Save Media:** `None / unknown`

## Screenshots

![Live VRAM Tiles](screenshots/BMZJ-r0-c2361805590bfd6f-vram.png)

## Assets, Graphics & Audio

- **Live mGBA VRAM/PRAM Probe (600f):** `1148` non-zero tiles · `27` active palettes · VRAM ROM matches: `0/149` · PRAM ROM matches: `1/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `20` · LZ77 `0x11/12`: `44` · Huffman `0x13`: `11` · RLE `0x14/15`: `13`
- **Scene & Packaging Footprint:** `24` ROM pointer tables (`≥32` entries, `4` `≥200`) · `2` relative `u32` TOCs · `147` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x005c04`, `0x005ca8`, `0x00637c` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x005d78`, `0x005df4`, `0x005f3c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x043b2e`, `0x0aad5e`, `0x2b3144`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
