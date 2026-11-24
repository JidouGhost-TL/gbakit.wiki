# Metroid Fusion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMTE-r0-a56ce3d7f8f3f4f4.html)** · **[Save Format Map](Metroid-Fusion-AMTE-Save-map)**

- **Full Release Title:** Metroid Fusion (USA)
- **Game Code / Family:** `AMTE` / `AMT`
- **Release Key:** `AMTE-r0-a56ce3d7f8f3f4f4`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Metroid Fusion Save Map](Metroid-Fusion-AMTE-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-fusion-amte/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`11` ASCII strings · `4` Shift-JIS runs · `1` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `10` · LZ77 `0x11/12`: `27` · Huffman `0x13`: `11` · RLE `0x14/15`: `15`
- **Scene & Packaging Footprint:** `149` ROM pointer tables (`≥32` entries, `10` `≥200`) · `0` relative `u32` TOCs · `472` OAM metasprite hits

### Verified ROM Offsets & Notes (Nintendo R&D1 · Action-Adventure)

- **Verified Text Encoding:** 16-bit LE custom charmap (0x0040=' ', 0x0081='A', 0x00C1='a', 0xFE00=NL, 0xFD00=page, 0x81xx=color)
- **Sample String Offset:** `0x70E8F0`
- **Sample Decoded Text:** `la<FE00><8103>vacuna metroide<8100><004E><FD00>Lo`
- **Room Header:** `0x3C2D00` (60 bytes)
- **Room Dimensions (Metatiles):** `34×14` metatiles
- **Room Layers:** bg0 `0x46fb93`, bg1 `0x46fa93`, bg2 `0x46f9d8`, clipdata `0x46f99c`
- **Sprite Spawn List:** `0x46fb90`
- **Sprite Spawn Format:** 3-byte (Y, X, Slot|ID), terminated by FF FF FF
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** RCNT mode literal `0x0000c304` (`0xC000` mode) at offset `0x07ee68`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x13050e`, `0x130b5a`, `0x147334`, `0x15bcd4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
