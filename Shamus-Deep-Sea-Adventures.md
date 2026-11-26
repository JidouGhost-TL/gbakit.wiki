# Shamu's Deep Sea Adventures

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BBAE-r0-c35e3e7eb2db8101.html)** · **[Save Format Map](Shamus-Deep-Sea-Adventures-Save-map)**

- **Full Release Title:** Shamu's Deep Sea Adventures (USA)
- **Game Code / Family:** `BBAE` / `BBA`
- **Release Key:** `BBAE-r0-c35e3e7eb2db8101`
- **Engine / SDK Community:** `comm-006`
- **Battery Save Media:** `EEPROM 4K`

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Shamu's Deep Sea Adventures Save Map](Shamus-Deep-Sea-Adventures-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shamus-deep-sea-adventures/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `2` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V126`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,723,237 B (1.64 MiB) (5.14%) | 919 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 252 B (0.00%) | 1 |
| **Unknown** | 31,830,943 B (30.36 MiB) (94.86%) | 877 |
| **Total ROM Size** | 33,554,432 B (32.00 MiB) | 1,797 |
| **Coverage %** | **5.14%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 959 / 1,797 (53.37%) | — |

- **Top Identified Formats:** `audio.krawall-sample` (138 · 1,529,125 B (1.46 MiB)) · `gfx.gba-palette` (780 · 193,920 B (189.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x007809A0` | 5,177,124 B (4.94 MiB) | `1.004` bits/B | 0 |
| `0x01BC88F0` | 4,421,140 B (4.22 MiB) | `0.043` bits/B | 0 |
| `0x016F0020` | 1,748,872 B (1.67 MiB) | `0.714` bits/B | 0 |
| `0x005D087C` | 1,508,352 B (1.44 MiB) | `6.889` bits/B | 0 |
| `0x014A8684` | 948,604 B (926.4 KiB) | `0.776` bits/B | 0 |

- **Download Asset Map:** [`BBAE-r0-c35e3e7eb2db8101.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BBAE-r0-c35e3e7eb2db8101.asset-map.json.gz) (118,419 B (115.6 KiB))

```sh
gzip -dk BBAE-r0-c35e3e7eb2db8101.asset-map.json.gz && gbakit map verify rom.gba BBAE-r0-c35e3e7eb2db8101.asset-map.json
gbakit assets export rom.gba --asset-map BBAE-r0-c35e3e7eb2db8101.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`167` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `2` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `194` ROM pointer tables (`≥32` entries, `4` `≥200`) · `8` relative `u32` TOCs · `547` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x52839a`, `0x7227e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
