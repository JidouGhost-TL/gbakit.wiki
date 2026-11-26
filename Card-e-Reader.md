# Card e-Reader

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/PEAJ-r0-4755881082d2b6af.html)**

- **Full Release Title:** Card e-Reader (Japan)
- **Game Code / Family:** `PEAJ` / `PEA`
- **Release Key:** `PEAJ-r0-4755881082d2b6af`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `None / unknown`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 50,061 B (48.9 KiB) (1.19%) | 249 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 62,324 B (60.9 KiB) (1.49%) | 1 |
| **Unknown** | 4,081,919 B (3.89 MiB) (97.32%) | 231 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 481 |
| **Coverage %** | **2.68%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 258 / 481 (53.64%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (232 · 34,784 B (34.0 KiB)) · `compress.bios-lz77` (15 · 12,053 B (11.8 KiB)) · `audio.m4a-song-table` (1 · 3,032 B (3.0 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0020450C` | 396,536 B (387.2 KiB) | `6.389` bits/B | 0 |
| `0x000A94E8` | 356,896 B (348.5 KiB) | `6.533` bits/B | 0 |
| `0x002C529C` | 353,084 B (344.8 KiB) | `5.669` bits/B | 0 |
| `0x00182814` | 254,100 B (248.1 KiB) | `6.327` bits/B | 0 |
| `0x00147ED4` | 239,904 B (234.3 KiB) | `6.490` bits/B | 0 |

- **Download Asset Map:** [`PEAJ-r0-4755881082d2b6af.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/PEAJ-r0-4755881082d2b6af.asset-map.json.gz) (31,884 B (31.1 KiB))

```sh
gzip -dk PEAJ-r0-4755881082d2b6af.asset-map.json.gz && gbakit map verify rom.gba PEAJ-r0-4755881082d2b6af.asset-map.json
gbakit assets export rom.gba --asset-map PEAJ-r0-4755881082d2b6af.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`9` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `16` · LZ77 `0x11/12`: `31` · Huffman `0x13`: `13` · RLE `0x14/15`: `42`
- **Scene & Packaging Footprint:** `9` ROM pointer tables (`≥32` entries, `1` `≥200`) · `1` relative `u32` TOCs · `252` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Firmware**
- **e-Reader Firmware:** Official Nintendo e-Reader / Card e-Reader+ optical scanner firmware (`vpk0`)
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x04de22`, `0x0a318c`, `0x1304aa`, `0x14037a`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
