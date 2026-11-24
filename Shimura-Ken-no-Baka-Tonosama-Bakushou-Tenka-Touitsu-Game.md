# Shimura Ken no Baka Tonosama - Bakushou Tenka Touitsu Game

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A64J-r0-fa0f36f5b4418aff.html)** · **[Save Format Map](Shimura-Ken-no-Baka-Tonosama-Bakushou-Tenka-Touitsu-Game-Save-map)**

- **Full Release Title:** Shimura Ken no Baka Tonosama - Bakushou Tenka Touitsu Game (Japan)
- **Game Code / Family:** `A64J` / `A64`
- **Release Key:** `A64J-r0-fa0f36f5b4418aff`
- **Engine / SDK Community:** `comm-034`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Live VRAM Tiles](screenshots/A64J-r0-fa0f36f5b4418aff-vram.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shimura Ken no Baka Tonosama - Bakushou Tenka Touitsu Game Save Map](Shimura-Ken-no-Baka-Tonosama-Bakushou-Tenka-Touitsu-Game-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shimura-ken-no-baka-tonosama-bakushou-tenka-touitsu-game/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `0` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V122`, `EEPROM_V122`
- **Live mGBA VRAM/PRAM Probe (600f):** `1240` non-zero tiles · `32` active palettes · VRAM ROM matches: `5/159` · PRAM ROM matches: `4/4`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`9` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `3` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `1` · RLE `0x14/15`: `5`
- **Scene & Packaging Footprint:** `7` ROM pointer tables (`≥32` entries, `0` `≥200`) · `2` relative `u32` TOCs · `313` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x002698`, `0x0026d0`, `0x0027f0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00268c`, `0x003af8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
