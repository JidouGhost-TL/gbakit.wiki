# Spy Hunter

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AHNE-r0-cf32ee296ac04fd6.html)** · **[Save Format Map](Spy-Hunter-Save-map)**

- **Full Release Title:** Spy Hunter (USA) (En,Ja,Fr,De,Es)
- **Game Code / Family:** `AHNE` / `AHN`
- **Release Key:** `AHNE-r0-cf32ee296ac04fd6`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Spy Hunter Save Map](Spy-Hunter-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/spy-hunter/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,600,885 B (1.53 MiB) (19.08%) | 1,598 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 281,184 B (274.6 KiB) (3.35%) | 1 |
| **Unknown** | 6,506,539 B (6.21 MiB) (77.56%) | 1,497 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 3,096 |
| **Coverage %** | **22.44%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,628 / 3,096 (52.58%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (94 · 1,060,442 B (1.01 MiB)) · `compress.bios-rle` (401 · 406,467 B (396.9 KiB)) · `gfx.gba-palette` (1,101 · 133,152 B (130.0 KiB)) · `audio.m4a-song-table` (1 · 632 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00696428` | 326,292 B (318.6 KiB) | `7.159` bits/B | 0 |
| `0x0064052C` | 275,456 B (269.0 KiB) | `7.252` bits/B | 0 |
| `0x00066FAC` | 234,312 B (228.8 KiB) | `3.717` bits/B | 0 |
| `0x00750894` | 228,984 B (223.6 KiB) | `7.054` bits/B | 0 |
| `0x0078872C` | 193,824 B (189.3 KiB) | `7.142` bits/B | 0 |

- **Download Asset Map:** [`AHNE-r0-cf32ee296ac04fd6.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AHNE-r0-cf32ee296ac04fd6.asset-map.json.gz) (157,143 B (153.5 KiB))

```sh
gzip -dk AHNE-r0-cf32ee296ac04fd6.asset-map.json.gz && gbakit map verify rom.gba AHNE-r0-cf32ee296ac04fd6.asset-map.json
gbakit assets export rom.gba --asset-map AHNE-r0-cf32ee296ac04fd6.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`284` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `1` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `32` ROM pointer tables (`≥32` entries, `7` `≥200`) · `6` relative `u32` TOCs · `263` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 📺 GameCube Joybus, 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0278d8`, `0x02798c`, `0x0279e0` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0276b4`, `0x027a78`
- **GameCube Joybus:** Register `REG_JOY_TRANS` (`0x04000154`) literal at offset `0x50f318`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x53b862`, `0x53e064`, `0x564b10`, `0x58ade4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
