# Kirby - Nightmare in Dream Land

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A7KE-r0-caa4e11b61022579.html)** · **[Save Format Map](Kirby-Nightmare-in-Dream-Land-Save-map)**

- **Full Release Title:** Kirby - Nightmare in Dream Land (USA)
- **Game Code / Family:** `A7KE` / `A7K`
- **Release Key:** `A7KE-r0-caa4e11b61022579`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Kirby - Nightmare in Dream Land Save Map](Kirby-Nightmare-in-Dream-Land-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/kirby-nightmare-in-dream-land/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `11` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `151` ROM pointer tables (`≥32` entries, `27` `≥200`) · `0` relative `u32` TOCs · `338` OAM metasprite hits

### Verified ROM Offsets & Notes (HAL Laboratory / Nintendo · Platformer)

- **Verified Text Encoding:** Tile-graphic / sprite font UI (minimal uncompressed text)
- **Archive Structure:** BIOS LZ77 + HAL custom compressed level/metatile/entity banks
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003948`, `0x0039d8`, `0x003b18` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x000820`, `0x004158`, `0x004608`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x5bd61c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cfa76`, `0x13a742`, `0x253c40`, `0x25bf9c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
