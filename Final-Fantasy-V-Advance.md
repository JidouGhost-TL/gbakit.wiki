# Final Fantasy V Advance

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BZ5E-r0-55c5f8222759b556.html)** · **[Save Format Map](Final-Fantasy-V-Advance-Save-map)**

- **Full Release Title:** Final Fantasy V Advance (USA)
- **Game Code / Family:** `BZ5E` / `BZ5`
- **Release Key:** `BZ5E-r0-55c5f8222759b556`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `SRAM 256K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Final Fantasy V Advance Save Map](Final-Fantasy-V-Advance-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fantasy-v-advance/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `7` · **Caller Chains:** `1` · **Python-Verified Checksums:** `1`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,680,935 B (1.60 MiB) (20.04%) | 2,501 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 1,003,936 B (980.4 KiB) (11.97%) | 1 |
| **Unknown** | 5,703,737 B (5.44 MiB) (67.99%) | 2,241 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 4,743 |
| **Coverage %** | **32.01%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,534 / 4,743 (53.43%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (1,026 · 1,487,287 B (1.42 MiB)) · `gfx.gba-palette` (1,473 · 191,136 B (186.7 KiB)) · `audio.m4a-song-table` (1 · 2,320 B (2.3 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x003F35C4` | 3,242,140 B (3.09 MiB) | `7.438` bits/B | 8 |
| `0x00364224` | 584,336 B (570.6 KiB) | `6.067` bits/B | 0 |
| `0x00061534` | 70,860 B (69.2 KiB) | `6.595` bits/B | 0 |
| `0x00101BA4` | 67,180 B (65.6 KiB) | `6.684` bits/B | 0 |
| `0x00081CEC` | 61,736 B (60.3 KiB) | `6.554` bits/B | 0 |

- **Download Asset Map:** [`BZ5E-r0-55c5f8222759b556.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BZ5E-r0-55c5f8222759b556.asset-map.json.gz) (242,006 B (236.3 KiB))

```sh
gzip -dk BZ5E-r0-55c5f8222759b556.asset-map.json.gz && gbakit map verify rom.gba BZ5E-r0-55c5f8222759b556.asset-map.json
gbakit assets export rom.gba --asset-map BZ5E-r0-55c5f8222759b556.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`29` ASCII strings · `22` Shift-JIS runs · `5` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `13` · LZ77 `0x11/12`: `21` · Huffman `0x13`: `6` · RLE `0x14/15`: `7`
- **Scene & Packaging Footprint:** `66` ROM pointer tables (`≥32` entries, `18` `≥200`) · `153` relative `u32` TOCs · `225` OAM metasprite hits · FourCC archives: `TEXT`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot
- **GameCube Joybus:** Register `REG_JOYCNT` (`0x04000140`) literal at offset `0x21fc98`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1f3dec`, `0x2187b8`, `0x22f9f8`, `0x2afc22`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
