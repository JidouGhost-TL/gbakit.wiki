# Ultimate Card Games

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BUCE-r1-1cb43fee141440f0.html)** · **[Save Format Map](Ultimate-Card-Games-Save-map)**

- **Full Release Title:** Ultimate Card Games (USA) (Rev 1)
- **Game Code / Family:** `BUCE` / `BUC`
- **Release Key:** `BUCE-r1-1cb43fee141440f0`
- **Engine / SDK Community:** `comm-005`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/BUCE-r1-1cb43fee141440f0-boot.png) ![Loaded](screenshots/BUCE-r1-1cb43fee141440f0-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Ultimate Card Games Save Map](Ultimate-Card-Games-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/ultimate-card-games/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `3` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BUCE` (`BUCE-r2-e7de28d3a0d68fdb`, header family `BUC`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 1,813,615 B (1.73 MiB) (43.24%) | 497 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 21,728 B (21.2 KiB) (0.52%) | 1 |
| **Unknown** | 2,358,961 B (2.25 MiB) (56.24%) | 445 |
| **Total ROM Size** | 4,194,304 B (4.00 MiB) | 943 |
| **Coverage %** | **43.76%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 505 / 943 (53.55%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (49 · 1,685,180 B (1.61 MiB)) · `gfx.gba-palette` (444 · 118,848 B (116.1 KiB)) · `audio.sonix-sample` (2 · 5,043 B (4.9 KiB)) · `rom.multiboot` (1 · 4,352 B (4.2 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x001A08B8` | 396,384 B (387.1 KiB) | `5.065` bits/B | 0 |
| `0x0012202C` | 197,960 B (193.3 KiB) | `5.752` bits/B | 0 |
| `0x0020A780` | 155,700 B (152.1 KiB) | `3.528` bits/B | 0 |
| `0x000B2B38` | 143,052 B (139.7 KiB) | `3.276` bits/B | 0 |
| `0x000070C4` | 106,048 B (103.6 KiB) | `7.001` bits/B | 0 |

- **Download Asset Map:** [`BUCE-r2-e7de28d3a0d68fdb.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BUCE-r2-e7de28d3a0d68fdb.asset-map.json.gz) (60,884 B (59.5 KiB))

```sh
gzip -dk BUCE-r2-e7de28d3a0d68fdb.asset-map.json.gz && gbakit map verify rom.gba BUCE-r2-e7de28d3a0d68fdb.asset-map.json
gbakit assets export rom.gba --asset-map BUCE-r2-e7de28d3a0d68fdb.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Plain ASCII (uncompressed) (`1,021` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `7` · Huffman `0x13`: `1` · RLE `0x14/15`: `3`
- **Scene & Packaging Footprint:** `38` ROM pointer tables (`≥32` entries, `3` `≥200`) · `3` relative `u32` TOCs · `256` OAM metasprite hits · FourCC archives: `MThd`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x096a14`, `0x096ab4`, `0x096bb4` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x09785c`, `0x097f00`, `0x098910`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x0a5632`, `0x289d5e`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
