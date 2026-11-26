# Classic NES Series - Excitebike

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FEBE-r0-6c89e0e30f355a47.html)** · **[Save Format Map](Classic-NES-Series-Excitebike-Save-map)**

- **Full Release Title:** Classic NES Series - Excitebike (USA, Europe)
- **Game Code / Family:** `FEBE` / `FEB`
- **Release Key:** `FEBE-r0-6c89e0e30f355a47`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FEBE-r0-6c89e0e30f355a47-boot.png) ![Loaded](screenshots/FEBE-r0-6c89e0e30f355a47-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Excitebike Save Map](Classic-NES-Series-Excitebike-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-excitebike/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,600 B (1.6 KiB) (0.15%) | 15 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,046,976 B (1022.4 KiB) (99.85%) | 15 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 30 |
| **Coverage %** | **0.15%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 15 / 30 (50.00%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (14 · 1,408 B (1.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x000800E8` | 524,056 B (511.8 KiB) | `8.000` bits/B | 0 |
| `0x00002594` | 514,868 B (502.8 KiB) | `7.995` bits/B | 1 |
| `0x000000C0` | 2,828 B (2.8 KiB) | `6.392` bits/B | 0 |
| `0x00000C68` | 2,396 B (2.3 KiB) | `5.929` bits/B | 0 |
| `0x00001BE0` | 908 B | `4.802` bits/B | 0 |

- **Download Asset Map:** [`FEBE-r0-6c89e0e30f355a47.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FEBE-r0-6c89e0e30f355a47.asset-map.json.gz) (2,133 B (2.1 KiB))

```sh
gzip -dk FEBE-r0-6c89e0e30f355a47.asset-map.json.gz && gbakit map verify rom.gba FEBE-r0-6c89e0e30f355a47.asset-map.json
gbakit assets export rom.gba --asset-map FEBE-r0-6c89e0e30f355a47.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `9` · LZ77 `0x11/12`: `23` · Huffman `0x13`: `11` · RLE `0x14/15`: `16`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `42` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x035424`, `0x072b74`, `0x09e0a6`, `0x0a1f5c`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
