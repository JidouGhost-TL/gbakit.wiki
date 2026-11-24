# Megaman - Battle Network

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AREE-r0-87bc7257f2f9ed0a.html)**

- **Full Release Title:** Megaman - Battle Network (USA)
- **Game Code / Family:** `AREE` / `ARE`
- **Release Key:** `AREE-r0-87bc7257f2f9ed0a`
- **Engine / SDK Community:** `comm-001`
- **Battery Save Media:** `SRAM 256K`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text · custom 1-byte charmap (base 'A' = 0x79) (`1` ASCII strings · `7` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `9` · Huffman `0x13`: `10` · RLE `0x14/15`: `12`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `2` `≥200`) · `5` relative `u32` TOCs · `220` OAM metasprite hits

### Verified ROM Offsets & Notes (Capcom · Action-RPG)

- **Verified Text Encoding:** Custom 1-byte charmap (0x00=' ', 0x5F='A', 0x79='a') + inline script VM opcodes (0xE5..0xFF: 0xE8=NL, 0xEB=wait, 0xEE=portrait)
- **Sample Text Offset:** `0x6D0FC0`
- **Sample Decoded Text:** `The virus that<E5><0A>s<E8>causing all this<E8>should be close<E5> <EE><01><EB><E9>  <EE><02>Mega`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002c5c`, `0x01da8c`, `0x09bdd4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x180c4c`, `0x181224`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x003878`, `0x09e4a0`, `0x10b2d8`, `0x11766c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
