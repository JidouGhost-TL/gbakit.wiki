# World Advance Soccer - Shouri e no Michi

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/AASJ-r0-36ad536b79475515.html)** · **[Save Format Map](World-Advance-Soccer-Shouri-e-no-Michi-Save-map)**

- **Full Release Title:** World Advance Soccer - Shouri e no Michi (Japan)
- **Game Code / Family:** `AASJ` / `AAS`
- **Release Key:** `AASJ-r0-36ad536b79475515`
- **Engine / SDK Community:** `unclustered`
- **Battery Save Media:** `EEPROM 64K`

## Screenshots

![Boot](screenshots/AASJ-r0-36ad536b79475515-boot.png) ![Loaded](screenshots/AASJ-r0-36ad536b79475515-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[World Advance Soccer - Shouri e no Michi Save Map](World-Advance-Soccer-Shouri-e-no-Michi-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/world-advance-soccer-shouri-e-no-michi/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 59,304 B (57.9 KiB) (0.71%) | 1,192 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 658,024 B (642.6 KiB) (7.84%) | 1 |
| **Unknown** | 7,671,280 B (7.32 MiB) (91.45%) | 985 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 2,178 |
| **Coverage %** | **8.55%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 1,310 / 2,178 (60.15%) | — |

- **Top Identified Formats:** `gfx.gba-palette` (1,190 · 58,720 B (57.3 KiB)) · `audio.m4a-song-table` (1 · 392 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x0058E0AC` | 878,084 B (857.5 KiB) | `7.418` bits/B | 4 |
| `0x00668380` | 790,068 B (771.6 KiB) | `7.516` bits/B | 0 |
| `0x004A4F5C` | 287,052 B (280.3 KiB) | `4.060` bits/B | 0 |
| `0x00303358` | 205,476 B (200.7 KiB) | `3.781` bits/B | 0 |
| `0x004688E0` | 202,928 B (198.2 KiB) | `5.992` bits/B | 0 |

- **Download Asset Map:** [`AASJ-r0-36ad536b79475515.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/AASJ-r0-36ad536b79475515.asset-map.json.gz) (132,449 B (129.3 KiB))

```sh
gzip -dk AASJ-r0-36ad536b79475515.asset-map.json.gz && gbakit map verify rom.gba AASJ-r0-36ad536b79475515.asset-map.json
gbakit assets export rom.gba --asset-map AASJ-r0-36ad536b79475515.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** 16-bit / UTF-16LE text (`6` ASCII strings)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `0` · LZ77 `0x11/12`: `0` · Huffman `0x13`: `0` · RLE `0x14/15`: `0`
- **Scene & Packaging Footprint:** `26` ROM pointer tables (`≥32` entries, `7` `≥200`) · `0` relative `u32` TOCs · `207` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x09ca98`, `0x09cad8`, `0x09ccec` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x09cddc`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x694824`, `0x6a91a6`, `0x6a9aea`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
