# Goemon - New Age Shutsudou!

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AGNJ-r0-4e98448d88b22666.html)** · **[Save Format Map](Goemon-New-Age-Shutsudou-Save-map)**

- **Full Release Title:** Goemon - New Age Shutsudou! (Japan)
- **Game Code / Family:** `AGNJ` / `AGN`
- **Release Key:** `AGNJ-r0-4e98448d88b22666`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AGNJ-r0-4e98448d88b22666-boot.png) ![Loaded](screenshots/AGNJ-r0-4e98448d88b22666-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Goemon - New Age Shutsudou! Save Map](Goemon-New-Age-Shutsudou-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/goemon-new-age-shutsudou/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,754,439 B (1.67 MiB) (41.83%) | 682 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 100,316 B (98.0 KiB) (2.39%) | 1 |
| **Unknown** | 2,339,549 B (2.23 MiB) (55.78%) | 578 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 1,261 |
| **Coverage %** | **44.22%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 719 / 1,261 (57.02%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (363 · 1,693,244 B (1.61 MiB)) · `gfx.gba-palette` (313 · 55,136 B (53.8 KiB)) · `compress.bios-rle` (2 · 3,937 B (3.8 KiB)) · `audio.m4a-song-table` (1 · 1,656 B (1.6 KiB)) · `compress.bios-huffman` (2 · 274 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0004B778` | 477,300 B (466.1 KiB) | `6.629` bits/B | 8 |
| `0x000C1C50` | 182,392 B (178.1 KiB) | `6.714` bits/B | 0 |
| `0x00197CF4` | 159,064 B (155.3 KiB) | `7.123` bits/B | 1 |
| `0x00101B70` | 136,140 B (132.9 KiB) | `6.722` bits/B | 0 |
| `0x001403C0` | 134,224 B (131.1 KiB) | `6.628` bits/B | 0 |

- **Download Asset Map:** [`AGNJ-r0-4e98448d88b22666.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AGNJ-r0-4e98448d88b22666.asset-map.json.gz) (64,750 B (63.2 KiB))

```sh
gzip -dk AGNJ-r0-4e98448d88b22666.asset-map.json.gz && gbakit map verify rom.gba AGNJ-r0-4e98448d88b22666.asset-map.json
gbakit assets export rom.gba --asset-map AGNJ-r0-4e98448d88b22666.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** LZ77-compressed ASCII (`2` ASCII strings · `2` LZ77 ASCII blocks)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `28` · Huffman `0x13`: `10` · RLE `0x14/15`: `18`
- **Scene & Packaging Footprint:** `15` ROM pointer tables (`≥32` entries, `2` `≥200`) · `0` relative `u32` TOCs · `145` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1de94a`, `0x285940`, `0x286d7c`, `0x2a23e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
