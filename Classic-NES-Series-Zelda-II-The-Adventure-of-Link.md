# Classic NES Series - Zelda II - The Adventure of Link

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/FLBE-r0-732560be6c6957b8.html)** · **[Save Format Map](Classic-NES-Series-Zelda-II-The-Adventure-of-Link-Save-map)**

- **Full Release Title:** Classic NES Series - Zelda II - The Adventure of Link (USA, Europe)
- **Game Code / Family:** `FLBE` / `FLB`
- **Release Key:** `FLBE-r0-732560be6c6957b8`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/FLBE-r0-732560be6c6957b8-boot.png) ![Loaded](screenshots/FLBE-r0-732560be6c6957b8-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Classic NES Series - Zelda II - The Adventure of Link Save Map](Classic-NES-Series-Zelda-II-The-Adventure-of-Link-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/classic-nes-series-zelda-ii-the-adventure-of-link/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 6,400 B (6.2 KiB) (0.61%) | 30 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 0 B (0.00%) | 0 |
| **Unknown** | 1,042,176 B (1017.8 KiB) (99.39%) | 30 |
| **Total ROM Size** | 1,048,576 B (1.00 MiB) | 60 |
| **Coverage %** | **0.61%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 29 / 60 (48.33%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (29 · 6,208 B (6.1 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00080C10` | 521,200 B (509.0 KiB) | `7.498` bits/B | 0 |
| `0x00046230` | 112,488 B (109.9 KiB) | `2.577` bits/B | 0 |
| `0x00004A50` | 104,528 B (102.1 KiB) | `7.087` bits/B | 0 |
| `0x00031D04` | 82,732 B (80.8 KiB) | `2.930` bits/B | 0 |
| `0x000701D0` | 67,648 B (66.1 KiB) | `2.890` bits/B | 0 |

- **Download Asset Map:** [`FLBE-r0-732560be6c6957b8.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/FLBE-r0-732560be6c6957b8.asset-map.json.gz) (4,253 B (4.2 KiB))

```sh
gzip -dk FLBE-r0-732560be6c6957b8.asset-map.json.gz && gbakit map verify rom.gba FLBE-r0-732560be6c6957b8.asset-map.json
gbakit assets export rom.gba --asset-map FLBE-r0-732560be6c6957b8.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text
- **Font & VWF Indicators:** VWF width table: `No` · Uncompressed 1bpp font: `No` · BIOS SWIs: BitUnPack `0x10`: `14` · LZ77 `0x11/12`: `6` · Huffman `0x13`: `5` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `0` ROM pointer tables (`≥32` entries, `0` `≥200`) · `0` relative `u32` TOCs · `797` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a8750`, `0x0afc28`, `0x0e9502`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
