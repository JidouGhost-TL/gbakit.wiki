# King of Fighters EX 2, The - Howling Blood

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AEXE-r0-d374ada18c16e78c.html)** · **[Save Format Map](King-of-Fighters-EX-2-The-Howling-Blood-Save-map)**

- **Full Release Title:** King of Fighters EX 2, The - Howling Blood (USA)
- **Game Code / Family:** `AEXE` / `AEX`
- **Release Key:** `AEXE-r0-d374ada18c16e78c`
- **Engine / SDK Community:** `comm-004`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[King of Fighters EX 2, The - Howling Blood Save Map](King-of-Fighters-EX-2-The-Howling-Blood-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/king-of-fighters-ex-2-the-howling-blood/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `AEXE` (`AEXE-r0-9b5c8a6d949dfc00`, header family `AEX`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 506,145 B (494.3 KiB) (6.03%) | 1,292 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 91,928 B (89.8 KiB) (1.10%) | 1 |
| **Unknown** | 7,790,535 B (7.43 MiB) (92.87%) | 1,085 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,378 |
| **Coverage %** | **7.13%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,416 / 2,378 (59.55%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (127 · 403,853 B (394.4 KiB)) · `gfx.gba-palette` (1,160 · 95,200 B (93.0 KiB)) · `compress.bios-rle` (3 · 4,492 B (4.4 KiB)) · `audio.m4a-song-table` (1 · 2,408 B (2.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x006310A8` | 722,756 B (705.8 KiB) | `7.061` bits/B | 0 |
| `0x00720200` | 270,432 B (264.1 KiB) | `6.372` bits/B | 0 |
| `0x003FEC01` | 250,855 B (245.0 KiB) | `6.073` bits/B | 0 |
| `0x002E29A4` | 221,992 B (216.8 KiB) | `6.305` bits/B | 0 |
| `0x002AFF93` | 189,993 B (185.5 KiB) | `6.290` bits/B | 0 |

- **Download Asset Map:** [`AEXE-r0-9b5c8a6d949dfc00.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AEXE-r0-9b5c8a6d949dfc00.asset-map.json.gz) (148,629 B (145.1 KiB))

```sh
gzip -dk AEXE-r0-9b5c8a6d949dfc00.asset-map.json.gz && gbakit map verify rom.gba AEXE-r0-9b5c8a6d949dfc00.asset-map.json
gbakit assets export rom.gba --asset-map AEXE-r0-9b5c8a6d949dfc00.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `19` · Huffman `0x13`: `0` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `30` `≥200`) · `84` relative `u32` TOCs · `241` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x08da14`
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x08db10`
- **GameCube Joybus:** Register `REG_JOY_RECV` (`0x04000150`) literal at offset `0x460e24`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x20c2f8`, `0x5c42a2`, `0x6162d0`, `0x637eba` · ARM SWI 0x25 (`0xEF000025`): `0x21ba2c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
