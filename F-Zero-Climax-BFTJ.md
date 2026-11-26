# F-Zero - Climax

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/BFTJ-r0-7602b6bc997e4932.html)** · **[Save Format Map](F-Zero-Climax-BFTJ-Save-map)**

- **Full Release Title:** F-Zero - Climax (Japan) (Virtual Console)
- **Game Code / Family:** `BFTJ` / `BFT`
- **Release Key:** `BFTJ-r0-7602b6bc997e4932`
- **Engine / SDK Community:** `comm-011`
- **Battery Save Media:** `Flash 1M`

## Screenshots

![Boot](screenshots/BFTJ-r0-7602b6bc997e4932-boot.png) ![Loaded](screenshots/BFTJ-r0-7602b6bc997e4932-loaded.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[F-Zero - Climax Save Map](F-Zero-Climax-BFTJ-Save-map)**.

- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/f-zero-climax-bftj/save-format.json)
- **Confidence:** `HIGH`
- **Mapped Fields:** `4` · **Caller Chains:** `2` · **Python-Verified Checksums:** `0`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `653` · RLE (`0x30`): `22` · Compressed Pointer Tables: `8` · SDK Save Tags: `FLASH1M_V102`

## Asset Map (`formatkit.asset-map.v1`)

> *Family representative map from `BFTJ` (`BFTJ-r0-80567cd4a90a1691`, header family `BFT`).*

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 2,952,327 B (2.82 MiB) (17.60%) | 2,775 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 280 B (0.00%) | 1 |
| **Unknown** | 13,824,609 B (13.18 MiB) (82.40%) | 2,532 |
| **Total ROM Size** | 16,777,216 B (16.00 MiB) | 5,308 |
| **Coverage %** | **17.60%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 2,938 / 5,308 (55.35%) | — |

- **Top Identified Formats:** `compress.bios-lz77` (648 · 1,746,922 B (1.67 MiB)) · `rom.multiboot` (10 · 795,208 B (776.6 KiB)) · `gfx.gba-palette` (2,102 · 363,904 B (355.4 KiB)) · `compress.bios-huffman` (2 · 39,062 B (38.1 KiB)) · `compress.bios-rle` (11 · 3,527 B (3.4 KiB)) · `audio.m4a-song-table` (1 · 3,512 B (3.4 KiB)) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x00DCA618` | 2,316,496 B (2.21 MiB) | `0.103` bits/B | 0 |
| `0x008ECDBC` | 461,224 B (450.4 KiB) | `5.056` bits/B | 0 |
| `0x00ACBCA4` | 452,724 B (442.1 KiB) | `5.344` bits/B | 0 |
| `0x0099BBDC` | 410,872 B (401.2 KiB) | `5.177` bits/B | 0 |
| `0x00893BFC` | 364,480 B (355.9 KiB) | `5.303` bits/B | 0 |

- **Download Asset Map:** [`BFTJ-r0-80567cd4a90a1691.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/BFTJ-r0-80567cd4a90a1691.asset-map.json.gz) (297,465 B (290.5 KiB))

```sh
gzip -dk BFTJ-r0-80567cd4a90a1691.asset-map.json.gz && gbakit map verify rom.gba BFTJ-r0-80567cd4a90a1691.asset-map.json
gbakit assets export rom.gba --asset-map BFTJ-r0-80567cd4a90a1691.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Shift-JIS (uncompressed) (`1` ASCII strings · `200` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `12` · LZ77 `0x11/12`: `26` · Huffman `0x13`: `10` · RLE `0x14/15`: `23`
- **Scene & Packaging Footprint:** `76` ROM pointer tables (`≥32` entries, `8` `≥200`) · `13` relative `u32` TOCs · `283` OAM metasprite hits
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Password System

- **Save Media:** battery-backed (`FLASH_1M`)
- **Password Classification:** Password UI Strings Detected (`password_ui_strings_only`)

## Niche & Rare Accessories

- **Detected Accessories:** **e-Reader Link**
- **e-Reader Link:** Game-side e-Reader Link / Card-e compatible title
- **Reference & Detection:** [Cartridge Hardware & Niche Accessories](Cartridge-Hardware#niche-and-rare-accessories-343-roms) · Auto-detected from ROM bytes via `gbakit inspect`.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot, 🎮 4P Link Cable
- **Multi-Player SIO (4P):** 16-bit ring network · `SIOCNT` (`0x04000128`) literals at `0x0382cc`, `0x0383a0`, `0x0383fc` · `SIODATA32/SIOMULTI0` (`0x04000120`) literals at `0x0384bc`, `0x038520`, `0x03858c`
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x07e28a`, `0x109258`, `0x10caa6`, `0x1e42e8`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
