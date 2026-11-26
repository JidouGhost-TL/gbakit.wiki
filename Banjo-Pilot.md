# Banjo-Pilot

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BAJE-r0-cabc774b55191127.html)** · **[Save Format Map](Banjo-Pilot-Save-map)**

- **Full Release Title:** Banjo-Pilot (USA)
- **Game Code / Family:** `BAJE` / `BAJ`
- **Release Key:** `BAJE-r0-cabc774b55191127`
- **Engine / SDK Community:** `comm-002`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Banjo-Pilot Save Map](Banjo-Pilot-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/banjo-pilot/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `8` · RLE (`0x30`): `1` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 180,929 B (176.7 KiB) (1.08%) | 1,063 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 760 B (0.00%) | 1 |
| **Unknown** | 16,595,527 B (15.83 MiB) (98.92%) | 864 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 1,928 |
| **Coverage %** | **1.08%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,120 / 1,928 (58.09%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,057 · 141,344 B (138.0 KiB)) · `audio.rare-sample` (5 · 39,393 B (38.5 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00757020` | 3,837,920 B (3.66 MiB) | `6.825` bits/B | 0 |
| `0x00CFAE84` | 3,165,828 B (3.02 MiB) | `0.280` bits/B | 0 |
| `0x00C80260` | 458,144 B (447.4 KiB) | `6.303` bits/B | 0 |
| `0x001E80B4` | 394,768 B (385.5 KiB) | `0.260` bits/B | 0 |
| `0x00443838` | 329,476 B (321.8 KiB) | `5.451` bits/B | 0 |

- **Download Asset Map:** [`BAJE-r0-cabc774b55191127.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BAJE-r0-cabc774b55191127.asset-map.json.gz) (109,339 B (106.8 KiB))

```sh
gzip -dk BAJE-r0-cabc774b55191127.asset-map.json.gz && gbakit map verify rom.gba BAJE-r0-cabc774b55191127.asset-map.json
gbakit assets export rom.gba --asset-map BAJE-r0-cabc774b55191127.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`76` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `2` · LZ77 `0x11/12`: `5` · Huffman `0x13`: `1` · RLE `0x14/15`: `2`
- **Scene & Packaging Footprint:** `11` ROM pointer tables (`≥32` entries, `3` `≥200`) · `16` relative `u32` TOCs · `197` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x003c00`, `0x02dc94`, `0x02e318` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x003bf8`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0bf834`, `0x3383e0`, `0x5e719e`, `0x8a00d4`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
