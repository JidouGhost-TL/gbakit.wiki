# Hoshi no Kirby - Yume no Izumi Deluxe

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/A7KJ-r0-4d306911d2d7bad5.html)** · **[Save Format Map](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe-Save-map)**

- **Full Release Title:** Hoshi no Kirby - Yume no Izumi Deluxe (Japan)
- **Game Code / Family:** `A7KJ` / `A7K`
- **Release Key:** `A7KJ-r0-4d306911d2d7bad5`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Hoshi no Kirby - Yume no Izumi Deluxe Save Map](Hoshi-no-Kirby-Yume-no-Izumi-Deluxe-Save-map)**.

- **Sample Save File:** [Download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hoshi-no-kirby-yume-no-izumi-deluxe/hoshi-no-kirby-yume-no-izumi-deluxe.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hoshi-no-kirby-yume-no-izumi-deluxe/save-format.json)
- **Confidence:** `LOW`
- **Mapped Fields:** `6` · **Caller Chains:** `0` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `151` ROM pointer tables (`≥32` entries, `27` `≥200`) · `0` relative `u32` TOCs · `338` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003668`, `0x0036f8`, `0x003838` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x00080c`, `0x003e78`, `0x004328`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x3396c4`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0cf22e`, `0x139efa`, `0x2533f8`, `0x25b754`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
