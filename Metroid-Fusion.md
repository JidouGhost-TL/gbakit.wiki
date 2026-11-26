# Metroid Fusion

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AMTE-r0-a56ce3d7f8f3f4f4.html)** · **[Save Format Map](Metroid-Fusion-Save-map)**

- **Full Release Title:** Metroid Fusion (USA)
- **Game Code / Family:** `AMTE` / `AMT`
- **Release Key:** `AMTE-r0-a56ce3d7f8f3f4f4`
- **Engine / SDK Community:** `comm-047`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Metroid Fusion Save Map](Metroid-Fusion-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/metroid-fusion/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `6` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,985,017 B (1.89 MiB) (23.66%) | 2,393 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 398,136 B (388.8 KiB) (4.75%) | 1 |
| **Unknown** | 6,005,455 B (5.73 MiB) (71.59%) | 2,138 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,532 |
| **Coverage %** | **28.41%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,510 / 4,532 (55.38%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (311 · 1,706,261 B (1.63 MiB)) · `gfx.gba-palette` (2,078 · 248,896 B (243.1 KiB)) · `compress.bios-huffman` (2 · 23,708 B (23.2 KiB)) · `audio.m4a-song-table` (1 · 5,960 B (5.8 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x007151F4` | 563,924 B (550.7 KiB) | `6.799` bits/B | 0 |
| `0x0020A178` | 483,456 B (472.1 KiB) | `6.937` bits/B | 0 |
| `0x001A5454` | 362,308 B (353.8 KiB) | `6.433` bits/B | 0 |
| `0x000EE534` | 179,792 B (175.6 KiB) | `5.729` bits/B | 0 |
| `0x000B143C` | 122,116 B (119.3 KiB) | `6.735` bits/B | 0 |

- **Download Asset Map:** [`AMTE-r0-a56ce3d7f8f3f4f4.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AMTE-r0-a56ce3d7f8f3f4f4.asset-map.json.gz) (267,159 B (260.9 KiB))

```sh
gzip -dk AMTE-r0-a56ce3d7f8f3f4f4.asset-map.json.gz && gbakit map verify rom.gba AMTE-r0-a56ce3d7f8f3f4f4.asset-map.json
gbakit assets export rom.gba --asset-map AMTE-r0-a56ce3d7f8f3f4f4.asset-map.json -o out/
```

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
