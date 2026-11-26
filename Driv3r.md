# Driv3r

> **[← Home](Home)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/titles/B3RE-r0-86dbaa89aaaad0ae.html)** · **[Save Format Map](Driv3r-Save-map)**

- **Full Release Title:** Driv3r (USA)
- **Game Code / Family:** `B3RE` / `B3R`
- **Release Key:** `B3RE-r0-86dbaa89aaaad0ae`
- **Engine / SDK Community:** `comm-003`
- **Battery Save Media:** `EEPROM 4K`

## Screenshots

![Boot](screenshots/B3RE-r0-86dbaa89aaaad0ae-boot.png)

## Battery Save Format

Full reverse-engineered layout, caller chains, checksum verification, and fuzzing plan: **[Driv3r Save Map](Driv3r-Save-map)**.

- **Sample Save File:** [Download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/driv3r/driv3r.sav)
- **Format JSON:** [Download `save-format.json`](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/driv3r/save-format.json)
- **Confidence:** `MEDIUM`
- **Mapped Fields:** `8` · **Caller Chains:** `2` · **Python-Verified Checksums:** `1`
- **mGBA 3-Way Counterfactual Fuzzing:** `checksum_enforced=None`, `repaired_save_accepted=None`, `visual_delta_on_edit=None`

## Assets, Graphics & Audio

- **BIOS Compression & Tags:** LZ77 (`0x10`): `1` · RLE (`0x30`): `0` · Compressed Pointer Tables: `0` · SDK Save Tags: `EEPROM_V124`

## Asset Map (`formatkit.asset-map.v1`)

| Metric | Value | Entries |
| --- | ---: | ---: |
| **Identified** | 217,632 B (212.5 KiB) (2.59%) | 595 |
| **Mapped** | 0 B (0.00%) | 0 |
| **Opaque** | 109,676 B (107.1 KiB) (1.31%) | 1 |
| **Unknown** | 8,061,300 B (7.69 MiB) (96.10%) | 556 |
| **Total ROM Size** | 8,388,608 B (8.00 MiB) | 1,152 |
| **Coverage %** | **3.90%** (`gbakit map verify`: PASS) | — |
| **Entries w/ Code Refs** | 564 / 1,152 (48.96%) | — |

- **Top Identified Formats:** `audio.logik-sample` (37 · 179,769 B (175.6 KiB)) · `gfx.gba-palette` (556 · 36,992 B (36.1 KiB)) · `compress.bios-lz77` (1 · 679 B) · `gba.rom-header` (1 · 192 B)

### Largest `unknown` Extents (Headerless / Custom Asset Candidates)

| Offset | Size | Shannon Entropy | Code Refs |
| --- | ---: | ---: | ---: |
| `0x002B9398` | 922,432 B (900.8 KiB) | `4.812` bits/B | 0 |
| `0x003FDCD4` | 795,436 B (776.8 KiB) | `6.247` bits/B | 0 |
| `0x00172904` | 645,668 B (630.5 KiB) | `7.825` bits/B | 0 |
| `0x005928C8` | 405,048 B (395.6 KiB) | `6.798` bits/B | 0 |
| `0x005354D4` | 377,144 B (368.3 KiB) | `6.326` bits/B | 0 |

- **Download Asset Map:** [`B3RE-r0-86dbaa89aaaad0ae.asset-map.json.gz`](https://jidoughost-tl.github.io/gbakit/assets/asset-maps/B3RE-r0-86dbaa89aaaad0ae.asset-map.json.gz) (68,107 B (66.5 KiB))

```sh
gzip -dk B3RE-r0-86dbaa89aaaad0ae.asset-map.json.gz && gbakit map verify rom.gba B3RE-r0-86dbaa89aaaad0ae.asset-map.json
gbakit assets export rom.gba --asset-map B3RE-r0-86dbaa89aaaad0ae.asset-map.json -o out/
```

## Text, Fonts & Scene Data

- **Primary Text Encoding:** Compressed / custom-encoded text (`1` ASCII strings · `1` Shift-JIS runs)
- **Font & VWF Indicators:** VWF width table: `Yes` · Uncompressed 1bpp font: `Yes` · BIOS SWIs: BitUnPack `0x10`: `4` · LZ77 `0x11/12`: `4` · Huffman `0x13`: `3` · RLE `0x14/15`: `8`
- **Scene & Packaging Footprint:** `57` ROM pointer tables (`≥32` entries, `10` `≥200`) · `34` relative `u32` TOCs · `166` OAM metasprite hits · FourCC archives: `GBAMOD30`, `PACK`
- **Guide:** See **[Text & Fonts](Text-and-Fonts)** for GBA VWF, charmap, and `gbakit text` workflows.

## Communication & Multiplayer Capabilities

- **Supported Protocols:** 💾 Single-Cart MultiBoot
- **Single-Cart MultiBoot:** Single-Cartridge MultiBoot (Download Play) client/server handler · Thumb SWI 0x25 (`0xDF25`): `0x1a35f2`, `0x1e4d6c`, `0x26a20c`, `0x277152`
- **Protocol Reference Guide:** [Link Cable & Multiplayer Communications](Link-Multiplayer)
